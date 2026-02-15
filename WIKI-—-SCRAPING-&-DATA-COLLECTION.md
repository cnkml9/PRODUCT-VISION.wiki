# 📘 WIKI — SCRAPING & DATA COLLECTION
Proje: MarketPulse TR  
Amaç: Trendyol Marketplace Veri Toplama Altyapısı  
Durum: Production-Ready Final  
Kapsam: MVP + Scale Hazırlığı  

---

## 1. Amaç ve Stratejik Yaklaşım

MarketPulse TR scraping sistemi brute-force bir crawler değildir.

Amaçlar:

- Marketplace’i sürekli gözlemlemek
- Günlük snapshot üretmek
- Fiyat ve stok değişimini yakalamak
- Intelligence engine’i beslemek
- Minimum block riskiyle sürdürülebilir çalışmak

Temel prensipler:

- Full site crawl yok
- Incremental crawl var
- Değişim odaklı veri toplama
- Snapshot-first mimari
- Event-based history üretimi
- Distributed worker yapısı

---

## 2. Yüksek Seviye Mimari

Scraping sistemi aşağıdaki bileşenlerden oluşur:

1. Scheduler
2. Crawl Queue
3. Worker Cluster
4. Raw Data Storage
5. Parser
6. Normalizer
7. Snapshot & Event Generator

Veri akışı:

Scheduler  
→ Queue  
→ Worker  
→ Raw Storage  
→ Parser  
→ Normalizer  
→ Database  
→ Snapshot Tables  
→ Event Tables  

---

## 3. Crawl Türleri

Sistem üç ana crawl tipi kullanır.

---

### 3.1 Category Discovery Crawl

**Amaç:**

- Yeni ürünleri keşfetmek
- Yeni satıcıları tespit etmek
- Kaybolan ürünleri işaretlemek

**Kaynak:**

- Trendyol kategori liste sayfaları

**İş Akışı:**

1. Scheduler kategori seçer.
2. Worker kategori sayfasını çeker.
3. Ürün linkleri parse edilir.
4. external_product_id çıkarılır.
5. DB kontrolü yapılır:
   - Yoksa PRODUCT crawl job oluşturulur.
   - Varsa last_seen_at güncellenir.

**Sayfalama Stratejisi:**

- İlk 3–5 sayfa her crawl’da
- Derin sayfalar haftalık
- Büyük kategoriler segmentlenir

**Frekans:**

| Kategori Tipi | Frekans |
|--------------|---------|
| Yüksek hacim | 2–4 saat |
| Orta hacim | 6 saat |
| Düşük hacim | 12–24 saat |

---

### 3.2 Product Detail Crawl

**Amaç:**

- Offer listesi almak
- Fiyat bilgisi
- İndirimli fiyat
- Stok
- Buybox durumu
- Satıcı rating bilgisi

**İş Akışı:**

1. Worker queue’dan PRODUCT job alır.
2. Proxy atanır.
3. HTTP request yapılır.
4. HTML veya JSON response alınır.
5. Offer listesi parse edilir.
6. Normalize süreci başlatılır.

**Parse Edilen Alanlar:**

- external_product_id
- seller_external_id
- seller_name
- price
- discounted_price
- stock
- cargo_price
- buybox_flag
- rating
- rating_count

---

### 3.3 Offer State Tracking

**Amaç:**

- Günlük snapshot üretmek
- Değişim event’lerini oluşturmak

**İş Akışı:**

1. Offer DB’de var mı kontrol edilir.
2. Yoksa Offer kaydı oluşturulur.
3. Son snapshot alınır.
4. Yeni veriyle karşılaştırılır.
5. Değişim varsa event üretilir.
6. Günlük snapshot insert edilir.

---

## 4. Scheduler Tasarımı

Scheduler basit cron değildir.

Her ürün için dinamik öncelik skoru hesaplanır.

### 4.1 Öncelik Skoru

priority_score hesabı:

- price_volatility
- stock_change_rate
- seller_count
- recency_factor

Skor yüksek olan ürünler daha sık crawl edilir.

---

### 4.2 Scheduler Döngüsü

