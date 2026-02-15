# 📘 WIKI 9: DevOps & Infrastructure

**MarketPulse – Production-Grade Deployment & Scaling Architecture**

Bu doküman:

* Environment yapısı
* Containerization
* CI/CD pipeline
* Infrastructure topology
* Monitoring & Observability
* Scaling stratejisi
* Backup & Disaster Recovery
* Cost optimization

konularını uçtan uca kapsar.

---

# 1️⃣ Environment Strategy

MarketPulse 4 ana environment ile çalışır:

```
Local
Development
Staging
Production
```

---

## 1.1 Local

* Docker Compose
* PostgreSQL
* Redis
* RabbitMQ
* Backend
* Frontend

Amaç:

→ Developer hız
→ Bağımsız test ortamı

---

## 1.2 Development

* Shared dev DB
* Feature branch deployment
* Test data kullanılır

---

## 1.3 Staging

* Production mirror
* Gerçek veri benzeri
* Load test yapılır
* Release validation

---

## 1.4 Production

* High availability
* Monitoring aktif
* Backup aktif
* TLS zorunlu

---

# 2️⃣ Containerization Strategy

Tüm servisler Dockerized.

---

## 2.1 Backend Dockerfile

* Multi-stage build
* SDK → runtime image
* Non-root user
* Health check endpoint

---

## 2.2 Frontend

* Build → static output
* NGINX container
* Gzip enabled
* Cache header optimize

---

## 2.3 Services

* PostgreSQL
* Redis
* RabbitMQ

Ayrı container olarak deploy edilir.

---

# 3️⃣ Infrastructure Topology

Production topology:

```
CDN
  ↓
Reverse Proxy (NGINX)
  ↓
Backend API (replicated)
  ↓
Redis (cache)
RabbitMQ (event bus)
PostgreSQL (primary + replica)
```

---

## 3.1 API Replication

* Minimum 2 instance
* Load balancer arkasında
* Stateless tasarım

Session yok → token bazlı auth

---

# 4️⃣ CI/CD Pipeline

---

## 4.1 Branch Strategy

```
main
develop
feature/*
hotfix/*
```

---

## 4.2 Pipeline Aşamaları

### 1️⃣ Build

* Restore
* Compile
* Lint

### 2️⃣ Test

* Unit tests
* Integration tests

### 3️⃣ Security Scan

* Dependency scan
* Vulnerability check

### 4️⃣ Docker Build

* Tag version
* Push registry

### 5️⃣ Deploy

* Staging auto
* Production manual approval

---

# 5️⃣ Database Strategy

---

## 5.1 Migration Management

* Code-first migrations
* CI pipeline migration test
* Production migration backup sonrası

---

## 5.2 Replication

Production:

```
Primary DB
Read Replica
```

Read-heavy endpointler replica kullanabilir.

---

# 6️⃣ Caching Infrastructure

---

## 6.1 Redis Kullanımı

* Product snapshot cache
* Leaderboard cache
* Trending cache

TTL stratejisi:

```
Analytics → 5-15 min
Leaderboard → 2 min
Product detail → 10 min
```

---

## 6.2 Cache Invalidation

Event-driven:

```
ScoreUpdatedEvent → Invalidate product:{id}
```

---

# 7️⃣ Message Broker Infra

RabbitMQ:

* Durable queue
* Dead-letter queue
* Retry policy
* Prefetch limit

Failure durumunda mesaj kaybolmaz.

---

# 8️⃣ Monitoring & Observability

---

## 8.1 Metrics

* CPU
* Memory
* Response time
* DB query time
* Queue length
* Error rate

---

## 8.2 Logging

Structured logging:

```
RequestId
UserId
Endpoint
Duration
StatusCode
```

Central log server’a gönderilir.

---

## 8.3 Distributed Tracing

Trace ID ile:

```
Request → Backend → DB → Event → Worker
```

takibi yapılabilir.

---

# 9️⃣ Scaling Strategy

---

## 9.1 Horizontal Scaling

Backend:

* Auto-scale CPU threshold
* Stateless yapı sayesinde kolay

---

## 9.2 Vertical Scaling

DB ve Redis gerektiğinde scale edilir.

---

## 9.3 Worker Scaling

Scraping ve scoring worker’ları:

* Queue length bazlı scale edilir.

---

# 🔟 Backup & Disaster Recovery

---

## 10.1 Backup Policy

* Daily full backup
* Hourly incremental
* 30 gün retention

---

## 10.2 Disaster Recovery Plan

```
RPO: < 1 saat
RTO: < 2 saat
```

Adımlar:

1. Infra yeniden ayağa kaldır
2. DB restore
3. Cache rebuild
4. Queue replay

---

# 1️⃣1️⃣ Blue-Green Deployment

Production deploy:

```
Blue (current)
Green (new version)
```

Switch:

* Health check
* Traffic shift
* Rollback mümkün

Zero downtime hedeflenir.

---

# 1️⃣2️⃣ Infrastructure as Code

Infra manuel kurulmaz.

* Terraform / ARM / CloudFormation
* Version controlled
* Repeatable deployment

---

# 1️⃣3️⃣ Secrets Management

* Cloud Secret Manager
* Environment variable inject
* Rotation policy

---

# 1️⃣4️⃣ Cost Optimization

* Auto scale down
* Read replica sadece production
* Cache ile DB load azaltma
* Cold storage backup

---

# 🎯 Sonuç

MarketPulse DevOps & Infra:

* Containerized
* Scalable
* Observable
* Event-driven uyumlu
* Blue-green deploy destekli
* Backup garantili
* SaaS production-ready

---