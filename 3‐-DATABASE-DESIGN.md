# 📘 WIKI 3 — VERİTABANI TASARIMI  
Proje: MarketPulse TR  
Versiyon: v1.0  
Veritabanı: PostgreSQL  
ORM Stratejisi: Code-First (EF Core)

---

# 1. Genel Bakış

## 1.1 Mimari Tipi

Hibrit veri modeli:

- Transactional (OLTP)
- Time-series (geçmiş fiyat & stok tabloları)
- Önceden hesaplanmış analitik tablolar

## 1.2 Schema Ayrımı

Mantıksal schema yapısı:

- `core`
- `marketplace`
- `tracking`
- `analytics`

Amaç:

- Domain izolasyonu
- Gelecekte mikroservise ayrılma kolaylığı
- Migration süreçlerinin sade olması

---

# 2. Core Schema

---

## 2.1 User (Kullanıcı)

Sisteme giriş yapan kullanıcıları temsil eder.

### Alanlar (Properties)

| Alan | Tip | Zorunlu | Açıklama |
|------|------|----------|------------|
| Id | Guid | Evet | Primary Key |
| Email | string(255) | Evet | Benzersiz giriş alanı |
| PasswordHash | string | Evet | Hashlenmiş parola |
| Role | string(50) | Evet | Admin / Seller |
| IsActive | bool | Evet | Hesap aktif mi |
| CreatedAt | DateTime | Evet | Oluşturulma tarihi |
| UpdatedAt | DateTime? | Hayır | Güncellenme tarihi |

### Kısıtlar

- Unique: Email

### İlişkiler

- 1 User → N Subscription
- 1 User → N UserTrackedProduct
- 1 User → N Alert

---

## 2.2 Subscription (Abonelik)

Kullanıcının plan bilgisini tutar.

### Alanlar

| Alan | Tip |
|------|------|
| Id | Guid |
| UserId | Guid |
| Plan | string(50) |
| StartedAt | DateTime |
| ExpiresAt | DateTime |
| IsActive | bool |
| CreatedAt | DateTime |

### İlişkiler

- FK → User

### Index

- UserId

---

# 3. Marketplace Schema

---

## 3.1 Marketplace (Pazar Yeri)

Statik referans tablosudur.

### Alanlar

| Alan | Tip |
|------|------|
| Id | short |
| Name | string(100) |
| Country | string(10) |

### İlişkiler

- 1 Marketplace → N Category
- 1 Marketplace → N Product
- 1 Marketplace → N Seller

---

## 3.2 Category (Kategori)

Hiyerarşik (self-referencing) yapıdadır.

### Alanlar

| Alan | Tip |
|------|------|
| Id | long |
| MarketplaceId | short |
| Name | string(255) |
| ParentId | long? |
| CreatedAt | DateTime |

### İlişkiler

- FK → Marketplace
- Self Reference → ParentCategory
- 1 Category → N Product

### Index

- MarketplaceId
- ParentId

---

## 3.3 Product (Ana Ürün)

Marketplace üzerindeki tekil ürünü temsil eder.

### Alanlar

| Alan | Tip |
|------|------|
| Id | long |
| MarketplaceId | short |
| ExternalId | string(255) |
| Title | string |
| Brand | string(255)? |
| CategoryId | long? |
| FirstSeenAt | DateTime |
| LastSeenAt | DateTime |
| IsActive | bool |
| CreatedAt | DateTime |
| UpdatedAt | DateTime? |

### Kısıtlar

- Unique: (MarketplaceId + ExternalId)

### İlişkiler

- FK → Marketplace
- FK → Category
- 1 Product → N ProductOffer
- 1 Product → N PriceHistory
- 1 Product → N StockHistory
- 1 Product → N UserTrackedProduct

### Index

- CategoryId
- Brand

---

## 3.4 Seller (Satıcı)

Marketplace üzerindeki satıcıyı temsil eder.

### Alanlar

| Alan | Tip |
|------|------|
| Id | long |
| MarketplaceId | short |
| ExternalId | string(255) |
| Name | string(255) |
| Rating | decimal(3,2)? |
| ReviewCount | int? |
| CreatedAt | DateTime |

### Kısıtlar

- Unique: (MarketplaceId + ExternalId)

### İlişkiler

- 1 Seller → N ProductOffer
- 1 Seller → N PriceHistory
- 1 Seller → N StockHistory

---

## 3.5 ProductOffer (Anlık Durum Tablosu)

Her ürün + satıcı kombinasyonu için tek satır içerir.  
Dashboard sorguları için optimize edilmiştir.

### Alanlar

