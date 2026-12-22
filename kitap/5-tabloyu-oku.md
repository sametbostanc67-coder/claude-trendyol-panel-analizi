# 5. Tabloyu oku

![Örnek tablo](../gorseller/tablo.png)

Bu tablo örnektir, ürünler ve rakamlar uydurmadır.

| Durum | Anlamı | İlk işin |
| --- | --- | --- |
| 🟢 KÂRDA | Net kâr satış fiyatının %5'inden fazla | Küçük bir kuponla dene |
| 🟡 SINIRDA | Net kâr %5'ten az | Kupon verme, önce maliyeti düşür |
| 🔴 ZARARDA | Her satışta cebinden gidiyor | Fiyatı başa baş noktasının üstüne çek |

## Bir ürünü elle kontrol et

Claude hesapta hata yapabilir. Tablodan bir ürün seç, aynı hesabı kendin yap. Örnek termos bardak, bütün kalemlerde KDV %20:

| Kalem | KDV dahil | KDV hariç |
| --- | ---: | ---: |
| Satış fiyatı | 600,00 TL | 500,00 TL |
| Alış | 240,00 TL | 200,00 TL |
| Komisyon, %20 | 120,00 TL | 100,00 TL |
| Kargo | 96,00 TL | 80,00 TL |
| Paketleme | 12,00 TL | 10,00 TL |
| Stopaj, KDV hariç satışın %1'i | | 5,00 TL |
| **Net kâr** | | **105,00 TL** |

500,00 − 200,00 − 100,00 − 80,00 − 10,00 − 5,00 = **105,00 TL**

Claude'un rakamı bundan farklıysa "Bu ürünün hesabını adım adım göster" yaz, farkın nereden geldiğini bul.

## Excel formülü

A1 satış, A2 alış, A3 komisyon (0,20), A4 kargo, A5 paketleme, A6 KDV (0,20), A7 kupon. Rakamlar KDV dahil.

```text
Net kâr:           =((A1-A7)*(1-A3)-A2-A4-A5)/(1+A6)-(A1-A7)/(1+A6)*0,01
En yüksek kupon:   =A1-(A2+A4+A5)/(1-A3-0,01)
```

Excel'in dili İngilizceyse 0,01 yerine 0.01 yaz.

## Bu hesapta olmayanlar

- Reklam, iade ve değişim gideri yok. Bunlar kârını daha da düşürür.
- Formül bütün kalemlerin KDV'sini aynı sayar. Ürününün KDV'si %1 ya da %10 ise Claude'a yaz, her kalemi ayrı hesaplasın.
- Stopaj yıl sonunda vergiden düşülebilen bir ön kesintidir. Burada elinden çıkan parayı görmek için düşüyoruz. Ayrıntısını mali müşavirine sor.

---

**Sonraki:** [6. Kupon ve kampanya](6-kupon-ve-kampanya.md)
