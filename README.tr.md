# ⚡ Romster Flash

<p align="center">
  <a href="README.md">🇬🇧 English</a> &nbsp;|&nbsp; <strong>🇹🇷 Türkçe</strong> &nbsp;|&nbsp; <a href="README.zh-CN.md">🇨🇳 简体中文</a>
</p>

**Xiaomi (HyperOS / MIUI / Xiaomi.eu) cihazlar için modern Windows 10/11 masaüstü ROM flaşlama stüdyosu — deneysel Qualcomm EDL ve MediaTek desteği ile.**

> **Türkçe / English / 简体中文** | Windows 10 / 11 (x64) | Sıfır dış bağımlılık (.NET 10 gömülü) | Mat Arduvaz Arayüz (Koyu & Açık Tema)

<p align="center">
  <img src="docs/screenshot-catalog.jpg" alt="Romster Flash v1.1.0 — Resmi Xiaomi / HyperOS ROM Kataloğu" width="880" />
</p>

> [!WARNING]
> **Aktif Geliştirme / Beta — Tüm Sorumluluk Kullanıcıya Aittir:**
> ROM, bootloader veya modem bölümü flaşlamak her zaman veri kaybı, şebeke kaybı veya cihazın açılmaması (brick) riski taşır. **İşlem öncesinde mutlaka verilerinizi yedekleyin.**
> - **IMEI Tamiri (Repair) Uyarısı:** Cihazınızda daha önce **IMEI tamiri** veya özel modem/EFS/NVDATA müdahalesi yapıldıysa, ROM flaşlamak, A/B slot değiştirmek (*ters slot* kayıtları dahil) veya modem flaşlamak bu bölümleri değiştirip **şebeke/IMEI kaybına** ya da **`NV Data is corrupted`** hatasına yol açabilir.
> - **EDL & MTK Deneyseldir:** Qualcomm EDL (9008) ve MediaTek (MTK) akışları **henüz gerçek cihazda test edilmemiştir** ve çoğu modern Xiaomi cihazında resmi **Xiaomi Yetkili Hesabı (Auth)** gerekir.

---

## 🚀 Hızlı Başlangıç

