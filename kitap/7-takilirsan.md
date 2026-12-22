# 7. Takılırsan

| Ne oldu? | Ne yapmalısın? |
| --- | --- |
| Claude simgesi görünmüyor | Yapboz simgesine bas, Claude'un yanındaki raptiyeyi seç. |
| Trendyol için izin istiyor | Eklenti yeni bir sitede çalışmadan önce sorar. Adresin partner.trendyol.com olduğunu gör, izin ver. |
| Panelden çıkmış görünüyor | Girişi kendin yap, sonra "Devam et" yaz. |
| "Göremedim" diyor | O sayfayı kendin aç, "Bu sekmeye bak" yaz. |
| Menüyü bulamıyor | "Bu sayfanın yeni yerini menüden bul" yaz. Trendyol adını değiştirmiş olabilir. |
| Çok uzun sürüyor ya da limit doldu | Promptta "5 ürün" yazan yerleri "2 ürün" yap. |
| Rakam yanlış geldi | "Bu rakamı hangi sayfada gördün?" diye sor. Gösteremiyorsa o satırı kullanma. |
| Bir şeyi değiştirmek istiyor | **Deny** de, "Sadece oku, hiçbir şeyi değiştirme" yaz. |

## Ücretsiz plandaysan

Eklenti ücretsiz planda yok ama tabloyu yine çıkarabilirsin.

1. Panelde **Ürün > Ürün Listesi**'ni aç, **Aktif Ürünler** sekmesinde **Excel İle İndir**'e bas.
2. **Rapor > Favori & Görüntülenme** sayfasında son 30 günü seç, ekran görüntüsünü al.
3. [claude.ai](https://claude.ai)'de yeni sohbet aç, ikisini de yükle.
4. Bu promptu yapıştır:

```text
Ekteki dosya Trendyol'daki aktif ürünlerim, görüntü de son 30 günün görüntülenme ve satış raporu.
Çok görüntülenip az satan 3 ürünü bul. Alış fiyatını, kargoyu ve paketleme giderini bana sor, cevabım gelmeden hesap yapma.
Sonra KDV'yi ve KDV hariç satışın %1'i kadar stopajı düş. Ürün, net kâr, kârda mı zararda mı, zarar etmeden en yüksek kupon: tabloyla göster.
Dosyada ve görüntüde olmayan rakamı uydurma.
```

## Her pazartesi 5 dakika

Tabloyu bir kez çıkarmak yetmez. Haftada bir bunu çalıştır:

```text
Trendyol panelimi sadece oku, hiçbir şeyi değiştirme.
Rapor > Favori & Görüntülenme ve Rapor > Satış sayfalarında son 7 günü önceki 7 günle karşılaştır.
Görüntülenmesi ya da satışı en çok düşen 3 ürünü yaz. Her biri için olası nedeni ve bu hafta yapacağım tek işi birer cümleyle söyle.
Göremediğin rakamı uydurma.
```

Hâlâ takılıyorsan Instagram'dan [@axcorvia](https://www.instagram.com/axcorvia/)'ya yaz.

---

**Sonraki:** [8. Bütün promptlar](8-butun-promptlar.md)
