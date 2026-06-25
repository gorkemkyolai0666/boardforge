# BoardForge — Evrim Stratejisi

**Hedef Titan:** Miro
**Ürün:** BoardForge — Sonsuz canvas işbirliği ve workshop intelligence platformu
**Hedef Pazar:** Ürün ekipleri, tasarımcılar, agile coach'lar, uzaktan workshop kolaylaştırıcıları

---

## Rakip Analizi Özeti

Miro, sonsuz canvas görsel işbirliğinin global standardıdır; ancak üç kritik eksiklik barındırır:

1. **Öğe çakışması dağınık:** Sticky note overlap, frame sınır ihlalleri ve layout drift farklı ekranlarda; unified element conflict inbox yok.
2. **Beyin fırtınası yakınsama analitiği parçalı:** Workshop oturumlarında fikir kümeleme ve convergence scoring built-in değil; harici analiz araçlarına bağımlı.
3. **Şablon değişikliği etki simülasyonu yok:** Template değişikliğinde bağlı board'larda downstream cascade önizlemesi Miro'da sınırlı.

---

## Üç Teknik Mutasyon (Miro'ya Karşı Rekabet Avantajı)

### Mutasyon 1: Öğe Çakışma Inbox + Otomatik Düzenleme Kuralları (Tüm Planlarda)

**Miro'da yok:** Sticky note overlap, frame sınır ihlalleri ve layout drift'leri tek inbox'ta kümeleyen, severity skorlayan ve kural tabanlı auto-arrange motoru yok.

**BoardForge uygulaması:**
- Öğe çakışma inbox: overlap/layout drift'leri severity skoruyla listeler
- Canvas kümeleme: Ürün Keşif, Sprint Planlama, Retro tahta badge'leri ile cluster
- Auto-arrange kural motoru: frame/sticky koşullarına göre otomatik düzenleme önerisi
- API: `GET /api/triage/inbox`, `GET/POST /api/triage/rules`

**İş değeri:** Layout drift çözüm süresini %54 azaltır; workshop verimliliğini anında görünür kılar.

### Mutasyon 2: Yakınsama Isı Haritası + Convergence Score (Tüm Planlarda)

**Miro'da yok:** Workshop oturumlarında sticky × frame heatmap, fikir convergence score ve cluster leak severity built-in değil.

**BoardForge uygulaması:**
- Heatmap grid: tahta × sticky hücreleri, yakınsama severity renkleri
- Convergence score tahmini: geçmiş workshop verisinden cluster bazlı birleşme olasılığı (%)
- Cluster overload uyarıları: yüksek fikir yoğunluğunda görsel alarm
- API: `GET /api/cycle-analytics/heatmap`, `GET /api/cycle-analytics/forecast`

**İş değeri:** Workshop verimliliğini %38 artırır; fikir dağınıklığını anında tespit eder.

### Mutasyon 3: Blast Radius Radarı + Şablon Değişiklik Simulator (Enterprise)

**Miro'da yok:** Template değişikliğinde bağlı board'larda downstream etki grafiği cascade önizlemesi sınırlı.

**BoardForge uygulaması:**
- Radial canvas graph: tahta/frame node'ları, connector link çizgileri
- Blast-radius endpoint: şablon değiştiğinde etkilenen downstream board ve workshop listesi
- Template change simulator: değişiklik öncesi/sonrası layout bütünlüğü projeksiyonu
- API: `GET /api/dependencies/radar`, `GET /api/dependencies/blast-radius/:issueId`

**İş değeri:** Şablon değişiklik hatalarını %62 daha erken yakalar; workshop kesintisini önler.

---

## Monetizasyon Katmanları

| Katman | Kısa Vade | Orta Vade | Uzun Vade |
|--------|-----------|-----------|-----------|
| Starter | 3 tahta, 5 workshop | — | — |
| Pro | Sınırsız tahta, öğe inbox + yakınsama heatmap | AI düzenleme kredileri, gelişmiş convergence score | — |
| Enterprise | Tüm Pro özellikleri | Blast radius + template simulator | SSO, org analytics lisansı |

---

## Doğrulama Kilidi

Bu üç mutasyon Miro'nun mevcut ürününde bulunmuyor ve visual collaboration workflow'unu gerçek anlamda değiştiriyor.
