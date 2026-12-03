---
title: Agent 接入
description: 接入 Codex、Claude Code、OpenCode、DeepSeek Harness、Antigravity、Pi、Oh My Pi 与 MiniMax Code，复用原生登录和配置。
lang: zh
slug: providers
group: start
order: 3
---

先在运行 Agent 的工作电脑上安装并认证所需工具，再在 Ait 新建会话时选择它。手机和网页连接这台电脑，无需在手机上安装 Agent CLI。Ait 不提供模型订阅；模型、额度和费用由你配置的服务决定。

新增 Provider 与能力以工作主机的 daemon 和原生 CLI 版本为准；当前源码文档不代表每个商店测试版都已包含。

## Codex

Ait 使用本机的 `codex app-server`。先确认 Codex 可以在工作电脑的终端独立运行，并完成原生登录。创建会话时，模型、推理等级、权限和其他选项以 Ait 从本机 Codex 读取的目录为准。

Codex 的指令、技能、工具、认证与原生会话仍由 Codex 管理。版本相关能力以当前 CLI 实际提供的选项为准；不要把其他 Agent 的文件回退能力套用到 Codex。

## Claude Code

在工作电脑安装 Claude Code 后，检查登录状态：

```sh
claude --version
claude auth login
claude auth status
```

在 Ait 选择 **Claude Code**。使用本机 CLI 提供的权限模式。v0.2.25 起，普通新会话默认进入自动请求权限的模式。可用模型、推理等级与模式来自本机 CLI。工具审批和 Claude 的提问会显示在会话中。

