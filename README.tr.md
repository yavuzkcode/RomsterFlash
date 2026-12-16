# ⚡ Romster Flash

<p align="center">
  <a href="README.md">🇬🇧 English</a> &nbsp;|&nbsp; <strong>🇹🇷 Türkçe</strong>
</p>

**Xiaomi, Qualcomm EDL (9008) ve MediaTek (MTK) cihazlar için modern, güvenli ve Türkçe/İngilizce Windows 10/11 masaüstü ROM flaşlama stüdyosu.**

> **Türkçe & English** | Windows 10 / 11 (x64) | Sıfır dış bağımlılık (.NET 10 gömülü) | Mat Arduvaz Arayüz (Koyu & Açık Tema)

<p align="center">
  <img src="docs/screenshot-catalog.jpg" alt="Romster Flash v1.1.0 — Resmi Xiaomi / HyperOS ROM Kataloğu" width="880" />
</p>

## 🖼️ Ekran Görüntüleri

<table>
  <tr>
    <td align="center" width="50%">
      <img src="docs/screenshot-wizard.jpg" alt="Başlangıç Sihirbazı (Kolay Mod)" /><br/>
      <sub><strong>Başlangıç Sihirbazı (Kolay Mod)</strong> — 3 adımda güvenli ROM yükleme &amp; Modem Onar</sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/screenshot-xiaomieu.jpg" alt="Xiaomi.eu ROM Kataloğu ve İndirici" /><br/>
      <sub><strong>Xiaomi.eu Stüdyosu</strong> — Canlı SourceForge kataloğu, Hibrit/Fastboot &amp; MD5</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="docs/screenshot-toolbox.jpg" alt="Hızlı Cihaz Araçları ve Fastboot Değişkenleri" /><br/>
      <sub><strong>Cihaz Araçları</strong> — Tek tık Yeniden Başlatma, A/B Slot &amp; Fastboot getvar</sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/screenshot-settings.jpg" alt="Ayarlar, Hafif Cam Derinliği ve Motor Durumu" /><br/>
      <sub><strong>Ayarlar &amp; Motor Durumu</strong> — Mat Arduvaz / Hafif Cam Derinliği &amp; Güncelleyici</sub>
    </td>
  </tr>
</table>

> [!WARNING]
> **Deneme (Beta) Sürümü — Tüm Sorumluluk Kullanıcıya Aittir:**
> Romster Flash şu anda aktif geliştirme ve test (beta) aşamasındadır. ROM, bootloader veya sistem bölümü flaşlamak doğası gereği her zaman risk taşır (veri kaybı veya cihazın açılmaması / brick dahil). **İşlem öncesinde mutlaka önemli verilerinizi yedekleyin.** Bu yazılımı indirerek ve kullanarak doğabilecek tüm sonuçların sorumluluğunu kabul etmiş olursunuz; geliştirici olası cihaz arızaları veya veri kayıplarından sorumlu tutulamaz.

---

## ✨ Neden Romster Flash?

Standart karmaşık flaş araçlarının aksine Romster Flash deneyiminize göre iki çalışma modu sunar:

- **🛡️ Başlangıç Sihirbazı (Kolay Mod — Varsayılan):**
  - Teknik bilgisi olmayan kullanıcılar için 3 basit adımda güvenli ROM yükleme akışı.
  - Yanlışlıkla bootloader kilitleyerek cihazı brick etme riskini önlemek için `Clean All & Lock` gizlenir.
  - Yanlış codename, kilitli bootloader ve eksik dosya kontrolleri otomatik yapılır; **Anti-Rollback (ARB)** riski net uyarıyla gösterilip karar kullanıcıya bırakılır.
