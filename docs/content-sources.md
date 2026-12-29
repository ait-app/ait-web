# 内容来源

## 稳定下载 0.3.30

各语言 DMG、独立 daemon 下载与快速开始同步至 [v0.3.30](https://github.com/ait-app/ait/releases/tag/v0.3.30)。使用本批 BUILD-INFO 与 SHA256SUMS 核对的 COS 版本文件；历史迁移链接保留。

## 稳定下载 0.3.28

各语言 DMG、独立 daemon 下载与快速开始同步至 [v0.3.28](https://github.com/ait-app/ait/releases/tag/v0.3.28)。使用本批 BUILD-INFO 与 SHA256SUMS 核对的 COS 版本文件；历史迁移链接保留。

## 稳定下载 0.3.27

各语言 DMG、独立 daemon 下载与快速开始同步至 [v0.3.27](https://github.com/ait-app/ait/releases/tag/v0.3.27)。使用本批 BUILD-INFO 与 SHA256SUMS 核对的 COS 版本文件；历史迁移链接保留。

## 稳定下载 0.3.24

各语言 DMG、独立 daemon 下载与快速开始同步至 [v0.3.24](https://github.com/ait-app/ait/releases/tag/v0.3.24)。使用本批 BUILD-INFO 与 SHA256SUMS 核对的 COS 版本文件；历史迁移链接保留。

## 稳定下载 0.3.22

各语言 DMG、独立 daemon 下载与快速开始同步至 [v0.3.22](https://github.com/ait-app/ait/releases/tag/v0.3.22)。使用本批 BUILD-INFO 与 SHA256SUMS 核对的 COS 版本文件；历史迁移链接保留。

## 稳定下载 0.3.20

各语言 DMG、独立 daemon 下载与快速开始同步至 [v0.3.20](https://github.com/ait-app/ait/releases/tag/v0.3.20)。使用本批 BUILD-INFO 与 SHA256SUMS 核对的 COS 版本文件；历史迁移链接保留。

## 稳定下载 0.3.16

各语言 DMG、独立 daemon 下载与快速开始同步至 [v0.3.16](https://github.com/ait-app/ait/releases/tag/v0.3.16)。使用本批 BUILD-INFO 与 SHA256SUMS 核对的 COS 版本文件；历史迁移链接保留。

## 稳定下载 0.3.14

各语言 DMG、独立 daemon 下载与快速开始同步至 [v0.3.14](https://github.com/ait-app/ait/releases/tag/v0.3.14)。使用本批 BUILD-INFO 与 SHA256SUMS 核对的 COS 版本文件；历史迁移链接保留。

## 稳定下载 0.3.10

各语言 DMG、独立 daemon 下载与快速开始同步至 [v0.3.10](https://github.com/ait-app/ait/releases/tag/v0.3.10)。使用本批 BUILD-INFO 与 SHA256SUMS 核对的 COS 版本文件；历史迁移链接保留。

## 稳定下载 0.3.8

各语言 DMG、独立 daemon 下载与快速开始同步至 [v0.3.8](https://github.com/ait-app/ait/releases/tag/v0.3.8)。使用本批 BUILD-INFO 与 SHA256SUMS 核对的 COS 版本文件；历史迁移链接保留。

## 稳定下载 0.3.6

各语言 DMG、独立 daemon 下载与快速开始同步至 [v0.3.6](https://github.com/ait-app/ait/releases/tag/v0.3.6)。使用本批 BUILD-INFO 与 SHA256SUMS 核对的 COS 版本文件；历史迁移链接保留。

## 稳定下载 0.3.2

各语言 DMG、独立 daemon 下载与快速开始同步至 [v0.3.2](https://github.com/ait-app/ait/releases/tag/v0.3.2)。使用本批 BUILD-INFO 与 SHA256SUMS 核对的 COS 版本文件；历史迁移链接保留。

## MCP 函数参考文档（2026-12-01）

新增中英日三语 `/docs/mcp-reference/`（`content/docs/{zh,en,ja}/mcp-reference.md`，位于「参考与配置 / Reference / リファレンス」分组 `order: 6.2`），并在 `agent-tools.md` 与 `configuration.md` 增加互链。

内容以 Ait `origin/main` 的 [`f47855660`](https://github.com/ait-app/ait/commit/f47855660) 为源码基线，逐一核对全部 54 个 MCP 工具的输入 Schema、输出 `structuredContent` 结构、动态字段（`hostId`、`ticketId`、作用域移除 `cwd`）、注解、已退役别名、权限分组与跨主机失败码：

- 输入 Schema、注解、别名与动态改写：`crates/api/src/mcp/catalog.json`、`crates/api/src/mcp/catalog.rs`、`crates/api/src/mcp.rs`
- 输出投影与工具执行：`crates/api/src/mcp/tools.rs`、`crates/api/src/mcp/tools/{creation,queries,notepad,schedules,overview,recall,tickets}.rs`、`crates/api/src/mcp/hosts.rs`
- 权限分类与底层 RPC 响应：`crates/domain/src/bot/permissions.rs`、`crates/metadata/src/automation/protocol.rs`、`crates/bot/src/recall.rs`、`crates/bot/src/state/{recall,tickets}.rs`、`crates/provider/runtime/src/rpc/agent_execution{,/controls}.rs`、`packages/protocol/src/{messages,agent-types,agent-profile,workspace-notepad}.ts`、`packages/protocol/src/schedule/types.ts`、`packages/protocol/src/bot/{types,rpc-schemas}.ts`、`docs/operations/mcp.md`

文档顶部已标明 `provider_usage_get`、`agent_list.level`、紧凑 Agent 快照、`permission_respond.requestingAgentId`、`providerModel` 与下一轮模式回执为 `v0.3.2` 之后进入 `main` 的能力，提醒用户以运行中 daemon 的 `tools/list` 为准。本次仅核对源码与静态网站构建，不对在线 daemon 执行端到端调用验收。

## 稳定下载与主线能力 0.3.1（2026-11-30）

本轮以 Ait `origin/main` 的 [`bad79d40e1f69adf53854979958c776f280cc924`](https://github.com/ait-app/ait/commit/bad79d40e1f69adf53854979958c776f280cc924) 为源码基线，版本为 0.3.1，并将官网固定下载入口同步到 [v0.3.1 Release](https://github.com/ait-app/ait/releases/tag/v0.3.1)。

本轮核对 `CHANGELOG.md`、`docs/operations/mcp.md`、`docs/operations/antigravity.md`、`docs/operations/headless-daemon.md` 与 `README.md`：更新三语 DMG 和独立 daemon 示例；修正 Ait MCP 自动注入范围（包含 Oh My Pi 与 Antigravity）；将 Antigravity 说明从旧 headless 接口改为官方 ACP，并记录 AGY 1.5.18 的验证基线与 Full Access 审批边界。未把 GitHub App PR Review 等需要额外配置的能力扩展成默认可用承诺。

## 稳定下载 0.3.0

各语言 DMG、独立 daemon 下载与快速开始同步至 [v0.3.0](https://github.com/ait-app/ait/releases/tag/v0.3.0)。使用本批 BUILD-INFO 与 SHA256SUMS 核对的 COS 版本文件；历史迁移链接保留。

## 稳定下载 0.2.28

各语言 DMG、独立 daemon 下载与快速开始同步至 [v0.2.28](https://github.com/ait-app/ait/releases/tag/v0.2.28)。使用本批 BUILD-INFO 与 SHA256SUMS 核对的 COS 版本文件；历史迁移链接保留。

## 稳定下载 0.2.26

各语言 DMG、独立 daemon 下载与快速开始同步至 [v0.2.26](https://github.com/ait-app/ait/releases/tag/v0.2.26)。使用本批 BUILD-INFO 与 SHA256SUMS 核对的 COS 版本文件；历史迁移链接保留。

## Blog 新增、改写与日文支持（2026-11-25）

基于下方 2026-11-24 与 2026-11-25 已核验的 Ait 主线及 v0.2.26 公开文档基线，为 Blog 全面开启日文发布（`/ja/blog/<slug>/`、`/ja/rss.xml` 与三语 hreflang，移除 `/ja/blog/` 的英文回退提示，并更新 `content/docs/ja/workspaces.md` 指向日文文章），新增 3 篇中英日三语 Blog，并改写已有 4 篇中英日三语 Blog（保留既有首次发布日期与 `slug`）：

- 新增 `sandboxed-worktrees`（2026-11-23）：对照 `workspaces.md`、`platforms.md` 说明本地目录、普通 Worktree 与沙箱 Worktree 的边界、Linux `bubblewrap >= 0.8.0` 依赖，以及分组 Git 面板与远端变基（v0.2.26 要求）。
- `always-on-aitd-host`（2026-11-24）：暂设为 `draft: true` 下线不发布，待无头常驻与桌面 daemon 管理方案调整后再更新上线。
- 新增 `workspace-bot-in-chat`（2026-11-25）：对照 `bots.md`、`task-board.md` 说明测试功能中的工作区 Bot、Telegram / 飞书 / 微信 / QQ / iMessage 渠道、PR/MR 跟进以及默认权限边界。
- 改写 `workspace-context`、`across-devices`、`hello-ait`、`browser-login-on-host`：统一口吻为具体场景和实现边界说明，同步既有产品描述与当前文档基线，并补齐日文版。

## 下载与连接上手（2026-11-25）

对照 Ait 远程主线 [`dd0061ffd3474e69932ba0ba074ba0aa5a5dba0a`](https://github.com/ait-app/ait/commit/dd0061ffd3474e69932ba0ba074ba0aa5a5dba0a) 和公开正式版 [v0.2.26](https://github.com/ait-app/ait/releases/tag/v0.2.26)。Release 的 `BUILD-INFO.json` 指向 [`5f3ac5eb38926dfd58737596f8f688319ad3db7b`](https://github.com/ait-app/ait/commit/5f3ac5eb38926dfd58737596f8f688319ad3db7b) 和[正式构建](https://github.com/ait-app/ait/actions/runs/45419134833)。下载国内镜像的 Apple Silicon DMG、Linux x64 和 macOS arm64 独立 daemon 归档，三份均通过该 Release 的 `SHA256SUMS` 校验。

| 核验范围 | Ait 来源与结果 |
| --- | --- |
| Arch Linux | `packaging/aur/{ait-bin,ait-git}/PKGBUILD`、`.github/workflows/publish-aur.yml`、AUR RPC。CI 在正式 Release 发布后更新 `ait-bin`，包从预编译 AppImage 安装。`ait-git` 从 `main` 构建。Ait 主线的两份配方均声明 `bubblewrap>=0.8.0`。公开 AUR 的 `ait-bin 0.2.26-1` 已声明该依赖，`ait-git` 的公开配方（`905722d`）尚未声明，使用前需自行确认。 |
| 桌面产物 | `apps/desktop/electron-builder.yml`、`docs/operations/releasing.md`、Release 资产列表。macOS arm64 提供 DMG / ZIP，Linux x86_64 提供 .deb、.rpm、AppImage、tar.gz，Windows x64 提供不含本机 daemon 的客户端。.deb 和 .rpm 声明 `bubblewrap >= 0.8.0`，AppImage / tar.gz 使用沙箱 Worktree 前需手动安装并允许非特权用户命名空间。实查 .deb / .rpm 依赖元数据与 tar.gz 内的 `./Ait`，三份均通过 Release 的 SHA256 校验。 |
| 独立 daemon | `scripts/release-assets.mjs`、`docs/operations/headless-daemon.md`、`bins/daemon/src/config.rs`。归档为 `Ait-0.2.26-daemon-linux-x64.tar.gz` 和 `Ait-0.2.26-daemon-macos-arm64.tar.gz`，程序名 `aitd`。网页验证码使用 `aitd login`，已有一次性接入 JWT 可用 `aitd login --token-stdin`。运行使用 `aitd run`，查看状态使用 `aitd status --json`，后台由 tmux、systemd 或 launchd 管理。 |
| 局域网监听与认证 | `bins/daemon/src/config.rs`、`bins/daemon/src/config/local_token.rs`、`apps/desktop/src/daemon/rust-daemon.ts`、`packages/protocol/src/server-listen.ts`。独立版默认 `127.0.0.1:7316`，可用 `--listen` 或 `AIT_SERVER_LISTEN` 修改。桌面内置版默认 `127.0.0.1:0`，可从本机主机设置修改。`AIT_SERVER_TOKEN` 优先且不覆盖 `<data-dir>/local-api.token`。无账户授权时本地 API 仍可使用。 |
| 登录与客户端入口 | `apps/mobile/src/components/add-host-method-modal.tsx`、`add-host-modal.tsx`、`apps/mobile/src/i18n/resources/{zh-CN,en,ja}/`、`apps/mobile/src/runtime/browser-account.web.ts`。核对「在线服务」与「添加主机 → 直接连接」及连接表单字段。`aitapp.cn` 的 Ait for Web 仅走在线服务，本地开发 Web 客户端仍可直连。下载页沿用 Google Play 封测与 TestFlight 公开邀请。 |

在 Linux 上运行发布版 `aitd 0.2.26`，核对 CLI 帮助，并用隔离数据目录在回环地址验证两种监听配置、免账户启动、令牌文件权限 `0600` 和环境令牌覆盖。浏览器授权和商店链接以源码、发布产物及可达性核对为限，未执行真实账号授权或移动设备安装。

## 官网工作流与稳定下载 0.2.25（2026-11-24）

能力核验以 Ait 远程主线 [`1863d8350`](https://github.com/ait-app/ait/commit/1863d8350c59212c8d18cea8e48fca942ebe3eeb) 为准。最新正式产物为 [v0.2.25](https://github.com/ait-app/ait/releases/tag/v0.2.25)，其 `BUILD-INFO.json` 指向 `7a0e0f25edeab9bccc908f2e5f21c3f0ef0acfc2` 和 [正式构建](https://github.com/ait-app/ait/actions/runs/45193304519)。从 COS 实际下载 Apple Silicon DMG、Linux x64 和 macOS arm64 独立 daemon 归档，三份均与 GitHub Release 的 `SHA256SUMS` 一致。平台、快速开始和独立 daemon 文档中的固定版本统一更新。

| 核验范围 | Ait 主线资料 |
| --- | --- |
| 任务总览、状态聚合和可用操作 | `docs/operations/task-board.md`、`apps/mobile/src/task-board/model.ts` |
| 会话导入、BTW、Goal、导出和音频边界 | `docs/architecture/provider.md`、`docs/operations/btw.md`、`docs/operations/speech.md`、各 Provider 适配器 |
| 定时任务、沙箱、Git 与记事本 | `docs/operations/schedules.md`、`docs/architecture/workspace.md`、主仓库 `README.md` |
| Bot 渠道、启用和权限 | `docs/operations/bots.md`、`docs/architecture/bot.md`、`CHANGELOG.md` |
| MCP 会话注入与 Skill 分发 | `docs/operations/mcp.md`、`docs/operations/agent-skills.md`、`crates/api/src/mcp/catalog.json` |
| 登录、浏览器与 Provider 图标 | `docs/operations/authing-client-login.md`、ADR-186、`apps/mobile/src/components/icons/{pi,omp,minimax}-icon.tsx` |

分组 Git 面板、远端变基及统一功能菜单已进入主线，文档注明 v0.2.26 的客户端与兼容主机要求。记事本、Bot 和 PR 跟进按各自的开关、主机与权限条件介绍。官网任务总览演示使用静态示例。这轮源码与产物校验不代表对各商店构建、真实 Provider 或外部消息渠道做了实机验收。

## 稳定下载 0.2.24

各语言 DMG、独立 daemon 下载与快速开始同步至 [v0.2.24](https://github.com/ait-app/ait/releases/tag/v0.2.24)。使用本批 BUILD-INFO 与 SHA256SUMS 核对的 COS 版本文件；历史迁移链接保留。

## 稳定下载 0.2.22

各语言 DMG、独立 daemon 下载与快速开始同步至 [v0.2.22](https://github.com/ait-app/ait/releases/tag/v0.2.22)。使用本批 BUILD-INFO 与 SHA256SUMS 核对的 COS 版本文件；历史迁移链接保留。

## 稳定下载 0.2.21

各语言 DMG、独立 daemon 下载与快速开始同步至 [v0.2.21](https://github.com/ait-app/ait/releases/tag/v0.2.21)。使用本批 BUILD-INFO 与 SHA256SUMS 核对的 COS 版本文件；历史迁移链接保留。

## 稳定下载 0.2.19

各语言 DMG、独立 daemon 下载与快速开始同步至 [v0.2.19](https://github.com/ait-app/ait/releases/tag/v0.2.19)。使用本批 BUILD-INFO 与 SHA256SUMS 核对的 COS 版本文件；历史迁移链接保留。

## 稳定下载 0.2.16

各语言 DMG、独立 daemon 下载与快速开始同步至 [v0.2.16](https://github.com/ait-app/ait/releases/tag/v0.2.16)。使用本批 BUILD-INFO 与 SHA256SUMS 核对的 COS 版本文件；历史迁移链接保留。

## 稳定下载与主线能力 0.2.16（2026-11-18）

本轮以 Ait `origin/main` 的 [`cfffa90a3fac244bae770b21da9f0d394f701ad0`](https://github.com/ait-app/ait/commit/cfffa90a3fac244bae770b21da9f0d394f701ad0) 为源码基线，版本为 0.2.16，并同步 [v0.2.16 Release](https://github.com/ait-app/ait/releases/tag/v0.2.16) 的 macOS DMG 与 Linux/macOS 独立 daemon 下载地址。

本轮同时核对 0.2.14–0.2.16 的发布说明：定时任务新增每次运行后的会话保留或归档选择，桌面内置浏览器改用主进程 WebContentsView，移动端补充后台连接窗口和工作流修复。官网正文只同步已公开且可由当前源码与发布说明确认的能力；商店测试版和真实设备验收仍以各自发布渠道为准。

## 稳定下载 0.2.13

各语言 DMG、独立 daemon 下载与快速开始同步至 [v0.2.13](https://github.com/ait-app/ait/releases/tag/v0.2.13)。使用本批 BUILD-INFO 与 SHA256SUMS 核对的 COS 版本文件；历史迁移链接保留。

## 稳定下载与主线能力 0.2.13（2026-11-15）

本轮以 Ait `origin/main` 的 [`255fbf46d6cd9f01c5fdd7d987678b6287e0f8f5`](https://github.com/ait-app/ait/commit/255fbf46d6cd9f01c5fdd7d987678b6287e0f8f5) 为源码基线，版本为 0.2.13，并同步 [v0.2.13 Release](https://github.com/ait-app/ait/releases/tag/v0.2.13) 的 macOS DMG 与 Linux/macOS 独立 daemon 下载地址。

本轮同时核对主仓库 README、桌面发布配置、`docs/operations/headless-daemon.md`、`docs/operations/oh-my-pi.md`、`docs/operations/antigravity.md` 与 `CHANGELOG.md`：官网补充 Windows x64 远端客户端说明，更新 Node.js 26 开发要求和 `AITD_BIN` 覆盖变量，统一说明 `~/.ait` 及旧目录查找顺序；Agent 文档同步 Pi、Oh My Pi、MiniMax Code，修正 Oh My Pi 原生 RPC 与 Antigravity 图片输入能力。

这次仍不代表 Windows、移动端、商店测试版或各 Provider 完成新的实机验收；官网把 Windows 描述为不运行本地 Agent 的客户端，下载与测试资格继续以对应 Release、TestFlight 和 Google Play 状态为准。

## 稳定下载 0.2.9

各语言 DMG、独立 daemon 下载与快速开始同步至 [v0.2.9](https://github.com/ait-app/ait/releases/tag/v0.2.9)。使用本批 BUILD-INFO 与 SHA256SUMS 核对的 COS 版本文件；历史迁移链接保留。

## 稳定下载 0.2.7

各语言 DMG、独立 daemon 下载与快速开始同步至 [v0.2.7](https://github.com/ait-app/ait/releases/tag/v0.2.7)。使用本批 BUILD-INFO 与 SHA256SUMS 核对的 COS 版本文件；历史迁移链接保留。

## 稳定下载 0.2.5

各语言 DMG、独立 daemon 下载与快速开始同步至 [v0.2.5](https://github.com/ait-app/ait/releases/tag/v0.2.5)。使用本批 BUILD-INFO 与 SHA256SUMS 核对的 COS 版本文件；历史迁移链接保留。

## 稳定下载 0.2.2

各语言 DMG、独立 daemon 下载与快速开始同步至 [v0.2.2](https://github.com/ait-app/ait/releases/tag/v0.2.2)。使用本批 BUILD-INFO 与 SHA256SUMS 核对的 COS 版本文件；历史迁移链接保留。

## 日文站点（2026-11-07）

新增 `/ja/` 日文站点：首页、下载、Docs 全部 12 篇、隐私政策与全部界面文案均提供日文。日文 Docs 与隐私政策以当前英文正文（含 0.2.0 下载与运行说明）为准翻译，不新增或删减能力描述；隐私政策的日文版仅为译文，条款与中英文版保持一致。Blog 不翻译：`/ja/blog/` 与日文首页的文章区展示英文文章并链接到 `/en/blog/<slug>/`，Blog 文章不声明日文 hreflang，也不生成 `/ja/rss.xml`。根路径与 `/privacy/` 对 `ja` 浏览器语言跳转到日文页面。

## 0.2.0 下载与运行说明（2026-11-07）

双语下载入口、平台、独立 daemon 与快速开始同步到 [0.2.0 Release](https://github.com/ait-app/ait/releases/tag/v0.2.0)。本批为同版本重建，实际源码是 [`d5269987e1e38db943b65ab60d45df936f93b8a4`](https://github.com/ait-app/ait/tree/d5269987e1e38db943b65ab60d45df936f93b8a4)，原标签保留在 `5e50a7a0`，来源以 `BUILD-INFO.json` 为准。[正式构建](https://github.com/ait-app/ait/actions/runs/42323970306)通过平台打包、启动、macOS 签名和公证门禁；DMG 与两份独立 daemon 归档已核对 SHA-256 并完成 COS 公开地址验证。

按该源码的 `bins/daemon/src/config.rs`、`config/data_home.rs`、桌面 `rust-daemon.ts` 与 ADR-216 核对 CLI 名称和默认目录：本版帮助统一显示 `aitd`；新安装使用 `~/.ait`，已有目录按 `~/.ait`、`~/.ait-server-desktop`、`~/.ait-server` 顺序沿用，不搬迁或合并。显式服务数据路径保留；0.1.30 的历史迁移说明及其发布链接保留原版本。

本次不更新商店或移动端二进制，也未在官网工作区执行下载的 daemon；发布产物门禁与当前源码覆盖率证据见上述 Release。后文旧基线保留其当时的核验范围。

## aitd 更名收尾与内置浏览器 Blog（2026-11-07）

本轮核对 [v0.1.30 标签](https://github.com/ait-app/ait/tree/v0.1.30)的 `CHANGELOG.md`、`scripts/release-assets.mjs`、ADR-212、`docs/operations/headless-daemon.md` 与 CLI 帮助：打包后的可执行文件在桌面资源和独立归档中统一为 `aitd`，而 Cargo package / bin target、`target/release/daemon`、`--version` 与 `--help` 中的内部名称仍为 `daemon`；设备授权 `client_id` 与 MCP `serverInfo.name` 继续使用 `ait-daemon`，不属于本次更名范围。中英文独立 daemon 页把新装示例中的 tmux 会话、systemd 服务、launchd 标签与日志名统一为 `aitd`，并说明升级时已有名称可以保留、只需更换启动路径；本地开发与服务配置页补充源码产物与发布程序的名称差异。ADR-212 的打包边界与这些说明一致。

新增双语 Blog `/zh/blog/browser-login-on-host/` 与 `/en/blog/browser-login-on-host/`，说明 Ait 桌面端内置浏览器按工作区所属主机出站，因此可以在主机上打开 Codex 或 Claude Code 的 OAuth 登录页。能力依据 [ADR-152](https://github.com/ait-app/ait/blob/main/docs/decisions/clients/adr-152-remote-workspace-browser-loopback.md)、[ADR-186](https://github.com/ait-app/ait/blob/main/docs/decisions/clients/adr-186-workspace-browser-egress.md)、`crates/browser/src/tunnel.rs`、`apps/desktop/src/features/browser-network.ts`、`apps/desktop/src/features/account-browser-profiles.ts`、`apps/mobile/src/screens/workspace/workspace-header-menu.tsx` 与 `apps/mobile/src/desktop/browser/store/state.ts`：远端工作区的 HTTP、HTTPS 与 WebSocket（含 `localhost` 回环）经对应 daemon 转发，DNS 在主机解析，本地工作区直连；内置浏览器只在 Electron 桌面端提供，地址栏对 `localhost` 等主机自动补 `http://`。Codex 的默认回环回调 `localhost:1455` 与无头登录备选方案来自官方 [Authentication 文档](https://developers.openai.com/codex/auth)；Claude Code 的 `claude auth login`、`claude auth status` 与回调不可达时粘贴 OAuth code 的行为来自官方 [CLI 参考](https://code.claude.com/docs/en/cli-reference) 与 [2026 W18 更新](https://code.claude.com/docs/en/whats-new/2026-w18)。Claude Code 的回调端口未在官方文档中固定，正文因此不写具体端口。

未进行真实 OpenAI 或 Anthropic 账号登录、Windows 实机或移动端内置浏览器验收；Blog 只描述源码与官方文档支持的行为，并保留设备码、粘贴授权码和 SSH 端口转发等备选路径。

## 0.1.30 下载与 daemon 迁移（2026-11-06）

双语下载入口、平台文档、独立 daemon 与快速开始同步至 [0.1.30 Release](https://github.com/ait-app/ait/releases/tag/v0.1.30)。本批为同版本重建，实际源码是 [`f89f577168043bd9ca86688c98c161ecfbb07a5b`](https://github.com/ait-app/ait/tree/f89f577168043bd9ca86688c98c161ecfbb07a5b)，保留原标签，来源以 `BUILD-INFO.json` 为准。

可执行文件名称依据该提交的 `scripts/release-assets.mjs`、ADR-212 和 `docs/operations/headless-daemon.md`；两个实际归档均包含 `aitd` 与 LICENSE。安装、登录、运行、服务路径与新装示例中的 tmux 会话、systemd 服务、launchd 标签及日志名改用 `aitd`；升级时已有服务名可以保留，只需更换启动路径。旧实验性 Bot 数据清理提示依据 ADR-213、`docs/operations/bots.md` 与 `crates/bot/src/legacy.rs`。下载产物通过 [正式构建](https://github.com/ait-app/ait/actions/runs/42085702072) 的平台门禁及发布工作区的摘要和公开 COS 校验；这不替代真实 Provider、Telegram/飞书账号或移动端实机验收。

## 开发文档与当前源码同步（2026-10-30）

本轮依据 Ait 本地工作区提交 [`8fed61fbb57c118d1632c9372499eb9a9ffb63b9`](https://github.com/ait-app/ait/tree/8fed61fbb57c118d1632c9372499eb9a9ffb63b9) 的现有文档与脚本，新增双语 `/docs/contributing/` 和 `/docs/development/`，并增加「参与开发 / Development」导航分组。文档首页与支持页提供入口；平台页将开发步骤统一链接到新指南。

| 核验范围 | Ait 来源（上述提交） |
| --- | --- |
| 仓库约束、定向测试、Rust 与文档规范 | `AGENTS.md`、`docs/policy/rust.md`、`docs/policy/documentation.md` |
| 工具链、Nix、安装与开发脚本 | `README.md`、`rust-toolchain.toml`、根 `package.json` |
| 桌面、移动端、本地 Web 与托管 Web 构建 | `apps/desktop/README.md`、`apps/mobile/README.md`、`apps/mobile/package.json`、ADR-184、ADR-188 |
| 代码职责、Provider 测试归属、SDK | `docs/architecture/README.md`、ADR-179、`packages/protocol/README.md`、`packages/client/README.md` |
| 格式、类型与 lint 检查入口 | `.github/workflows/ci.yml`、`scripts/check-ui.mjs` |
| daemon 统一授权与令牌、移除 headless 参数 | `docs/operations/headless-daemon.md`、`docs/operations/daemon.md`、ADR-201 |
| 在线业务使用 Hub、主机状态更新 | `docs/architecture/README.md`、ADR-204 |
| Pi、Oh My Pi、MiniMax Code 接入 | `docs/operations/pi.md`、`docs/operations/oh-my-pi.md`、`docs/operations/minimax-code.md` |
| MCP 自动注入与可选 Unix socket | `docs/operations/mcp.md`、ADR-202、ADR-203 |

官网开发要求与校验命令来自本仓库 `README.md`、`package.json`、`src/content.config.ts`、`scripts/verify-build.mjs`。贡献流程将现有工程约束整理为可执行步骤；Issue 预讨论与小改动建议是入门指引，不新增强制审批、CLA 或提交标题规则。

同步修正配置、平台、连接、支持、快速上手、Agent 接入及「为什么使用 Ait」中的相关说明。Windows 仅描述当前源码的客户端边界，没有新增未核验的下载链接。曾核对本地标签 `v0.1.20`（`98503c93`）的 `bins/daemon/src/config.rs`，确认该旧版使用 `run --headless` 且普通启动需要环境令牌。本次同步上游 `main` 后，下载与服务示例采用已发布的 v0.1.22，统一使用 `run` 与持久本地 API 令牌；保留旧参数迁移提示和当前源码开发入口。

本轮是文档与源码一致性更新，不代表商店构建、下载资产或真实 Provider 完成新的安装验收。沿用上游最新下载版本、商店入口与历史来源记录；后文旧基线用于追溯，本节列出的更新范围以本节为准。未变更 Rust 行为，不运行 Rust 测试或覆盖率。网站验证使用 Astro / TypeScript 检查、静态构建与生成站点校验，并预览新增文档及导航。

## 0.1.22 下载与 daemon 启动（2026-10-29）

macOS DMG 与两份独立 daemon 的 GitHub/COS 地址同步到 0.1.22。以已发布源码 [20baa527](https://github.com/ait-app/ait/tree/20baa5271d96ad34eef2940896d4437f28837cad) 的 `docs/operations/daemon.md`、`docs/operations/headless-daemon.md` 和 ADR-201 核对中英文独立 daemon、快速上手和服务配置：启动命令统一为 `run`，旧脚本删除 `--headless`；所有启动方式使用同一套机器授权与本地 API token 生成、持久化和环境覆盖规则。

已校验发布归档摘要、签名、公证及 CLI 帮助，执行官网检查、构建和生成页校验。该核对不包含生产账号授权与跨网重连的端到端验收。下方旧日期记录保留其当时的源码基线，本次变更范围以上述 0.1.22 记录为准。

## 为什么使用 Ait（2026-10-27）

新增中英文 `/docs/why-ait/`，放在「开始使用」分组首位，并从快速上手与 Docs 首页链接。参考 [Why Paseo?](https://paseo.sh/docs/why)围绕使用价值展开章节的方式，按产品负责人确认的优先顺序组织：多 Agent 统一使用、多主机统一管理、跨设备继续、完整开发工作区、多任务并行、中央中继、轻巧 daemon，最后说明任务运行在自己的主机上。中央中继的易用性、稳定性与连接延迟合并在同一节；页面摘要及其他文档中的入口说明同步突出前三项价值。

内容核对本地 Ait `1c0fddc3` 的 `README.md`、`docs/operations/daemon.md`、`docs/operations/headless-daemon.md`、`docs/reports/clients/relay-connect-latency.md`、`crates/relay/src/lib.rs`，以及本地 ait-server `faef60d` 的 `docs/relay-persistent-tunnel.md`、`docs/relay-implementation.md` 和 `docs/architecture.md`。这些资料支持 Rust 独立程序、无需桌面环境、出站中继、自动恢复、连接复用与持久隧道减少重复建连的说明。

多主机统一管理补充核对同一 Ait 提交的 `docs/decisions/clients/adr-124-automatic-online-host-import.md`、`apps/mobile/src/hooks/use-sidebar-workspaces-list.ts` 与 `apps/mobile/src/stores/sidebar-view-store.ts`：已发现主机分别建立连接，侧栏汇总各主机的工作区并支持主机筛选。页面中的多机示例是用户分别安排任务的场景，不表示自动分发任务、迁移会话或同步项目文件。

轻量和小内存适用性使用定性表述，不给出未经测量的常驻内存或最低 RAM 数字；主机还需承担 Agent 和项目工具的工作负载。延迟优势具体指连接与恢复开销，持久隧道以两端支持并建立连接为条件，不承诺任意网络都更快，也不暗示提高模型生成速度。未开展与 Paseo 的内存或公网延迟对比测试，不把源码中的缓冲配额、超时参数写成实测结果或性能保证。

持久隧道的默认启用状态以较新的 ait-server 操作说明为依据；Ait ADR-155 保留了较早的中心开关说明。公开章节不重复部署开关或声称所有发布版本均已启用。

## 快速上手章节（2026-10-27）

新增中英文 `/docs/quick-start/`，在文档导航最前面提供独立一级入口。参考 [Paseo 入门页](https://paseo.sh/docs)按安装方式引导、提供下一步阅读入口的组织方式，使用 Ait 的品牌样式与实际流程重新编写。

内容基于本站已核验的 Agent、平台、工作区、连接与独立 daemon 文档，并补充核对本地 Ait 提交 `1c0fddc3` 的 `README.md` 与 `docs/operations/headless-daemon.md`：桌面自动启动内置 daemon、本机使用无需 Ait 账户、无人值守主机通过 `ait-daemon login` 授权并以 `run --headless` 运行，以及其他设备通过同一账户连接。该本地源码核对仅用于这篇入门说明，不替代下方全站文档基线，也不代表发布版本的实机验收。

桌面安装与服务器安装作为两条路径；首次任务、检查 Diff 与跨设备继续作为共同流程。下载版本、测试资格与后台常驻配置链接到现有专项文档，避免在快速上手里重复维护。正文保留在中英文 Markdown 中，进入站内搜索、页内目录和 sitemap；官网首页、页脚与 Docs 首页均提供快速上手入口。

## 当前文档基线（2026-10-16）

本轮对照 [Ait `main` 源码快照](https://github.com/ait-app/ait/tree/5145d3ebc8f87216c47d7e960db04dac7d37058e)校对官网全部 8 类中英文 Docs，以及相关首页、支持、隐私与下载入口。提交为 `5145d3ebc8f87216c47d7e960db04dac7d37058e`；核对时从已 fetch 的 `origin/main` 导出独立快照，未以滞后的本地主分支作为依据。

这是源码与内容一致性校对，不是所有平台的安装或端到端验收。GitHub Release、Google Play 与 TestFlight 中的已发布构建可能早于该提交；官网不能把 `main` 中的新能力等同于每个商店构建都已包含，也不能把测试入口可见写成审核已通过或安装已验证。

| 官网内容 | Ait 原始资料（上述提交） |
| --- | --- |
| 快速开始、桌面安装、开发命令 | `README.md`、根目录 `package.json`、`apps/mobile/README.md` |
| 平台连接能力、Web 客户端与账户登录 | `apps/mobile/README.md`、`docs/operations/authing-client-login.md`、`apps/mobile/src/runtime/browser-account.web.ts` |
| 默认账户 API 与旧官方地址迁移 | `packages/client/src/account-session.ts`、`apps/mobile/src/runtime/native-account.native.ts` |
| Android / iOS 后台连接窗口 | `apps/mobile/src/runtime/native-account.native.ts`（`BACKGROUND_CONNECTION_GRACE_MS`） |
| 主机中继与凭据边界 | `docs/decisions/clients/adr-074-account-host-relay.md`、`docs/decisions/clients/adr-084-ios-account-relay.md` |
| daemon 监听、配置、数据目录与 token | `docs/operations/daemon.md` |
| Linux / macOS 无人值守模式、机器授权、持久 token | `docs/operations/headless-daemon.md` |
| 外部 MCP 入口与认证 | `docs/operations/mcp.md` |
| Codex 与 Claude 原生配置、能力差异 | `docs/reports/providers/provider-parity.md`、`docs/operations/claude-code.md`、`crates/provider/src/local/` |
| OpenCode 官方 ACP、版本相关能力与冷启动 | `docs/decisions/providers/adr-115-opencode-acp-provider.md`、`crates/provider/src/local/opencode/`；不再使用旧 ADR-074 的能力列表作为当前说明 |
| DeepSeek Harness 的 Web Host、profile 与写入所有权 | `docs/operations/deepseek-harness.md` |
| Antigravity AGY CLI、权限与能力限制 | `docs/operations/antigravity.md` |
| Worktree、Git / PR 主操作、工作区定时任务 | `docs/decisions/workspace/adr-060-workspace-create-worktree.md`、`adr-084-workspace-primary-git-action.md`、`adr-138-workspace-owned-schedules.md`（后两者位于同一目录） |
| 诊断导出、本地自动证据与滚动清理 | `docs/operations/diagnostics.md` |
| BI、Logo、留白、品牌色和生产 SVG | `docs/decisions/branding/adr-051-ait-brand-identity.md`、`assets/brand/README.md`；本轮核对后无需改动品牌规范 |

## 测试、下载与服务入口

- Google Play 封测链接为 `https://play.google.com/apps/testing/dev.ait.mobile`。2026-10-16 Console 核对仍为邮箱名单准入，未配置可自行加入的 Google Group。公开文案说明先申请、获资格后使用同一 Google 账号加入；名单成员和具体人数不写进官网。
- Google Play 目标受众按运营方确认设为 18 岁及以上，地区内容分级可能更高。链接不代表全球开放，实际可用性还取决于轨道发布状态、国家/地区、账号资格和设备。
- TestFlight 公开邀请为 `https://testflight.apple.com/join/fjc7g46u`；用户无需先邮件申请。链接来自现有网站配置，本轮没有核验 App Store Connect 的外部审核、剩余名额或实际安装。
- 桌面下载使用 [GitHub 最新 Release](https://github.com/ait-app/ait/releases/latest)入口，不在长期文档中写死“最新版本号”。国内 DMG 镜像当前明确标为 `0.1.3`，不把它当作动态最新版本。
- `https://ait-app.com` 是宣传与文档网站，`https://aitapp.cn/` 是账户与 Web 客户端入口，原生客户端默认账户 API 为 `https://aitapp.cn/api`。
- Google Play 资格与 opt-in 行为依据 [Google 官方测试说明](https://support.google.com/googleplay/android-developer/answer/9845334?hl=en)。商店审核与实机测试需要单独确认。

更改入口时，同时更新 `src/lib/site.ts`、中英文 `platforms.md`、`getting-started.md`、`support.md`、`daemon.md` 与相关界面文案；本轮已核对这些位置的一致性。

## 独立 daemon 文档（2026-10-18）

`/docs/daemon/` 对照 [ait-app/ait#362](https://github.com/ait-app/ait/pull/362) 编写；该 PR 合并并随正式版发布前，页面中的下载链接尚不可用。

| 官网内容 | Ait 原始资料 |
| --- | --- |
| 归档文件名、内含 `ait-daemon` 与 `LICENSE`、正式版与 beta 发布范围 | `scripts/release-assets.mjs`、`docs/operations/releasing.md`、`docs/decisions/clients/adr-158-standalone-daemon-release.md` |
| Linux glibc 2.28 基线 | `scripts/build-linux-daemon.sh`；本地在 Debian 10、Ubuntu 20.04、AlmaLinux 8 容器中启动验证，不等同于各发行版的完整实机验收 |
| macOS 签名与公证 | `.github/workflows/release.yml`；首次在真实 release 工作流中执行前未经验证 |
| 登录、`run --headless`、状态、重新授权与退出 | `docs/operations/headless-daemon.md`、`bins/daemon` 的 CLI 帮助 |

术语约定：**独立 daemon** 指单独发布的 `aitd` 程序（获取方式）；**无人值守模式** 指 `login` 授权后以 `run` 运行（运行方式），英文为 unattended mode。桌面内置的 daemon 与独立 daemon 是同一程序，但由桌面管理，不使用无人值守模式。中英文 Docs 统一使用这组用词，不再单独称作“headless 模式”。

下载表中的 GitHub 与 COS 链接、`VERSION=` 和 `v<版本>` 标签带有明确版本号，不使用“最新”动态入口。每次正式版由 [ait-realease](https://github.com/ait-app/ait-realease) 的发布编排在 COS 上传验证后同步更新，版本独立于国内 DMG 入口；手动修改时须保持中英文版本一致，否则编排会停止。SHA256SUMS 只在 GitHub Release 提供，COS 不镜像无版本号的校验文件。

## 历史内容与维护方式

首批三篇双语 Blog 是为本站编写的文章，不是 Ait 的版本发布记录。保留已发布文章的日期与 URL；跨端与介绍文章已添加带日期的更新提示，引导读者查看当前 Docs，避免把历史能力当成现在的限制。

设计参考 `https://paseo.sh/` 的产品展示与 Blog / Docs 信息架构；未复制其品牌、代码、用户评价、使用数据或功能宣称。Logo 始终来自 Ait 正式生产素材。

每次能力变化先核对实现及对应运维说明，再同步中英文 Markdown、搜索可见正文和相关界面文案。发生冲突时记录实际源码证据，不把过时 ADR、未执行的验收清单或计划中的功能当成已交付能力。完成后运行 `npm run check`、`npm run build`、`npm run verify` 并检查关键页面；网站检查通过不等于 Ait 产品实机验收通过。

## Privacy 与支持页面（2026-10-14）

Privacy 新增内容对照本地 Ait `0f079a35` 与 ait-server `6eec893` 阅读；同步修正 Docs、首页与下载页的账户连接说明，包括 iOS 登录、Web 控制台构建及默认账户服务地址。这是隐私政策初次补充时的来源记录；本轮产品能力校对以本页顶部的新基线为准。

| 内容 | 来源 |
| --- | --- |
| 登录身份、邮箱/手机号、Authing、会话、安全存储 | Ait `packages/client/src/account-session.ts`、`docs/operations/authing-client-login.md`；ait-server `docs/authing.md` |
| 主机元数据、中继信任边界、授权与撤销记录 | Ait `docs/decisions/clients/adr-074-account-host-relay.md`；ait-server `docs/architecture.md` |
| iOS 登录与 Web 控制台边界 | Ait `docs/operations/authing-client-login.md`、`apps/mobile/src/runtime/browser-account.web.ts`、`apps/mobile/README.md` |
| 音频、转写与可配置语音服务 | Ait `crates/voice/src/openai.rs`、移动端麦克风权限配置 |
| 通知令牌、注册与撤销 | Ait `apps/mobile/src/push-notifications/internal/subscriptions.ts`、`crates/metadata/src/push/service.rs` |
| 网站不包含分析脚本，文档使用静态搜索索引 | 本网站 `src/layouts/Base.astro`、`src/components/Search.astro`、`src/pages/[lang]/search.json.ts` |
| 商店支持与隐私链接要求 | [Apple Support URL](https://developer.apple.com/help/app-store-connect/reference/app-information/platform-version-information/)、[Apple 审核说明](https://developer.apple.com/app-store/review/)、[Google Play 商店联系方式](https://support.google.com/googleplay/android-developer/answer/9859152?hl=en)、[Google Play 用户数据政策](https://support.google.com/googleplay/android-developer/answer/10144311?hl=en) |

运营方于 2026-10-14 确认：线上账户、日志和备份没有固定保留期限，可以申请删除。中英文政策据此明确说明没有固定保留期限，并提供 `support@ait-app.com` 邮件申请入口；未承诺固定回复或删除完成期限。源码说明数据处理边界，实际删除的执行情况仍取决于服务运营。此次网站修改不实现 App 内账户删除，也不把服务端停用或软删除描述为永久删除。
