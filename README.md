<div align="center">
  <img src="src-tauri/icons/128x128.png" alt="Takeout Studio icon" width="88" height="88" />
  <h1>Takeout Studio</h1>
  <p><strong>A high-speed, local-first desktop utility for Windows, macOS, and Linux that restores, audits, deduplicates, and exports Google Photos Takeout archives—streaming directly from multiple folders, <code>.zip</code>, or <code>.tgz</code> / <code>.tar.gz</code> archives 3–5× faster than extract-then-process tools with zero temp scratch space.</strong></p>

  <p>
    <img src="https://img.shields.io/badge/version-1.0.0-111111?style=flat-square" alt="Version 1.0.0" />
    <img src="https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-111111?style=flat-square" alt="Windows | macOS | Linux" />
    <img src="https://img.shields.io/badge/built%20with-Tauri%20v2%20%2B%20Rust-111111?style=flat-square" alt="Tauri v2 + Rust" />
    <img src="https://img.shields.io/badge/processing-100%25%20Offline-111111?style=flat-square" alt="100% Offline" />
    <img src="https://img.shields.io/badge/License-GPLv3-111111?style=flat-square" alt="GPL-3.0 License" />
    <a href="https://github.com/nuweshhh/takeout-studio/actions/workflows/ci.yml">
      <img src="https://img.shields.io/github/actions/workflow/status/nuweshhh/takeout-studio/ci.yml?branch=main&style=flat-square&label=CI" alt="CI" />
    </a>
  </p>

  <p>
    <a href="https://github.com/nuweshhh/takeout-studio/releases/latest"><strong>Download Latest Release (Windows · macOS · Linux)</strong></a>
  </p>
</div>

> **Local-first & read-only by design:** Your original Takeout folders, `.zip`, and `.tgz` archives are never modified, renamed, or deleted. Scanning, deduplication, offline GPS timezone lookup, and EXIF restoration run 100% locally on your machine—zero photo, video, coordinate, or metadata uploads ever happen.

---

Takeout Studio indexes one or more extracted Google Photos Takeout folders, `takeout-*.zip` parts, or `.tgz` / `.tar.gz` archives directly without manual extraction, pairs media files with their detached `.json` sidecars across source boundaries via an $O(1)$ sidecar index, converts UTC timestamps to local capture times offline using GPS-to-IANA timezone lookup, audits file health (wrong extensions, 0-byte/unreadable files, suspicious dates), removes exact byte-level duplicates via `BLAKE3`, and exports a clean library atomically—with optional zero-bloat album hardlinks and two-stage power-cut resilient checkpoints—through a disk-aware parallel ExifTool pool.

![Takeout Studio Sources & Analysis](docs/screenshots/overview.png)
*Sources view showing an 8-part Multi-ZIP scan with inline totals, camera EXIF detection, and audit counts before review.*

---

## Table of Contents

