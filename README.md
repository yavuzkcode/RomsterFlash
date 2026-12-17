# ⚡ Romster Flash

<p align="center">
  <strong>🇬🇧 English</strong> &nbsp;|&nbsp; <a href="README.tr.md">🇹🇷 Türkçe</a> &nbsp;|&nbsp; <a href="README.zh-CN.md">🇨🇳 简体中文</a>
</p>

**A modern Windows 10/11 desktop ROM flashing studio for Xiaomi (HyperOS / MIUI / Xiaomi.eu), with experimental Qualcomm EDL & MediaTek support.**

> **English / Türkçe / 简体中文** | Windows 10 / 11 (x64) | Self-Contained (.NET 10 bundled) | Matte Architectural Slate UI (Dark & Light)

<p align="center">
  <img src="docs/screenshot-catalog.jpg" alt="Romster Flash v1.1.0 — Official Xiaomi / HyperOS ROM Catalog" width="880" />
</p>

> [!WARNING]
> **Active Development / Beta — Use at Your Own Risk:**
> Flashing firmware, bootloaders, or modem partitions always carries risk of data loss, signal loss, or bricking. **Always back up your data first.**
> - **IMEI Repair Notice:** On devices that previously underwent **IMEI repair** or custom modem/EFS/NVDATA modifications, flashing a ROM, changing A/B slots, or flashing modem partitions can overwrite patched partitions and cause **signal/IMEI loss** or **`NV Data is corrupted`**.
> - **EDL & MTK Are Experimental:** Qualcomm EDL (9008) and MediaTek (MTK) flashing have **not yet been tested on physical hardware** and most modern Xiaomi devices require an official **Xiaomi Authorized Account**.

---

## 🚀 Quick Start

1. Download **`RomsterFlash_Setup_v1.1.5.exe`** from **[Releases](../../releases/latest)** and verify its SHA-256 checksum.
2. Run the Windows installer (bundled flashing tools live in `Tools/`; downloaded ROMs & backups stay in `Documents\Romster Flash`).
3. Connect your Xiaomi device via USB (use a rear USB 2.0 port if Fastboot stalls) and install missing WinUSB drivers from the **Drivers** tab if needed.
4. In **Guided Wizard** (or **Fastboot & ROM Downloads**), download or select a matching Fastboot ROM, review the Pre-Flight safety checks (codename, ARB, bootloader status, region), and start flashing with **`Clean All`** (keep bootloader unlocked unless region-matched).

---

## ✨ Why Romster Flash?

- **🛡️ Backend & Pre-Flight Safety Guards:** Enforces exact hardware codename verification (never marketing name), hard-blocks definite **Anti-Rollback (ARB)** violations (`device > ROM`) in all modes, blocks **`Clean All & Lock`** on mismatched/unverified codenames or CN-to-Global cross-region installs, and flags China (`_cn_`) ROM differences before flashing.
- **⚡ Official ROM Catalog & Xiaomi.eu Studio:** Browse Latest Releases and Historical Archives, download with 8-connection resumable transfer (`Pause` / `Resume` / `Cancel`), copy direct URLs or send to **IDM** / browser, verify MD5, extract `.tgz`/`.zip` archives with live progress, and detect local Downloaded / Extracted / Partial ROMs automatically.
- **🔧 Guided Wizard, Smart USB Diagnostics & Touch UI:** Beginner-friendly 3-step Fastboot flow alongside Expert tools (Single Image & A/B Queue, Official TWRP/OrangeFox Auto-Finder + ADB Sideload, Device Toolbox), automatic USB/driver/soft-brick diagnostic banner (driverless Fastboot/EDL/MTK, 900E, unbootable A/B slots, USB bootloop), and **Windows Touch-Screen Mode** (`Auto` / `On` / `Off`) with pinch-zoom lock.
- **📡 Modem Diagnostics, Modem Rescue & Encrypted Critical Backups:** Strictly read-only Baseband/IMEI/slot/modem partition diagnostics, targeted Modem Rescue without wiping user data, and Expert-mode AES-256-GCM encrypted critical partition backup/restore (TWRP/OrangeFox Recovery ADB or rooted ADB only, same-device fingerprint verified).
- **🔒 Privacy-First Logs & In-App Updater:** Automatically masks serial numbers, IMEI/MEID, tokens, and MAC addresses when copying or exporting logs / `getvar all`, includes bundled Google Platform-Tools 37.0.3, verifies GitHub app updates via `SHA256SUMS.txt`, and displays live executable SHA-256 + VirusTotal lookup in Settings.

👉 For full module documentation, see **[docs/FEATURES.md](docs/FEATURES.md)**. For recovery steps, EDL/MTK limits, and log reporting, see **[docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md)**.

---

## 🖼️ Screenshots