Her 5 dakikada:

1. Crawl edilmesi gereken ürünleri seç.
2. Öncelik skoruna göre sırala.
3. Rate limit kontrolü yap.
4. Queue’ya job gönder.

---

## 5. Queue Sistemi

Queue DB üzerinde tutulmaz.

Redis veya RabbitMQ kullanılır.

**Job Yapısı:**

- job_id
- type (CATEGORY | PRODUCT)
- marketplace_id
- target_id
- priority (1–10)
- retry_count
- scheduled_at

**Retry Politikası:**

- 1. hata → 2 dk
- 2. hata → 10 dk
- 3. hata → 1 saat
- 5 hata → Dead Letter Queue

---

## 6. Worker Mimarisi

Worker stateless çalışır.

Her worker şu adımları izler:

1. Queue’dan job alır
2. Proxy seçer
3. Request atar
4. Raw response kaydeder
5. Parse eder
6. Normalize eder
7. DB transaction başlatır
8. Snapshot üretir
9. Commit eder

---

## 7. Proxy ve Anti-Block Stratejisi

**Proxy Tipi:**

- Residential proxy önerilir
- Datacenter proxy yüksek risklidir

**IP Rotasyonu:**

- Session bazlı IP kullanımı
- Aynı kategori crawl → aynı IP
- Farklı ürün crawl → farklı IP

**Request Pattern:**

- 2–7 saniye random delay
- Header rotation
- Accept-Language random
- Gerçekçi referer

---

## 8. Raw Data Storage

Ham veri DB’ye direkt yazılmaz.

**Amaçlar:**

- Parser hatalarında reprocess
- Audit
- ML training

**Depolama:**

- Object storage (S3 benzeri)

Path formatı:

marketplace/YYYY/MM/DD/product_id.json

Retention:

- 30–90 gün

---

## 9. Parser ve Normalizer

**Parser:**

- HTML → structured object
- Price parse
- Stock parse
- Seller extract

**Normalizer:**

- Seller duplicate kontrolü
- Brand eşleme
- Numeric dönüşüm
- Currency normalize
- Bozuk veri filtreleme

---

## 10. Snapshot ve Event Üretimi

**Adımlar:**

1. Son snapshot alınır
2. Yeni veriyle karşılaştırılır
3. Price değiştiyse PriceChangeEvent
4. Stock değiştiyse StockChangeEvent
5. OfferDailySnapshot insert edilir

**Idempotency:**

- (offer_id, snapshot_date) unique constraint

---

## 11. Data Validation ve Anomali Kontrolü

**Price Guard:**

- price <= 0 reddedilir
- %80+ ani düşüş flaglenir

**Stock Guard:**

- Negatif stok reddedilir
- Gerçekçi olmayan ani düşüşler flaglenir

Anormal veriler DataQualityFlag tablosuna yazılır.

---

## 12. Performans Stratejisi

- Batch insert (100’lük)
- Tek transaction
- OfferDailySnapshot aylık partition

---

## 13. Ölçek Planı

**MVP:**

- 1 scheduler
- 2–3 worker
- 20 proxy
- ~50k ürün

**Faz 2:**

- 10+ worker
- Adaptive crawl
- ~200k ürün

**Faz 3:**

- Distributed cluster
- Multi marketplace
- ML crawl frequency

---

## 14. Failure Senaryoları

| Problem | Çözüm |
|-------|------|
| 429 | Global throttle |
| CAPTCHA | IP rotate |
| HTML değişti | Parser versioning |
| Proxy öldü | Health check |
| DB timeout | Retry + DLQ |

---

## 15. Intelligence Entegrasyonu

Scraping sistemi:

- Volatility skorlarını alır
- Crawl frekansını dinamik ayarlar
- Kategori yoğunluğunu dikkate alır

Sistem zamanla self-optimizing hale gelir.

---

## Sonuç

Bu scraping altyapısı:

- Product Vision ile uyumlu
- Database design ile birebir entegre
- Günlük snapshot garantili
- Event-based history üreten
- Block riskini minimize eden
- 100M+ veri ölçeklenebilir
- Multi-platform hazır

---
