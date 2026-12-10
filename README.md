# AtlasAC

Zero-trace, RAM-only forensic analysis and anti-cheat inspection engine for Minecraft screenshare verification on Windows and Linux.

Detects cheat clients, modified archives, injected native binaries, command evasion traces, and recently deleted files through **ephemeral in-memory scanning**, **PE/DLL signature analysis**, and **NTFS USN Journal tail-window forensics** — leaving `0 B` of residual data on the inspected machine.

> This repository hosts official technical documentation and prebuilt standalone releases. Source code is maintained privately.

---

## Important Notice

AtlasAC reads process memory, Windows Event Logs, and the NTFS USN Journal — operations that antivirus engines commonly flag heuristically.

- Antivirus software and VirusTotal may report false positives on the standalone executable.
- All analysis executes locally in read-only mode; no telemetry or user files are transmitted externally.

---

## How It Works

### Phase 1 — Ephemeral RAM-Only Initialization
- Runs in strict ephemeral mode (`ephemeral = True`) without creating persistent `.atlasac` directories or residual `%TEMP%` files.
- Internal staging (`WorkSpool`) operates in `io.BytesIO` memory buffers with HMAC integrity tracking.
- Browser download history inspection uses in-memory SQLite (`sqlite3(':memory:')`) rather than copying database files to disk.
- Windows Event Log queries stream directly through RAM pipes.
- Post-exit forensic audit guarantees `0 B` residual footprint (`dotAtlasExistsAfter: false`, `newTempItems: []`).

### Phase 2 — Filesystem, Archive & Binary Engine
- **Focused Candidate Filtering:** Inspects `.jar`, `.exe`, and `.dll` targets while excluding `127,000+` irrelevant `C:\Windows\WinSxS` system files and its own runtime `_MEI*` bundle.
- **Near-Size PE & DLL Shield:** Applies a `±5%` (256 KiB) near-size PE filter combined with CLR metadata inspection, neutralizing `+1 byte` file-padding bypass techniques (`echo . >> cheat.exe`).
- **Multi-Release JAR & Deep Archive Peeling:** Normalizes Java 17+ `META-INF/versions/<ver>/` prefixes before rule evaluation, traverses nested archives up to 4 levels deep, and parses `//`-commented `fabric.mod.json` descriptors.
- **Windows 11 OneDrive Reparse Gate:** Inspects `st_reparse_tag` attributes to scan legitimate `IO_REPARSE_TAG_CLOUD` OneDrive folders while blocking `0xA000000C` symlink and junction loops.

### Phase 3 — System Artifacts, Command Traces & USN Forensics
- **NTFS USN Journal Tail-Window:** Reads directly from `max(FirstUsn, LastUsn - 64 MiB)` with a deduplicated `deque(maxlen=20000)` buffer so cheat files deleted seconds before inspection are captured instead of stalling on weeks-old records.
- **System32 Absolute Path Lock:** Invokes native Windows utilities via resolved absolute `System32` paths to prevent `PATH` hijacking.
- **Command & Evasion Detection:** Detects obfuscated PowerShell invocations (`-ec`/`-en`, `ri`/`clc`/`clhy`, full-path execution, and `<# #>` block-comment obfuscation).
- **JVM Runtime Coverage:** Inspects active Minecraft JVM processes including Fabric `KnotClient` and Forge `BootstrapLauncher` class-path contexts.

### Phase 4 — Atomic Process Lifecycle (Windows Job Object)
- Binds spawned scan workers and child processes (`powershell.exe`, `wevtutil.exe`) to a kernel-level Windows Job Object configured with `JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE (0x2000)`.
- On cancel, window close, or forced exit, the operating system terminates the entire process tree atomically (`< 0.4 s`), leaving zero orphan processes and zero locked SQLite WAL files.

---

## Detection Coverage

- **Mod & Client Archives:** Known cheat clients, utility mods, renamed `.jar`/`.zip` payloads, nested JARs, and Multi-Release JAR obfuscation (`Meteor Client`, `Meteor Rejects`, `BleachHack`, `ThunderHack`, `Wurst`, `Ares`, and full rule database).
- **Native Executables & Injectors:** Exact and near-size `.exe`/`.dll` signature matching, PE header inspection, and CLR metadata analysis.
- **Forensic & Deletion Traces:** Recent file deletions and renames via NTFS USN Journal tail window, PowerShell/event-log evasion traces, and browser download records.

---

## Live Benchmark (Windows 11 Enterprise LTSC)

Measured on the same Windows 11 test environment comparing `0.3.31` against `0.3.32`:

| Metric | 0.3.31 | 0.3.32 | Result |
|---|---:|---:|---|
| Full Scan Duration | `252.3 s` | `52.9 s` | **4.7x faster** (`127,000+` WinSxS files excluded) |
| Post-Exit Disk Footprint | `167.0 MB` (8 files) | `0 B` | **100% zero-trace** |
| Standalone Windows Binary | `70 MB` | `50 MB` | **-29% package size** |
| Orphan Processes on Cancel | Up to 90 s hang | `0` (`< 0.4 s`) | **Atomic Job Object cleanup** |

---

## Interface

### Main Console
![AtlasAC Main Console](assets/home.png)

### In-Memory Inspection Results
![AtlasAC Results Table](assets/results.png)

### Detection Summary View
![AtlasAC Detection Summary](assets/reveal.png)

---

## System Requirements

- **Windows:** Windows 10 / 11 x64 with Administrator privileges (required for NTFS USN Journal, Event Logs, and JVM memory inspection).
- **Linux:** x86_64 Linux distribution.
- **Runtime:** None required — standalone single-file binaries include all dependencies.

---

## Security & Privacy

- **Fully Local Execution:** No files, hashes, or scan results are uploaded to any external server.
- **Read-Only Inspection:** Target files, archives, and JVM memory regions are never modified.
- **Zero Residual Footprint:** No persistent database, report directory, or temporary artifacts remain after exit.
- **Transparent Consent:** Displays clear pre-scan scope disclosure before starting any inspection.

---

## Antivirus & VirusTotal False Positives

Heuristic flags from antivirus engines are expected for low-level forensic utilities due to:

1. **Single-File Native Packaging:** Self-contained PyInstaller bundles frequently trigger generic packer heuristics.
2. **Forensic Win32 APIs:** Reading process memory, NTFS USN Journals, and Windows Event Logs overlaps with security tooling signatures.
3. **Administrative Elevation:** Manifest-requested UAC elevation is required for kernel-level read access.
4. **Detection Rule Database:** Embedded cheat signatures and evasion patterns can trigger static string scanners.

---

## Download & Verification

Prebuilt binaries are available under [GitHub Releases](https://github.com/EverVerity/AtlasAC/releases).

| Platform | Binary | Size | SHA-256 |
|---|---|---:|---|
| Windows x64 | `AtlasAC.exe` | 50 MB | `dfc08c10275a58ac69e7c5880f968f6b6a954a9644967ca503036491ac48c9cf` |
| Linux x64 | `AtlasAC-Linux-x64` | 110 MB | `37ae61f72976bac318e7a7570a683cbdc7d36e1a613a5b3c27c0d09a69d4762e` |

---

## Maintainer

- **Author:** EverVerity
- **GitHub:** [EverVerity](https://github.com/EverVerity)
