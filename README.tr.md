# ⚡ Romster Flash

<p align="center">
  <a href="README.md">🇬🇧 English</a> &nbsp;|&nbsp; <strong>🇹🇷 Türkçe</strong>
</p>

**Xiaomi, Qualcomm EDL (9008) ve MediaTek (MTK) cihazlar için modern, güvenli ve Türkçe/İngilizce Windows 10/11 masaüstü ROM flaşlama stüdyosu.**

> **Türkçe & English** | Windows 10 / 11 (x64) | Sıfır dış bağımlılık (.NET 10 gömülü) | Apple Liquid Glass (6 Derinlikli Atmosfer)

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
  - **Fastboot ROM:** Resmi `.tgz` ve çıkarılmış ROM klasörü flaşlama (`Clean All`, `Save User Data`, `Clean All & Lock`, ham `.bat` uyumlu mod, dosya boyutu ağırlıklı + canlı `sparse` parça ilerlemesi).
  - **Tekil İmaj & Kuyruk:** `boot`, `init_boot`, `vendor_boot`, `recovery`, `modemfirmware`, `modem`, `vbmeta` (`--disable-verity` / `--disable-verification`) gibi tekil bölümleri A/B slot seçimiyle kuyruk halinde flaşlama.
  - **Custom ROM & Sideload:** TWRP / OrangeFox / AOSP Recovery kurma veya geçici başlatma (`fastboot boot`), ardından crDroid / LineageOS / GApps / Magisk `.zip` paketlerini canlı yüzdeli **ADB Sideload** veya `/sdcard/` gönderimiyle yükleme.
  - **Resmi ROM İndirici (8x Turbo):** Bağlı cihazın codename'ine göre (ADB, Recovery veya Fastboot) resmi HyperOS & MIUI **Son Sürümler** ve **Tüm Eski Sürümler Arşivi** taraması, 8 bağlantılı paralel devam ettirilebilir indirme, otomatik **MD5 bütünlük doğrulaması** ve canlı `GB / MB/s` arşiv çıkarma.
  - **Otomatik Donanım Algılamalı Qualcomm EDL (9008) & MediaTek (MTK):** Normal kullanımda üst menüyü kalabalıklaştırmaz; EDL 9008 veya MTK VCOM/BROM cihazı bağlandığında sekme otomatik ortaya çıkıp açılır.
  - **Romster Yedek:** Android **Romster Mobil** uygulamasıyla %100 uyumlu `apps.json` uygulama listesi, Split-APK yedekleme/geri yükleme ve şifreli `.romster` (PBKDF2-HMAC-SHA256 + AES-256-GCM + SHA-256) arşiv eşitleme & doğrulama.
  - **USB Sürücü Yöneticisi:** Google/Xiaomi Android WinUSB ve Qualcomm 9008 sürücülerini tek tıkla kurma (Windows 10/11 dahili MTP/RNDIS algılamalı).
  - **6 Derinlikli Liquid Glass Atmosferi:** Derin Okyanus, Kuzey Işıkları, Kozmik Ametist, Volkanik Kehribar, Yakut & Gül, Titanyum Kristal (Koyu & Açık tema, `Ctrl+K` Komut Paleti).

---

## 📦 İndirme & Kurulum

**[Releases](../../releases/latest)** sayfasından **`RomsterFlash_Setup_v1.0.1.exe`** dosyasını indirip kurulum sihirbazını çalıştırın:

- Başlat Menüsü + isteğe bağlı Masaüstü kısayolu ve Windows *Program Ekle/Kaldır* desteği oluşturur.
- İndirdiğiniz/çıkardığınız ROM'lar ve yedekler `Belgeler\Romster Flash` klasöründe saklanır (güncelleme veya kaldırmada silinmez).

### Gereksinimler
- Windows 10 veya Windows 11 (64-bit)
- **Microsoft Edge WebView2 Runtime** (Windows 11'de ve güncel Windows 10'da zaten yüklüdür)
- Harici `.NET` kurulumu **gerekmez** (uygulama içinde gömülüdür).

---

## ⚠️ Windows SmartScreen Uyarısı Hakkında

Bağımsız geliştirilen ve ücretli dijital imza (EV Code Signing) sertifikası bulunmayan tüm Windows uygulamalarında olduğu gibi, kurulum dosyasını ilk kez açtığınızda Windows SmartScreen *"Windows bilgisayarınızı korudu"* uyarısı gösterebilir.

- İndirdiğiniz dosyanın orijinalliğini Releases sayfasındaki **`SHA256SUMS.txt`** dosyasıyla doğrulayabilirsiniz:
  ```powershell
  Get-FileHash .\RomsterFlash_Setup_v1.0.1.exe -Algorithm SHA256
  ```
- Devam etmek için uyarı penceresinde **Ek bilgi → Yine de çalıştır** seçeneğini kullanın.

---

## 🛡️ Güvenlik & Sorumluluk Notu

- Romster Flash **yalnızca resmi ve meşru** ROM flaşlama, yedekleme ve kurtarma işlemleri içindir. IMEI/MEID değiştirme, FRP/Mi Account kilit aşma veya yetkisiz sunucu atlatma araçları **içermez**.
- Resmi Fastboot ROM flaşlarken cihazınızın orijinal bölge uyumluluğundan emin değilseniz daima **`Clean All`** (kilidi açık bırak) seçeneğini kullanın; **`Clean All & Lock`** yalnızca cihazın kendi orijinal bölge ROM'unda kullanılmalıdır.
