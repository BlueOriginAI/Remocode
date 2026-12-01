# FAQ

## Is Remocode a harness?

No. A harness turns an LLM into an agent (tools, execution loop, and results)—like Claude Code's Agent SDK or Codex App Server. Remocode drives those harnesses through one fast interface; it does not work without at least one installed agent.

Bring your own: Claude Code, Codex, Cursor, Grok Build, OpenCode, Google Antigravity, Kiro, Pi, Muse Code, fx, or any [ACP agent](./providers-acp.md). See [Provider setup](./install.md#providers). (Longer read: [What is a harness?](https://t3.gg/blog/post/what-is-a-harness))

## Why use Remocode instead of Claude Code or the Codex app?

- **Bring your own subscription**: Use Claude, Codex, and every other agent you already have installed in one place.
- **Remote-first**: Run `remocode up` on any box and drive it from anywhere.
- **Native mobile app**: Approve steps, review PRs, and steer threads from iOS and Android.
- **Open source (MIT)**: Fork the source code under your own branding if you ever want something different.

## Can I use Remocode with my Claude Code subscription?

Yes.

## How much does Remocode cost?

Remocode's local app, CLI, LAN, Tailscale, and SSH connections are free. You pay your own model/agent providers. Remocode Free includes 1 managed host tunnel on Remocode Connect (phones and browsers don't count). Remocode Plus (Early Bird 50% off: $4.99/mo reg. $9.99, or $49.90/yr reg. $99.90) includes up to 5 managed hosts plus mobile push notifications, Live Activities, and 24-hour offline webhook queuing. Remocode Pro ($19.99/mo or $199/yr, coming soon) will expand this to 15 managed hosts and team controls.

## Can I fork or redistribute Remocode?

Yes, for the source code. The [MIT License](../../LICENSE) covers source code only—not Remocode's trademarks, name, wordmark, logos, or icons. Any public fork or build must use its own branding and clearly state that it is unofficial and not affiliated with T3 Tools, Inc. See [TRADEMARK.md](../../TRADEMARK.md).

## How many hosts can I connect?

Remocode Free includes 1 managed tunnel, Remocode Plus includes 5 (open now), and Remocode Pro will include 15 (coming soon). See [managed tunnel limits](./remote-access.md#managed-tunnel-limits).

## Why is my Claude 5-hour limit draining so fast?

Since v0.1.7, Claude in Remocode drains your 5-hour limit at the same rate as Claude Code directly (an earlier Anthropic Agent SDK discrepancy has been resolved). If you still see it, [update Remocode](./updating.md) on the machine running your agents.

## How do I use Remocode remotely?

Your agents run wherever the Remocode server runs (desktop, server, or VPS). Run `remocode up` on that machine and connect via Remocode Connect, LAN, Tailscale, or [ide.remocode.cc](https://ide.remocode.cc). See [Remote access](./remote-access.md).

## How do I use Remocode on my phone?

Install the Remocode mobile app and connect it to your computer with Remocode Connect or a pairing link. The phone is a remote control—your host computer runs the agents and must stay on. See [Mobile app](./install.md#mobile-app) and [Remote access](./remote-access.md).

## Why does Remocode Connect keep disconnecting?

Open **Settings → Environments**, select the machine, and choose **Details**—the first failed check identifies the cause. See [Remocode Connect troubleshooting](./remocode-connect-troubleshooting.md). Tailscale also works great as a direct fallback.

## Will I get banned for using my subscription?

No. Remocode stays within the TOS of Claude Code, Codex, Google Antigravity, Grok Build, Cursor, and official ACP bindings.

## Can I add a bunch of accounts for one provider?

Remocode intentionally does not include an automatic multi-account switcher to avoid risking provider TOS bans. Adding a separate work/personal account is supported ([Codex](./providers-codex.md#use-multiple-accounts), [Claude](./providers-claude.md#multiple-accounts-and-presets)). For larger pools managed externally (e.g. via [CLIProxyAPI](https://github.com/router-for-me/CLIProxyAPI)), Remocode can display pooled limits under Usage ([Connect a hub](./usage.md#connect-a-cliproxyapi-hub)).

## Can I use an API key or OpenRouter instead of a subscription?

Yes. Add another provider instance in **Settings → Providers** with its own environment variables and endpoint (your subscription setup stays untouched). See [OpenRouter for Claude](./providers-claude.md#openrouter-and-local-routers) and [Providers](./install.md#providers).

## Does Remocode support local models?

No. Remocode focuses on frontier coding agents.

## Does my code go to Remocode servers?

No. Code and prompts go directly from your machine to your chosen provider. With Remocode Connect, traffic travels over a Cloudflare tunnel (`cloudflared` on your machine); Remocode's relay coordinates the link without proxying your HTTP/WebSocket sessions.

Remocode sends basic product usage events (provider, model, token totals—no prompts or file contents). Disable with `REMOCODE_TELEMETRY_ENABLED=false` or `DO_NOT_TRACK=1`. See [Product usage data](./telemetry.md).

## Worktrees are eating my disk. How do I clean them up?

Enable automatic cleanup or run **Delete now** in **Settings → Worktrees → Cleanup**. See [Storage cleanup](./project-settings.md#storage-cleanup).

## Is there voice input?

Yes—on-device speech on iOS, Android, and macOS 26+ desktop, or via a paired environment on web/desktop/mobile. See [Voice input](./voice-input.md).

## Does it work on Windows, Mac, and Linux?

Yes, all three (desktop app and CLI). Note: there is no standalone `remocode` binary for Intel Macs (use the desktop app there), and Windows users can also run agents inside WSL. See [Install](./install.md).

## Why is my provider not showing up?

Usually the provider CLI is not installed, not signed in, or not on the `PATH` of the **server machine** (especially with version managers). Authenticate on the server machine first (e.g. `codex login` or `claude auth login`) and set **Binary path** in **Settings → Providers** if needed.