- **🔧 Uzman Modu:**
  - **Fastboot ROM & Şebeke / Modem Onarımı:** Resmi `.tgz` ve çıkarılmış ROM klasörü flaşlama (`Clean All`, `Save User Data`, `Clean All & Lock`, ham `.bat` uyumlu mod, **Çin (`CN`) donanım algılama** + belirgin bölge uyarı bandı & **Çin Modemini Koru** seçeneği, ayrıca **Şebekem Gitti (Modem Onar)** akıllı akış çekici ile veri silmeden orijinal donanım modemini geri yükleme).
  - **Tekil İmaj & Kuyruk:** `boot`, `init_boot`, `vendor_boot`, `recovery`, `modemfirmware`, `modem`, `vbmeta` (`--disable-verity` / `--disable-verification`) gibi tekil bölümleri A/B slot seçimiyle kuyruk halinde flaşlama.
  - **Özel Xiaomi.eu Stüdyosu (MIUI 10–14 & HyperOS 1–3):** Canlı SourceForge kataloğu, otomatik codename eşleme (`vili` ↔ `XM11TPro`, `alioth` ↔ `HMK40_POCOF3` vb.), 8x Turbo indirme + resmi MD5 doğrulama, hızlı `.zip` çıkarıcı, çoklu-codename kontrolü (`marble, marblein` / `tapas, topaz`), parçalı `super.img.0..12` desteği ve yerleşik görsel kurulum rehberi (`Fastboot` / `Hibrit` / `TWRP`).
  - **Rootsuz ADB & FCM Stüdyosu (Uygulama Dondurucu / Susturucu + Çin ROM Bildirim Onarımı):** 24 kritik paketi kilitleyen Bootloop Koruma Kalkanıyla reklam/Çin uygulamalarını güvenle dondurun (`pm disable-user`) veya arka planını susturun (`pm suspend` + `AppOps` — tek tıkla geri alınabilir, Android 17 / HyperOS 4 uyumlu) ve Çin ROM'daki geç bildirimleri rootsuz **FCM Onarımı** (Doze beyaz liste + AppOps + `ACTIVE` bucket + telefonda Otomatik Başlatma kısayolu) ile düzeltin.
  - **Custom ROM, Otomatik Resmi TWRP / OrangeFox Bulucu & Sideload:** Bağlı cihaz için resmi **OrangeFox** (`.zip` içinden otomatik `recovery.img` çıkarma & MD5 doğrulama) veya **TWRP** sürümlerini tek tıkla bulup indirme, güvenli geçici başlatma (`fastboot boot`) veya kurma, ardından canlı yüzdeli **ADB Sideload** veya `/sdcard/` gönderimi.
  - **Resmi ROM İndirici (8x Turbo):** Bağlı cihazın codename'ine göre (ADB, Recovery veya Fastboot) resmi HyperOS & MIUI **Son Sürümler** ve **Tüm Eski Sürümler Arşivi** taraması, 8 bağlantılı paralel devam ettirilebilir indirme, otomatik **MD5 bütünlük doğrulaması** ve canlı `GB / MB/s` arşiv çıkarma.
  - **Otomatik Donanım Algılamalı Qualcomm EDL (9008) & MediaTek (MTK):** Normal kullanımda üst menüyü kalabalıklaştırmaz; EDL 9008 veya MTK VCOM/BROM cihazı bağlandığında sekme otomatik ortaya çıkıp açılır.
  - **Romster Yedek:** Android **Romster Mobil** uygulamasıyla %100 uyumlu `apps.json` uygulama listesi, Split-APK yedekleme/geri yükleme ve şifreli `.romster` (PBKDF2-HMAC-SHA256 + AES-256-GCM + SHA-256) arşiv eşitleme & doğrulama.
  - **USB Sürücü Yöneticisi & Güncel Motor + Otomatik Güncelleme Kontrolü:** Google/Xiaomi Android WinUSB ve Qualcomm 9008 sürücülerini tek tıkla kurma (Windows 10/11 dahili MTP/RNDIS algılamalı), gömülü güncel **Google Platform-Tools 37.0.3 (`adb 1.0.41` & `fastboot`)** ve **uygulama içi GitHub Güncelleme Denetleyici** (otomatik SHA-256 doğrulamalı).
  - **Mat Arduvaz Arayüz & Opsiyonel Hafif Cam Derinliği:** Göz yormayan Mat Arduvaz Koyu & Açık temalar, kırık taş grisi aktif kartlar, Xiaomi turuncusu vurgular, tema renklerini koruyan aç/kapa **Hafif Liquid Glass (Frosted Slate)** derinliği, uyumlu mat güvenlik kontrolleri, Windows görev çubuğu ilerleme çubuğu + uyku engelleme ve `Ctrl+K` Komut Paleti.

---

## 📦 İndirme & Kurulum

**[Releases](../../releases/latest)** sayfasından **`RomsterFlash_Setup_v1.1.0.exe`** dosyasını indirip kurulum sihirbazını çalıştırın:

- Başlat Menüsü + isteğe bağlı Masaüstü kısayolu ve Windows *Program Ekle/Kaldır* desteği oluşturur.
- İndirdiğiniz/çıkardığınız ROM'lar ve yedekler `Belgeler\Romster Flash` klasöründe saklanır (güncelleme veya kaldırmada silinmez).

### Gereksinimler
- Windows 10 veya Windows 11 (64-bit)
- **Microsoft Edge WebView2 Runtime** (Windows 11'de ve güncel Windows 10'da zaten yüklüdür)
- Harici `.NET` kurulumu **gerekmez** (uygulama içinde gömülüdür).

---

## ⚠️ Windows SmartScreen Uyarısı Hakkında

Bağımsız geliştirilen ve ücretli dijital imza (EV Code Signing) sertifikası bulunmayan tüm Windows uygulamalarında olduğu gibi, kurulum dosyasını ilk kez açtığınızda Windows SmartScreen *"Windows bilgisayarınızı korudu"* uyarısı gösterebilir.

- İndirdiğiniz dosyanın orijinalliğini Releases sayfasındaki **`SHA256SUMS.txt`** ve herkese açık **[VirusTotal tarama raporu (0/63 Temiz)](https://www.virustotal.com/gui/file/667917e2a45c35eafbf3cb71407274c62c7633e726d3c418a4e43960767129d0)** ile doğrulayabilirsiniz:
  ```powershell
  Get-FileHash .\RomsterFlash_Setup_v1.1.0.exe -Algorithm SHA256
  ```
- Devam etmek için uyarı penceresinde **Ek bilgi → Yine de çalıştır** seçeneğini kullanın.

---

## 🛡️ Güvenlik & Sorumluluk Notu

- Romster Flash **yalnızca resmi ve meşru** ROM flaşlama, yedekleme ve kurtarma işlemleri içindir. IMEI/MEID değiştirme, FRP/Mi Account kilit aşma veya yetkisiz sunucu atlatma araçları **içermez**.
- Resmi Fastboot ROM flaşlarken cihazınızın orijinal bölge uyumluluğundan emin değilseniz daima **`Clean All`** (kilidi açık bırak) seçeneğini kullanın; **`Clean All & Lock`** yalnızca cihazın kendi orijinal bölge ROM'unda kullanılmalıdır.
