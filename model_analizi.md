# Görev 2 – Model Analizi

**Hedef sınıfım:** Kütüphane (K)

## 1. Doğru ve yanlış tahminler

| Örnek | Gerçek sınıf | Tahmin | Güven skoru | Sonuç |
|---|---|---|---|---|
| 1 | K | K | %93 | Doğru |
| 2 | L | K | %84 | **Yanlış** |
| 3 | O | O | %92 | Doğru |
| 4 | K | L | %55 | **Yanlış** |
| 5 | L | L | %95 | Doğru |
| 6 | O | K | %52 | **Yanlış** |

- **Doğru:** Örnek 1, 3, 5 (3 adet)
- **Yanlış:** Örnek 2, 4, 6 (3 adet)

### Karışıklık matrisi

| Gerçek \ Tahmin | K | L | O | Toplam |
|---|---|---|---|---|
| **K** | 1 | 1 | 0 | 2 |
| **L** | 1 | 1 | 0 | 2 |
| **O** | 1 | 0 | 1 | 2 |
| **Toplam** | 3 | 2 | 1 | 6 |

## 2. Accuracy (doğruluk oranı)

```
Accuracy = Doğru tahmin sayısı / Toplam tahmin sayısı
         = 3 / 6
         = 0,50 = %50
```

Model tabelaların yarısını doğru tanımıştır. Bu oran, ziyaretçi yönlendiren bir sistem için yetersizdir.

## 3. Precision (K sınıfı)

Precision şu soruyu cevaplar: "Model K dediğinde ne kadar haklı?"

1. Modelin K dediği örnekler: 1, 2 ve 6
2. Gerçekten K olan: Örnek 1 → **TP = 1**
3. K olmadığı hâlde K denilenler: Örnek 2 (gerçekte L) ve Örnek 6 (gerçekte O) → **FP = 2**

```
Precision(K) = TP / (TP + FP)
             = 1 / (1 + 2)
             = 1 / 3
             ≈ 0,333 = %33,3
```

Model "Kütüphane" dediği üç seferin ikisinde yanılmıştır. Yani Laboratuvar veya Öğrenci İşleri tabelasını Kütüphane sanabilmektedir.

**Ek bilgi – Recall (K):** Gerçekte K olan örnekler 1 ve 4'tür, model yalnızca 1'i bulmuştur: 1 / 2 = %50.

## 4. İnsan kontrolüne gönderilecek örnekler

Kural: Güven skoru ≥ %80 ise otomatik kabul, < %80 ise insan kontrolü.

| Örnek | Güven | Karar | Tahmin doğru mu? |
|---|---|---|---|
| 1 | %93 | Otomatik kabul | Evet |
| 2 | %84 | Otomatik kabul | **Hayır** |
| 3 | %92 | Otomatik kabul | Evet |
| 4 | %55 | **İnsan kontrolü** | Hayır |
| 5 | %95 | Otomatik kabul | Evet |
| 6 | %52 | **İnsan kontrolü** | Hayır |

**İnsan kontrolüne gidenler: Örnek 4 ve Örnek 6.** İkisi de gerçekten yanlış olduğu için eşik burada işe yaramıştır. Otomatik kabul edilen 4 tahminin 3'ü doğrudur (%75), ancak Örnek 2 hatalı olduğu hâlde sistemden geçmiştir.

## 5. Yüksek güvene rağmen yanlış tahmin

**Örnek 2:** Gerçek sınıf L, tahmin K, güven skoru %84. Güven %80'in üzerinde olduğu için sistem bunu otomatik kabul eder ve hata insana hiç ulaşmaz. Laboratuvar tabelası Kütüphane olarak bildirilir. Bu, insan kontrolünde yakalanabilecek düşük güvenli bir hatadan daha tehlikelidir.

## 6. Yüksek güven skoru neden her zaman doğru sonuç demek değildir?

Güven skoru, modelin kendi tahmininden ne kadar emin olduğunu gösterir; tahminin gerçeğe uygunluğunu ölçmez. Model şu nedenlerle emin olduğu hâlde yanılabilir:

- **Benzer görüntüler:** Tabelaların rengi, biçimi veya yazı tipi benzer olabilir.
- **Yetersiz ya da dengesiz eğitim verisi:** Model bazı tabelaları az görmüş olabilir.
- **Farklı koşullar:** Işık, açı, bulanıklık veya tabelanın kısmen kapanması modeli yanıltabilir.
- **Zayıf kalibrasyon:** Model gereğinden fazla emin olabilir. %84 güven, her zaman "100 tahminin 84'ü doğru" anlamına gelmez.
- **Sınırlı seçenekler:** Model bilmediği bir tabelayı bile bildiği sınıflardan birine koyabilir.

**Öneri:** Eşik %90'a çıkarılsaydı Örnek 2 de insan kontrolüne gider, otomatik kabul edilen 1, 3 ve 5'in tamamı doğru olurdu. Bunun karşılığında insanın kontrol edeceği örnek sayısı 2'den 3'e çıkardı. Ancak 6 örnek çok azdır; doğru eşik daha büyük bir test verisiyle belirlenmelidir.
