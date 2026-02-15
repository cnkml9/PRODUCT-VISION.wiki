# 📘 WIKI 7: Backend Architecture (Code-First, Production-Grade)

**MarketPulse – .NET 8 Modular Monolith Blueprint**

---

# 1️⃣ Amaç ve Tasarım İlkeleri

MarketPulse backend:

* Data-heavy
* Analytics yoğun
* Event-driven entegrasyonlu
* SaaS potansiyelli
* Intelligence Engine ile entegre

olduğu için aşağıdaki prensiplerle tasarlanır:

### 🔹 Temel İlkeler

* Code-first yaklaşım
* Clean Architecture
* CQRS separation
* Domain isolation
* Event-driven uyumluluk
* Read-optimized query model
* Cache-first strateji
* Production observability

---

# 2️⃣ Code-First Stratejisi

## Neden Code-First?

* Domain model merkezli tasarım
* Migration kontrolü
* Versionlanabilir şema
* Geliştirme hızının artması
* Refactor kolaylığı

---

## Migration Flow

```
Domain Model → DbContext → EF Config → Migration → Database
```

Komut:

```
dotnet ef migrations add InitialCreate
dotnet ef database update
```

Migration’lar:

```
Persistence/Migrations/
```

versiyonlanır.

---

# 3️⃣ Solution Organizasyonu (Gerçek Production Yapısı)

```
src/
 ├── MarketPulse.API
 ├── MarketPulse.Application
 ├── MarketPulse.Domain
 ├── MarketPulse.Persistence
 ├── MarketPulse.Infrastructure
 ├── MarketPulse.Contracts
 ├── MarketPulse.SharedKernel
 └── MarketPulse.Worker
```

---

# 4️⃣ Domain-Driven Structure (Feature-Based Modülerlik)

Monolith ama feature-based modüler.

```
Domain/
 ├── Products/
 ├── Categories/
 ├── Analytics/
 ├── Scoring/
 ├── Users/
 ├── Trends/
```

Her modül kendi:

* Entity
* Enum
* Domain event
* Value object

yapısını içerir.

---

# 5️⃣ Domain Layer (Saf Business Core)

## 5.1 Entity Design (Aggregate Root Mantığı)

Örnek: Product Aggregate

```
Product
 ├── Id
 ├── Name
 ├── CategoryId
 ├── Price
 ├── MarketScore
 ├── TrendScore
 ├── SentimentScore
 ├── CreatedAt
 ├── UpdatedAt
```

### Kural:

* Setter’lar private
* Değişiklikler method ile yapılır

Örnek:

```
UpdateScore(...)
ApplyTrend(...)
```

---

## 5.2 Value Objects

Örnek:

```
Money
Score
Sentiment
TrendSignal
```

Immutable olmalı.

---

## 5.3 Domain Events

Örnek:

```
ProductScoreUpdatedDomainEvent
TrendDetectedDomainEvent
```

Application katmanında publish edilir.

---

# 6️⃣ Persistence Layer (EF Core Code-First)

---

## 6.1 DbContext

Tek DbContext ama modüler config.

```
modelBuilder.ApplyConfigurationsFromAssembly(...)
```

---

## 6.2 Entity Configuration

Fluent API kullanılır.

### Indexler

```
HasIndex(p => p.CategoryId)
HasIndex(p => p.MarketScore)
HasIndex(p => p.TrendScore)
HasIndex(p => p.CreatedAt)
```

Analytics sistemde index hayati.

---

## 6.3 Soft Delete

```
IsDeleted
```

Global query filter uygulanır.

---

## 6.4 Concurrency Control

RowVersion kullanılır.

```
[Timestamp]
byte[] RowVersion
```

Bu optimistic concurrency sağlar.

---

# 7️⃣ Application Layer – CQRS Gerçek Implementasyon

---

## 7.1 Query Side (Read Model)

### Önemli İlke:

Entity return edilmez.
Projection yapılır.

