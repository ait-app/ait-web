---
title: MCP tool reference
description: Input parameters, output schemas, access boundaries, and cross-host rules for all 54 Ait daemon MCP tools.
lang: en
slug: mcp-reference
group: reference
order: 6.2
---

This reference documents the input schemas, `structuredContent` output shapes, access boundaries, and cross-host routing rules for all 54 MCP tools exposed by the Ait daemon at `/mcp/agents` (and the optional Unix domain socket). For setup and connection steps, see [Agent tools and skills](/en/docs/agent-tools/) and [Configuration](/en/docs/configuration/#connect-an-mcp-client).

> Verified against Ait `main` source (commit `f47855660`). `provider_usage_get`, `agent_list.level`, compact agent snapshots on `agent_create` / `agent_get` / `agent_wait`, `permission_respond.requestingAgentId`, `providerModel` on `provider_model_list`, and next-turn mode receipts on `agent_update` landed on `main` after `v0.3.2`. Always check `tools/list` on your running daemon for exact runtime availability.

## Protocol and common response envelope

The Ait daemon serves a stateless Streamable HTTP MCP endpoint at `POST /mcp/agents`, supporting `MCP-Protocol-Version` values `2025-03-26`, `2025-06-18`, and `2025-11-25`. Maximum message size is 1 MiB, and each tool call has a 60-second timeout (a Bot-scoped `agent_create` continues finishing its ticket bookkeeping in the background for up to 300 seconds if the caller times out).

### Tool result envelope

Every completed `tools/call` returns a JSON object:

```ts
// Standard result or business rejection
{
  content: [{ type: "text", text: string }], // JSON-serialized string of structuredContent
  structuredContent: Record<string, unknown>,
  isError: boolean // true when structuredContent.error != null, success === false, or accepted === false
}

// Execution-layer error (scope refusal, guided refusal, unavailable service; no structuredContent)
{
  content: [{ type: "text", text: string }],
  isError: true
}
```

Protocol and schema validation failures return a JSON-RPC `error: { code, message }`: `-32700` (parse error), `-32600` (invalid request), `-32601` (unknown method), `-32602` (unknown or unavailable tool, input schema mismatch, missing `provider/model` in `agent_create`, `cwd` supplied by a scoped caller, or mismatched `X-Ait-Agent-Id`), `-32000` (call permit budget exhausted or server draining), and `-32603` (internal execution failure).

### Dynamic schemas and access boundaries

Every tool's `inputSchema` is a closed object (`additionalProperties: false`) adjusted dynamically per caller credential:

- **Host credentials (`Host`)**: Sees all `HostOnly` and `Group(...)` tools; does not see `BotOnly` or `Worker` tools. On the 13 cross-host tools (marked `Cross-host: yes`), the daemon dynamically adds an optional `hostId` (`string`, `minLength: 1`) argument.
- **Workspace Bot sessions (`BotOnly` + granted groups)**: Sees only granted tool groups and `bot_*` tools. `cwd` is removed from every schema (passing it returns `-32602`). Only Bot sessions see `ticketId` on `agent_create`.
- **Bot subtree / worker agents (`Worker` + granted groups)**: Sees only granted tool groups, plus `ticket_*` tools when assigned to a ticket. `cwd` is removed and `hostId` is not offered.
- **Annotations**: Every tool declares `openWorldHint: false`; `readOnlyHint` and `destructiveHint` are noted per tool below.
- **Retired aliases**: Pre-`0.2.23` tool names (such as `create_agent` and `list_schedules`) are omitted from `tools/list` but still accepted by `tools/call` with retired argument names rewritten; applicable aliases are noted under each tool.

### Cross-host routing responses

When a host-credential caller passes a non-local `hostId` to a cross-host tool, the daemon forwards the call over the account Hub (55-second deadline). On success, the target host's result is returned with `hostId: string` added to `structuredContent`. On routing failure, `isError` is `true` and `structuredContent` is:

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
  remoteCode?: number // present only when code === "host_rejected"
}
```

> When the target host returns an ordinary tool-level business error (such as missing `workspaceId`, passing `cwd`, or using a reserved label), `isError` is `true` and `structuredContent` carries only the target's payload plus `hostId` (without `code`).

## Shared output types

The per-tool output schemas below reference these recurring types:

```ts
// Compact agent directory entry (10 fields; omits mode, capability, and model option catalogs)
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

// Compact single-agent snapshot (AgentEntry + 9 fields)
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

// Receipt for next-turn agent configuration or mode changes
type AgentConfigReceipt = {
  agentId: string;
  accepted: boolean;
  error: string | null;
  notice?: { type: "info" | "warning" | "error"; message: string } | null;
  appliesTo?: "next_turn" | null;
  configuredModeId?: string | null;
  nativeModeId?: string | null;
};

// Workspace descriptor (primary fields)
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

// Workspace script and recorded run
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
  output: string | null; // bounded output (first 16 KiB + last 48 KiB); null on wait timeout
  outputBytes: number;
  truncated: boolean;
};

// Managed terminal descriptor
type TerminalInfo = {
  id: string;
  name: string;
  cwd: string;
  workspaceId?: string;
  title?: string;
  activity?: Record<string, unknown> | null;
};

// Schedules and run records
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

