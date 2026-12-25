# Tray Hardware Monitor

<p align="center">
  <img src="https://img.shields.io/badge/.NET-8.0_Desktop-512BD4?style=for-the-badge&logo=dotnet&logoColor=white" alt=".NET 8" />
  <img src="https://img.shields.io/badge/Platform-Windows_11_%7C_10-0078D6?style=for-the-badge&logo=windows&logoColor=white" alt="Windows" />
  <img src="https://img.shields.io/badge/Version-2.2.0-0078D4?style=for-the-badge" alt="Version 2.2.0" />
  <img src="https://img.shields.io/badge/CPU_Idle-~0.07%25-success?style=for-the-badge" alt="CPU Footprint" />
  <img src="https://img.shields.io/badge/Private_RAM-~66_MB-success?style=for-the-badge" alt="RAM Footprint" />
  <img src="https://img.shields.io/badge/Privacy-100%25_Local-success?style=for-the-badge" alt="100% Local" />
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="License" />
</p>

<p align="center">
  <a href="https://github.com/fth2745/TrayHardwareMonitor/releases/latest">
    <img src="https://img.shields.io/badge/%E2%AC%87%EF%B8%8F_Son_S%C3%BCr%C3%BCm%C3%BC_%C4%B0ndir-v2.2.0_(win--x64)-0078D4?style=for-the-badge&logo=windows&logoColor=white" alt="Download v2.2.0" />
  </a>
</p>

<p align="center">
  <b>Bilgisayarınızı izlemek için bilgisayarınızı yormanız gerekmiyor.</b><br/>
  Windows 11 için tasarlanmış, boşta <b>%0,07 CPU</b> ve <b>66 MB RAM</b> tüketen sistem tepsisi donanım izleyicisi ve yerel ağ telemetri paneli.
</p>

---

## Neden Var?

Oyun oynarken veya render alırken sıcaklığı öğrenmek için açtığınız geleneksel izleme yazılımlarının çoğu, arka planda yüzlerce megabayt bellek tüketir, reklam ve telemetri taşır, üstüne bir de sisteminizle yarışır.

**Tray Hardware Monitor** tek bir soruya odaklanarak yazıldı: *Gerçek zamanlı donanım verisi, Windows'un kendi yerel araçları kadar sessiz ve hızlı olabilir mi?*

- **Sıfır bulut, sıfır telemetri:** Tüm veriler yalnızca bilgisayarınızda ve isteğe bağlı olarak yerel ağınızda (`LAN`) kalır.
- **Merkezi yoklama motoru:** Web paneli veya detay penceresi kapalıyken gereksiz donanım taraması yapılmaz; `Storage` (S.M.A.R.T.) sensörleri diskleri uyandırmamak için varsayılan olarak 5 dakikada bir okunur.
- **Tek tıkla tam kontrol:** Canlı tepsi simgesi, hover mini özet kartı, sekmeli masaüstü raporu, işlem izleyici, proaktif alarmlar ve tarayıcı tabanlı Bento UI v2 kontrol merkezi.

---

## Gerçek Ölçüm Sonuçları (v2.1 → v2.2)

Aynı makinede 30 saniyelik canlı `PrivateMemorySize64` ve `TotalProcessorTime` ölçümü (`measure.ps1`, yalnızca tepsi modu):

| Metrik | v2.1 (Baseline) | v2.2 (Güncel) | Değişim |
| :--- | :---: | :---: | :---: |
| **CPU — Ortalama** | %0,209 | **%0,067** | **-%68 (3,1× daha düşük)** |
| **CPU — Maksimum** | %0,965 | **%0,194** | **-%80 (5,0× daha düşük)** |
| **Private RAM — Ortalama** | 68,1 MB | **65,8 MB** | **-2,3 MB** |
| **Private RAM — Maksimum** | 76,2 MB | **68,0 MB** | **-8,2 MB (-%10,8)** |

---

## Öne Çıkan Özellikler

### Masaüstü Deneyimi (Windows 11)
- **Canlı Tepsi Simgesi:** 32×32 piksel GDI+ simge; seçtiğiniz sensörü anlık değer ve otomatik renk koduyla (`Yeşil` / `Turuncu` / `Kırmızı`) gösterir. Değer değişmedikçe yeniden çizilmez.
- **Gelişmiş Hover Özet Kartı (`MiniSummaryForm`):** İmleci simge üzerinde beklettiğinizde yuvarlak köşeli HUD kartı açılır; sabitlenmiş sensörler, sıcaklık/yük mini çubukları, en çok CPU/RAM kullanan ilk 3 işlem, disk sağlığı özeti ve aktif seans sayacı görünür.
- **Sekmeli Detay Penceresi (`DetailForm`):**
  - **Donanım Sensörleri:** Sol donanım ağacı, sağda ızgara çizgisiz owner-draw sensör tablosu (Anlık, Min, Maks, Ortalama), canlı arama ve sağ tıkla sabitleme.
  - **İşlemler & S.M.A.R.T.:** Top 5 CPU ve Top 5 RAM süreç listesi, kritik Windows süreç korumalı + onaylı **Görevi Sonlandır** ve disklerin sıcaklık / kalan ömür (`%`) göstergeleri.
