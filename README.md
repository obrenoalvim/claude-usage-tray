<div align="center">

<img src=".github/logo.svg" alt="Claude Usage Tray logo" width="120" height="120">

# Claude Usage Tray

**Your Claude Code 5-hour usage, always visible in the Windows tray.**<br>
Green, orange or red at a glance, with an early warning when your weekly pace will hit the limit. You never open Claude Code just to check a number.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/obrenoalvim/claude-usage-tray?style=flat&logo=github&color=fbbf24)](https://github.com/obrenoalvim/claude-usage-tray/stargazers)
[![Windows](https://img.shields.io/badge/Windows-0078D6?logo=windows&logoColor=white)](#requirements)
[![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?logo=powershell&logoColor=white)](scripts/taskbar-usage.ps1)

**English** · [Português](README.pt.md)

[What it shows](#what-it-shows) · [Quick start](#quick-start) · [Requirements](#requirements) · [Install](#install) · [Limitations](#limitations) · [FAQ](#faq)

<img src=".github/social-preview.png" alt="claude-usage-tray: Your Claude Code usage, in the Windows tray." width="860">

</div>

---

A Windows tray icon that shows your Claude Code 5-hour usage percentage. It updates on its own. You never open Claude Code just to check a number.

## What it shows

| Icon color | Meaning |
|---|---|
| Green | Under 70% of the 5-hour window |
| Orange | 70% to 89% |
| Red | 90% or above, or a weekly pace that will hit 100% before the reset |
| Gray | Last known value, stale after 15 minutes with no active session |

Hover over the icon to see the exact percentage, when it resets, and your 7-day (weekly) usage.

The tray also watches your weekly consumption rate. If you're burning through it fast enough that you'll hit 100% **before** the natural weekly reset, the icon turns red early and the tooltip shows an estimated time to exhaustion. You find out before you're stuck on a degraded model mid-task, not after.

Right-click the icon to switch between **Português** and **English**. The choice is saved and survives restarts.

## Quick start

1. Install the [claude-hud](https://github.com/jarrodwatts/claude-hud) plugin and set it as your statusline (see [Requirements](#requirements)).
2. Clone this repo and open PowerShell in it.
3. Run:

```powershell
powershell -ExecutionPolicy Bypass -File install.ps1
```

## Requirements

- Windows
- [Claude Code](https://claude.com/claude-code) installed, logged in with a **Pro or Max subscription** (API-key-only accounts don't get rate-limit data, so the tray will never show a number)
- [claude-hud](https://github.com/jarrodwatts/claude-hud) plugin installed **and set up as your statusline**. Installing the plugin alone is not enough. Inside Claude Code, run in order:
  1. `/plugin marketplace add jarrodwatts/claude-hud`
  2. `/plugin install claude-hud@claude-hud`
  3. `/reload-plugins`
  4. `/claude-hud:setup`
  5. Restart Claude Code fully (not just reload) so it picks up the new statusline config

  See the [claude-hud README](https://github.com/jarrodwatts/claude-hud#readme) if any step fails.

## Install

Clone this repo, open PowerShell in it, and run:

```powershell
powershell -ExecutionPolicy Bypass -File install.ps1
```

The script does four things:

1. Copies `scripts/taskbar-usage.ps1` into `%USERPROFILE%\.claude\scripts\`
2. Turns on `externalUsageWritePath` in the claude-hud config, without touching the rest of your settings
3. Registers the icon to start on login, through the Windows Startup folder
4. Starts the icon immediately

It never touches your credentials. It only reads the snapshot file that claude-hud already writes locally.

### Uninstall

```powershell
powershell -ExecutionPolicy Bypass -File uninstall.ps1
```

### Let an AI do it for you

Point any Claude Code instance, or another coding agent, at this repo and ask something like:

> "Read the README.md and install.ps1 of this repo, then replicate the install here."

`install.ps1` is idempotent and commented enough for an agent to follow the same steps by hand: copy the script, edit claude-hud's config.json, generate the .vbs launcher, drop it in the Startup folder.

## Limitations

- The icon only shows on the **primary monitor**. That's a Windows limit. No tray icon duplicates onto a second monitor, not even the native ones.
- The icon only updates while a Claude Code session runs, since that session is the only source for rate-limit data. After 15 minutes with no active session, it shows the last known percentage in gray, marked as stale in the tooltip. It only falls back to "-" if it has never had a reading yet.

---

## FAQ

**Do I need a Pro or Max subscription?**
Yes. Accounts that only use an API key get no rate-limit data, so the tray has no number to show.

**Does it touch my credentials?**
No. It only reads the snapshot file that claude-hud already writes locally.

**Why is the icon gray?**
No Claude Code session has run for 15 minutes, so the value is the last known one. It refreshes when a session runs again.

**How do I remove it?**
Run `uninstall.ps1`, as shown under [Uninstall](#uninstall).

## More from the same author

- [**claude-terminal-hub**](https://github.com/obrenoalvim/claude-terminal-hub): a desktop app that lists your Claude Code sessions and resumes them in up to four terminal panes.
- [**claude-code-wrapped**](https://github.com/obrenoalvim/claude-code-wrapped): turns your session history into a shareable poster.
- [**zero-drift**](https://github.com/obrenoalvim/zero-drift): a skill that keeps long sessions grounded.

## Contributing

Bug or idea? Open an issue or a PR. See [CONTRIBUTING.md](CONTRIBUTING.md) and the [changelog](CHANGELOG.md).

## License

[MIT](LICENSE)

---

<div align="center">

If the tray saved you from a surprise rate limit, a ⭐ helps other Claude Code users find it.

<sub>**Topics:** claude-code · claude · anthropic · claude-hud · system-tray · usage-monitor · usage-tracking · rate-limiting · windows · powershell</sub>

</div>