- [Why Takeout Studio?](#why-takeout-studio)
- [Privacy, Security & Data Safety](#privacy-security--data-safety)
- [Features](#features)
- [Tested at Scale (200,000-File Stress Test)](#tested-at-scale-200000-file-stress-test)
- [Workflow at a Glance](#workflow-at-a-glance)
- [Installation](#installation)
- [Getting Started](#getting-started)
- [Technology Stack](#technology-stack)
- [Architecture](#architecture)
- [Project Structure](#project-structure)
- [Development Setup & Testing](#development-setup--testing)
- [Supported Formats and Limitations](#supported-formats-and-limitations)
- [Troubleshooting and FAQ](#troubleshooting-and-faq)
- [Contributing](#contributing)
- [License and Acknowledgements](#license-and-acknowledgements)

---

## Why Takeout Studio?

Most Google Takeout fixers are either terminal scripts that mutate files in place or paid closed-source utilities. Takeout Studio is built around **zero-friction archives, data integrity, speed, and crash safety**:

| Takeout Challenge | What Happens by Default | How Takeout Studio Handles It |
| :--- | :--- | :--- |
| **Multi-folder, `.zip` & `.tgz` exports** | Photos in one part or folder (`Takeout 1`, `takeout-001.zip`, `takeout-001.tgz`) often have their `.json` sidecar in another, forcing manual merging and extra disk space. | Normalizes logical paths across multiple folders, `.zip`, and `.tgz` / `.tar.gz` archives (`archive.rs`) using a shared classifier, per-source ZIP batching, and an $O(1)$ `SidecarIndex` (`processor/plan.rs`) for cross-source matching and single-pass streaming export. |
| **UTC vs. local timezone shift** | Google Takeout stores UTC Unix timestamps, while EXIF viewers treat `DateTimeOriginal` as local camera time—shifting capture times by hours. | Runs an embedded offline GPS-to-IANA lookup (`tzf-rs` + `chrono-tz`) with historical DST, writing local time + EXIF 2.31 `OffsetTimeOriginal` for photos and `Keys:CreationDate` for QuickTime videos. |
| **Interrupted 200 GB–500 GB runs & retries** | A power cut, crash, or failed metadata write forces a full restart or creates `_1` duplicate files when retrying. | Writes all Disk, ZIP, TGZ, and ExifTool outputs atomically via short `.ts-part-*` staging files and tracks two-stage checkpoint state (`metadata_done`, `album_links_done`) in `.takeout-studio-checkpoint.jsonl` (`checkpoint.rs`) so retries reuse intact files in place with zero `_1` duplicates. |
| **Skip rules & album-preserving dedup** | Naive global deduplication can drop a timeline photo when an album copy is skipped, or silently discard album copies under `Keep albums separate`. | Evaluates all skip rules (`Skip albums`, `Skip undated`, `Skip trash`, `Skip corrupted`) *before* deduplication, prefers sidecar-matched survivors, scopes deduplication within each folder under `Keep albums separate` / `Preserve folders`, and supports **zero-space album hardlinks**. |
| **Camera EXIF vs. fallback dates** | Filename or folder-year fallbacks on files without Google JSON sidecars can overwrite valid embedded camera dates. | Preserves existing valid embedded camera EXIF dates when applying `parse_filename` or `use_folder_year` fallbacks (`processor/metadata.rs`, `processor/execute.rs`). |
| **Truncated, modern & BOM sidecars** | Google uses `.supplemental-metadata.json` with 46-char truncation (`.suppl.json`, `.supplemental-met.json`), `(1)` swaps, localized `-edited` suffixes, unpaired Live Photos, and Windows-edited files may include a UTF-8 BOM. | Runs a 5-pass UTF-8-safe fuzzy matcher (`matcher.rs`) with strict 46-char truncation guards and BOM stripping covering truncations, duplicate counter swaps, localized edited copies, and Live Photo siblings. |
| **Broken file extensions & OS junk** | Messaging apps save PNG/WebP/HEIC files as `.jpg` (causing ExifTool to reject writes), while macOS drives/ZIPs leave `.DS_Store`, `._*`, and `__MACOSX/` artifacts. | Inspects binary magic bytes (`infer`) to auto-fix extensions on exported copies and filters `.DS_Store`, `._*`, and `__MACOSX/` across all platforms. |
| **Null Island GPS & broken video/OS dates** | Blindly copying `0.0, 0.0` JSON coordinates stamps locationless photos in the ocean; standard EXIF tags do not update QuickTime players or Windows/macOS creation dates. | Parses JSON natively in Rust (`serde_json`), guards against `0.0, 0.0`, writes UTC QuickTime video atoms + local `Keys:CreationDate` + `Keys:GPSCoordinates`, and stamps Windows & macOS APFS `birthtime` natively in Rust. |
| **Slow exports, hangs & silent errors** | Copy-then-rewrite pipelines double disk writes, hung ExifTool commands block cancellation, and missing ExifTool or corrupted headers are often swallowed silently. | Runs single-pass `exiftool -o` + Smart EXIF Skip, enforces 60-second ExifTool timeouts, cleans stale `*_exiftool_tmp` files, respawns crashed workers, and reports missing ExifTool or ExifTool write failures as explicit per-file errors. |

---

## Privacy, Security & Data Safety

Your photo library is irreplaceable. Every stage of Takeout Studio is built around keeping source files untouched, narrowing the app's attack surface, authenticating updates cryptographically, and recovering cleanly from interruptions or malformed archives.

| Layer | Protection | How It Works in Code |
| :--- | :--- | :--- |
| **Source Protection** | Strictly read-only inputs | Sources are indexed and read in place; exports write strictly to a separate destination. Folder exports use `exiftool -o <dest>` via atomic staging files, and `-overwrite_original` runs only on newly copied or extracted destination files (`processor/exiftool.rs`, `processor/execute.rs`). |
| **Overlap & Concurrency Guards** | Blocks self-overwrites & parallel races | Rust canonicalizes source and destination paths—resolving symlinks, Windows `\\?\` prefixes, and not-yet-created folders—rejecting overlapping source/destination folders (`processor/paths.rs`), enforces a single active export session (`ExportCancelState`), and acquires an exclusive cross-process `OutputDirLock` in the destination folder (`checkpoint.rs`). |
| **Atomic File & Checkpoint Writes** | No half-written media or corrupt logs | Disk copies, ZIP/TGZ extractions, and `exiftool -o` outputs write to short `.ts-part-*` staging files (safe for 255-byte filenames) and rename atomically on completion. Checkpoints rewrite atomically via `.tmp` + `sync_data()` + rename, and stale `.ts-part-*` / `*_exiftool_tmp` leftovers are swept on resume or retry (`archive.rs`, `checkpoint.rs`, `processor/exiftool.rs`). |
| **Offline Processing** | Zero cloud uploads, zero telemetry | Archive parsing, `BLAKE3` hashing, offline GPS-to-IANA timezone conversion (`tzf-rs` + `chrono-tz`), and ExifTool writes run locally. No analytics, crash reporters, or cloud APIs exist in the app. |
| **Archive, Path & CLI Safety** | Traversal, reserved-name & injection guards | Rejects ZIP Slip (`enclosed_name`), Tar Slip (`sanitize_tar_path`), control characters (`\r`, `\n`, `\0`), Windows drive colons (`:`), and Windows reserved device names (`CON`, `NUL`, `COM1`, etc.) with surfaced scan warnings (`archive.rs`), enforces a 2 MB JSON sidecar cap across all source types, and validates every argument sent to ExifTool's `-@ -` stdin stream (`processor/exiftool.rs`). |
| **Typed IPC & Hardened Shell** | Strict enums, CSP & scoped openers | `ReviewDecisions` uses strict Rust `serde` enums (`models.rs`) so invalid rules are rejected at the IPC boundary. Production builds enforce a strict CSP (`default-src 'self'; script-src 'self'`), `open_folder` is locked exclusively to the active export destination directory, `save_json_report` enforces `.json` + 50 MB bounds, and `open_url` allows `https://` only (`tauri.conf.json`, `lib.rs`). |
| **Cryptographically Signed Updates** | Ed25519 + SHA-256 verified updater | The optional GitHub Releases update check can be disabled in **Settings**. Downloads ignore frontend URLs, accept only official GitHub HTTPS release hosts (including across redirects), enforce a 250 MB cap, verify the detached Ed25519 signature (`SHA256SUMS.txt.sig`) against the embedded public key (`ed25519-dalek` `verify_strict`), and verify the installer's SHA-256 digest before launching or mounting (`updater.rs`). |
| **Pinned CI & Release Pipeline** | Verified before publishing | Releases require a mandatory `verify` job (`npm run build`, `cargo fmt --check`, `cargo clippy --all-targets -- -D warnings`, `cargo test`) before building binaries, pin macOS ExifTool to `v13.25`, and sign `SHA256SUMS.txt` using an offline Ed25519 key stored only in GitHub Actions secrets (`.github/workflows/release.yml`). |

### What Network Access Exists?

Takeout Studio makes **no network requests during scanning, auditing, deduplication, or export**. The only optional network request is checking the public GitHub Releases API (`api.github.com`) for newer app versions—which you can turn off in **Settings**.

### Verifying Downloads & Building From Source

Release installers are open-source builds signed at the release-manifest level (`SHA256SUMS.txt` + `SHA256SUMS.txt.sig`), though the binaries themselves are not yet EV code-signed or Apple notarized—so Windows SmartScreen or macOS Gatekeeper may display a warning on first launch. You can:

1. **Verify checksums** against `SHA256SUMS.txt` (authenticated by `SHA256SUMS.txt.sig`) attached to each GitHub Release:
   - **Windows (PowerShell):** `Get-FileHash <installer-file> -Algorithm SHA256`
   - **macOS / Linux:** `shasum -a 256 <file>` or `sha256sum <file>`
2. **Audit the code & CI logs** — every release binary is built publicly via [GitHub Actions](.github/workflows/release.yml) from this repository.
3. **Build locally** yourself using the commands in [Development Setup & Testing](#development-setup--testing).

### Reporting Security Issues

If you discover a security bug, path-validation issue, or data-loss edge case, please open a report on [GitHub Issues](https://github.com/nuweshhh/takeout-studio/issues) (or use GitHub's **Security → Report a vulnerability** advisory if available) without attaching private photos or unredacted personal metadata.

---

## Features

- **Multi-Folder, `.zip` & `.tgz` / `.tar.gz` Direct Streaming (`archive.rs`)**
  - Combine multiple extracted folders (`Takeout`, `Takeout 2`, `Takeout 3`), `.zip` parts, and `.tgz` / `.tar.gz` archives in a single scan—no manual merging or temp-folder extraction.
  - Canonical path normalization (`Takeout/Google Photos/...`) and an $O(1)$ source-aware `SidecarIndex` (`processor/plan.rs`) pair media and JSON sidecars seamlessly across mixed source types.
  - Automatically filters macOS metadata artifacts (`.DS_Store`, `._*`, `__MACOSX/`), guards against traversal/control-chars/Windows reserved names with surfaced warnings, and caps JSON sidecars at 2 MB across all source types.
  - **Per-Source ZIP Batching & 256 KB Buffered `ZipCache`:** Groups scanning, deduplication, and export preparation by `source_id` so each `.zip` central directory is opened once per source rather than once per Rayon worker thread, paired with 8 MB Rayon worker stacks for 100k+ file stability.
  - Single-pass sequential `.tgz` / `.tar.gz` streaming with stream-completeness verification, inline magic-byte auditing, JSON preloading, and a bounded `Condvar` queue handing extracted media straight to the ExifTool worker pool.
- **Atomic Exports & Two-Stage Crash-Resume Checkpoints (`checkpoint.rs`, `processor/execute.rs`)**
  - Writes every file via a short `.ts-part-*` staging path (safe even for 250-byte filenames) and atomically renames on completion; automatically cleans leftovers and stale `*_exiftool_tmp` files on error, cancel, or resume.
  - Records two-stage completion (`metadata_done`, `album_links_done`, and verified `dest_size`) to `.takeout-studio-checkpoint.jsonl` using atomic rewrites and periodic `sync_data()` flushes.
  - Includes source paths and all export rules in the `BLAKE3` `config_hash` check on resume; retries reuse already-copied primary files in place without creating `_1` duplicates.
  - Offers **Resume export** or **Start fresh** directly on **Export**, supports **Retry failed files** from **Export** or **Done**, and automatically removes the checkpoint file on a clean 100% completion.
- **Offline GPS Timezone Engine (`timezone.rs`)**
  - Uses an embedded `tzf-rs` dataset (`bundled`, protobuf-free) and `chrono-tz` to resolve `(latitude, longitude)` into historical DST-aware IANA timezones completely offline.
  - Configurable modes in **Review**: **GPS → Local fallback** *(default)*, **System local timezone**, or **Keep raw UTC (`+00:00`)**.
  - **Photos:** Writes local wall-clock time to `DateTimeOriginal` / `CreateDate` / `ModifyDate` plus EXIF 2.31 `OffsetTimeOriginal` / `OffsetTimeDigitized` / `OffsetTime`.
  - **QuickTime Videos (`.mp4`, `.mov`, `.m4v`, `.3gp`):** Stores UTC in `QuickTime:CreateDate` / `ModifyDate` / `TrackCreateDate` / `MediaCreateDate` per spec and local time with offset in `Keys:CreationDate`.
  - **OS File Timestamps:** Stamped natively from the true UTC instant (`FileTimes::set_modified` across all platforms + native creation/`birthtime` timestamps on Windows and macOS APFS).
- **Next-Gen Fuzzy Sidecar Matcher & BOM Tolerance (`matcher.rs`, `dates.rs`, `processor/metadata.rs`)**
  - Handles `.json`, `.supplemental-metadata.json`, mid-word truncations (`.suppl.json`, `.supplemental-met.json`), strict 46-char filename truncation, `(N)` duplicate counter swaps, localized `-edited`/`-EFFECTS` inheritance (`-bearbeitet`, `-modifié`, `-editado`, `-edytowano`, etc.), Live Photo `.MP4`/`.MOV` → `.HEIC`/`.JPG` pairing, and localized `Trash`/`Bin` detection.
  - Strips leading UTF-8 BOMs (`\u{feff}`) so JSON sidecars edited by external tools parse cleanly.
- **Archive Health Audit, EXIF Preservation & Magic-Byte Repair (`archive.rs`, `dates.rs`, `processor/`)**
  - **Camera EXIF Preservation:** Preserves existing valid embedded camera EXIF dates when `parse_filename` or `use_folder_year` fallback rules run on files without a Google JSON sidecar.
  - **Wrong Extension Auto-Fixer:** Detects `PNG`/`WebP`/`HEIC`-as-`.JPG` and `MP4`-as-`.MOV` via `infer` magic bytes and renames exported copies before ExifTool writes metadata.
  - **Corrupted & Suspicious Date Audit:** Flags 0-byte/unreadable files and impossible timestamps (`1970` Unix epoch or future years) in **Review** with configurable rules and filterable file lists (`All`, `Has camera date`, `No camera date`).
- **High-Throughput Metadata Engine & Smart EXIF Skip (`processor/`)**
  - **Single-Pass Folder Exports (`exiftool -o <dest>`):** Eliminates redundant copy-then-rewrite passes on disk folders while writing atomically via staging files.
  - **Smart EXIF Skip:** Skips ExifTool when embedded EXIF date, offset, and GPS already match Takeout metadata and no description/favorites/people tags need writing—stamping OS file times natively in Rust.
  - **Disk-Aware Worker Scaling, Timeouts & Crash Recovery:** Auto-scales `2–8` persistent `exiftool -stay_open True` workers with Largest-First (LPT) scheduling on SSD/NVMe, or throttles to `2` sequential workers on HDDs. Enforces 60-second command timeouts, responds promptly to **Cancel**, respawns crashed workers automatically, and surfaces missing-ExifTool or write failures as explicit per-file errors.
- **Output Organization, Album Hardlinks & Live Telemetry (`processor/output.rs`, `ProcessExportScreen.tsx`, `ReportsScreen.tsx`)**
  - **Folder Layouts:** Preserve Takeout folders, organize chronologically by `YYYY/MM` (+ `Unknown Date/`), or Flat export with case-aware collision-safe `_1`, `_2` renaming.
  - **Album Handling:** *Keep albums separate* (with folder-scoped dedup), ***Link albums (0 extra space)*** (hardlinks in `Albums/<Name>/` with automatic copy fallback on FAT32/exFAT), *Merge into timeline*, or *Skip album folders* (evaluated before dedup).
  - **Live Stage Progress & Glanceable Telemetry:** Determinate live progress bars across **Analysis** (`scan-progress`), **Deduplicating**, **Preparing export**, and **Extracting & writing metadata** (`process-progress`), paired with separated 2×2 metric cards (`Files`, `Data transferred`, `Speed`, `Time left`), smart `MB/s` vs. `files/s` throughput formatting, a sticky 2-column Export summary & pre-flight panel, wrapped **Failed files** diagnostics table, **Copy report** / **Copy all**, and native **Save As** dialog (`save_json_report`) for `takeout-studio-report.json`.
- **Cross-Platform Desktop Experience & Signed Updates (`src/api/`, `updater.rs`, `Titlebar.tsx`)**
  - Native builds for **Windows x64** (frameless titlebar + bundled `exiftool.exe`), **macOS Apple Silicon & Intel** (native Overlay titlebar + bundled pinned ExifTool `v13.25` via `/usr/bin/perl`), and **Linux x64** (`.deb` declares `libimage-exiftool-perl` automatically).
  - 4-step guided workflow (**Sources → Review → Export → Done**) with flat surfaces, high-contrast themes (**Monochrome**, **Warm Stone**, **Soft Clay**, **Ash Sage**) in Light/Dark mode, drag-and-drop overlay, keyboard shortcuts (`Ctrl/⌘+O`, `Ctrl/⌘+Shift+O`, `Ctrl/⌘+Enter`, `Ctrl/⌘+1..4`, `Ctrl/⌘+,`, `Delete`), right-click context menus, completion toasts, and Ed25519 + SHA-256 verified updates.

---

## Tested at Scale (200,000-File Stress Test)

## Benchmarks & Scale Testing

Takeout Studio streams directly from multi-part `.zip` / `.tgz` archives through a disk-aware parallel `exiftool -stay_open` pool—eliminating the slow extract-to-temp-folder step and redundant disk writes.

**Test hardware:** Intel Core i5-12500H · 16 GB DDR4-3200 · NVMe Gen 4 SSD · Windows 11.
**Baseline compared:** [GooglePhotosTakeoutHelper_Neo (GPTH Neo)](https://github.com/Xentraxx/GooglePhotosTakeoutHelper_Neo), one of the most active and capable GPTH forks.

### 1. Real-World Multi-ZIP Library (10 ZIPs · 9.99 GB · ~1,058 files)

| Metric | Takeout Studio v1.0.0 | GPTH Neo |
| :--- | :--- | :--- |
| **Archive extraction** | **0s** *(direct ZIP streaming)* | 2m 37s |
| **Scan, match & EXIF export** | **1m 06s** *(~1s scan + 1m 05s export)* | 0m 46s |
| **Total end-to-end time** | **1m 06s (~3.1× faster)** | **3m 23s** |
| **Extra temp disk space required** | **0 GB** | ~10 GB |

### 2. 200,000-File Multi-ZIP Stress Test (`scripts/gen_stress_takeout.py`)

Tested on a 10-part Multi-ZIP archive (~100,000 valid JPEGs/PNGs + ~100,000 JSON sidecars, including cross-ZIP sidecar splits, album duplicates, 46-char truncations, UTF-8 BOMs, wrong-extension PNGs saved as `.jpg`, 0-byte files, `Trash/`, and `1970` timestamps):

| Stage / Metric | Takeout Studio v1.0.0 | GPTH Neo |
| :--- | :--- | :--- |
| **Auditing & sidecar matching** | **~11 seconds** | — |
| **`BLAKE3` duplicate check** | **~1 second** | — |
| **Preparing export (dedup + JSON + offline GPS timezones)** | **~13 seconds** | — |
| **Extracting & writing metadata** | **~8 minutes** (~205–230 files/s) | 45m 26s *(processing only; excludes ZIP extraction)* |
| **Total end-to-end time** | **~8m 25s (>5.4× faster)** | **45m 26s + unzip time** |
| **Outcome** | **99,201** written · **2,799** skipped · **2,000** zero-space album hardlinks · **0 errors** | — |

> *Why it's faster:* Per-source ZIP batching opens each `.zip` central directory once instead of unpacking to disk; `BLAKE3` hashing and an $O(1)$ `SidecarIndex` run natively in Rust; and up to 8 persistent `exiftool -stay_open` workers write metadata in parallel on SSDs. You can reproduce the 200k test yourself using `scripts/gen_stress_takeout.py`.

---

## Workflow at a Glance

Takeout Studio enforces a strict separation between **read-only analysis** and **file execution** across four guided stages:

```mermaid
flowchart LR
    A["1. Sources<br/>Add folder(s), .zip,<br/>or .tgz / .tar.gz"] --> B["Analyze<br/>Per-source ZIP batching, O(1) index,<br/>live progress & BLAKE3 audit"]
    B --> C["2. Review<br/>Categorized rules, timezone mode<br/>& searchable file inspector"]
    C --> D["3. Export<br/>Atomic staging, ExifTool pool,<br/>two-stage checkpoints & hardlinks"]
    D --> E["4. Done<br/>Counts, warnings, wrapped error table,<br/>native JSON log & open folder"]
```

| 1. Sources (Import & Dropzone) | 2. Review (Findings & Rules) |
| :---: | :---: |
| ![Sources Dropzone](docs/screenshots/sources-empty.png) | ![Review](docs/screenshots/review.png) |
| *Drop or pick extracted folder(s), `.zip`, or `.tgz` / `.tar.gz` archives* | *Clearly grouped categories, timezone & audit rules, and searchable file inspector* |

| 3a. Export Setup & Pre-flight | 3b. Live Export Telemetry |
| :---: | :---: |
| ![Export Setup](docs/screenshots/export-setup.png) | ![Export Progress](docs/screenshots/export-progress.png) |
| *2-column setup with sticky summary, disk-space/ExifTool/overlap checks, folder layout & albums* | *Live stage progress, separated 2×2 metric cards, smart throughput units, ETA & safe Cancel* |

| 3c. Crash-Resume Checkpoint | 4. Done & Error Diagnostics |
| :---: | :---: |
| ![Export Checkpoint](docs/screenshots/export-checkpoint.png) | ![Done](docs/screenshots/done.png) |
| *Two-stage checkpoint detection for zero-duplicate Resume or Retry failed files* | *Export summary, readable wrapped Failed files table, native Save JSON log & open folder* |

---

## Installation

Download the latest installer for your platform from [GitHub Releases](https://github.com/nuweshhh/takeout-studio/releases/latest) (each release includes `SHA256SUMS.txt` and its Ed25519 signature `SHA256SUMS.txt.sig`):

### Windows (Windows 10 / 11 x64)
- **NSIS Installer (Recommended):** `Takeout Studio_1.0.0_x64-setup.exe`
- **MSI Package:** `Takeout Studio_1.0.0_x64_en-US.msi`
- **ExifTool:** Bundled automatically inside the installer—no separate setup required.
- *SmartScreen Note:* Because installers are not yet EV code-signed, Windows Defender SmartScreen may prompt on first run. Click **More info → Run anyway**.

### macOS (macOS 12+ — Apple Silicon & Intel)
- **Apple Silicon (M1/M2/M3/M4+):** `Takeout Studio_1.0.0_aarch64.dmg`
- **Intel:** `Takeout Studio_1.0.0_x64.dmg`
- **ExifTool:** Pinned pure-Perl ExifTool (`v13.25`) is bundled automatically inside `Takeout Studio.app` and runs via macOS's built-in `/usr/bin/perl`—no Homebrew setup required (with automatic fallback to `/opt/homebrew/bin/exiftool`, `/usr/local/bin/exiftool`, and `PATH`).
- *Gatekeeper Note:* Because macOS builds are currently unsigned, open Terminal once after moving the app to Applications and run:
  ```bash
  xattr -cr "/Applications/Takeout Studio.app"
  ```

### Linux (x64)
- **Debian / Ubuntu (`.deb`):** `Takeout Studio_1.0.0_amd64.deb` — declares `libimage-exiftool-perl` automatically as a package dependency (`sudo apt install ./Takeout\ Studio_1.0.0_amd64.deb`).
- **AppImage:** `Takeout Studio_1.0.0_amd64.AppImage` *(make executable with `chmod +x`)*. Ensure ExifTool is installed via your package manager (`sudo apt install libimage-exiftool-perl` on Debian/Ubuntu or `sudo dnf install perl-Image-ExifTool` on Fedora).

### Uninstallation
- **Windows:** **Settings → Apps → Installed apps → Takeout Studio**.
- **macOS:** Drag **Takeout Studio.app** from Applications to Trash.
- **Linux:** Delete the `.AppImage` or run `sudo apt remove takeout-studio`.

Uninstalling never touches your source Takeout archives or exported photo libraries.

---

## Getting Started

1. **Launch Takeout Studio** on **1. Sources** (or drag and drop folders/archives directly onto the window).
2. Click **Add archives** (`Ctrl/⌘+O`) and/or **Add folder** (`Ctrl/⌘+Shift+O`), then click **Analyze sources** (`Ctrl/⌘+Enter`) to monitor live analysis progress and inspect totals and audit counts inline.
3. Click **Review findings** to open **2. Review**, choose your **Timestamp timezone conversion** mode (`GPS → Local fallback`, `System local`, or `UTC`), inspect flagged file lists, configure rules, and click **Confirm and continue**.
4. On **3. Export**, choose a separate destination folder, pick your **Folder structure** (`Preserve`, `YYYY/MM`, or `Flat`) and **Album handling** (including **Link albums (0 extra space)**), verify the sticky **Export summary** & pre-flight checks (or choose **Resume export** if a matching checkpoint is detected), and start the export.
5. On **4. Done**, review exported/resumed/hardlinked counts, inspect any warnings or failed files, retry failed files in place if needed, copy or save `takeout-studio-report.json` via the native Save dialog, open the destination folder, or click **Start new archive**.

---

## Technology Stack

| Layer | Technology | Role |
| :--- | :--- | :--- |
| **Desktop Framework** | [Tauri v2](https://v2.tauri.app/) | Cross-platform desktop shell, hardened CSP, IPC bridge, native file dialogs, and NSIS/MSI/DMG/AppImage/DEB bundling |
| **Frontend** | React, TypeScript, Vite | Component UI, strict typing, thin `src/api/` IPC layer, and fast dev/production bundling |
| **Styling & Icons** | Tailwind CSS v4, `lucide-react` | Flat theme tokens, subtle overlay glass, 4 themes, light/dark modes, and iconography |
| **State Management** | Zustand (`useWorkspaceStore`) | Tracks navigation, scan summaries, review/timezone rules, output modes, reports, toasts, and updater state |
| **Backend** | Rust (`src-tauri`) | Shared source classifier, per-source ZIP batching, modular plan/execute pipeline, atomic file I/O, hashing, timezone conversion, two-stage checkpointing, and worker pool orchestration |
| **Core Crates** | `ed25519-dalek`, `sha2`, `blake3`, `tzf-rs`, `chrono-tz`, `flate2`, `tar`, `zip`, `infer`, `jwalk`, `rayon`, `kamadak-exif`, `chrono`, `regex`, `sysinfo`, `reqwest`, `semver` | Ed25519 release signature & SHA-256 verification, `BLAKE3` deduplication, offline GPS-to-IANA lookup, `.tgz`/`.tar.gz` & `.zip` streaming, magic-byte detection, parallel I/O, EXIF header/offset checks, date parsing, disk-kind/space checks, and GitHub update checks |
| **Metadata Engine** | [ExifTool](https://exiftool.org/) | Disk-aware parallel persistent `-stay_open` workers with 60s timeouts, stale temp cleanup, and automatic crash respawn |

---

## Architecture

Takeout Studio separates presentation (React/TypeScript in the WebView) from archive I/O, shared planning, atomic execution, checkpointing, and signed updates (Rust backend).

```mermaid
flowchart TB
    subgraph Frontend["Frontend (React + TypeScript + Tailwind v4)"]
        UI["Screens & Shell<br/>Sources · Review · Export · Done · Settings · UpdateModal"]
        API["src/api/<br/>scanner · processor · updater · system · events"]
        Store["Zustand Store<br/>scanSummary · decisions · processReport · toast · theme"]
        UI <--> Store
        Store --> API
        UI --> API
    end

    subgraph IPC["Tauri v2 IPC Bridge (Strict CSP & Typed Enums)"]
        Cmds["Commands:<br/>scan_takeout · check_preflight · start_export · cancel_export<br/>save_json_report · check_for_update · install_update · open_folder · open_url"]
        Events["Events:<br/>scan-progress (stage, current, total, percent, detail)<br/>process-progress (stage, current, total, bytesProcessed, totalBytes, percent, speed, eta)"]
    end

    subgraph Backend["Rust Core (src-tauri/src)"]
        Archive["archive.rs<br/>Multi-folder / ZIP / TGZ layer, atomic staging, path guards & infer"]
        Scanner["scanner.rs<br/>Per-source batched health audit, live scan-progress & O(1) SidecarIndex"]
        Matcher["matcher.rs<br/>5-pass UTF-8-safe fuzzy JSON matcher & Trash detection"]
        Dates["dates.rs<br/>kamadak-exif (+ OffsetTimeOriginal) · regex · BOM strip"]
        Timezone["timezone.rs<br/>Offline GPS → IANA + DST (tzf-rs + chrono-tz)"]
        Dedup["dedup.rs<br/>Per-source 3-stage BLAKE3 dedup with live progress & album groups"]
        Checkpoint["checkpoint.rs<br/>Atomic two-stage JSONL crash recovery, OutputDirLock & config hash"]
        Processor["processor/<br/>mod · plan · execute · cancel · paths · metadata · exiftool · output · queue · progress"]
        Updater["updater.rs<br/>Ed25519 (SHA256SUMS.txt.sig) + SHA-256 verified GitHub Releases updater"]
    end

    Exif["Parallel ExifTool Pool (2–8 SSD / 2 HDD · 60s timeout · auto-respawn)<br/>exiftool -stay_open True -charset utf8 -@ -"]

    API -->|invoke| Cmds
    Cmds --> Scanner
    Cmds --> Processor
    Cmds --> Updater
    Scanner --> Archive
    Scanner --> Processor
    Scanner --> Dates
    Scanner --> Dedup
    Processor --> Archive
    Processor --> Matcher
    Processor --> Dates
    Processor --> Timezone
    Processor --> Dedup
    Processor --> Checkpoint
    Processor -->|stdin| Exif
    Exif -->|stdout| Processor
    Scanner -->|emit| Events
    Processor -->|emit| Events
    Events --> UI
```

### Key Architectural Boundaries

- **Frontend responsibilities:** Workflow navigation, multi-source picking and drag-and-drop, theme/mode switching, live scan/dedup/prep/export progress rendering, displaying categorized findings and filterable file lists, capturing review/timezone/album/resume rules, saving reports via the native Save dialog, and presenting the changelog modal via `src/api/`.
- **Backend responsibilities:** Shared source classification (`classify_sources`), per-source ZIP batching, and $O(1)$ `SidecarIndex` (`processor/plan.rs`), 8 MB Rayon worker stacks with panic logging (`lib.rs`), modular export execution (`processor/execute.rs`), skip-before-dedup and folder-scoped deduplication, atomic `.ts-part-*` file and checkpoint writes, two-stage checkpoint state (`metadata_done`, `album_links_done`) with cross-process `OutputDirLock`, single-active-export session locking, strict `serde` enum validation (`models.rs`), restricted `open_folder` enforcement, offline GPS-to-IANA timezone resolution, Smart EXIF Skip, native Windows & macOS APFS file timestamps, disk-aware ExifTool pool orchestration with 60s timeouts, and Ed25519 + SHA-256 authenticated GitHub Release updates.
- **IPC contracts:**
  - `scan_takeout({ path?, paths? })` → Streams live `scan-progress` events and returns `ScanSummary` (counts, sizes, `sourceMode`, flagged file lists, and `scanWarnings`).
  - `check_preflight({ sourcePaths?, outputPath, decisions? })` → Returns `PreflightInfo` (`availableBytes`, `exiftoolAvailable`, `overlapError`, and optional `checkpoint` status with `completedCount`, `partialCount`, and `configMatches`).
  - `start_export({ sourcePath?, sourcePaths?, outputPath, decisions, resume? })` → Enforces a single active export session and exclusive output directory lock, streams throttled `process-progress` events across Deduplicating, Preparing export, and Extraction via `ProgressSink`, and returns `ProcessReport` (including `hardlinksCreated`, `albumCopiesFallback`, `resumedCount`, `errors`, and `warnings`).
  - `cancel_export()` → Signals the active session's `CancelToken` via `ExportCancelState` so reader threads and ExifTool workers shut down cleanly while flushing the checkpoint to disk.
  - `save_json_report({ path, content })` → Writes a `.json` report chosen via Tauri's native Save dialog (enforcing a `.json` extension and 50 MB size cap).
  - `check_for_update()` / `install_update()` → Queries GitHub Releases API, locks the verified platform asset + `SHA256SUMS.txt` + `SHA256SUMS.txt.sig` URLs in Rust managed state (`VerifiedUpdateState`), verifies the Ed25519 signature over `SHA256SUMS.txt`, streams the installer with a 250 MB cap, verifies SHA-256, and launches/mounts natively.

---

## Project Structure

```text
takeout-studio/
├── .github/
│   └── workflows/
│       ├── ci.yml                      # Cross-platform CI (fmt, clippy, build, tests + pinned ExifTool 13.25)
│       └── release.yml                 # Tag-triggered (v*) verify gate, release matrix & Ed25519-signed SHA256SUMS
├── docs/
│   └── screenshots/                    # README application screenshots
├── public/
│   └── icon.png                        # Titlebar icon asset
├── scripts/
│   └── gen_stress_takeout.py           # Zero-dependency 200,000-file Multi-ZIP Takeout stress generator
├── src/
│   ├── api/                            # Centralized Tauri invoke/listen wrappers
│   │   ├── events.ts
│   │   ├── index.ts
│   │   ├── processor.ts
│   │   ├── scanner.ts
│   │   ├── system.ts
│   │   └── updater.ts
│   ├── components/
│   │   ├── shell/
│   │   │   ├── Titlebar.tsx            # Frameless titlebar (Windows), Overlay bar (macOS), native (Linux)
│   │   │   └── Sidebar.tsx             # 4-step workflow navigation, status & unread Done badge
│   │   ├── ui/                         # PageFrame, Dialog, Toast, ContextMenu, RadioGroup, etc.
│   │   └── UpdateModal.tsx             # Formatted Markdown changelog & verified update modal
│   ├── contracts/                      # Shared TypeScript IPC interfaces
│   ├── screens/
│   │   ├── ImportAnalyzeScreen.tsx     # Sources (import, drag-drop, live scan progress & summary)
│   │   ├── ReviewScreen.tsx            # Two-pane categorized findings, rules & file inspector
│   │   ├── ProcessExportScreen.tsx     # 2-column setup, sticky preflight, checkpoints, hardlinks & 2×2 telemetry
│   │   ├── ReportsScreen.tsx           # Done summary, warnings, wrapped error table, native JSON save & retry
│   │   └── SettingsScreen.tsx          # Themes, updates, privacy, about & technical details
│   ├── store/
│   │   └── useWorkspaceStore.ts        # Zustand workspace, session locks & persistence
│   ├── styles/
│   │   ├── app.css
│   │   └── tokens.css
│   ├── utils/
│   │   └── format.ts
│   └── App.tsx                         # Shell layout, drag-drop, shortcuts, toast & routing
├── src-tauri/
│   ├── icons/                          # Generated .ico, .icns, and .png app icons
│   ├── resources/                      # Bundled Windows exiftool.exe & notices (macOS Perl ExifTool fetched in CI)
│   ├── src/
│   │   ├── processor/
│   │   │   ├── mod.rs                  # Slim export orchestrator, lock/checkpoint setup & scoped worker dispatch
│   │   │   ├── plan.rs                 # Shared classify_sources, per-source ZIP batching, O(1) SidecarIndex & ExportPlan
│   │   │   ├── execute.rs              # Unified Disk/ZIP/TGZ/retry execution, metadata & checkpoint recording
│   │   │   ├── cancel.rs               # Per-session CancelToken, single-session lock & SessionGuard
│   │   │   ├── paths.rs                # Overlap guard, symlink-safe disk mounts & OS/APFS file times
│   │   │   ├── metadata.rs             # Takeout JSON parsing, fallback EXIF guard & Smart Skip
│   │   │   ├── exiftool.rs             # Persistent -stay_open workers, 60s timeout, temp cleanup & respawn
│   │   │   ├── output.rs               # Destination layout, case-aware collision naming & album hardlinks
│   │   │   ├── queue.rs                # Bounded deadlock-free Condvar queue for .tgz handoff
│   │   │   └── progress.rs             # ProgressSink trait & work-weighted throttled ETA telemetry
│   │   ├── lib.rs                      # Tauri commands, 8 MB Rayon pool, panic logger, save_json_report & open_folder
│   │   ├── models.rs                   # Strict Serde enums & IPC payload structs
│   │   ├── archive.rs                  # Multi-folder / ZIP / TGZ layer, atomic staging, path guards & infer
│   │   ├── checkpoint.rs               # Atomic two-stage JSONL crash-resume, OutputDirLock & BLAKE3 config hash
│   │   ├── scanner.rs                  # Per-source batched health auditor with live scan-progress events
│   │   ├── matcher.rs                  # 5-pass fuzzy JSON sidecar matcher & Trash detection
│   │   ├── dates.rs                    # kamadak-exif (+ OffsetTimeOriginal), regex & BOM strip
│   │   ├── timezone.rs                 # Offline GPS-to-IANA + DST lookup (tzf-rs + chrono-tz)
│   │   ├── dedup.rs                    # Per-source 3-stage BLAKE3 dedup with live progress & album group selection
│   │   ├── updater.rs                  # Ed25519 + SHA-256 authenticated GitHub Releases updater
│   │   └── tests.rs                    # 31 unit, security, integrity, signature, resume & E2E export tests
│   ├── Cargo.toml                      # Rust dependencies (Edition 2024, GPL-3.0-only)
│   ├── tauri.conf.json                 # Base cross-platform Tauri config, CSP & Linux .deb ExifTool dependency
│   ├── tauri.windows.conf.json         # Windows-specific Mica frameless window & ExifTool bundle
│   └── tauri.macos.conf.json           # macOS Overlay titlebar & pure-Perl ExifTool resource config
├── .gitattributes                      # Linguist rules for vendored ExifTool resources
├── LICENSE                             # GNU General Public License v3.0 (GPL-3.0-only)
├── package.json                        # Frontend scripts & dependencies
└── README.md
```

---

## Development Setup & Testing

### Prerequisites

- **Node.js** (LTS) and **npm**
- **Rust toolchain** (`rustup`, `cargo` — Rust 1.85+ for Edition 2024)
- **Platform build tools:**
  - **Windows:** Microsoft C++ Build Tools + WebView2. Place `exiftool.exe` and `exiftool_files/` in `src-tauri/resources/` (or on `PATH`).
  - **macOS:** Xcode Command Line Tools (`xcode-select --install`). Optional for local dev: `brew install exiftool` (release/CI builds fetch and bundle pinned pure-Perl ExifTool `v13.25` automatically).
  - **Linux (Ubuntu/Debian):** `sudo apt-get install -y libwebkit2gtk-4.1-dev libappindicator3-dev librsvg2-dev patchelf libimage-exiftool-perl`.

### Commands

```bash
# 1. Clone and install frontend dependencies
git clone [https://github.com/nuweshhh/takeout-studio.git](https://github.com/nuweshhh/takeout-studio.git)
cd takeout-studio
npm install

# 2. Run Rust formatting, Clippy, and all 31 unit/integration tests
cargo fmt --manifest-path src-tauri/Cargo.toml -- --check
cargo clippy --manifest-path src-tauri/Cargo.toml --all-targets -- -D warnings
cargo test --manifest-path src-tauri/Cargo.toml

# 3. Build frontend & run in development mode
npm run build
npm run tauri dev

# 4. Build standalone installers for your current OS
npm run tauri build

# 5. Optional: generate a 200,000-file synthetic Multi-ZIP stress set
python scripts/gen_stress_takeout.py --out ./stress-takeout-200k --media 100000 --parts 10
```

### Continuous Integration & Releases

- **[`.github/workflows/ci.yml`](.github/workflows/ci.yml):** Runs `npm run build`, `cargo fmt --check`, `cargo clippy --all-targets -- -D warnings`, and `cargo test` across `windows-latest`, `macos-15` (with pinned ExifTool `v13.25`), and `ubuntu-22.04` (with `libimage-exiftool-perl`) on code pushes and pull requests to `main`.
- **[`.github/workflows/release.yml`](.github/workflows/release.yml):** Triggered by pushing a `v*` tag; runs the mandatory `verify` job first, builds Windows (`.exe`, `.msi`), macOS (`aarch64` & `x64` `.dmg` with bundled pinned ExifTool `v13.25`), and Linux (`.AppImage`, `.deb`) bundles automatically, then generates `SHA256SUMS.txt` and signs it with Ed25519 (`SHA256SUMS.txt.sig`) before attaching both to the draft GitHub Release.

---

## Supported Formats and Limitations

### Supported Inputs & Extensions

| Category | Supported Formats |
| :--- | :--- |
| **Sources** | One or more extracted Takeout folders, `.zip` archives, `.tgz` / `.tar.gz` archives, or any mixed combination |
| **Images** | `.jpg`, `.jpeg`, `.png`, `.heic`, `.heif`, `.webp`, `.gif`, `.bmp`, `.tif`, `.tiff`, `.dng`, `.raw` |
| **Videos** | `.mp4`, `.mov`, `.m4v`, `.mkv`, `.avi`, `.webm`, `.3gp`, `.mts`, `.wmv` |
| **Metadata** | `.json` (including `.supplemental-metadata.json`, truncated variants, and UTF-8 BOM files) |

### Metadata Fields Written (via ExifTool & Native Rust)

- **Photos:** Local wall-clock `DateTimeOriginal`, `CreateDate`, `ModifyDate`; EXIF 2.31 `OffsetTimeOriginal`, `OffsetTimeDigitized`, `OffsetTime`; `FileCreateDate`, `FileModifyDate`; `GPSLatitude`/`GPSLatitudeRef`, `GPSLongitude`/`GPSLongitudeRef` (with `0.0, 0.0` Null Island guard); `ImageDescription`, `XMP:Description`; optional `XMP:Rating=5` (Favorites) and `XMP:Subject` (People tags).
- **Videos (`.mp4`, `.mov`, `.m4v`, `.3gp`):** UTC `QuickTime:CreateDate`, `QuickTime:ModifyDate`, `TrackCreateDate`, `MediaCreateDate` (per QuickTime spec); local-with-offset `Keys:CreationDate`; `FileCreateDate`, `FileModifyDate`; and `Keys:GPSCoordinates`.
- **OS File Times (Smart EXIF Skip / Fallback & macOS APFS):** Stamps OS modification times across all platforms and native creation (`birthtime`) timestamps on Windows and macOS APFS from the true UTC Unix instant.

### Known Limitations

- **External ExifTool on Linux AppImage:** Windows, macOS, and Debian/Ubuntu `.deb` packages handle ExifTool automatically; Linux AppImage users install ExifTool once via their distribution's package manager (`libimage-exiftool-perl` / `perl-Image-ExifTool`).
- **Container format & malformed camera headers:** ExifTool's ability to embed specific tags varies by container format (for example, `.gif` or `.webm`), and some modded camera apps (such as certain GCam Portrait files) embed malformed `IFD0` pointers that ExifTool refuses to rewrite to avoid image corruption. In those cases, the file is still exported safely, OS file timestamps are applied, and the exact ExifTool error is surfaced in **Done**.
- **Hardlink filesystem support:** Zero-space album hardlinks require a hardlink-capable filesystem on the destination drive (NTFS on Windows, APFS on macOS, ext4/btrfs on Linux); on FAT32 or exFAT destinations, Takeout Studio automatically falls back to standard file copies.
- **Unsigned binaries:** Release manifests are Ed25519-signed for the in-app updater, while the OS installer binaries themselves are not yet EV code-signed or Apple notarized—so Windows SmartScreen or macOS Gatekeeper may prompt on first launch.

---

## Troubleshooting and FAQ

**Does Takeout Studio upload my photos or GPS coordinates to the internet?**
No. Scanning, deduplication, extraction, offline GPS-to-timezone lookup (`tzf-rs`), and EXIF writing all run locally offline. The only optional network call is the GitHub Releases update check, which you can disable in **Settings**.

**Can I mix multiple extracted folders, `.zip`, and `.tgz` archives in one run?**
Yes. On **Sources**, use **Add archives** and **Add folder** (or drag and drop) to combine any mix of Takeout folders (`Takeout`, `Takeout 2`), `.zip`, and `.tgz` / `.tar.gz` archives. Paths are normalized internally so JSON sidecars match across source boundaries.

**What happens if a large export is cancelled, fails on a few files, or my computer shuts down halfway through?**
Takeout Studio writes files atomically via `.ts-part-*` staging paths and maintains a two-stage `.takeout-studio-checkpoint.jsonl` log in your destination folder tracking copy, metadata, and album-link completion separately. Re-open Takeout Studio, select the same sources and destination folder, and click **Resume export** or **Retry failed files** to skip intact files and finish incomplete items in place without creating `_1` duplicates. If sources or export rules changed, the backend rejects mismatched resume requests so you can start fresh or restore matching settings.

**How does Takeout Studio handle existing camera EXIF dates when there is no JSON sidecar?**
When **Parse date from filename** or **Fallback to folder year** is selected for files without a Google JSON sidecar, Takeout Studio preserves any existing valid embedded camera EXIF date and only applies the fallback to files that lack one.

**How does Takeout Studio handle UTC vs. local timezones?**
By default (**GPS → Local fallback** in **Review**), Takeout Studio resolves each geotagged item's coordinates offline to its IANA timezone with historical DST, writing local wall-clock time + `OffsetTimeOriginal` to photos, UTC + `Keys:CreationDate` to QuickTime videos, and the true UTC instant to OS file times. Photos without GPS fall back to your system's local timezone (or you can force **System local** or **UTC**).

**How do Album Hardlinks work, and what if my drive is exFAT?**
With **Link albums (0 extra space)** enabled in **Export**, each duplicate photo is exported once to your `YYYY/MM` or flat timeline, metadata is written first, and then hardlinks are created in `Albums/<Name>/` pointing to the exact same file on disk. If the destination filesystem does not support hardlinks (such as FAT32 or exFAT), it automatically falls back to copying.

**Do I need to install ExifTool separately?**
No on **Windows**, **macOS**, and **Debian/Ubuntu `.deb`**—ExifTool is bundled automatically on Windows/macOS and declared as a package dependency in `.deb` builds. On Linux **AppImage** or non-Debian distros, install ExifTool once via your package manager (`libimage-exiftool-perl` / `perl-Image-ExifTool`), then re-select your destination folder to re-run the pre-flight check.

**Why did Takeout Studio flag files under "Wrong file extensions"?**
Apps like WhatsApp or older Google Photos exports sometimes save PNG, WebP, or HEIC files with a `.jpg` extension. ExifTool refuses to write metadata when the extension disagrees with the binary file header. Keeping **Auto-fix wrong extensions** enabled renames exported copies to their true extension before writing metadata.

---

## Contributing

Contributions, bug reports, and feature suggestions are welcome:

1. **Bug Reports & Feature Requests:** Open an issue on [GitHub](https://github.com/nuweshhh/takeout-studio/issues) with your OS version, steps to reproduce, and (if relevant) a redacted `takeout-studio-report.json`.
2. **Pull Requests:**
   - Fork the repository and create a focused branch.
   - Follow existing conventions: TypeScript functional components with Tailwind v4 theme variables (`var(--...)`) and `src/api/` wrappers on the frontend, and idiomatic Rust modules in `src-tauri/src/` on the backend.
   - Verify locally with `cargo fmt --manifest-path src-tauri/Cargo.toml -- --check`, `cargo clippy --manifest-path src-tauri/Cargo.toml --all-targets -- -D warnings`, `cargo test --manifest-path src-tauri/Cargo.toml`, and `npm run build` before opening a PR.

---

## Code signing policy

Free code signing is provided by [SignPath.io](https://signpath.io/), certificate by [SignPath Foundation](https://signpath.org/) *(application in progress for upcoming Windows releases)*.

- **Build provenance:** Release binaries are built exclusively by automated [GitHub Actions](.github/workflows/release.yml) workflows directly from this public repository—never on a personal machine.
- **Team & roles:** Maintainer, committer, and approver: **Anshuman Tripathy** ([@nuweshhh](https://github.com/nuweshhh)), with MFA enabled on GitHub and SignPath accounts.
- **Third-party binaries:** Windows installers bundle upstream [ExifTool](https://exiftool.org/) by Phil Harvey (which is not signed with Takeout Studio's certificate).
- **Privacy policy:** This program will not transfer any information to other networked systems unless specifically requested by the user or the person installing or operating it.

## License and Acknowledgements

### License

- **Takeout Studio source code:** Licensed under the **[GNU General Public License v3.0 (GPL-3.0-only)](LICENSE)** starting with `v1.0.0`. You are free to use, study, share, and modify this software under the terms of GPL-3.0, provided that any redistributed derivatives remain open source under GPL-3.0. *(Releases prior to `v1.0.0` were published under the MIT License.)*
- **Bundled ExifTool (Windows & macOS):** Release builds bundle [ExifTool](https://exiftool.org/) by Phil Harvey, dual-licensed under the GNU GPL (v1 or later) and the Artistic License (same terms as Perl). See `src-tauri/resources/THIRD-PARTY-LICENSES.txt` for details.

### Author & Acknowledgements

- Created by **Anshuman Tripathy** ([@nuweshhh](https://github.com/nuweshhh))
- Powered by [Tauri](https://v2.tauri.app/), [ExifTool](https://exiftool.org/) by Phil Harvey, [ed25519-dalek](https://crates.io/crates/ed25519-dalek), [tzf-rs](https://crates.io/crates/tzf-rs), [chrono-tz](https://crates.io/crates/chrono-tz), [flate2](https://crates.io/crates/flate2), [tar](https://crates.io/crates/tar), [zip](https://crates.io/crates/zip), [infer](https://crates.io/crates/infer), [jwalk](https://crates.io/crates/jwalk), [BLAKE3](https://crates.io/crates/blake3), [Rayon](https://crates.io/crates/rayon), [sysinfo](https://crates.io/crates/sysinfo), [kamadak-exif](https://crates.io/crates/kamadak-exif), [Tailwind CSS](https://tailwindcss.com/), and [Lucide](https://lucide.dev/).