- **Seans Kaydı ve CSV Dışa Aktarma:** Tek tıkla kayıt başlatın/durdurun; süre, CPU/GPU sıcaklık min-ort-maks ve pik RAM/VRAM özetini UTF-8 CSV olarak kaydedin.
- **Proaktif Alarmlar:** CPU, GPU, SSD sıcaklığı ve SSD kalan ömür kuralları; süre ve tekrar bekleme (`cooldown`) destekli, **uyarı sesi aç/kapa** seçenekli bildirimler.
- **Canlı Sistem Teması:** Windows açık/koyu modunu ve vurgu rengini (`Accent`) yeniden başlatmadan takip eder; DWM yuvarlak köşeler ve koyu başlık çubuğu kullanır.
- **UAC Uyarısız Otomatik Başlangıç:** `Task Scheduler` XML kaydı (`HighestAvailable`, `WorkingDirectory` tanımlı, pil/zaman sınırı kısıtları kapalı) sayesinde oturum açılışında sessizce başlar.

### Yerel Web Paneli (Bento UI v2)
- **Dahili HTTP Sunucusu (`TcpListener`):** URLACL izni gerektirmeden varsayılan `8085` portundan çalışır.
- **15 Dakikalık Sunucu Geçmişi:** `TelemetryStore` son 900 örneği bellekte tutar; sayfa açıldığında grafikler beklemeden çizilir.
- **Mobil QR Bağlantı:** `QRCoder` ile yerel ağ adresinizin QR kodunu üretir; telefondan kurulum gerektirmeden izleme sağlar.
- **REST API:**
  - `GET /api/stats` — Anlık sensör listesi ve istatistikler
  - `GET /api/v2/history?window=60` — Sensör geçmiş serileri (`10..900` sn)
  - `GET | POST /api/v2/config` — Arayüz yapılandırması (same-origin korumalı)
  - `GET /api/ping` — Sağlık kontrolü

---

## Kurulum ve Kullanım

### Gereksinimler
- Windows 11 veya Windows 10 (64-bit)
- [.NET Desktop Runtime 8.0](https://dotnet.microsoft.com/download/dotnet/8.0)
- Düşük seviyeli donanım sensörleri için Yönetici hakları (`app.manifest` içinde tanımlıdır)

### Çalıştırma
1. [Releases](https://github.com/fth2745/TrayHardwareMonitor/releases/latest) sayfasından `TrayHardwareMonitor-win-x64.zip` arşivini indirin.
2. İstediğiniz bir klasöre çıkarın ve `TrayHardwareMonitor.exe` dosyasını çalıştırın.
3. Sistem tepsisinde simgenin üzerine gelerek özeti görün, sol tıklayarak detay penceresini açın veya tarayıcıdan `http://localhost:8085` adresine gidin.

---

## Kaynak Kod

Kaynak kodları [MYPROJECTCODES/TrayHardwareMonitor-code](https://github.com/fth2745/MYPROJECTCODES/tree/main/TrayHardwareMonitor-code) altında tutulmaktadır.

```powershell
# Release derlemesi
dotnet build -c Release

# Dağıtım paketi
dotnet publish -c Release -r win-x64 --no-self-contained -o ./github-release
```

---

## Güvenlik ve Gizlilik

- **%100 yerel:** Dış sunuculara veri göndermez.
- **Same-origin yapılandırma koruması:** `POST /api/v2/config` üçüncü parti tarayıcı kaynaklarından (cross-origin) gelen istekleri `403 Forbidden` ile reddeder.
- **Kritik süreç koruması:** `System`, `csrss`, `lsass`, `dwm`, `explorer` gibi Windows süreçleri sonlandırılamaz; sonlandırma öncesi PID-ad doğrulaması yapılır.

---

## Lisans

Bu proje **[MIT Lisansı](LICENSE)** ile lisanslanmıştır.
Donanım okuma altyapısı [LibreHardwareMonitor](https://github.com/LibreHardwareMonitor/LibreHardwareMonitor) ve QR kod üretimi [QRCoder](https://github.com/codebude/QRCoder) kütüphanelerini kullanır.
