---

# 📘 WIKI 8: Security & Compliance

**MarketPulse – Enterprise-Grade Security Architecture**

Bu doküman:

* Backend güvenlik mimarisi
* Frontend güvenlik önlemleri
* Veri güvenliği
* Event-driven güvenlik
* SaaS izolasyonu
* KVKK / GDPR uyumluluğu
* Loglama & audit
* Production hardening

konularını uçtan uca kapsar.

---

# 1️⃣ Güvenlik Yaklaşımı

MarketPulse için güvenlik:

* Sonradan eklenen bir katman değil
* Mimariye gömülü bir tasarım prensibidir

Temel ilkeler:

* Zero Trust yaklaşımı
* Least Privilege
* Defense in Depth
* Secure by Default
* Fail Secure

---

# 2️⃣ Authentication Architecture

## 2.1 Token Strategy

* JWT Access Token (15 dk)
* Refresh Token (7–30 gün)
* httpOnly Secure Cookie

Access token:

* Signed (RSA veya HMAC)
* Expiration zorunlu
* Minimal claim içerir

---

## 2.2 Refresh Token Güvenliği

Refresh token:

* DB’de hashed saklanır
* Rotation yapılır
* Reuse detection uygulanır

Eğer reuse tespit edilirse:

→ Tüm session invalid edilir.

---

## 2.3 Token Claims

```
sub
role
tenantId
permissions
exp
iat
```

Minimum bilgi prensibi uygulanır.

---

# 3️⃣ Authorization (Yetkilendirme)

## 3.1 Policy-Based Authorization

Backend:

```
RequireAdmin
RequireAnalyst
RequireTenantAccess
```

Controller + Handler seviyesinde kontrol edilir.

---

## 3.2 Row-Level Security (Multi-Tenant Hazırlık)

Her tabloda:

```
TenantId
```

Query filtreleri:

```
WHERE TenantId = currentUserTenantId
```

Global filter uygulanabilir.

---

# 4️⃣ API Güvenliği

---

## 4.1 Rate Limiting

Katmanlar:

* IP bazlı
* User bazlı
* Endpoint bazlı

Örnek:

```
/api/products → 100 req/min
/login → 5 req/min
```

Brute force engellenir.

---

## 4.2 Input Validation

* FluentValidation
* Model binding validation
* Max length limit
* Regex kontrolü

SQL Injection:

→ EF Core parametreli query ile doğal olarak engellenir.

---

## 4.3 Output Sanitization

Frontend:

* dangerouslySetInnerHTML kullanılmaz
* HTML escape edilir

Backend:

* Raw HTML dönmez
* DTO projection kullanır

---

# 5️⃣ XSS & CSRF Koruması

---

## 5.1 XSS

* httpOnly cookie
* CSP header
* No inline script
* Sanitized input

---

## 5.2 CSRF

Cookie-based auth varsa:

* SameSite=Strict
* CSRF token header

---

# 6️⃣ Transport Security

* HTTPS zorunlu
* HSTS header
* TLS 1.2+
* Reverse proxy termination (NGINX)

---

# 7️⃣ Data Security

---

## 7.1 Encryption At Rest

* PostgreSQL disk encryption
* Backup encryption
* Cloud KMS kullanımı

---

## 7.2 Encryption In Transit

* TLS
* Redis TLS
* RabbitMQ TLS

---

## 7.3 Sensitive Data Hashing

Şifreler:

```
BCrypt / Argon2
```

Plain text asla saklanmaz.

---

# 8️⃣ Event-Driven Security

RabbitMQ:

* Username/password
* Vhost isolation
* TLS connection
* Queue permission limit

Event payload:

* Sensitive veri taşınmaz
* Gereksiz field gönderilmez

---

# 9️⃣ Logging & Audit

---

## 9.1 Audit Log

Örnek:

```
UserId
Action
Entity
OldValue
NewValue
Timestamp
IP
```

Admin değişiklikleri mutlaka loglanır.

---

## 9.2 Security Log

* Failed login
* Rate limit breach
* Token reuse
* Suspicious activity

SIEM entegrasyonuna uygun format.

---

# 🔟 Compliance (KVKK / GDPR)

MarketPulse kişisel veri minimum tutar.

---

## 10.1 Data Minimization

* Gereksiz kullanıcı verisi saklanmaz
* Email + role yeterlidir

---

## 10.2 Right to Erasure

```
DELETE /api/users/{id}
```

Soft delete veya anonymization uygulanır.

---

## 10.3 Data Retention Policy

* Log retention: 90 gün
* Audit log: 1 yıl
* Analytics raw data: configurable

---

# 1️⃣1️⃣ Infrastructure Hardening

---

## 11.1 Container Security

* Non-root user
* Minimal base image
* Vulnerability scan (CI)

---

## 11.2 Secrets Management

* .env dosyası production’da kullanılmaz
* Secret Manager / Vault kullanılır

---

## 11.3 Firewall Rules

* DB public değil
* Redis public değil
* RabbitMQ public değil
* Sadece API dışarı açık

---

# 1️⃣2️⃣ DDoS & Abuse Koruması

* CDN
* WAF
* Rate limiting
* Suspicious IP blocking

---

# 1️⃣3️⃣ Monitoring & Incident Response

---

## 13.1 Alerting

* 5xx spike
* CPU spike
* Memory spike
* Unauthorized access attempt

---

## 13.2 Incident Flow

```
Detect
↓
Contain
↓
Investigate
↓
Fix
↓
Post-mortem
```

---

# 1️⃣4️⃣ Security Testing

* Unit test (authorization)
* Integration test (role check)
* Penetration test
* Dependency scanning
* SAST / DAST

---

# 🎯 Sonuç

MarketPulse Security:

* Defense in Depth
* Token secure
* Role isolated
* Multi-tenant hazır
* KVKK/GDPR compliant
* Event-driven secure
* Infra hardened
* SaaS production ready

---

Şimdi sistem artık:

* Backend güçlü
* Intelligence güçlü
* Frontend güçlü
* Security enterprise seviyesinde

