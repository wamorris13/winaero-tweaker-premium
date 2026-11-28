<h1 align="center">Winaero Tweaker Premium - Windows Customization and Privacy Suite for Windows 10/11</h1>

<p align="center"><i>Winaero Tweaker Premium exposes hidden Windows 10/11 settings, context menu entries, taskbar behaviors, and telemetry controls through a single GUI. This page documents requirements, configuration paths, command-line flags, shortcuts, and known issues for administrators and power users deploying or auditing the tool.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-4c9a2a?style=flat&labelColor=555" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2563eb?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-0a65c2?style=flat&labelColor=555" alt="Release 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="Winaero Tweaker Premium on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://wamorris13.github.io/winaero-tweaker-premium/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#mode-comparison">Mode Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

Winaero Tweaker Premium is a portable-first Windows customization utility that writes to documented and undocumented registry keys, shell namespace extensions, and scheduled telemetry tasks. It replaces manual `regedit` and `gpedit` work with toggle-driven pages that preview changes and offer one-click revert.

### What It Does

Applies registry-level tweaks for context menu layout, taskbar grouping and clock formats, Explorer navigation pane behavior, telemetry and Cortana suppression, and legacy shell restore (classic Alt+Tab, ribbon removal in Explorer). Every tweak is journaled so a revert is a single operation rather than a system restore.

### Who It Is For

Sysadmins building golden images, IT helpdesk staff reducing ticket volume on locked-down endpoints, and power users who want reproducibility instead of ad-hoc registry edits. Administrator rights are required for machine-wide pages; per-user tweaks run unelevated.

### What Ships in the Build

A signed main executable, a companion CLI helper (`winaero-cli.exe`), a portable settings store, and a JSON tweak manifest. Premium adds bulk-apply profiles, scheduled tweak backups, and the headless CLI, which the free edition does not expose.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 1809 (build 17763) | Windows 11 23H2 or later |
| CPU | 1 GHz dual-core x64 | 2 GHz quad-core x64 |
| RAM | 2 GB | 4 GB |
| Display | 1024x768, 100% scaling | 1920x1080, 125% scaling |
| Storage | 60 MB free | 250 MB free (for tweak backups) |
| Runtime | .NET Framework 4.8 | .NET Framework 4.8.1 with latest cumulative update |

## Key Features

* **Context Menu Editor** , adds or removes shell verbs for files, folders, and the desktop background without editing `HKCU\Software\Classes`.
* **Telemetry Control Panel** , disables diagnostic data collection, activity history upload, and feedback prompts through a single toggle set.
* **Taskbar Customizer** , adjusts grouping, thumbnail previews, clock seconds, and taskbar position restore on Windows 11.
* **Classic Shell Restore** , returns the Windows 7-style Alt+Tab, legacy Explorer ribbon removal, and old-style Start menu behavior where supported.
* **Tweak Profiles** , exports and imports bundles of applied settings as `.wtprofile` files for image deployment.
* **Change Journal** , logs every registry write with timestamp, old value, and new value to a reviewable history.
* **One-Click Revert** , rolls back an individual tweak or an entire profile using the journal without System Restore.
* **Headless CLI** , applies or audits tweaks from a script via `winaero-cli.exe` for unattended provisioning.

## Configuration

