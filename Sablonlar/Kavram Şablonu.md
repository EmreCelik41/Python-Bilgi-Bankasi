
# Sanal Ortam (Örnek Kavram Notu)

## Tanım

Bir Python kavramı veya aracı olarak **sanal ortam (`venv`)**, her proje için sistem genelindeki Python kurulumundan bağımsız, kendine ait paket klasörüne ve yorumlayıcı bağlantısına sahip izole bir çalışma alanı oluşturma yöntemidir.

## Neden Önemli?

Birden fazla Python projesi aynı bilgisayarda geliştirilirken, projeler aynı kütüphanenin farklı sürümlerine ihtiyaç duyabilir. İzole ortam kullanılmadığında bir projede yapılan güncelleme diğer projeyi bozabilir. Kavramın standart bir şablonla belgelenmesi ise bilgi bankasındaki tüm notların aynı düzende ve kolay taranabilir kalmasını sağlar.

## Örnek / Komut

- Oluşturma: `python -m venv .venv`
- Aktif etme (PowerShell): `.\.venv\Scripts\Activate.ps1`
- Doğrulama: `pip list` (yalnızca o ortama kurulu paketleri listeler)
- Çıkış: `deactivate`

## Dikkat Edilmesi Gerekenler

- `.venv` klasörü proje boyutunu gereksiz büyüttüğü için `.gitignore` dosyasına eklenerek GitHub'a gönderilmemelidir.
- PowerShell'de aktifleştirme sırasında `ExecutionPolicy` hatası alınırsa `Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser` komutuyla yalnızca mevcut kullanıcı için izin verilebilir.

## Bağlantılı Notlar

- [[README]]
- [[Sanal Ortam Venv]]
- [[Pip ve Paket Yönetimi]]
- [[Hata Çözümleri]]
