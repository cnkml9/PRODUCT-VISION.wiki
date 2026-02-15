# 📘 WIKI 11: Product Analytics & Growth

**MarketPulse – Data-Driven Growth & Monetization Strategy**

Bu doküman:

* Ürün analitik altyapısı
* KPI framework
* Growth funnel tasarımı
* Activation & retention stratejileri
* Monetization optimizasyonu
* Deney (A/B test) sistemi
* Viral & organik büyüme mekanizmaları

konularını kapsar.

---

# 1️⃣ Growth Felsefesi

MarketPulse büyümesi:

```
Veri → İçgörü → Optimizasyon → Deney → Ölçekleme
```

Sezgi değil, metrik bazlı karar.

---

# 2️⃣ North Star Metric

MarketPulse için en kritik metrik:

> 📊 Weekly Active Decision Makers (WADM)

Tanım:

Haftada en az 1 ürün analiz eden aktif kullanıcı.

Neden?

* Gerçek değer kullanım üzerinden ölçülür
* Vanity metric değil
* Gelirle direkt ilişkili

---

# 3️⃣ KPI Framework

---

## 3.1 Acquisition KPI

* Website conversion rate
* Cost per acquisition (CPA)
* Organic vs Paid traffic oranı
* Extension install sayısı

---

## 3.2 Activation KPI

Kullanıcı ilk değer anını yaşıyor mu?

Activation event:

```
First Product Analyzed
```

Ölçüm:

* Signup → First Analysis süresi
* Activation rate (%)

---

## 3.3 Engagement KPI

* Weekly Active Users
* Ortalama analiz sayısı
* Ortalama session süresi
* Trending page ziyaret oranı

---

## 3.4 Retention KPI

* 7-day retention
* 30-day retention
* Churn rate
* Subscription renewal rate

---

## 3.5 Revenue KPI

* MRR (Monthly Recurring Revenue)
* ARPU
* LTV
* LTV / CAC oranı

---

# 4️⃣ Event Tracking Architecture

Frontend + Backend event üretir.

---

## 4.1 Frontend Events

Örnek:

```
product_viewed
analysis_triggered
filter_applied
plan_clicked
upgrade_started
```

---

## 4.2 Backend Events

```
score_recalculated
trend_detected
api_key_created
subscription_upgraded
```

---

## 4.3 Event Pipeline

```
App
 ↓
Event Collector API
 ↓
Event Store
 ↓
Analytics DB
 ↓
Dashboard / BI
```

---

# 5️⃣ Funnel Tasarımı

---

## 5.1 Ana Funnel

```
Visitor
 ↓
Signup
 ↓
First Product Analysis
 ↓
Saved Product
 ↓
Upgrade
```

Her adım optimize edilir.

---

## 5.2 Drop-Off Analizi

Her adımda:

* % kaç kullanıcı düşüyor?
* Hangi sayfada?
* Hangi cihazda?

---

# 6️⃣ Activation Optimizasyonu

---

## 6.1 First Value Moment

Kullanıcı ilk 2 dakika içinde:

* Örnek ürün gösterilir
* Demo skor gösterilir
* Hızlı analiz yapılır

Amaç:

> “Vay be” anı yaratmak.

---

## 6.2 Guided Onboarding

Adımlar:

1. Hoş geldin
2. Hedef kategori seç
3. İlk analiz yap
4. Ürün kaydet

---

# 7️⃣ Retention Stratejileri

---

## 7.1 Weekly Insight Email

Kullanıcıya:

* Bu hafta trend olan ürünler
* Kaydettiğin ürünün değişimi
* Risk uyarısı

gönderilir.

---

## 7.2 Saved Product Alert

Eğer:

* Trend düşerse
* Score değişirse
* Risk artarsa

Push / email gönderilir.

---

## 7.3 Habit Loop

Kullanıcı haftalık kontrol alışkanlığı kazanmalı.

---

# 8️⃣ Monetization Growth

---

## 8.1 Free → Pro Dönüşüm

Free plan:

* Sınırlı analiz
* Trend erişimi kısıtlı

Pro:

* Sınırsız analiz
* AI insight
* API access

---

## 8.2 Paywall Optimizasyonu

* Limit dolunca gösterilir
* Value reminder yapılır
* Demo insight gösterilir

---

## 8.3 Pricing Deneyleri

* A/B pricing test
* Annual discount test
* Feature bundling test

---

# 9️⃣ A/B Testing Framework

---

## 9.1 Test Alanları

* Pricing page
* Onboarding flow
* Paywall wording
* CTA button rengi
* Dashboard layout

---

## 9.2 Test Süreci

```
Hipotez
 ↓
Variant oluştur
 ↓
%50 / %50 dağıt
 ↓
Metric ölç
 ↓
Stat significance kontrol
 ↓
Karar
```

---

# 🔟 Viral Growth Mekanizmaları

---

## 10.1 Shareable Insight

Kullanıcı:

“Bu ürün %87 MarketScore aldı”

→ Sosyal medyada paylaşabilir.

Watermark ile viral yayılım sağlanır.

---

## 10.2 Referral Program

* 1 arkadaş getir → 1 hafta Pro
* 5 arkadaş → 1 ay Pro

---

## 10.3 Extension Growth

Browser extension viral etki yaratır.

---

# 1️⃣1️⃣ Data-Driven Roadmap

Yeni feature eklenirken:

* Kullanıcı talebi
* Kullanım sıklığı
* Gelire etkisi

değerlendirilir.

---

# 1️⃣2️⃣ Churn Analizi

Churn eden kullanıcı için:

* Son kullanılan feature
* Son login tarihi
* Aktivasyon yapmış mı?
* Fiyat hassasiyeti?

Churn segment edilir.

---

# 1️⃣3️⃣ Long-Term Growth Engine

MarketPulse büyümesi:

1. Intelligence kalitesi artar
2. Kullanıcı güveni artar
3. Paylaşım artar
4. API müşterisi artar
5. Enterprise gelir gelir

Flywheel oluşur.

---

# 🎯 Sonuç

MarketPulse artık:

* Teknik olarak güçlü
* Güvenli
* Ölçeklenebilir
* Cross-platform hazır
* Growth odaklı
* Monetization optimize



