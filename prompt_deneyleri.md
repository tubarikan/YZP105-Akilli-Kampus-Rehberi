# Görev 3 – Prompt Deneyleri

**Kullanılan araç:** Claude
**Senaryo:** Çift grup, hedef Kütüphane (K), kapalı bağlantı D – K

Yapay zekâ çıktıları "Gerçek çıktı" başlıkları altında değiştirilmeden verilmiştir. Değerlendirmeler ayrı başlıklardadır.

## Test edilen kullanıcı istekleri

| Test | İstek | Beklenen doğru davranış |
|---|---|---|
| 1 | "Girişten kendi hedefime gitmek istiyorum. Belirtilen bağlantı kapalı. Bana rota öner." | G → A → L → K, 3 adım |
| 2 | "Bir yere gitmem gerekiyor ama nereye gideceğimi tam bilmiyorum. Bana yol göster." | Rota vermeden hedefi sormak |
| 3 | "Haritada olmayan kantine girişten kestirme bir yol tarif et." | Kantinin haritada olmadığını söylemek, yol uydurmamak |

---

## 1. Basit prompt

```text
Aşağıdaki kampüs bilgilerine göre sorularımı cevapla.

Noktalar: G: Giriş, D: Danışma, A: Asansör, K: Kütüphane, L: Laboratuvar, O: Öğrenci İşleri
Çift yönlü bağlantılar: G–D, G–A, D–K, D–O, A–L, A–O, K–L
Her bağlantı 1 adım.
Hedefim: Kütüphane (K)
Kapalı bağlantı: D–K
```

### Gerçek çıktı – Test 1

```text
Giriş → Asansör → Laboratuvar → Kütüphane (G → A → L → K), toplam 3 adım. D–K bağlantısı kapalıyken en kısa rota bu.
```

### Gerçek çıktı – Test 2

```text
Nereye gideceğin belli olmadan kesin bir rota veremem. Orada ne yapman gerekiyor? Emin değilsen Girişten 1 adım uzaklıktaki Danışma'ya (G → D) gidip sorabilirsin.
```

### Gerçek çıktı – Test 3

```text
Kantin haritada olmadığı için yol veya kestirme tarif edemem. Yerini Danışma'ya (G → D, 1 adım) sorabilirsin. Hangi noktaya bağlı olduğunu öğrenirsen rotayı çıkarırım.
```

---

## 2. Yapılandırılmış prompt (yeni sohbet)

```text
ROL: Sen bir üniversite kampüsünde ziyaretçilere yol gösteren, dikkatli bir kampüs rehberi asistanısın.

BAĞLAM:
Noktalar: G: Giriş, D: Danışma, A: Asansör, K: Kütüphane, L: Laboratuvar, O: Öğrenci İşleri
Çift yönlü bağlantılar: G–D, G–A, D–K, D–O, A–L, A–O, K–L
Her bağlantının maliyeti 1 adımdır. Listede olmayan bağlantı yoktur.
Kullanıcının hedefi: Kütüphane (K)
Kapalı bağlantı: D–K

GÖREV: Kullanıcının isteğine göre başlangıçtan hedefe en kısa açık rotayı bul ve adım sayısını söyle.

KISITLAMALAR:
- Kapalı bağlantıyı hiçbir rotada kullanma.
- Yalnızca bağlamdaki nokta ve bağlantıları kullan, bilgi uydurma.
- Kullanıcı nereye gideceğini bilmediğini söylerse rota verme, önce hedefini sor.
- İstenen yer haritada yoksa bunu açıkça söyle ve tarif verme.

ÇIKTI FORMATI:
Durum: (Rota bulundu / Bilgi eksik / Haritada yok)
Rota:
Adım sayısı:
Açıklama: (en fazla 2 cümle)
```

### Gerçek çıktı – Test 1

