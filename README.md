# Klip Studio

Uzun videodan kısa klip, altyazı, çeviri ve müzik: hepsi tek bir Windows programında.

**Lanfeust678 tarafından yapılmıştır.**

## ▶ [Web demosunu dene: lanfeust678.com](https://lanfeust678.com/)

> Tamamen kendi kullanımım için yapılmıştır. Ticari olmadığı için bazı özellikler eksik ya da fazla olabilir.
> Burada program dosyası ya da kaynak kod paylaşılmıyor; yalnızca tanıtım ve tarif var.

![Klip Studio tanıtımı](docs/tanitim.gif)

## Özellikler

- **Klip çıkarma:** konuşmayı yazıya döker, bölümleri seçer (anahtar kelime, yapay zekâ isteği, elle aralık), 9:16 / 4:5 / 1:1 / 16:9 keser
- **Kadraj:** yüze ve konuşana odak, iki kişi, ızgara, oyun yerleşimi
- **Altyazı ve çeviri:** 5 stil, satır satır düzeltme, SRT kaydı
- **İndirme:** video (144p – 8K) ya da MP3, video boyutu küçültme
- **Müzik:** YouTube / YouTube Music / kendi dosyalarınız, listeler, sözler, genel tuş ataması, videodaki şarkıyı bulma
- **Ana ekran:** profil, görev listesi, günün işlemleri, öğretici

## Tarif

### Nasıl çalışır

`studio.py` yalnızca localhost'ta bir web sunucusu açar; arayüz tek bir sayfadır (`ui.html`).

| Parça | Görevi |
|---|---|
| `engine.py` | faster-whisper ile sesi yazıya döker, klip seçer, FFmpeg ile keser |
| `layouts.py` | Yüz takibi ve dikey yerleşim |
| `providers.py` | Yerel / online yapay zekâ sağlayıcıları |
| `download.py` | yt-dlp ile video indirme |
| `gameclips.py` | Oyun videosundan ses / hareketle klip çıkarma |
| `music.py` | Müzik sekmesi |
| `song.py` | Shazam ile şarkı bulma |
| `home.py` | Ana ekran |
| `perf.py` | Donanım ayarı |

### Gerekenler

- Windows 10/11 (64 bit), Microsoft Edge
- Python 3.12, FFmpeg, yt-dlp, Deno
- Paketler: faster-whisper 1.2.1, ctranslate2 4.9.2, numpy, opencv-python-headless, shazamio, nvidia-cublas-cu12, nvidia-cudnn-cu12
- Kurulum dosyası için PyInstaller ve Inno Setup 6
- NVIDIA ekran kartı önerilir (olmadan da çalışır, yavaştır)

```powershell
winget install Gyan.FFmpeg yt-dlp.yt-dlp DenoLand.Deno
```

### Yapım adımları

1. Yerel sunucu ve tek sayfalık arayüzü kur.
2. Videoyu al, Whisper ile zaman damgalı metin çıkar.
3. Yapay zekâ modeline en iyi bölümleri seçtir.
4. FFmpeg ile kes, altyazıyı videoya yaz.
5. İndirme, müzik ve ayar sekmelerini ekle.
6. PyInstaller ve Inno Setup ile paketle.

## Kendin yap: hazır istek metni

Aşağıdaki metni kopyalayıp Claude'a (ya da benzer bir yapay zekâ kodlama aracına) verebilirsin.

```text
Windows 10/11 için, uzun videolarımdan kısa klip çıkaran yerel bir program yap.
Program yalnızca kendi bilgisayarımdaki video dosyalarıyla çalışsın.

Yapı:
- Python 3.12 ile yalnızca localhost'ta çalışan küçük bir web sunucusu ve tek sayfalık Türkçe arayüz.
- Konuşmayı yazıya dökmek için faster-whisper (zaman damgalı), kesmek ve birleştirmek için FFmpeg.
- NVIDIA ekran kartı varsa kullansın, yoksa işlemciyle çalışsın.

Özellikler:
1. Video seçme ve klip ayarları: klip sayısı, en az ve en çok süre.
2. En iyi bölümleri seçme: anahtar kelimeyle, elle zaman aralığıyla ya da yerel/çevrim içi bir yapay zekâ modeliyle.
3. Oranlar: 9:16, 4:5, 1:1, 16:9. Yüz takibiyle kadraj (OpenCV).
4. Altyazı ekleme, çevirme, satır satır düzeltme ve SRT kaydetme.
5. Video boyutu küçültme.
6. Üretilen klipleri gösteren bir galeri.

Kurallar:
- Asıl videoları değiştirme ya da silme.
- Çevrim içi bir hizmete veri gönderilecekse önce sor. API anahtarlarını kodun içine yazma.
- Önce planı göster, sonra adım adım yap. Her adımın sonunda çalıştırıp dene.
- Kurulum için tek bir .bat dosyası ve kısa bir kullanım notu hazırla.

Bittiğinde: bir video seçip "Çalıştır" dediğimde altyazılı klipler oluşmalı.
```

