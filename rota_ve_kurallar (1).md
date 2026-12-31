# Görev 1 – Rota ve Karar Kuralları

**Grup:** Çift  |  **Başlangıç:** Giriş (G)  |  **Hedef:** Kütüphane (K)  |  **Kapalı bağlantı:** D – K

## 1. Kampüs haritası

Noktalar: G (Giriş), D (Danışma), A (Asansör), K (Kütüphane), L (Laboratuvar), O (Öğrenci İşleri)

```mermaid
graph LR
    G --- D
    G --- A
    D -. kapalı .- K
    D --- O
    A --- L
    A --- O
    K --- L
```

Bağlantılar çift yönlüdür ve her birinin maliyeti 1 adımdır.

| Nokta | Komşuları (tüm bağlantılar açık) | Komşuları (D – K kapalı) |
|---|---|---|
| G | D, A | D, A |
| D | G, K, O | G, O |
| A | G, L, O | G, L, O |
| K | D, L | L |
| L | A, K | A, K |
| O | D, A | D, A |

## 2. Tüm bağlantılar açıkken en kısa rota

G ile K arasında doğrudan bağlantı yoktur, bu yüzden 1 adımda ulaşılamaz. Noktalar tekrar edilmeden gidilebilecek bütün rotalar:

| Rota | Adım sayısı |
|---|---|
| **G → D → K** | **2 (en kısa)** |
| G → A → L → K | 3 |
| G → A → O → D → K | 4 |
| G → D → O → A → L → K | 5 |

**Sonuç: Giriş → Danışma → Kütüphane, 2 adım.**
Hesap: G–D (1) + D–K (1) = 2

## 3. D – K kapalıyken alternatif en kısa rota

D – K kapanınca Kütüphane'ye yalnızca Laboratuvar üzerinden girilebilir. Bu durumda L'ye de yalnızca A'dan ulaşılır. Kalan rotalar:

| Rota | Adım sayısı |
|---|---|
| **G → A → L → K** | **3 (en kısa)** |
| G → D → O → A → L → K | 5 |

**Sonuç: Giriş → Asansör → Laboratuvar → Kütüphane, 3 adım.**
Hesap: G–A (1) + A–L (1) + L–K (1) = 3

## 4. İki rotanın karşılaştırması

| Durum | Rota | Adım |
|---|---|---|
| Tüm bağlantılar açık | G → D → K | 2 |
| D – K kapalı | G → A → L → K | 3 |

Kapalı bağlantı, yolu 1 adım uzatır.

## 5. BFS ve DFS karşılaştırması

**BFS (Genişlik Öncelikli Arama)** noktaları başlangıca uzaklıklarına göre katman katman gezer. D – K kapalıyken:

| Katman | Ulaşılan noktalar |
|---|---|
| 0 | G |
| 1 | D, A |
| 2 | O, L |
| 3 | **K (hedef bulundu)** |

**DFS (Derinlik Öncelikli Arama)** bir yolu sonuna kadar izler, tıkanırsa geri döner. Bulduğu ilk yol komşuların sırasına bağlıdır:

| Durum | Komşu sırası | DFS'in bulduğu ilk rota | En kısa mı? |
|---|---|---|---|
| Tüm bağlantılar açık | Alfabetik (önce A) | G → A → L → K (3 adım) | Hayır, en kısası 2 |
| D – K kapalı | Listedeki sıra (önce D) | G → D → O → A → L → K (5 adım) | Hayır, en kısası 3 |

| Ölçüt | BFS | DFS |
|---|---|---|
| Gezme şekli | Katman katman | Bir dalı sonuna kadar |
| Veri yapısı | Kuyruk (FIFO) | Yığın (LIFO) / özyineleme |
| En kısa yol garantisi | Var (maliyetler eşitse) | Yok |
| Zaman karmaşıklığı | O(V + E) | O(V + E) |
| Bellek | Geniş graflarda daha fazla | Genellikle daha az |

**Karar: Bu problem için BFS daha uygundur.** Bütün bağlantıların maliyeti eşit (1 adım) olduğundan, BFS'in hedefe ilk ulaştığı yol kesinlikle en kısa yoldur. DFS hedefi bulur ama ziyaretçiyi 3 yerine 5 adımlık yola gönderebilir. DFS'in bellek avantajı 6 noktalı küçük bir haritada önemsizdir. Bağlantı maliyetleri farklı olsaydı BFS yerine Dijkstra gerekirdi.

## 6. IF–THEN karar kuralları

**Kural 1 – Bağlantının kapalı olması**

```
IF   rotadaki bir bağlantı kapalıysa
THEN o bağlantıyı haritadan çıkar,
     BFS ile yeni en kısa rotayı hesapla
     ve kullanıcıya kapalı bağlantıyı, yeni rotayı ve adım sayısını bildir.
```

**Kural 2 – Kullanıcının hedef bilgisini belirtmemesi**

```
IF   kullanıcı hedefini belirtmemişse
THEN rota üretme,
     "Nereye gitmek istiyorsunuz? Danışma, Asansör, Kütüphane, Laboratuvar
     veya Öğrenci İşleri?" diye sor ve cevabı bekle.
```

## 7. Kuralların benim senaryomda çalışması

**Kural 1:** Kullanıcı Giriş'ten Kütüphane'ye gitmek ister.

1. Sistem önce G → D → K rotasını bulur.
2. D – K kapalı olduğu için IF koşulu doğru olur.
3. D – K haritadan çıkarılır ve BFS yeniden çalışır.
4. Kullanıcıya şu bilgi verilir: "Danışma – Kütüphane bağlantısı kapalı. Yeni rotanız: Giriş → Asansör → Laboratuvar → Kütüphane (3 adım)."

**Kural 2:** Kullanıcı yalnızca "Bana yol göster" der.

1. Hedef bilinmediği için IF koşulu doğru olur. Sistem tahmin yürütmez, hedefi sorar.
2. Kullanıcı "Kütüphane" derse hedef K olur.
3. Ardından Kural 1 devreye girer ve 3 adımlık rota verilir.

Kural 2 önce kontrol edilmelidir, çünkü hedef bilinmeden rota hesaplanamaz.
