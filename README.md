# Docker Tabanlı Kurumsal ITSM ve Yardım Masası Ortamı (osTicket & MariaDB)

Kurumsal IT Helpdesk operasyonlarını, SLA (Hizmet Seviyesi Anlaşması) yönetimini ve SOC L1 güvenlik eskalasyon süreçlerini simüle etmek amacıyla Docker Compose üzerinde kurgulanan konteynerize ITSM laboratuvarı.

---

## 🏗️ Konteyner Mimarisi (`docker-compose.yml`)

| Servis Adı | İmaj | Görev ve Ağ Yapılandırması |
| :--- | :--- | :--- |
| **osticket-web** | `devinsolutions/osticket:latest` | Nginx + PHP-FPM tabanlı osTicket web ve yönetim arayüzü (`8080:80` port yönlendirmesi) |
| **osticket-db** | `mariadb:10.11` | Destek talepleri, kullanıcı kayıtları ve SLA metriklerini kalıcı depolayan (`db_data` volume) veritabanı |
| **itsm-net** | Docker Bridge Network | Web ve veritabanı konteynerleri arasında izole iç iletişim ağı |

---

## 📋 Yapılandırılan ITSM ve SOC Süreçleri

* **SLA Politikaları:** Kritik güvenlik/erişim kesintileri için **4 Saat (`Critical Incident SLA`)**, standart yetkilendirme talepleri için **24 Saat (`Standard Request SLA`)** çözüm hedefleri tanımlandı.
* **Yardım Konuları (Help Topics):** `Active Directory & Account Lockout` ve `Security Incident & SOC Escalation` kategorileri oluşturularak kritik SLA planlarına bağlandı.
* **Olay ve Talep Yönetimi (Incident & Request Fulfillment):**
  * **#975183 (Closed):** 5 hatalı parola denemesi sonrası oluşan AD hesap kilidi (Event ID 4740) kimlik doğrulaması sonrası çözüldü ve kapatıldı.
  * **#172852 (Open - SOC Escalation):** `CLIENT01` üzerinde GPO ile engellenen yetkisiz USB bellek erişim denemesi SOC L1 incelemesine aktarıldı.
  * **#375602 (Open - High Priority):** Yeni personel için `GRP-Finance` ağ paylaşım klasörü erişim talebi açıldı.

---

## 📸 Uygulama Kanıtları ve Ekran Görüntüleri

### 1. Hizmet Seviyesi Anlaşmaları (SLA Plans) Yapılandırması
![SLA Plans](screenshots/01-sla-policies.png)

### 2. Açık Destek Talepleri ve Güvenlik Eskalasyon Kuyruğu
![Open Tickets Queue](screenshots/02-open-tickets-queue.png)

### 3. AD Hesap Kilidi (Event ID 4740) Çözüm Kaydı
![Closed Ticket Resolution](screenshots/03-closed-ticket-resolution.png)

---

## 🚀 Kurulum ve Çalıştırma

    git clone https://github.com/Frkn97/ITSM-Helpdesk-Docker-Lab.git
    cd ITSM-Helpdesk-Docker-Lab
    docker compose up -d

---

## 🛡️ Güvenlik ve Yedekleme (Backup & Hardening)

* **Kimlik Bilgisi Yönetimi:** Üretim ortamlarında hassas veritabanı ve yönetici parolaları `.env` dosyası üzerinden izole edilir (örnek şablon: `.env.example`).
* **Veritabanı Yedekleme (`mysqldump`):** Destek taleplerinin ve SLA kayıtlarının periyodik yedeğini almak için:

      docker exec osticket-db mysqldump -u osticket -pHusmekDb2026! osticket > osticket_backup_$(date +%F).sql
