# Görev 4 – Bireysel Değerlendirme

**Senaryom:** Çift grup, hedef Kütüphane (K), kapalı bağlantı D – K

## 1. Tabela tanıma işlemi için hangi makine öğrenmesi türü kullanılabilir?

**Denetimli öğrenme (supervised learning)** kullanılabilir. Problem, bir **çok sınıflı görüntü sınıflandırma** problemidir. Modele tabela fotoğrafları doğru etiketleriyle (K, L, O gibi) verilir ve model yeni bir fotoğrafın hangi sınıfa ait olduğunu tahmin etmeyi öğrenir. Görev 2'deki tabloda her örneğin gerçek sınıfının bilinmesi de etiketli veri kullanıldığını gösterir.

## 2. CNN ve aktarımlı öğrenme bu sistemde nasıl kullanılabilir?

**CNN (Evrişimli Sinir Ağı)** görüntüdeki özellikleri kendisi öğrenir. İlk katmanlar kenar ve renkleri, sonraki katmanlar harf, ok ve simgeleri yakalar. Son katman tabelanın sınıfını ve güven skorunu verir.

**Aktarımlı öğrenme (transfer learning)**, büyük bir veri setiyle önceden eğitilmiş bir modeli (örneğin ResNet veya MobileNet) kampüse uyarlamaktır:

1. Hazır modelin ilk katmanları korunur.
2. Son katman kampüsteki tabela sınıflarına göre değiştirilir.
3. Model, kampüste çekilen az sayıda etiketli fotoğrafla eğitilir.

Böylece daha az veri ve daha kısa eğitim süresi yeterli olur. Farklı ışık ve açılardan çekilmiş fotoğraflar eklemek, Örnek 2'deki gibi K–L karışıklıklarını azaltabilir.

## 3. 1966 yılında geliştirilen ELIZA ile günümüzdeki büyük dil modelleri arasındaki temel fark nedir?

ELIZA, elle yazılmış kurallarla çalışır: Cümlede anahtar kelime arar ve hazır bir kalıpla cevap verir. Büyük dil modelleri ise çok büyük metin verilerinden dil örüntülerini öğrenir ve cevabı bağlama göre kendisi üretir.

| Özellik | ELIZA | Büyük dil modelleri |
|---|---|---|
| Yöntem | Anahtar kelime ve kalıp eşleştirme | Veriden öğrenen sinir ağları (Transformer) |
| Cevap | Hazır şablon | Bağlama göre yeni metin |
| Esneklik | Kural dışına çıkamaz | Farklı ifadeleri işleyebilir |
| Başlıca risk | Anlamsız veya tekrar eden cevap | İkna edici ama yanlış bilgi (halüsinasyon) |

ELIZA, "Kütüphaneye giden yol kapalı" cümlesinden yeni bir rota çıkaramazdı. Deneylerimde kullandığım model ise haritayı ve kapalı bağlantıyı birlikte değerlendirip G → A → L → K rotasını verdi.

## 4. Kampüs rehberinde hangi durumlarda kural tabanlı sistemler tercih edilebilir?

Kuralların açık olduğu ve sonucun her seferinde aynı çıkması gereken durumlarda tercih edilir:

- Kapalı bağlantıyı rotadan çıkarmak
- BFS ile en kısa rotayı hesaplamak
- Hedef belirtilmemişse soru sormak
- Haritada olmayan yer için "bulunmuyor" demek
- Güven skoru %80'in altındaysa insan kontrolüne göndermek
- Acil durumda sabit tahliye yolunu göstermek

En uygun çözüm **hibrit** yapıdır: Dil modeli kullanıcının ne istediğini anlar, rotayı ise kural tabanlı sistem hesaplar.

## 5. Yapay zekânın yanlış yönlendirme yapması nasıl önlenebilir?

- Rotayı dil modeline tahmin ettirmek yerine BFS ile hesaplamak
- Verilen rotadaki her bağlantının haritada olduğunu ve açık olduğunu otomatik kontrol etmek
- Haritayı ve kapalı bağlantıları güncel tutmak
- Prompta "yalnızca verilen bilgileri kullan, bilgi uydurma" kısıtlaması eklemek
- Belirsiz isteklerde önce soru sormak
- Düşük güvenli tahminleri insana göndermek ve eşiği test verisiyle ayarlamak
- Kullanıcıların hatalı yönlendirmeyi bildirebileceği bir düğme eklemek

## 6. Kullanıcıların kişisel verilerini korumak için hangi önlemler alınmalıdır?

- **Az veri toplamak:** Rota için ad, öğrenci numarası veya telefon istenmemelidir. Başlangıç ve hedef yeterlidir.
- **Bilgilendirme ve izin:** Hangi verinin neden işlendiği KVKK'ya uygun şekilde açıklanmalı, gereken durumlarda açık rıza alınmalıdır.
- **Konum gizliliği:** Konum geçmişi gerekmedikçe saklanmamalıdır.
- **Fotoğraflar:** Tabela fotoğraflarındaki yüzler bulanıklaştırılmalı, işlem bitince fotoğraf silinmelidir.
- **Güvenlik:** Veriler şifrelenmeli ve yalnızca yetkili kişiler erişebilmelidir.
- **Saklama süresi:** Kayıtlar belirli bir süre sonunda silinmeli veya anonimleştirilmelidir.

## 7. Gerçekleştirdiğiniz deneylerde karşılaştığınız en önemli hata nedir?

Prompt deneylerinde yanlış rota veya uydurma bilgi görmedim. En önemli **eksiklik**, basit promptla yapılan 2. testte ortaya çıktı. Model hedefi sordu ama haritada gidilebilecek yerleri listelemedi. Nereye gideceğini bilmeyen biri için seçenekleri görmek önemlidir. Yapılandırılmış promptta model beş noktayı seçenek olarak sundu.

Tabela tanıma modelindeki en önemli **hata** ise Örnek 2'dir. Model, Laboratuvar tabelasını %84 güvenle Kütüphane sanmıştır. Güven skoru eşiğin üzerinde olduğu için bu hata insan kontrolüne de gitmemiştir.

## 8. Sistem hangi durumlarda insan kontrolüne ihtiyaç duyar?

- Güven skoru %80'in altında olduğunda (Örnek 4 ve 6)
- Birbirine karışan sınıflarda, güven yüksek olsa bile örnekleme ile kontrol yapılırken (Örnek 2)
- Yeni bir bağlantı kapandığında veya harita değiştiğinde
- Hedefe giden açık yol kalmadığında
- Kullanıcı soruya rağmen hedefini belirleyemediğinde (Danışma görevlisine yönlendirme)
- Acil durumlarda, sağlık sorunlarında ve engelli ziyaretçilerin erişilebilir rota ihtiyacında
- Kullanıcı yanlış yönlendirildiğini bildirdiğinde

## Genel değerlendirmem

Bu senaryoda yapay zekâ, kullanıcının isteğini anlamada ve açıklama yapmada başarılıdır. Ancak rota hesabı kurallarla doğrulanmalı, riskli kararlar insana bırakılmalıdır. Güvenilir bir kampüs rehberi için dil modeli, kural tabanlı sistem ve insan kontrolü birlikte kullanılmalıdır.
