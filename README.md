# AtlasAC

Zero-trace, RAM-only desktop forensic and anti-cheat scanner for Windows and Linux screenshare verification.

AtlasAC performs high-speed static archive inspection, PE signature verification, live JVM analysis, and system artifact correlation without leaving persistent databases, caches, or logs on the inspected machine.

> This repository hosts official documentation, the open-source Rust release integrity verifier, and prebuilt standalone releases. Core signature databases and detection heuristics are maintained privately.

---

## Important Notice

AtlasAC reads process memory, archives, and system execution artifacts locally. Antivirus software may flag standalone forensic executables as heuristic false positives.

- All scanning operates strictly offline in read-only mode.
- Zero-trace RAM indexing ensures no persistent scan database is written to disk.

---

## Architecture Overview

### Zero-Trace RAM-Only Engine
- Maintains file indexes and inspection telemetry in volatile memory during the session and releases all state cleanly upon exit.

### Archive, Bytecode & Binary Inspection
- Inspects JAR/ZIP archives, Java class constant pools, nested packages, and native PE binaries for known client signatures and behavioral heuristics.
- Verifies binary metadata and Authenticode signature state without executing inspected files.

### Live Runtime & System Artifact Correlation
- Combines live JVM inspection with Windows/Linux execution traces, command history correlation, and multi-method coverage reporting.

---

## Interface

### Main Console
![AtlasAC Main Console](assets/home.png)

### Scan Results
![AtlasAC Scan Results](assets/results.png)

### Forensic Coverage
![AtlasAC Forensic Coverage](assets/reveal.png)

---

## System Requirements

- Windows 10 / 11 x64 or Linux x64
- **Administrator / elevated privileges recommended** for complete system artifact coverage
- Standalone executable — no external runtime required

---

## Download & SHA-256 Verification

Official standalone releases are published under [GitHub Releases](https://github.com/EverVerity/AtlasAC/releases).

| Platform | Binary | SHA-256 |
|---|---|---|
| Windows x64 | `AtlasAC.exe` | `dfc08c10275a58ac69e7c5880f968f6b6a954a9644967ca503036491ac48c9cf` |
| Linux x64 | `AtlasAC-Linux-x64` | `37ae61f72976bac318e7a7570a683cbdc7d36e1a613a5b3c27c0d09a69d4762e` |

---

## VirusTotal Verification

Official release binary scan summary:

| Binary | Detection Ratio | Report |
|---|---:|---|
| `AtlasAC.exe` | Verified (see live report) | [View VirusTotal Report](https://www.virustotal.com/gui/file/dfc08c10275a58ac69e7c5880f968f6b6a954a9644967ca503036491ac48c9cf) |

- **Why Antivirus Heuristics May Occasionally Flag Forensic Tools:** Standalone unsigned executables that read live JVM memory and system execution artifacts can trigger generic heuristics on some scanners. All analysis executes strictly locally in zero-trace RAM mode with zero telemetry.

---

## License & Notice

Proprietary software. Unauthorized reverse engineering, decompilation, or development of bypass mechanisms against this tool is prohibited.

## Maintainer

- **Author:** EverVerity
- **GitHub:** [EverVerity](https://github.com/EverVerity)
