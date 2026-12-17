# Romster Flash — Detailed Module Reference / Ayrıntılı Modül Rehberi

> This document contains detailed descriptions of each module in Romster Flash so the main [README.md](../README.md) and [README.tr.md](../README.tr.md) stay concise.

---

## 1. Guided Wizard (Easy Mode) vs. Expert Mode

- **Guided Wizard (Easy Mode):** Walks users through USB connection, ROM selection/download, pre-flight verification, and flashing while hiding `Clean All & Lock` to reduce accidental relock mistakes.
- **Expert Mode:** Exposes Fastboot script selection (`Clean All`, `Save User Data`, `Clean All & Lock`, raw `.bat` compatibility mode), Single Image & A/B Queue, Device Toolbox, Read-Only Modem/IMEI Diagnostics, Encrypted Critical Partition Backup/Restore, and auto-surfacing EDL/MTK tabs.
- **Hard Safety Guards (Active in Both Modes):**
  - Definite **codename mismatch** (exact normalized hardware codename — never marketing name) is blocked in both modes.
  - Definite **Anti-Rollback (ARB)** violation (`device anti > ROM anti`) is blocked in both modes (including backend enforcement right before both structured step-by-step and raw `.bat` flashing).
  - **`Clean All & Lock`** is blocked if codename does not match, cannot be verified, or if China (`CN`) hardware is paired with a non-CN ROM.
  - **China (`_cn_`) ROMs** are explicitly tagged; cross-region installs on matching hardware require confirmation explaining language, Google Play services, and notification differences.

## 2. Official ROM Catalog & Xiaomi.eu Studio

- **Official Catalog:** Browse Latest Releases and Historical Archives for Xiaomi / Redmi / POCO (HyperOS & MIUI), filter by Fastboot `.tgz` or Recovery `.zip`, download with 8-connection resumable transfer (`Pause`, `Resume`, `Cancel & Delete`), check MD5, and extract `.tgz` archives with live progress.
- **Smart Local Detection:** Scans `Documents\Romster Flash\Downloads` and `ExtractedRoms` to mark ROM rows as **Downloaded**, **Extracted (Ready)**, or **Partial (%XX)**.
- **Xiaomi.eu Studio:** Live SourceForge catalog for MIUI 14 & HyperOS builds, multi-codename script validation, split `super.img` support, and Fastboot / Hybrid / TWRP visual guide.

## 3. Modem Rescue, Read-Only Modem/IMEI Diagnostics & Critical Partition Backup

- **Modem Rescue:** Assists in flashing only modem/baseband partitions (`modem`, `modemfirmware`, `md1img`, optional `dsp`/`bluetooth`) from a matching regional Fastboot ROM without wiping user data. *(Note: ROM layouts vary across newer devices — on some models such as Redmi Note 17 Pro CN, automatic archive extraction may not detect the modem image automatically and manual selection from an extracted Fastboot ROM is required.)*
- **Read-Only Modem & IMEI Diagnostics:** Inspects baseband version, `hwc` region, SIM/radio state, read-only masked IMEI presence, and Fastboot/ADB modem partition list. **Strictly read-only — never writes or modifies IMEI/NVRAM.**
- **Critical Partition Backup & Restore (Expert Mode Only):**
  - Supported **only** via **Custom Recovery (TWRP / OrangeFox) ADB** or **Rooted ADB (`su`)**. Fastboot (protocol has no dump command), non-root ADB, and unverified EDL/MTK readback are not supported.
  - Encrypts dumps (`modemst1`, `modemst2`, `fsg`, `fsc`, `persist`, `efs`, `nvram`, `nvdata`, `protect1/2`) using **PBKDF2-HMAC-SHA256 (200,000 iterations) + AES-256-GCM** with per-partition **SHA-256** and a **device fingerprint**.
  - Refuses cross-device restores and automatically creates a pre-restore snapshot before writing.

## 4. Custom ROM, TWRP / OrangeFox Auto-Finder & ADB Sideload

- Looks up official OrangeFox and TWRP builds for the connected codename, supports `fastboot boot` (temporary boot) or recovery flashing, live-progress `adb sideload`, and `/sdcard/` zip push.

## 5. Qualcomm EDL (9008) & MediaTek (MTK) — Experimental

- **Not yet tested on physical hardware.**
- Auto-surfaces when a Qualcomm 9008 or MediaTek VCOM/PreLoader COM port connects (or when enabled in Settings).
- Wraps `QSaharaServer.exe` + `fh_loader.exe` (Qualcomm) and `SP_download_tool.exe` (MediaTek). Most modern Xiaomi devices require an official **Xiaomi Authorized Account** (EDL Auth / MTK `.auth`) — Romster Flash does **not** bypass vendor authorization.

## 6. System Guards, Privacy Masking & Updates

- **Sleep Prevention (`SetThreadExecutionState`):** Keeps Windows awake during active flashes, downloads, and extractions.
- **Pre-Flight Disk & Battery Checks:** Warns before large downloads/extractions on low free disk space and warns in Pre-Flight when device battery is low (`< 20%` or `< 3.60V`).
- **Privacy Masking:** Automatically redacts serial numbers, IMEI/MEID, bootloader tokens, CPU IDs, and MAC addresses when copying/saving logs or `getvar all` dumps.
- **In-App GitHub Update Checker:** Checks GitHub Releases and verifies downloaded setup `.exe` files against `SHA256SUMS.txt`.