| Alan | Tip |
|------|------|
| Id | long |
| ProductId | long |
| SellerId | long |
| CurrentPrice | decimal(12,2) |
| Stock | int? |
| FirstSeenAt | DateTime |
| LastSeenAt | DateTime |
| LastPriceChangeAt | DateTime? |
| LastStockChangeAt | DateTime? |
| CreatedAt | DateTime |
| UpdatedAt | DateTime? |

### Kısıtlar

- Unique: (ProductId + SellerId)

### İlişkiler

- FK → Product
- FK → Seller

### Index

- ProductId
- SellerId
- CurrentPrice

### Amaç

- En ucuz satıcıyı hızlı bulma
- Anlık stok görüntüleme
- Fiyat karşılaştırması

---

# 4. Time-Series Tablolar

⚠ Yüksek yazma performansı için optimize edilmiştir  
⚠ Foreign Key yoktur  
⚠ Partition mantığına uygundur  

---

## 4.1 PriceHistory (Fiyat Geçmişi)

Ürünün geçmiş fiyat kayıtlarını tutar.

### Alanlar

| Alan | Tip |
|------|------|
| ProductId | long |
| SellerId | long |
| Price | decimal(12,2) |
| ScrapedAt | DateTime |

### Primary Key (Composite)

- ProductId
- SellerId
- ScrapedAt

### Index

- (ProductId, ScrapedAt DESC)
- (SellerId, ScrapedAt DESC)

### Amaç

- Fiyat trend grafikleri
- Volatilite hesaplama
- Geçmiş fiyat karşılaştırması

---

## 4.2 StockHistory (Stok Geçmişi)

Stok değişim geçmişini tutar.

### Alanlar

| Alan | Tip |
|------|------|
| ProductId | long |
| SellerId | long |
| Stock | int |
| ScrapedAt | DateTime |

### Primary Key

- ProductId
- SellerId
- ScrapedAt

### Amaç

- Satış tahmini (stok farkı)
- Envanter analizi

---

# 5. Tracking Schema

---

## 5.1 UserTrackedProduct (Takip Edilen Ürün)

Kullanıcının takip listesi.

### Alanlar

| Alan | Tip |
|------|------|
| Id | Guid |
| UserId | Guid |
| ProductId | long |
| CreatedAt | DateTime |

### Kısıtlar

- Unique: (UserId + ProductId)

### İlişkiler

- FK → User
- FK → Product

### Amaç

- Kullanıcı paneli
- Watchlist yönetimi

---

## 5.2 Alert (Alarm)

Kullanıcıya ait fiyat / stok alarmı.

### Alanlar

| Alan | Tip |
|------|------|
| Id | Guid |
| UserId | Guid |
| ProductId | long |
| ConditionType | string(50) |
| ThresholdValue | decimal? |
| IsActive | bool |
| CreatedAt | DateTime |

### İlişkiler

- FK → User

### Amaç

- Fiyat düştüğünde bildirim
- Stok geldiğinde bildirim

---

# 6. Analytics Schema

Raw tablolar dashboard tarafından direkt sorgulanmaz.  
Analitik tablolar nightly batch job ile doldurulur.

---

## 6.1 ProductDailyMetric

Ürünün günlük özet verisi.

### Alanlar

| Alan | Tip |
|------|------|
| ProductId | long |
| Date | DateOnly |
| AvgPrice | decimal? |
| MinPrice | decimal? |
| MaxPrice | decimal? |
| EstimatedSales | int? |
| PriceVolatility | decimal? |

### Primary Key

- (ProductId + Date)

### Amaç

- Günlük grafik üretimi
- Performans analizi

---

## 6.2 CategoryDailyMetric

Kategori bazlı günlük özet.

### Alanlar

| Alan | Tip |
|------|------|
| CategoryId | long |
| Date | DateOnly |
| AvgPrice | decimal? |
| TotalProducts | int |
| TotalEstimatedSales | int |

### Primary Key

- (CategoryId + Date)

### Amaç

- Kategori trend analizi
- Pazar hacim analizi

---

# 7. Veri Akışı Özeti

Scrape işlemi sonrası:

1. Product kontrol edilir (yoksa oluşturulur)
2. Seller kontrol edilir
3. ProductOffer → UPSERT
4. PriceHistory → INSERT
5. StockHistory → INSERT

Gece batch job:

- ProductDailyMetric hesaplanır
- CategoryDailyMetric hesaplanır

---

# 8. Tasarım Prensipleri

- Snapshot tablosu hızlı okuma için
- History tabloları analitik için
- Time-series tablolarda FK yok
- Composite key kullanımı
- ExternalId için unique zorunlu
- Raw ve analitik veri ayrımı

---

VERİTABANI TASARIMI — FINAL
