<h1 align="center">Loopcloud Sounds - Sample Library Browser and DAW Drag Tool for Windows 10/11</h1>

<p align="center"><i>Loopcloud Sounds is a desktop sample browser for Windows that streams, previews, and exports royalty-free loops and one-shots into any DAW. This page documents its requirements, configuration paths, shortcuts, CLI helper flags, and common Windows fixes for producers and sound designers.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-166534?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1f6feb?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-2ea44f?style=flat" alt="Version 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="Loopcloud Sounds on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://proxybytecache1991.github.io/loopcloud-sounds/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#format-comparison">Format Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

Loopcloud Sounds combines a cloud-backed sample catalog with a local download cache and a tempo-synced preview engine. The sections below cover what the client does, who relies on it, and what the installer places on disk.

### What It Does

The client indexes a royalty-free loop library by genre, BPM, key, instrument, and tag, streams previews at the project tempo, and lets you drag rendered WAV files directly onto DAW tracks. One-shots and loops can be auditioned in context before download, and favorites sync across machines tied to the same account.

### Who It Is For

Beatmakers, film and game composers, and mixing engineers who pull loops into Ableton Live, FL Studio, Logic, Cubase, Studio One, or Reaper. It suits users who want a searchable local cache rather than browser tabs, and admins who need to pre-seed sample packs on shared studio machines.

### What Ships in the Build

The Windows installer deploys the main `Loopcloud.exe` client, a background sync service, a `lcsync.exe` CLI helper, the VST3/AU drag bridge, and a local SQLite index. The default library cache is created under `%LOCALAPPDATA%` on first launch.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 21H2 (64-bit) | Windows 11 23H2 or later |
| CPU | Dual-core 2.0 GHz | Quad-core 2.8 GHz or faster |
| RAM | 4 GB | 8 GB or more |
| Display | 1280x720, 100% scaling | 1920x1080, 125% scaling |
| Storage | 2 GB free for app and cache | 20 GB SSD for sample cache |
| DAW bridge | Any VST3/AU host, drag-and-drop target | Host with tempo sync and file drop enabled |

## Key Features

* **Tempo-Synced Preview** , streams loops at your project BPM without altering the source file.
* **Key and BPM Filtering** , narrows results by harmonic key, tempo range, and time signature.
* **Drag-to-DAW Export** , drops rendered WAVs onto a DAW track at the matched tempo.
* **Local Sample Cache** , stores downloaded loops for offline browsing and repeated use.
* **Tag and Collection Search** , resolves queries against genre, instrument, mood, and pack metadata.
* **Favorite Sync** , keeps starred samples aligned across signed-in workstations.
* **Batch Download Queue** , pulls multiple packs in the background with resume support.
* **One-Shot Preview Mode** , auditions drums and FX without tempo warping.

## Configuration

