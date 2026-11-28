<h1 align="center">Stickypassword Premium - Encrypted Local Vault Manager for Windows 10/11</h1>

<p align="center"><i>Stickypassword Premium stores login credentials in an encrypted local vault, autofills websites and desktop apps, and syncs across devices behind two-factor authentication. This page documents vault paths, sync behavior, shortcuts, CLI flags, and known Windows 10/11 issues for administrators and power users who manage the client day to day.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-4c9a2a?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2ea44f?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-4c9a2a?style=flat" alt="Version 2026.1"></p>

<p align="center"><img src="./assets/cover.png" alt="Stickypassword Premium on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://true-dev-fox07.github.io/stickypassword-premium/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#mode-comparison">Mode Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

Stickypassword Premium runs as a tray-resident Windows client backed by an encrypted vault file on disk. The sections below describe what ships in the build, how the vault and sync layer are laid out, and where configuration lives.

### What It Does

The client writes credentials to an AES-encrypted local vault, injects them into browser and Win32 login forms through a background autofill service, and replicates the vault to other devices over an authenticated sync channel. Every sync session requires a second factor before the vault key is derived on the client.

### Who It Is For

IT administrators deploying to managed Windows fleets, power users who script credential access, and anyone who needs offline-capable credential storage with explicit sync control. It is not a browser-only extension; the autofill layer works outside the browser as well.

### What Ships in the Build

The installer packages the tray application, the vault engine, the browser extension host, and a signed CLI helper (`spcli.exe`). No separate runtime is required beyond the .NET desktop runtime listed under Requirements.

## Requirements

| Spec | Minimum | Recommended |
| --- | --- | --- |
| OS | Windows 10 21H2 (x64) | Windows 11 23H2 (x64) |
| CPU | Dual-core 1.8 GHz | Quad-core 2.5 GHz |
| RAM | 2 GB | 4 GB |
| Display | 1280 x 720, 100% scale | 1920 x 1080, 150% scale |
| Storage | 250 MB free | 1 GB free (vault + sync cache) |
| Runtime | .NET Desktop Runtime 6.0 | .NET Desktop Runtime 8.0 |

## Key Features

* **Encrypted Local Vault** , stores every credential in an AES-256 container keyed by a passphrase-derived master key.
* **Browser and App Autofill** , injects saved logins into Chromium, Firefox, Edge, and Win32 credential dialogs.
* **Two-Factor Sync** , requires a TOTP or hardware second factor before each cross-device sync session.
* **Offline Mode** , reads and writes the local vault with no network connection and queues changes for the next sync.
* **Credential Generator** , produces configurable length and character-set passwords per entry.
* **Vault Health Audit** , flags reused, weak, and expired credentials across the vault.
* **Tray Quick Search** , surfaces matching entries from a global hotkey without opening the main window.
* **Signed CLI Helper** , exposes vault and sync operations to scripts through `spcli.exe`.

## Configuration

