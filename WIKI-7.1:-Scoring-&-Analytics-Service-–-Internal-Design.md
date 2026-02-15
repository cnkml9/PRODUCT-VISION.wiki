# 📘 WIKI 7.1: Scoring & Analytics Service – Internal Design

**MarketPulse Intelligence Core – Backend İç Yapısı**

Bu doküman:

* MarketScore nasıl hesaplanır?
* Trend nasıl belirlenir?
* Sentiment backend’de nasıl işlenir?
* Snapshot & aggregation nasıl çalışır?
* Recalculation nasıl tetiklenir?
* Performans nasıl korunur?

sorularının teknik cevabıdır.

---

# 1️⃣ Servisin Sistemdeki Konumu

Scoring & Analytics Service:

* Intelligence Engine’den gelen işlenmiş veriyi alır
* Hesaplama yapar
* Snapshot üretir
* Read model günceller
* Event publish eder
* Cache invalidate eder

Akış:

```
Raw Data → Intelligence Processing → DB
                               ↓
                       Scoring Service
                               ↓
                     Snapshot / Read Model
                               ↓
                           API Layer
```

---

# 2️⃣ Service Mimarisi

Modüler monolith içinde ayrı bir modül:

```
Application/
 ├── Scoring/
 ├── Analytics/
 ├── TrendDetection/
```

Her modül:

* Commands
* Queries
* Handlers
* Calculator classes
* Policy classes

içerir.

---

# 3️⃣ MarketScore Hesaplama Motoru

## 3.1 Score Bileşenleri

```
MarketScore =
    TrendScore * W1 +
    SentimentScore * W2 +
    SalesMomentum * W3 +
    PriceCompetitiveness * W4 +
    StabilityFactor * W5
```

W1–W5 admin panelden değiştirilebilir.

---

## 3.2 Score Calculation Flow

```
Product
   ↓
Load Metrics
   ↓
Apply Weight Config
   ↓
Normalize Values (0–100)
   ↓
Weighted Sum
   ↓
Clamp (0–100)
   ↓
Save
```

---

## 3.3 Normalize Stratejisi

Her metrik farklı scale’de olabilir.

Örnek:

* TrendScore: -1 ile +1 arası
* Sentiment: 0–1 arası
* SalesMomentum: 0–500 arası

Normalize:

```
normalized = (value - min) / (max - min) * 100
```

Min/max dynamic olabilir (category bazlı).

---

# 4️⃣ Trend Detection Engine (Backend İç Tasarım)

Trend detection intelligence tarafından sinyal üretir ama backend doğrular.

---

## 4.1 Trend Signal Türleri

```
TRENDING_UP
TRENDING_DOWN
SPIKE
VOLATILE
STABLE
```

---

## 4.2 Trend Skoru Hesabı

Girdiler:

* 7 günlük review growth
* 7 günlük price change
* Rank movement
* Sentiment delta

Örnek:

```
trendScore =
  (reviewGrowthRate * 0.4) +
  (rankChangeImpact * 0.3) +
  (sentimentDelta * 0.2) +
  (priceDropImpact * 0.1)
```

---

## 4.3 Zaman Serisi İşleme

Trend modülü:

* Son 30 gün verisini alır
* Rolling average hesaplar
* Z-score ile anomaly tespit eder

Anomaly threshold aşılırsa:

```
TrendDetectedEvent publish edilir.
```

---

# 5️⃣ Sentiment Backend İşleme

Sentiment NLP katmanda üretilir ama backend aggregate eder.

---

## 5.1 Sentiment Aggregate

Tablo:

```
product_sentiment_snapshot
```

Alanlar:

* PositiveRatio
* NegativeRatio
* NeutralRatio
* LastUpdated

---

## 5.2 Weighted Sentiment

Yeni yorumlar daha fazla ağırlık alabilir:

```
weight = 1 / (days_since_comment + 1)
```

Bu:

→ Güncel sentiment’i öne çıkarır.

---

# 6️⃣ Sales Momentum Hesaplama

Satış datası varsa:

```
momentum =
  (currentWeekSales - previousWeekSales) / previousWeekSales
```

Sales datası yoksa:

→ Review growth proxy olarak kullanılır.

---

# 7️⃣ Stability Factor

Amaç:

Volatile ürünleri cezalandırmak.

Hesap:

* Price variance
* Score variance
* Sentiment variance

Variance yüksekse:

```
StabilityFactor düşürülür.
```

---

# 8️⃣ Snapshot / Read Model Üretimi

Frontend doğrudan raw tabloları okumaz.

---

## 8.1 Snapshot Güncelleme

Worker her 15 dakikada:

```
RebuildProductAnalyticsSnapshot()
```

Yapar.

Snapshot tablo:

```
product_analytics_snapshot
```

İçerir:

* MarketScore
* TrendLabel
* SentimentRatio
* CategoryRank
* LastUpdated

---

## 8.2 Partial Update

Tam rebuild yerine:

Sadece değişen ürünler güncellenebilir.

Event-driven incremental update daha performanslıdır.

---

# 9️⃣ Recalculation Mekanizması

---

## 9.1 Tetikleyiciler

* Yeni scrape geldi
* Admin weight değiştirdi
* Trend detected
* Manual trigger

---

## 9.2 Flow

```
Event Receive
   ↓
Load Product
   ↓
Recalculate Metrics
   ↓
Update Product
   ↓
Update Snapshot
   ↓
Invalidate Cache
   ↓
Publish ScoreUpdatedEvent
```

---

# 🔟 Performans Stratejisi

---

## 10.1 Batch Recalculation

Tek tek değil:

```
Update 500 products per batch
```

Transaction boyutu kontrol edilir.

---

## 10.2 Parallel Processing

CPU-bound hesaplar:

```
Parallel.ForEach
```

Ama DB yazımı sequential olabilir.

---

## 10.3 Query Optimization

Score hesaplanırken:

* Projection kullanılır
* Gereksiz navigation property yüklenmez

---

# 1️⃣1️⃣ Idempotency

Event iki kez gelirse:

* Aynı recalculation tekrar yapılabilir
* Ama veri bozulmamalı

RowVersion + lastProcessedEventId tutulabilir.

---

# 1️⃣2️⃣ Versioned Scoring

Scoring algoritması değişirse:

```
score_version = v2
```

Eski skorlar saklanabilir.

Bu:

* A/B test
* Model kıyaslama
* Geri dönüş imkanı

sağlar.

---

# 1️⃣3️⃣ Observability

Scoring özel log:

```
ProductId
OldScore
NewScore
Delta
DurationMs
```

Slow scoring tespit edilebilir.

---

# 🎯 Sonuç

Scoring & Analytics Service:

* Deterministic
* Event-driven
* Snapshot optimized
* Cache-aware
* Versionable
* Scalable
* Production-grade

Bu sistem MarketPulse’un gerçek “zeka motoru”dur.

---
