# CLI reference (`remocode`)

The `remocode` command runs and manages Remocode servers, background services, remote access, threads, workflows, and diagnostics. Run `remocode --help` or `remocode <command> --help` for full flags.

See [Install Remocode](./install.md#command-line) for installation (`curl -fsSL https://github.com/BlueOriginAI/Remocode/releases/latest/download/install.sh | sh`, `irm https://github.com/BlueOriginAI/Remocode/releases/latest/download/install.ps1 | iex`).

## Running and connecting

| Command                              | Description                                                                                                                            |
| ------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------- |
| `remocode [path]` / `remocode start` | Start a foreground server and open the web app (optionally in a project directory).                                                    |
| `remocode serve`                     | Start the server without opening a browser (`--lan`, `--tailscale-serve`, `--host`, `--port`, `--base-dir`).                           |
| `Remocode app [path]`                | Open a directory as a project/thread in the running desktop app.                                                                       |
| `remocode up`                        | Interactive setup for remote access (Remocode Connect and/or LAN) plus background service (`--connect`, `--lan`, `--no-lan`, `--yes`). |
| `remocode connect`                   | Manage Remocode Connect (`remocode connect`, `status`, `login`, `logout`, `link`, `unlink`).                                           |
| `remocode status`                    | Show how other devices can reach this host (`--json`).                                                                                 |
| `remocode pair`                      | Generate a one-time pairing URL / QR code (`--tailscale`, `--scope <scope>`).                                                          |

## Background service and updates

| Command                                   | Description                                                                                                                                         |
| ----------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| `remocode service`                        | Manage the background service (`install`, `status`, `restart`, `uninstall`, `protect [--undo]`). See [Background service](./background-service.md). |
| `remocode update [version]`               | Update `remocode` and the service (`--channel nightly`, `--allow-downgrade`, `--yes`).                                                              |
| `remocode install` / `remocode uninstall` | Install or remove the `remocode` launcher and background service (keeps `~/.remocode/userdata`).                                                    |

## Threads, projects, and workflows

| Command             | Description                                                                                                                                                                                                         |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `remocode thread`   | Script threads on the host (`start`, `send`, `show`, `list`; supports `--wait`, `--json`, `--worktree`, `--provider`, `--model`, `--option`). See [Host scripts](./outside-agents.md#host-scripts-remocode-thread). |
| `remocode project`  | Manage projects on the host (e.g. `remocode project add <path> --track <folder>`).                                                                                                                                  |
| `remocode workflow` | Start and steer durable workflows (`start`, `list`, `show`, `resume`, `cancel`, `questions`, `signal`, `withdraw`, `hooks`, `store`). See [Workflows](./workflows.md).                                              |

## Environments, auth, themes, and policy

| Command                | Description                                                                                                                                                  |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `remocode environment` | Link or manage peer environments (`remocode environment link <addr> --pairing-code <code> --access <mode>`, `--from <file>`).                                |
| `remocode auth`        | Manage pairing codes, sessions, and Remocode Connect device approvals (`pairing create`, `session list/revoke/issue`, `connect-device list/approve/revoke`). |
| `remocode theme`       | Manage server-published themes (`set <id>`, `clear`, `show`). See [Appearance](./appearance.md#environment-themes).                                          |
| `remocode policy`      | Validate, inspect, and generate MDM/GPO templates for [managed policies](./managed-policy.md) (`check`, `show`, `settings`, `templates`).                    |

## Diagnostics and maintenance

| Command                  | Description                                                                                                |
| ------------------------ | ---------------------------------------------------------------------------------------------------------- |
| `remocode doctor`        | Inspect database size and reclaim disk space (`--dry-run`, `--fix`).                                       |
| `remocode browser setup` | One-time Linux host setup (AppArmor sandbox profile, libraries, fonts) for the headless preview browser.   |
| `remocode trace summary` | Summarize local server trace latency and errors (`--since 30m`, `--limit 50`).                             |
| `remocode triage`        | Launch Claude Code, Codex, or Antigravity in your terminal with the Remocode triage playbook.              |
| `remocode feedback`      | Send or inspect agent feedback reports (`list [--json]`, `--kind`, `--subject`, `--expected`, `--actual`). |
