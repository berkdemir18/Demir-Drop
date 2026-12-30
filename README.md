[![Demir Drop — iPhone ile Windows arasında kablosuz dosya aktarımı](docs/img/kapak.png)](https://berkdemir18.github.io/Demir-Drop/)

<p align="center">
  <a href="https://github.com/berkdemir18/Demir-Drop/releases/download/v1.1.0/DemirDrop-1.1.0-windows-x64.zip"><strong>Windows için indir · v1.1.0</strong></a> ·
  <a href="https://berkdemir18.github.io/Demir-Drop/">Tanıtım sitesi</a> ·
  <a href="README.en.md">English</a> ·
  <a href="https://github.com/berkdemir18/Demir-Drop/releases/latest">Sürüm notları</a>
</p>

**Demir Drop**, iPhone ve Windows arasında aynı yerel ağ üzerinden fotoğraf, video, dosya ve metin aktarır. Bilgisayarda uygulamayı aç, iPhone kamerasıyla QR kodunu tara. Telefon tarafında Safari yeterli.

![Windows uygulamasında bağlantı kodu, gönderim alanı ve gelen fotoğraflar](docs/img/pc.webp)

## Üç adımda başla

1. Windows 10 veya 11 x64 için [ZIP paketini indir](https://github.com/berkdemir18/Demir-Drop/releases/latest), klasöre çıkar ve `DemirDrop.exe` dosyasını aç. Uygulama WebView2 kullanır. Paket kod imzalı olmadığı için Windows uyarı gösterebilir.
2. İki cihazı aynı güvenilir ağa bağla. Windows güvenlik duvarında yerel ağ erişimine izin ver. Uygulama TCP `8765` bağlantı noktasını kullanır.
3. **Uygulamadaki QR kodunu** iPhone kamerasıyla tara. Yukarıdaki görseldeki kod örnektir.

> [!IMPORTANT]
> Aktarım şifresiz HTTP üzerinden gerçekleşir. Yalnızca güvendiğin ağlarda kullan. QR kodunu, Safari adresini ve kestirme bağlantılarını paylaşma. Adresi bilen ve bilgisayara ağ üzerinden ulaşabilen biri aktarımlara erişebilir.

## İki yönde de gönder

| Yapmak istediğin | Nasıl yaparsın? |
| --- | --- |
| iPhone’dan PC’ye fotoğraf gönder | Safari’de **Fotoğraf veya dosya seç** düğmesine dokun. Gelen dosyaları Windows’ta `İndirilenler\iPhone Drop` içinde bulabilirsin. |
| PC’den iPhone’a dosya gönder | Dosyayı pencereye sürükle veya sağ tıklayıp **Gönder → iPhone’a At** seçeneğini kullan. Safari’de önizlemeyi kontrol edip kabul et. Klasörler ZIP olarak gönderilir. |
| Bağlantı veya metin paylaş | İki cihazdan da gönderebilirsin. iPhone’dan gelen metni Windows’ta Ctrl+V ile yapıştır. |
| Orijinal fotoğrafı aktar | Safari dosya seçerken HEIC’i JPEG’e çevirebilir. **Paylaş menüsüne ekle** bölümünden iPhone kestirmelerini kur. |

<p align="center">
  <img src="docs/img/telefon-ana.webp" width="38%" alt="Safari'de gönderilecek cihaz ve dosya seçimi">
  &nbsp;&nbsp;
  <img src="docs/img/telefon-kart.webp" width="38%" alt="iPhone'da gelen fotoğrafın önizlemesi">
</p>

## Bağlantı ipuçları

- iPhone’da Safari sayfası kapalıysa gelenler sayfayı tekrar açınca görünür. Demir Drop, Apple AirDrop listesinden bağımsız çalışır.
- Bilgisayarın IP adresi değiştiyse yeni QR kodunu tara. Misafir ağları cihazların birbirini görmesini engelleyebilir.
- İlk açılışta masaüstü ve Gönder menüsü kısayolları oluşur. Pencereyi kapattığında uygulama sistem tepsisinde çalışmaya devam eder.
- Telefonda görünen adı değiştirmek için `%APPDATA%\DemirDrop\ayar.json` içindeki `pc_adi` alanını düzenle. Bu dosyayı paylaşma.

## Geliştirme

Windows’ta Python 3.12 ile çalıştırmak, test etmek ve paketlemek için aşağıdaki komutları kullanabilirsin.

```powershell
python -m pip install -r requirements.txt
python -m unittest test_demirdrop
pythonw demirdrop.pyw
.\derle.ps1 -Surum 1.1.0
```

[Hata bildir](https://github.com/berkdemir18/Demir-Drop/issues/new) · [MIT lisansı](LICENSE) · [Manrope lisansı](docs/Manrope-OFL.txt)

Yapay zekâ desteğiyle geliştirildi. AirDrop, Apple Inc.’in markasıdır. Demir Drop’un Apple ile bağlantısı yoktur.