// Truncated Bot text pointer
type SpilledText = string | { preview: string; chars: number; read: string };
```

## Agent tools

### `agent_create`

Create and start an agent, returning after initial prompt admission. `readOnly: false` · Access: `Group(agents)` · Cross-host: yes · Alias: `create_agent`.

| Parameter | Type & constraints | Notes |
| --- | --- | --- |
| `provider` (required) | `string` (`minLength: 1`) | Must be a `provider/model` pair; copy `providerModel` verbatim from `provider_model_list`. |
| `title` (required) | `string` (`minLength: 1`, `maxLength: 60`) | Agent display title. |
| `initialPrompt` (required) | `string` (`minLength: 1`) | Initial prompt sent upon startup. |
| `cwd` (optional) | `string` (`minLength: 1`) | Working directory for external callers; omitted for scoped callers and rejected cross-host. |
| `workspaceId` (optional) | `string` (`minLength: 1`) | Target workspace; inherited from `X-Ait-Agent-Id` when omitted. Required cross-host. |
| `settings` (optional) | `object` | Closed object with optional `modeId` (`string`, `minLength: 1`), `thinkingOptionId` (`string \| null`), `features` (`object`). |
| `labels` (optional) | `Record<string, string>` | Custom labels; host callers cannot write `ait.bot.*` / `ait.parent.*`, scoped callers cannot write any `ait.*`. |
| `idempotencyKey` (optional) | `string` (`minLength: 1`) | Reuse verbatim on retries. |
| `autoArchive` (optional) | `boolean` | Automatically archive when finished. |
| `ticketId` (optional) | `string` (`minLength: 1`) | Workspace Bot sessions only: join an open ticket instead of opening a new one. |
| `hostId` (optional) | `string` (`minLength: 1`) | Host credentials only: route execution to another online host. |

```ts
// Output (structuredContent)
{
  agentId: string | null,
  agent: AgentEntry | null, // null during an idempotent replay before the agent is ready
  error: string | null,
  phase: string | null,     // creation phase, e.g. "completed"
  status?: string,          // omitted on idempotent replay
  outcomeUnknown?: boolean, // true if a failed attempt may have left an agent behind
  ticketId?: string         // present when created by a Bot or ticket-assigned subtree agent
}
```

### `agent_prompt`

Admit a new prompt for an existing agent and return immediately. `readOnly: false` · Access: `Group(agents)` · Cross-host: yes · Alias: `send_agent_prompt`.

| Parameter | Type & constraints | Notes |
| --- | --- | --- |
| `agentId` (required) | `string` (`minLength: 1`) | Target agent ID. |
| `prompt` (required) | `string` (`minLength: 1`) | Prompt text to send. |
| `activeTurnBehavior` (optional) | `"interrupt" \| "steer"` | Behavior when the agent is already running a turn. |
| `messageId` (optional) | `string` (`minLength: 1`) | Deduplication ID reused on retries. |
| `hostId` (optional) | `string` (`minLength: 1`) | Host credentials only: route to another host. |

```ts
// Output (structuredContent)
{
  agentId: string,
  accepted: boolean,
  error: string | null,
  ticketNote?: string // Bot sessions only: note if a closed ticket could not reopen due to the open-ticket limit
}
```

### `agent_get`

Read an agent's current status and compact snapshot. `readOnly: true` · Access: `Group(observe)` · Cross-host: yes · Alias: `get_agent_status`.

| Parameter | Type & constraints | Notes |
| --- | --- | --- |
| `agentId` (required) | `string` (`minLength: 1`) | Target agent ID. |
| `hostId` (optional) | `string` (`minLength: 1`) | Host credentials only: route to another host. |

```ts
// Output (structuredContent)
{
  status: "initializing" | "idle" | "running" | "error" | "closed",
  snapshot: AgentDetail
}
```

### `agent_activity_read`

Read a bounded recent timeline with JSON-serialized text for model-visible results. `readOnly: true` · Access: `Group(observe)` · Cross-host: yes · Alias: `get_agent_activity`.

| Parameter | Type & constraints | Notes |
| --- | --- | --- |
| `agentId` (required) | `string` (`minLength: 1`) | Target agent ID. |
| `limit` (optional) | `integer` (`1..200`) | Number of trailing timeline entries; defaults to `20`. |
| `hostId` (optional) | `string` (`minLength: 1`) | Host credentials only: route to another host. |

```ts
// Output (structuredContent)
{
  agentId: string,
  status: string,
  updatedAt: string,
  updateCount: number,
  currentModeId: string | null,
  content: string, // newline-joined JSON strings of items
  items: Array<Record<string, unknown>>
}
```

### `agent_list`

List compact agent snapshots, newest first; internal Bot sessions remain private. `readOnly: true` · Access: `Group(observe)` · Cross-host: yes · Alias: `list_agents`.

| Parameter | Type & constraints | Notes |
| --- | --- | --- |
| `level` (optional) | `"workspace" \| "project" \| "host"` | Scope around caller `X-Ait-Agent-Id`. Defaults to `workspace` with a caller, or `host` without one (`workspace`/`project` rejected without caller). |
| `includeArchived` (optional) | `boolean` | Include archived agents; defaults to `false`. |
| `statuses` (optional) | `Array<"initializing" \| "idle" \| "running" \| "error" \| "closed">` | Filter by status. |
| `limit` (optional) | `integer` (`1..200`) | Page size; defaults to `50`. |
| `cursor` (optional) | `string` (`minLength: 1`) | Continuation token from `nextCursor`. |
| `hostId` (optional) | `string` (`minLength: 1`) | Host credentials only: lists at `host` level on the target host. |

```ts
// Output (structuredContent)
{
  agents: AgentEntry[],
  nextCursor: string | null,
  truncated?: boolean // present only for restricted external conversations (reads newest 200 and filters; nextCursor is null)
}
```

### `agent_wait`

Wait for an agent run to settle (`idle`, `error`, or `permission`). A timeout does not cancel execution. `readOnly: true` · Access: `Group(observe)` · Cross-host: yes · Alias: `wait_for_agent`.

| Parameter | Type & constraints | Notes |
| --- | --- | --- |
| `agentId` (required) | `string` (`minLength: 1`) | Target agent ID. |
| `timeoutMs` (optional) | `integer` (`1..45000`) | Wait duration in milliseconds; defaults to `30000`. |
| `hostId` (optional) | `string` (`minLength: 1`) | Host credentials only: route to another host. |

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

Update an agent's title, labels, and next-turn runtime settings (at least one of `title`, `labels`, or `settings` must be provided). `readOnly: false` · Access: `Group(agents)` · Cross-host: no · Alias: `update_agent` (`name` → `title`).

| Parameter | Type & constraints | Notes |
| --- | --- | --- |
| `agentId` (required) | `string` (`minLength: 1`) | Target agent ID. |
| `title` (optional) | `string` (`minLength: 1`) | New display title. |
| `labels` (optional) | `Record<string, string>` | Updated labels (subject to reserved prefix rules). |
| `settings` (optional) | `object` | Closed object with optional `modeId` (`string`, `minLength: 1`), `model` (`string \| null`), `thinkingOptionId` (`string \| null`), `features` (`object`); takes effect on the next turn. |

```ts
// Output (structuredContent)
// 1. settings only (or when settings is rejected): AgentConfigReceipt
// 2. title / labels only:
{
  agentId: string,
  accepted: boolean,
  error: string | null,
  notice?: { type: "info" | "warning" | "error"; message: string } | null
}
// 3. settings combined with title / labels: metadata result plus preserved configuration receipt
{
  agentId?: string,
  accepted: boolean,
  error: string | null,
  configuration: AgentConfigReceipt // retained even if the metadata update fails
}
```

### `agent_mode_set`

Select a provider mode for an existing agent. `readOnly: false` · Access: `Group(agents)` · Cross-host: no · Alias: `set_agent_mode`.

| Parameter | Type & constraints | Notes |
| --- | --- | --- |
| `agentId` (required) | `string` (`minLength: 1`) | Target agent ID. |
| `modeId` (required) | `string` (`minLength: 1`) | Target provider mode ID (must satisfy Bot mode caps when scoped). |

```ts
// Output (structuredContent)
AgentConfigReceipt
```

### `agent_cancel`

Cancel the active turn while keeping the agent alive. `readOnly: false` · Access: `Group(stop)` · Cross-host: yes · Alias: `cancel_agent`.

| Parameter | Type & constraints | Notes |
| --- | --- | --- |
| `agentId` (required) | `string` (`minLength: 1`) | Target agent ID. |
| `hostId` (optional) | `string` (`minLength: 1`) | Host credentials only: route to another host. |

```ts
// Output (structuredContent)
{
  agentId: string,
  agent: Record<string, unknown> | null, // post-cancel agent snapshot
  error: string | null
}
```

### `agent_archive`

Archive an agent and close its native session while retaining durable history. `readOnly: false` · `destructive: true` · Access: `Group(stop)` · Cross-host: yes · Aliases: `archive_agent`, `kill_agent`.

| Parameter | Type & constraints | Notes |
| --- | --- | --- |
| `agentId` (required) | `string` (`minLength: 1`) | Target agent ID. |
| `hostId` (optional) | `string` (`minLength: 1`) | Host credentials only: route to another host. |

```ts
// Output (structuredContent)
{
  agentId: string,
  archivedAt: string
}
```

## Workspace tools

### `workspace_create`

Create a workspace from an existing directory or an isolated managed worktree / sandboxed worktree (confining agent writes to the worktree on macOS and on Linux with `bubblewrap >= 0.8.0` and unprivileged user namespaces). `readOnly: false` · Access: `HostOnly` · Cross-host: yes · Alias: `create_workspace`.

| Parameter | Type & constraints | Notes |
| --- | --- | --- |
| `isolation` (required) | `"local" \| "worktree" \| "sandboxed-worktree"` | Isolation mode; `local` rejects all worktree-specific options. |
| `path` (optional) | `string` (`minLength: 1`) | Directory or repo path; inherited from caller `cwd` when omitted. Cross-host requires `path` or `projectId`. |
| `projectId` (optional) | `string` (`minLength: 1`) | Existing project ID. |
| `title` (optional) | `string` (`minLength: 1`) | Custom workspace title. |
| `mode` (optional) | `"branch-off" \| "checkout-branch" \| "checkout-pr"` | Worktree mode; defaults to `branch-off`. |
| `worktreeSlug` (optional) | `string` (`minLength: 1`) | Worktree directory slug. |
| `branchName` (optional) | `string` (`minLength: 1`) | New branch name for `branch-off`. |
| `baseBranch` (optional) | `string` (`minLength: 1`) | Base branch for `branch-off`. |
| `branch` (optional) | `string` (`minLength: 1`) | Required for `checkout-branch`: branch ref to check out. |
| `prNumber` (optional) | `integer` (`>= 1`) | Required for `checkout-pr`: PR / MR number. |
| `forge` (optional) | `string` (`minLength: 1`) | Optional forge identifier for `checkout-pr` (defaults to GitHub PR). |
| `idempotencyKey` (optional) | `string` (`minLength: 1`) | Reuse on retries. |
| `hostId` (optional) | `string` (`minLength: 1`) | Host credentials only: route to another host. |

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

List active workspace descriptors and directories. `readOnly: true` · Access: `HostOnly` · Cross-host: yes · Alias: `list_workspaces`.

| Parameter | Type & constraints | Notes |
| --- | --- | --- |
| `limit` (optional) | `integer` (`1..200`) | Page size; defaults to `50`. |
| `cursor` (optional) | `string` (`minLength: 1`) | Continuation token. |
| `hostId` (optional) | `string` (`minLength: 1`) | Host credentials only: route to another host. |

```ts
// Output (structuredContent)
{
  workspaces: WorkspaceDescriptor[],
  nextCursor: string | null
}
```

### `workspace_rename`

Rename a workspace. `readOnly: false` · Access: `HostOnly` · Cross-host: no · Alias: `rename_workspace`.

| Parameter | Type & constraints | Notes |
| --- | --- | --- |
| `title` (required) | `string` (`minLength: 1`) | New workspace title. |
| `workspaceId` (optional) | `string` (`minLength: 1`) | Target workspace; inherited from `X-Ait-Agent-Id` when omitted. |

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

Archive a workspace, retiring its agents, scripts, and terminals and removing an owned worktree. `readOnly: false` · `destructive: true` · Access: `HostOnly` · Cross-host: no · Alias: `archive_workspace`.

| Parameter | Type & constraints | Notes |
| --- | --- | --- |
| `workspaceId` (required) | `string` (`minLength: 1`) | Target workspace ID. |

```ts
// Output (structuredContent)
{
  workspaceId: string,
  archivedAt: string | null,
  error: string | null
}
```

## Script tools

### `script_list`

Read configured workspace scripts from `ait.json` and their current lifecycle metadata. `readOnly: true` · Access: `Group(observe)` · Cross-host: no · Alias: `list_workspace_scripts`.

| Parameter | Type & constraints | Notes |
| --- | --- | --- |
| `workspaceId` (required) | `string` (`minLength: 1`) | Target workspace ID. |

```ts
// Output (structuredContent)
{
  workspaceId: string,
  scripts: WorkspaceScript[],
  error: string | null
}
```

### `script_start`

Start a configured workspace script and record a run, returning `script.runId` for `script_run_wait`. `readOnly: false` · Access: `Group(scripts)` · Cross-host: no · Alias: `start_workspace_script`.

| Parameter | Type & constraints | Notes |
| --- | --- | --- |
| `workspaceId` (required) | `string` (`minLength: 1`) | Target workspace ID. |
| `scriptName` (required) | `string` (`minLength: 1`) | Exact key under `scripts` in `ait.json`. |
| `args` (optional) | `string[]` (item `maxLength: 4096`) | Positional arguments (`"$@"`), accepted only when `acceptsArgs` is enabled. |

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

Stop a running workspace script and its supervised terminal. `readOnly: false` · Access: `Group(scripts)` · Cross-host: no · Alias: `stop_workspace_script`.

| Parameter | Type & constraints | Notes |
| --- | --- | --- |
| `workspaceId` (required) | `string` (`minLength: 1`) | Target workspace ID. |
| `scriptName` (required) | `string` (`minLength: 1`) | Script key name. |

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

Read one recorded script run by `runId` or the latest run of `scriptName` (provide at least one; `runId` takes precedence). `readOnly: true` · Access: `Group(observe)` · Cross-host: no · Alias: `get_workspace_script_run`.

| Parameter | Type & constraints | Notes |
| --- | --- | --- |
| `workspaceId` (required) | `string` (`minLength: 1`) | Target workspace ID. |
| `runId` (optional) | `string` (`minLength: 1`) | Specific run ID. |
| `scriptName` (optional) | `string` (`minLength: 1`) | Selects the latest run of this script when `runId` is omitted. |

```ts
// Output (structuredContent)
{
  workspaceId: string,
  run: WorkspaceScriptRun | null,
  error: string | null
}
```

### `script_run_wait`

Wait for a workspace script run to finish. On timeout, the run continues and `run.output` is `null`. `readOnly: true` · Access: `Group(observe)` · Cross-host: no · Alias: `wait_for_workspace_script`.

| Parameter | Type & constraints | Notes |
| --- | --- | --- |
| `workspaceId` (required) | `string` (`minLength: 1`) | Target workspace ID. |
| `runId` (required) | `string` (`minLength: 1`) | Run ID from `script_start`. |
| `timeoutMs` (optional) | `integer` (`1..45000`) | Wait limit in milliseconds; defaults to `30000`. |

```ts
// Output (structuredContent)
{
  workspaceId: string,
  run: WorkspaceScriptRun | null,
  timedOut?: boolean,
  error: string | null
}
```

## Terminal tools

### `terminal_list`

List managed terminals, optionally filtered by working directory or workspace. `readOnly: true` · Access: `Group(observe)` · Cross-host: no · Alias: `list_terminals`.

| Parameter | Type & constraints | Notes |
| --- | --- | --- |
| `cwd` (optional) | `string` (`minLength: 1`) | Filter by directory; omitted for scoped callers. |
| `workspaceId` (optional) | `string` (`minLength: 1`) | Filter by workspace ID. |

```ts
// Output (structuredContent)
{
  cwd?: string,
  terminals: TerminalInfo[]
}
```

### `terminal_create`

Create a managed PTY in a workspace or directory. `readOnly: false` · Access: `Group(terminals)` · Cross-host: no · Alias: `create_terminal`.

| Parameter | Type & constraints | Notes |
| --- | --- | --- |
| `cwd` (optional) | `string` (`minLength: 1`) | Working directory; inherited from `workspaceId` or caller when omitted. Omitted for scoped callers. |
| `workspaceId` (optional) | `string` (`minLength: 1`) | Target workspace ID. |
| `name` (optional) | `string` (`minLength: 1`) | Terminal label. |
| `command` (optional) | `string` (`minLength: 1`) | Command to launch; defaults to the login shell. |
| `args` (optional) | `string[]` | Arguments passed to `command`. |

```ts
// Output (structuredContent)
{
  terminal: TerminalInfo | null,
  error: string | null
}
```

### `terminal_kill`

Terminate a managed PTY. `readOnly: false` · `destructive: true` · Access: `Group(terminals)` · Cross-host: no · Alias: `kill_terminal`.

| Parameter | Type & constraints | Notes |
| --- | --- | --- |
| `terminalId` (required) | `string` (`minLength: 1`) | Target terminal ID. |

```ts
// Output (structuredContent)
{
  terminalId: string,
  success: boolean
}
```

### `terminal_capture`

Capture rendered terminal lines without ANSI escape sequences. `readOnly: true` · Access: `Group(terminals)` · Cross-host: no · Alias: `capture_terminal`.

| Parameter | Type & constraints | Notes |
| --- | --- | --- |
| `terminalId` (required) | `string` (`minLength: 1`) | Target terminal ID. |
| `start` (optional) | `integer` | Inclusive start line offset (negative offsets allowed). |
| `end` (optional) | `integer` | Inclusive end line offset (negative offsets allowed). |
| `stripAnsi` (optional) | `boolean` | Strip ANSI escapes (output has no ANSI by default). |
| `scrollback` (optional) | `boolean` | When `true`, captures from line `0` of scrollback (overrides `start`). |

```ts
// Output (structuredContent)
{
  terminalId: string,
  lines: string[],
  totalLines: number
}
```

### `terminal_send`

Send literal text or a key token to a terminal. `readOnly: false` · Access: `Group(terminals)` · Cross-host: no · Alias: `send_terminal_keys`.

| Parameter | Type & constraints | Notes |
| --- | --- | --- |
| `terminalId` (required) | `string` (`minLength: 1`) | Target terminal ID. |
| `keys` (required) | `string` | Text or key token: `Enter`, `Tab`, `Escape`, `Space`, `BSpace`, `C-c`, `C-d`, `C-z`, `C-l`, `C-a`, `C-e`. |
| `literal` (optional) | `boolean` | When `true`, sends `keys` verbatim without token translation. |

```ts
// Output (structuredContent)
{
  success: true
}
```

## Schedule tools

Schedule tools operate exclusively on `new-agent` schedules (never heartbeats).

### `schedule_create`

Create a workspace-owned cron schedule that launches a new agent on each run. `readOnly: false` · Access: `Group(schedules)` · Cross-host: no · Alias: `create_schedule`.

| Parameter | Type & constraints | Notes |
| --- | --- | --- |
| `prompt` (required) | `string` (`minLength: 1`) | Task prompt sent on each run. |
| `cron` (required) | `string` (`minLength: 1`) | Standard cron expression. |
| `workspaceId` (optional) | `string` (`minLength: 1`) | Owning workspace; defaults to caller workspace. |
| `provider` (optional) | `string` (`minLength: 1`) | Provider or `provider/model`; defaults to caller provider. |
| `cwd` (optional) | `string` (`minLength: 1`) | Working directory; omitted for scoped callers. |
| `timezone` (optional) | `string` (`minLength: 1`) | IANA timezone; defaults to `UTC`. |
| `name` (optional) | `string` (`minLength: 1`) | Schedule display name. |
| `maxRuns` (optional) | `integer` (`>= 1`) | Maximum number of executions. |
| `expiresIn` (optional) | `string` (`minLength: 1`) | Relative expiry duration (`s`/`m`/`h` units or plain seconds). |
| `runOnCreate` (optional) | `boolean` | Trigger one immediate run upon creation. |

```ts
// Output (structuredContent)
{
  schedule: ScheduleSummary | null,
  error: string | null
}
```

### `schedule_list`

List all `new-agent` schedules (excluding heartbeats). No parameters (`{}`). `readOnly: true` · Access: `Group(observe)` · Cross-host: no · Alias: `list_schedules`.

```ts
// Output (structuredContent)
{
  schedules: ScheduleSummary[],
  error: string | null
}
```

### `schedule_get`

Inspect a `new-agent` schedule and its recorded run history. `readOnly: true` · Access: `Group(observe)` · Cross-host: no · Alias: `inspect_schedule` (`id` → `scheduleId`).

| Parameter | Type & constraints | Notes |
| --- | --- | --- |
| `scheduleId` (required) | `string` (`minLength: 1`) | Schedule ID. |

```ts
// Output (structuredContent)
{
  schedule: StoredSchedule | null,
  error: string | null
}
```

### `schedule_update`

Update settings for a `new-agent` schedule (workspace ownership stays fixed). `every` and `cron` are mutually exclusive; `expiresIn` and `clearExpires` are mutually exclusive; `timezone` is valid only with `cron`. `readOnly: false` · Access: `Group(schedules)` · Cross-host: no · Alias: `update_schedule` (`id` → `scheduleId`, `mode` → `modeId`).

| Parameter | Type & constraints | Notes |
| --- | --- | --- |
| `scheduleId` (required) | `string` (`minLength: 1`) | Schedule ID. |
| `name` (optional) | `string \| null` | New name, or `null` to clear. |
| `prompt` (optional) | `string` (`minLength: 1`) | Updated prompt. |
| `cron` (optional) | `string` (`minLength: 1`) | Switch to cron cadence. |
| `every` (optional) | `string` (`minLength: 1`) | Switch to fixed interval (`s`/`m`/`h` or seconds). |
| `timezone` (optional) | `string` (`minLength: 1`) | Timezone paired with `cron`. |
| `maxRuns` (optional) | `integer \| null` (`>= 1`) | Run cap, or `null` to clear. |
| `provider` (optional) | `string` (`minLength: 1`) | Provider or `provider/model`. |
| `model` (optional) | `string \| null` | Explicit model override or `null` (must not conflict with `provider`). |
| `modeId` (optional) | `string \| null` | Mode override or `null`. |
| `cwd` (optional) | `string` (`minLength: 1`) | Working directory; omitted for scoped callers. |
| `expiresIn` (optional) | `string` (`minLength: 1`) | Relative expiry duration. |
| `clearExpires` (optional) | `boolean` | Clear expiry when `true`. |

```ts
// Output (structuredContent)
{
  schedule: StoredSchedule | null,
  error: string | null
}
```

### `schedule_pause`

Pause a `new-agent` schedule. `readOnly: false` · Access: `Group(schedules)` · Cross-host: no · Alias: `pause_schedule` (`id` → `scheduleId`).

| Parameter | Type & constraints | Notes |
| --- | --- | --- |
| `scheduleId` (required) | `string` (`minLength: 1`) | Schedule ID. |

```ts
// Output (structuredContent)
{
  schedule: ScheduleSummary | null,
  error: string | null
}
```

### `schedule_resume`

Resume a paused `new-agent` schedule. `readOnly: false` · Access: `Group(schedules)` · Cross-host: no · Alias: `resume_schedule` (`id` → `scheduleId`).

| Parameter | Type & constraints | Notes |
| --- | --- | --- |
| `scheduleId` (required) | `string` (`minLength: 1`) | Schedule ID. |

```ts
// Output (structuredContent)
{
  schedule: ScheduleSummary | null,
  error: string | null
}
```

### `schedule_run`

Run a `new-agent` schedule once without changing its cadence. `readOnly: false` · Access: `Group(schedules)` · Cross-host: no · Alias: `run_schedule_once` (`id` → `scheduleId`).

| Parameter | Type & constraints | Notes |
| --- | --- | --- |
| `scheduleId` (required) | `string` (`minLength: 1`) | Schedule ID. |

```ts
// Output (structuredContent)
{
  schedule: StoredSchedule | null,
  error: string | null
}
```

### `schedule_log_read`

Read recent runs and output for a `new-agent` schedule. `readOnly: true` · Access: `Group(observe)` · Cross-host: no · Alias: `schedule_logs` (`id` → `scheduleId`).

| Parameter | Type & constraints | Notes |
| --- | --- | --- |
| `scheduleId` (required) | `string` (`minLength: 1`) | Schedule ID. |
| `limit` (optional) | `integer` (`1..200`) | Number of trailing runs to return; defaults to `20`. |

```ts
// Output (structuredContent)
{
  runs: ScheduleRun[],
  error: string | null
}
```

### `schedule_delete`

Delete a `new-agent` schedule. `readOnly: false` · `destructive: true` · Access: `Group(schedules)` · Cross-host: no · Alias: `delete_schedule` (`id` → `scheduleId`).

| Parameter | Type & constraints | Notes |
| --- | --- | --- |
| `scheduleId` (required) | `string` (`minLength: 1`) | Schedule ID. |

```ts
// Output (structuredContent)
{
  scheduleId: string,
  error: string | null
}
```

## Heartbeat tools

Heartbeats target the calling agent (requiring `X-Ait-Agent-Id` or a subtree credential), persist across daemon restarts, and must be deleted explicitly when no longer needed.

### `heartbeat_create`

Create a recurring prompt targeting the calling agent. `readOnly: false` · Access: `Group(schedules)` · Cross-host: no · Alias: `create_heartbeat`.

| Parameter | Type & constraints | Notes |
| --- | --- | --- |
| `prompt` (required) | `string` (`minLength: 1`) | Recurring prompt delivered to the caller agent. |
| `cron` (required) | `string` (`minLength: 1`) | Cron expression. |
| `timezone` (optional) | `string` (`minLength: 1`) | IANA timezone; defaults to `UTC`. |
| `name` (optional) | `string` (`minLength: 1`) | Heartbeat name. |
| `maxRuns` (optional) | `integer` (`>= 1`) | Maximum number of triggers. |
| `expiresIn` (optional) | `string` (`minLength: 1`) | Relative expiry duration (`s`/`m`/`h`). |

```ts
// Output (structuredContent)
{
  schedule: ScheduleSummary | null, // schedule.id is the heartbeatId for heartbeat_delete
  error: string | null
}
```

### `heartbeat_list`

List all heartbeats targeting the calling agent. No parameters (`{}`). `readOnly: true` · Access: `Group(observe)` · Cross-host: no.

```ts
// Output (structuredContent)
{
  heartbeats: ScheduleSummary[]
}
```

### `heartbeat_delete`

Delete a heartbeat belonging to the calling agent. `readOnly: false` · `destructive: true` · Access: `Group(schedules)` · Cross-host: no · Alias: `delete_heartbeat` (`id` → `heartbeatId`).

| Parameter | Type & constraints | Notes |
| --- | --- | --- |
| `heartbeatId` (required) | `string` (`minLength: 1`) | Heartbeat ID from `heartbeat_create` or `heartbeat_list`. |

```ts
// Output (structuredContent)
{
  scheduleId: string,
  error: string | null
}
```

## Provider and profile tools

### `provider_list`

Discover installed provider availability on the host. No required parameters. `readOnly: true` · Access: `Group(observe)` · Cross-host: yes · Alias: `list_providers`.

| Parameter | Type & constraints | Notes |
| --- | --- | --- |
| `hostId` (optional) | `string` (`minLength: 1`) | Host credentials only: query providers on another host. |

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

Discover available models for one provider. Each entry includes `providerModel` for verbatim use in `agent_create.provider`. `readOnly: true` · Access: `Group(observe)` · Cross-host: yes · Alias: `list_models`.

| Parameter | Type & constraints | Notes |
| --- | --- | --- |
| `provider` (required) | `string` (`minLength: 1`) | Provider ID (for example `codex`, `claude`, `omp`, `antigravity`). |
| `cwd` (optional) | `string` (`minLength: 1`) | Optional directory context; omitted for scoped callers. |
| `hostId` (optional) | `string` (`minLength: 1`) | Host credentials only: route to another host. |

```ts
// Output (structuredContent)
{
  provider: string,
  models?: Array<{
    provider: string,
    id: string,
    providerModel: string, // "<provider>/<id>", copy verbatim into agent_create.provider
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

Query provider-native account quota pools and target model health before delegating work (never switches models automatically). `readOnly: true` · Access: `Group(observe)` · Cross-host: no.

| Parameter | Type & constraints | Notes |
| --- | --- | --- |
| `provider` (required) | `string` (`minLength: 1`) | Provider ID. |
| `model` (optional) | `string` (`minLength: 1`) | Exact model `id` from `provider_model_list`. |
| `cwd` (optional) | `string` (`minLength: 1`) | Directory context; defaults to caller `cwd` or daemon directory. Omitted for scoped callers. |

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
  unmappedWindows: Array<Record<string, unknown>> // same shape as pools[].windows[]
}
```

### `provider_get`

Inspect available modes and draft feature controls for a provider. `readOnly: true` · Access: `Group(observe)` · Cross-host: no · Alias: `inspect_provider`.

| Parameter | Type & constraints | Notes |
| --- | --- | --- |
| `provider` (required) | `string` (`minLength: 1`) | Provider ID or `provider/model`. |
| `cwd` (optional) | `string` (`minLength: 1`) | Directory context; defaults to caller `cwd`. Omitted for scoped callers. |
| `settings` (optional) | `object` | Closed draft settings: optional `modeId` (`string`, `minLength: 1`), `model` (`string \| null`), `thinkingOptionId` (`string \| null`), `features` (`object`). |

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

Read saved agent profiles (notes and launch settings); returns an empty array when none exist. No required parameters. `readOnly: true` · Access: `Group(observe)` · Cross-host: yes · Alias: `list_profiles`.

| Parameter | Type & constraints | Notes |
| --- | --- | --- |
| `hostId` (optional) | `string` (`minLength: 1`) | Host credentials only: read profiles saved on another host. |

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

## Permission tools

### `permission_list`

List pending permission requests across reachable active non-internal agents (including observed native sub-agents). No parameters (`{}`). `readOnly: true` · Access: `Group(observe)` · Cross-host: no · Alias: `list_pending_permissions`.

```ts
// Output (structuredContent)
{
  permissions: Array<{
    agentId: string,                 // root writer agent ID that handles resolution
    requestingAgentId?: string,      // present when requested by an observed native sub-agent
    request: Record<string, unknown> // native permission request payload
  }>
}
```

### `permission_respond`

Resolve a pending agent permission with its native response payload. `readOnly: false` · Access: `HostOnly` · Cross-host: no · Alias: `respond_to_permission`.

| Parameter | Type & constraints | Notes |
| --- | --- | --- |
| `agentId` (required) | `string` (`minLength: 1`) | Root writer agent ID from `permission_list`. |
| `requestId` (required) | `string` (`minLength: 1`) | Permission request ID (`request.id`). |
| `response` (required) | `object` | Native response payload (such as `{ "behavior": "allow" }` or `selectedActionId`). |
| `requestingAgentId` (optional) | `string` (`minLength: 1`) | Pass through when resolving a permission from an observed sub-agent. |

```ts
// Output (structuredContent)
{
  agentId: string,
  requestId: string,
  resolution: Record<string, unknown>
}
```

## Workspace notepad tools

Each workspace owns one shared Markdown file outside the checkout (`<data-dir>/notepads/<workspaceId>/notepad.md`). Writing does not wake any agent.

### `notepad_read`

Read one character-bounded page of the workspace notepad along with its revision and file path. `readOnly: true` · Access: `Group(observe)` · Cross-host: no.

| Parameter | Type & constraints | Notes |
| --- | --- | --- |
| `workspaceId` (optional) | `string` (`minLength: 1`) | Target workspace; inherited from caller when omitted, required for external callers. |
| `offset` (optional) | `integer` (`>= 0`) | Starting Unicode scalar offset; defaults to `0`. |
| `limit` (optional) | `integer` (`1..8000`) | Maximum characters to return; defaults to `4000`. |

```ts
// Output (structuredContent)
{
  workspaceId: string,
  path: string,
  revision: string,
  text: string,
  chars: number,
  nextOffset: number | null,
  updatedAt: string | null
}
```

### `notepad_write`

Write to the workspace notepad (maximum resulting file size: `262144` bytes). Agents should prefer `mode: "append"` to avoid overwriting concurrent notes. `readOnly: false` · Access: `Group(observe)` · Cross-host: no.

| Parameter | Type & constraints | Notes |
| --- | --- | --- |
| `text` (required) | `string` (`maxLength: 262144`) | Markdown content to write or append. |
| `mode` (optional) | `"replace" \| "append"` | `append` adds a signed timestamped block (no `expected` needed); `replace` (default) replaces the whole file. |
| `expected` (optional) | `string` (`minLength: 1`) | Optimistic-lock revision for `replace` (may be omitted only when empty); mismatch returns `accepted: false`. |
| `workspaceId` (optional) | `string` (`minLength: 1`) | Target workspace; inherited from caller when omitted. |

```ts
// Output (structuredContent)
{
  accepted: boolean,
  workspaceId: string,
  path?: string | null,
  revision: string, // new revision on success, or current revision on conflict
  updatedAt?: string | null,
  error?: string | null
}
```

## Cross-host tools

### `host_list`

List this host and sibling hosts on the same account along with callability status. No parameters (`{}`). `readOnly: true` · Access: `HostOnly` · Cross-host: no.

```ts
// Output (structuredContent)
{
  accepting: boolean, // whether this host currently accepts peer calls
  hosts: Array<{
    hostId: string,   // pass as hostId to cross-host tools
    name: string | null,
    hostname: string | null,
    platform: string | null,
    appVersion: string,
    state: "online" | "reconnecting" | "offline" | null,
    self: boolean,    // this host is always first with available: true
    available: boolean,
    reason?: "offline" | "unsupported" | "not_accepting" // present only when available === false
  }>,
  note?: string       // present only when the Hub is unreachable or cannot list sibling hosts
}
```

## Workspace Bot tools

Visible only to Workspace Bot sessions (`BotOnly`); host credentials and ordinary agents do not see these tools in `tools/list`.

### `bot_overview`

Return a bounded workspace overview (at most 24 KiB) covering checkout state, Bot agents, other agents needing attention, schedules, unseen notifications, open tickets, memory/notepad summaries, and permissions. No parameters (`{}`). `readOnly: true` · Access: `BotOnly` · Cross-host: no · Alias: `workspace_overview`.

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
  notifications: Array<Record<string, unknown>> | null, // includes sequence, wake, read, and spilled summary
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
  notepad: { revision: string, chars: number } | null, // null for restricted external conversations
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

Read the Workspace Bot's long-term memory and revision. No parameters (`{}`). `readOnly: true` · Access: `BotOnly` · Cross-host: no.

```ts
// Output (structuredContent)
{
  text: string,
  revision: string
}
```

### `bot_memory_update`

Replace the Workspace Bot's long-term memory (up to `32768` bytes) if its revision still matches `expected`. `readOnly: false` · Access: `BotOnly` · Cross-host: no.

| Parameter | Type & constraints | Notes |
| --- | --- | --- |
| `text` (required) | `string` (`maxLength: 32768`) | New full memory text. |
| `expected` (required) | `string` (`minLength: 1`) | Revision returned by `bot_memory_read`. |

```ts
// Output (structuredContent)
{
  revision: string
}
```

### `bot_ticket_list`

List tickets delegated by the Bot (open tickets first). For external conversations, tickets originated by other conversations are redacted to stubs (`restricted: true`). `readOnly: true` · Access: `BotOnly` · Cross-host: no · Alias: `bot_tickets`.

| Parameter | Type & constraints | Notes |
| --- | --- | --- |
| `includeClosed` (optional) | `boolean` | Include recently closed tickets; defaults to `false`. |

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

Update ticket status, title, note, pull-request tracking, or deliver an answer to a waiting blocked agent. `outcome` requires a closing `status` (`done`, `failed`, or `cancelled`); `answer` cannot be combined with `status`. `readOnly: false` · Access: `BotOnly` · Cross-host: no.

| Parameter | Type & constraints | Notes |
| --- | --- | --- |
| `ticketId` (required) | `string` (`minLength: 1`) | Target ticket ID. |
| `status` (optional) | `"open" \| "done" \| "failed" \| "cancelled"` | Reopen, close, or cancel (`cancelled` stops PR tracking). |
| `outcome` (optional) | `string` (`minLength: 1`, `maxLength: 2048`) | Closing summary (only with a closing `status`). |
| `title` (optional) | `string` (`minLength: 1`, `maxLength: 256`) | Rename the ticket. |
| `note` (optional) | `string` (`minLength: 1`, `maxLength: 2048`) | Record a Bot note. |
| `answer` (optional) | `{ agentId: string (minLen 1), text: string (1..2048) }` | Answer the waiting blocked agent (cannot combine with `status`). |
| `pullRequest` (optional) | `string` (`minLength: 1`, `maxLength: 512`) | PR number, `#number`, or URL in this repo (up to 4 per ticket, 16 per workspace). |

```ts
// Output (structuredContent)
{
  ticket: Record<string, unknown>, // full ticket record including request, reports, assignments, pulls
  changed: boolean,
  delivered?: boolean // present only when answer is supplied; indicates immediate delivery
}
```

### `bot_read`

Read Bot tickets, conversations, turns, notifications, or agents by resource path in bounded pages. `readOnly: true` · Access: `BotOnly` · Cross-host: no.

| Parameter | Type & constraints | Notes |
| --- | --- | --- |
| `resource` (required) | `string` (`minLength: 1`, `maxLength: 512`) | One of: `tickets`, `tickets/closed`, `ticket/<id>`, `ticket/<id>/reports`, `ticket/<id>/report/<n>`, `ticket/<id>/request`, `ticket/<id>/outcome`, `conversations`, `conversation/<id>`, `turn/<id>`, `turn/<id>/input`, `turn/<id>/message/<n>`, `notifications`, `notification/<sequence>`, `agent/<id>`. |
| `offset` (optional) | `integer` (`>= 0`) | Starting item index or character offset; defaults to `0`. |
| `limit` (optional) | `integer` (`1..8000`) | Lists: default `20`, max `50`; text pages: default `4000`, max `8000`. |

```ts
// Output (structuredContent) — one of three page shapes by resource kind:
// 1. List page (tickets / tickets/closed / ticket/<id>/reports / conversations / notifications)
{
  resource: string,
  items: Array<Record<string, unknown>>,
  nextOffset: number | null
}
// 2. Text page (ticket/<id>/request / ticket/<id>/outcome / turn/<id>/input / turn/<id>/message/<n>; report/<n> also adds sequence, at, source, kind, agentId, status)
{
  resource: string,
  text: string,
  offset: number,
  chars: number,
  nextOffset: number | null
}
// 3. Detail page (ticket/<id> / conversation/<id> / turn/<id> / notification/<sequence> / agent/<id>)
//    Always includes resource; long text fields spill to SpilledText; ticket/<id> assignments join live agent state (title, status, requiresAttention, archived)
```

## Ticket worker tools

Visible only to subtree agents assigned to a Bot ticket (`ait.bot.ticket` label, `Worker`); the ticket and agent IDs are resolved from the caller's scoped credential.

### `ticket_report`

Report progress, a blocking question, completion, or failure to the assigning Workspace Bot. `blocked`, `done`, and `failed` wake the Bot while `progress` is recorded silently; reporting never ends the current turn. `readOnly: false` · Access: `Worker` · Cross-host: no · Alias: `report_progress`.

| Parameter | Type & constraints | Notes |
| --- | --- | --- |
| `kind` (required) | `"progress" \| "blocked" \| "done" \| "failed"` | Report kind. |
| `text` (required) | `string` (`minLength: 1`, `maxLength: 2048`) | Report body. |
| `question` (optional) | `string` (`minLength: 1`, `maxLength: 512`) | Allowed only with `kind === "blocked"`: one concrete question for the user. |
| `pullRequest` (optional) | `string` (`minLength: 1`, `maxLength: 512`) | PR number, `#number`, or URL to track review comments and check failures. |

```ts
// Output (structuredContent)
{
  ticketId: string,
  ticketStatus: "open" | "waiting" | "done" | "failed" | "cancelled"
}
```

### `ticket_read`

Read the worker's own ticket request, outcome, peer agent live statuses, and report history in bounded pages. `readOnly: true` · Access: `Worker` · Cross-host: no.

| Parameter | Type & constraints | Notes |
| --- | --- | --- |
| `resource` (optional) | `string` (`minLength: 1`, `maxLength: 512`) | Defaults to `"ticket"`; also accepts `ticket/reports`, `ticket/report/<n>`, `ticket/request`, `ticket/outcome`. |
| `offset` (optional) | `integer` (`>= 0`) | Starting item index or character offset; defaults to `0`. |
| `limit` (optional) | `integer` (`1..8000`) | Lists: default `20`, max `50`; text pages: default `4000`, max `8000`. |

```ts
// Output (structuredContent) — matches the corresponding bot_read ticket resources:
// - resource = "ticket": ticket detail object (resource, id, title, status, waiting, request, outcome, assignments[with live agent state], reports{items, nextOffset, read})
// - resource = "ticket/reports": { resource, items, nextOffset }
// - resource = "ticket/report/<n>": { resource, text, offset, chars, nextOffset, sequence, at, source, kind, agentId, status }
// - resource = "ticket/request" | "ticket/outcome": { resource, text, offset, chars, nextOffset }
```