Yalnızca kullanma hakkın olan videolarla çalış.

## Arayüz turu

Her bölümde önce programın ekran görüntüsü, altında özelliğin nasıl çalıştığını gösteren **örnek animasyon** yer alır. Animasyonlar gerçek program kaydı değil, arayüzden esinlenen canlandırmalardır (adres, dosya adı ve boyutlar örnektir).

### Ana ekran
Menü düğmeleri: **İndirme**, **Video Çeviri**, **Klip**, **Ayarlar**, **Müzik**. Sağ üstte **Görev Listesi**, sol altta **Gün içi yapılan işlem** sayacı bulunur.

![Ana ekran](docs/ekran-goruntuleri/01-ana-ekran.jpg)

![Ana ekran - örnek animasyon](docs/animasyon/01-ana-ekran.gif)

### Tuval (klip düzenleme alanı)
Kontroller: çift tıkla ekle · sol tuşla sürükle alan seç · sağ tuşla sürükle gez · tekerlek yakınlaştır · kenardaki mor noktadan çek bağla · çizgiye tıkla seç/kopar · Delete kaldır.

![Klip tuvali](docs/ekran/klip.jpg)

![Araç çubuğu](docs/ekran-goruntuleri/07-tuval-arac-cubugu.jpg)

![Tuval - örnek animasyon](docs/animasyon/07-tuval.gif)

### Müzik
YouTube, YouTube Music ve kendi dosyalarınız.

![Müzik ekranı](docs/ekran/muzik.jpg)

### İndirme
URL'den video indirir. Çözünürlük seçilebilir; seçilen çözünürlük yoksa en yakını iner.

![İndirme penceresi](docs/ekran/indirme.jpg)

![İndirme](docs/ekran-goruntuleri/02-indirme.jpg)

![İndirme - örnek animasyon](docs/animasyon/02-indirme.gif)

### Boyut küçültme
Birden fazla video seçilebilir. Asıl video değişmez, küçültülmüş kopya ayrı klasöre kaydedilir.

![Boyut küçültme](docs/ekran-goruntuleri/03-boyut-kucultme.jpg)

![Boyut küçültme - örnek animasyon](docs/animasyon/03-boyut-kucultme.gif)

### Çeviri / Altyazı
Videodan otomatik altyazı ve çeviri üretir. Stil, yazı tipi, boyut, renk ve konum ayarlanır. Sonuç altyazılı video ve SRT olarak kaydedilir.

![Çeviri ve altyazı](docs/ekran-goruntuleri/04-ceviri-altyazi.jpg)

![Çeviri ve altyazı - örnek animasyon](docs/animasyon/04-ceviri-altyazi.gif)

### Videodaki şarkıyı bul
Sesin parmak izini internette (Shazam) arar.

![Şarkı bul](docs/ekran-goruntuleri/05-sarki-bul.jpg)

![Şarkı bul - örnek animasyon](docs/animasyon/05-sarki-bul.gif)

### Galeri
Oluşturulan klipleri zincirlere göre listeler.

![Galeri](docs/ekran-goruntuleri/06-galeri.jpg)

![Galeri - örnek animasyon](docs/animasyon/06-galeri.gif)

### Yapay zekâ ayarları
Claude, Gemini, OpenAI ya da özel bir adres kullanılabilir. Anahtarlar yalnızca bilgisayarda saklanır.

![Yapay zekâ ayarları](docs/ekran-goruntuleri/08-yapay-zeka-ayarlari.jpg)

![Yapay zekâ ayarları - örnek animasyon](docs/animasyon/08-yapay-zeka-ayarlari.gif)

### Ayarlar
Donanım ayarları, yapay zekâ ayarları, tuş adları, öğretici ve menü yazı boyutu.

![Ayarlar](docs/ekran-goruntuleri/09-ayarlar.jpg)

![Ayarlar - örnek animasyon](docs/animasyon/09-ayarlar.gif)

### Son 7 günde yapılan işlemler
İndirme, klip, küçültme ve altyazı işlemleri burada listelenir.

![Son 7 gün](docs/ekran-goruntuleri/10-son-7-gun.jpg)

![Son 7 gün - örnek animasyon](docs/animasyon/10-son-7-gun.gif)

## Gizlilik

Sunucu yalnız kendi bilgisayarınızı dinler. Video işleme yereldir. İnternete yalnız şunlar gider: seçerseniz çevrim içi yapay zekâya yazıya dökülen metin, şarkı bulmada ses parmak izi (Shazam, resmî olmayan `shazamio`), şarkı sözü için şarkı adı (lrclib.net), müzik ve indirme için YouTube istekleri.

## Kullanım

Yalnız hakkına sahip olduğunuz ya da izinli içerikleri indirip işleyin ve ilgili sitelerin kullanım koşullarına uyun.

## Kullanılan bileşenler

faster-whisper, CTranslate2, FFmpeg, yt-dlp, Deno, OpenCV, YuNet yüz bulma modeli, shazamio, lrclib.net. Her biri kendi lisansıyla kullanılır.
