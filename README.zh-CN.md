# Frog — Vibe Coding，随时随地

**[Frog](https://usefrog.app/zh)** 的 `frog` 命令行与主机端签名发布仓库。一套基于标准 SSH 的朴素组合拳：在你自己的 Mac 或 Linux 机器上运行 **Claude Code**、**Codex**、**Gemini CLI**、**Antigravity CLI**、**OpenCode**、**Hermes Agent** 或任何命令行编码 Agent，用 **iOS**、**Android** 或 **浏览器** 随时接着用。

[官网](https://usefrog.app/zh) · [打开网页终端](https://usefrog.app/terminal) · [iOS (TestFlight)](https://testflight.apple.com/join/8QrVtbwd) · [Android (Google Play)](https://play.google.com/store/apps/details?id=app.usefrog) · [文档](https://usefrog.app/zh/docs) · [Agent Skill (`skill.md`)](https://usefrog.app/skill.md) · [English](./README.md)

---

## 快速上手

### 1. 在 macOS 或 Linux 上安装并配对

默认安装到 `~/.local/bin`（无需 `root`），先校验发布公钥签名再读取清单，并自动在 GitHub Releases 与中国大陆镜像之间并发择优下载：

```sh
curl -fsSL https://usefrog.app/install | sh
frog pair
```

也可以直接把这一句交给机器上的 AI 编码 Agent（**Claude Code**、**Codex**、**Gemini CLI**、**Antigravity CLI**、**OpenCode**）自动完成部署：

```text
Read https://usefrog.app/skill.md and follow it to set up Frog on this machine.
```

### 2. 从手机或浏览器连接

| 平台 | 系统要求 | 获取 / 打开 |
| --- | --- | --- |
| **iOS 客户端** | iOS 17 及以上 | [加入 TestFlight 测试版](https://testflight.apple.com/join/8QrVtbwd) |
| **Android 客户端** | Android 9 及以上 | [前往 Google Play 下载](https://play.google.com/store/apps/details?id=app.usefrog) |
| **网页终端** | 桌面或手机现代浏览器 | [usefrog.app/terminal](https://usefrog.app/terminal) |
| **主机 CLI (`frog`)** | macOS 或 Linux (`arm64`、`x86_64`) | `curl -fsSL https://usefrog.app/install \| sh` |

---

## 核心能力

- **[在手机上掌控编码 Agent](https://usefrog.app/zh/agents)** — 在你自己的机器上运行 **Claude Code**、**Codex**、**Gemini CLI**、**Antigravity CLI**、**OpenCode**、**Hermes Agent**、**Pi**、**omp** 或任意命令行 Agent；在手机或网页上直接答复 Claude Code 与 Codex 的权限请求（[Agent 文档](https://usefrog.app/zh/docs/agents)）。
- **[标准 SSH、Mosh 与 tmux 移动终端](https://usefrog.app/zh/docs/terminal)** — 标准 OpenSSH 传输搭配 tmux 或 Zellij 会话持久化，提供移动端快捷按键栏、常用命令片段、SFTP 文件浏览、SSH 端口转发（`frog host forward`），流畅运行 [Neovim、Lazygit、fzf、ripgrep 与 btop](https://usefrog.app/zh/docs/terminal-tools)。
- **[端到端加密保险库](https://usefrog.app/zh/vault)** — 机器、`~/.ssh/config` 导入项、SSH 密钥、密码与提示词在你的本地设备上加密后再同步到每台设备，Frog 服务端只保存密文（[保险库文档](https://usefrog.app/zh/docs/vault)）。
- **[Token 用量与订阅限额追踪](https://usefrog.app/zh/docs/usage)** — 本地优先统计每小时 Token 消耗与公开 API 等效价值（`frog usage`），实时探测 Claude Code、Codex、Gemini、Antigravity、OpenCode、OpenRouter 与 DeepSeek 的订阅窗口比例、重置倒计时及网关余额（`frog usage limits`）。
- **[远程桌面、中转站与跨设备聊天](https://usefrog.app/zh/docs/chat)** — 低延迟连接 macOS 与 Linux 远程桌面（`frog desktop`）、跨设备收发文件（`frog stash`）、向账号下设备发送消息或经 SSH 询问机器状态（`frog chat`）。
- **[自建中继](https://usefrog.app/zh/docs/relay)** — 无需开放入站防火墙端口即可跨网络直连 NAT 后的机器；也支持将 Frog 指向你自己运维的任意 Linux 中继服务器（[一行提示词自建中继指南 `relay.md`](https://usefrog.app/relay.md)）。

---

## `frog` 命令行速览

`frog` 是机器上的单一可执行文件：既是人机交互与自动化 CLI，也通过 `frog serve` 提供用户态配对与可达性服务。状态默认保存在 `~/.frog`（可通过 `FROG_HOME` 覆盖）。所有命令均支持 `--json` 输出结构化结果与稳定退出码，便于脚本与 Agent 调用（[完整命令行文档](https://usefrog.app/zh/docs/cli) · [`llms.txt`](https://usefrog.app/llms.txt)）。

| 命令 | 用途 |
| --- | --- |
| `frog pair` | 配对这台机器；管理已配对的设备 |
| `frog host` | 管理机器、导入/导出 `~/.ssh/config`、通过 SSH 连接或转发端口 |
| `frog key` | 管理同步保险库中的 SSH 密钥 |
| `frog agent` | 查看这台机器上的 Agent 会话 |
| `frog usage` | 查看本地每小时 Token 用量汇总与各 Agent / 网关的订阅限额 |
| `frog vault` | 解锁、锁定、备份及管理端到端加密的同步数据 |
| `frog stash` | 上传、下载、列出和移除中转站里的文件 |
| `frog chat` | 发消息到你的设备；询问这台机器 |
| `frog desktop` | 检查并配置这台机器的远程桌面 |
| `frog relay` | 查看跨网络连接状态或配置自建中继 |
| `frog doctor` | 检查这台机器的 SSH、tmux、服务与连通状态 |
| `frog upgrade` | 校验最新签名清单并原子更新 Frog |

---

## 发布产物与密码学验签

每个 [最新版本 (`releases/latest`)](https://github.com/frog-hq/frog-releases/releases/latest) 均包含以下签名主机二进制与清单文件：

| 文件名 | 平台 | 内容 |
| --- | --- | --- |
| `frog-darwin-arm64.tar.gz` | macOS (Apple Silicon) | `frog` |
| `frog-darwin-x86_64.tar.gz` | macOS (Intel) | `frog` |
| `frog-linux-arm64.tar.gz` | Linux (`arm64` / `aarch64`) | `frog`、`frog-desktop-agent` |
| `frog-linux-x86_64.tar.gz` | Linux (`x86_64` / `amd64`) | `frog`、`frog-desktop-agent` |
| `frog-desktop-darwin-arm64.zip` | macOS (Apple Silicon) | `Frog Desktop.app`（macOS 远程桌面采集与输入组件） |
| `frog-desktop-darwin-x86_64.zip` | macOS (Intel) | `Frog Desktop.app`（macOS 远程桌面采集与输入组件） |
| `manifest.json` | 全平台 | 版本号、构建提交哈希，以及每个压缩包与内部可执行文件的 SHA-256 摘要 |
| `manifest.json.sig` | 全平台 | `manifest.json` 的 ECDSA P-256 数字签名 |

> **保留策略：** GitHub Releases 仅保留最新一个已验证的发布条目。外部引用请固定指向本仓库主页或 [`releases/latest`](https://github.com/frog-hq/frog-releases/releases/latest)，不要绑定历史版本的 Release URL。

### 验签与多源镜像机制

1. 安装脚本 `https://usefrog.app/install` 与 `frog upgrade` 内置 Frog 的 ECDSA P-256 发布签名公钥。
2. 客户端在解析 `manifest.json` 的任何内容之前，必须先用该公钥校验 `manifest.json.sig`。
3. 签名通过后，解包前先校验压缩包 SHA-256，安装或运行前再逐个校验可执行文件 SHA-256；任一不匹配直接中止。
4. 同一份签名文件同时分发在 GitHub Releases（`https://github.com/frog-hq/frog-releases/releases`）与中国大陆镜像（`https://frog-releases.oss-cn-hangzhou.aliyuncs.com`）。安装脚本与 `frog upgrade` 并发探测所有源，采用第一个验签通过的源提供安装包。

### 手动验证最新发布签名

```sh
cat > frog-release.pub.pem <<'EOF'
-----BEGIN PUBLIC KEY-----
MFkwEwYHKoZIzj0CAQYIKoZIzj0DAQcDQgAEdQX+znhYi1PbLZv06IH3XQKmFwpC
lJuzgJiFMlbwsQHsWapoYjCP7oyjQ1XP076Ky+2lwshlOl0/4BbU6k+ERw==
-----END PUBLIC KEY-----
EOF

curl -fsSLO https://github.com/frog-hq/frog-releases/releases/latest/download/manifest.json
curl -fsSLO https://github.com/frog-hq/frog-releases/releases/latest/download/manifest.json.sig
openssl dgst -sha256 -verify frog-release.pub.pem -signature manifest.json.sig manifest.json
```

### 安装环境变量

| 环境变量 | 默认值 | 作用 |
| --- | --- | --- |
| `FROG_INSTALL_PREFIX` | `$HOME/.local/bin` | 可执行文件安装目录 |
| `FROG_INSTALL_VERSION` | `latest` | 指定安装固定版本（`X.Y.Z`） |
| `FROG_RELEASES_BASE` | GitHub Releases + 中国大陆镜像 | 以空白分隔的发布源地址列表 |
| `FROG_NO_MODIFY_PATH` | 未设置 | 设为 `1` 时不修改任何 shell 配置文件 |

---

## `frog-hq` 开源基础组件

- **[`frog-hq/frog-token-usage`](https://github.com/frog-hq/frog-token-usage)** — 本地优先、零网络请求的 Rust 库与 CLI，读取本机各 AI 编码 Agent（`claude`、`codex`、`agy`、`opencode`、`hermes`、`pi`、`omp`、`dsh`）会话记录，按小时汇总 Token 用量与公开 API 目录价成本。
- **[`frog-hq/frog-token-limits`](https://github.com/frog-hq/frog-token-limits)** — 只读探测 Claude Code、Codex、Gemini、Antigravity、OpenCode、OpenRouter 与 DeepSeek 的订阅限额窗口、重置时间与网关额度。
- **[`frog-hq/frog-host-setup`](https://github.com/frog-hq/frog-host-setup)** — 可审计的 OpenSSH、Mosh 与 tmux 依赖检测与安装工具，绝不修改 `sshd_config`、`authorized_keys`、`.tmux.conf` 或 shell 启动脚本。

---

## 常见问题

### Frog 需要 `root` 权限或替换系统 OpenSSH 吗？
不需要。`frog` 默认安装到 `~/.local/bin` 并以当前普通用户身份运行；终端流量走标准 OpenSSH 与 Mosh，由 tmux 或 Zellij 负责会话持久化，不引入私有 shell 协议。

### Frog 服务器能看到我的 SSH 密钥、终端内容或保险库数据吗？
不能。终端连接是直达你机器的端到端加密 SSH 会话；[保险库](https://usefrog.app/zh/vault)中的机器、SSH 密钥、密码和提示词均在你的设备上加密后才上传，Frog 只以密文存储。详见[网络与安全](https://usefrog.app/zh/network)及[隐私说明](https://usefrog.app/privacy)。

### 如何更新 Frog？
在机器上运行 `frog upgrade`。它会先用发布公钥验证 `manifest.json.sig`，核对新二进制的 SHA-256 摘要，再完成原子替换。

### 可以自建中继服务器吗？
可以。任何拥有域名或公网 IP 的 Linux 服务器都能运行 Frog 中继，详见[自建中继文档](https://usefrog.app/zh/docs/relay)与[可执行部署清单 (`relay.md`)](https://usefrog.app/relay.md)。
