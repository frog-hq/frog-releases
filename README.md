# Frog — Vibe Coding, Anywhere

Signed `frog` CLI and host releases for **[Frog](https://usefrog.app)** — a toolkit built on standard SSH. Run **Claude Code**, **Codex**, **Gemini CLI**, **Antigravity CLI**, **OpenCode**, **Hermes Agent**, or any command-line coding agent on your own Mac or Linux machine, and stay in control from **iOS**, **Android**, or **the browser**.

[Website](https://usefrog.app) · [Open Web Terminal](https://usefrog.app/terminal) · [iOS (TestFlight)](https://testflight.apple.com/join/8QrVtbwd) · [Android (Google Play)](https://play.google.com/store/apps/details?id=app.usefrog) · [Documentation](https://usefrog.app/docs) · [Agent Skill (`skill.md`)](https://usefrog.app/skill.md) · [简体中文](./README.zh-CN.md)

---

## Quickstart

### 1. Install on macOS or Linux

Installs to `~/.local/bin` by default (no `root` required), verifies the cryptographic signature before reading the release manifest, and pairs the machine with your phone or browser:

```sh
curl -fsSL https://usefrog.app/install | sh
frog pair
```

Or hand setup directly to an AI coding agent (**Claude Code**, **Codex**, **Gemini CLI**, **Antigravity CLI**, **OpenCode**):

```text
Read https://usefrog.app/skill.md and follow it to set up Frog on this machine.
```

### 2. Connect from any device

| Surface | Requirement | Get / Open |
| --- | --- | --- |
| **iOS App** | iOS 17 or later | [Join on TestFlight (Beta)](https://testflight.apple.com/join/8QrVtbwd) |
| **Android App** | Android 9 or later | [Get on Google Play](https://play.google.com/store/apps/details?id=app.usefrog) |
| **Web Terminal** | Desktop or mobile browser | [usefrog.app/terminal](https://usefrog.app/terminal) |
| **Host CLI (`frog`)** | macOS or Linux (`arm64`, `x86_64`) | `curl -fsSL https://usefrog.app/install \| sh` |

---

## What You Can Do with Frog

- **[Run Coding Agents from Your Phone](https://usefrog.app/agents)** — Keep **Claude Code**, **Codex**, **Gemini CLI**, **Antigravity CLI**, **OpenCode**, **Hermes Agent**, **Pi**, **omp**, or custom CLI workflows running on your own hardware. Answer Claude Code and Codex permission requests remotely from iOS, Android, or the browser ([Agent docs](https://usefrog.app/docs/agents)).
- **[Standard SSH, Mosh & tmux Mobile Terminal](https://usefrog.app/docs/terminal)** — Direct OpenSSH transport with tmux or Zellij session persistence, customizable mobile key deck, snippets, SFTP file browser, port forwarding (`frog host forward`), and crisp rendering for [Neovim, Lazygit, fzf, ripgrep, and btop](https://usefrog.app/docs/terminal-tools).
- **[End-to-End Encrypted Vault](https://usefrog.app/vault)** — Machines, `~/.ssh/config` imports, SSH keys, passwords, and prompts are encrypted on your device before sync. Frog stores your items only as ciphertext ([Vault docs](https://usefrog.app/docs/vault)).
- **[Token Usage & Subscription Quota Tracking](https://usefrog.app/docs/usage)** — Local-first hourly token accounting (`frog usage`) and live rate-limit / quota-window checks (`frog usage limits`) across Claude Code, Codex, Gemini, Antigravity, OpenCode, OpenRouter, and DeepSeek.
- **[Remote Desktop, Stash & Device Chat](https://usefrog.app/docs/chat)** — Stream remote desktop sessions (`frog desktop`) from macOS or Linux, transfer files across devices (`frog stash`), and message your devices or query a machine over SSH (`frog chat`).
- **[Self-Hostable Relay](https://usefrog.app/docs/relay)** — Reach machines across networks without opening inbound firewall ports, or point Frog at a Linux relay you operate yourself ([executable relay setup recipe](https://usefrog.app/relay.md)).

---

## `frog` CLI Overview

`frog` is the single executable on a host machine: both the command you type and `frog serve`, the user-space service behind pairing and reachability. State lives in `~/.frog` (`FROG_HOME` overrides it). Every command supports `--json` with structured errors and stable exit codes for scripting and AI agent tool calls ([CLI reference](https://usefrog.app/docs/cli) · [`llms.txt`](https://usefrog.app/llms.txt)).

| Command | Purpose |
| --- | --- |
| `frog pair` | Pair this machine with your phone or browser; manage paired devices |
| `frog host` | List, connect to, import (`~/.ssh/config`), export, or forward ports over SSH |
| `frog key` | Manage SSH keys in your synced vault |
| `frog agent` | Inspect coding agent sessions on this machine |
| `frog usage` | Report local hourly token usage and live subscription / gateway quota limits |
| `frog vault` | Unlock, lock, back up, and manage end-to-end encrypted synced data |
| `frog stash` | Upload, download, list, and remove files across devices |
| `frog chat` | Send messages to your devices or ask about this machine |
| `frog desktop` | Configure and inspect remote desktop readiness on macOS or Linux |
| `frog relay` | Inspect cross-network connectivity or configure a custom relay |
| `frog doctor` | Verify SSH, tmux, service health, and reachability on this machine |
| `frog upgrade` | Verify the latest signed release manifest and atomically self-update |

---

## Release Artifacts & Cryptographic Verification

Every [latest release](https://github.com/frog-hq/frog-releases/releases/latest) publishes signed host binaries alongside `manifest.json` and `manifest.json.sig`:

| Asset | Platform | Contents |
| --- | --- | --- |
| `frog-darwin-arm64.tar.gz` | macOS (Apple Silicon) | `frog` |
| `frog-darwin-x86_64.tar.gz` | macOS (Intel) | `frog` |
| `frog-linux-arm64.tar.gz` | Linux (`arm64` / `aarch64`) | `frog`, `frog-desktop-agent` |
| `frog-linux-x86_64.tar.gz` | Linux (`x86_64` / `amd64`) | `frog`, `frog-desktop-agent` |
| `frog-desktop-darwin-arm64.zip` | macOS (Apple Silicon) | `Frog Desktop.app` (remote desktop capture & input) |
| `frog-desktop-darwin-x86_64.zip` | macOS (Intel) | `Frog Desktop.app` (remote desktop capture & input) |
| `manifest.json` | All | Release version, commit hash, and SHA-256 of every archive, bundle, and executable inside |
| `manifest.json.sig` | All | ECDSA P-256 signature over `manifest.json` |

> **Retention:** Only the newest release entry is kept on GitHub Releases. Always link to the repository root or [`releases/latest`](https://github.com/frog-hq/frog-releases/releases/latest) rather than a specific version URL.

### How verification and mirror selection work

1. `https://usefrog.app/install` and `frog upgrade` carry Frog's ECDSA P-256 release signing public key.
2. Before reading a single line of `manifest.json`, the client verifies `manifest.json.sig` against that public key.
3. Every archive and every unpacked executable is SHA-256-verified against `manifest.json` before anything is installed or run. Any mismatch fails closed.
4. The exact same signed files are served from GitHub Releases (`https://github.com/frog-hq/frog-releases/releases`) and Frog's mirror in mainland China (`https://frog-releases.oss-cn-hangzhou.aliyuncs.com`). Clients probe configured sources concurrently and use the first source whose signature verifies.

### Verify the latest release manually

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

### Installer environment overrides

| Variable | Default | Effect |
| --- | --- | --- |
| `FROG_INSTALL_PREFIX` | `$HOME/.local/bin` | Target directory for installed executables |
| `FROG_INSTALL_VERSION` | `latest` | Pin an exact version (`X.Y.Z`) |
| `FROG_RELEASES_BASE` | GitHub Releases + China mirror | Whitespace-separated list of release base URLs |
| `FROG_NO_MODIFY_PATH` | unset | Set to `1` to leave shell profiles untouched |

---

## Open-Source Components in `frog-hq`

- **[`frog-hq/frog-token-usage`](https://github.com/frog-hq/frog-token-usage)** — Local-first Rust library and CLI that reads AI coding agent session files (`claude`, `codex`, `agy`, `opencode`, `hermes`, `pi`, `omp`, `dsh`) and computes hourly token usage and API list-price cost without network calls.
- **[`frog-hq/frog-token-limits`](https://github.com/frog-hq/frog-token-limits)** — Read-only rate-limit, quota-window, reset-timer, and gateway probe for Claude Code, Codex, Gemini, Antigravity, OpenCode, OpenRouter, and DeepSeek.
- **[`frog-hq/frog-host-setup`](https://github.com/frog-hq/frog-host-setup)** — Auditable OpenSSH, Mosh, and tmux prerequisite installer and verifier that never edits `sshd_config`, `authorized_keys`, `.tmux.conf`, or shell startup files.

---

## FAQ

### Does Frog require `root` or replace OpenSSH?
No. `frog` installs to `~/.local/bin` and runs under your regular user account. Terminal sessions use standard OpenSSH and Mosh, with tmux or Zellij for persistence — no custom shell protocol.

### Can Frog servers read my SSH keys, terminal traffic, or vault?
No. Terminal connections are end-to-end encrypted SSH sessions to your machine, and [Vault](https://usefrog.app/vault) items (machines, SSH keys, passwords, prompts) are encrypted on your device before upload so Frog stores only ciphertext. See [Network & security](https://usefrog.app/network) and [Privacy](https://usefrog.app/privacy).

### How do I update Frog?
Run `frog upgrade` on the host machine. It verifies `manifest.json.sig` against Frog's release signing key, checks SHA-256 digests for the new binaries, and swaps them atomically.

### Can I run my own relay server?
Yes. Any Linux server with a domain or public IP can run a Frog relay; see [Custom relays](https://usefrog.app/docs/relay) and the [self-host recipe (`relay.md`)](https://usefrog.app/relay.md).