| Path | Purpose |
|------|---------|
| `%LOCALAPPDATA%\Loopcloud\settings.json` | User preferences, audio device, and cache path |
| `%LOCALAPPDATA%\Loopcloud\cache\` | Downloaded and rendered sample WAVs |
| `%LOCALAPPDATA%\Loopcloud\logs\` | Rotating client and sync service logs |
| `%APPDATA%\Loopcloud\account.json` | Signed-in account token and license state |
| `%PROGRAMDATA%\Loopcloud\packs\` | Machine-wide pre-seeded sample packs |
| `%PROGRAMDATA%\Loopcloud\bridge\` | VST3 drag bridge registration and config |

| Setting | Default | Notes |
|---------|---------|-------|
| Preview output device | System default | Set to your audio interface to avoid WASAPI resampling |
| Cache location | `%LOCALAPPDATA%\Loopcloud\cache` | Move to a larger SSD from Preferences |
| Cache size limit | 10 GB | Trimmed LRU when exceeded |
| Update channel | Stable | Switch to Beta for early preview builds |
| Launch at startup | Off | Toggle in Preferences, General |
| Log level | Info | Set to Debug before filing a support report |
| Telemetry | Enabled | Disable in Preferences, Privacy |

## Format Comparison

| Format | Bit depth | Typical size per 4-bar loop | Tempo warp | Best for |
|--------|-----------|-----------------------------|------------|----------|
| WAV 24-bit | 24-bit | 2.5 MB | None (native BPM) | Drag-and-drop into DAW with full fidelity |
| WAV 16-bit | 16-bit | 1.7 MB | None | Smaller caches for laptop sessions |
| MP3 320 kbps | Lossy | 380 KB | None | Fast previews and mobile listening |
| Streamed preview | Adaptive | 0 MB on disk | Applied at playback | Auditioning before download |

## Keyboard Shortcuts

| Action | Shortcut |
|--------|----------|
| Focus search field | `Ctrl+F` |
| Play or pause preview | `Space` |
| Next result | `Down` |
| Previous result | `Up` |
| Add selected sample to favorites | `Ctrl+D` |
| Download selected sample | `Ctrl+S` |
| Copy sample file path | `Ctrl+Shift+C` |
| Toggle one-shot preview mode | `Ctrl+O` |
| Open Preferences | `Ctrl+,` |
| Minimize to tray | `Ctrl+Shift+M` |

## Command-Line Options

| Flag | Argument | Purpose |
|------|----------|---------|
| `--sync` | none | Run a full library sync without opening the GUI |
| `--cache-dir` | `<path>` | Override the default sample cache location |
| `--download` | `<pack-id>` | Queue a specific pack for background download |
| `--export` | `<sample-id> <path>` | Export a rendered WAV to an explicit path |
| `--format` | `wav16\|wav24\|mp3` | Set output format for exports |
| `--tempo` | `<bpm>` | Bake the target tempo into exported loops |
| `--log-level` | `info\|debug\|warn` | Set CLI logging verbosity |
| `--headless` | none | Keep the sync service running without a tray icon |

```
lcsync.exe --sync --cache-dir "D:\Samples\Loopcloud" --log-level debug
```

| Exit Code | Meaning |
|-----------|---------|
| 0 | Success, all requested operations completed |
| 1 | Generic failure, see log for detail |
| 2 | Cache path not writable or missing |
| 3 | Account token expired, re-authenticate |
| 4 | Requested pack or sample not found |

## Troubleshooting

### Drag Drops Land Silent on the DAW Track

The bridge registered but the drop produces an empty clip, usually after a DAW update.

1. Close the DAW and the Loopcloud client.
2. Re-register the bridge by running the installer's Repair option.
3. Confirm `%PROGRAMDATA%\Loopcloud\bridge\` lists your host's VST3 folder.
4. Reopen the DAW, rescan plugins, and retry the drop.
5. If still silent, export the sample to disk and import it manually to confirm the file itself plays.

### Preview Stutters or Clicks During Playback

Audio glitches appear while auditioning, especially with Bluetooth or shared WASAPI devices.

1. Open Preferences, Audio and set the output device to your audio interface exclusively.
2. Raise the buffer size to 512 or 1024 samples.
3. Disable Windows audio enhancements for that device in Sound Settings.
4. Test with `Ctrl+O` one-shot mode to isolate tempo-warp CPU load.
5. Check Task Manager for sync service CPU spikes and pause background downloads.

### Library Sync Never Completes

The progress bar stalls at a low percentage or the client reports offline despite a working connection.

1. Verify `%LOCALAPPDATA%\Loopcloud\logs\sync.log` for HTTP errors.
2. Confirm no proxy or firewall blocks `sync.loopcloud` endpoints.
3. Sign out and back in from Preferences, Account to refresh the token.
4. Run `lcsync.exe --sync --log-level debug` from the tray and inspect output.
5. Delete the stale index at `%LOCALAPPDATA%\Loopcloud\cache\index.db` and resync.

### Sample Cache Fills the System Drive

The C: drive reports low space despite setting a cache limit.

1. Check actual cache size under `%LOCALAPPDATA%\Loopcloud\cache`.
2. In Preferences, Storage, repoint the cache to a larger drive.
3. Lower the cache size limit and let LRU trimming run.
4. Confirm no orphaned temp files remain in `cache\.tmp`.
5. Restart the client so the index rebuilds against the new location.

## FAQ

### Can Loopcloud Sounds export loops at a tempo other than the source BPM?

Yes. Use `--tempo` on the CLI or set the project tempo in the client, then export; the rendered WAV is baked to that tempo before drag or download.

### Where does Loopcloud Sounds store its sample cache by default?

It lives at `%LOCALAPPDATA%\Loopcloud\cache`, but you can repoint it to another drive from Preferences, Storage without losing downloaded packs.

### Does the CLI require the GUI to be running?

No. `lcsync.exe` runs headless when launched with `--headless`, and the sync service can pre-seed sample packs on shared studio machines without an interactive session.

## Notes

Loopcloud Sounds is a product of Loopcloud. Windows, VST3, and all mentioned DAW names remain trademarks of their respective owners. Paths, flags, and defaults reflect the current Windows build and may change between releases.