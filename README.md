# MilliSec Blue Team Final Project

**Müəllif:** Aytac Orucova

Bu repozitoriya MilliSec Blue Team final proyektinin hesabatını əhatə edir. Proyektdə Azure üzərində təhlükəsiz veb infrastruktur qurulub, Splunk ilə log monitorinqi və hücumların aşkarlanması təşkil edilib, Bitdefender GravityZone XDR ilə son nöqtələrin müdafiəsi təmin edilib.

📄 **Tam hesabat:** [Aytac_Orucova_Blue_Team_Project.pdf](./Aytac_Orucova_Blue_Team_Project.pdf)

---

## 🧰 İstifadə olunan texnologiyalar

| Sahə | Alətlər |
|---|---|
| Bulud | Microsoft Azure (VM, NSG) |
| Əməliyyat sistemi | Ubuntu Linux |
| Konteynerləşdirmə | Docker, Docker Compose |
| Veb server / Proxy | Nginx (reverse proxy) |
| Backend | Python Flask, PostgreSQL, JWT, bcrypt |
| Autentifikasiya | MFA (Google Authenticator / TOTP), RBAC |
| VPN | WireGuard |
| Şifrələmə | Let's Encrypt (Certbot), HTTPS |
| SIEM | Splunk Enterprise 10.4.0 |
| XDR | Bitdefender GravityZone XDR |
| Zəiflik skanı | Trivy |
| Bildiriş | Telegram Bot |
| Avtomatlaşdırma | GitHub, Python (Splunk REST API) |

---

## 📌 Proyektin mərhələləri

### Task 4 – Veb serverin qurulması
- Domen adı alınıb və DNS A record-lar konfiqurasiya edilib
- Sistem yenilənməsi və UFW firewall qaydaları tətbiq edilib
- Docker Compose ilə 4 komponent qurulub: `nginx-proxy`, `frontend`, `api`, `db`
- **External sayt** hamıya açıqdır və HTTPS ilə qorunur
- **Intranet sayt** yalnız WireGuard VPN şəbəkəsindən (`10.8.0.0/24`) əlçatandır, VPN olmadan `403 Forbidden` qaytarır
- Flask API-də JWT autentifikasiya, MFA (TOTP) və rol əsaslı giriş nəzarəti (RBAC) tətbiq edilib
- Şifrələr bcrypt ilə hash-lənib, MFA açarları ayrıca saxlanılır
- Docker image-ləri Trivy ilə skan edilib, debian OS paketlərində 0 HIGH/CRITICAL zəiflik qalıb

### Task 7, 8, 9 – Splunk SIEM
- Splunk Enterprise ayrıca Azure VM-də quraşdırılıb və HTTPS aktiv edilib
- HTTP Event Collector (HEC) vasitəsilə Docker konteyner logları (nginx, flask, postgres) Splunk-a ötürülür
- OWASP Top 10 əsasında **15 detection rule** yazılıb
- Rule-lar JSON formatında bu GitHub repozitoriyasında saxlanılır və Python skripti ilə Splunk REST API vasitəsilə avtomatik yüklənir (**Detection-as-Code**)
- Alert-lər Telegram Bot ilə real vaxtda bildiriş göndərir
- Hücum simulyasiyaları aparılıb: yanlış parol (401), MFA uğursuzluğu (403), brute-force/DDoS, SQL Injection
- **Millisec SOC Dashboard** hazırlanıb: ümumi hücum sayı, MTTD, MTTR, Top IP-lər, HTTP status kodları, OWASP kateqoriyaları üzrə panellər

### Task 12, 13 – XDR (Bitdefender GravityZone)
- Server və client maşınlara XDR agenti quraşdırılıb
- Workstation və Server üçün ayrı policy-lər yaradılıb (`MilliSec_Workstation_Policy`, `MilliSec_Server_Policy`)
- Maksimum qoruma konfiqurasiyası: On-Access Scanning (Aggressive), Advanced Anti-Exploit, Hyper Detect, Firewall + IDS
- Device Control ilə xarici yaddaş qurğuları bloklanıb, yalnız bir konkret USB cihazına istisna icazə verilib

---

## 🔄 Detection-as-Code iş axını

```
GitHub (rule.json) → git pull → Deploy skripti → Splunk REST API → Alert
```

Rule-lar SIEM-in daxilində əl ilə redaktə edilmir. Hər dəyişiklik GitHub-da JSON faylı kimi yazılır, commit və push edilir, sonra SIEM serverinə çəkilib API ilə yüklənir.

---

## 🛡️ Əhatə olunan OWASP Top 10 kateqoriyaları

A01 Broken Access Control · A02 Cryptographic Failures · A03 Injection (SQLi, XSS, Command Injection) · A04 Insecure Design · A05 Security Misconfiguration · A06 Vulnerable Components · A07 Authentication Failures · A08 Integrity Failures · A09 Logging Failures · A10 SSRF

---

## 📁 Repozitoriyanın məzmunu

```
Blue-Team-Project/
├── README.md
└── Aytac_Orucova_Blue_Team_Project.pdf
```

Detection rule-lar ayrıca repozitoriyada saxlanılır: `siem-detection-rules`
