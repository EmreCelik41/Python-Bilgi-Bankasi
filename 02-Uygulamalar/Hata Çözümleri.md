## 1. 'python' Komutu Tanınmıyor Hatası

- **Belirti:** PowerShell veya CMD üzerinde `python --version` yazıldığında komutun tanınmadığına dair uyarı alınır.
- **Sebep:** Kurulum sırasında `Add python.exe to PATH` seçeneğinin işaretlenmemiş olması.
- **Çözüm:** Python yükleyicisini yeniden çalıştırıp **Modify** seçeneğiyle PATH ekleme ayarını işaretle veya Windows Ortam Değişkenleri üzerinden Python kurulum dizinini ve `Scripts` klasörünü `Path` değişkenine elle ekle. Ardından terminali kapatıp yeniden aç.

## 2. Sanal Ortam (venv) Aktifleştirme Engeli

- **Belirti:** PowerShell'de `.\.venv\Scripts\Activate.ps1` çalıştırıldığında betik çalıştırmanın devre dışı olduğuna dair güvenlik hatası (Execution Policy) çıkar.
- **Sebep:** Windows PowerShell'in varsayılan olarak yerel betik çalıştırmayı kısıtlaması.
- **Çözüm:** Yalnızca mevcut kullanıcı için izin vermek üzere PowerShell'de `Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser` komutunu çalıştır ve aktifleştirme komutunu tekrar dene.

## 3. 'pip' Komutu Bulunamadı Hatası

- **Belirti:** Paket kurmak isterken `pip` komutunun tanınmaması.
- **Sebep:** `Scripts` klasörünün PATH içinde olmaması.
- **Çözüm:** `pip install paket_adi` yerine `python -m pip install paket_adi` biçiminde Python modülü üzerinden çağır.

## Bağlantılı Notlar

- [[README]]
- [[Windows Kurulumu]]
- [[PATH Ayarı]]
- [[Sanal Ortam Venv]]
- [[Pip ve Paket Yönetimi]]
