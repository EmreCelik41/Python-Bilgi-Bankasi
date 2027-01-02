## Amaç

Windows kurulumu ve PATH ayarının doğru yapıldığını test etmek; koşullu ifadeler, döngüler ve temel matematiksel mantık içeren iki küçük Python uygulamasını PowerShell üzerinden çalıştırmak.

## Uygulama 1: Dört İşlemli Hesap Makinesi

Kullanıcıdan iki sayı ve işlem seçimi (`+`, `-`, `*`, `/`) alarak sonucu hesaplayan basit bir betik. Sıfıra bölme durumunu da kontrol eder.

### Kod (`hesap_makinesi.py`)

```python
sayi1 = float(input("Birinci sayıyı girin: "))
islem = input("İşlem seçin (+, -, *, /): ").strip()
sayi2 = float(input("İkinci sayıyı girin: "))

if islem == "+":
    print("Sonuç:", sayi1 + sayi2)
elif islem == "-":
    print("Sonuç:", sayi1 - sayi2)
elif islem == "*":
    print("Sonuç:", sayi1 * sayi2)
elif islem == "/":
    if sayi2 == 0:
        print("Hata: Sıfıra bölme yapılamaz.")
    else:
        print("Sonuç:", sayi1 / sayi2)
else:
    print("Geçersiz işlem seçimi.")
```

### Çalıştırma

```powershell
python hesap_makinesi.py
```

## Uygulama 2: İki Sayı Arasındaki Asal Sayılar

Kullanıcıdan en düşük (`alt`) ve en yüksek (`ust`) değeri alır; gerekirse sınırları yer değiştirir ve bu aralıktaki asal sayıları listeler.

### Kod (`asal_aralik.py`)

```python
alt = int(input("En düşük sayıyı girin: "))
ust = int(input("En yüksek sayıyı girin: "))

if alt > ust:
    alt, ust = ust, alt

asallar = []

for sayi in range(alt, ust + 1):
    if sayi < 2:
        continue

    asal_mi = True
    bolen = 2
    while bolen * bolen <= sayi:
        if sayi % bolen == 0:
            asal_mi = False
            break
        bolen += 1

    if asal_mi:
        asallar.append(sayi)

print(f"{alt} ile {ust} arasındaki asal sayılar:", asallar)
```

### Çalıştırma

```powershell
python asal_aralik.py
```

## Notlar

- Asal kontrolünde karekök sınırına kadar bakmak gereksiz kontrol sayısını azaltır.
- `input()` metin döndürdüğü için hesaplamalardan önce `float` veya `int` dönüşümü yapılır.

## Bağlantılı Notlar

- [[README]]
- [[Windows Kurulumu]]
- [[PATH Ayarı]]
- [[Yorumlayıcı Mantığı]]
- [[Hata Çözümleri]]
