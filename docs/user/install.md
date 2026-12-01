# Install Remocode

Remocode runs coding agents on your computer (or server) and lets you control them from the desktop app, web app, or mobile app. Install Remocode on the machine where your agents will run first.

## Requirements

You need at least one installed, authenticated coding agent (provider) before starting a thread. You can launch Remocode first and set up providers from the [Welcome page](./welcome-page.md) or **Settings → Providers**.

## Command line

Installing the desktop app also installs the `remocode` command it bundles (see [The `remocode` command](#the-remocode-command) below).

| Task                          | Command                                                                       |
| ----------------------------- | ----------------------------------------------------------------------------- |
| Start server and open web app | `remocode` (or `remocode ./my-project`)                                       |
| Start server without browser  | `remocode serve`                                                              |
| Set up remote access          | `remocode up` ([Remote access](./remote-access.md))                           |
| Run in the background         | `remocode service install` ([Background service](./background-service.md))    |
| Update                        | `remocode update`                                                             |
| Reclaim database space        | `remocode doctor` ([Details](./background-service.md#reclaim-database-space)) |
| Uninstall                     | `remocode uninstall`                                                          |

If `remocode` reports a server is already running, connect with `remocode pair` or pass a separate `--base-dir`. Run `remocode --help` for all commands.

### Intel Macs

There is no standalone `remocode` binary for Intel Macs—use the desktop app instead.

## Desktop app

Download the desktop app from the [latest release](https://github.com/BlueOriginAI/Remocode/releases/latest).

### The `remocode` command

The desktop app bundles `remocode` and sets it up on first launch (manage anytime under **Settings → About → remocode command**). Use **Add to PATH** if needed, then open a new terminal.

- **Open a folder in the running desktop app**: Run `Remocode app` (or `Remocode app ../my-project`) from a terminal, or drag folders from your file manager onto the desktop sidebar.

### Windows Subsystem for Linux

Select a WSL distro in **Settings → Sharing & access** to run agents and projects inside WSL (install provider CLIs inside that distro). Remocode manages its own server runtime inside WSL automatically.

## Mobile app

Get the mobile app from the [product site](https://ide.remocode.cc/#remote). It connects to your server using [remote access](./remote-access.md).

- If the mobile app crashes on launch, open **Settings → Diagnostics** on the next launch to copy recent startup crash reports.

## Providers

Open **Settings → Providers** (web or desktop), select the environment, and enable the providers you use. Installation and sign-in always happen on the **environment's machine**.

| Provider         | Install and authenticate                                                                                                 | Guide                                     |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------- |
| **Codex**        | Connect with ChatGPT in Settings, or install [Codex CLI](https://developers.openai.com/codex/cli) and run `codex login`. | [Codex](./providers-codex.md)             |
| **Claude**       | Install [Claude Code](https://claude.com/product/claude-code) and run `claude auth login`.                               | [Claude](./providers-claude.md)           |
| **Cursor**       | Sign in in Settings or install [Cursor CLI](https://cursor.com/cli) and run `agent login`.                               | [Cursor](./cursor.md)                     |
| **Grok Build**   | Install [Grok Build CLI](https://x.ai/cli) and run `grok login`.                                                         | [Grok](./providers-grok.md)               |
| **Antigravity**  | Install managed runtime and sign in with Google in Settings.                                                             | [Antigravity](./providers-antigravity.md) |
| **OpenCode**     | Install [OpenCode](https://opencode.ai) and run `opencode auth login`.                                                   | [OpenCode](./providers-opencode.md)       |
| **Kiro**         | Install [Kiro CLI](https://kiro.dev/docs/cli/) and run `kiro-cli login`.                                                 | [Kiro](./providers-kiro.md)               |
| **Pi**           | Install [Pi](./providers-pi.md) (Node.js 22.19+) and run `pi` → `/login`.                                                | [Pi](./providers-pi.md)                   |
| **Muse Code**    | Install [Muse Code](https://dev.meta.ai/docs/muse-code) and run `muse login`.                                            | [Muse Code](./providers-muse.md)          |
| **fx**           | Install [fx](https://fx.sh) and run `fx login`.                                                                          | [fx](./providers-fx.md)                   |
| **ACP Registry** | Add GitHub Copilot and other agents in **Settings → Providers → Add provider → Show more**.                              | [ACP](./providers-acp.md)                 |

- **Binary path**: If a CLI isn't on the server's `PATH` (common with version managers), set **Binary path** in the provider's settings.
- **Updates**: Click **Update now** on outdated provider cards (supports Homebrew, mise `latest`, npm/pnpm/Yarn/Bun/Volta/Vite+, or the CLI's own updater; update Nix, Chocolatey, or pinned mise installs manually).
- **Multiple instances**: Add extra provider instances for separate accounts, API keys, or custom endpoints (mark secret env vars as sensitive).

### Provider check timeouts

If a working CLI times out during Remocode's readiness check, increase its probe deadline (in milliseconds) in the server's environment (or systemd override / `service.env`) and restart:

```bash
REMOCODE_CODEX_PROBE_TIMEOUT_MS=60000 REMOCODE_CLAUDE_PROBE_TIMEOUT_MS=60000 remocode serve
```

| Provider     | Environment variable                     |
| ------------ | ---------------------------------------- |
| Codex        | `REMOCODE_CODEX_PROBE_TIMEOUT_MS`        |
| Claude       | `REMOCODE_CLAUDE_PROBE_TIMEOUT_MS`       |
| Cursor       | `REMOCODE_CURSOR_PROBE_TIMEOUT_MS`       |
| Antigravity  | `REMOCODE_ANTIGRAVITY_PROBE_TIMEOUT_MS`  |
| Grok         | `REMOCODE_GROK_PROBE_TIMEOUT_MS`         |
| Kiro         | `REMOCODE_KIRO_PROBE_TIMEOUT_MS`         |
| fx           | `REMOCODE_FX_PROBE_TIMEOUT_MS`           |
| Pi           | `REMOCODE_PI_PROBE_TIMEOUT_MS`           |
| Muse Code    | `REMOCODE_MUSE_PROBE_TIMEOUT_MS`         |
| OpenCode     | `REMOCODE_OPENCODE_PROBE_TIMEOUT_MS`     |
| ACP Registry | `REMOCODE_ACP_REGISTRY_PROBE_TIMEOUT_MS` |

## Next steps

- [User guide index](./README.md): overview of how Remocode works.
- [Working with threads](./thread-sidebar.md): start tasks and organize parallel work.
- [Permission modes](./permission-modes.md): control when agents ask before acting.
- [Remote access](./remote-access.md): connect from another device.
- [Updating Remocode](./updating.md): keep apps, servers, and providers up to date.
