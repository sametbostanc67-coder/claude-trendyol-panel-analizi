# 6. Kupon ve kampanya

## Önce sınırını bil

Kupon vermeden önce tek bir rakam lazım: **başa baş fiyat.** Bunun altındaki her satış zarardır.

```text
Başa baş fiyat = (alış + kargo + paketleme) ÷ (1 - komisyon - 0,01)
```

Rakamlar KDV dahil, bütün kalemlerin KDV'si aynı kabul edilir.

**Örnek, termos bardak:** (240 + 96 + 12) ÷ (1 − 0,20 − 0,01) = 440,51 TL

- Satış fiyatı 600 TL, en yüksek kupon **159 TL**. Bu sınırda kârın sıfırdır.
- 60 TL kupon verirsen ürün başına **65,50 TL** kalır.

Bu sınırı Claude'a hesaplatmak için köşeli yerleri doldur:

```text
[ÜRÜN] için kupon hesabı yap. Satış [FİYAT] TL, alış [ALIŞ] TL, komisyon %[ORAN], kargo [KARGO] TL, paketleme [PAKET] TL. Rakamlar KDV dahil, KDV oranı %[KDV].
KDV'yi ve KDV hariç satışın %1'i kadar stopajı düş.
1) Kuponsuz net kârım kaç TL?
2) Zarar etmeden verebileceğim en yüksek kupon kaç TL?
3) Ürün başına elimde en az [HEDEF] TL kalsın istiyorum. En fazla kaç TL kupon verebilirim?
Hesabı adım adım göster. Hiçbir kupon oluşturma.
```

Kuponlu satışta komisyonun hangi tutardan kesildiğini **Finans > Sipariş Kayıtları**'ndaki kuponlu bir siparişinden kontrol et. Yukarıdaki hesap, komisyonun müşterinin ödediği tutardan kesildiğini varsayar.

## Kampanyaya girmeden önce

```text
Promosyon & Fiyat > Kampanyalar sayfasında "Katılabileceğim Kampanyalar" sekmesini aç. "Kampanya Detayları"nı oku, "Ürün Ekle"ye basma.
Şu ürünlerim için bak: [ÜRÜN ADLARI]
Her kampanya için yaz: indirim ne kadar, indirimi kim karşılıyor, komisyon değişiyor mu, hangi tarihte bitiyor, girersem ürün başına elime kaç TL kalıyor.
Detayda yazmayan bilgiye "yazmıyor" de. Zarar ettiren kampanyayı en alta koy ve nedenini söyle. Hiçbir kampanyaya katılma.
```

## Kararını böyle ver

1. **Zararda** olan ürüne kupon verme, kampanyaya sokma. Önce fiyatını düzelt.
2. **Sınırda** olan ürünün önce alışını, kargosunu ya da paketini ucuzlat.
3. **Kârda** olan ürüne küçük bir kuponla başla. Sınıra kadar inme.
4. Aynı gün tek şeyi değiştir, 7 gün bekle, görüntülenme ve satışa bak. İşe yarayanı diğer ürünlere yay.

---

**Sonraki:** [7. Takılırsan](7-takilirsan.md)
