# DATABASE DESIGN V2 – FINAL PRODUCTION STRUCTURE

---

# 1. Genel Tasarım İlkeleri

Bu veritabanı tasarımı:

- Multi-tenant SaaS uyumludur
- Write-heavy (price history) optimize edilmiştir
- Future-proof (microservice’e evrilebilir)
- Partitioning desteklidir
- Soft delete desteklidir
- Audit alanları içerir
- Repricing & Scraper ile tam uyumludur

Veritabanı: PostgreSQL  
ORM: EF Core (Code First)

---

# 2. Multi-Tenant Model

Tenant izolasyonu:

- Her tabloda `TenantId` bulunur
- Row-level isolation uygulanır
- Global query filter EF tarafında zorunlu olur

Tenant = Seller hesabı

---

# 3. Core Tablolar

---

## 3.1 Tenants

Sisteme kayıtlı satıcılar.

**Tenants**

- Id (UUID) PK
- Name (varchar 200)
- Email (varchar 200)
- PlanType (smallint)  // Free, Basic, Pro
- IsActive (boolean)
- CreatedAt (timestamp)
- UpdatedAt (timestamp)

Index:
- Unique (Email)

---

## 3.2 Users

Tenant içindeki kullanıcılar.

**Users**

- Id (UUID) PK
- TenantId (UUID) FK → Tenants(Id)
- Email (varchar 200)
- PasswordHash (varchar 500)
- Role (smallint)  // Owner, Manager
- IsActive (boolean)
- CreatedAt
- UpdatedAt

Index:
- (TenantId, Email) Unique

---

## 3.3 Products (Kendi Ürünlerimiz)

Tenant’ın kendi ürünleri.

**Products**

- Id (UUID) PK
- TenantId (UUID) FK → Tenants
- Platform (smallint)  // Trendyol, HB vs
- PlatformProductId (varchar 150)
- Name (varchar 500)
- SKU (varchar 150)
- Barcode (varchar 150)
- CurrentPrice (decimal 18,2)
- CostPrice (decimal 18,2)
- MinimumPrice (decimal 18,2)
- MaximumPrice (decimal 18,2)
- IsActive (boolean)
- CreatedAt
- UpdatedAt

Index:
- (TenantId, PlatformProductId)
- (TenantId, SKU)
- (TenantId, Barcode)

---

## 3.4 CompetitorProducts

Rakip ürün eşleştirmeleri.

**CompetitorProducts**

- Id (UUID) PK
- TenantId (UUID) FK → Tenants
- OwnProductId (UUID) FK → Products
- Platform (smallint)
- CompetitorUrl (text)
- LastKnownPrice (decimal 18,2)
- LastScrapedAt (timestamp)
- IsActive (boolean)
- CreatedAt
- UpdatedAt

Index:
- (TenantId, OwnProductId)
- (TenantId, Platform)

---

# 4. Price History (Write-Heavy Critical Table)

Bu sistemin en kritik tablosudur.

Günlük binlerce kayıt üretir.

---

## 4.1 CompetitorPriceHistory

**CompetitorPriceHistory**

- Id (bigserial) PK
- TenantId (UUID)
- CompetitorProductId (UUID)
- Price (decimal 18,2)
- StockStatus (smallint)
- CampaignFlag (boolean)
- ScrapedAt (timestamp)

FK:
- CompetitorProductId → CompetitorProducts(Id)

---

### Partition Strategy

Partition by RANGE (ScrapedAt)

Aylık partition önerilir:

- competitor_price_history_2026_01
- competitor_price_history_2026_02

Sebep:

- Büyük tablo büyümesini engellemek
- Query performansı
- Archive kolaylığı

---

### Index Strategy

Her partition’da:

- (CompetitorProductId, ScrapedAt DESC)
- (TenantId, ScrapedAt DESC)

---

# 5. Repricing Engine Tabloları

---

## 5.1 PricingRules

Tenant bazlı kurallar.

**PricingRules**

- Id (UUID) PK
- TenantId (UUID)
- RuleName (varchar 200)
- StrategyType (smallint)
- Priority (int)
- IsActive (boolean)
- CreatedAt
- UpdatedAt

Index:
- (TenantId, IsActive)

---

## 5.2 PricingRuleConditions

**PricingRuleConditions**

- Id (UUID) PK
- RuleId (UUID) FK → PricingRules
- ConditionType (smallint)
- Operator (smallint)
- Value (varchar 200)

Index:
- (RuleId)

---

## 5.3 PricingRuleActions

**PricingRuleActions**

- Id (UUID) PK
- RuleId (UUID) FK → PricingRules
- ActionType (smallint)
- ActionValue (decimal 18,2)

Index:
- (RuleId)

---

# 6. Job & Queue Tracking

---

## 6.1 ScrapeJobs

**ScrapeJobs**

- Id (UUID) PK
- TenantId (UUID)
- CompetitorProductId (UUID)
- Status (smallint)
- RetryCount (int)
- NextRunAt (timestamp)
- LastError (text)
- CreatedAt
- UpdatedAt

Index:
- (Status, NextRunAt)
- (TenantId)

---

# 7. Audit & Soft Delete

Soft delete olan tablolar:

- Products
- CompetitorProducts
- PricingRules

Alan:

- IsDeleted (boolean)

Hard delete:

- PriceHistory (asla soft delete yapılmaz)

---

# 8. Geleceğe Hazırlık

Bu tasarım:

- Microservice’e evrilebilir
- Read replica destekler
- Event-driven modele uyumlu
- CQRS’e evrilebilir

---

# 9. Kritik Performans Notları

- PriceHistory write-heavy → connection pool optimize edilmeli
- Insert bulk yapılmalı
- EF tarafında tracking kapalı olmalı
- AsNoTracking kullanılmalı

---

# 10. Bu Tasarımın Sağladığı Güç

- 10K tenant destekler
- Milyonlarca price history kaydı kaldırır
- Repricing hızlı çalışır
- Scraper performanslıdır
- SaaS ölçeklenebilir

---

END OF DATABASE DESIGN V2
