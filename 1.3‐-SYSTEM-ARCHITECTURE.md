Project: MarketPulse TR
Version: v1.0 Architecture Baseline

---

# 1. ARCHITECTURE PRINCIPLES

## 1.1 Architectural Goal

* Hızlı geliştirme
* Modüler yapı
* Mikroservise evrilebilir tasarım
* Yatay ölçeklenebilir worker sistemi
* Veri odaklı tasarım

---

## 1.2 Chosen Pattern

**Modular Monolith + Distributed Worker Architecture**

Başlangıçta tek deploy edilen backend olacak.
Ancak domain boundary’ler net ayrılacak.

İleride mikroservise ayrılabilir.

---

# 2. HIGH LEVEL SYSTEM STRUCTURE

## 2.1 Core Components

1. React Frontend
2. .NET Core API
3. Worker Service
4. Scraper Engine
5. PostgreSQL
6. Redis
7. Proxy Layer
8. Background Scheduler

---

## 2.2 Logical Architecture

Frontend → API → DB
Scheduler → Redis Queue → Worker → Scraper → DB
Analytics Engine → DB → API → Frontend

---

# 3. BACKEND ARCHITECTURE (.NET)

## 3.1 Architecture Style

Clean Architecture + Vertical Slice

Katmanlar:

* Presentation Layer (Controllers)
* Application Layer (UseCases)
* Domain Layer (Entities)
* Infrastructure Layer (DB, Redis, Scraper adapters)

---

## 3.2 Domain Modules

Backend modüler olacak:

### Modules:

1. Identity
2. Subscription
3. Tracking
4. Marketplace
5. Analytics
6. Notification
7. System

Her module ayrı namespace ve ayrı klasör yapısında olacak.

---

## 3.3 API Type

RESTful API
JWT Authentication
Role-based access

---

# 4. MICROSERVICE EVOLUTION STRATEGY

Şu an monolith.

İleride ayrılabilecek servisler:

* Analytics Service
* Scraper Orchestrator Service
* Subscription Service
* Notification Service

Domain boundary’ler şimdiden ayrıldığı için extraction kolay olacak.

---

# 5. WORKER ARCHITECTURE

Worker ayrı process olacak.

Docker container olarak deploy edilir.

Görevleri:

* Queue dinlemek
* Scraping yapmak
* Veri normalize etmek
* DB’ye yazmak
* Retry yönetmek

Worker yatay ölçeklenebilir.

---

# 6. SCRAPER ENGINE (FINAL DECISION)

Seçim:

**Python + Playwright**

Neden:

* Bot detection bypass daha güçlü
* Headless stabil
* Parsing ekosistemi güçlü
* Anti-bot çözümleri daha esnek

Scraper backend’den bağımsız servis olacak.

Communication:

* Redis Queue
  veya
* HTTP internal call

Tercih: Redis job based.

---

# 7. SCRAPING FLOW

1. Scheduler kategori job üretir
2. Redis queue’ya atılır
3. Worker alır
4. Scraper servisine job iletir
5. Scraper veri döner
6. Worker normalize eder
7. DB’ye yazar

---

# 8. DATABASE ARCHITECTURE OVERVIEW

Tek PostgreSQL instance (başlangıç)

Schema separation:

* core schema
* marketplace schema
* analytics schema

Time-series yaklaşım:

* price_history
* stock_history

Partitioning planlanacak (Wiki 3’te detaylı).

---

# 9. REDIS USAGE

Kullanım amaçları:

1. Queue (job distribution)
2. Rate limiting
3. Caching category stats
4. Session throttling

---

# 10. ANALYTICS ENGINE

Başlangıçta backend içinde background service olarak çalışacak.

Günlük batch job:

* Stock delta calculation
* Estimated sales calculation
* Price volatility
* Category aggregation

İleride ayrı service olabilir.

---

# 11. FRONTEND ARCHITECTURE (React)

## 11.1 Stack

* React
* TypeScript
* Vite veya Next.js (SSR gereksiz → Vite önerilir)
* React Query
* Zustand veya Redux Toolkit
* Recharts

---

## 11.2 Structure

Modules:

* Auth
* Dashboard
* Product Analysis
* Category Analysis
* Tracking Panel
* Settings
* Billing

Component-based clean separation.

---

# 12. DEPLOYMENT ARCHITECTURE

## 12.1 Containers

* api-service
* worker-service
* scraper-service
* redis
* postgres

Docker Compose (dev)
Docker Swarm / Kubernetes (ileride)

---

## 12.2 Environments

* Local
* Staging
* Production

Her environment ayrı DB.

---

# 13. SECURITY DESIGN

* JWT authentication
* HTTPS only
* Role-based access
* Internal network isolation (scraper public değil)
* DB erişimi sadece API ve worker

---

# 14. SCALABILITY PLAN

## API Scaling

Stateless → Horizontal scaling

## Worker Scaling

Worker sayısı arttırılır.

## Scraper Scaling

Proxy havuzu büyütülür.

---

# 15. WEB SCRUM ORGANIZATION

Scrum teknik olarak ayrı servis değil.
Bu operasyonel süreçtir.

## Sprint Yapısı

* 2 haftalık sprint
* Sprint planning
* Daily standup
* Review
* Retrospective

## Epic Breakdown

Epic 1: Core Infrastructure
Epic 2: Scraper
Epic 3: Tracking
Epic 4: Analytics
Epic 5: Dashboard

---

# 16. INITIAL SERVICE BOUNDARIES

V1'de fiziksel olarak ayrı servisler:

* Scraper
* Worker

API ve Analytics aynı service.

---

# 17. FAILURE MANAGEMENT

* Retry queue
* Dead letter queue
* Proxy rotation fallback
* Circuit breaker (scraper tarafında)

---

# 18. PERFORMANCE TARGETS (MVP)

* 50K ürün takip kapasitesi
* Günlük crawl periyodu
* 95% scrape success rate
* 500 eşzamanlı kullanıcı kapasitesi

---

# 19. TECHNOLOGY SUMMARY

Backend: .NET 8
Frontend: React + TypeScript
DB: PostgreSQL
Queue: Redis
Scraper: Python + Playwright
Container: Docker

---

SYSTEM ARCHITECTURE v1.0 tamamlandı.

---
