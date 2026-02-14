 # 📘 WIKI 3 — DATABASE DESIGN  
Project: MarketPulse TR  
Version: v1.0  
Database: PostgreSQL  
ORM Strategy: Code-First (EF Core)

---

# 1. Overview

## 1.1 Architecture Type

Hybrid data model:

- Transactional (OLTP)
- Time-series (history tables)
- Precomputed analytics

## 1.2 Schema Separation

Logical schema structure:

- `core`
- `marketplace`
- `tracking`
- `analytics`

Purpose:

- Domain isolation
- Future microservice readiness
- Clear migration boundaries

---

# 2. Core Schema

---

## 2.1 User

Represents system users.

### Properties

| Name | Type | Required | Description |
|------|------|----------|------------|
| Id | Guid | Yes | Primary Key |
| Email | string(255) | Yes | Unique login |
| PasswordHash | string | Yes | Hashed password |
| Role | string(50) | Yes | Admin / Seller |
| IsActive | bool | Yes | Soft status |
| CreatedAt | DateTime | Yes | Creation timestamp |
| UpdatedAt | DateTime? | No | Last update |

### Constraints

- Unique: Email

### Relations

- 1 User → N Subscriptions
- 1 User → N UserTrackedProducts
- 1 User → N Alerts

---

## 2.2 Subscription

Represents user subscription plans.

### Properties

| Name | Type |
|------|------|
| Id | Guid |
| UserId | Guid |
| Plan | string(50) |
| StartedAt | DateTime |
| ExpiresAt | DateTime |
| IsActive | bool |
| CreatedAt | DateTime |

### Relations

- FK → User

### Index

- Index(UserId)

---

# 3. Marketplace Schema

---

## 3.1 Marketplace

Static reference entity.

### Properties

| Name | Type |
|------|------|
| Id | short |
| Name | string(100) |
| Country | string(10) |

### Relations

- 1 Marketplace → N Categories
- 1 Marketplace → N Products
- 1 Marketplace → N Sellers

---

## 3.2 Category

Self-referencing hierarchical structure.

### Properties

| Name | Type |
|------|------|
| Id | long |
| MarketplaceId | short |
| Name | string(255) |
| ParentId | long? |
| CreatedAt | DateTime |

### Relations

- FK → Marketplace
- Self Reference → ParentCategory
- 1 Category → N Products

### Index

- MarketplaceId
- ParentId

---

## 3.3 Product (Master Entity)

Represents a unique marketplace product.

### Properties

| Name | Type |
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

### Constraints

- Unique: (MarketplaceId + ExternalId)

### Relations

- FK → Marketplace
- FK → Category
- 1 Product → N ProductOffers
- 1 Product → N PriceHistory
- 1 Product → N StockHistory
- 1 Product → N UserTrackedProducts

### Index

- CategoryId
- Brand

---

## 3.4 Seller

Represents a marketplace seller.

### Properties

| Name | Type |
|------|------|
| Id | long |
| MarketplaceId | short |
| ExternalId | string(255) |
| Name | string(255) |
| Rating | decimal(3,2)? |
| ReviewCount | int? |
| CreatedAt | DateTime |

### Constraints

- Unique: (MarketplaceId + ExternalId)

### Relations

- 1 Seller → N ProductOffers
- 1 Seller → N PriceHistory
- 1 Seller → N StockHistory

---

## 3.5 ProductOffer (Current Snapshot)

Represents current state per product + seller.

### Properties

| Name | Type |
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

### Constraints

- Unique: (ProductId + SellerId)

### Relations

- FK → Product
- FK → Seller

### Index

- ProductId
- SellerId
- CurrentPrice

Purpose:

- Fast dashboard queries
- Price comparison
- Stock availability

---

# 4. Time-Series Tables

⚠ High-write optimized  
⚠ No foreign keys  
⚠ Designed for partitioning  

---

## 4.1 PriceHistory

Stores historical price records.

### Properties

| Name | Type |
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

Purpose:

- Price trend analysis
- Volatility calculation
- Historical comparison

---

## 4.2 StockHistory

Stores historical stock records.

### Properties

| Name | Type |
|------|------|
| ProductId | long |
| SellerId | long |
| Stock | int |
| ScrapedAt | DateTime |

### Primary Key

- ProductId
- SellerId
- ScrapedAt

Purpose:

- Sales estimation (stock delta)
- Inventory analytics

---

# 5. Tracking Schema

---

## 5.1 UserTrackedProduct

Represents user watchlist.

### Properties

| Name | Type |
|------|------|
| Id | Guid |
| UserId | Guid |
| ProductId | long |
| CreatedAt | DateTime |

### Constraints

- Unique: (UserId + ProductId)

### Relations

- FK → User
- FK → Product

Purpose:

- User tracking dashboard
- Watchlist functionality

---

## 5.2 Alert

Represents user-defined alerts.

### Properties

| Name | Type |
|------|------|
| Id | Guid |
| UserId | Guid |
| ProductId | long |
| ConditionType | string(50) |
| ThresholdValue | decimal? |
| IsActive | bool |
| CreatedAt | DateTime |

### Relations

- FK → User

Purpose:

- Price drop notification
- Stock alert system

---

# 6. Analytics Schema

Raw tables are not directly queried by dashboard.

---

## 6.1 ProductDailyMetric

Daily aggregated product metrics.

### Properties

| Name | Type |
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

Purpose:

- Daily trend graphs
- Performance analysis

---

## 6.2 CategoryDailyMetric

Daily aggregated category metrics.

### Properties

| Name | Type |
|------|------|
| CategoryId | long |
| Date | DateOnly |
| AvgPrice | decimal? |
| TotalProducts | int |
| TotalEstimatedSales | int |

### Primary Key

- (CategoryId + Date)

Purpose:

- Category trend analysis
- Market volume monitoring

---

# 7. Data Flow Summary

When a scrape occurs:

1. Product check (create/update if needed)
2. Seller check
3. ProductOffer → UPSERT
4. PriceHistory → INSERT
5. StockHistory → INSERT

Nightly batch job:

- Calculates ProductDailyMetric
- Calculates CategoryDailyMetric

---

# 8. Design Principles

- Snapshot table for fast reads
- History tables for analytics
- No FK in time-series tables
- Composite keys for uniqueness
- Unique constraints for external identifiers
- Aggregation isolation from raw data

---

DATABASE DESIGN — FINAL VERSION
