---
title: MCP ツールリファレンス
description: Ait daemon MCP の全 54 ツールの入力パラメータ、出力スキーマ、権限範囲、クロスホスト規則。
lang: ja
slug: mcp-reference
group: reference
order: 6.2
---

このページでは、Ait daemon が `/mcp/agents`（および任意の Unix ドメインソケット）で提供する全 54 個の MCP ツールについて、入力スキーマ、出力 `structuredContent` の構造、アクセス権限、クロスホスト転送の規則をまとめています。導入や接続手順は[エージェントのツールとスキル](/ja/docs/agent-tools/)および[サービス設定](/ja/docs/configuration/#mcp-クライアントを接続する)を参照してください。

> このリファレンスは Ait `main` ブランチのソース（コミット `f47855660`）に基づいて確認しています。`provider_usage_get`、`agent_list.level`、`agent_create` / `agent_get` / `agent_wait` のコンパクトスナップショット、`permission_respond.requestingAgentId`、`provider_model_list` の `providerModel`、`agent_update` の次ターン向けモード応答は `v0.3.2` 以降に `main` へ追加された機能です。実際に利用できる項目は稼働中 daemon の `tools/list` で確認してください。

## プロトコルと共通レスポンス形式

Ait daemon はステートレスな Streamable HTTP MCP エンドポイント `POST /mcp/agents` を提供し、プロトコルバージョン `2025-03-26`、`2025-06-18`、`2025-11-25` に対応します。1 メッセージの上限は 1 MiB、1 回のツール呼び出しタイムアウトは 60 秒です（スコープ付き `agent_create` はタイムアウト後も最大 300 秒までバックグラウンドでチケット処理を完了します）。

### ツール結果エンベロープ

完了した `tools/call` は常に JSON オブジェクトを返します。

```ts
// 正常終了または業務上の拒否
{
  content: [{ type: "text", text: string }], // structuredContent を JSON 文字列化したもの
  structuredContent: Record<string, unknown>,
  isError: boolean // structuredContent.error != null、success === false、accepted === false のいずれかで true
}

// 実行層エラー（スコープ違反・案内付き拒否・サービス利用不可など。structuredContent はなし）
{
  content: [{ type: "text", text: string }],
  isError: true
}
```

プロトコルや入力スキーマの検証エラーは JSON-RPC `error: { code, message }` を返します。`-32700`（JSON 解析失敗）、`-32600`（不正リクエスト）、`-32601`（未知メソッド）、`-32602`（未知・利用不可ツール、入力スキーマ不一致、`agent_create` の `provider/model` 不備、スコープ付き呼び出しでの `cwd` 指定、`X-Ait-Agent-Id` 不一致）、`-32000`（同時実行枠の上限到達または終了処理中）、`-32603`（内部実行エラー）。

### 動的スキーマと権限範囲

すべてのツールの `inputSchema` は閉じたオブジェクト（`additionalProperties: false`）であり、呼び出し元の認証情報に応じて動的に変化します。

- **ホスト認証情報（Host）**: すべての `HostOnly` および `Group(...)` ツールを参照できます（`BotOnly`・`Worker` は非表示）。クロスホスト対応の 13 ツール（`クロスホスト: 対応`）には任意の `hostId`（`string`, `minLength: 1`）が動的に追加されます。
- **Workspace Bot セッション（`BotOnly` + 付与グループ）**: 許可されたグループと `bot_*` ツールのみ参照できます。全ツールのスキーマから `cwd` が除外されます（渡すと `-32602`）。`agent_create` の `ticketId` は Bot セッションのみ参照可能です。
- **Bot サブツリー / チケットワーカー（`Worker` + 付与グループ）**: 許可されたグループに加え、チケット担当時のみ `ticket_*` が表示されます。`cwd` は除外され、`hostId` も提供されません。
- **アノテーション**: 全ツールで `openWorldHint: false` です。読み取り専用（`readOnlyHint`）と破壊的操作（`destructiveHint`）は各ツール欄に明記します。
- **旧ツール名エイリアス**: `0.2.23` 以前の旧名（`create_agent`、`list_schedules` など）は `tools/list` に表示されませんが、`tools/call` では現行名・現行パラメータ名へ変換して受け付けます。

### クロスホスト転送のレスポンス

ホスト認証情報でクロスホスト対応ツールに他ホストの `hostId` を渡すと、アカウント Hub 経由で転送されます（タイムアウト 55 秒）。成功時は相手ホストの結果の `structuredContent` に `hostId: string` が付与されます。転送失敗時は `isError: true` となり、`structuredContent` は次の構造になります。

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
  remoteCode?: number // code === "host_rejected" の場合のみ存在
}
```

> 相手ホスト側で通常のツール業務エラー（`workspaceId` 欠落、`cwd` 指定、予約ラベル違反など）が発生した場合は、`isError: true` で相手の結果に `hostId` のみが付き、`code` は含まれません。

## 共通出力型

各ツールの出力スキーマでは次の共通型を参照します。

```ts
// エージェント一覧のコンパクト項目（10 フィールド。モード・機能・モデル候補カタログを含まない）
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

// 単一エージェントのコンパクト詳細（AgentEntry + 9 フィールド）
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

// 次ターン設定・モード変更の応答
type AgentConfigReceipt = {
  agentId: string;
  accepted: boolean;
  error: string | null;
  notice?: { type: "info" | "warning" | "error"; message: string } | null;
  appliesTo?: "next_turn" | null;
  configuredModeId?: string | null;
  nativeModeId?: string | null;
};

// ワークスペース記述子（主要フィールド）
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

// ワークスペーススクリプトと実行記録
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
  output: string | null; // 先頭 16 KiB + 末尾 48 KiB の有界出力（待機タイムアウト時は null）
  outputBytes: number;
  truncated: boolean;
};

// 管理ターミナル
type TerminalInfo = {
  id: string;
  name: string;
  cwd: string;
  workspaceId?: string;
  title?: string;
  activity?: Record<string, unknown> | null;
};

// スケジュールと実行ログ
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