Claude Code 保留自己的认证，并加载用户、项目和本地设置，包括 `CLAUDE.md`、技能和 MCP。Ait 支持图片与文本附件、会话恢复及原生检查点回退；文件回退只涵盖 Claude 检查点跟踪的文件。详情见 [Claude Code 手册](https://github.com/ait-app/ait/blob/main/docs/operations/claude-code.md)。

## OpenCode

在工作电脑安装、配置并登录 `opencode`。Ait 通过官方 **`opencode acp`** 连接，模型、推理选项与模式从当前项目的原生目录读取，包括该安装实际提供的 Build、Plan 或自定义主 Agent。

支持文本对话、工具进度、原生权限审批、取消和会话恢复；已有原生会话的列举与导入、图片输入、提问表单取决于安装版本提供的 ACP 能力。原生支持时，审批可以包含一次性允许、持久允许或拒绝。较旧 CLI 不一定提供所有选项。

OpenCode 管理认证、项目配置和历史，继续读取原生 MCP 设置。兼容的主机可在打开 ACP 会话时注入 [Ait MCP](/zh/docs/agent-tools/)，无需修改项目配置。Ait 不提供 OpenCode 原生 rewind。目录加载失败时先检查 CLI 与应用诊断，再刷新 Provider。

协议和版本差异见 [OpenCode ACP 接入说明](https://github.com/ait-app/ait/blob/main/docs/decisions/providers/adr-115-opencode-acp-provider.md)。

## DeepSeek Harness

先安装并配置 DeepSeek Harness，使 `dsh` 能在工作电脑运行。Ait 优先发现 CLI，也能识别包含 CLI 的受支持 DSH 桌面安装包。安装或升级后，重启 Ait daemon 重新发现。

默认使用 **web profile 的原生交互 Host**。模型与推理选项从本机配置读取；情景模式来自该 profile 的插件预设，权限预设单独选择。支持对话、附件、原生能力允许的图片、审批、提问、恢复与已有会话导入。

桌面 profile 中的插件不会自动复制到 web profile。需要其他已配置 Web Host 的 profile 时，在启动 daemon 前设置：

```sh
export AIT_SERVER_DEEPSEEK_HARNESS_PROFILE=team-web
```

MCP 和插件在 DSH 对应 profile 中管理。已有原生会话被 DSH 桌面占用时，先让原程序释放写入所有权再继续；导入历史不会替你接管正在执行的会话。详情见 [DeepSeek Harness 手册](https://github.com/ait-app/ait/blob/main/docs/operations/deepseek-harness.md)。

## Antigravity CLI

Ait 使用 **AGY CLI**；只安装 Antigravity IDE 并不足够。安装 CLI 后，在工作电脑终端运行 `agy` 完成原生登录，再在 Ait 中选择 Antigravity。

主会话通过官方 `agy acp` 接口运行，模型来自 `agy models`。支持 ACP 的旧版 CLI 可继续使用其握手声明的能力；不支持 ACP 的 CLI 需要升级。支持多轮文本、文本附件、工具进度、用量与 conversation 恢复。Local Permissions 和 Accept Edits 会在 AGY 请求工具审批时暂停并展示原生选项；Ait 将你选择的选项回传。Full Access 会自动批准工具调用；无人值守 Bot 仍会拒绝交互审批。开启 MCP 注入后，Ait 可在新的 ACP 会话中注入编排 MCP；此路径已用 AGY 1.5.18 验证。请按任务需要配置 AGY 的原生权限，Ait 不会改写全局规则。

AGY 的 `ask_question` 工具使用统一提问卡片：可选择一个或多个选项，也可填写自由回答，提交后本轮继续。不发送受支持表单的旧版 AGY 会继续在聊天中提问。支持 PNG/JPEG/GIF/WebP 图片输入、文本附件、多轮文本、工具进度、用量与 conversation 恢复；运行中追加指导、完整原生历史导入和 rewind 尚未接入。安装、权限与诊断说明见 [Antigravity CLI 手册](https://github.com/ait-app/ait/blob/main/docs/operations/antigravity.md)。

## Pi

先在工作主机安装并配置 Pi，确认 `pi --version` 和交互式 `pi` 可用。Ait 使用 `pi --mode rpc`，要求 Pi 1.2 或更新版本；已验证基线为 `@earendil-works/pi-coding-agent` 1.2.0，不兼容旧的 0.x RPC 版本。

模型来自原生目录，使用 `provider/model` 标识。支持对话、原生模型接受的图片、工具进度、取消、会话恢复，以及原生历史列举、导入和显式刷新。Pi 自己维护认证、工具、扩展、项目信任和会话文件；Ait 不提供 Pi 模式选择或原生 rewind。导入前停止其他写入同一会话的 Pi 进程。细节见 [Pi 手册](https://github.com/ait-app/ait/blob/main/docs/operations/pi.md)。

## Oh My Pi

Oh My Pi（`omp`）与 Pi 是独立的 Provider，安装、配置和会话不能互换。先在工作主机完成原生安装与登录，确认 `omp --version` 可用，再在 Ait 选择 **Oh My Pi**。最低支持官方 18.12.6（RPC v2）；当前按 18.18.8 验证。

Ait 直接通过官方 `omp --mode rpc-ui` 的原生 JSONL RPC 连接，不再提供 ACP 桥接入口。支持动态模型与推理选项、原生审批和结构化问答、图片与文本附件、子 Agent 展示、会话列表、后台子 Agent 记录与恢复。工具、MCP 和扩展继续由 OMP 管理；原生权限不等同于操作系统沙箱。能力与限制见 [Oh My Pi 手册](https://github.com/ait-app/ait/blob/main/docs/operations/oh-my-pi.md)。

## MiniMax Code

Ait 使用 MiniMax Code 的 `mcode acp`，不是 `mmx` 多媒体/API CLI。按 [MiniMax Code 手册](https://github.com/ait-app/ait/blob/main/docs/operations/minimax-code.md)准备受支持的 Node.js、安装原生 CLI 并运行 `mcode login`；确认 `mcode --version` 后重启 daemon、刷新 Provider 目录。

选择 **MiniMax Code** 后，模型、思考等级、工作模式和权限选项来自已登录的原生程序。支持文本与图片、流式回复、工具进度、审批、停止和 Ait 会话恢复；暂不提供外部会话导入、回退或实时语音。手册记录的验证版本为 0.7.1；以实际目录中可用的模型为准，目录变化后刷新并重新选择。

## 指定程序路径

桌面进程找不到 CLI，或需要使用非标准安装时，在启动 daemon 或开发入口前设置对应变量。只设置你需要的项，并替换为真实的可执行文件路径：

```sh
export AIT_SERVER_CODEX_BIN=/absolute/path/to/codex
export AIT_SERVER_CLAUDE_BIN=/absolute/path/to/claude
export AIT_SERVER_OPENCODE_BIN=/absolute/path/to/opencode
export AIT_SERVER_DEEPSEEK_HARNESS_BIN=/absolute/path/to/dsh
export AIT_SERVER_ANTIGRAVITY_BIN=/absolute/path/to/agy
export AIT_SERVER_PI_BIN=/absolute/path/to/pi
export AIT_SERVER_OMP_BIN=/absolute/path/to/omp
export AIT_SERVER_MINIMAX_CODE_BIN=/absolute/path/to/mcode
```

这些变量选择程序，不保存模型服务凭据。修改后重启对应 daemon；只重开网页或手机页面不会改变工作主机的启动环境。

## 选择合适的 Provider

新建或继续会话前，检查当前工作主机返回的模型、模式与权限。每个 Provider 的能力由原生程序和 Ait 适配器共同决定；权限模式不能替代操作系统隔离。

完成接入后，继续 [创建工作区](/zh/docs/workspaces/)。遇到不可用、登录或额度问题，查看 [常见问题与支持](/zh/docs/support/)。

[Agent 工具与 Skill](/zh/docs/agent-tools/)
