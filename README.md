<div align="center">

<img src="docs/assets/hero.svg" width="100%" alt="Port Dashboard: what is listening on your Mac.">

<p align="center"><b>&quot;Port already in use&quot; answered from the menu bar: who, which project, and a safe way to stop it.</b></p>

[![Release](https://img.shields.io/github/v/release/zyvorai/port-dashboard?label=release&color=0071e3)](https://github.com/zyvorai/port-dashboard/releases)
[![License: Freeware](https://img.shields.io/badge/license-Freeware-0071e3)](LICENSE)

[Quickstart](#quickstart) &nbsp;·&nbsp; [Documentation](#documentation) &nbsp;·&nbsp; [Website](https://zyvorai.github.io/port-dashboard/)

</div>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/ux/hero-dark.png">
  <img alt="The Port Dashboard popover listing ports with process, project, scope and memory, beside its About window. Sample data." src="docs/ux/hero-light.png" width="840">
</picture>

*Rendered from the app's own views with invented sample rows, not a live capture.*

## Quickstart

You need macOS 27 or later on Apple silicon. It is free: no licence key, no account.

1. Download the DMG and its `.sha256` file from the [latest release](https://github.com/zyvorai/port-dashboard/releases/latest).
2. Check it: `shasum -a 256 -c PortDashboard-*.dmg.sha256`.
3. Drag **Port Dashboard** to Applications, open it, and click its menu-bar icon.

The DMG is Developer ID signed and notarized by Apple. Full steps: [Install](docs/INSTALL.md).

## What you get

<table>
<tr>
<td width="50%" valign="top">

**One list**<br>
Listening TCP and bound UDP ports with process, pid, the git project folder it runs from, memory and who can reach it. Refreshes every three seconds.

</td>
<td width="50%" valign="top">

**Filter**<br>
By port, process or project, or by All, TCP, UDP or Exposed.

</td>
</tr>
<tr>
<td width="50%" valign="top">

**Open and copy**<br>
Open a TCP port in your browser or copy its URL.

</td>
<td width="50%" valign="top">

**Safe stop**<br>
A confirmation, then SIGTERM. If the process is still running, a second confirmation before Force Kill.

</td>
</tr>
<tr>
<td width="50%" valign="top">

**Guard rails**<br>
Your own processes only; never pid 0 or 1, never itself, never when running as root. The pid is re-checked by start time before any signal.

</td>
<td width="50%" valign="top">

**Private**<br>
No network code, no entitlements, no analytics or telemetry. [Privacy](docs/PRIVACY.md)

</td>
</tr>
</table>

## Limits

- Without administrator rights macOS exposes only this account's sockets, so services run by other users are not listed.
- It has been verified by its automated self-tests and a launch check. It has not yet been clicked through by a human on a clean Mac.

## Documentation

| Topic | Pages |
|---|---|
| Install and uninstall | [Install](docs/INSTALL.md) · [Uninstall](docs/UNINSTALL.md) |
| How it works | [How it works](docs/HOW-IT-WORKS.md) |
| Privacy | [Privacy](docs/PRIVACY.md) · [Security](SECURITY.md) |
| Questions and changes | [FAQ](docs/FAQ.md) · [Changelog](CHANGELOG.md) |

## Licence

Port Dashboard is free to use for personal and commercial purposes. It is proprietary software: no redistribution, no reverse engineering, provided as is. See [LICENSE](LICENSE). This repository contains documentation and release downloads only; the source code is private.

&copy; 2026 ZYVORAI LABS PRIVATE LIMITED · [zyvor.dev](https://zyvor.dev)
