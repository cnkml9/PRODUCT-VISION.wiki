# 📘 WIKI — DATA PROCESSING & INTELLIGENCE ENGINE
Proje: MarketPulse TR  
Durum: Production-Level Intelligence Spec  
Kapsam: MVP + Scale + ML-Ready  

---

# 1. Amaç

Data Processing & Intelligence Engine’in amacı:

- Snapshot verisini analiz etmek
- Satış tahmini üretmek
- Fiyat volatilitesi hesaplamak
- Rekabet yoğunluğu ölçmek
- Fırsat skorları üretmek
- Intelligence tablolarını beslemek

Bu katman ham veriyi ürüne dönüştürür.

---

# 2. Veri Kaynakları

Engine aşağıdaki tablolardan beslenir:

- OfferDailySnapshot
- ProductDailySnapshot
- CategoryDailyMetrics
- PriceChangeEvent
- StockChangeEvent
- Offer
- Product
- Seller

---

# 3. İşleme Katmanları

Engine 4 ana katmandan oluşur:

1. Aggregation Layer
2. Metric Calculation Layer
3. Scoring Layer
4. Analytics Persistence Layer

---

# 4. Aggregation Layer

Bu katman günlük snapshot verisini özetler.

## 4.1 Günlük Ürün Özet Hesabı

Her product için:

- min_price
- max_price
- avg_price
- median_price
- active_seller_count
- total_stock

Veri kaynağı:
OfferDailySnapshot

Sonuç:
ProductDailySnapshot güncellenir.

---

## 4.2 Kategori Günlük Özet

Her kategori için:

- product_count
- avg_price
- median_price
- min_price
- max_price
- price_std_dev

Sonuç:
CategoryDailyMetrics güncellenir.

---

# 5. Satış Tahmin Modeli

Marketplace satış verisini vermez.  
Satış tahmini stok değişiminden çıkarılır.

---

## 5.1 Stok Tabanlı Satış Tahmini

Mantık:

Eğer stok düşüyorsa satış olmuştur.

estimated_units_sold hesaplama:

units_sold = previous_stock - current_stock

Koşullar:

- previous_stock > current_stock
- Ani stok resetleri filtrelenir
- Negatif değerler ignore edilir

---

## 5.2 Günlük Satış Tahmini (Product Bazlı)

estimated_daily_sales:

Aynı ürüne ait tüm offer’ların units_sold toplamı.

estimated_monthly_sales:

Son 30 gün ortalaması * 30

Sonuç:
ProductAnalytics tablosuna yazılır.

---

# 6. Price Volatility Score

Volatilite, fiyatın ne kadar oynak olduğunu gösterir.

## Hesaplama:

Son 30 gün fiyat serisi alınır.

volatility_score = standard_deviation(price_series)

Alternatif normalize model:

volatility_index = std_dev / avg_price

Yorum:

- Düşük volatilite → stabil fiyat
- Yüksek volatilite → agresif rekabet

Sonuç:
ProductAnalytics.price_volatility_score

---

# 7. Competition Score

Rekabet yoğunluğu ölçülür.

## Faktörler:

- active_seller_count
- seller_churn_rate
- price_gap_range
- buybox_rotation_rate

Örnek skor:

competition_score =
    (seller_count * 0.4) +
    (price_gap_std * 0.3) +
    (buybox_rotation_rate * 0.3)

Yüksek skor → yoğun rekabet.

---

# 8. Seller Churn Rate

Son 30 gün içinde:

- Kaç seller geldi
- Kaç seller çıktı

churn_rate = (new_sellers + exited_sellers) / total_sellers

Rekabet stabil mi agresif mi anlaşılır.

---

# 9. Buybox Dominance Score

Bir seller’ın:

- Kaç gün buybox aldığı
- Toplam gün içindeki oranı

dominance_score = buybox_days / total_days

Bu skor:

- Agresif satıcıları
- Tekelleşmiş ürünleri
gösterir.

---

# 10. Category Opportunity Score

Kategori fırsat skoru çok kritiktir.

## Kullanılan metrikler:

- Ortalama satış hacmi
- Ortalama rekabet skoru
- Fiyat volatilitesi
- Ürün başına seller sayısı
- Fiyat segment boşluk analizi

---

## 10.1 Price Gap Index

Kategori içindeki fiyat dağılımı incelenir.

Eğer belirli fiyat bandında az ürün varsa:

gap_index yüksek çıkar.

Bu fırsat anlamına gelir.

---

## 10.2 Saturation Index

saturation_index = total_sellers / total_products

Yüksek değer → doygun pazar.

---

## 10.3 Opportunity Score

opportunity_score =
    (avg_sales * 0.4) -
    (competition_score * 0.3) -
    (saturation_index * 0.2) +
    (price_gap_index * 0.1)

Yüksek skor → giriş için uygun kategori.

Sonuç:
CategoryAnalytics tablosuna yazılır.

---

# 11. Intelligence Güncelleme Stratejisi

Engine batch çalışır.

## Günlük Batch

Her gece:

- ProductAnalytics hesaplanır
- CategoryAnalytics hesaplanır
- SellerAnalytics güncellenir

---

## Incremental Güncelleme

Büyük değişim varsa:

- Sadece etkilenen product recalculation

Bu maliyeti düşürür.

---

# 12. Veri Pipeline Akışı

OfferDailySnapshot  
→ ProductDailySnapshot  
→ ProductAnalytics  
→ CategoryDailyMetrics  
→ CategoryAnalytics  

Bu zincir kırılmaz.

---

# 13. Performans ve Ölçek

- Aggregation ayrı worker’da çalışır
- Analytics tabloları materialized gibi kullanılır
- Snapshot tablosu partition’lıdır
- Büyük hesaplamalar batch yapılır

---

# 14. MVP vs Scale

## MVP

- Günlük batch
- Basit stok bazlı satış tahmini
- Temel competition score

## Faz 2

- Rolling window hesaplama
- Buybox dominance
- Seller churn tracking

## Faz 3

- ML satış tahmini
- Demand prediction
- Sezonluk trend analizi

---

# 15. Bu Katman Ne Değildir?

- Gerçek satış garantisi vermez
- ERP sistemi değildir
- Repricing motoru değildir

Bu katman:

Marketplace Intelligence üretir.

---

# Sonuç

Bu Intelligence Engine:

- Scraping sistemiyle entegre
- Database design ile uyumlu
- Satış tahmini üretir
- Rekabet analizi çıkarır
- Fırsat skorları üretir
- SaaS ürün değerini oluşturur

---
