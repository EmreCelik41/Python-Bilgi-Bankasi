## Tanım

Python, kaynak kodun önceden tek seferde makine diline derlenmek yerine, çalışma zamanında yorumlayıcı katmanı üzerinden işlendiği bir dildir. Bu yapı, değişiklik yaptıktan sonra kodu hızlıca test etmeyi kolaylaştırır.

## Çalışma Süreci

1. Kaynak kod (`.py`) okunur ve sözdizimi (syntax) kurallarına göre kontrol edilir.
2. Kod, ara bir temsil olan bytecode biçimine dönüştürülür ve performansı artırmak için `__pycache__` altında `.pyc` dosyaları olarak önbelleklenebilir.
3. Python Virtual Machine (PVM), üretilen bu bytecode talimatlarını çalıştırır.

## Derleyici ile Farkı

Derlenen dillerde (örneğin C/C++) kod önce tamamen makine koduna çevrilir; yorumlamalı yaklaşımda ise geliştirme döngüsü daha esnektir.

## Bağlantılı Notlar

- [[README]]
- [[Python Nedir]]
- [[IDE ve Editörler]]