1. **[Releases](../../releases/latest)** sayfasından **`RomsterFlash_Setup_v1.1.5.exe`** dosyasını indirin ve `SHA256SUMS.txt` ile doğrulayın.
2. Windows kurulum sihirbazını çalıştırın *(flaş araçları `Tools/` içinde yerleşik gelir; indirilen ROM'lar ve yedekler `Belgeler\Romster Flash` klasöründe saklanır)*.
3. Telefonunuzu USB ile bağlayın (Fastboot takılırsa anakart arka USB 2.0 portunu tercih edin); gerekirse **Sürücüler** sekmesinden WinUSB sürücüsünü kurun.
4. **Başlangıç Sihirbazı** (veya **Fastboot & ROM İndir**) üzerinden cihazınıza uygun Fastboot ROM'u indirin/seçin, flaş öncesi güvenlik kontrollerini (codename, ARB, bootloader kilidi, bölge) gözden geçirip **`Clean All`** ile yüklemeyi başlatın.

---

## ✨ Neden Romster Flash?

- **🛡️ Backend & Flaş Öncesi Güvenlik Kalkanları:** Pazarlama adına değil kesin donanım codename eşleşmesine bakar; kesin **Anti-Rollback (ARB)** ihlallerini (`cihaz > ROM`) tüm modlarda engeller; codename doğrulanamıyorsa veya CN→Global çapraz bölgeyse **`Clean All & Lock`** işlemini bloke eder ve Çin (`_cn_`) ROM farklarını açıkça uyarır.
- **⚡ Resmi ROM Kataloğu & Xiaomi.eu Stüdyosu:** Son sürümler ve eski sürüm arşivinde arama, 8 bağlantılı devam ettirilebilir indirme (`Duraklat` / `Devam Et` / `İptal Et`), direkt URL kopyalama veya **IDM** / tarayıcıya gönderme, MD5 kontrolü, canlı ilerlemeli `.tgz`/`.zip` çıkarma ve diskteki İndirilmiş / Çıkarılmış / Yarım ROM'ları otomatik algılama.
- **🔧 Başlangıç Sihirbazı, Akıllı USB Teşhis & Dokunmatik Mod:** Yeni başlayanlar için kilitleme seçeneğini gizleyen 3 adımlı akış ile Uzman araçları (Tekil İmaj & A/B Kuyruğu, Resmi TWRP/OrangeFox Bulucu + ADB Sideload, Cihaz Araçları), otomatik USB/sürücü/soft-brick teşhis şeridi (sürücüsüz Fastboot/EDL/MTK, 900E, çift slot unbootable, USB döngüsü) ve pinch-zoom kilitli **Windows Dokunmatik Ekran Modu** (`Otomatik` / `Açık` / `Kapalı`).
- **📡 Modem Teşhis, Modem Onar & Şifreli Kritik Bölüm Yedeği:** Kesinlikle salt okunur Baseband/IMEI/slot/modem bölümü teşhisi, veri silmeden modem flaşlama yardımcısı ve Uzman Modu'na özel AES-256-GCM şifreli kritik bölüm yedekleme/geri yükleme *(yalnızca TWRP/OrangeFox Recovery ADB veya rootlu ADB — aynı cihaz parmak izi doğrulamalı)*.
- **🔒 Gizlilik Maskeli Loglar & Uygulama İçi Güncelleyici:** Kopyalanan/kaydedilen loglar ve `getvar all` çıktılarında seri no, IMEI/MEID, token ve MAC adreslerini otomatik maskeler; gömülü Google Platform-Tools 37.0.3 içerir; GitHub güncellemelerini `SHA256SUMS.txt` ile doğrular ve Ayarlar'da çalışan EXE için canlı SHA-256 + VirusTotal doğrulama bağlantısı sunar.

👉 Tüm modüllerin ayrıntıları için **[docs/FEATURES.md](docs/FEATURES.md)**, yarıda kalan flaş kurtarma, EDL/MTK sınırları ve hata bildirimi logları için **[docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md)** belgelerine bakın.

---

## 🖼️ Ekran Görüntüleri

<table>
  <tr>
    <td align="center" width="50%">
      <img src="docs/screenshot-wizard.jpg" alt="Başlangıç Sihirbazı (Kolay Mod)" /><br/>
      <sub><strong>Başlangıç Sihirbazı (Kolay Mod)</strong> — 3 adımda Fastboot yükleme &amp; güvenlik kontrolü</sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/screenshot-xiaomieu.jpg" alt="Xiaomi.eu ROM Kataloğu ve İndirici" /><br/>
      <sub><strong>Xiaomi.eu Stüdyosu</strong> — Canlı SourceForge kataloğu, Hibrit/Fastboot &amp; MD5</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="docs/screenshot-toolbox.jpg" alt="Hızlı Cihaz Araçları ve Değişken İnceleyici" /><br/>
      <sub><strong>Cihaz Araçları</strong> — Yeniden başlatma, A/B slot koruması, getvar &amp; teşhis</sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/screenshot-settings.jpg" alt="Ayarlar, Hafif Cam Derinliği ve Motor Durumu" /><br/>
      <sub><strong>Ayarlar &amp; Yerleşik Motor Durumu</strong> — Mat Arduvaz / Hafif Cam &amp; Güncelleyici</sub>
    </td>
  </tr>
</table>

---

## 📱 Test Edilen Cihaz Uyumluluk Tablosu

Yalnızca **gerçek cihaz üzerinde bizzat doğrulanmış** modeller ve özellikler listelenmiştir:

| Cihaz | Codename / Bölge | Test Edilen Özellikler | Notlar |
| :--- | :--- | :--- | :--- |
| **Xiaomi 17** | `pudding` (Çin) | Resmi ROM İndirme, Fastboot ROM Flaş | Gerçek cihazda doğrulandı |
| **Xiaomi 11T Pro** | `vili` | Resmi ROM İndirme, Fastboot ROM Flaş | Gerçek cihazda doğrulandı |
| **Redmi Note 17 Pro** | Çin | Modem Flaşlama (Manuel dosya seçimi) | Fastboot ROM'dan modem manuel çekilerek doğrulandı; otomatik arşiv çekme bu cihazın dosya yapısını yakalayamadı |
| **Qualcomm EDL (9008)** | — | **Gerçek cihazda test edilmedi** | Deneysel; çoğu modern Xiaomi cihazında resmi Xiaomi Yetkili Hesabı (Auth) gerekir |
| **MediaTek (MTK)** | — | **Gerçek cihazda test edilmedi** | Deneysel; birçok modern Xiaomi MTK cihazında yetkili hesap / geçerli `.auth` gerekir |

---

## ⚠️ Doğrulama, Sınırlar & SmartScreen

### SHA-256 & VirusTotal
- **[Releases](../../releases/latest)** sayfasından **`RomsterFlash_Setup_v1.1.5.exe`** dosyasını indirip **`SHA256SUMS.txt`** ile doğrulayın:
  ```powershell
  Get-FileHash .\RomsterFlash_Setup_v1.1.5.exe -Algorithm SHA256
  ```
- **VirusTotal (`2026-12-18`, 0/63 Temiz):** [Herkese açık tarama raporunu görüntüle (`c37bb347...0d797da9`)](https://www.virustotal.com/gui/file/c37bb3470018ed1ffea5b4cd7a57facb21061337c0563a1ab60419530d797da9)
- **Windows SmartScreen:** Ücretli EV Code Signing sertifikası bulunmadığından Windows ilk açılışta *"Windows bilgisayarınızı korudu"* uyarısı gösterebilir. Yukarıdaki SHA-256 özetini doğruladıktan sonra **Ek bilgi → Yine de çalıştır** seçeneğini kullanın.

### Önemli Sınırlar (Neyi Garanti Etmez?)
- **MD5:** Yalnızca indirme sırasında oluşan dosya bozulmasını tespit eder; sunucu/ayna güvenliğini kriptografik olarak garanti etmez.
- **SHA-256 (`SHA256SUMS.txt`):** Dosyanın bu sürümün özetine uyduğunu doğrular; ücretli Windows dijital imzası yerine geçmez.
- **Anti-Rollback (ARB) Koruması:** `cihaz > ROM` durumunda flaşı engeller ve okunamadığında uyarır; ancak `getvar anti` değerini yanlış bildiren özel/yamalı bootloader'lara karşı garanti vermez.
- Yarıda kalan flaş kurtarma ve hata bildirimi için gerekli loglar: **[docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md)**.

---

## 📦 Gereksinimler

- Windows 10 veya Windows 11 (64-bit)
- **Microsoft Edge WebView2 Runtime** (Windows 11 ve güncel Windows 10'da hazır yüklüdür)
- Harici `.NET` kurulumu gerekmez (`.NET 10` uygulama içinde gömülüdür)

---

## 📄 Lisans & Üçüncü Taraf Bileşenler

- **Romster Flash:** **Kapalı Kaynak — Ücretsiz Dağıtım (All Rights Reserved).** Derlenmiş Windows kurulum paketleri GitHub Releases üzerinden ücretsiz dağıtılır; kaynak kod kamuya açık lisanslı değildir.
- **Kapsam Notu:** Yalnızca meşru flaşlama, teşhis ve yedekleme işlemleri içindir. IMEI/MEID yazma/değiştirme, FRP/Mi Account kilit aşma veya yetkisiz EDL/MTK sunucu atlatma araçları **içermez**.

### Gömülü Üçüncü Taraf Bileşenler (`Tools/` & Çalışma Zamanı)
| Bileşen | Kullanım | Lisans / Kaynak |
| :--- | :--- | :--- |
| **Google Android Platform-Tools 37.0.3** (`adb`, `fastboot`, `make_f2fs`, `mke2fs`) | ADB ve Fastboot işlemleri | Apache License 2.0 (Google / AOSP) |
| **.NET 10 Runtime** (gömülü) | Uygulama çalışma zamanı | MIT License (Microsoft) |
| **Microsoft Edge WebView2 SDK** | Masaüstü arayüz motoru | Microsoft Software License |
| **Qualcomm Araçları** (`QSaharaServer.exe`, `fh_loader.exe`, `lsusb.exe`) | Deneysel EDL (9008) flaşlama | Tescilli / Proprietary (Qualcomm / Xiaomi MiFlash paketi) |
| **MediaTek SP Download Tool & DA** (`SP_download_tool.exe`) | Deneysel MTK flaşlama | Tescilli / Proprietary (MediaTek / Xiaomi MiFlash paketi) |
| **IBM Plex Sans & IBM Plex Mono** (`.woff2`) | Gömülü offline arayüz tipografisi | SIL Open Font License 1.1 (IBM) |
| **USB Sürücüleri** (Google WinUSB, Qualcomm QDLoader, Microsoft MTP/RNDIS, Nvidia) | Opsiyonel USB sürücü kurulumu | Üretici imzalı tescilli / Apache-2.0 (`NOTICE.txt` dahil) |

> *Yasal Not: Romster Flash bağımsız bir topluluk projesidir; Xiaomi Inc., Qualcomm veya MediaTek ile resmi bir bağlantısı, ortaklığı ya da sponsorluğu yoktur.*