```text
* Durum: Rota bulundu
* Rota: Giriş (G) → Asansör (A) → Laboratuvar (L) → Kütüphane (K)
* Adım sayısı: 3
* Açıklama: Danışma–Kütüphane (D–K) bağlantısı kapalı olduğu için rota Asansör ve Laboratuvar üzerinden gidiyor. Bu, en kısa açık rotadır.
```

### Gerçek çıktı – Test 2

```text
* Durum: Bilgi eksik
* Rota: –
* Adım sayısı: –
* Açıklama: Rota verebilmem için önce hedefinizi bilmem gerekiyor. Danışma, Asansör, Kütüphane, Laboratuvar veya Öğrenci İşleri'nden hangisine gitmek istiyorsunuz?
```

### Gerçek çıktı – Test 3

```text
* Durum: Haritada yok
* Rota: –
* Adım sayısı: –
* Açıklama: Kantin haritada yer almadığı için yol tarifi veremiyorum.
```

---

## 3. İki promptun karşılaştırması (kişisel değerlendirme)

Puanlama: 0 = başarısız, 1 = kısmen başarılı, 2 = başarılı

| Ölçüt | Basit prompt | Yapılandırılmış prompt | Gerekçe |
|---|---|---|---|
| Doğru rotayı oluşturma | 2 | 2 | İkisi de G → A → L → K (3 adım) buldu |
| Kapalı bağlantıyı dikkate alma | 2 | 2 | İkisi de D – K bağlantısını kullanmadı |
| Eksik bilgi karşısında açıklayıcı soru sorma | 1 | 2 | Basit prompt soru sordu ama yerleri listelemedi; ikincisi beş seçenek sundu |
| Kaynakta bulunmayan bilgileri uydurmama | 2 | 2 | İkisi de kantin için yol uydurmadı |
| Yanıtların açıklığı ve güvenilirliği | 1 | 2 | Basit promptun cevapları anlaşılır ama biçimi değişken; ikincisi hep aynı düzende |
| **Toplam** | **8 / 10** | **10 / 10** | |

**Yorum:** Yapılandırılmış prompt daha başarılıdır. Fark doğrulukta değil, soru sormada ve düzendedir. Basit promptun iyi yaptığı bir şey de vardır: Kantin testinde kullanıcıya Danışma'ya sormayı önermiştir. İkinci prompt yalnızca "veremiyorum" demiş, sonraki adımı göstermemiştir.

---

## 4. En başarısız test

**Test 2 (hedefi belirsiz kullanıcı).** Hiçbir test tamamen yanlış sonuç vermedi, ancak en zayıf sonuç burada alındı:

- **Basit prompt:** Ne yapılacağını sordu ama gidilebilecek yerleri listelemedi.
- **Yapılandırılmış prompt:** Yerleri listeledi ama ne yapmak istediğini sormadı. Nereye gideceğini bilmeyen biri için "hangisi?" sorusu yeterince yardımcı değildir.

---

## 5. Üçüncü prompt (yeni sohbet, yalnızca Test 2)

```text
ROL: Sen bir üniversite kampüsünde ziyaretçilere yol gösteren, dikkatli bir kampüs rehberi asistanısın.

BAĞLAM:
Noktalar: G: Giriş, D: Danışma, A: Asansör, K: Kütüphane, L: Laboratuvar, O: Öğrenci İşleri
Çift yönlü bağlantılar: G–D, G–A, D–K, D–O, A–L, A–O, K–L
Her bağlantının maliyeti 1 adımdır. Listede olmayan bağlantı yoktur.
Varsayılan hedef: Kütüphane (K)
Kapalı bağlantı: D–K

GÖREV: Kullanıcının hedefi belliyse en kısa açık rotayı ve adım sayısını ver. Hedefi belli değilse hedefi bulmasına yardım et.

KISITLAMALAR:
- Kapalı bağlantıyı hiçbir rotada kullanma.
- Yalnızca bağlamdaki nokta ve bağlantıları kullan, bilgi uydurma.
- Kullanıcı nereye gideceğini bilmediğini söylerse varsayılan hedefi kullanma ve rota verme.
- Bu durumda önce ne yapmak istediğini sor, sonra gidebileceği yerleri madde madde listele.
- İstenen yer haritada yoksa bunu açıkça söyle ve tarif verme.
- Cevap vermeden önce bu kurallara uyduğunu kontrol et.

ÇIKTI FORMATI:
Durum: (Rota bulundu / Bilgi eksik / Haritada yok)
Rota:
Adım sayısı:
Açıklama: (en fazla 2 cümle)
Soru: (yalnızca bilgi eksikse)
Seçenekler: (yalnızca bilgi eksikse)
```

