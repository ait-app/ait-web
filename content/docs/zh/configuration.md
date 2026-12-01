---
title: 服务配置
description: 启动独立 daemon，设置监听、数据目录和本机浏览器来源。
lang: zh
slug: configuration
group: reference
order: 6
---

macOS / Linux 桌面应用会管理它自带的 daemon，Windows 客户端连接远端主机。本页依据当前源码，适用于独立服务、源码开发或自定义连接；工具链与启动入口见[本地开发](/zh/docs/development/)。旧版发布包的命令差异见[独立 daemon](/zh/docs/daemon/)。

## 本机或直接连接服务

从 Ait 源码仓库根目录运行：

```sh
export AIT_SERVER_TOKEN="$(openssl rand -hex 32)"
cargo run -p daemon --bin daemon -- --listen 127.0.0.1:7316
```

此示例显式设置本地 API 凭据。所有启动方式都优先使用 `AIT_SERVER_TOKEN`，要求 32–256 字节可见 ASCII、无空格；未设置时自动生成并复用 `<data-dir>/local-api.token`（权限 `0600`）。不会从命令行、URL、TOML 或 `.env` 自动加载本地 API 凭据。

## 无人值守模式

独立 daemon 与桌面内置 daemon 共用授权和节点发布流程。Linux 或 macOS 主机登录后执行 `run` 即可保持在线；当前源码已移除 `--headless`。推荐使用已发布的[独立 daemon](/zh/docs/daemon/)，该文档包含下载、校验、安装、运行，以及用 tmux、systemd 或 launchd 保持运行的方法。也可以从 Ait 源码根目录构建并运行（源码构建的产物名为 `daemon`；发布归档中的同一个程序名为 `aitd`）：

```sh
cargo build --locked --release -p daemon --bin daemon
./target/release/daemon login
./target/release/daemon run
```

使用同一个系统用户和数据目录完成登录与运行。首次登录在终端显示网页地址和验证码，在浏览器中完成授权；以后启动 `run` 会恢复有效的机器授权。登录或退出前，先停止使用同一数据目录的 daemon。

授权后的 daemon 连接官方账户中心 `https://aitapp.cn/api`，需要中心提供机器授权服务。未设置 `AIT_SERVER_TOKEN` 时，首次启动生成并保存 `<data-dir>/local-api.token`，后续启动复用。显式环境变量优先，但不覆盖该文件；本地令牌与机器授权是不同凭据。

长时间后台运行使用系统已有的进程管理方式。daemon 没有 `service install` 子命令；配置与重新授权步骤见[无人值守 daemon 手册](https://github.com/ait-app/ait/blob/main/docs/operations/headless-daemon.md)。

## 常用配置项

| 参数 | 环境变量 | 默认值 |
| --- | --- | --- |
| `--data-dir` | `AIT_SERVER_DATA_DIR` | `~/.ait` (新安装；已有目录的查找顺序见下文) |
| `--listen` | `AIT_SERVER_LISTEN` | `127.0.0.1:7316` |
| `--config` | 无 | 数据目录中的 `config.toml`，不存在则跳过 |
| `--log-level` | `AIT_SERVER_LOG_LEVEL` | `info` |
| `--web-origin` | 无 | 不添加浏览器来源 |

配置优先级为命令行、环境变量、TOML、默认值。数据目录不接受 TOML 覆盖。显式指定的配置文件必须存在，未知字段与无效内容会拒绝启动。

未设置 `--data-dir` 或 `AIT_SERVER_DATA_DIR` 时，依次使用第一个已存在的 `~/.ait`、`~/.ait-server-desktop`、`~/.ait-server`；三者都不存在时创建 `~/.ait`。旧目录不会移动、重命名或合并；之后创建的 `~/.ait` 会优先于旧位置，需要保留特定目录的已有安装应显式指定 `--data-dir`。

独立 daemon 的默认监听是上表所列的回环地址。可信内网可使用 `aitd run --listen 192.168.1.10:7316`，或设置 `AIT_SERVER_LISTEN`。桌面内置 daemon 默认使用 `127.0.0.1:0`，监听地址和端口可在本机主机的守护进程设置中修改。如在启动时设定 `AIT_SERVER_TOKEN`，客户端填写该值；否则读取所用数据目录的 `local-api.token`。[局域网与 SSH 连接步骤](/zh/docs/connection/#直接连接)涵盖两种主机。

## 本机浏览器来源

浏览器来源需要显式配置 HTTP loopback origin，包含端口且不带路径。下面适用于本机 Expo Web 开发客户端：

```toml
listen = "127.0.0.1:7316"
log_level = "info"
web_origins = ["http://localhost:8081", "http://127.0.0.1:8081"]
```

也可以重复传入 `--web-origin`。宣传站域名不是 Agent 客户端来源；不要把官网与本地 Web 客户端混为一谈。

## 检查服务状态

```sh
curl http://127.0.0.1:7316/readyz
curl -H "Authorization: Bearer $AIT_SERVER_TOKEN" \
  http://127.0.0.1:7316/v1/server/info
```

`/healthz` 是存活检查，`/readyz` 是就绪检查。服务信息与 WebSocket 需要认证，客户端还需完成协议协商。上面的认证示例使用显式设置的环境变量；未设置该变量时，请使用数据目录中保存的本地 API 令牌。

## 指定 Provider 程序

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

只设置需要的变量，替换示例路径，并重启 daemon 使其生效。Provider 的认证与能力说明见 [Agent 接入](/zh/docs/providers/)。

## 从 MCP 客户端连接

启用 MCP 的 daemon 在自身监听地址提供 `/mcp/agents`，例如 `http://127.0.0.1:7316/mcp/agents`。外部 MCP 客户端需显式配置地址，并通过 `Authorization: Bearer` 请求头提供本地 API 令牌。

此入口可管理 Agent、工作区、终端与定时任务。新配置默认开启 MCP 和 Agent 注入：Codex、Claude、DSH ACP、MiniMax Code、OpenCode、Pi、Oh My Pi 与 Antigravity 可在打开原生会话时获得运行时专用连接；已有显式关闭配置保持关闭。外部 MCP 客户端按上面的方式显式连接。全部工具的输入与输出 Schema 见 [MCP 函数参考](/zh/docs/mcp-reference/)；自动注入的生效时机、各 Provider 的交付方式与可选 Unix socket 见 [MCP 手册](https://github.com/ait-app/ait/blob/main/docs/operations/mcp.md)。