| Path | Purpose |
|---|---|
| `%LOCALAPPDATA%\WinaeroTweaker\settings.json` | Per-user UI state, last-selected category, window geometry |
| `%LOCALAPPDATA%\WinaeroTweaker\journal.db` | SQLite change journal of all applied tweaks for revert |
| `%APPDATA%\WinaeroTweaker\profiles\` | Exported and imported `.wtprofile` bundle files |
| `%PROGRAMDATA%\WinaeroTweaker\manifest.json` | Machine-wide tweak manifest and version mapping to OS build |
| `%PROGRAMDATA%\WinaeroTweaker\backups\` | Scheduled registry backup snapshots (Premium) |
| `%PROGRAMDATA%\WinaeroTweaker\logs\tweaker.log` | Rolling diagnostic log for troubleshooting |

| Setting | Default | Notes |
|---|---|---|
| `AutoStart` | Off | Registers per-user Run entry when enabled |
| `UpdateChannel` | Stable | Values: `Stable`, `Beta`, `Off`; Beta needs opt-in |
| `LogLevel` | `Info` | Values: `Error`, `Warn`, `Info`, `Debug` |
| `TelemetryOptOut` | Off | Master switch that queues all privacy-related tweaks |
| `BackupBeforeApply` | On | Writes a registry snapshot to `backups\` before each apply |
| `BackupIntervalHours` | 24 | Scheduled backup cadence when `BackupBeforeApply` is active |
| `ConfirmDestructive` | On | Requires confirmation on tweaks flagged as non-reversible |

## Mode Comparison

| Mode | Elevation | Scope | Journaling | Approx RAM | Best For |
|---|---|---|---|---|---|
| Per-User GUI | None | Current user hive only | Yes | 55 MB | Helpdesk quick fixes, no-admin accounts |
| Elevated GUI | Administrator | Machine-wide + shell | Yes | 60 MB | Golden image prep, single-seat admin |
| CLI Apply | Administrator | Machine-wide via manifest | Yes | 40 MB | Unattended provisioning, SCCM/Intune tasks |
| CLI Audit | None | Read-only diff vs baseline | No | 30 MB | Pre-deployment drift checks |

## Keyboard Shortcuts

| Action | Shortcut |
|---|---|
| Open global search | `Ctrl+F` |
| Apply current tweak | `Ctrl+Enter` |
| Revert current tweak | `Ctrl+Z` |
| Export active profile | `Ctrl+Shift+E` |
| Import profile | `Ctrl+Shift+I` |
| Jump to Change Journal | `Ctrl+J` |
| Toggle elevated mode prompt | `Ctrl+Shift+A` |
| Close to tray | `Esc` |
| Tray: apply saved profile | Right-click tray icon, Apply Profile |
| Tray: pause scheduled backups | Right-click tray icon, Pause Backups |

## Command-Line Options

| Flag | Argument | Purpose |
|---|---|---|
| `--apply` | `<tweak-id>` | Applies a single tweak by manifest identifier |
| `--revert` | `<tweak-id>` | Reverts a tweak using the change journal |
| `--profile` | `<path.wtprofile>` | Applies every tweak contained in a profile bundle |
| `--audit` | `<baseline.json>` | Diffs current registry state against a baseline file |
| `--list` | none | Prints all tweak IDs and current state |
| `--log-level` | `<Error\|Warn\|Info\|Debug>` | Overrides log verbosity for the invocation |
| `--no-backup` | none | Skips the pre-apply snapshot (not recommended) |
| `--silent` | none | Suppresses all console output, exit code only |

```bash
winaero-cli.exe --profile "C:\Deploy\kiosk-lockdown.wtprofile" --log-level Info
```

| Exit Code | Meaning |
|---|---|
| 0 | Success, all requested operations completed |
| 1 | One or more tweaks failed to apply |
| 2 | Invalid argument or missing profile file |
| 3 | Elevation required but not present |
| 4 | Manifest or journal schema mismatch |

## Troubleshooting

### Tweaks revert after Windows Update

Cumulative updates occasionally reset telemetry and shell registry keys to defaults.

1. Open the Change Journal and filter by `Reverted` to identify which keys were reset.
2. Re-run the affected profile via `winaero-cli.exe --profile <path>`.
3. Enable `BackupBeforeApply` and schedule a weekly audit with `--audit` to catch future drift.
4. For image-deployed machines, re-apply the profile during the post-update task sequence.

### Context menu entries missing after apply

Explorer caches shell verb changes and may not reflect them until restarted.

1. Sign out and back in, or run `taskkill /f /im explorer.exe && start explorer.exe`.
2. Confirm the toggle wrote to `HKCU\Software\Classes` rather than `HKCR` on non-elevated runs.
3. Check `%PROGRAMDATA%\WinaeroTweaker\logs\tweaker.log` for `Access Denied` on the verb key.
4. Re-apply on an elevated session if the machine is domain-locked.

### CLI exits with code 3 under a scheduled task

The task context lacks an interactive elevation token.

1. Set the scheduled task to "Run with highest privileges".
2. Confirm the account has local administrator membership.
3. Use `--silent` and inspect the exit code in Task Scheduler history.
4. If UAC is enforced via policy, whitelist `winaero-cli.exe` in the elevation policy.

### Journal database grows and UI slows

Large `journal.db` files increase open and query latency on spinning disks.

1. Open Settings, then Maintenance, then Compact Journal.
2. Set `BackupBeforeApply` to On so older entries can be pruned after snapshots.
3. Move `%LOCALAPPDATA%\WinaeroTweaker\` to an SSD if the profile roams.

## FAQ

### Does applying a profile on Windows 11 24H2 behave the same as on 22H2?

No. The manifest maps tweaks to OS build ranges, and several Windows 11 22H2 taskbar tweaks are marked unsupported on 24H2 because Microsoft removed the underlying registry surface. The CLI reports these as skipped rather than failed, and the GUI flags them with an info banner.

### Can I deploy Winaero Tweaker Premium without giving users access to the GUI?

Yes. Deploy the portable binary, place the `.wtprofile` and baseline JSON on a read-only share, and expose only the CLI via a scheduled task or Intune Win32 app. Remove or ACL-restrict `WinaeroTweaker.exe` for standard users while leaving `winaero-cli.exe` accessible to the provisioning account.

### What happens to my tweaks if I uninstall the product?

Tweaks are not reverted automatically on uninstall, which is intentional so that image-built machines keep their configuration. Run the "Revert All" action from the Change Journal, or apply the journal's exported `.wtprofile` in revert mode before uninstalling. The journal and settings under `%LOCALAPPDATA%` and `%PROGRAMDATA%` are left in place unless you delete them manually.

## Notes

Winaero Tweaker Premium is developed by Winaero. Windows, Windows 10, and Windows 11 are trademarks of Microsoft Corporation. This document describes behavior of the current release line; tweak availability depends on OS build and edition.