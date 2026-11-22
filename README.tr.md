# OTO•ARA•BUL — Otomobil Katalog, Sıfır & 2. El Değerleme ve Vergi Motoru

[![Canlı Site](https://img.shields.io/badge/Canlı%20Site-otoarabul.com.tr-0ea5e9?style=flat-square&logo=googlechrome&logoColor=white)](https://otoarabul.com.tr)
[![Durum](https://img.shields.io/badge/Durum-Kapalı%20Kaynak%20Vitrin-d4af37?style=flat-square)](#kapalı-kaynak-notu)
[![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/Flask-Gunicorn-000000?style=flat-square&logo=flask&logoColor=white)](https://flask.palletsprojects.com/)
[![SQLite](https://img.shields.io/badge/SQLite-Salt%20Okunur%20Katalog-003B57?style=flat-square&logo=sqlite&logoColor=white)](https://www.sqlite.org/)
[![Kotlin](https://img.shields.io/badge/Android-Kotlin%20%2B%20WorkManager-7F52FF?style=flat-square&logo=kotlin&logoColor=white)](https://kotlinlang.org/)
[![PWA](https://img.shields.io/badge/PWA-Web%20Push%20%26%20Service%20Worker-5A0FC8?style=flat-square)](#temel-özellikler)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-Arayüz-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Docker](https://img.shields.io/badge/Docker-Non--Root%20Prod-2496ED?style=flat-square&logo=docker&logoColor=white)](https://www.docker.com/)

[🇬🇧 English](README.md) · [🇹🇷 Türkçe](README.tr.md)

---

## Genel Bakış

**OTO•ARA•BUL**, **[otoarabul.com.tr](https://otoarabul.com.tr)** adresinde Web, kurulabilir PWA ve native **Kotlin Android** uygulaması olarak canlı hizmet veren kapsamlı bir otomotiv veri ve karar destek platformudur. Dünya ve Türkiye araç kataloğunu; hassas Türk vergi mevzuatı simülasyonu, çok aşamalı ikinci el piyasa değerleme motoru, canlı döviz/yakıt/şarj tarifeleri ve kullanıcı fiyat alarmlarıyla birleştirir.

> Bu depo **herkese açık mimari ve ürün vitrinidir**. Kaynak kodlar, fiyat kalibrasyon veri setleri ve Android imzalama anahtarları gizlilik gereği private repoda tutulmaktadır.

---

## Doğrulanmış Katalog Kapsamı

Markadan donanım paketine kadar tam bütünlük denetiminden geçmiş veri tabanı ölçeği:

| Katalog Katmanı | Doğrulanmış Adet | Bütünlük Durumu |
|---|---|---|
| Otomobil Markası | **387** | Modelsiz marka: 0 |
| Araç Modeli | **3.899** | Nesilsiz model: 0 |
| Kasa / Nesil | **6.663** | Paketsiz kasa: 0 |
| Doğrulanmış Donanım Paketi | **27.965** | Yetim kayıt: 0 · %100 donanım ve yetkili servis ağı kapsamı |

---

## Temel Özellikler

- **Hassas Türk Otomotiv Vergi Motoru:** 4760 Sayılı ÖTV Kanunu dilimlerini, KDV ve MTV hesaplarını, içten yanmalı/hibrit/elektrikli güç aktarma profillerini, %40+ yerlilik kurallarını, engelli muafiyet üst limitlerini ve matrah uçurumu (vergi dilimi sıçraması) analizlerini modeller.
- **Sıfır Km & 2. El Piyasa Değerleme:** Yurt içi ve yurt dışı referans verilerle çok aşamalı otomatik fiyat kalibrasyonu, doğrulanmamış fiyat engelleme politikası ve HD görsel tekilleştirme/kürasyon hatları.
- **Canlı Piyasa & Enerji Tarifesi İşçileri:** Arka plan çalışanları güncel döviz kurlarını, akaryakıt fiyatlarını ve elektrikli araç şarj tarifelerini periyodik yenileyerek yakıt/kullanım maliyeti karşılaştırmalarını güncel tutar.
- **Arama, Filtreleme & Paket Karşılaştırma:** Anlık otomatik tamamlama, çok kriterli teknik filtreleme ve yan yana donanım/performans karşılaştırması.
- **Kullanıcı Hesapları, Fiyat Alarmları & Web Push:** E-posta doğrulamalı üyelik, şifre sıfırlama, favoriler, son incelenen araçlar, paket bazlı fiyat/kampanya alarmları ve **Web Push** (`pywebpush`) bildirimleri.
- **Native Kotlin Android Uygulaması & Kurulabilir PWA:**
  - Gradle ve GitHub Actions CI ile derlenen native **Kotlin** Android uygulaması.
  - Uygulamaya özel fiyat/kampanya çan alarmlarını ve bildirim sekmelerini etkinleştiren Web-Native JS köprüsü.
  - Arka planda alarmları kontrol edip yerel bildirim düşüren **`WorkManager`** işçisi, aşağı çekerek yenileme ve donanım geri tuşu desteği.
  - Mobil tarayıcılar için kurulabilir **PWA** (`manifest.webmanifest` + Service Worker).

---

## Mühendislik & Güvenlik Öne Çıkanları

- **Salt-Okunur SQLite Canlı Mimarisi:** Düşük gecikme ve sıfır veritabanı ağ çıkışı (egress) maliyeti için katalog okumaları TiDB/MySQL'den kalıcı hacme bağlı salt-okunur SQLite veritabanına taşındı.
- **SSRF Korumalı Görsel Proxy:** Dış görsel isteklerini izin verilen alan adları, IP doğrulaması, MIME türü kontrolü ve dosya boyutu sınırlarıyla güvence altına alır.
- **Trafik & Bot Koruması:** İstek hızı sınırlama (rate limiting), kazıyıcı (scraper) User-Agent engelleme, Gzip sıkıştırma ve önbellek başlıkları.
- **Dinamik SEO & KVKK Uyumluluğu:** Sunucu taraflı JSON-LD yapısal veri, Open Graph, dinamik `sitemap.xml` ve tam KVKK uyumluluk sayfaları (gizlilik, çerez politikası, kullanım koşulları, hesap silme, iletişim).
- **Güvenli Konteyner Dağıtımı:** Ters proxy uyumlu, root olmayan kullanıcıyla çalışan Docker (`python:3.12-slim`) ve Gunicorn kurulumu.

---

## Sistem Mimarisi

```mermaid
flowchart LR
    Web["Web ve PWA İstemcisi (Tailwind CSS, Service Worker, Web Push)"]
    Android["Kotlin Android Uygulaması (Native JS Köprüsü, WorkManager Alarmları)"]
    Backend["Flask ve Gunicorn Sunucusu (Vergi Motoru, SSRF Korumalı Medya Proxy, Rate Limiter)"]
    Storage["Salt-Okunur SQLite Katalog + Kullanıcı Veritabanı"]
    Pipelines["Çevrimdışı Veri Hatları (Fiyat Kalibrasyonu, Denetim, HD Fotoğraf Kürasyonu)"]

    Web -->|"HTTPS ve Web Push"| Backend
    Android -->|"Native Köprü ve Arka Plan Senkronizasyonu"| Backend
    Backend -->|"Düşük Gecikmeli Okuma ve Alarm Sorguları"| Storage
    Pipelines -->|"Denetlenmiş ve Kalibre Katalog Anlık Görüntüleri"| Storage
```

---

## Teknoloji Yığını

| Katman | Teknolojiler |
|---|---|
| **Backend & İşçiler** | Python 3.12, Flask, Gunicorn, Waitress, `pywebpush`, `curl_cffi`, BeautifulSoup4, `cryptography` |
| **Veritabanı** | SQLite (salt-okunur canlı katalog + kullanıcı DB), MySQL/TiDB geçiş araçları |
| **Frontend & PWA** | Vanilla JavaScript, Tailwind CSS, Service Worker, Web App Manifest |
| **Mobil** | Kotlin, Android Studio / Gradle (KTS), WorkManager, GitHub Actions CI |
| **Altyapı** | Docker (non-root konteyner), Ters Proxy / Cloudflare uyumlu |

---

## Canlı Önizleme & Görseller

- **Canlı Web Platformu:** [https://otoarabul.com.tr](https://otoarabul.com.tr)
- **Teknik İnceleme:** Android uygulama ekranları, vergi motoru senaryoları ve mimari kod incelemesi teknik görüşmelerde canlı gösterilebilir.

---

## Kapalı Kaynak Notu

> **Not:** Kaynak kodlar, piyasa değerleme kalibrasyon algoritmaları ve üretim veritabanları ticari ve operasyonel gizlilik nedeniyle kapalıdır. Teknik görüşme sırasında **canlı demo ve kod incelemesi (code walkthrough)** yapılabilir.
