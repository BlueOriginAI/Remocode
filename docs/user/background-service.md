# Running Remocode in the background

Run Remocode as a background user service on Linux, macOS, or Windows so your host stays reachable without keeping a terminal open.

## Manage the service

Install the `remocode` CLI first ([Command line](./install.md#command-line)), then run these commands on the host machine:

| Task                                    | Command                                                               |
| --------------------------------------- | --------------------------------------------------------------------- |
| Set up access from other devices        | `remocode up`                                                         |
| Check how other devices reach it        | `remocode status`                                                     |
| Install and start (or repair)           | `remocode service install`                                            |
| Check status and log path               | `remocode service status`                                             |
| Update to a newer release               | `remocode update`                                                     |
| Restart                                 | `remocode service restart`                                            |
| Stop and remove from startup            | `remocode service uninstall`                                          |
| Remove service, launcher, and downloads | `remocode uninstall` (keeps `~/.remocode/userdata` and `service.env`) |

- Pairing codes are never written to logs; run `remocode pair` or `remocode up` on the host to connect a device.
- `remocode update` asks before restarting (pass `--yes` in scripts). Pin a version with `remocode update 0.0.42`, switch tracks with `--channel nightly`, or downgrade with `--allow-downgrade`.

## Local network access

New services bind to localhost only. Run `remocode up --lan` (sets `REMOCODE_LAN=true` in `service.env`) to listen on LAN and Tailscale addresses for direct desktop/mobile connections, or `remocode up --no-lan` to disable it. Anyone on that network can reach the port (gated by pairing). `REMOCODE_HOST` overrides `REMOCODE_LAN`. Hosted `ide.remocode.cc/app/` always uses Remocode Connect.

## Configure the service environment

Add `KEY=VALUE` entries to `service.env` in your Remocode home directory (`~/.remocode/service.env` by default). Values are literal (quote spaces or `#`; no shell expansion) and survive installs and updates.

```dotenv
REMOCODE_PORT=3773
REMOCODE_HOST=127.0.0.1
```

- `PATH`, `REMOCODE_HOME`, `REMOCODE_BOOT_SERVICE_UNIT`, and `REMOCODE_SERVICE_LAUNCHER_CONTEXT` cannot be overridden here.
- Run `remocode service restart` after editing (and `chmod 600 ~/.remocode/service.env` if it holds secrets).

## Platform support

- **Linux**: Requires systemd user services with lingering enabled so Remocode starts at boot and survives logout.
- **macOS**: Starts at login, stops at logout. Keep the Mac logged in and awake for unattended access. If agents can't read Desktop/Documents/Downloads, grant Full Disk Access to the `remocode` path in `~/Library/LaunchAgents/cc.remocode.service.plist`.
- **Windows**: Runs windowless via Task Scheduler (`remocode-<domain>-<user>`) while signed in and auto-restarts on exit. Lock the screen instead of signing out for unattended access.

> Note: Signing out of Remocode Connect does not stop or uninstall the background service.

## Keep the server responsive under memory pressure (Linux)

On Linux, agents run at lower priority than the server, but heavy memory use can still trigger the OOM killer. Run as your normal user:

```sh
remocode service protect
```

It previews system changes, asks for confirmation and `sudo`, and optionally protects Tailscale and SSH too. Run `remocode service restart` for OOM-killer protection to take effect, or `remocode service protect --undo` to remove it.

## Troubleshooting

Run `remocode service status` on the host to see the log path and health checks:

| Status                                 | Fix                                                                                                                                              |
| -------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `linger-disabled`                      | Run `sudo loginctl enable-linger "$(id -un)"` (or `ssh -t your-server '...'`), then retry setup as your normal user. Never run Remocode as root. |
| `linger-unavailable`                   | Check `loginctl show-user "$(id -un)" --property=Linger` and verify `systemd-logind`.                                                            |
| `user-manager-unavailable`             | Run `systemctl --user status` in a login session to verify systemd user support.                                                                 |
| `service-disabled` / `service-stopped` | Check the log and `systemctl --user status remocode.service`, then run `remocode service install`.                                               |
| `restart-pending`                      | Run `remocode service restart` to switch to the newly installed version.                                                                         |

For Remocode Connect issues, see [Remocode Connect troubleshooting](./remocode-connect-troubleshooting.md).

## Reclaim database space

Remocode automatically prunes old internal history while keeping conversations. Older databases that still hold freed space show a **Reclaim** button in **Settings → Maintenance** when at least 1 GiB is reclaimable (pauses the server/agents during repair).

For manually started servers (or CLI use), stop any hand-started server or desktop app and run:

```sh
remocode doctor          # Interactive repair (auto-stops/restarts a background service)
remocode doctor --dry-run
remocode doctor --fix    # Non-interactive recommended repairs
```

- Needs free disk space of ~2× active data size (in `TMPDIR`/`/var/tmp` and beside the database). Large databases can take over an hour.
- `remocode doctor` optionally offers to remove the legacy pre-0.1.0 `state.sqlite` backup only when all active projects and threads exist in the current database (`--fix` never deletes it automatically).
