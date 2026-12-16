## ⚡ Romster Flash v1.1.0 — Matte Architectural Slate Redesign & Brand Identity

### 🇬🇧 What's New
- **🎨 Matte Architectural Slate UI Redesign (Zero-Clutter Visual System):**
  - Complete overhaul to a calm, high-contrast **Matte Architectural Slate (`#4E5361` / `#5A606F`)** palette paired with **Xiaomi Orange (`#FF6B1A`)** accents and **Muted Stone-Grey (`#D8DDE6`)** active cards/controls for crisp readability without glare.
  - Preserves the clean **horizontal top navigation bar** with a sharp `2.5px` orange active indicator, removes visual clutter (rainbow rims, ambient orbs, 6 clashing color palettes, and boilerplate kickers), and harmonizes every surface (inspector, inputs, tables, console, modals) across both **Matte Dark** and **Matte Light** themes.
  - Replaced heavy Liquid Glass palettes with an optional **Subtle Liquid Glass (Frosted Slate)** depth toggle in Settings — adding a delicate frosted surface sheen while preserving 100% of the matte color palette.
  - Cohesive matte action buttons (**No Signal / Modem Rescue**, **Pause**, **Resume**, and **Cancel & Delete**) that stay immediately recognizable without clashing against the workspace.
- **🧩 New Microchip & Lightning Brand Identity:**
  - Brand-new geometric **Microchip + Xiaomi Orange Lightning Bolt** icon across the Windows executable, Inno Setup installer, taskbar, and in-app **`ROMSTER FLASH`** header mark.
- **🧭 Smarter Sub-Tab Order (`Fastboot & ROM Download`):**
  - Placed **Official ROM Download (Catalog)** first and **Flash Fastboot ROM** second to match the natural *Download → Flash* workflow.
- **🐛 Download Progress & Cancel/Delete Reliability Fixes:**
  - Fixed the live download progress bar not displaying automatically when starting downloads from the default **Official ROM Catalog** sub-tab.
  - Fixed an async race condition when clicking **Cancel & Delete** on a running or paused 8x Turbo download — Romster Flash now waits deterministically for all chunk handles to close before removing `.part` and `.part.chunks`, preventing stale *"Paused"* states in both the bar and ROM catalog.

---

### 🇹🇷 Yenilikler
- **🎨 Mat Arduvaz (Matte Architectural Slate) Arayüz Yenilemesi:**
  - Göz yoran efektler, gökkuşağı kenarlıklar ve gereksiz etiketler kaldırılarak sakin, yüksek kontrastlı **Mat Arduvaz Gri (`#4E5361` / `#5A606F`)**, **Xiaomi Turuncusu (`#FF6B1A`)** vurgular ve parlama yapmayan **Kırık Taş Grisi (`#D8DDE6`)** aktif kart tonlarına geçildi.
  - Alışılan **yatay üst sekme çubuğu** (`2.5px` net turuncu aktif çizgi) korundu; gökkuşağı efektleri ve temayı bozan 6 renkli palet kaldırıldı, konsol/giriş/tablo/pencere zeminleri tamamen mat griyle bütünleştirildi (Açık ve Koyu tema uyumlu).
  - Ayarlar'a **Hafif Liquid Glass derinliği (Frosted Slate)** aç/kapa seçeneği eklendi: standart Mat Arduvaz renk dilini hiç bozmadan çok hafif cam derinliği ve ince kenar ışığı verir.
  - **Şebekem Gitti (Modem Onar)** ile indirme çubuğundaki **Duraklat / Devam Et / İptal Et** butonları mat ve tutarlı renk diline uyarlandı.
- **🧩 Yeni Çip & Turuncu Şimşek Marka Kimliği:**
  - Uygulama ikonu, Windows kurulum sihirbazı, görev çubuğu ve sol üst **`ROMSTER FLASH`** başlığı yeni geometrik mikroçip + şimşek logosuyla yenilendi.
- **🧭 Mantıklı Alt Sekme Sıralaması (`Fastboot & ROM İndir`):**
  - Doğal *Önce İndir → Sonra Flaşla* akışına uygun olarak **Resmi ROM İndir (Katalog)** ilk sekmeye, **Fastboot ROM Flaşla** ikinci sekmeye alındı.
- **🐛 İndirme Çubuğu & Yarım İndirme İptal Düzeltmeleri:**
  - Varsayılan **Resmi ROM İndir** sekmesinde indirme başlatıldığında canlı ilerleme çubuğunun görünmemesi sorunu giderildi.
  - **İptal Et & Sil** sonrası 8 parçalı indirme iş parçacıklarının `.part` / `.part.chunks` dosyalarını kilitleyip listede ve çubukta takılı kalmasına yol açan eşzamanlılık hatası kesin olarak çözüldü.

---

### 🔐 SHA-256 Checksum & VirusTotal Verification
```text
667917E2A45C35EAFBF3CB71407274C62C7633E726D3C418A4E43960767129D0  RomsterFlash_Setup_v1.1.0.exe
```

- **🛡️ VirusTotal Report:** [![VirusTotal 0/63 Clean](https://img.shields.io/badge/VirusTotal-0%2F63%20Clean-22c55e?style=flat-square&logo=virustotal&logoColor=white)](https://www.virustotal.com/gui/file/667917e2a45c35eafbf3cb71407274c62c7633e726d3c418a4e43960767129d0) — [View Public Scan (`667917e2...767129d0`)](https://www.virustotal.com/gui/file/667917e2a45c35eafbf3cb71407274c62c7633e726d3c418a4e43960767129d0)

> **Windows SmartScreen:** Click **More info → Run anyway** (*Ek bilgi → Yine de çalıştır*) after verifying the SHA-256 checksum & VirusTotal report above.