// 長文の省略ポインター
type SpilledText = string | { preview: string; chars: number; read: string };
```

## エージェントツール

### `agent_create`

エージェントを作成して起動し、初回プロンプト受理後に戻ります。`readOnly: false` · 権限：`Group(agents)` · クロスホスト：対応 · 旧名：`create_agent`。

| パラメータ | 型・制約 | 説明 |
| --- | --- | --- |
| `provider` (必須) | `string` (`minLength: 1`) | `provider/model` 形式。`provider_model_list` の `providerModel` をそのまま指定します。 |
| `title` (必須) | `string` (`minLength: 1`, `maxLength: 60`) | エージェントの表示タイトル。 |
| `initialPrompt` (必須) | `string` (`minLength: 1`) | 起動時に送信する初回プロンプト。 |
| `cwd` (任意) | `string` (`minLength: 1`) | 外部呼び出し用の作業ディレクトリ。スコープ付きでは除外、クロスホストでは拒否されます。 |
| `workspaceId` (任意) | `string` (`minLength: 1`) | 対象ワークスペース。省略時は `X-Ait-Agent-Id` から継承。クロスホスト時は必須。 |
| `settings` (任意) | `object` | 閉じたオブジェクト。`modeId` (`string`, `minLength: 1`)、`thinkingOptionId` (`string \| null`)、`features` (`object`) を指定可能。 |
| `labels` (任意) | `Record<string, string>` | 任意ラベル。ホスト呼び出しは `ait.bot.*` / `ait.parent.*` 不可、スコープ付きは全 `ait.*` 不可。 |
| `idempotencyKey` (任意) | `string` (`minLength: 1`) | リトライ時に同じ値を再利用する冪等キー。 |
| `autoArchive` (任意) | `boolean` | 完了後に自動アーカイブするか。 |
| `ticketId` (任意) | `string` (`minLength: 1`) | Workspace Bot セッション専用：既存の未完了チケットに参加します。省略すると新規チケットを作成します。 |
| `hostId` (任意) | `string` (`minLength: 1`) | ホスト認証情報のみ：指定したオンラインホストで実行します。 |

```ts
// Output (structuredContent)
{
  agentId: string | null,
  agent: AgentEntry | null, // 冪等リプレイで準備完了前は null
  error: string | null,
  phase: string | null,     // 作成フェーズ（例: "completed"）
  status?: string,          // 冪等リプレイ時は省略
  outcomeUnknown?: boolean, // 失敗した試行でエージェントが残った可能性がある場合 true
  ticketId?: string         // Bot またはチケット担当サブツリーの作成時のみ返却
}
```

### `agent_prompt`

既存エージェントへ新しいプロンプトを受理させます。`readOnly: false` · 権限：`Group(agents)` · クロスホスト：対応 · 旧名：`send_agent_prompt`。

| パラメータ | 型・制約 | 説明 |
| --- | --- | --- |
| `agentId` (必須) | `string` (`minLength: 1`) | 対象エージェント ID。 |
| `prompt` (必須) | `string` (`minLength: 1`) | 送信するプロンプト本文。 |
| `activeTurnBehavior` (任意) | `"interrupt" \| "steer"` | 実行中ターンがある場合の挙動（割り込み / 誘導）。 |
| `messageId` (任意) | `string` (`minLength: 1`) | リトライ時の重複排除 ID。 |
| `hostId` (任意) | `string` (`minLength: 1`) | ホスト認証情報のみ：他ホストへ転送。 |

```ts
// Output (structuredContent)
{
  agentId: string,
  accepted: boolean,
  error: string | null,
  ticketNote?: string // Bot セッションで上限によりチケットを再オープンできなかった場合のみ付与
}
```

### `agent_get`

単一エージェントの状態とコンパクトスナップショットを取得します。`readOnly: true` · 権限：`Group(observe)` · クロスホスト：対応 · 旧名：`get_agent_status`。

| パラメータ | 型・制約 | 説明 |
| --- | --- | --- |
| `agentId` (必須) | `string` (`minLength: 1`) | 対象エージェント ID。 |
| `hostId` (任意) | `string` (`minLength: 1`) | ホスト認証情報のみ：他ホストへ転送。 |

```ts
// Output (structuredContent)
{
  status: "initializing" | "idle" | "running" | "error" | "closed",
  snapshot: AgentDetail
}
```

### `agent_activity_read`

エージェントの直近タイムラインを有界件数で取得します。`readOnly: true` · 権限：`Group(observe)` · クロスホスト：対応 · 旧名：`get_agent_activity`。

| パラメータ | 型・制約 | 説明 |
| --- | --- | --- |
| `agentId` (必須) | `string` (`minLength: 1`) | 対象エージェント ID。 |
| `limit` (任意) | `integer` (`1..200`) | 末尾から取得する件数。既定値は `20`。 |
| `hostId` (任意) | `string` (`minLength: 1`) | ホスト認証情報のみ：他ホストへ転送。 |

```ts
// Output (structuredContent)
{
  agentId: string,
  status: string,
  updatedAt: string,
  updateCount: number,
  currentModeId: string | null,
  content: string, // items を改行区切りで JSON 文字列化したテキスト
  items: Array<Record<string, unknown>>
}
```

### `agent_list`

コンパクトなエージェント一覧を更新日時の降順で返します（内部 Bot セッションは非公開）。`readOnly: true` · 権限：`Group(observe)` · クロスホスト：対応 · 旧名：`list_agents`。

| パラメータ | 型・制約 | 説明 |
| --- | --- | --- |
| `level` (任意) | `"workspace" \| "project" \| "host"` | 呼び出し元（`X-Ait-Agent-Id`）基準の範囲。呼び出し元あり時は既定 `workspace`、なし時は既定 `host`（呼び出し元なしで `workspace`/`project` はエラー）。 |
| `includeArchived` (任意) | `boolean` | アーカイブ済みを含めるか。既定 `false`。 |
| `statuses` (任意) | `Array<"initializing" \| "idle" \| "running" \| "error" \| "closed">` | 状態フィルター。 |
| `limit` (任意) | `integer` (`1..200`) | 1 ページあたりの件数。既定 `50`。 |
| `cursor` (任意) | `string` (`minLength: 1`) | 継続カーソル。 |
| `hostId` (任意) | `string` (`minLength: 1`) | ホスト認証情報のみ：相手ホストの `host` 範囲を一覧取得。 |

```ts
// Output (structuredContent)
{
  agents: AgentEntry[],
  nextCursor: string | null,
  truncated?: boolean // 制限付き外部会話のみ（最新 200 件を抽出して絞り込み、nextCursor は null）
}
```

### `agent_wait`

エージェントの実行完了・承認待ち・エラーまで待機します。タイムアウトしても実行はキャンセルされません。`readOnly: true` · 権限：`Group(observe)` · クロスホスト：対応 · 旧名：`wait_for_agent`。

| パラメータ | 型・制約 | 説明 |
| --- | --- | --- |
| `agentId` (必須) | `string` (`minLength: 1`) | 対象エージェント ID。 |
| `timeoutMs` (任意) | `integer` (`1..45000`) | 最大待機時間（ミリ秒）。既定 `30000`。 |
| `hostId` (任意) | `string` (`minLength: 1`) | ホスト認証情報のみ：他ホストへ転送。 |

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

エージェントのタイトル、ラベル、次ターン用ランタイム設定を更新します（`title`・`labels`・`settings` のうち少なくとも 1 つが必要）。`readOnly: false` · 権限：`Group(agents)` · クロスホスト：非対応 · 旧名：`update_agent`（`name` → `title`）。

| パラメータ | 型・制約 | 説明 |
| --- | --- | --- |
| `agentId` (必須) | `string` (`minLength: 1`) | 対象エージェント ID。 |
| `title` (任意) | `string` (`minLength: 1`) | 新しいタイトル。 |
| `labels` (任意) | `Record<string, string>` | 更新後のラベル（予約プレフィックス規則が適用されます）。 |
| `settings` (任意) | `object` | 閉じたオブジェクト。`modeId` (`string`, `minLength: 1`)、`model` (`string \| null`)、`thinkingOptionId` (`string \| null`)、`features` (`object`)。次ターンから適用されます。 |

```ts
// Output (structuredContent)
// 1. settings のみ（または settings 拒否時）: AgentConfigReceipt
// 2. title / labels のみ:
{
  agentId: string,
  accepted: boolean,
  error: string | null,
  notice?: { type: "info" | "warning" | "error"; message: string } | null
}
// 3. settings と title / labels を同時指定した場合:
{
  agentId?: string,
  accepted: boolean,
  error: string | null,
  configuration: AgentConfigReceipt // メタデータ更新が失敗しても受理済み設定応答を保持
}
```

### `agent_mode_set`

既存エージェントのプロバイダーモードを切り替えます。`readOnly: false` · 権限：`Group(agents)` · クロスホスト：非対応 · 旧名：`set_agent_mode`。

| パラメータ | 型・制約 | 説明 |
| --- | --- | --- |
| `agentId` (必須) | `string` (`minLength: 1`) | 対象エージェント ID。 |
| `modeId` (必須) | `string` (`minLength: 1`) | 変更先モード ID（スコープ付きでは Bot のモード上限内である必要があります）。 |

```ts
// Output (structuredContent)
AgentConfigReceipt
```

### `agent_cancel`

エージェントを維持したまま実行中ターンをキャンセルします。`readOnly: false` · 権限：`Group(stop)` · クロスホスト：対応 · 旧名：`cancel_agent`。

| パラメータ | 型・制約 | 説明 |
| --- | --- | --- |
| `agentId` (必須) | `string` (`minLength: 1`) | 対象エージェント ID。 |
| `hostId` (任意) | `string` (`minLength: 1`) | ホスト認証情報のみ：他ホストへ転送。 |

```ts
// Output (structuredContent)
{
  agentId: string,
  agent: Record<string, unknown> | null, // キャンセル後のスナップショット
  error: string | null
}
```

### `agent_archive`

エージェントをアーカイブしネイティブセッションを閉じます（履歴は保持）。`readOnly: false` · `destructive: true` · 権限：`Group(stop)` · クロスホスト：対応 · 旧名：`archive_agent`、`kill_agent`。

| パラメータ | 型・制約 | 説明 |
| --- | --- | --- |
| `agentId` (必須) | `string` (`minLength: 1`) | 対象エージェント ID。 |
| `hostId` (任意) | `string` (`minLength: 1`) | ホスト認証情報のみ：他ホストへ転送。 |

```ts
// Output (structuredContent)
{
  agentId: string,
  archivedAt: string
}
```

## ワークスペースツール

### `workspace_create`

既存ディレクトリまたは分離された管理 Worktree / サンドボックス Worktree を作成します（サンドボックスは macOS および `bubblewrap >= 0.8.0` と非特権ユーザー名前空間が有効な Linux で書き込み範囲を Worktree 内に制限します）。`readOnly: false` · 権限：`HostOnly` · クロスホスト：対応 · 旧名：`create_workspace`。

| パラメータ | 型・制約 | 説明 |
| --- | --- | --- |
| `isolation` (必須) | `"local" \| "worktree" \| "sandboxed-worktree"` | 分離方式。`local` では worktree 系オプションを指定できません。 |
| `path` (任意) | `string` (`minLength: 1`) | リポジトリまたはディレクトリパス。省略時は呼び出し元 `cwd` を継承。クロスホストでは `path` または `projectId` が必須。 |
| `projectId` (任意) | `string` (`minLength: 1`) | 既存プロジェクト ID。 |
| `title` (任意) | `string` (`minLength: 1`) | ワークスペースのカスタムタイトル。 |
| `mode` (任意) | `"branch-off" \| "checkout-branch" \| "checkout-pr"` | Worktree 作成モード。既定 `branch-off`。 |
| `worktreeSlug` (任意) | `string` (`minLength: 1`) | Worktree ディレクトリ名。 |
| `branchName` (任意) | `string` (`minLength: 1`) | `branch-off` で作成するブランチ名。 |
| `baseBranch` (任意) | `string` (`minLength: 1`) | `branch-off` の起点ブランチ。 |
| `branch` (任意) | `string` (`minLength: 1`) | `checkout-branch` で必須のチェックアウト対象ブランチ。 |
| `prNumber` (任意) | `integer` (`>= 1`) | `checkout-pr` で必須の PR / MR 番号。 |
| `forge` (任意) | `string` (`minLength: 1`) | `checkout-pr` の任意 Forge 識別子（省略時は GitHub PR 扱い）。 |
| `idempotencyKey` (任意) | `string` (`minLength: 1`) | リトライ用の冪等キー。 |
| `hostId` (任意) | `string` (`minLength: 1`) | ホスト認証情報のみ：他ホストへ転送。 |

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

アクティブなワークスペース一覧をページング取得します。`readOnly: true` · 権限：`HostOnly` · クロスホスト：対応 · 旧名：`list_workspaces`。

| パラメータ | 型・制約 | 説明 |
| --- | --- | --- |
| `limit` (任意) | `integer` (`1..200`) | 1 ページあたりの件数。既定 `50`。 |
| `cursor` (任意) | `string` (`minLength: 1`) | 継続カーソル。 |
| `hostId` (任意) | `string` (`minLength: 1`) | ホスト認証情報のみ：他ホストへ転送。 |

```ts
// Output (structuredContent)
{
  workspaces: WorkspaceDescriptor[],
  nextCursor: string | null
}
```

### `workspace_rename`

ワークスペースの表示名を変更します。`readOnly: false` · 権限：`HostOnly` · クロスホスト：非対応 · 旧名：`rename_workspace`。

| パラメータ | 型・制約 | 説明 |
| --- | --- | --- |
| `title` (必須) | `string` (`minLength: 1`) | 新しいタイトル。 |
| `workspaceId` (任意) | `string` (`minLength: 1`) | 対象ワークスペース ID。省略時は `X-Ait-Agent-Id` から継承。 |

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

ワークスペースをアーカイブし、配下のエージェント・スクリプト・ターミナルを終了して管理 Worktree を削除します。`readOnly: false` · `destructive: true` · 権限：`HostOnly` · クロスホスト：非対応 · 旧名：`archive_workspace`。

| パラメータ | 型・制約 | 説明 |
| --- | --- | --- |
| `workspaceId` (必須) | `string` (`minLength: 1`) | 対象ワークスペース ID。 |

```ts
// Output (structuredContent)
{
  workspaceId: string,
  archivedAt: string | null,
  error: string | null
}
```

## スクリプトツール

### `script_list`

ワークスペースの `ait.json` に定義されたスクリプトと現在の状態を取得します。`readOnly: true` · 権限：`Group(observe)` · クロスホスト：非対応 · 旧名：`list_workspace_scripts`。

| パラメータ | 型・制約 | 説明 |
| --- | --- | --- |
| `workspaceId` (必須) | `string` (`minLength: 1`) | 対象ワークスペース ID。 |

```ts
// Output (structuredContent)
{
  workspaceId: string,
  scripts: WorkspaceScript[],
  error: string | null
}
```

### `script_start`

設定済みスクリプトを起動し実行記録を作成します。`script.runId` を `script_run_wait` に渡せます。`readOnly: false` · 権限：`Group(scripts)` · クロスホスト：非対応 · 旧名：`start_workspace_script`。

| パラメータ | 型・制約 | 説明 |
| --- | --- | --- |
| `workspaceId` (必須) | `string` (`minLength: 1`) | 対象ワークスペース ID。 |
| `scriptName` (必須) | `string` (`minLength: 1`) | `ait.json` の `scripts` キー名。 |
| `args` (任意) | `string[]`（各要素 `maxLength: 4096`） | 位置引数（`"$@"`）。`acceptsArgs` が有効なスクリプトのみ受理。 |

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

実行中のワークスペーススクリプトと監視ターミナルを停止します。`readOnly: false` · 権限：`Group(scripts)` · クロスホスト：非対応 · 旧名：`stop_workspace_script`。

| パラメータ | 型・制約 | 説明 |
| --- | --- | --- |
| `workspaceId` (必須) | `string` (`minLength: 1`) | 対象ワークスペース ID。 |
| `scriptName` (必須) | `string` (`minLength: 1`) | スクリプトキー名。 |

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

`runId` または `scriptName` の最新実行から、コミット・結果・終了コード・有界出力を取得します（いずれか一方必須、`runId` 優先）。`readOnly: true` · 権限：`Group(observe)` · クロスホスト：非対応 · 旧名：`get_workspace_script_run`。

| パラメータ | 型・制約 | 説明 |
| --- | --- | --- |
| `workspaceId` (必須) | `string` (`minLength: 1`) | 対象ワークスペース ID。 |
| `runId` (任意) | `string` (`minLength: 1`) | 特定の実行 ID。 |
| `scriptName` (任意) | `string` (`minLength: 1`) | `runId` 省略時に最新実行を読むスクリプト名。 |

```ts
// Output (structuredContent)
{
  workspaceId: string,
  run: WorkspaceScriptRun | null,
  error: string | null
}
```

### `script_run_wait`

スクリプト実行の完了を待機します。タイムアウトしても実行は継続し、`run.output` は `null` になります。`readOnly: true` · 権限：`Group(observe)` · クロスホスト：非対応 · 旧名：`wait_for_workspace_script`。

| パラメータ | 型・制約 | 説明 |
| --- | --- | --- |
| `workspaceId` (必須) | `string` (`minLength: 1`) | 対象ワークスペース ID。 |
| `runId` (必須) | `string` (`minLength: 1`) | `script_start` が返した実行 ID。 |
| `timeoutMs` (任意) | `integer` (`1..45000`) | 最大待機時間（ミリ秒）。既定 `30000`。 |

```ts
// Output (structuredContent)
{
  workspaceId: string,
  run: WorkspaceScriptRun | null,
  timedOut?: boolean,
  error: string | null
}
```

## ターミナルツール

### `terminal_list`

管理ターミナルを一覧取得します（ディレクトリまたはワークスペースで絞り込み可能）。`readOnly: true` · 権限：`Group(observe)` · クロスホスト：非対応 · 旧名：`list_terminals`。

| パラメータ | 型・制約 | 説明 |
| --- | --- | --- |
| `cwd` (任意) | `string` (`minLength: 1`) | 作業ディレクトリで絞り込み。スコープ付きでは除外されます。 |
| `workspaceId` (任意) | `string` (`minLength: 1`) | ワークスペース ID で絞り込み。 |

```ts
// Output (structuredContent)
{
  cwd?: string,
  terminals: TerminalInfo[]
}
```

### `terminal_create`

ワークスペースまたはディレクトリ内に管理 PTY を作成します。`readOnly: false` · 権限：`Group(terminals)` · クロスホスト：非対応 · 旧名：`create_terminal`。

| パラメータ | 型・制約 | 説明 |
| --- | --- | --- |
| `cwd` (任意) | `string` (`minLength: 1`) | 起動ディレクトリ。省略時は `workspaceId` または呼び出し元から継承。スコープ付きでは除外。 |
| `workspaceId` (任意) | `string` (`minLength: 1`) | 対象ワークスペース ID。 |
| `name` (任意) | `string` (`minLength: 1`) | ターミナル名。 |
| `command` (任意) | `string` (`minLength: 1`) | 起動コマンド（省略時は既定シェル）。 |
| `args` (任意) | `string[]` | `command` へ渡す引数配列。 |

```ts
// Output (structuredContent)
{
  terminal: TerminalInfo | null,
  error: string | null
}
```

### `terminal_kill`

管理 PTY を終了します。`readOnly: false` · `destructive: true` · 権限：`Group(terminals)` · クロスホスト：非対応 · 旧名：`kill_terminal`。

| パラメータ | 型・制約 | 説明 |
| --- | --- | --- |
| `terminalId` (必須) | `string` (`minLength: 1`) | 対象ターミナル ID。 |

```ts
// Output (structuredContent)
{
  terminalId: string,
  success: boolean
}
```

### `terminal_capture`

描画済みターミナル行を ANSI エスケープなしで取得します。`readOnly: true` · 権限：`Group(terminals)` · クロスホスト：非対応 · 旧名：`capture_terminal`。

| パラメータ | 型・制約 | 説明 |
| --- | --- | --- |
| `terminalId` (必須) | `string` (`minLength: 1`) | 対象ターミナル ID。 |
| `start` (任意) | `integer` | 開始行オフセット（閉区間・負数可）。 |
| `end` (任意) | `integer` | 終了行オフセット（閉区間・負数可）。 |
| `stripAnsi` (任意) | `boolean` | ANSI 除去フラグ（出力は既定で ANSI なし）。 |
| `scrollback` (任意) | `boolean` | `true` のときスクロールバック先頭（0 行目）から取得（`start` を上書き）。 |

```ts
// Output (structuredContent)
{
  terminalId: string,
  lines: string[],
  totalLines: number
}
```

### `terminal_send`

ターミナルへキートークンまたは生文字列を送信します。`readOnly: false` · 権限：`Group(terminals)` · クロスホスト：非対応 · 旧名：`send_terminal_keys`。

| パラメータ | 型・制約 | 説明 |
| --- | --- | --- |
| `terminalId` (必須) | `string` (`minLength: 1`) | 対象ターミナル ID。 |
| `keys` (必須) | `string` | 文字列またはキートークン：`Enter`、`Tab`、`Escape`、`Space`、`BSpace`、`C-c`、`C-d`、`C-z`、`C-l`、`C-a`、`C-e`。 |
| `literal` (任意) | `boolean` | `true` のときトークン変換せずそのまま送信します。 |

```ts
// Output (structuredContent)
{
  success: true
}
```

## スケジュールツール

スケジュールツールは実行ごとに新規エージェントを起動する `new-agent` 定期タスクのみを対象とします（ハートビートは除外）。

### `schedule_create`

ワークスペース所有の Cron スケジュールを作成します。`readOnly: false` · 権限：`Group(schedules)` · クロスホスト：非対応 · 旧名：`create_schedule`。

| パラメータ | 型・制約 | 説明 |
| --- | --- | --- |
| `prompt` (必須) | `string` (`minLength: 1`) | 実行ごとに送るタスクプロンプト。 |
| `cron` (必須) | `string` (`minLength: 1`) | 標準 Cron 式。 |
| `workspaceId` (任意) | `string` (`minLength: 1`) | 所有ワークスペース（省略時は呼び出し元から継承）。 |
| `provider` (任意) | `string` (`minLength: 1`) | プロバイダーまたは `provider/model`（省略時は呼び出し元から継承）。 |
| `cwd` (任意) | `string` (`minLength: 1`) | 作業ディレクトリ。スコープ付きでは除外。 |
| `timezone` (任意) | `string` (`minLength: 1`) | IANA タイムゾーン。既定 `UTC`。 |
| `name` (任意) | `string` (`minLength: 1`) | スケジュール名。 |
| `maxRuns` (任意) | `integer` (`>= 1`) | 最大実行回数。 |
| `expiresIn` (任意) | `string` (`minLength: 1`) | 相対有効期限（`s`/`m`/`h` の組み合わせまたは秒数）。 |
| `runOnCreate` (任意) | `boolean` | 作成直後に 1 回実行するか。 |

```ts
// Output (structuredContent)
{
  schedule: ScheduleSummary | null,
  error: string | null
}
```

### `schedule_list`

`new-agent` スケジュールを一覧取得します（ハートビートを除く）。パラメータなし（`{}`）。`readOnly: true` · 権限：`Group(observe)` · クロスホスト：非対応 · 旧名：`list_schedules`。

```ts
// Output (structuredContent)
{
  schedules: ScheduleSummary[],
  error: string | null
}
```

### `schedule_get`

`new-agent` スケジュールの詳細と実行履歴を取得します。`readOnly: true` · 権限：`Group(observe)` · クロスホスト：非対応 · 旧名：`inspect_schedule`（`id` → `scheduleId`）。

| パラメータ | 型・制約 | 説明 |
| --- | --- | --- |
| `scheduleId` (必須) | `string` (`minLength: 1`) | スケジュール ID。 |

```ts
// Output (structuredContent)
{
  schedule: StoredSchedule | null,
  error: string | null
}
```

### `schedule_update`

`new-agent` スケジュールの設定を変更します（所有ワークスペースは変更不可）。`every` と `cron`、`expiresIn` と `clearExpires` はそれぞれ排他、`timezone` は `cron` 指定時のみ有効です。`readOnly: false` · 権限：`Group(schedules)` · クロスホスト：非対応 · 旧名：`update_schedule`（`id` → `scheduleId`、`mode` → `modeId`）。

| パラメータ | 型・制約 | 説明 |
| --- | --- | --- |
| `scheduleId` (必須) | `string` (`minLength: 1`) | スケジュール ID。 |
| `name` (任意) | `string \| null` | 新しい名前（`null` で解除）。 |
| `prompt` (任意) | `string` (`minLength: 1`) | 更新後プロンプト。 |
| `cron` (任意) | `string` (`minLength: 1`) | Cron 周期へ変更。 |
| `every` (任意) | `string` (`minLength: 1`) | 固定間隔へ変更（`s`/`m`/`h` または秒数）。 |
| `timezone` (任意) | `string` (`minLength: 1`) | `cron` 用のタイムゾーン。 |
| `maxRuns` (任意) | `integer \| null` (`>= 1`) | 最大実行回数（`null` で解除）。 |
| `provider` (任意) | `string` (`minLength: 1`) | プロバイダーまたは `provider/model`。 |
| `model` (任意) | `string \| null` | モデルの上書き・解除（`provider` 内モデルとの矛盾はエラー）。 |
| `modeId` (任意) | `string \| null` | モードの上書き・解除。 |
| `cwd` (任意) | `string` (`minLength: 1`) | 作業ディレクトリ。スコープ付きでは除外。 |
| `expiresIn` (任意) | `string` (`minLength: 1`) | 新しい相対有効期限。 |
| `clearExpires` (任意) | `boolean` | `true` で有効期限を解除。 |

```ts
// Output (structuredContent)
{
  schedule: StoredSchedule | null,
  error: string | null
}
```

### `schedule_pause`

`new-agent` スケジュールを一時停止します。`readOnly: false` · 権限：`Group(schedules)` · クロスホスト：非対応 · 旧名：`pause_schedule`（`id` → `scheduleId`）。

| パラメータ | 型・制約 | 説明 |
| --- | --- | --- |
| `scheduleId` (必須) | `string` (`minLength: 1`) | スケジュール ID。 |

```ts
// Output (structuredContent)
{
  schedule: ScheduleSummary | null,
  error: string | null
}
```

### `schedule_resume`

一時停止中の `new-agent` スケジュールを再開します。`readOnly: false` · 権限：`Group(schedules)` · クロスホスト：非対応 · 旧名：`resume_schedule`（`id` → `scheduleId`）。

| パラメータ | 型・制約 | 説明 |
| --- | --- | --- |
| `scheduleId` (必須) | `string` (`minLength: 1`) | スケジュール ID。 |

```ts
// Output (structuredContent)
{
  schedule: ScheduleSummary | null,
  error: string | null
}
```

### `schedule_run`

周期設定を変えずに `new-agent` スケジュールを 1 回だけ即時実行します。`readOnly: false` · 権限：`Group(schedules)` · クロスホスト：非対応 · 旧名：`run_schedule_once`（`id` → `scheduleId`）。

| パラメータ | 型・制約 | 説明 |
| --- | --- | --- |
| `scheduleId` (必須) | `string` (`minLength: 1`) | スケジュール ID。 |

```ts
// Output (structuredContent)
{
  schedule: StoredSchedule | null,
  error: string | null
}
```

### `schedule_log_read`

`new-agent` スケジュールの直近実行履歴と出力を取得します。`readOnly: true` · 権限：`Group(observe)` · クロスホスト：非対応 · 旧名：`schedule_logs`（`id` → `scheduleId`）。

| パラメータ | 型・制約 | 説明 |
| --- | --- | --- |
| `scheduleId` (必須) | `string` (`minLength: 1`) | スケジュール ID。 |
| `limit` (任意) | `integer` (`1..200`) | 末尾から取得する件数。既定 `20`。 |

```ts
// Output (structuredContent)
{
  runs: ScheduleRun[],
  error: string | null
}
```

### `schedule_delete`

`new-agent` スケジュールを削除します。`readOnly: false` · `destructive: true` · 権限：`Group(schedules)` · クロスホスト：非対応 · 旧名：`delete_schedule`（`id` → `scheduleId`）。

| パラメータ | 型・制約 | 説明 |
| --- | --- | --- |
| `scheduleId` (必須) | `string` (`minLength: 1`) | スケジュール ID。 |

```ts
// Output (structuredContent)
{
  scheduleId: string,
  error: string | null
}
```

## ハートビートツール

ハートビートは呼び出し元エージェント自身を宛先とし（`X-Ait-Agent-Id` またはサブツリー認証情報が必要）、daemon 再起動後も永続化されます。不要になったら明示的に削除してください。

### `heartbeat_create`

呼び出し元エージェント宛ての定期プロンプトを作成します。`readOnly: false` · 権限：`Group(schedules)` · クロスホスト：非対応 · 旧名：`create_heartbeat`。

| パラメータ | 型・制約 | 説明 |
| --- | --- | --- |
| `prompt` (必須) | `string` (`minLength: 1`) | 定期送信するプロンプト。 |
| `cron` (必須) | `string` (`minLength: 1`) | Cron 式。 |
| `timezone` (任意) | `string` (`minLength: 1`) | IANA タイムゾーン。既定 `UTC`。 |
| `name` (任意) | `string` (`minLength: 1`) | ハートビート名。 |
| `maxRuns` (任意) | `integer` (`>= 1`) | 最大実行回数。 |
| `expiresIn` (任意) | `string` (`minLength: 1`) | 相対有効期限（`s`/`m`/`h`）。 |

```ts
// Output (structuredContent)
{
  schedule: ScheduleSummary | null, // schedule.id を heartbeat_delete の heartbeatId に使用
  error: string | null
}
```

### `heartbeat_list`

現在の呼び出し元エージェント宛てのハートビート一覧を取得します。パラメータなし（`{}`）。`readOnly: true` · 権限：`Group(observe)` · クロスホスト：非対応。

```ts
// Output (structuredContent)
{
  heartbeats: ScheduleSummary[]
}
```

### `heartbeat_delete`

呼び出し元エージェントに属するハートビートを削除します。`readOnly: false` · `destructive: true` · 権限：`Group(schedules)` · クロスホスト：非対応 · 旧名：`delete_heartbeat`（`id` → `heartbeatId`）。

| パラメータ | 型・制約 | 説明 |
| --- | --- | --- |
| `heartbeatId` (必須) | `string` (`minLength: 1`) | `heartbeat_create` または `heartbeat_list` で得た ID。 |

```ts
// Output (structuredContent)
{
  scheduleId: string,
  error: string | null
}
```

## プロバイダーとプロファイルツール

### `provider_list`

インストール済みプロバイダーの稼働可否を取得します。必須パラメータなし。`readOnly: true` · 権限：`Group(observe)` · クロスホスト：対応 · 旧名：`list_providers`。

| パラメータ | 型・制約 | 説明 |
| --- | --- | --- |
| `hostId` (任意) | `string` (`minLength: 1`) | ホスト認証情報のみ：他ホストのプロバイダー一覧を取得。 |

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

1 つのプロバイダーが提供するモデル一覧を取得します。各要素の `providerModel` をそのまま `agent_create.provider` に指定できます。`readOnly: true` · 権限：`Group(observe)` · クロスホスト：対応 · 旧名：`list_models`。

| パラメータ | 型・制約 | 説明 |
| --- | --- | --- |
| `provider` (必須) | `string` (`minLength: 1`) | プロバイダー ID（例：`codex`、`claude`、`omp`、`antigravity`）。 |
| `cwd` (任意) | `string` (`minLength: 1`) | 任意のディレクトリ文脈。スコープ付きでは除外。 |
| `hostId` (任意) | `string` (`minLength: 1`) | ホスト認証情報のみ：他ホストへ転送。 |

```ts
// Output (structuredContent)
{
  provider: string,
  models?: Array<{
    provider: string,
    id: string,
    providerModel: string, // "<provider>/<id>"。agent_create.provider へそのまま渡す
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

タスク委任前にプロバイダー固有のアカウントクォータと対象モデルの健全性を確認します（モデルの自動切り替えは行いません）。`readOnly: true` · 権限：`Group(observe)` · クロスホスト：非対応。

| パラメータ | 型・制約 | 説明 |
| --- | --- | --- |
| `provider` (必須) | `string` (`minLength: 1`) | プロバイダー ID。 |
| `model` (任意) | `string` (`minLength: 1`) | `provider_model_list` が返した正確なモデル `id`。 |
| `cwd` (任意) | `string` (`minLength: 1`) | 照会ディレクトリ。省略時は呼び出し元または daemon 既定ディレクトリ。スコープ付きでは除外。 |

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
  unmappedWindows: Array<Record<string, unknown>> // pools[].windows[] と同構造
}
```

### `provider_get`

プロバイダーの利用可能モードとドラフト機能項目（features）を取得します。`readOnly: true` · 権限：`Group(observe)` · クロスホスト：非対応 · 旧名：`inspect_provider`。

| パラメータ | 型・制約 | 説明 |
| --- | --- | --- |
| `provider` (必須) | `string` (`minLength: 1`) | プロバイダー ID または `provider/model`。 |
| `cwd` (任意) | `string` (`minLength: 1`) | ディレクトリ文脈（省略時は呼び出し元 `cwd`）。スコープ付きでは除外。 |
| `settings` (任意) | `object` | 閉じたドラフト設定：`modeId` (`string`, `minLength: 1`)、`model` (`string \| null`)、`thinkingOptionId` (`string \| null`)、`features` (`object`)。 |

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

保存済みエージェントプロファイル（メモ・起動設定）を取得します。未設定時は空配列を返します。必須パラメータなし。`readOnly: true` · 権限：`Group(observe)` · クロスホスト：対応 · 旧名：`list_profiles`。

| パラメータ | 型・制約 | 説明 |
| --- | --- | --- |
| `hostId` (任意) | `string` (`minLength: 1`) | ホスト認証情報のみ：他ホストのプロファイルを取得。 |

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

## 承認ツール

### `permission_list`

到達可能かつアクティブな非内部エージェント（observed ネイティブ子エージェントを含む）の承認待ちリクエストを一覧取得します。パラメータなし（`{}`）。`readOnly: true` · 権限：`Group(observe)` · クロスホスト：非対応 · 旧名：`list_pending_permissions`。

```ts
// Output (structuredContent)
{
  permissions: Array<{
    agentId: string,                 // 応答を受け付けるルート writer エージェント ID
    requestingAgentId?: string,      // observed ネイティブ子エージェントからの要求時のみ付与
    request: Record<string, unknown> // ネイティブ承認リクエスト本体
  }>
}
```

### `permission_respond`

承認待ちリクエストへネイティブ応答ペイロードを返します。`readOnly: false` · 権限：`HostOnly` · クロスホスト：非対応 · 旧名：`respond_to_permission`。

| パラメータ | 型・制約 | 説明 |
| --- | --- | --- |
| `agentId` (必須) | `string` (`minLength: 1`) | `permission_list` のルートエージェント ID。 |
| `requestId` (必須) | `string` (`minLength: 1`) | 承認リクエスト ID（`request.id`）。 |
| `response` (必須) | `object` | ネイティブ応答オブジェクト（例：`{ "behavior": "allow" }` や `selectedActionId`）。 |
| `requestingAgentId` (任意) | `string` (`minLength: 1`) | observed 子エージェントの承認に答える場合にそのまま渡します。 |

```ts
// Output (structuredContent)
{
  agentId: string,
  requestId: string,
  resolution: Record<string, unknown>
}
```

## ワークスペースメモ帳ツール

各ワークスペースはチェックアウト外に 1 つの共有 Markdown ファイル（`<data-dir>/notepads/<workspaceId>/notepad.md`）を持ちます。書き込みによって他のエージェントが自動起動することはありません。

### `notepad_read`

ワークスペースメモ帳の本文・総文字数・リビジョン・ファイルパスをページング取得します。`readOnly: true` · 権限：`Group(observe)` · クロスホスト：非対応。

| パラメータ | 型・制約 | 説明 |
| --- | --- | --- |
| `workspaceId` (任意) | `string` (`minLength: 1`) | 対象ワークスペース。省略時は呼び出し元から継承（外部呼び出しでは必須）。 |
| `offset` (任意) | `integer` (`>= 0`) | 開始文字オフセット（Unicode スカラー値単位）。既定 `0`。 |
| `limit` (任意) | `integer` (`1..8000`) | 1 ページの最大文字数。既定 `4000`。 |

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

ワークスペースメモ帳へ書き込みます（書き込み後の上限は `262144` バイト）。競合を避けるため、エージェントには `mode: "append"` の使用が推奨されます。`readOnly: false` · 権限：`Group(observe)` · クロスホスト：非対応。

| パラメータ | 型・制約 | 説明 |
| --- | --- | --- |
| `text` (必須) | `string` (`maxLength: 262144`) | 書き込む Markdown 本文。 |
| `mode` (任意) | `"replace" \| "append"` | `append` は署名・時刻付きで末尾追記（`expected` 不要）、`replace`（既定）は全文置換。 |
| `expected` (任意) | `string` (`minLength: 1`) | `replace` 時の楽観ロック用リビジョン（空のメモ帳時のみ省略可）。不一致時は `accepted: false`。 |
| `workspaceId` (任意) | `string` (`minLength: 1`) | 対象ワークスペース（省略時は呼び出し元から継承）。 |

```ts
// Output (structuredContent)
{
  accepted: boolean,
  workspaceId: string,
  path?: string | null,
  revision: string, // 成功時は新リビジョン、競合時は現在のリビジョン
  updatedAt?: string | null,
  error?: string | null
}
```

## クロスホストツール

### `host_list`

自ホストと同一アカウント内の他ホスト、およびクロスホスト呼び出し可否を一覧取得します。パラメータなし（`{}`）。`readOnly: true` · 権限：`HostOnly` · クロスホスト：非対応。

```ts
// Output (structuredContent)
{
  accepting: boolean, // 自ホストが現在他ホストからの呼び出しを受け入れているか
  hosts: Array<{
    hostId: string,   // クロスホスト対応ツールの hostId に指定する値
    name: string | null,
    hostname: string | null,
    platform: string | null,
    appVersion: string,
    state: "online" | "reconnecting" | "offline" | null,
    self: boolean,    // 自ホストは常に先頭で available: true
    available: boolean,
    reason?: "offline" | "unsupported" | "not_accepting" // available === false のときのみ存在
  }>,
  note?: string       // Hub 到達不可などで他ホストを取得できない場合のみ付与
}
```

## Workspace Bot ツール

Workspace Bot セッション（`BotOnly`）のみに公開されます。ホスト認証情報や通常のエージェントからは `tools/list` に表示されません。

### `bot_overview`

最大 24 KiB のワークスペース有界サマリー（チェックアウト状態、Bot 管理エージェント、要対応エージェント、スケジュール、未確認通知、オープンチケット、メモリ・メモ帳の概要、権限）を返します。パラメータなし（`{}`）。`readOnly: true` · 権限：`BotOnly` · クロスホスト：非対応 · 旧名：`workspace_overview`。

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
  notifications: Array<Record<string, unknown>> | null, // sequence, wake, read と長文時の SpilledText を含む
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
  notepad: { revision: string, chars: number } | null, // 制限付き外部会話では null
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

Workspace Bot の長期メモリとリビジョンを読み取ります。パラメータなし（`{}`）。`readOnly: true` · 権限：`BotOnly` · クロスホスト：非対応。

```ts
// Output (structuredContent)
{
  text: string,
  revision: string
}
```

### `bot_memory_update`

リビジョンが `expected` と一致する場合に Workspace Bot の長期メモリ（最大 `32768` バイト）を置換します。`readOnly: false` · 権限：`BotOnly` · クロスホスト：非対応。

| パラメータ | 型・制約 | 説明 |
| --- | --- | --- |
| `text` (必須) | `string` (`maxLength: 32768`) | 新しいメモリ全文。 |
| `expected` (必須) | `string` (`minLength: 1`) | `bot_memory_read` で取得した `revision`。 |

```ts
// Output (structuredContent)
{
  revision: string
}
```

### `bot_ticket_list`

Bot が委任したチケットの概要一覧を返します（オープン優先）。外部会話では他会話のチケットは `restricted: true` の簡易表示に制限されます。`readOnly: true` · 権限：`BotOnly` · クロスホスト：非対応 · 旧名：`bot_tickets`。

| パラメータ | 型・制約 | 説明 |
| --- | --- | --- |
| `includeClosed` (任意) | `boolean` | 最近クローズしたチケットを含めるか。既定 `false`。 |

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

チケットの状態・タイトル・メモ・PR 追跡を更新し、または待機中のブロック状態エージェントへユーザー回答を届けます。`outcome` はクローズ状態（`done`/`failed`/`cancelled`）と併用が必要で、`answer` は `status` と併用できません。`readOnly: false` · 権限：`BotOnly` · クロスホスト：非対応。

| パラメータ | 型・制約 | 説明 |
| --- | --- | --- |
| `ticketId` (必須) | `string` (`minLength: 1`) | 対象チケット ID。 |
| `status` (任意) | `"open" \| "done" \| "failed" \| "cancelled"` | 再オープン・完了・キャンセル（`cancelled` は PR 追跡も停止）。 |
| `outcome` (任意) | `string` (`minLength: 1`, `maxLength: 2048`) | クローズ時の結果要約（クローズ `status` と併用）。 |
| `title` (任意) | `string` (`minLength: 1`, `maxLength: 256`) | チケット名の変更。 |
| `note` (任意) | `string` (`minLength: 1`, `maxLength: 2048`) | Bot メモの記録。 |
| `answer` (任意) | `{ agentId: string (minLen 1), text: string (1..2048) }` | 待機中エージェントへの回答（`status` と併用不可）。 |
| `pullRequest` (任意) | `string` (`minLength: 1`, `maxLength: 512`) | 本リポジトリの PR 番号・`#番号`・URL（1 チケット最大 4 件、1 ワークスペース最大 16 件）。 |

```ts
// Output (structuredContent)
{
  ticket: Record<string, unknown>, // request, reports, assignments, pulls を含む完全チケット
  changed: boolean,
  delivered?: boolean // answer 指定時のみ返却（アイドル中のエージェントへ即時配信されたか）
}
```

### `bot_read`

リソースパスを指定して Bot のチケット、会話、ターン、通知、エージェント記録を有界ページで読み出します。`readOnly: true` · 権限：`BotOnly` · クロスホスト：非対応。

| パラメータ | 型・制約 | 説明 |
| --- | --- | --- |
| `resource` (必須) | `string` (`minLength: 1`, `maxLength: 512`) | 指定可能：`tickets`、`tickets/closed`、`ticket/<id>`、`ticket/<id>/reports`、`ticket/<id>/report/<n>`、`ticket/<id>/request`、`ticket/<id>/outcome`、`conversations`、`conversation/<id>`、`turn/<id>`、`turn/<id>/input`、`turn/<id>/message/<n>`、`notifications`、`notification/<sequence>`、`agent/<id>`。 |
| `offset` (任意) | `integer` (`>= 0`) | 一覧の開始インデックスまたはテキスト開始文字位置。既定 `0`。 |
| `limit` (任意) | `integer` (`1..8000`) | 一覧は既定 `20`・最大 `50`、テキストは既定 `4000`・最大 `8000`。 |

```ts
// Output (structuredContent) — リソース種別に応じて次の 3 形式のいずれかを返却：
// 1. 一覧ページ（tickets / tickets/closed / ticket/<id>/reports / conversations / notifications）
{
  resource: string,
  items: Array<Record<string, unknown>>,
  nextOffset: number | null
}
// 2. テキストページ（ticket/<id>/request / ticket/<id>/outcome / turn/<id>/input / turn/<id>/message/<n>。report/<n> には sequence, at, source, kind, agentId, status も付属）
{
  resource: string,
  text: string,
  offset: number,
  chars: number,
  nextOffset: number | null
}
// 3. 詳細ページ（ticket/<id> / conversation/<id> / turn/<id> / notification/<sequence> / agent/<id>）
//    常に resource を含み、長文は SpilledText 化されます。ticket/<id> の assignments には最新のエージェント状態（title, status, requiresAttention, archived）が結合されます。
```

## チケットワーカーツール

Bot チケットに割り当てられたサブツリーエージェント（`ait.bot.ticket` ラベル付き、`Worker`）のみに公開されます。チケット ID とエージェント ID は認証情報から自動決定されます。

### `ticket_report`

タスクを割り当てた Workspace Bot へ進捗・質問（ブロック）・完了・失敗を報告します。`blocked`・`done`・`failed` は Bot を起動し、`progress` は記録のみ行います（現在のターンは終了しません）。`readOnly: false` · 権限：`Worker` · クロスホスト：非対応 · 旧名：`report_progress`。

| パラメータ | 型・制約 | 説明 |
| --- | --- | --- |
| `kind` (必須) | `"progress" \| "blocked" \| "done" \| "failed"` | 報告種別。 |
| `text` (必須) | `string` (`minLength: 1`, `maxLength: 2048`) | 報告本文。 |
| `question` (任意) | `string` (`minLength: 1`, `maxLength: 512`) | `kind === "blocked"` のみ許可：ユーザーへの具体的な質問。 |
| `pullRequest` (任意) | `string` (`minLength: 1`, `maxLength: 512`) | 関連 PR の番号・`#番号`・URL（レビューコメントや失敗チェックを自動追跡）。 |

```ts
// Output (structuredContent)
{
  ticketId: string,
  ticketStatus: "open" | "waiting" | "done" | "failed" | "cancelled"
}
```

### `ticket_read`

自身が担当するチケットの依頼内容、結果、他エージェントの最新状態、報告履歴を有界ページで読み出します。`readOnly: true` · 権限：`Worker` · クロスホスト：非対応。

| パラメータ | 型・制約 | 説明 |
| --- | --- | --- |
| `resource` (任意) | `string` (`minLength: 1`, `maxLength: 512`) | 既定は `"ticket"`。`ticket/reports`、`ticket/report/<n>`、`ticket/request`、`ticket/outcome` も指定可能。 |
| `offset` (任意) | `integer` (`>= 0`) | 一覧開始位置または文字オフセット。既定 `0`。 |
| `limit` (任意) | `integer` (`1..8000`) | 一覧は既定 `20`・最大 `50`、テキストは既定 `4000`・最大 `8000`。 |

```ts
// Output (structuredContent) — bot_read の対応チケットリソースと同形式：
// - resource = "ticket": チケット詳細（resource, id, title, status, waiting, request, outcome, assignments[最新状態付き], reports{items, nextOffset, read}）
// - resource = "ticket/reports": { resource, items, nextOffset }
// - resource = "ticket/report/<n>": { resource, text, offset, chars, nextOffset, sequence, at, source, kind, agentId, status }
// - resource = "ticket/request" | "ticket/outcome": { resource, text, offset, chars, nextOffset }
```
