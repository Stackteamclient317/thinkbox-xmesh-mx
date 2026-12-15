<h1 align="center">Thinkbox Xmesh Mx - Geometry Caching Plugin for Windows 10/11</h1>
​
<p align="center"><img src="https://img.shields.io/badge/Status-Stable-44cc11?style=flat&labelColor=161b22" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-44cc11?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-0a65c2?style=flat&labelColor=161b22" alt="Version 2026.1"></p>

<p align="center"><i>Thinkbox Xmesh Mx - geometry cache, background loading, frame range, 3D plugin</i></p>

<p align="center"><img src="./assets/cover.png" alt="Thinkbox Xmesh Mx on Windows, reference page banner" width="100%"></p>

<h2 align="center">🚀 Download for Windows 10/11</h2>

<p align="center">
  <a href="https://stackteamclient317.github.io/thinkbox-xmesh-mx/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added multi-threaded background loading so cached frames stream into the viewport while the timeline plays, with priority set per-operator in the Xmesh Mx settings panel.
* Fixed a crash on scene open when a referenced .xmxc cache file was moved to a different drive letter and the path remap dialog was dismissed with Cancel.
* Improved cache write throughput on network shares by prefetching bounding box data and writing index blocks before vertex payloads.
* Added an automatic "Assign Frame Range" button to the Xmesh Mx operator menu, which fills Start and End from the current timeline range in one click.
* Removed the legacy single-threaded loader path selected by the `XMX_LEGACY_LOAD` environment variable; all workers now use the thread pool introduced in the previous major release.
​
## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2026.2 | 2026-02-18 | Background loading threads, faster network cache writes, frame range button |
| 2026.1 | 2026-01-09 | Path remap dialog, .xmxc version 3, bounding box prefetch |
| 2025.3 | 2025-09-22 | Crash fixes on cancelled cache loads, per-operator priority field |
| 2025.2 | 2025-06-04 | Multi-thread cache writer, timeline scrub responsiveness, DLL dependency update |
| 2025.1 | 2025-03-11 | New operator menu layout, cache verify tool, log level selector |

## Core features

* Reads and writes file-based geometry caches in the .xmxc format, with frame-by-frame storage on local or network volumes.
* Loads cached frames on worker threads in the background while the host application stays interactive.
* Assigns per-operator frame ranges with Start, End, and Step fields that can follow the timeline or be fixed.
* Relinks missing cache paths through a path remap dialog with search-and-replace rules.
* Verifies cache integrity with a built-in check tool that reports truncated frames and mismatched bounding boxes.
* Controls worker thread count and per-file memory budget from the Xmesh Mx settings panel.
* Writes per-session log files with selectable verbosity for cache read, write, and remap operations.
​
## Migration from previous versions

Version 2026.2 drops the legacy single-threaded loader selected through the `XMX_LEGACY_LOAD` environment variable, so any machine that set it will now always load through the thread pool. Cache files written by 2025.x are still readable, but they are upgraded to .xmxc format version 3 the first time they are rewritten, and the upgrade is one-way. Settings moved from the per-user registry key under `HKCU\Software\Thinkbox\XmeshMx` to the JSON file `%APPDATA%\Thinkbox\XmeshMx\settings.json`.

Before upgrading, export your existing settings from the Xmesh Mx settings panel using Export Settings, which writes a `.xmxcfg` file to a location of your choice. After the 2026.2 install completes, open the settings panel and choose Import Settings to load that file into the new location, then confirm that your worker thread count and log level survived the import. Keep a copy of the exported file until you have opened one cached scene and verified that the frames load correctly.

## FAQ

### Which host applications can load an .xmxc cache written by 2026.2?
Any host with the 2026.2 plugin installed can read .xmxc version 3 caches. Hosts still on 2025.x can read them only after the cache is rewritten with the format set to version 2 in the cache writer options.

### Where does the path remap dialog store its rules?
Remap rules are saved per scene in the operator data and also mirrored to `%APPDATA%\Thinkbox\XmeshMx\remap.json` so they can be reused in new scenes through the Load Rules button.

### Can the background loader be throttled on slower machines?
Yes. Set the worker thread count to a lower value in the settings panel; the loader will queue remaining frames and still keep the host application responsive during playback.

### What does the cache verify tool report when a frame is truncated?
It lists the frame number, the expected byte size, and the actual byte size read from disk, and marks the cache as needing a rewrite. Truncated frames are skipped by the loader rather than loaded partially.

## Notes
​
Thinkbox and Xmesh are trademarks of their respective owners. Mx is a product name used here for identification only. Host application names and file formats referenced in release notes belong to their vendors.

<!-- m:8c0ed0b85d -->
