## Tanım

PATH, Windows işletim sisteminin komut satırından (PowerShell veya CMD) girilen bir komutun çalıştırılabilir dosyasını hangi dizinlerde arayacağını belirleyen ortam değişkenidir.

## Neden Önemli?

Python kurulumu sırasında **Add python.exe to PATH** seçeneği işaretlenmezse, sistem Python'un kurulu olduğu klasörü bilmez ve terminalde `python` yazıldığında komut tanınmadı hatası alınır. Ayrıca `Scripts` klasörünün de PATH içinde yer alması, kurulan araçların komut satırından çağrılabilmesi için önemlidir.

## Kontrol Komutu

`where.exe python`

## Bağlantılı Notlar

- [[README]]
- [[Windows Kurulumu]]
- [[Hata Çözümleri]]
