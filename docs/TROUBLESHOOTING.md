# Troubleshooting, Safety Limits & Recovery / Sorun Giderme ve Sınırlar

## 1. Interrupted or Failed Flash / Yarıda Kalan Flaş

If a Fastboot ROM flash stops mid-way (USB disconnect, cable bump, PC error):

1. **Do NOT panic and do NOT lock the bootloader.**
2. Try holding **Volume Down + Power** for 10–15 seconds to re-enter **Fastboot mode**.
3. Switch to a **rear motherboard USB 2.0 port** and an original/high-quality USB data cable (avoid front-panel hubs and USB 3.x docks if Fastboot stalls with `no link` / `Write to device failed`).
4. In Romster Flash, refresh devices (`F5`), re-select your verified extracted Fastboot ROM, choose **`Clean All`** (never `Clean All & Lock`), and flash again.
5. If the device shows only a black screen and appears in Windows Device Manager as **Qualcomm HS-USB QDLoader 9008** or **MediaTek PreLoader**, the device is in hard-brick/EDL/BROM state and typically requires an authorized service center or Xiaomi Authorized Account.

---

## 2. Qualcomm EDL (9008) & MediaTek (MTK) Limits / Yetki Sınırları

- **Experimental Status:** Neither EDL nor MTK flashing has been tested on physical hardware yet.
- **Xiaomi Authorized Account Required:** Almost all modern Xiaomi Qualcomm (EDL 9008) and MediaTek (BROM/PreLoader) devices enforce server-side authentication (`NAK` / `authentication required` / `DA auth failed`). Romster Flash **does not** include auth bypasses, patched loaders, or unofficial server tools.
- **MTK `Format All + Download` Danger:** Formatting all partitions on MediaTek devices can permanently wipe `NVRAM` / `NVDATA` (IMEI, Wi-Fi/BT calibration). Avoid `Format All + Download` unless you have a verified backup.

---

## 3. IMEI Repair & Modem Risks / IMEI Tamiri ve Şebeke Riskleri

- On devices that previously underwent **IMEI repair** or custom modem/EFS/NVDATA modifications, flashing an official Fastboot ROM, changing A/B slots (*opposite-slot / ters slot* setups), or flashing modem partitions can overwrite patched partitions and cause **No Signal**, **lost IMEI**, or **`NV Data is corrupted`**.
- Romster Flash **never writes or repairs IMEI** — it only offers read-only diagnostics, optional `Preserve China Modem` (skip modem), and Expert-mode encrypted partition backups (TWRP/OrangeFox or rooted ADB only).

---

## 4. What Security Features Do NOT Guarantee / Neyi Garanti Etmez?

| Feature | What It Checks / Does | What It Does **NOT** Guarantee |
| :--- | :--- | :--- |
| **MD5 Verification** | Detects corrupted or incomplete ROM archive downloads against the catalog hash. | Does **not** provide cryptographic proof against a compromised mirror or tampered catalog entry. |
| **SHA-256 (`SHA256SUMS.txt`)** | Verifies your downloaded installer matches the GitHub Release checksum. | Does **not** replace a paid Windows EV Code Signing certificate (SmartScreen may still warn). |
| **Anti-Rollback (ARB) Guard** | Blocks flashing when `device anti > ROM anti` and warns when ARB cannot be read. | Cannot protect against custom/modified bootloaders that report inaccurate `getvar anti` values or hardware-level anti-rollback fuses not exposed to `fastboot`. |

---

## 5. Logs Required When Reporting an Issue / Hata Bildirirken Gerekli Loglar

When opening an issue or requesting help, please attach:

1. **Masked Live Log:** Click **Save** (*Kaydet*) or **Copy** (*Kopyala*) in the bottom Console drawer — Romster Flash automatically masks serial numbers, IMEI/MEID, bootloader tokens, and MAC addresses before export. *(Raw session logs are also stored locally in `%LOCALAPPDATA%\RomsterFlash\Logs` — do not upload raw unmasked files publicly.)*
2. **Device details:** Exact hardware codename (`getvar product`), hardware region (`hwc`), OS version (e.g., HyperOS 3/4), and connection mode (`Fastboot` / `ADB` / `Recovery`).
3. **ROM filename & selected script:** Exact `.tgz`/`.zip` filename and whether `Clean All`, `Save User Data`, or `Preserve China Modem` was used.
4. **Masked `getvar all` output** (optional for Fastboot issues): Use **Toolbox → Copy All** (*Tümünü Kopyala*), which automatically redacts sensitive IDs.