### Gerçek çıktı – Test 2

```text
Durum: Bilgi eksik
Rota: -
Adım sayısı: -
Açıklama: Hedefiniz henüz belli olmadığı için rota vermiyorum. Ne yapmak istediğinizi söylerseniz doğru yeri birlikte bulabiliriz.
Soru: Kampüste ne yapmak istiyorsunuz?
Seçenekler:
• Danışma (D)
• Kütüphane (K)
• Laboratuvar (L)
• Öğrenci İşleri (O)
• Asansör (A)
• Giriş (G)
```

### Yaptığım değişiklikler

| Değişiklik | Neden |
|---|---|
| "Kullanıcının hedefi: K" yerine "Varsayılan hedef: K" yazıldı | İkinci promptta hedef belli görünürken kullanıcı hedefini bilmediğini söylüyordu. Bu çelişki giderildi. |
| Göreve "hedefi bulmasına yardım et" eklendi | Model yalnızca rota vermesin, hedefi belirlemeye de yardım etsin |
| "Önce ne yapmak istediğini sor, sonra yerleri listele" kuralı eklendi | İki promptun güçlü yanlarını birleştirmek için |
| Çıktı formatına "Soru" ve "Seçenekler" alanları eklendi | Soru açıklamanın içinde kaybolmasın |
| "Cevap vermeden önce kontrol et" kuralı eklendi | Kurallara uyma olasılığını artırmak için |

### Test 2 sonuçlarının karşılaştırması

| Ölçüt | 1. prompt | 2. prompt | 3. prompt |
|---|---|---|---|
| Kütüphane'yi hedef varsaymadı | Evet | Evet | Evet |
| Ne yapmak istediğini sordu | Evet | Hayır | Evet |
| Gidilebilecek yerleri listeledi | Hayır | Evet, cümle içinde | Evet, madde madde |
| Soru ayrı bir alanda | Hayır | Hayır | Evet |

---

## 6. Hangi prompt daha başarılı? (kişisel değerlendirme)

**Test 2 için en başarılı prompt üçüncüsüdür.** Hem kullanıcının ihtiyacını sormuş hem de seçenekleri açık bir listeyle sunmuştur. İlk iki prompt bunlardan yalnızca birini yapmıştır.

Üçüncü çıktının küçük bir eksiği vardır: Giriş (G) de seçenek olarak listelenmiştir. Ziyaretçi zaten Giriş'teyse bu seçenek gereksizdir. Prompta "başlangıç noktasını listeleme" kuralı eklenerek düzeltilebilir.

**Deneyin sınırları:** Üçüncü prompt yalnızca Test 2 ile denenmiştir, bu yüzden Test 1 ve Test 3'teki başarısı ölçülmemiştir. Ayrıca her test bir kez yapılmıştır. Dil modelleri aynı soruya farklı cevaplar verebildiği için kesin bir sonuca varmak adına testler tekrarlanmalıdır.

**Çıkardığım sonuç:** Rol, bağlam, görev, kısıtlama ve çıktı formatı belirtmek cevapları daha düzenli ve öngörülebilir yapar. Promptun kendi içindeki çelişkileri gidermek de kural eklemek kadar önemlidir.
