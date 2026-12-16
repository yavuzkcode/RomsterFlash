## ⚡ Romster Flash v1.0.10 — Hardening, Download Controls & Smart Catalog

### 🇬🇧 What's New
- **⏯️ Full Download Bar Controls (Pause / Resume / Cancel & Delete + Safety Modals):**
  - Color-coded, physically separated controls on the live progress strip: **Amber `⏸ Pause`** (safely preserves `.part` chunk state without triggering an error), **Emerald `▶ Resume`** (resumes 8x Turbo right where it left off), and **Red `✕ Cancel`** (deletes `.part` cleanly from disk).
  - Confirmation modals protect **Pause**, **Cancel & Delete**, and active **Flash Stop** against accidental clicks, plus a 1-click **`Extract Now`** button when downloads finish and a **`✕`** dismiss button.
- **📦 3-State Smart Catalog Detection (Official & Xiaomi.eu):**
  - Automatically scans `Downloads` and `ExtractedRoms` to display clear status pills directly on ROM rows: **`✓ Downloaded`**, **`✓ Extracted (Ready)`** (even if the `.tgz`/`.zip` archive was deleted after extraction), and **`⏸ Partial (%XX)`** with 1-click **Resume** and **Delete Partial** controls.
- **👋 Personalized Time-of-Day Header Greeting:**
  - Automatically greets the signed-in Windows user by first name according to time of day (*Good morning / afternoon / evening / night*) in both Turkish and English.
- **🛡️ Windows Sleep Prevention (`SetThreadExecutionState`):**
  - Prevents Windows from sleeping during active ROM downloads, `.tgz`/`.zip` extractions, Fastboot/EDL/MTK flashing, ADB Sideload, and Modem Rescue — releasing immediately when done.
- **📊 Windows Taskbar Icon Progress + Completion Sound & Alert:**
  - Live native Windows Taskbar icon progress bar (green while active, amber when paused, red on error) with gentle completion sound (toggleable in **Settings**) and background taskbar flash.
- **💾 Disk Space & Low Battery Pre-Flight Guards:**
  - Silently checks free disk space before downloading/extracting large ROMs and adds a yellow Pre-Flight battery warning only when device battery is `< 20%` (or `< 3.60V` in Fastboot).
- **🎨 UI Readability Fix:**
  - Fixed **No Signal (Modem Rescue)** and danger buttons losing contrast under **Fluent Light + Liquid Glass** across all 6 palettes.

---

### 🇹🇷 Yenilikler
- **⏯️ İndirme Çubuğuna Tam Kontrol (`Duraklat` / `Devam Et` / `İptal Et` + Onay Koruması):**
  - Yanlış tıklamayı önleyen fiziksel ayırıcılı ve renkli kontroller: **Kehribar `⏸ Duraklat`** (`.part` dosyasını koruyarak sakin beklemeye alır, hata sesi çalmaz), **Zümrüt Yeşili `▶ Devam Et`** (`8x Turbo` kaldığı bayttan sürdürür) ve **Kırmızı `✕ İptal Et`** (yarım `.part` dosyasını diskten temizler).
  - **Duraklat**, **İptal Et & Sil** ve flaşlama sırasındaki **Durdur** butonları yanlış tıklamaya karşı onay penceresiyle korunur; indirme bitince tek tık **`Klasöre Çıkar`** ve **`✕`** kapatma butonu görünür.
- **📦 3 Durumlu Akıllı Katalog Algılama (Resmi Katalog & Xiaomi.eu):**
  - `Downloads` ve `ExtractedRoms` klasörlerini tarayıp ROM satırlarında doğrudan **`✓ İndirildi`**, **`✓ Çıkarılmış (Hazır)`** *(arşiv silinmiş olsa bile!)* ve **`⏸ Yarım (%XX)`** (tek tık `▶ Devam Et` + `✕` sil) rozetlerini gösterir.
- **👋 Windows Oturumuna Özel Saatlik Karşılama:**
  - Başlık çubuğunda Windows kullanıcı adını çekerek saate göre otomatik **`Günaydın / İyi günler / İyi akşamlar / İyi geceler, Adınız`** (TR/EN) gösterir.
- **🛡️ Windows Uyku Engelleme (`SetThreadExecutionState`):**
  - ROM indirme, çıkarma ve flaşlama sırasında Windows'un uykuya geçip USB'yi kesmesini otomatik engeller.
- **📊 Windows Görev Çubuğu İkon İlerlemesi + Bitiş Sesi:**
  - Görev çubuğu simgesinde canlı yeşil/sarı/kırmızı ilerleme, arka planda ikon uyandırma ve Ayarlar'dan yönetilebilen bitiş sesi.
- **💾 Disk Alanı & Düşük Pil Ön Kontrolü (Pre-Flight):**
  - Büyük ROM indirme/çıkarma öncesi yetersiz boş disk uyarısı; pil `< %20` (veya `< 3.60V`) ise Pre-Flight'ta tek satır sarı uyarı.
- **🎨 Şebekem Gitti Buton Okunaklılık Düzeltmesi:**
  - **Açık Mod + Liquid Glass** altında kırmızı butonların zemin kaybetme sorunu giderildi.

---

### 🔐 SHA-256 Checksum & VirusTotal Verification
```text
A22BBFFC7AD7564B8B6FB5862D9BF5BCFEEF2373E10DD502C2B896DD47A6D4DB  RomsterFlash_Setup_v1.0.10.exe
```

- **🛡️ VirusTotal Report:** [![VirusTotal 0/56 Clean](https://img.shields.io/badge/VirusTotal-0%2F56%20Clean-22c55e?style=flat-square&logo=virustotal&logoColor=white)](https://www.virustotal.com/gui/file/a22bbffc7ad7564b8b6fb5862d9bf5bcfeef2373e10dd502c2b896dd47a6d4db) — [View Public Scan (`a22bbffc...47a6d4db`)](https://www.virustotal.com/gui/file/a22bbffc7ad7564b8b6fb5862d9bf5bcfeef2373e10dd502c2b896dd47a6d4db)

> **Windows SmartScreen:** Click **More info → Run anyway** (*Ek bilgi → Yine de çalıştır*) after verifying the SHA-256 checksum & VirusTotal report above.
