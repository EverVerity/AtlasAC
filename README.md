# AtlasAC

Zero-trace, RAM-only desktop anti-cheat and forensic inspection engine for Windows and Linux.

> This repository hosts official documentation and prebuilt standalone releases. Source code is maintained privately.

---

## Architecture Overview

AtlasAC `0.3.32` is engineered to inspect local filesystems, archives, executables, and Windows system artifacts without leaving residual files on the inspected machine.

| Subsystem | Implementation |
|---|---|
| **Storage Model** | Ephemeral RAM-only execution (`io.BytesIO`, in-memory `sqlite3(':memory:')`, RAM pipe event-log capture). Zero disk footprint on exit (`dotAtlasExistsAfter: false`, `newTempItems: []`). |
| **Process Lifecycle** | Kernel-level Windows Job Object (`JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE`). Atomic termination of spawned workers and child `powershell.exe` / `wevtutil.exe` trees on cancel or window close. |
| **Binary & Archive Engine** | Focused `.jar`, `.exe`, and `.dll` scanning; `±5%` (256 KiB) near-size PE + CLR inspection; Java 17+ Multi-Release JAR path normalization (`META-INF/versions/*/`); 4-level nested archive traversal. |
| **Windows Forensic Coverage** | NTFS USN Journal tail-window reading (`max(FirstUsn, LastUsn - 64 MiB)`), Windows 11 OneDrive `IO_REPARSE_TAG_CLOUD` support with symlink/junction blocking, absolute `System32` binary resolution. |
| **Distribution** | Standalone single-file binaries for Windows x64 (`50 MB`) and Linux x64 (`110 MB`). |

---

## Live Benchmark (Windows 11 Enterprise LTSC)

Measured on the same Windows 11 test environment comparing `0.3.31` against `0.3.32`:

| Metric | 0.3.31 | 0.3.32 | Improvement |
|---|---:|---:|---|
| Full Scan Duration | `252.3 s` | `52.9 s` | **4.7x faster** (`127,000+` WinSxS files excluded) |
| Post-Exit Disk Footprint | `167.0 MB` (8 files) | `0 B` | **100% zero-trace** |
| Standalone Windows Binary | `70 MB` | `50 MB` | **-29% package size** |
| Orphan Processes on Cancel | Up to 90 s hang | `0` (`< 0.4 s`) | **Atomic Job Object cleanup** |

---

## Interface

### Main Console
![AtlasAC Main Interface](assets/home.png)

### Inspection Results (In-Memory Table)
![AtlasAC Results Table](assets/results.png)

### Detection Summary View
![AtlasAC Detection Summary](assets/reveal.png)

---

## Download & Verification

Prebuilt single-file binaries are published under [GitHub Releases](https://github.com/EverVerity/AtlasAC/releases).

| Platform | Binary | Size | SHA-256 |
|---|---|---:|---|
| Windows x64 | `AtlasAC.exe` | 50 MB | `dfc08c10275a58ac69e7c5880f968f6b6a954a9644967ca503036491ac48c9cf` |
| Linux x64 | `AtlasAC-Linux-x64` | 110 MB | `37ae61f72976bac318e7a7570a683cbdc7d36e1a613a5b3c27c0d09a69d4762e` |
