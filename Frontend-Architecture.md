# 📘 WIKI 6: Frontend Architecture (Production-Level)

Stack netleştiriyoruz:

* **React + TypeScript**
* **Redux Toolkit**
* **React Query**
* **ShadCN UI**
* **TailwindCSS**
* **Axios**
* **Vite (veya Next.js App Router – opsiyonel)**

Bu doküman production-grade, SaaS-ready frontend mimarisini tanımlar.

---

# 1️⃣ Frontend’in Konumu (System İçindeki Rolü)

MarketPulse frontend’i:

* Intelligence Engine’in ürettiği veriyi tüketir
* Heavy filtering + analytics yapar
* High-density dashboard gösterir
* Rol bazlı veri izolasyonu sağlar
* Performanslı çalışır (10k+ product list)

Bu bir CRUD panel değildir.
Bu bir **data intelligence console**’dur.

---

# 2️⃣ Genel Katman Mimarisi

```
src/
 ├── app/
 ├── pages/
 ├── components/
 ├── features/
 ├── store/
 ├── hooks/
 ├── services/
 ├── lib/
 ├── types/
 └── utils/
```

---

# 3️⃣ Katman Detayı

---

## 🔹 3.1 app / pages

Routing katmanı.

```
/dashboard
/products
/products/:id
/categories
/trends
/opportunities
/settings
/admin
```

Her route:

* Layout wrapper içerir
* Auth kontrolünden geçer
* Role guard içerir

---

## 🔹 3.2 components (ShadCN Tabanlı)

ShadCN ile atomic design uygulanır.

### Yapı:

```
components/
 ├── ui/              → shadcn base components
 ├── charts/
 ├── tables/
 ├── layout/
 ├── shared/
```

---

### UI Katmanı (Dumb Components)

* Button
* Card
* Badge
* Tabs
* Dropdown
* Modal
* Sheet
* Skeleton
* DataTable
* FilterBar

Bu katman:

* Redux bilmez
* API bilmez
* Sadece props alır

---

## 🔹 3.3 features (Domain Driven Frontend)

Bu production’da kritik.

```
features/
 ├── dashboard/
 ├── products/
 ├── categories/
 ├── trends/
 ├── auth/
 ├── admin/
```

Her feature:

* slice
* async thunks
* selectors
* feature-level components

barındırır.

Bu sayede codebase büyüdüğünde dağılmaz.

---

# 4️⃣ Redux Toolkit State Architecture

State 2’ye ayrılır:

---

## 4.1 Global Client State (Redux Toolkit)

Store yapısı:

```
store/
 ├── index.ts
 ├── rootReducer.ts
 ├── slices/
```

---

### Örnek State Yapısı

```
{
  auth: {
    user,
    role,
    token
  },

  filters: {
    category,
    minPrice,
    maxPrice,
    sentimentRange,
    trendDirection
  },

  ui: {
    sidebarOpen,
    theme,
    activeModal
  },

  admin: {
    scoringWeights,
    systemFlags
  }
}
```

---

## 4.2 Server State (React Query)

Backend’den gelen:

* Product list
* Trend data
* Analytics summary
* MarketScore
* Category heatmap

React Query ile yönetilir.

Neden?

* Cache
* Background refetch
* Stale time
* Retry
* Deduplication

Redux ile server state tutmak production’da anti-pattern olur.

---

# 5️⃣ Veri Akış Diyagramı

```
User Interaction
        ↓
Redux Filter Update
        ↓
React Query Refetch
        ↓
API Call
        ↓
Cache Update
        ↓
Component Render
```

Bu separation performans sağlar.

---

# 6️⃣ Dashboard Architecture (Detaylı)

## Dashboard Sections

### 1️⃣ Market Overview Cards

* Total Products
* Rising Products
* Risk Count
* Avg MarketScore

### 2️⃣ Trend Line Chart

Time-series data (7d / 30d / 90d)

### 3️⃣ Rising Products Table

Virtualized + sortable

### 4️⃣ Category Heatmap

Matrix grid

### 5️⃣ Risk Alerts Feed

Real-time risk badge

---

# 7️⃣ Büyük Liste Performansı

10k+ ürün için:

* Server-side pagination
* Cursor-based pagination
* Virtualized rows (react-window)
* Debounced search (300ms)
* Memoized row render

---

# 8️⃣ ShadCN Tasarım Sistemi

ShadCN ile:

* Consistent spacing
* Accessible components
* Radix UI tabanlı interaction
* Dark mode native support

---

## Tema Yapısı

```
:root {
  --primary
  --secondary
  --success
  --warning
  --danger
}
```

Renk Anlamları:

* Yeşil → Growth
* Kırmızı → Risk
* Mavi → Neutral
* Sarı → Warning

Financial dashboard hissi korunur.

---

# 9️⃣ Role-Based UI Isolation

Frontend tarafında:

```
<RequireRole allowed={["admin"]}>
```

Gizlenenler:

* Scoring parametreleri
* System flags
* Advanced analytics

Ama backend yine de enforcement yapar.

Frontend sadece UX layer’dır.

---

# 🔟 API Layer

services/api.ts:

* Axios instance
* Token interceptor
* 401 auto logout
* Error normalization

Örnek:

```
api.get("/products", { params })
```

---

# 1️⃣1️⃣ Error Handling Strategy

* Global Error Boundary
* Toast notification system
* Inline validation errors
* Retry banner

---

# 1️⃣2️⃣ Loading Strategy

* Skeleton UI (ShadCN Skeleton)
* Suspense boundary
* Lazy route loading
* Partial section loading

Dashboard komple bloklanmaz.

---

# 1️⃣3️⃣ Security Layer

* httpOnly cookie token
* CSRF protection
* XSS-safe rendering
* No dangerouslySetInnerHTML
* Role verification on route change

---

# 1️⃣4️⃣ Realtime Strategy

WebSocket opsiyonel.

Default:

* Polling 30–60 sn
* Background refetch
* Tab visibility check

---

# 1️⃣5️⃣ Code Splitting

* Route-based lazy import
* Feature-based chunk
* Admin panel ayrı chunk

---

# 1️⃣6️⃣ Testing Strategy

* Unit test (Redux slices)
* Component test (RTL)
* Integration test
* E2E (Playwright)

---

# 1️⃣7️⃣ Production Optimization

* Tree shaking
* Minified bundle
* Gzip/Brotli
* CDN static assets
* Cache headers

---

# 🎯 Final Mimari Özeti

MarketPulse Frontend:

* Domain-driven
* Redux Toolkit + React Query separation
* ShadCN-based design system
* Data-heavy optimized
* Role isolated
* SaaS scalable
* Production ready

---