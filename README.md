<div align="center">

# BloodShield

### Blazing-Fast All-in-One Antivirus File Analyzer, Live Speed Test & File Indexer — Written in Blood

[![Language: Blood](https://img.shields.io/badge/Language-Blood%200.0.28-e11d48?style=for-the-badge)](https://github.com/anomalyco/blood)
[![Zero GC](https://img.shields.io/badge/Runtime-Native%20%7C%20Zero%20GC-10b981?style=for-the-badge)](#why-blood)
[![Single Binary](https://img.shields.io/badge/Package-Single%20Binary%20%2B%20Web%20UI-06b6d4?style=for-the-badge)](#built-in-web-control-center)
[![License: MIT](https://img.shields.io/badge/License-MIT-f59e0b?style=for-the-badge)](LICENSE)

**Why install three bloated Electron apps when ONE native Blood binary scans downloaded files in microseconds, benchmarks your internet speed live, and indexes every PDF, Word, and RAR file on your PC?**

</div>

---

## What is BloodShield?

**BloodShield** is an ultra-fast, memory-safe, zero-GC desktop & CLI toolkit built **100% in the [Blood](https://github.com/anomalyco/blood) systems programming language**. It combines three everyday power-user tools inside **one single native executable** — accessible both from a lightning-fast **CLI** and a sleek **built-in local Web Control Center** (`http://127.0.0.1:8080`).

### 1. Antivirus & Deep File Analyzer (`scan`)
Drop any file you just downloaded from the internet and find out **what it actually is** in microseconds:
- **True Magic-Byte Identification (30+ formats):** Detects Windows PE executables/DLLs, Linux ELF64 (`binfmt`), macOS Mach-O, PDF, DOCX/XLSX/PPTX, RAR4/RAR5, 7-Zip, ZIP, GZIP, Zstd, SQLite, images, and scripts.
- **Extension Spoofing & Double-Extension Trap Detection:** Instantly catches attacks like `invoice.pdf.exe` or an executable renamed to `photo.jpg`.
- **Native PE Header Inspector:** Extracts architecture (`x86-64`, `x86`, `ARM64`), Windows subsystem (`GUI`/`Console`/`Driver`), section count, and flags suspicious packer sections (`UPX`, `Themida`, `ASPack`, `VMProtect`).
- **SHA-256 Digest + EICAR Signature Detection:** Computes exact SHA-256 hashes natively (`std.crypto.sha256`).
- **Shannon Entropy Analysis (`0.00–8.00`):** Flags packed, encrypted, or obfuscated payloads automatically.
- **Static Malware Heuristics:** Detects Windows process-injection APIs (`VirtualAllocEx`, `WriteProcessMemory`, `CreateRemoteThread`), PowerShell/LOLBin droppers (`-EncodedCommand`, `certutil -urlcache`, `mshta`), info-stealer webhooks (Discord/Telegram), PDF `/JavaScript` & `/OpenAction`, and Office VBA macros (`vbaProject.bin`, `AutoOpen`).
- **Optional Live VirusTotal API v3 Lookup:** Set `VT_API_KEY` and pass `--vt` to cross-check SHA-256 hashes against 70+ AV engines.

### 2. Live Internet Speed Test (`speedtest`)
Measure your real connection performance directly from the same binary via **Cloudflare's global Speed Test API** (zero API key needed):
- **Download Speed (Mbps)** & **Upload Speed (Mbps)** with nanosecond monotonic timing
- **Ping Latency (ms)** & **Jitter (ms)**
- **Network Telemetry:** Client IP, ISP / ASN, City/Country, and Cloudflare Edge PoP (`colo`)
- **Automated TLS 1.3** backed by audited **AWS-LC** (`tls.awslc` + `crypto.awslc`)

### 3. Ultra-Fast File Indexer & Search (`index` / `search`)
Never lose track of large files or scattered documents again:
- **Iterative Native Directory Walker:** Recursively indexes hundreds of thousands of files safely without stack overflow or crashing on restricted OS folders.
- **1-Click Document & Archive Discovery:** Find **every `.pdf`**, **every Word document (`.doc`, `.docx`, `.rtf`, `.odt`)**, **every `.rar`**, or **every archive (`.rar`, `.zip`, `.7z`, `.tar`, `.gz`)** in microseconds.
- **Instant Size Sorting:** Sort by **Largest First** (`size_desc`), **Smallest First** (`size_asc`), **Name**, or **Most Recent**.
- **Persistent JSON Cache:** Index once, search instantaneously (`µs`).
- **All-in-One Synergy:** Click **Scan** on any indexed file in the Web UI to send it directly to the Antivirus Analyzer!

---

## Why Blood?

BloodShield is built to showcase why [**Blood**](https://github.com/anomalyco/blood) is one of the most exciting modern systems languages:

| Advantage | How BloodShield Uses It |
|---|---|
| **Native Speed, Zero GC** | Compiles straight to native machine code via LLVM with zero garbage-collector pauses — file scanning and indexed queries finish in **microseconds**. |
| **Memory Safety Without Lifetimes** | Compile-time ownership checking (`view`, `mut`, `move`) with zero `'a` lifetime annotations and zero data races (`std.sync.Shared<Mutex<FileIndex>>`). |
| **Typed Capabilities (`needs` / `provide`)** | Every side effect (`std.sys.Fs`, `std.sys.Clock`, `http.Client`) is explicit in function signatures — letting our entire test suite run deterministically with `std.sys.MemFs`, `std.sys.Clock.Fixed`, and `http.Client.Stub`. |
| **Batteries Included** | Built-in `pkg/http` server & client, `binfmt` binary parser, `std.crypto.sha256`, `std.json`, and audited `tls.awslc` / `crypto.awslc` — all linked into **one standalone executable**. |
| **Instant Incremental Checks** | `blood check` and `blood lint` verify the entire codebase in under a second (`0 lint findings`). |

---

## Quick Start

### Prerequisites
- Install [**Blood v0.0.28+**](https://github.com/anomalyco/blood)
  - **Linux / macOS:** `curl -fsSL https://blood-lang.org/install.sh | sh`
  - **Windows x86-64:** Run Blood's `install.ps1` + LLVM (`clang.exe`, `lld-link.exe`) + Visual Studio C++ Build Tools & Windows SDK.

### Build & Run
```bash
git clone https://github.com/mahmoudahmed21113-hub/BloodShield.git
cd BloodShield

# Type-check & lint (0 warnings)
blood check
blood lint

# Run automated test suite
blood test

# Compile native release binary
blood build bloodshield.main -o bloodshield
```

---

## CLI Usage

```bash
# 1. Analyze any downloaded file (Antivirus + Deep File Type Inspector)
./bloodshield scan ~/Downloads/suspicious_setup.exe
./bloodshield scan ~/Downloads/invoice.pdf --vt --json

# 2. Run a live Internet Speed Test (Cloudflare API)
./bloodshield speedtest
./bloodshield speedtest --mb 10 --upload-mb 4

# 3. Index a folder or drive (counts PDFs, Word docs, RAR/ZIP archives)
./bloodshield index "C:\Users\YourName\Downloads"

# 4. Find all PDFs, Word docs, RAR files, or sort by largest size
./bloodshield search --type pdf --sort size_desc
./bloodshield search --type word --sort name
./bloodshield search --type rar --sort size_desc
./bloodshield search "lecture" --sort recent --limit 25

# 5. Launch the built-in All-in-One Web Control Center (Drag & Drop UI!)
./bloodshield serve --port 8080 --dir "C:\Users\YourName\Downloads"
# Open http://127.0.0.1:8080 in your browser
```

---

## Built-in Web Control Center & REST API

Running `bloodshield serve` launches a zero-CDN local web application directly from the Blood binary on `http://127.0.0.1:8080`:

| Endpoint | Method | Description |
|---|---|---|
| `/` | `GET` | Obsidian & Crimson All-in-One Control Center SPA (Drag & Drop AV + Speed Test + File Indexer) |
| `/api/health` | `GET` | Engine status, Blood version, and active index stats |
| `/api/scan` | `POST` | Raw file upload (`X-Filename` header) -> full JSON `ScanReport` |
| `/api/scan-path` | `POST` | Local disk file scan (`{"path": "..."}`) -> full JSON `ScanReport` |
| `/api/speedtest` | `POST` | Live Cloudflare Speed Test (`{"download_mb": 5, "upload_mb": 2}`) -> JSON `SpeedTestResult` |
| `/api/index` | `POST` | Recursively index a directory (`{"path": "..."}`) -> JSON `IndexSummaryResponse` |
| `/api/files` | `GET` | Instant file search (`?q=...&category=pdf|word|rar|archive&sort=size_desc&limit=150`) |

---

## Project Architecture

```text
BloodShield/
├── package.blood             # Blood manifest, capability grants & Windows PE VERSIONINFO
├── package.lock              # Pinned, hash-verified first-party Blood dependencies
├── scanner.blood             # Antivirus engine: magic bytes, PE parser, SHA-256, entropy, heuristics, VirusTotal
├── speedtest.blood           # Live Cloudflare Speed Test API client (Download, Upload, Ping, Jitter, ISP)
├── indexer.blood             # Recursive File Indexer, category classifier (PDF/Word/RAR), sorting & JSON cache
├── webui.blood               # Embedded local Web Dashboard & REST API (pkg/http)
├── main.blood                # Unified CLI entrypoint wired with AWS-LC TLS & Crypto
├── bloodshield_tests.blood   # Automated tests (Scanner, Indexer, Speed Test stub, HTTP API)
└── .github/workflows/ci.yml  # Cross-platform Blood CI (Linux, macOS, Windows)
```

---

## Security Note
BloodShield's static analyzer is an educational & power-user **first-line file inspection and heuristic triage engine** (plus optional VirusTotal hash lookup). It does not replace kernel-level real-time OS endpoint protection — always pair static triage with OS Defender / sandbox execution for unknown binaries.

## License
MIT License — see [LICENSE](LICENSE).
