---

# 📘 MARKETPULSE TR

# DATABASE DESIGN – PRODUCTION SPEC (FINAL)

---

# 0️⃣ TASARIM PRENSİPLERİ

Bu DB şu prensiplere göre tasarlanmıştır:

1. **Marketplace-centric**
2. **Satıcıdan bağımsız veri**
3. **Snapshot-first architecture**
4. **Event-based history**
5. **Analytics derived layer**
6. **Multi-platform future ready**
7. **Partition-friendly**
8. **OLTP + Analytics hybrid yapı**

---

# 1️⃣ DOMAIN MODEL OVERVIEW

MarketPulse şu gerçeği temsil eder:

> Marketplace → Category → Product → Seller → Offer → Daily State → Intelligence

Bu zincir kırılmaz.

---

# 2️⃣ CORE DOMAIN LAYER

Bu katman marketplace’in gerçek dünyasını temsil eder.

---

## 2.1 Marketplace

Her platform için tek kayıt.

**Amaç:** Multi-platform expansion hazırlığı.

```sql
Marketplace
- id (bigint, PK)
- name (varchar)                 -- Trendyol
- country_code (varchar)
- currency (varchar)
- timezone (varchar)
- is_active (boolean)
- created_at (timestamp)
```

Index:

* unique(name)

---

## 2.2 Category

Hiyerarşik yapı.

```sql
Category
- id (bigint, PK)
- marketplace_id (FK → Marketplace.id)
- parent_id (nullable FK → Category.id)
- name (varchar)
- level (int)
- full_path (text)
- external_category_id (varchar)
- is_leaf (boolean)
- created_at (timestamp)
```

Index:

* (marketplace_id, parent_id)
* (external_category_id)
* GIN(full_path)

Açıklama:

* full_path sorgulama performansı sağlar
* level = hiyerarşi derinliği
* is_leaf = ürün atanabilir kategori

---

## 2.3 Brand

```sql
Brand
- id (bigint, PK)
- name (varchar)
- normalized_name (varchar)
- created_at
```

Index:

* unique(normalized_name)

---

## 2.4 Product (GLOBAL PRODUCT)

Marketplace’te listelenen ürün.

```sql
Product
- id (bigint, PK)
- marketplace_id (FK)
- category_id (FK)
- brand_id (nullable FK)
- external_product_id (varchar)
- title (text)
- normalized_title (text)
- attributes_jsonb (jsonb)
- image_url (text)
- first_seen_at (timestamp)
- last_seen_at (timestamp)
- created_at (timestamp)
```

Index:

* unique(marketplace_id, external_product_id)
* (category_id)
* (brand_id)
* GIN(normalized_title trigram)
* GIN(attributes_jsonb)

Açıklama:

* attributes_jsonb = dinamik özellikler (renk, beden, ram, vs.)
* normalized_title = duplicate detection için

---

## 2.5 Seller (GLOBAL SELLER)

```sql
Seller
- id (bigint, PK)
- marketplace_id (FK)
- external_seller_id (varchar)
- name (varchar)
- rating (decimal)
- rating_count (int)
- is_official_store (boolean)
- first_seen_at (timestamp)
- last_seen_at (timestamp)
```

Index:

* unique(marketplace_id, external_seller_id)
* (rating DESC)

---

## 2.6 Offer (Product x Seller)

Bir ürünün bir satıcı tarafından satılan versiyonu.

```sql
Offer
- id (bigint, PK)
- marketplace_id (FK)
- product_id (FK)
- seller_id (FK)
- first_seen_at
- last_seen_at
- is_active (boolean)
```

Unique:

* (product_id, seller_id)

Index:

* (product_id)
* (seller_id)

---

# 3️⃣ SNAPSHOT LAYER (SİSTEMİN KALBİ)

Bu sistemin en kritik katmanıdır.

Her analiz buradan çıkar.

---

## 3.1 OfferDailySnapshot

Her gün her offer için tek kayıt.

```sql
OfferDailySnapshot
- id (bigint, PK)
- offer_id (FK)
- snapshot_date (date)
- price (numeric)
- discounted_price (numeric)
- stock (int)
- cargo_price (numeric)
- is_buybox (boolean)
- scraped_at (timestamp)
```

Unique:

* (offer_id, snapshot_date)

Index:

* (snapshot_date)
* (offer_id, snapshot_date)

