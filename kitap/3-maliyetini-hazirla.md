# 3. Maliyetini hazırla

Trendyol, ürünü kaça aldığını bilmez. Claude da göremez. Tabloyu doğru çıkaran bilgi senden gelir.

Her ürün için üç rakam yeter:

| Bilgi | Örnek | Nerede yazar |
| --- | --- | --- |
| Alış fiyatı, KDV dahil | 240 TL | Alış faturanda |
| Paketleme gideri | 12 TL | Kutu, poşet, bant |
| Ürünün KDV oranı | %20 | Alış faturanda |

Claude sorunca böyle cevap ver:

```text
1) Termos bardak: alış 240 TL (KDV dahil), paketleme 12 TL, KDV %20
2) Masa lambası: alış 264 TL (KDV dahil), paketleme 12 TL, KDV %20
3) Telefon tutucu: alış 96 TL (KDV dahil), paketleme 12 TL, KDV %20
```

Alışında KDV yoksa bunu da yaz. Hesap değişir, kârın daha düşük çıkar.

## Ürünün çoksa

[maliyet-listesi.csv](../sablon/maliyet-listesi.csv) dosyasını indir, Excel'de doldur. Satırları kopyala, Claude sorduğunda yapıştır.

---

**Sonraki:** [4. Promptu çalıştır](4-promptu-calistir.md)
