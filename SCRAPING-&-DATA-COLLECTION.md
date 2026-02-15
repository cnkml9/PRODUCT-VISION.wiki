---

# 📘 MARKETPULSE TR

# SCRAPING & DATA COLLECTION – PRODUCTION SPEC (FINAL)

---

# 0️⃣ STRATEJİK PRENSİP

Bizim hedefimiz:

> Trendyol’u brute force crawl etmek değil.
> Akıllı, incremental, düşük footprint’li veri toplamak.

Temel prensipler:

* Full crawl yok
* Incremental crawl var
* Offer bazlı takip var
* Günlük snapshot garanti
* Sistem distributed olacak

---

# 1️⃣ CRAWL MİMARİSİ

## 1.1 Crawl Katmanları

Sistem 3 seviyede crawl yapar:

### Level 1 – Category Discovery

Amaç: Yeni ürünleri keşfetmek.

* Kategori liste sayfaları
* Sayfalama
* Yeni ürün tespiti
* Yeni seller tespiti

Frekans:

* Büyük kategoriler: 2–4 saatte bir
* Küçük kategoriler: 12 saatte bir

---

### Level 2 – Product Detail Crawl

Amaç:

* Offer listesi almak
* Fiyat
* Stok
* Buybox

Frekans:

* Aktif ürünler: 24 saatte 1
* Volatil ürünler: 6–12 saatte 1
* Yeni ürün: İlk 7 gün sık crawl

---

### Level 3 – Offer State Tracking

Amaç:

* Snapshot oluşturmak
* PriceChangeEvent tetiklemek
* StockChangeEvent üretmek

Bu katman snapshot generation’ı besler.

---

# 2️⃣ SİSTEM AKIŞI (HIGH LEVEL FLOW)

```
Scheduler
   ↓
Crawl Queue
   ↓
Worker (Scraper)
   ↓
Raw Data Store
   ↓
Parser
   ↓
Normalizer
   ↓
DB (Core + Snapshot)
   ↓
Event Generator
```

---

# 3️⃣ QUEUE SİSTEMİ

Queue DB üzerinde tutulmaz.

Redis veya RabbitMQ kullanılır.

---

## 3.1 CrawlQueue Modeli

Job formatı:

```json
{
  "type": "CATEGORY" | "PRODUCT",
  "marketplace_id": 1,
  "target_id": "external_id",
  "priority": 1-10,
  "scheduled_at": "timestamp",
  "retry_count": 0
}
```

Priority logic:

* Yeni ürün → 9
* Volatil ürün → 8
* Normal ürün → 5
* Low activity → 2

---

# 4️⃣ PROXY STRATEJİSİ

## 4.1 Proxy Tipi

Datacenter proxy değil.
Residential veya ISP proxy.

Sebep:
Marketplace fingerprint kontrol eder.

---

## 4.2 IP Rotasyonu

* Her request farklı IP değil
* Session bazlı rotation
* Aynı kategori crawl’u aynı IP ile

---

## 4.3 Proxy Havuzu

Minimum başlangıç:

* 20–50 IP

Scale:

* 100+ IP

---

# 5️⃣ RATE LIMIT MODELİ

Hedef:

> İnsan davranışı simülasyonu

## 5.1 Delay Strategy

* Random delay: 2–7 saniye
* Scroll simülasyonu
* Header randomization

---

## 5.2 Dynamic Throttling

Eğer:

* 429 artarsa
* CAPTCHA tespit edilirse

→ Global throttle devreye girer

---

# 6️⃣ SNAPSHOT GENERATION FLOW

Snapshot doğrudan scrape sonrası yazılmaz.

Adımlar:

1. Scrape → Raw JSON
2. Normalize → internal model
3. Compare with last snapshot
4. Eğer değişim varsa:

   * PriceChangeEvent
   * StockChangeEvent
5. OfferDailySnapshot insert
6. ProductDailySnapshot recalc
7. CategoryDailyMetrics update

---

# 7️⃣ DATA VALIDATION

Çok kritik.

---

## 7.1 Price Validation

Reject if:

* Price = 0
* Price < cost threshold
* %90+ düşüş (manual flag)

---

## 7.2 Stock Validation

Reject if:

* Negative stock
* 10k → 0 jump (anomaly)

---

## 7.3 Duplicate Check

* Same offer_id
* Same snapshot_date
* Unique constraint ile garanti

---

# 8️⃣ FAILURE HANDLING

## 8.1 Retry Policy

* 1st fail → 2 dk sonra
* 2nd fail → 10 dk sonra
* 3rd fail → 1 saat sonra
* 5 fail → manual review

---

## 8.2 Dead Letter Queue

Retry limiti aşan işler DLQ’ya düşer.

---

# 9️⃣ ANTI-BLOCK STRATEJİ

## 9.1 Fingerprint Control

* Random User-Agent
* Real browser headers
* Accept-Language rotation

---

## 9.2 Headless Browser?

Default:
HTTP scraping

Fallback:
Playwright (zor ürünler için)

Headless sadece:

* JS render zorunluysa

---

## 9.3 Crawl Pattern Randomization

Kategori sırası random.
Saat pattern random.

---

# 🔟 RAW DATA STORAGE

Raw JSON saklanmalı mı?

Evet.

Sebep:

* Parser hatası varsa reprocess edilir
* Data audit yapılır
* ML için ham veri saklanır

Storage:

* S3 benzeri object storage
* 30–90 gün retention

---

# 1️⃣1️⃣ SCHEDULER TASARIMI

Cron değil.

Dynamic scheduler.

---

## 11.1 Scoring Model

Her ürün için:

```
score =
  price_volatility * 0.4 +
  stock_change_rate * 0.3 +
  seller_count * 0.2 +
  recency_factor * 0.1
```

Score yüksek → daha sık crawl.

---

# 1️⃣2️⃣ INTELLIGENCE İLE ENTEGRASYON

Scraping sistemi:

* Intelligence layer’dan volatility alır
* Ona göre crawl frequency değişir

Yani sistem self-optimizing olur.

---

# 1️⃣3️⃣ MVP VS SCALE

## MVP

* Tek worker
* 20 proxy
* Günlük snapshot

## Faz 2

* Distributed workers
* Partitioned snapshot
* Adaptive crawl

## Faz 3

* Multi-marketplace
* Crawl cluster
* ML crawl frequency

---

# 1️⃣4️⃣ EN BÜYÜK RİSK

1. IP ban
2. HTML değişimi
3. CAPTCHA
4. Legal risk

Bu yüzden:

* Crawl footprint düşük tutulacak
* Full site taraması yapılmayacak
* Kategori önceliklendirme yapılacak

---

# 🎯 SONUÇ

Bu sistem:

✔ Wiki ile uyumlu
✔ Marketplace intelligence modeline uygun
✔ Daily snapshot garantili
✔ Block-resistant
✔ 100M+ scale hazır
✔ Intelligence engine’i besler

---