<table>
  <tr>
    <td align="center" width="50%">
      <img src="docs/screenshot-wizard.jpg" alt="Guided Easy Mode Wizard" /><br/>
      <sub><strong>Guided Wizard (Easy Mode)</strong> — 3-step Fastboot flashing &amp; Pre-Flight checks</sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/screenshot-xiaomieu.jpg" alt="Xiaomi.eu ROM Catalog &amp; Downloader" /><br/>
      <sub><strong>Xiaomi.eu Studio</strong> — Live SourceForge catalog, Hybrid/Fastboot badges &amp; MD5</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="docs/screenshot-toolbox.jpg" alt="Quick Device Toolbox &amp; Variable Inspector" /><br/>
      <sub><strong>Device Toolbox</strong> — Reboot modes, A/B slot guards, getvar &amp; diagnostics</sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/screenshot-settings.jpg" alt="Settings, Subtle Frosted Glass &amp; Engine Health" /><br/>
      <sub><strong>Settings &amp; Bundled Engine Health</strong> — Matte Slate / Subtle Frosted Glass &amp; Updater</sub>
    </td>
  </tr>
</table>

---

## 📱 Tested Device Compatibility

Only devices and features **personally verified on physical hardware** are marked as tested:

| Device | Codename / Region | Tested Features | Notes |
| :--- | :--- | :--- | :--- |
| **Xiaomi 17** | `pudding` (China) | Official ROM Download, Fastboot ROM Flash | Verified on physical device |
| **Xiaomi 11T Pro** | `vili` | Official ROM Download, Fastboot ROM Flash | Verified on physical device |
| **Redmi Note 17 Pro** | China | Modem Flash (Manual selection) | Worked after manually extracting/selecting the modem image from Fastboot ROM; automatic extraction did not match its ROM layout |
| **Qualcomm EDL (9008)** | — | **Not tested on physical hardware** | Experimental; most modern Xiaomi devices require an official Xiaomi Authorized Account |
| **MediaTek (MTK)** | — | **Not tested on physical hardware** | Experimental; many modern Xiaomi MTK devices require an authorized account / valid `.auth` |

---

## ⚠️ Verification, Limitations & SmartScreen

### Checksum & VirusTotal
- Download **`RomsterFlash_Setup_v1.1.5.exe`** from **[Releases](../../releases/latest)** and verify against **`SHA256SUMS.txt`**:
  ```powershell
  Get-FileHash .\RomsterFlash_Setup_v1.1.5.exe -Algorithm SHA256
  ```
- **VirusTotal (`2026-12-18`, 0/63 Clean):** [View public scan report (`c37bb347...0d797da9`)](https://www.virustotal.com/gui/file/c37bb3470018ed1ffea5b4cd7a57facb21061337c0563a1ab60419530d797da9)
- **Windows SmartScreen:** Because Romster Flash is an independent free utility without a paid EV Code Signing certificate, Windows may show *"Windows protected your PC"*. After verifying the SHA-256 hash above, click **More info → Run anyway**.

### Important Limitations (What Is NOT Guaranteed)
- **MD5:** Checks for corrupted downloads only — does not cryptographically authenticate a mirror.
- **SHA-256 (`SHA256SUMS.txt`):** Confirms the binary matches this release's checksum — does not replace Windows EV code signing.
- **Anti-Rollback (ARB) Guard:** Blocks flashing when `device anti > ROM anti` and warns when ARB cannot be read, but cannot override modified bootloaders reporting inaccurate `getvar anti` values.
- See **[docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md)** for interrupted flash recovery and required log details.

---

## 📦 Requirements

- Windows 10 or Windows 11 (64-bit)
- **Microsoft Edge WebView2 Runtime** (pre-installed on Windows 11 and updated Windows 10)
- No external `.NET` installation required (self-contained `.NET 10`)

---

## 📄 License & Third-Party Components

- **Romster Flash:** **Closed-Source Freeware — All Rights Reserved.** Compiled Windows installers are distributed free of charge via GitHub Releases; source code is not publicly licensed for redistribution or modification.
- **Scope Notice:** Strictly for legitimate flashing, diagnostics, and backup workflows. Does **not** include IMEI/MEID writing, FRP/Mi Account bypass, or unauthorized EDL/MTK auth bypasses.

### Bundled Third-Party Components (`Tools/` & Runtime)
| Component | Usage | License / Origin |
| :--- | :--- | :--- |
| **Google Android Platform-Tools 37.0.3** (`adb`, `fastboot`, `make_f2fs`, `mke2fs`) | ADB & Fastboot operations | Apache License 2.0 (Google / AOSP) |
| **.NET 10 Runtime** (self-contained) | Application runtime | MIT License (Microsoft) |
| **Microsoft Edge WebView2 SDK** | Embedded desktop UI host | Microsoft Software License |
| **Qualcomm Tools** (`QSaharaServer.exe`, `fh_loader.exe`, `lsusb.exe`) | Experimental EDL (9008) flashing | Proprietary (Qualcomm / Xiaomi MiFlash distribution) |
| **MediaTek SP Download Tool & DA files** (`SP_download_tool.exe`) | Experimental MTK flashing | Proprietary (MediaTek / Xiaomi MiFlash distribution) |
| **IBM Plex Sans & IBM Plex Mono** (`.woff2`) | Bundled offline UI typography | SIL Open Font License 1.1 (IBM) |
| **USB Drivers** (Google WinUSB, Qualcomm QDLoader, Microsoft MTP/RNDIS, Nvidia) | Optional USB driver installation | Vendor-signed proprietary / Apache-2.0 (`NOTICE.txt` included) |

> *Disclaimer: Romster Flash is an independent community project and is not affiliated with, endorsed by, or sponsored by Xiaomi Inc., Qualcomm, or MediaTek.*
