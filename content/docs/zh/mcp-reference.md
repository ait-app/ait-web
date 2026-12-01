---
title: MCP 函数参考
description: Ait daemon MCP 全部 54 个工具的输入参数、输出结构、权限范围与跨主机规则。
lang: zh
slug: mcp-reference
group: reference
order: 6.2
---

本页列出 Ait daemon 在 `/mcp/agents`（以及可选 Unix socket）提供的全部 54 个 MCP 工具的输入 Schema、输出 `structuredContent` 结构、权限范围与跨主机路由规则。接入方式与配置见 [Agent 工具与 Skill](/zh/docs/agent-tools/) 和[服务配置](/zh/docs/configuration/#从-mcp-客户端连接)。

> 本文对照 Ait `main` 分支源码（提交 `f47855660`）整理。其中 `provider_usage_get`、`agent_list.level`、`agent_create` / `agent_get` / `agent_wait` 的紧凑快照、`permission_respond.requestingAgentId`、`provider_model_list` 中的 `providerModel` 以及 `agent_update` 的下一轮模式回执属于 `v0.3.2` 之后进入主线的能力，请以运行中 daemon 的 `tools/list` 返回为准。

## 协议与通用返回结构

Ait daemon 提供无状态 Streamable HTTP MCP 入口 `POST /mcp/agents`，支持协议版本 `2025-03-26`、`2025-06-18` 与 `2025-11-25`，单条消息上限为 1 MiB，单次工具调用超时为 60 秒（作用域 `agent_create` 超时后仍在后台收尾，至多 300 秒）。

### 工具返回信封

所有成功的 `tools/call` 调用都返回 JSON 对象：

```ts
// 正常返回或业务拒绝
{
  content: [{ type: "text", text: string }], // structuredContent 的 JSON 序列化字符串
  structuredContent: Record<string, unknown>,
  isError: boolean // 当 structuredContent.error != null、success === false 或 accepted === false 时为 true
}

// 执行层错误（如作用域越权、引导式拒绝、服务不可用等，不含 structuredContent）
{
  content: [{ type: "text", text: string }],
  isError: true
}
```

协议或参数校验失败返回 JSON-RPC `error: { code, message }`：`-32700`（JSON 解析失败）、`-32600`（无效请求）、`-32601`（未知方法）、`-32602`（未知/不可用工具、参数不满足 `inputSchema`、`agent_create` 缺少 `provider/model`、作用域调用传入 `cwd` 或 `X-Ait-Agent-Id` 不匹配）、`-32000`（调用并发额度已满或服务正在排空）、`-32603`（内部执行失败）。

### 动态 Schema 与权限范围

所有工具的 `inputSchema` 均为闭合对象（`additionalProperties: false`），并按调用者凭据动态调整：

- **主机凭据（Host）**：可见所有 `HostOnly` 与 `Group(...)` 工具；不可见 `BotOnly` 与 `Worker` 工具。在全部 13 个支持跨主机的工具（标注 `跨主机: 是`）中，daemon 动态追加可选参数 `hostId`（`string`，`minLength: 1`）。
- **Workspace Bot 会话（BotOnly + 已授权 Group）**：仅可见已授权分组工具及 `bot_*` 工具；所有工具的 `cwd` 字段从 Schema 中移除（传入返回 `-32602`）；仅 Bot 会话在 `agent_create` 中可见 `ticketId`。
- **Bot 子树 / 工单 Agent（Worker + 已授权 Group）**：仅可见已授权分组工具，归属工单时额外可见 `ticket_*` 工具；同样移除 `cwd` 且无 `hostId`。
- **注解（annotations）**：每个工具固定声明 `openWorldHint: false`，下文中标注只读（`readOnlyHint: true`）与破坏性（`destructiveHint: true`）。
- **已退役别名**：`0.2.23` 及更早版本的旧名（如 `create_agent`、`list_schedules`）不再出现在 `tools/list`，但 `tools/call` 仍解析并映射旧参数名；下方在适用工具处注明旧名。

### 跨主机路由返回

主机凭据在支持跨主机的工具中传入非本机 `hostId` 时，调用通过账号 Hub 转发到目标主机（超时 55 秒）。成功时返回目标主机的原始结果并在 `structuredContent` 中补充 `hostId: string`；路由失败时返回 `isError: true` 且 `structuredContent` 为：

```ts
{
  hostId: string,
  code:
    | "hub_unavailable"
    | "host_unknown"
    | "host_offline"
    | "host_not_accepting"
    | "host_unsupported"
    | "capacity"
    | "outcome_unknown"
    | "caller_not_allowed"
    | "host_rejected",
  error: string,
  remoteCode?: number // 仅 code === "host_rejected" 时存在
}
```

> 远程主机返回普通工具业务错误（如缺少 `workspaceId`、传入 `cwd` 或保留标签）时，`isError: true` 且 `structuredContent` 仅附带 `hostId`，不含 `code` 字段。

## 共享输出结构

下文各工具的输出 Schema 复用以下核心类型：

```ts
// Agent 列表项紧凑投影（10 个字段，不含模式/能力/模型选项目录）
type AgentEntry = {
  id: string;
  title: string | null;
  provider: string;
  cwd: string;
  workspaceId: string | null;
  status: "initializing" | "idle" | "running" | "error" | "closed";
  labels: Record<string, string>;
  updatedAt: string;
  archivedAt: string | null;
  pendingPermissions: Array<Record<string, unknown>>;
};

// 单 Agent 紧凑详情（AgentEntry + 9 个字段）
type AgentDetail = AgentEntry & {
  model: string | null;
  currentModeId: string | null;
  thinkingOptionId: string | null;
  requiresAttention: boolean;
  attentionReason: string | null;
  attentionTimestamp: string | null;
  lastError: string | null;
  createdAt: string;
  lastUserMessageAt: string | null;
};

// Agent 配置 / 模式更新回执
type AgentConfigReceipt = {
  agentId: string;
  accepted: boolean;
  error: string | null;
  notice?: { type: "info" | "warning" | "error"; message: string } | null;
  appliesTo?: "next_turn" | null;
  configuredModeId?: string | null;
  nativeModeId?: string | null;
};

// Workspace 描述符（主要字段）
type WorkspaceDescriptor = {
  id: string;
  projectId: string;
  projectDisplayName: string;
  projectCustomName?: string | null;
  projectRootPath: string;
  workspaceDirectory: string;
  worktreeSlug?: string;
  initialBranch?: string;
  projectKind: "git" | "non_git" | "directory";
  workspaceKind: "directory" | "local_checkout" | "checkout" | "worktree";
  sandbox?: string;
  name: string;
  title?: string | null;
  pinnedAt?: string | null;
  labels?: string[];
  archivingAt?: string | null;
  status: string;
  statusEnteredAt: string | null;
  activityAt: string | null;
  diffStat?: { additions: number; deletions: number } | null;
  scripts: WorkspaceScript[];
  gitRuntime: Record<string, unknown>;
  githubRuntime: Record<string, unknown>;
  forge?: string;
};

// Workspace 脚本与运行记录
type WorkspaceScript = {
  scriptName: string;
  type: "script" | "service";
  hostname: string;
  port: number | null;
  lifecycle: "running" | "stopped";
  health: null;
  exitCode: number | null;
  terminalId: string | null;
  runId: string | null;
  acceptsArgs: boolean;
};

type WorkspaceScriptRun = {
  runId: string;
  scriptName: string;
  args: string[];
  commit: string | null;
  dirty: boolean | null;
  startedAt: string;
  finishedAt: string | null;
  durationMs: number | null;
  outcome: "running" | "succeeded" | "failed" | "stopped";
  exitCode: number | null;
  output: string | null; // 有界输出（前 16 KiB + 后 48 KiB）；等待超时时为 null
  outputBytes: number;
  truncated: boolean;
};

// 托管终端
type TerminalInfo = {
  id: string;
  name: string;
  cwd: string;
  workspaceId?: string;
  title?: string;
  activity?: Record<string, unknown> | null;
};

// 定时任务与运行日志
type ScheduleCadence =
  | { type: "once"; at: string }
  | { type: "every"; everyMs: number }
  | { type: "cron"; expression: string; timezone?: string };

type ScheduleTarget =
  | { type: "agent"; agentId: string }
  | { type: "new-agent"; config: Record<string, unknown> };

type ScheduleRun = {
  id: string;
  scheduledFor: string;
  startedAt: string;
  endedAt: string | null;
  status: "running" | "succeeded" | "failed";
  agentId: string | null;
  workspaceId?: string | null;
  output: string | null;
  error: string | null;
};

type ScheduleSummary = {
  id: string;
  workspaceId?: string | null;
  name: string | null;
  prompt: string;
  cadence: ScheduleCadence;
  startAt?: string | null;
  target: ScheduleTarget;
  status: "active" | "paused" | "completed";
  createdAt: string;
  updatedAt: string;
  nextRunAt: string | null;
  lastRunAt: string | null;
  pausedAt: string | null;
  expiresAt: string | null;
  maxRuns: number | null;
};

type StoredSchedule = ScheduleSummary & { runs: ScheduleRun[] };

// Bot 文本溢出指针与工单
type SpilledText = string | { preview: string; chars: number; read: string };
```

## Agent 工具

### `agent_create`

创建并启动一个 Agent，接纳初始 prompt 后立即返回。`readOnly: false` · 权限：`Group(agents)` · 跨主机：是 · 旧名：`create_agent`。

| 参数 | 类型与约束 | 说明 |
| --- | --- | --- |
| `provider` (必填) | `string` (`minLength: 1`) | 必须为 `provider/model` 形式，直接复制 `provider_model_list` 返回的 `providerModel`。 |
| `title` (必填) | `string` (`minLength: 1`, `maxLength: 60`) | Agent 显示标题。 |
| `initialPrompt` (必填) | `string` (`minLength: 1`) | 启动后发送的首条任务提示。 |
| `cwd` (可选) | `string` (`minLength: 1`) | 外部调用的工作目录；作用域调用中不可用，跨主机调用中拒绝。 |
| `workspaceId` (可选) | `string` (`minLength: 1`) | 目标 Workspace；省略时按 `X-Ait-Agent-Id` 继承。跨主机调用必填。 |
| `settings` (可选) | `object` | 闭合对象，可含 `modeId` (`string`, `minLength: 1`)、`thinkingOptionId` (`string \| null`)、`features` (`object`)。 |
| `labels` (可选) | `Record<string, string>` | 自定义标签；主机调用禁止 `ait.bot.*` / `ait.parent.*`，作用域调用禁止所有 `ait.*`。 |
| `idempotencyKey` (可选) | `string` (`minLength: 1`) | 幂等键，重试时原样复用。 |
| `autoArchive` (可选) | `boolean` | 完成后是否自动归档。 |
| `ticketId` (可选) | `string` (`minLength: 1`) | 仅 Workspace Bot 会话可见：加入已有打开工单；省略则打开新工单。 |
| `hostId` (可选) | `string` (`minLength: 1`) | 仅主机凭据可见：路由到指定在线主机。 |

```ts
// Output (structuredContent)
{
  agentId: string | null,
  agent: AgentEntry | null, // 幂等重放且尚未就绪时为 null
  error: string | null,
  phase: string | null,     // 创建阶段，如 "completed"
  status?: string,          // 幂等重放时省略
  outcomeUnknown?: boolean, // 失败尝试可能已留下 Agent 时为 true
  ticketId?: string         // Bot 或归属工单的子树创建时返回
}
```

### `agent_prompt`

向已有 Agent 发送新提示词，接纳后立即返回。`readOnly: false` · 权限：`Group(agents)` · 跨主机：是 · 旧名：`send_agent_prompt`。

| 参数 | 类型与约束 | 说明 |
| --- | --- | --- |
| `agentId` (必填) | `string` (`minLength: 1`) | 目标 Agent ID。 |
| `prompt` (必填) | `string` (`minLength: 1`) | 发送给 Agent 的文本内容。 |
| `activeTurnBehavior` (可选) | `"interrupt" \| "steer"` | Agent 正在执行轮次时的处理方式：中断或引导。 |
| `messageId` (可选) | `string` (`minLength: 1`) | 重试时复用的消息去重 ID。 |
| `hostId` (可选) | `string` (`minLength: 1`) | 仅主机凭据可见：路由到指定主机。 |

```ts
// Output (structuredContent)
{
  agentId: string,
  accepted: boolean,
  error: string | null,
  ticketNote?: string // 仅 Bot 会话因打开工单数达上限而未能自动重开工单时出现
}
```

### `agent_get`

读取单个 Agent 的当前状态与紧凑快照。`readOnly: true` · 权限：`Group(observe)` · 跨主机：是 · 旧名：`get_agent_status`。

| 参数 | 类型与约束 | 说明 |
| --- | --- | --- |
| `agentId` (必填) | `string` (`minLength: 1`) | 目标 Agent ID。 |
| `hostId` (可选) | `string` (`minLength: 1`) | 仅主机凭据可见：路由到指定主机。 |

```ts
// Output (structuredContent)
{
  status: "initializing" | "idle" | "running" | "error" | "closed",
  snapshot: AgentDetail
}
```

### `agent_activity_read`

读取 Agent 最近的有界时间线条目及纯文本串。`readOnly: true` · 权限：`Group(observe)` · 跨主机：是 · 旧名：`get_agent_activity`。

| 参数 | 类型与约束 | 说明 |
| --- | --- | --- |
| `agentId` (必填) | `string` (`minLength: 1`) | 目标 Agent ID。 |
| `limit` (可选) | `integer` (`1..200`) | 返回尾部条目数量，默认 `20`。 |
| `hostId` (可选) | `string` (`minLength: 1`) | 仅主机凭据可见：路由到指定主机。 |

```ts
// Output (structuredContent)
{
  agentId: string,
  status: string,
  updatedAt: string,
  updateCount: number,
  currentModeId: string | null,
  content: string, // items 逐条 JSON 序列化后以 "\n" 拼接
  items: Array<Record<string, unknown>>
}
```

### `agent_list`

按更新时间倒序列出紧凑 Agent 快照，隐藏内部 Bot 会话。`readOnly: true` · 权限：`Group(observe)` · 跨主机：是 · 旧名：`list_agents`。

| 参数 | 类型与约束 | 说明 |
| --- | --- | --- |
| `level` (可选) | `"workspace" \| "project" \| "host"` | 以调用者 Agent 为中心的查询范围；有调用者时默认 `workspace`，无调用者时默认 `host`（传 `workspace`/`project` 会报错）。 |
| `includeArchived` (可选) | `boolean` | 是否包含已归档 Agent，默认 `false`。 |
| `statuses` (可选) | `Array<"initializing" \| "idle" \| "running" \| "error" \| "closed">` | 按状态过滤。 |
| `limit` (可选) | `integer` (`1..200`) | 每页数量，默认 `50`。 |
| `cursor` (可选) | `string` (`minLength: 1`) | 上一次返回的 `nextCursor`。 |
| `hostId` (可选) | `string` (`minLength: 1`) | 仅主机凭据可见：在目标主机上按 `host` 范围列出。 |

```ts
// Output (structuredContent)
{
  agents: AgentEntry[],
  nextCursor: string | null,
  truncated?: boolean // 仅受限外部对话（最多读取最新 200 条再过滤，nextCursor 恒为 null）时返回
}
```

### `agent_wait`

等待 Agent 当前轮次结束或进入待审批/错误状态，超时不取消执行。`readOnly: true` · 权限：`Group(observe)` · 跨主机：是 · 旧名：`wait_for_agent`。

| 参数 | 类型与约束 | 说明 |
| --- | --- | --- |
| `agentId` (必填) | `string` (`minLength: 1`) | 目标 Agent ID。 |
| `timeoutMs` (可选) | `integer` (`1..45000`) | 最长等待毫秒数，默认 `30000`。 |
| `hostId` (可选) | `string` (`minLength: 1`) | 仅主机凭据可见：路由到指定主机。 |

```ts
// Output (structuredContent)
{
  status: "idle" | "error" | "permission" | "timeout",
  final: AgentDetail | null,
  error: string | null,
  lastMessage: string | null
}
```

### `agent_update`

更新 Agent 的标题、标签和下一轮运行时设置（至少提供 `title`、`labels` 或 `settings` 之一）。`readOnly: false` · 权限：`Group(agents)` · 跨主机：否 · 旧名：`update_agent`（旧参数 `name` 映射为 `title`）。

| 参数 | 类型与约束 | 说明 |
| --- | --- | --- |
| `agentId` (必填) | `string` (`minLength: 1`) | 目标 Agent ID。 |
| `title` (可选) | `string` (`minLength: 1`) | 新标题。 |
| `labels` (可选) | `Record<string, string>` | 更新后的标签（遵守保留前缀规则）。 |
| `settings` (可选) | `object` | 闭合对象，可含 `modeId` (`string`, `minLength: 1`)、`model` (`string \| null`)、`thinkingOptionId` (`string \| null`)、`features` (`object`)；接纳后在下一轮生效。 |

```ts
// Output (structuredContent)
// 1. 仅更新 settings（或 settings 被拒绝）时：返回 AgentConfigReceipt
// 2. 仅更新 title / labels 时：
{
  agentId: string,
  accepted: boolean,
  error: string | null,
  notice?: { type: "info" | "warning" | "error"; message: string } | null
}
// 3. 同时更新 settings 与 title / labels 时：在元数据返回对象上保留配置回执
{
  agentId?: string,
  accepted: boolean,
  error: string | null,
  configuration: AgentConfigReceipt // 即使元数据更新失败也保留已接纳的配置回执
}
```

### `agent_mode_set`

为已有 Agent 切换 Provider 模式。`readOnly: false` · 权限：`Group(agents)` · 跨主机：否 · 旧名：`set_agent_mode`。

| 参数 | 类型与约束 | 说明 |
| --- | --- | --- |
| `agentId` (必填) | `string` (`minLength: 1`) | 目标 Agent ID。 |
| `modeId` (必填) | `string` (`minLength: 1`) | 目标模式 ID（需符合 Provider 模式与 Bot 模式上限）。 |

```ts
// Output (structuredContent)
AgentConfigReceipt
```

### `agent_cancel`

取消 Agent 当前活动轮次，保留会话与记录。`readOnly: false` · 权限：`Group(stop)` · 跨主机：是 · 旧名：`cancel_agent`。

| 参数 | 类型与约束 | 说明 |
| --- | --- | --- |
| `agentId` (必填) | `string` (`minLength: 1`) | 目标 Agent ID。 |
| `hostId` (可选) | `string` (`minLength: 1`) | 仅主机凭据可见：路由到指定主机。 |

```ts
// Output (structuredContent)
{
  agentId: string,
  agent: Record<string, unknown> | null, // 取消后的 Agent 快照
  error: string | null
}
```

### `agent_archive`

归档 Agent 并关闭其原生会话，保留持久化历史。`readOnly: false` · `destructive: true` · 权限：`Group(stop)` · 跨主机：是 · 旧名：`archive_agent`、`kill_agent`。

| 参数 | 类型与约束 | 说明 |
| --- | --- | --- |
| `agentId` (必填) | `string` (`minLength: 1`) | 目标 Agent ID。 |
| `hostId` (可选) | `string` (`minLength: 1`) | 仅主机凭据可见：路由到指定主机。 |

```ts
// Output (structuredContent)
{
  agentId: string,
  archivedAt: string
}
```

## Workspace 工具

### `workspace_create`

从现有目录创建本地 Workspace，或创建隔离的托管 Worktree / 沙箱 Worktree（沙箱限制 Agent 写入到该 Worktree 内，支持 macOS 与配置了 `bubblewrap >= 0.8.0` 及非特权用户命名空间的 Linux）。`readOnly: false` · 权限：`HostOnly` · 跨主机：是 · 旧名：`create_workspace`。

| 参数 | 类型与约束 | 说明 |
| --- | --- | --- |
| `isolation` (必填) | `"local" \| "worktree" \| "sandboxed-worktree"` | 隔离模式。`local` 时禁止传任何 worktree 参数。 |
| `path` (可选) | `string` (`minLength: 1`) | 仓库或目录绝对路径；省略时从调用者 `cwd` 继承。跨主机调用需传 `path` 或 `projectId`。 |
| `projectId` (可选) | `string` (`minLength: 1`) | 关联已有项目 ID。 |
| `title` (可选) | `string` (`minLength: 1`) | Workspace 自定义标题。 |
| `mode` (可选) | `"branch-off" \| "checkout-branch" \| "checkout-pr"` | Worktree 模式，默认 `branch-off`。 |
| `worktreeSlug` (可选) | `string` (`minLength: 1`) | Worktree 目录名。 |
| `branchName` (可选) | `string` (`minLength: 1`) | `branch-off` 时新建的分支名。 |
| `baseBranch` (可选) | `string` (`minLength: 1`) | `branch-off` 时的基准分支。 |
| `branch` (可选) | `string` (`minLength: 1`) | `checkout-branch` 必填：要检出的分支名。 |
| `prNumber` (可选) | `integer` (`>= 1`) | `checkout-pr` 必填：PR / MR 编号。 |
| `forge` (可选) | `string` (`minLength: 1`) | `checkout-pr` 可选 Forge 标识（省略时按 GitHub PR 处理）。 |
| `idempotencyKey` (可选) | `string` (`minLength: 1`) | 幂等键，重试时原样复用。 |
| `hostId` (可选) | `string` (`minLength: 1`) | 仅主机凭据可见：路由到指定主机。 |

```ts
// Output (structuredContent)
{
  workspace: WorkspaceDescriptor | null,
  setupTerminalId: string | null,
  setupSkippedReason?: string,
  agent?: Record<string, unknown>,
  creation?: Record<string, unknown>,
  error: string | null,
  errorCode?: string
}
```

### `workspace_list`

分页列出活动 Workspace 描述符与目录。`readOnly: true` · 权限：`HostOnly` · 跨主机：是 · 旧名：`list_workspaces`。

| 参数 | 类型与约束 | 说明 |
| --- | --- | --- |
| `limit` (可选) | `integer` (`1..200`) | 每页数量，默认 `50`。 |
| `cursor` (可选) | `string` (`minLength: 1`) | 翻页游标。 |
| `hostId` (可选) | `string` (`minLength: 1`) | 仅主机凭据可见：路由到指定主机。 |

```ts
// Output (structuredContent)
{
  workspaces: WorkspaceDescriptor[],
  nextCursor: string | null
}
```

### `workspace_rename`

重命名指定 Workspace。`readOnly: false` · 权限：`HostOnly` · 跨主机：否 · 旧名：`rename_workspace`。

| 参数 | 类型与约束 | 说明 |
| --- | --- | --- |
| `title` (必填) | `string` (`minLength: 1`) | 新显示标题。 |
| `workspaceId` (可选) | `string` (`minLength: 1`) | 目标 Workspace ID；省略时从 `X-Ait-Agent-Id` 继承。 |

```ts
// Output (structuredContent)
{
  workspaceId: string,
  accepted: boolean,
  title: string | null,
  error: string | null
}
```

### `workspace_archive`

归档 Workspace，停止并清理其 Agent、脚本与终端，如为托管 Worktree 则一并移除。`readOnly: false` · `destructive: true` · 权限：`HostOnly` · 跨主机：否 · 旧名：`archive_workspace`。

| 参数 | 类型与约束 | 说明 |
| --- | --- | --- |
| `workspaceId` (必填) | `string` (`minLength: 1`) | 目标 Workspace ID。 |

```ts
// Output (structuredContent)
{
  workspaceId: string,
  archivedAt: string | null,
  error: string | null
}
```

## 脚本工具

### `script_list`

读取 Workspace 在 `ait.json` 中配置的脚本及当前生命周期状态。`readOnly: true` · 权限：`Group(observe)` · 跨主机：否 · 旧名：`list_workspace_scripts`。

| 参数 | 类型与约束 | 说明 |
| --- | --- | --- |
| `workspaceId` (必填) | `string` (`minLength: 1`) | 目标 Workspace ID。 |

```ts
// Output (structuredContent)
{
  workspaceId: string,
  scripts: WorkspaceScript[],
  error: string | null
}
```

### `script_start`

启动已配置的 Workspace 脚本并记录本次运行，返回 `script.runId` 供 `script_run_wait` 使用。`readOnly: false` · 权限：`Group(scripts)` · 跨主机：否 · 旧名：`start_workspace_script`。

| 参数 | 类型与约束 | 说明 |
| --- | --- | --- |
| `workspaceId` (必填) | `string` (`minLength: 1`) | 目标 Workspace ID。 |
| `scriptName` (必填) | `string` (`minLength: 1`) | `ait.json` 中 `scripts` 的精确键名。 |
| `args` (可选) | `string[]`（单项 `maxLength: 4096`） | 位置参数（`"$@"`），仅在脚本声明 `acceptsArgs` 时接受。 |

```ts
// Output (structuredContent)
{
  workspaceId: string,
  scriptName: string,
  script: WorkspaceScript | null,
  error: string | null
}
```

### `script_stop`

停止正在运行的 Workspace 脚本及其托管终端。`readOnly: false` · 权限：`Group(scripts)` · 跨主机：否 · 旧名：`stop_workspace_script`。

| 参数 | 类型与约束 | 说明 |
| --- | --- | --- |
| `workspaceId` (必填) | `string` (`minLength: 1`) | 目标 Workspace ID。 |
| `scriptName` (必填) | `string` (`minLength: 1`) | 脚本键名。 |

```ts
// Output (structuredContent)
{
  workspaceId: string,
  scriptName: string,
  script: WorkspaceScript | null,
  error: string | null
}
```

### `script_run_get`

按 `runId` 或 `scriptName` 最新运行读取脚本执行详情与有界输出（`runId` 与 `scriptName` 至少提供其一，前者优先）。`readOnly: true` · 权限：`Group(observe)` · 跨主机：否 · 旧名：`get_workspace_script_run`。

| 参数 | 类型与约束 | 说明 |
| --- | --- | --- |
| `workspaceId` (必填) | `string` (`minLength: 1`) | 目标 Workspace ID。 |
| `runId` (可选) | `string` (`minLength: 1`) | 指定的运行 ID。 |
| `scriptName` (可选) | `string` (`minLength: 1`) | 未传 `runId` 时读取该脚本最近一次运行。 |

```ts
// Output (structuredContent)
{
  workspaceId: string,
  run: WorkspaceScriptRun | null,
  error: string | null
}
```

### `script_run_wait`

等待指定脚本运行结束；超时不会停止脚本，但输出字段为 `null`。`readOnly: true` · 权限：`Group(observe)` · 跨主机：否 · 旧名：`wait_for_workspace_script`。

| 参数 | 类型与约束 | 说明 |
| --- | --- | --- |
| `workspaceId` (必填) | `string` (`minLength: 1`) | 目标 Workspace ID。 |
| `runId` (必填) | `string` (`minLength: 1`) | `script_start` 返回的 `script.runId`。 |
| `timeoutMs` (可选) | `integer` (`1..45000`) | 最长等待毫秒数，默认 `30000`。 |

```ts
// Output (structuredContent)
{
  workspaceId: string,
  run: WorkspaceScriptRun | null,
  timedOut?: boolean,
  error: string | null
}
```

## 终端工具

### `terminal_list`

列出托管终端，可按目录或 Workspace 筛选。`readOnly: true` · 权限：`Group(observe)` · 跨主机：否 · 旧名：`list_terminals`。

| 参数 | 类型与约束 | 说明 |
| --- | --- | --- |
| `cwd` (可选) | `string` (`minLength: 1`) | 按工作目录筛选；作用域调用不可用。 |
| `workspaceId` (可选) | `string` (`minLength: 1`) | 按 Workspace 筛选。 |

```ts
// Output (structuredContent)
{
  cwd?: string,
  terminals: TerminalInfo[]
}
```

### `terminal_create`

在指定目录或 Workspace 创建托管 PTY。`readOnly: false` · 权限：`Group(terminals)` · 跨主机：否 · 旧名：`create_terminal`。

| 参数 | 类型与约束 | 说明 |
| --- | --- | --- |
| `cwd` (可选) | `string` (`minLength: 1`) | 启动目录；省略时按 `workspaceId` 或调用者继承；作用域调用不可用。 |
| `workspaceId` (可选) | `string` (`minLength: 1`) | 目标 Workspace ID。 |
| `name` (可选) | `string` (`minLength: 1`) | 终端名称。 |
| `command` (可选) | `string` (`minLength: 1`) | 要运行的程序；省略时启动默认 Shell。 |
| `args` (可选) | `string[]` | 传给 `command` 的参数数组。 |

```ts
// Output (structuredContent)
{
  terminal: TerminalInfo | null,
  error: string | null
}
```

### `terminal_kill`

终止指定托管 PTY。`readOnly: false` · `destructive: true` · 权限：`Group(terminals)` · 跨主机：否 · 旧名：`kill_terminal`。

| 参数 | 类型与约束 | 说明 |
| --- | --- | --- |
| `terminalId` (必填) | `string` (`minLength: 1`) | 目标终端 ID。 |

```ts
// Output (structuredContent)
{
  terminalId: string,
  success: boolean
}
```

### `terminal_capture`

抓取终端渲染后的文本行（不含 ANSI 转义序列）。`readOnly: true` · 权限：`Group(terminals)` · 跨主机：否 · 旧名：`capture_terminal`。

| 参数 | 类型与约束 | 说明 |
| --- | --- | --- |
| `terminalId` (必填) | `string` (`minLength: 1`) | 目标终端 ID。 |
| `start` (可选) | `integer` | 起始行偏移（闭区间，允许负数）。 |
| `end` (可选) | `integer` | 结束行偏移（闭区间，允许负数）。 |
| `stripAnsi` (可选) | `boolean` | 是否去除 ANSI 转义（输出默认不含 ANSI）。 |
| `scrollback` (可选) | `boolean` | 为 `true` 时从历史缓冲第 0 行开始抓取（覆写 `start` 为 `0`）。 |

```ts
// Output (structuredContent)
{
  terminalId: string,
  lines: string[],
  totalLines: number
}
```

### `terminal_send`

向终端发送按键令牌或原始文本。`readOnly: false` · 权限：`Group(terminals)` · 跨主机：否 · 旧名：`send_terminal_keys`。

| 参数 | 类型与约束 | 说明 |
| --- | --- | --- |
| `terminalId` (必填) | `string` (`minLength: 1`) | 目标终端 ID。 |
| `keys` (必填) | `string` | 文本或按键令牌：`Enter`、`Tab`、`Escape`、`Space`、`BSpace`、`C-c`、`C-d`、`C-z`、`C-l`、`C-a`、`C-e`。 |
| `literal` (可选) | `boolean` | 为 `true` 时原样发送 `keys`，不解析按键令牌。 |

```ts
// Output (structuredContent)
{
  success: true
}
```

## 定时任务工具

定时任务工具仅操作每次运行启动新 Agent 的 `new-agent` 计划，不操作心跳。

### `schedule_create`

创建归属于 Workspace 的 Cron 定时任务。`readOnly: false` · 权限：`Group(schedules)` · 跨主机：否 · 旧名：`create_schedule`。

| 参数 | 类型与约束 | 说明 |
| --- | --- | --- |
| `prompt` (必填) | `string` (`minLength: 1`) | 每次触发时发送的任务提示。 |
| `cron` (必填) | `string` (`minLength: 1`) | 标准 Cron 表达式。 |
| `workspaceId` (可选) | `string` (`minLength: 1`) | 所属 Workspace；省略时从调用者继承。 |
| `provider` (可选) | `string` (`minLength: 1`) | Provider 或 `provider/model`；省略时继承调用者 Provider。 |
| `cwd` (可选) | `string` (`minLength: 1`) | 执行目录；作用域调用不可用。 |
| `timezone` (可选) | `string` (`minLength: 1`) | IANA 时区，默认 `UTC`。 |
| `name` (可选) | `string` (`minLength: 1`) | 任务名称。 |
| `maxRuns` (可选) | `integer` (`>= 1`) | 最大执行次数。 |
| `expiresIn` (可选) | `string` (`minLength: 1`) | 相对过期时长，如 `30m`、`2h`、`1h30m` 或纯秒数。 |
| `runOnCreate` (可选) | `boolean` | 创建后是否立即触发一次。 |

```ts
// Output (structuredContent)
{
  schedule: ScheduleSummary | null,
  error: string | null
}
```

### `schedule_list`

列出所有 `new-agent` 定时任务（不含心跳）。无输入参数（`{}`）。`readOnly: true` · 权限：`Group(observe)` · 跨主机：否 · 旧名：`list_schedules`。

```ts
// Output (structuredContent)
{
  schedules: ScheduleSummary[],
  error: string | null
}
```

### `schedule_get`

查看单个定时任务详情及其运行历史。`readOnly: true` · 权限：`Group(observe)` · 跨主机：否 · 旧名：`inspect_schedule`（旧参数 `id` 映射为 `scheduleId`）。

| 参数 | 类型与约束 | 说明 |
| --- | --- | --- |
| `scheduleId` (必填) | `string` (`minLength: 1`) | 定时任务 ID。 |

```ts
// Output (structuredContent)
{
  schedule: StoredSchedule | null,
  error: string | null
}
```

### `schedule_update`

修改 `new-agent` 定时任务设置（归属 Workspace 固定不变）。`every` 与 `cron` 互斥，`expiresIn` 与 `clearExpires` 互斥，`timezone` 只能随 `cron` 使用。`readOnly: false` · 权限：`Group(schedules)` · 跨主机：否 · 旧名：`update_schedule`（`id` → `scheduleId`，`mode` → `modeId`）。

| 参数 | 类型与约束 | 说明 |
| --- | --- | --- |
| `scheduleId` (必填) | `string` (`minLength: 1`) | 定时任务 ID。 |
| `name` (可选) | `string \| null` | 新名称；`null` 清除名称。 |
| `prompt` (可选) | `string` (`minLength: 1`) | 新提示词。 |
| `cron` (可选) | `string` (`minLength: 1`) | 改为 Cron 调度。 |
| `every` (可选) | `string` (`minLength: 1`) | 改为固定间隔（支持 `s`/`m`/`h` 组合或纯秒数）。 |
| `timezone` (可选) | `string` (`minLength: 1`) | 搭配 `cron` 的时区。 |
| `maxRuns` (可选) | `integer \| null` (`>= 1`) | 最大执行次数；`null` 清除限制。 |
| `provider` (可选) | `string` (`minLength: 1`) | 更新 Provider 或 `provider/model`。 |
| `model` (可选) | `string \| null` | 单独设置或清除模型（与 `provider` 中模型冲突时报错）。 |
| `modeId` (可选) | `string \| null` | 设置或清除运行模式。 |
| `cwd` (可选) | `string` (`minLength: 1`) | 更新目录；作用域调用不可用。 |
| `expiresIn` (可选) | `string` (`minLength: 1`) | 设置新的相对过期时长。 |
| `clearExpires` (可选) | `boolean` | 为 `true` 时清除过期时间。 |

```ts
// Output (structuredContent)
{
  schedule: StoredSchedule | null,
  error: string | null
}
```

### `schedule_pause`

暂停一个 `new-agent` 定时任务。`readOnly: false` · 权限：`Group(schedules)` · 跨主机：否 · 旧名：`pause_schedule`（`id` → `scheduleId`）。

| 参数 | 类型与约束 | 说明 |
| --- | --- | --- |
| `scheduleId` (必填) | `string` (`minLength: 1`) | 定时任务 ID。 |

```ts
// Output (structuredContent)
{
  schedule: ScheduleSummary | null,
  error: string | null
}
```

### `schedule_resume`

恢复已暂停的 `new-agent` 定时任务。`readOnly: false` · 权限：`Group(schedules)` · 跨主机：否 · 旧名：`resume_schedule`（`id` → `scheduleId`）。

| 参数 | 类型与约束 | 说明 |
| --- | --- | --- |
| `scheduleId` (必填) | `string` (`minLength: 1`) | 定时任务 ID。 |

```ts
// Output (structuredContent)
{
  schedule: ScheduleSummary | null,
  error: string | null
}
```

### `schedule_run`

立即执行一次定时任务而不改变原有调度节奏。`readOnly: false` · 权限：`Group(schedules)` · 跨主机：否 · 旧名：`run_schedule_once`（`id` → `scheduleId`）。

| 参数 | 类型与约束 | 说明 |
| --- | --- | --- |
| `scheduleId` (必填) | `string` (`minLength: 1`) | 定时任务 ID。 |

```ts
// Output (structuredContent)
{
  schedule: StoredSchedule | null,
  error: string | null
}
```

### `schedule_log_read`

读取定时任务最近的执行记录与输出。`readOnly: true` · 权限：`Group(observe)` · 跨主机：否 · 旧名：`schedule_logs`（`id` → `scheduleId`）。

| 参数 | 类型与约束 | 说明 |
| --- | --- | --- |
| `scheduleId` (必填) | `string` (`minLength: 1`) | 定时任务 ID。 |
| `limit` (可选) | `integer` (`1..200`) | 返回末尾运行条数，默认 `20`。 |

```ts
// Output (structuredContent)
{
  runs: ScheduleRun[],
  error: string | null
}
```

### `schedule_delete`

删除一个 `new-agent` 定时任务。`readOnly: false` · `destructive: true` · 权限：`Group(schedules)` · 跨主机：否 · 旧名：`delete_schedule`（`id` → `scheduleId`）。

| 参数 | 类型与约束 | 说明 |
| --- | --- | --- |
| `scheduleId` (必填) | `string` (`minLength: 1`) | 定时任务 ID。 |

```ts
// Output (structuredContent)
{
  scheduleId: string,
  error: string | null
}
```

## 心跳工具

心跳绑定调用者 Agent（需要 `X-Ait-Agent-Id` 或子树凭据），在 daemon 重启后依然保留，任务完成后需显式删除。

### `heartbeat_create`

为调用者 Agent 创建周期性唤醒提示。`readOnly: false` · 权限：`Group(schedules)` · 跨主机：否 · 旧名：`create_heartbeat`。

| 参数 | 类型与约束 | 说明 |
| --- | --- | --- |
| `prompt` (必填) | `string` (`minLength: 1`) | 每次唤醒发给调用者 Agent 的提示。 |
| `cron` (必填) | `string` (`minLength: 1`) | Cron 表达式。 |
| `timezone` (可选) | `string` (`minLength: 1`) | IANA 时区，默认 `UTC`。 |
| `name` (可选) | `string` (`minLength: 1`) | 心跳名称。 |
| `maxRuns` (可选) | `integer` (`>= 1`) | 最大触发次数。 |
| `expiresIn` (可选) | `string` (`minLength: 1`) | 相对过期时长（`s`/`m`/`h`）。 |

```ts
// Output (structuredContent)
{
  schedule: ScheduleSummary | null, // schedule.id 即后续删除用的 heartbeatId
  error: string | null
}
```

### `heartbeat_list`

列出指向当前调用者 Agent 的全部心跳。无输入参数（`{}`）。`readOnly: true` · 权限：`Group(observe)` · 跨主机：否。

```ts
// Output (structuredContent)
{
  heartbeats: ScheduleSummary[]
}
```

### `heartbeat_delete`

删除属于当前调用者 Agent 的心跳。`readOnly: false` · `destructive: true` · 权限：`Group(schedules)` · 跨主机：否 · 旧名：`delete_heartbeat`（`id` → `heartbeatId`）。

| 参数 | 类型与约束 | 说明 |
| --- | --- | --- |
| `heartbeatId` (必填) | `string` (`minLength: 1`) | 心跳 ID（来自 `heartbeat_create` 或 `heartbeat_list`）。 |

```ts
// Output (structuredContent)
{
  scheduleId: string,
  error: string | null
}
```

## Provider 与 Profile 工具

### `provider_list`

查询当前主机已安装 Provider 的可用状态。无必选参数。`readOnly: true` · 权限：`Group(observe)` · 跨主机：是 · 旧名：`list_providers`。

| 参数 | 类型与约束 | 说明 |
| --- | --- | --- |
| `hostId` (可选) | `string` (`minLength: 1`) | 仅主机凭据可见：查询指定主机的 Provider 列表。 |

```ts
// Output (structuredContent)
{
  providers: Array<{
    provider: string,
    available: boolean,
    error?: string | null
  }>,
  error?: string | null,
  fetchedAt: string
}
```

### `provider_model_list`

列出单个 Provider 可用的模型，每条模型包含可直接传给 `agent_create.provider` 的 `providerModel`。`readOnly: true` · 权限：`Group(observe)` · 跨主机：是 · 旧名：`list_models`。

| 参数 | 类型与约束 | 说明 |
| --- | --- | --- |
| `provider` (必填) | `string` (`minLength: 1`) | Provider ID（如 `codex`、`claude`、`omp`、`antigravity`）。 |
| `cwd` (可选) | `string` (`minLength: 1`) | 可选工作目录上下文；作用域调用不可用。 |
| `hostId` (可选) | `string` (`minLength: 1`) | 仅主机凭据可见：路由到指定主机。 |

```ts
// Output (structuredContent)
{
  provider: string,
  models?: Array<{
    provider: string,
    id: string,
    providerModel: string, // 形如 "<provider>/<id>"，原样用于 agent_create.provider
    label: string,
    aliases?: string[],
    isSelectable?: boolean,
    description?: string,
    isDefault?: boolean,
    contextWindowMaxTokens?: number,
    thinkingOptions?: Array<{ id: string, label: string, description?: string, isDefault?: boolean }>,
    defaultThinkingOptionId?: string,
    metadata?: Record<string, unknown>
  }>,
  error?: string | null,
  fetchedAt: string
}
```

### `provider_usage_get`

查询账号原生额度池与目标模型健康状态（委托子任务前使用；不自动改选模型）。`readOnly: true` · 权限：`Group(observe)` · 跨主机：否。

| 参数 | 类型与约束 | 说明 |
| --- | --- | --- |
| `provider` (必填) | `string` (`minLength: 1`) | Provider ID。 |
| `model` (可选) | `string` (`minLength: 1`) | `provider_model_list` 返回的精确模型 `id`。 |
| `cwd` (可选) | `string` (`minLength: 1`) | 查询目录；省略时取调用者目录或 daemon 默认目录；作用域调用不可用。 |

```ts
// Output (structuredContent)
{
  provider: string,
  model: string | null,
  cwd: string,
  scope: "workspace" | "live_agent",
  mapping: {
    status: "known" | "unknown",
    poolIds: string[],
    source: string | null
  },
  health: {
    status: "available" | "limited" | "error" | "unknown",
    reason: string | null
  },
  fetchedAt: string | null,
  freshness: {
    status: "fresh" | "stale" | "unknown",
    ageSeconds: number | null,
    nextRefreshAt: string | null
  },
  pools: Array<{
    id: string,
    label: string | null,
    modelIds: string[],
    mappingSource: string | null,
    health: { status: "available" | "limited" | "error" | "unknown", reason: string | null },
    windows: Array<{
      id: string | null,
      label: string | null,
      unit: "percent" | "unknown",
      total: 100 | null,
      absoluteTotal: null,
      remaining: number | null,
      resetsAt: string | null,
      consumptionRate: {
        perHour: number | null,
        unit: "percentage_points",
        sampledFrom: string | null,
        sampledTo: string | null
      }
    }>
  }>,
  unmappedWindows: Array<Record<string, unknown>> // 结构同 pools[].windows[]
}
```

### `provider_get`

检查指定 Provider 的可用模式与草稿功能项（features）。`readOnly: true` · 权限：`Group(observe)` · 跨主机：否 · 旧名：`inspect_provider`。

| 参数 | 类型与约束 | 说明 |
| --- | --- | --- |
| `provider` (必填) | `string` (`minLength: 1`) | Provider ID 或 `provider/model`。 |
| `cwd` (可选) | `string` (`minLength: 1`) | 目录上下文；省略时继承调用者目录；作用域调用不可用。 |
| `settings` (可选) | `object` | 闭合草稿设置：可含 `modeId` (`string`, `minLength: 1`)、`model` (`string \| null`)、`thinkingOptionId` (`string \| null`)、`features` (`object`)。 |

```ts
// Output (structuredContent)
{
  provider: string,
  modes: Array<{
    id: string,
    label: string,
    description?: string,
    icon?: string,
    colorTier?: string
  }> | null,
  selectedModel: string | null,
  features: Array<{
    type: "toggle" | "select",
    id: string,
    label: string,
    description?: string,
    tooltip?: string,
    icon?: string,
    value: boolean | string | null,
    options?: Array<{ id: string, label: string, description?: string, isDefault?: boolean }>
  }> | null
}
```

### `profile_list`

读取已保存的 Agent Profile（含备注和启动参数），未配置时返回空数组。无必选参数。`readOnly: true` · 权限：`Group(observe)` · 跨主机：是 · 旧名：`list_profiles`。

| 参数 | 类型与约束 | 说明 |
| --- | --- | --- |
| `hostId` (可选) | `string` (`minLength: 1`) | 仅主机凭据可见：读取指定主机保存的 Profile。 |

```ts
// Output (structuredContent)
{
  profiles: Array<{
    id: string,
    name: string,
    icon?: string,
    color?: string,
    provider: string,
    model?: string,
    modeId?: string,
    thinkingOptionId?: string,
    featureValues?: Record<string, unknown>,
    notes?: string
  }>
}
```

## 权限审批工具

### `permission_list`

列出当前可达且活跃的非内部 Agent（含原生 observed 子代理）的所有待审批权限请求。无输入参数（`{}`）。`readOnly: true` · 权限：`Group(observe)` · 跨主机：否 · 旧名：`list_pending_permissions`。

```ts
// Output (structuredContent)
{
  permissions: Array<{
    agentId: string,            // 负责答复的根 writer Agent ID
    requestingAgentId?: string, // 仅 observed 原生子代理发起请求时出现
    request: Record<string, unknown> // 原生权限请求对象（含 id、选项等）
  }>
}
```

### `permission_respond`

以原生响应负载答复待审批权限请求。`readOnly: false` · 权限：`HostOnly` · 跨主机：否 · 旧名：`respond_to_permission`。

| 参数 | 类型与约束 | 说明 |
| --- | --- | --- |
| `agentId` (必填) | `string` (`minLength: 1`) | 来自 `permission_list` 的根 Agent ID。 |
| `requestId` (必填) | `string` (`minLength: 1`) | 待审批请求的 `request.id`。 |
| `response` (必填) | `object` | 原生权限答复对象（如 `{ "behavior": "allow" }` 或包含 `selectedActionId`）。 |
| `requestingAgentId` (可选) | `string` (`minLength: 1`) | 当审批条目来自 observed 子代理时原样回传。 |

```ts
// Output (structuredContent)
{
  agentId: string,
  requestId: string,
  resolution: Record<string, unknown>
}
```

## Workspace 记事本工具

每个 Workspace 对应一份位于 daemon 数据目录下的共享 Markdown 文件（`<data-dir>/notepads/<workspaceId>/notepad.md`）。写入不会唤醒 Agent。

### `notepad_read`

分页读取 Workspace 记事本内容、字符数、版本修订号与文件路径。`readOnly: true` · 权限：`Group(observe)` · 跨主机：否。

| 参数 | 类型与约束 | 说明 |
| --- | --- | --- |
| `workspaceId` (可选) | `string` (`minLength: 1`) | 目标 Workspace；省略时按 `X-Ait-Agent-Id` 或作用域凭据继承，无调用者身份时必填。 |
| `offset` (可选) | `integer` (`>= 0`) | 起始字符偏移（按 Unicode 标量值计数），默认 `0`。 |
| `limit` (可选) | `integer` (`1..8000`) | 单页最大字符数，默认 `4000`。 |

```ts
// Output (structuredContent)
{
  workspaceId: string,
  path: string,
  revision: string,
  text: string,
  chars: number,
  nextOffset: number | null, // 无后续内容时为 null
  updatedAt: string | null
}
```

### `notepad_write`

写入 Workspace 记事本，单次写入后文件大小不超过 `262144` 字节。推荐 Agent 使用 `mode: "append"` 避免覆盖他人内容。`readOnly: false` · 权限：`Group(observe)` · 跨主机：否。

| 参数 | 类型与约束 | 说明 |
| --- | --- | --- |
| `text` (必填) | `string` (`maxLength: 262144`) | 写入的正文内容。 |
| `mode` (可选) | `"replace" \| "append"` | `append` 在末尾追加带作者与时间的区块（无需 `expected`）；`replace`（默认）覆盖全文。 |
| `expected` (可选) | `string` (`minLength: 1`) | `replace` 时的乐观锁版本号（记事本为空时可省略）；不匹配时返回 `accepted: false`。 |
| `workspaceId` (可选) | `string` (`minLength: 1`) | 目标 Workspace；省略时从调用者继承。 |

```ts
// Output (structuredContent)
{
  accepted: boolean,
  workspaceId: string,
  path?: string | null,
  revision: string, // 成功为新 revision；冲突时为当前 revision
  updatedAt?: string | null,
  error?: string | null
}
```

## 跨主机工具

### `host_list`

列出本机及同账号下其他在线/离线主机，以及当前是否可跨主机调用。无输入参数（`{}`）。`readOnly: true` · 权限：`HostOnly` · 跨主机：否。

```ts
// Output (structuredContent)
{
  accepting: boolean, // 本机当前是否接受其他主机调用
  hosts: Array<{
    hostId: string,   // 传入其他工具的 hostId 值
    name: string | null,
    hostname: string | null,
    platform: string | null,
    appVersion: string,
    state: "online" | "reconnecting" | "offline" | null,
    self: boolean,    // 本机始终排在第一位且 available: true
    available: boolean,
    reason?: "offline" | "unsupported" | "not_accepting" // 仅 available === false 时出现
  }>,
  note?: string       // 仅 Hub 不可达或无法列出其他主机时出现
}
```

## Workspace Bot 工具

仅对 Workspace Bot 自身会话（`BotOnly`）可见；主机凭据与普通 Agent 不会在 `tools/list` 中看到这些工具。

### `bot_overview`

返回总大小不超过 24 KiB 的 Workspace 有界概览，包含检出状态、Bot 管理的 Agent、待关注 Agent、定时任务、未读通知、打开工单、记忆与记事本摘要以及当前权限。无输入参数（`{}`）。`readOnly: true` · 权限：`BotOnly` · 跨主机：否 · 旧名：`workspace_overview`。

```ts
// Output (structuredContent)
{
  workspace: { id: string, branch: string | null, dirty: boolean | null },
  botAgents: Array<{
    id: string, title: string | null, provider: string,
    status: string, requiresAttention: boolean, updatedAt: string
  }>,
  otherAgents: {
    count: number,
    attention: Array<{ id: string, title: string | null, status: string, attentionReason: string | null }>
  },
  schedules: {
    bot: Array<{ id: string, name: string | null, status: string, nextRunAt: string | null, lastRunAt: string | null }>,
    otherCount: number
  },
  notifications: Array<Record<string, unknown>> | null, // 每项含 sequence, wake, read 及可用字段，长 summary 溢出为 SpilledText
  tickets: Array<{
    id: string,
    title: string,
    status: string,
    waiting: Record<string, unknown> | null,
    thisConversation: boolean,
    agents: Array<{ id: string, status: string | null, requiresAttention?: boolean }> | number,
    latestReport: Record<string, unknown> | null,
    updatedAt: string,
    read: string,
    restricted?: true,
    pulls?: Array<{ number: number, state: string, error: string | null }>
  }> | null,
  memory: { revision: string, bytes: number },
  notepad: { revision: string, chars: number } | null, // 受限外部对话为 null
  permissions: { groups: string[], modes: Record<string, string[]> },
  truncated: boolean,
  more?: {
    tickets: { read: "tickets" },
    notifications: { read: "notifications" },
    agents: { tool: "agent_list" },
    schedules: { tool: "schedule_list" }
  }
}
```

### `bot_memory_read`

读取 Workspace Bot 的长期记忆文本与版本号。无输入参数（`{}`）。`readOnly: true` · 权限：`BotOnly` · 跨主机：否。

```ts
// Output (structuredContent)
{
  text: string,
  revision: string
}
```

### `bot_memory_update`

以乐观锁替换 Workspace Bot 的长期记忆（上限 `32768` 字节）；版本号过期时返回引导式拒绝。`readOnly: false` · 权限：`BotOnly` · 跨主机：否。

| 参数 | 类型与约束 | 说明 |
| --- | --- | --- |
| `text` (必填) | `string` (`maxLength: 32768`) | 新的完整记忆文本。 |
| `expected` (必填) | `string` (`minLength: 1`) | 上一次 `bot_memory_read` 返回的 `revision`。 |

```ts
// Output (structuredContent)
{
  revision: string
}
```

### `bot_ticket_list`

列出 Bot 委派的工单摘要（打开工单在前）。非所有者外部对话看到的他人会话工单会折叠为受限摘要（`restricted: true`）。`readOnly: true` · 权限：`BotOnly` · 跨主机：否 · 旧名：`bot_tickets`。

| 参数 | 类型与约束 | 说明 |
| --- | --- | --- |
| `includeClosed` (可选) | `boolean` | 是否包含近期已关闭工单，默认 `false`。 |

```ts
// Output (structuredContent)
{
  tickets: Array<{
    id: string,
    title: string,
    status: "open" | "waiting" | "done" | "failed" | "cancelled",
    waiting: Record<string, unknown> | null,
    assignments?: Array<{ agentId: string, workspaceId: string, assignedAt: string }>,
    latestReport?: Record<string, unknown> | null,
    pulls?: Array<Record<string, unknown>>,
    createdAt?: string,
    updatedAt: string,
    closedAt: string | null,
    restricted?: true
  }>
}
```

### `bot_ticket_update`

更新工单状态、标题、备注、绑定 PR 或向受阻 Agent 转达用户答复。`outcome` 仅可与关闭状态（`done`/`failed`/`cancelled`）同用；`answer` 不可与 `status` 同用。`readOnly: false` · 权限：`BotOnly` · 跨主机：否。

| 参数 | 类型与约束 | 说明 |
| --- | --- | --- |
| `ticketId` (必填) | `string` (`minLength: 1`) | 目标工单 ID。 |
| `status` (可选) | `"open" \| "done" \| "failed" \| "cancelled"` | 打开/重开、结单或取消（`cancelled` 会停止跟踪 PR）。 |
| `outcome` (可选) | `string` (`minLength: 1`, `maxLength: 2048`) | 结单结果说明（需搭配关闭状态）。 |
| `title` (可选) | `string` (`minLength: 1`, `maxLength: 256`) | 重命名工单。 |
| `note` (可选) | `string` (`minLength: 1`, `maxLength: 2048`) | 追加备注。 |
| `answer` (可选) | `{ agentId: string (minLen 1), text: string (1..2048) }` | 回复工单当前等待的受阻 Agent（不可与 `status` 同用）。 |
| `pullRequest` (可选) | `string` (`minLength: 1`, `maxLength: 512`) | 关联本仓库的 PR 编号、`#编号` 或 URL（每工单最多 4 个，每 Workspace 最多 16 个）。 |

```ts
// Output (structuredContent)
{
  ticket: Record<string, unknown>, // 完整工单对象（含 request、reports、assignments、pulls 等）
  changed: boolean,
  delivered?: boolean // 仅传入 answer 时返回，表示是否已立即送达空闲 Agent
}
```

### `bot_read`

按资源路径分页回读 Bot 的工单、对话、轮次、通知或 Agent 记录。`readOnly: true` · 权限：`BotOnly` · 跨主机：否。

| 参数 | 类型与约束 | 说明 |
| --- | --- | --- |
| `resource` (必填) | `string` (`minLength: 1`, `maxLength: 512`) | 支持：`tickets`、`tickets/closed`、`ticket/<id>`、`ticket/<id>/reports`、`ticket/<id>/report/<n>`、`ticket/<id>/request`、`ticket/<id>/outcome`、`conversations`、`conversation/<id>`、`turn/<id>`、`turn/<id>/input`、`turn/<id>/message/<n>`、`notifications`、`notification/<sequence>`、`agent/<id>`。 |
| `offset` (可选) | `integer` (`>= 0`) | 列表起始项索引或文本起始字符偏移，默认 `0`。 |
| `limit` (可选) | `integer` (`1..8000`) | 列表页默认 `20`、最大 `50`；文本页默认 `4000`、最大 `8000`。 |

```ts
// Output (structuredContent) — 按资源类型返回以下三类结构之一：
// 1. 列表页（tickets / tickets/closed / ticket/<id>/reports / conversations / notifications）
{
  resource: string,
  items: Array<Record<string, unknown>>,
  nextOffset: number | null
}
// 2. 文本页（ticket/<id>/request / ticket/<id>/outcome / turn/<id>/input / turn/<id>/message/<n>；report/<n> 另附 sequence/at/source/kind/agentId/status）
{
  resource: string,
  text: string,
  offset: number,
  chars: number,
  nextOffset: number | null
}
// 3. 对象详情页（ticket/<id> / conversation/<id> / turn/<id> / notification/<sequence> / agent/<id>）
//    始终包含 resource 字段；长文本字段按 SpilledText 截断；ticket/<id> 的 assignments 会合并实时 Agent 状态（title, status, requiresAttention, archived）
```

## 工单汇报工具

仅对归属某个 Bot 工单的子树 Agent（带 daemon 写入的 `ait.bot.ticket` 标签，`Worker`）可见；工单与 Agent 身份从凭据自动解析。

### `ticket_report`

向指派任务的 Workspace Bot 汇报进展、阻塞提问或结果。`blocked`、`done`、`failed` 会唤醒 Bot，`progress` 仅记录；不结束当前 Agent 轮次。`readOnly: false` · 权限：`Worker` · 跨主机：否 · 旧名：`report_progress`。

| 参数 | 类型与约束 | 说明 |
| --- | --- | --- |
| `kind` (必填) | `"progress" \| "blocked" \| "done" \| "failed"` | 汇报类型。 |
| `text` (必填) | `string` (`minLength: 1`, `maxLength: 2048`) | 汇报正文。 |
| `question` (可选) | `string` (`minLength: 1`, `maxLength: 512`) | 仅 `kind === "blocked"` 时允许：向用户提出的具体问题。 |
| `pullRequest` (可选) | `string` (`minLength: 1`, `maxLength: 512`) | 关联的 PR 编号、`#编号` 或 URL，绑定后由 Ait 持续跟踪评审与检查状态。 |

```ts
// Output (structuredContent)
{
  ticketId: string,
  ticketStatus: "open" | "waiting" | "done" | "failed" | "cancelled"
}
```

### `ticket_read`

分页读取当前 Agent 所工作工单的原始需求、结果、同工单其他 Agent 的实时状态及汇报历史。`readOnly: true` · 权限：`Worker` · 跨主机：否。

| 参数 | 类型与约束 | 说明 |
| --- | --- | --- |
| `resource` (可选) | `string` (`minLength: 1`, `maxLength: 512`) | 默认 `"ticket"`；另支持 `ticket/reports`、`ticket/report/<n>`、`ticket/request`、`ticket/outcome`。 |
| `offset` (可选) | `integer` (`>= 0`) | 列表起始项或文本起始字符偏移，默认 `0`。 |
| `limit` (可选) | `integer` (`1..8000`) | 列表页默认 `20`、最大 `50`；文本页默认 `4000`、最大 `8000`。 |

```ts
// Output (structuredContent) — 与 bot_read 的对应工单资源格式一致：
// - resource = "ticket"：工单详情对象（含 resource, id, title, status, waiting, request, outcome, assignments[合并实时 Agent 状态], reports{items, nextOffset, read}）
// - resource = "ticket/reports"：{ resource, items, nextOffset }
// - resource = "ticket/report/<n>"：{ resource, text, offset, chars, nextOffset, sequence, at, source, kind, agentId, status }
// - resource = "ticket/request" | "ticket/outcome"：{ resource, text, offset, chars, nextOffset }
```