Partition Strategy:

* RANGE partition by snapshot_date (monthly)

Bu tablo 100M+ satır olabilir.

---

## 3.2 ProductDailySnapshot

Ürün bazlı günlük özet.

```sql
ProductDailySnapshot
- id (bigint, PK)
- product_id (FK)
- snapshot_date (date)
- min_price
- max_price
- avg_price
- median_price
- active_seller_count
- total_stock
- buybox_price
- created_at
```

Unique:

* (product_id, snapshot_date)

---

## 3.3 CategoryDailyMetrics

Kategori snapshot.

```sql
CategoryDailyMetrics
- id (bigint, PK)
- category_id (FK)
- snapshot_date (date)
- product_count
- avg_price
- median_price
- min_price
- max_price
- price_std_dev
- competition_score
- volatility_score
- created_at
```

Unique:

* (category_id, snapshot_date)

---

# 4️⃣ EVENT-BASED HISTORY LAYER

Storage optimizasyonu için.

---

## 4.1 PriceChangeEvent

```sql
PriceChangeEvent
- id (bigint, PK)
- offer_id (FK)
- old_price
- new_price
- change_percent
- changed_at (timestamp)
```

Index:

* (offer_id)
* (changed_at)

---

## 4.2 StockChangeEvent

```sql
StockChangeEvent
- id (bigint, PK)
- offer_id (FK)
- old_stock
- new_stock
- estimated_units_sold
- changed_at
```

---

# 5️⃣ INTELLIGENCE LAYER (DERIVED)

Ham veri değil, hesaplanmış veri.

---

## 5.1 ProductAnalytics

```sql
ProductAnalytics
- id (PK)
- product_id (FK)
- date
- estimated_daily_sales
- estimated_monthly_sales
- price_volatility_score
- competition_score
- seller_churn_rate
- updated_at
```

---

## 5.2 CategoryAnalytics

```sql
CategoryAnalytics
- id (PK)
- category_id (FK)
- date
- opportunity_score
- saturation_index
- price_gap_index
- updated_at
```

---

## 5.3 SellerAnalytics

```sql
SellerAnalytics
- id
- seller_id (FK)
- date
- active_product_count
- estimated_daily_sales
- aggressiveness_score
- avg_price_position
- updated_at
```

---

# 6️⃣ SAAS LAYER

Kullanıcı verisi global datadan ayrı.

---

## 6.1 User

```sql
User
- id
- email
- password_hash
- role
- plan_type
- is_active
- created_at
```

---

## 6.2 WatchlistProduct

```sql
WatchlistProduct
- id
- user_id (FK)
- product_id (FK)
- created_at
```

Unique:

* (user_id, product_id)

---

## 6.3 AlertRule

```sql
AlertRule
- id
- user_id (FK)
- product_id (nullable FK)
- category_id (nullable FK)
- rule_type
- threshold_value
- is_active
- created_at
```

---

# 7️⃣ RELATIONSHIP MAP (ÖZET)

```
Marketplace
 └── Category
      └── Product
           └── Offer
                ├── OfferDailySnapshot
                ├── PriceChangeEvent
                └── StockChangeEvent

Product
 ├── ProductDailySnapshot
 └── ProductAnalytics

Category
 ├── CategoryDailyMetrics
 └── CategoryAnalytics

Seller
 ├── Offer
 └── SellerAnalytics
```

---

# 8️⃣ SCALE PLAN

### 0–1M snapshot

Single DB yeterli

### 10M+

Partition zorunlu

### 100M+

* Partition by month
* Read replica
* Analytics ayrı DB (opsiyonel)

---

# 9️⃣ FAZ UYUMLULUK

## Faz 1

* Core tables
* OfferDailySnapshot
* CategoryDailyMetrics

## Faz 2

* Analytics tables
* Event tables aktif

## Faz 3

* Multi-marketplace
* API exposure
* External BI access

---

# 10️⃣ BU DB NE DEĞİL?

❌ Repricing engine değil
❌ Seller internal ERP değil
❌ Kullanıcı datası ile çalışan sistem değil

Bu:

> Türkiye marketplace intelligence veri altyapısıdır.

---

# ŞU AN NEREDEYİZ?

Planına göre:

Product Vision ✅
System Architecture ✅
Database Design ✅
Scraping & Data Collection ⬅ BURADAYIZ

---
