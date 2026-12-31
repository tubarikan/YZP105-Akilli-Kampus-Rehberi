# YZP105 – Akıllı Kampüs Rehberi

- **Ad Soyad:** ADINI SOYADINI YAZ
- **Ders:** RYP – Yapay Zekaya Giriş
- **Öğrenci grubu:** Çift
- **Hedef:** Kütüphane (K)
- **Kapalı bağlantı:** D – K
- **Kullanılan yapay zekâ aracı:** Claude

## Çalışmanın amacı

Bu çalışmada, üniversite kampüsünde ziyaretçilere yol gösteren, yön tabelalarını tanıyan ve soruları cevaplayan bir yapay zekâ asistanı incelenmiştir. Çalışma dört görevden oluşur:

1. En kısa rotayı ve kapalı bağlantı durumunda alternatif rotayı bulmak, karar kurallarını yazmak
2. Tabela tanıma modelinin sonuçlarını Accuracy, Precision ve güven skoru ile değerlendirmek
3. Farklı promptları aynı kullanıcı istekleriyle test edip karşılaştırmak
4. Sistemin güvenilirliğini, gizliliğini ve insan kontrolü ihtiyacını değerlendirmek

## Kısa sonuçlar

| Konu | Sonuç |
|---|---|
| Tüm bağlantılar açıkken en kısa rota | G → D → K (2 adım) |
| D – K kapalıyken en kısa rota | G → A → L → K (3 adım) |
| Uygun algoritma | BFS |
| Accuracy | 3/6 = %50 |
| Precision (K sınıfı) | 1/3 ≈ %33,3 |
| İnsan kontrolüne giden örnekler | Örnek 4 ve Örnek 6 |
| Yüksek güvenli yanlış tahmin | Örnek 2 (%84) |
| En zayıf prompt testi | Test 2 (hedefi belirsiz kullanıcı) |
| Test 2'de en başarılı prompt | Üçüncü prompt |

## Dosyalar

| Dosya | İçerik |
|---|---|
| [rota_ve_kurallar.md](rota_ve_kurallar.md) | Görev 1: Rotalar, BFS–DFS karşılaştırması, IF–THEN kuralları |
| [model_analizi.md](model_analizi.md) | Görev 2: Accuracy, Precision ve güven skoru analizi |
| [prompt_deneyleri.md](prompt_deneyleri.md) | Görev 3: Promptlar, gerçek çıktılar ve karşılaştırmalar |
| [bireysel_degerlendirme.md](bireysel_degerlendirme.md) | Görev 4: Değerlendirme soruları |

## Yapay zekâ kullanımı

Dosyaların taslağını hazırlarken ve hesapları kontrol ederken Claude'dan yardım aldım. Prompt testlerini Claude'da ayrı sohbetlerde yaptım ve çıktıları değiştirmeden ekledim.