```
Select new ProductListDto
```

Bu:

* Memory azaltır
* Network azaltır
* Query hızlandırır

---

## 7.2 Command Side (Transactional)

Command handler:

* Validation
* Domain method çağırma
* Transaction
* SaveChanges
* Event publish

Transaction boundary:

```
DbContext.SaveChangesAsync()
```

---

# 8️⃣ Read Model / Analytics Optimization

MarketPulse analytics-heavy olduğu için:

## 8.1 Snapshot Tablolar

```
product_analytics_snapshot
category_summary_snapshot
```

Worker tarafından güncellenir.

Frontend bu tabloyu okur.

---

## 8.2 Materialized View Stratejisi

PostgreSQL tarafında:

* Aggregated score
* Category trend summary

Precomputed tutulur.

Bu:

→ Query latency’yi ciddi düşürür.

---

# 9️⃣ Redis Cache Mimarisi

---

## 9.1 Cache Layer Soyutlaması

Application:

```
ICacheService
```

Infrastructure:

```
RedisCacheService
```

---

## 9.2 Cache Pattern

### Cache Aside Pattern

Flow:

```
Check Redis
   ↓
Miss → DB Query
   ↓
Store in Redis
   ↓
Return
```

---

## 9.3 Cache Key Convention

```
mp:dashboard:summary
mp:product:{id}
mp:trending:{category}:{cursor}
```

Prefix zorunlu.

---

# 🔟 Event-Driven Integration

---

## 10.1 RabbitMQ Kullanımı

Exchange tipi:

```
Topic Exchange
```

Routing key örneği:

```
product.updated
score.recalculated
trend.detected
```

---

## 10.2 Consumer Flow

```
Receive Event
   ↓
Deserialize
   ↓
Apply Update
   ↓
SaveChanges
   ↓
Invalidate Cache
```

Idempotency sağlanmalı.

---

# 1️⃣1️⃣ Background Worker

Worker görevleri:

* Recompute score
* Rebuild snapshots
* Cleanup old logs
* Alert trigger

HostedService veya ayrı container.

---

# 1️⃣2️⃣ Authentication Architecture

JWT + Refresh Token.

Flow:

```
Login
  ↓
Access Token (15 dk)
Refresh Token (DB)
```

Refresh token rotation yapılmalı.

---

# 1️⃣3️⃣ Authorization

Policy-based:

```
RequireAdmin
RequireAnalyst
```

Role claim üzerinden çalışır.

---

# 1️⃣4️⃣ API Standardization

---

## 14.1 Response Envelope

```
{
  success: true,
  data: {},
  traceId: ""
}
```

---

## 14.2 Validation

FluentValidation:

* Application layer’da
* Controller’da değil

---

# 1️⃣5️⃣ Logging & Observability

---

## 15.1 Structured Logging

Serilog:

```
UserId
Endpoint
Duration
StatusCode
TraceId
```

---

## 15.2 Health Checks

```
/health/live
/health/ready
```

Redis + DB check yapılır.

---

# 1️⃣6️⃣ Performance Stratejisi

* AsNoTracking
* Projection
* Index tuning
* Cache-first
* Snapshot read model
* Background aggregation
* Connection pooling

---

# 1️⃣7️⃣ Scalability Plan

---

## Phase 1

Single API + Redis

---

## Phase 2

Add read replica

---

## Phase 3

Extract:

* Analytics Service
* Scoring Service

---

## Phase 4

Full microservice split

---

# 1️⃣8️⃣ CI/CD Süreci

Pipeline:

1. Build
2. Test
3. Migration check
4. Docker build
5. Push
6. Deploy
7. Health verification

---

# 🎯 Sonuç

MarketPulse Backend:

* Code-first
* Domain-driven
* CQRS implemented
* Snapshot optimized
* Cache-first
* Event-driven compatible
* Microservice-ready
* Production hardened
* SaaS scalable

---