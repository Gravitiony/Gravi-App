# Gravi

**Gravi**, [oyna.gravi.com.tr](https://oyna.gravi.com.tr) sitesini tek bir Windows uygulaması olarak çalıştıran hafif bir oyuncu istemcisidir.

> Bu depo yalnızca uygulamanın yayın sürümlerini içerir. Kaynak kodu paylaşılmamaktadır.

## İndirme

En son sürümü [Releases](../../releases/latest) sayfasından indir: **`Gravi.exe`**

## Kurulum

1. `Gravi.exe` dosyasını indir.
2. Çift tıkla. Kurulum gerekmez, tek dosyadır.

- Windows ilk açılışta SmartScreen uyarısı gösterebilir:
  **"Ek bilgi" → "Yine de çalıştır"** ile devam edebilirsin.
- Uygulama açılışta oturum bilgilerini saklamak için `%LOCALAPPDATA%\Gravi` klasörünü kullanır.
- Varsayılan olarak Windows açılışında başlar; ayarlardan kapatılabilir.

## Gereksinimler

- Windows 10 veya 11 (x64)
- Microsoft Edge WebView2 Runtime (Windows 11'de hazır gelir; Windows 10'da genellikle Edge ile birlikte kuruludur)

.NET kurulumu gerekmez; uygulama kendi çalışma zamanını içerir.

## Özellikler

- Doğrudan `oyna.gravi.com.tr` sayfasına girer.
- `gravi.com.tr`'de giriş yapıldıysa oturumu `oyna.gravi.com.tr` sayfasına otomatik aktarır.
- Uygulamaya özel sayfa değişiklikleri mevcuttur. (Ayarlar sekmesi, Bazı sekmeler gibi şeyler.)
- Uygulama indirildiği ve başlatıldığı vakitten itibaren uygulamaya mikrofon erişiminiz verilir.
- Yeni sürümleri manuel olarak indirmenize gerek kalmadan uygulama içinden GitHub ile güncellemeler yapılır.
- Uygulama MIT Lisansına sahip olduğu için uygulamayı kaynak kodlarına ayırarak üzerinde değişiklik yapabilirsiniz veya geliştirebilirsiniz.

## Güncellemeler

Uygulama açılışta yeni sürüm olup olmadığını kontrol eder. Yeni sürüm varsa indirip yerinde günceller; tekrar indirmen gerekmez.

## Uyumluluklar
Uygulamayı sorunsuz kullanabilmek için en kötü şu özelliklerin olması gerekir:
**İşletim sistemi:** Windows 10 (ve Windows 11 / desteklenen Server sürümleri
**İşlemci:** SSE3 komut setini destekleyen eski bir 32-bit (x86) veya 64-bit (x64) işlemci
**RAM:** 1 GB – 2 GB RAM
**Depolama:** Çalışma zamanı ve önbellek (cache) için genellikle birkaç yüz MB ile 1 GB+ boş alan gerekir
**Ekran Kartı:** Temel görüntü verebilen dahili bir grafik birimi yeterlidir.


## Sorun giderme

- **Beyaz ekran / uygulama açılmıyor:** WebView2 Runtime'ın kurulu olduğundan emin ol.
- **Mikrofon çalışmıyor:** Windows Ayarları → Gizlilik ve güvenlik → Mikrofon bölümünde masaüstü uygulamalarına izin ver.
- **Otomatik başlatmayı kapatmak:** Uygulama içindeki ⚙ ayarlar düğmesi → "Cihaz başlatıldığında uygulama açılsın" anahtarı.

## Lisans

© 2026 Gravi. Tüm hakları saklıdır.

Gravi'yi kişisel, ticari olmayan kullanım için ücretsiz indirip kullanabilirsin. Uygulama değiştirilemez, yeniden dağıtılamaz ve satılamaz. Ayrıntılar için depodaki [LICENSE](LICENSE) dosyasına bak.

## Üçüncü taraf bileşenler

- .NET Runtime – © Microsoft, MIT Lisansı
- Microsoft Edge WebView2 – © Microsoft, kendi lisans koşullarına tabidir