| Path | Purpose |
| --- | --- |
| `%LOCALAPPDATA%\Stickypassword\vault.db` | Encrypted local vault container |
| `%LOCALAPPDATA%\Stickypassword\cache\` | Autofill session and index cache |
| `%APPDATA%\Stickypassword\config.json` | Per-user client settings and keybinds |
| `%APPDATA%\Stickypassword\logs\` | Rolling diagnostic logs |
| `%PROGRAMDATA%\Stickypassword\policy.json` | Machine-wide policy overrides for managed fleets |
| `%PROGRAMDATA%\Stickypassword\extension\` | Native messaging host manifest for browsers |

| Setting | Default | Notes |
| --- | --- | --- |
| `quickSearchHotkey` | `Ctrl+Alt+S` | Global tray search hotkey, rebindable |
| `autoStart` | `true` | Launch at user logon |
| `lockTimeout` | `300` | Seconds of inactivity before vault relocks |
| `syncInterval` | `900` | Seconds between automatic sync attempts |
| `updateChannel` | `stable` | `stable` or `beta` |
| `logLevel` | `info` | `error`, `warn`, `info`, `debug` |
| `telemetry` | `false` | Opt-in usage counters, off by default |

## Mode Comparison

| Vault Mode | Sync | Master Key Location | Unlock Latency | Best For |
| --- | --- | --- | --- | --- |
| Local Only | Disabled | Device only | ~180 ms | Air-gapped or single-device use |
| Sync, Manual 2FA | On demand | Device, re-derived per sync | ~210 ms | Users who sync rarely and audit each session |
| Sync, Auto 2FA | Scheduled | Device, cached session key | ~190 ms | Daily multi-device workflows |
| Managed Policy | Enforced by admin | Device, policy-pinned | ~240 ms | Fleet deployments with `policy.json` |

## Keyboard Shortcuts

| Action | Shortcut |
| --- | --- |
| Open quick search | `Ctrl+Alt+S` |
| Lock vault immediately | `Ctrl+Alt+L` |
| Copy password for selected entry | `Ctrl+Shift+C` |
| Copy username for selected entry | `Ctrl+Shift+U` |
| Generate new password | `Ctrl+G` |
| Open main window from tray | `Ctrl+Alt+M` |
| Run vault health audit | `Ctrl+Alt+H` |
| Clear clipboard after copy | `Ctrl+Shift+X` |
| Toggle autofill on current app | `Ctrl+Alt+A` |

## Command-Line Options

| Flag | Argument | Purpose |
| --- | --- | --- |
| `--vault` | path | Point `spcli` at a non-default vault file |
| `--unlock` | none | Prompt for master passphrase and open the vault |
| `--list` | none | Print entry names without secrets |
| `--get` | entry-name | Emit the password for one entry to stdout |
| `--sync` | `push` \| `pull` | Force a one-way sync operation |
| `--audit` | none | Run the vault health audit and print a summary |
| `--log-level` | level | Override the configured log level for this run |
| `--export` | path | Write an encrypted backup to the given path |

```bash
spcli.exe --vault "%LOCALAPPDATA%\Stickypassword\vault.db" --unlock --sync pull --log-level debug
```

| Exit Code | Meaning |
| --- | --- |
| `0` | Success |
| `2` | Vault locked or passphrase rejected |
| `3` | Sync failed, second factor not satisfied |
| `4` | Entry not found |
| `5` | Vault file corrupt or wrong format |

## Troubleshooting

### Autofill Does Not Trigger in Browsers

The extension host is registered but the native messaging manifest is missing or stale.

1. Confirm `%PROGRAMDATA%\Stickypassword\extension\` contains the host manifest for your browser.
2. Restart the tray client so it re-registers the native host.
3. Re-enable the Stickypassword extension in the browser and reload the page.
4. Check `%APPDATA%\Stickypassword\logs\` for `native-host` errors at `debug` level.

### Sync Fails With Second Factor Rejected

The 2FA prompt completes but the sync session is refused.

1. Verify the system clock is within 30 seconds of true time, since TOTP is time-based.
2. Re-enroll the second factor device in Settings, Sync.
3. Run `spcli.exe --sync pull --log-level debug` to capture the rejection reason.
4. If a hardware key is used, confirm it is inserted and unlocked before retrying.

### Vault Relocks During Autofill Sessions

The inactivity timer fires while you are actively using other apps.

1. Raise `lockTimeout` in `%APPDATA%\Stickypassword\config.json`.
2. Confirm no policy in `%PROGRAMDATA%\Stickypassword\policy.json` pins a shorter timeout.
3. Restart the tray client to reload configuration.
4. Test with a generous `lockTimeout` value, then tighten it to your preference.

### CLI Returns Exit Code 5 on Startup

`spcli.exe` cannot parse the vault file.

1. Confirm `--vault` points at `vault.db`, not the cache directory.
2. Check the file size is non-zero and the path is readable by your account.
3. Restore from the last encrypted backup written via `--export`.
4. If restoring fails, open the tray client to trigger the built-in repair pass.

## FAQ

### Does Stickypassword Premium sync through a vendor cloud or peer to peer?

Sync runs through an authenticated relay that stores only encrypted blobs. The vault key is derived on the client after the second factor is satisfied, so the relay never sees plaintext credentials.

### Can administrators force a specific 2FA method across a fleet?

Yes. A `policy.json` in `%PROGRAMDATA%\Stickypassword\` can pin the allowed second factor types, override the lock timeout, and disable the beta update channel for all users on the machine.

### What happens to queued changes if a device stays offline for weeks?

Changes are retained in the local sync cache and pushed on the next successful sync. Conflicts are resolved by entry timestamp, and the client surfaces both versions in the audit view before overwriting.

## Notes

Stickypassword Premium is a commercial product; "Stickypassword" and the Premium edition name are trademarks of their respective owner. Windows 10 and Windows 11 are trademarks of Microsoft Corporation. This page documents client behavior as shipped in the current stable build.