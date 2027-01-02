## Tanım

`venv`, her Python projesi için sistem genelinden izole edilmiş ayrı bir yorumlayıcı bağlantısı ve paket dizini oluşturan yerleşik sanal ortam aracıdır.

## Neden Kullanılır?

Farklı projeler aynı kütüphanenin farklı sürümlerine ihtiyaç duyabilir. Sanal ortam kullanılmadığında yapılan bir güncelleme başka bir projeyi bozabilir; `venv` bu çakışmayı proje bazında yalıtır.

## Temel Komutlar

- Oluşturma: `python -m venv .venv`
- Aktif etme (PowerShell): `.\.venv\Scripts\Activate.ps1`
- Çıkış: `deactivate`

## Bağlantılı Notlar

- [[README]]
- [[Pip ve Paket Yönetimi]]
