## Tanım

`pip`, Python ekosisteminde harici kütüphaneleri indirmek, kurmak, güncellemek, listelemek ve kaldırmak için kullanılan standart paket yöneticisidir.

## Temel Kullanım

- Paket kurma: `pip install paket_adi`
- Kurulu paketleri görüntüleme: `pip list`
- Paket kaldırma: `pip uninstall paket_adi`
- Bağımlılıkları dışa aktarma: `pip freeze > requirements.txt`

## Dikkat Edilmesi Gerekenler

Paketlerin sistem genelindeki Python kurulumuna kontrolsüz eklenmesi yerine, mümkün olduğunca proje bazlı sanal ortam aktifken kurulması daha temiz bir yapı sağlar.

## Bağlantılı Notlar

- [[README]]
- [[Sanal Ortam Venv]]
