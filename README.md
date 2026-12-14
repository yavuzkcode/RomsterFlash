# ⚡ Romster Flash

<p align="center">
  <strong>🇬🇧 English</strong> &nbsp;|&nbsp; <a href="README.tr.md">🇹🇷 Türkçe</a>
</p>

**A modern, beginner-safe Windows 10/11 desktop ROM flashing studio for Xiaomi, Qualcomm EDL (9008), and MediaTek (MTK) devices.**

> **English & Türkçe** | Windows 10 / 11 (x64) | Self-Contained (.NET 10 bundled) | Apple Liquid Glass UI (6 Layered Atmospheres)

<p align="center">
  <img src="docs/screenshot-fastboot.jpg" alt="Romster Flash — Fastboot Pipeline & Quick Mode Switch" width="880" />
</p>

## 🖼️ Screenshots

<table>
  <tr>
    <td align="center" width="50%">
      <img src="docs/screenshot-wizard.jpg" alt="Guided Easy Mode Wizard" /><br/>
      <sub><strong>Guided Wizard (Easy Mode)</strong> — 3-step beginner-safe flashing</sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/screenshot-catalog.jpg" alt="Official ROM Catalog — Molten Amber" /><br/>
      <sub><strong>Official Xiaomi / HyperOS Catalog</strong> — Molten Amber Liquid Glass</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="docs/screenshot-fastboot.jpg" alt="Fastboot ROM & Quick Mode Switch" /><br/>
      <sub><strong>Fastboot ROM Studio</strong> — Pre-Flight Checks &amp; 1-Click Quick Mode Switch</sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/screenshot-settings.jpg" alt="Liquid Glass Atmospheres & Engine Health" /><br/>
      <sub><strong>6 Liquid Glass Atmospheres</strong> — Deep refraction palettes &amp; Engine Health</sub>
    </td>
  </tr>
</table>

> [!WARNING]
> **Beta / Experimental Release — Use at Your Own Risk:**
> Romster Flash is currently in active testing/beta stage. Flashing firmware, bootloaders, or system partitions always carries inherent risk (including data loss or bricking). **Always back up your important data before flashing.** By downloading or using this software, you accept full responsibility for any outcome — the developer cannot be held liable for bricked devices, dead SD cards, or lost data.

---

## ✨ Why Romster Flash?

Unlike legacy flash utilities that are easy to misconfigure, Romster Flash adapts to your experience level with two dedicated modes:

- **🛡️ Guided Wizard (Easy Mode — Default):**
  - Safe 3-step flashing workflow designed so beginners can install official ROMs without bricking their device.
  - Hides `Clean All & Lock` by default to prevent accidental region-lock bricks.
  - Automatically runs pre-flight checks for wrong codename, locked bootloader, and missing ROM files. **Anti-Rollback (ARB)** risk is clearly surfaced with an explicit confirmation modal, leaving the final decision to the user.
- **🔧 Expert Mode:**
  - **Fastboot ROM:** Flash official `.tgz` archives or extracted ROM folders (`Clean All`, `Save User Data`, `Clean All & Lock`, raw `.bat` compatibility mode, byte-weighted progress + live `sparse` chunk tracking for `super.img`).
  - **Single Image & Queue:** Queue individual partitions (`boot`, `init_boot`, `vendor_boot`, `recovery`, `modemfirmware`, `modem`, `vbmeta` with `--disable-verity` / `--disable-verification`) with full A/B slot control.
  - **Custom ROM & ADB Sideload:** Flash or temporarily boot (`fastboot boot`) TWRP / OrangeFox / AOSP Recovery, then sideload crDroid, LineageOS, GApps, or Magisk `.zip` packages with live progress or push directly to `/sdcard/`.
  - **Official ROM Catalog & 8x Turbo Downloader:** Auto-match your connected device codename (ADB, Recovery, or Fastboot) to browse **Latest Releases** and the **Full Historical Archive** for HyperOS & MIUI, download via **8-connection parallel resume**, verify **MD5 integrity**, and extract `.tgz` archives with live `GB / MB/s` streaming progress.
  - **Auto-Surfacing Qualcomm EDL (9008) & MediaTek (MTK):** Keeps the top bar clean during everyday Fastboot/ADB work and automatically reveals & opens the EDL or MTK workspace the instant a 9008 or VCOM/BROM device connects.
  - **Romster Backup Hub:** 100% compatible with the **Romster Mobile** Android companion app — filtered `apps.json` export/compare, Split-APK pull & batch install, and encrypted `.romster` (PBKDF2-HMAC-SHA256 + AES-256-GCM + SHA-256) archive sync & verification.
  - **USB Driver Manager:** One-click signed driver installer for Google/Xiaomi Android WinUSB and Qualcomm 9008, with automatic detection of native Windows 10/11 MTP & RNDIS drivers.
  - **6 Dimensional Liquid Glass Atmospheres:** Deep Ocean, Aurora Emerald, Cosmic Amethyst, Molten Amber, Ruby Rose, and Titanium Frost (Dark & Light themes, `Ctrl+K` Command Palette).

---

## 📦 Download & Installation

Download **`RomsterFlash_Setup_v1.0.2.exe`** from **[Releases](../../releases/latest)** and run the Windows setup wizard:

- Creates Start Menu & optional Desktop shortcuts and a clean Add/Remove Programs uninstaller.
- Stores your downloaded/extracted ROMs and backups in `Documents\Romster Flash` (preserved across upgrades and uninstalls).

### Requirements
- Windows 10 or Windows 11 (64-bit)
- **Microsoft Edge WebView2 Runtime** (pre-installed on Windows 11 and modern Windows 10)
- **No external `.NET` runtime required** (fully self-contained)

---

## ⚠️ About Windows SmartScreen

Because Romster Flash is an independent free utility without a paid EV Code Signing certificate, Windows SmartScreen may show *"Windows protected your PC"* on first launch.

- You can verify the integrity of your download against **`SHA256SUMS.txt`** on the Releases page:
  ```powershell
  Get-FileHash .\RomsterFlash_Setup_v1.0.2.exe -Algorithm SHA256
  ```
- Click **More info → Run anyway** to proceed.

---

## 🛡️ Safety & Scope Notice

- Romster Flash is strictly for **official and legitimate** ROM flashing, recovery, and backup workflows. It does **not** include IMEI/MEID modification, FRP/Mi Account bypass, or unauthorized server unlock tools.
- When flashing official Fastboot ROMs, always use **`Clean All`** unless you are certain the ROM region matches your device's original hardware region (`Clean All & Lock` on a cross-region ROM can brick the device).
