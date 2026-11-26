# OTO•ARA•BUL — Otomobil Katalog, Sıfır & 2. El Değerleme ve Vergi Motoru

[![Canlı Site](https://img.shields.io/badge/Canlı%20Site-otoarabul.com.tr-0ea5e9?style=flat-square&logo=googlechrome&logoColor=white)](https://otoarabul.com.tr)
[![Durum](https://img.shields.io/badge/Durum-Kapalı%20Kaynak%20Vitrin-334155?style=flat-square)](#kapalı-kaynak-notu)

[🇬🇧 English](README.md) · [🇹🇷 Türkçe](README.tr.md)

---

## Genel Bakış

**OTO•ARA•BUL**, **[otoarabul.com.tr](https://otoarabul.com.tr)** adresinde Web, kurulabilir PWA ve native **Kotlin Android** uygulaması olarak canlı hizmet veren kapsamlı bir otomotiv veri ve karar destek platformudur. Dünya ve Türkiye araç kataloğunu; hassas Türk vergi mevzuatı simülasyonu, bu ayın sıfır km kampanya vitrini, doğrulanmış 2. el piyasa değerleme motoru, canlı döviz/yakıt/şarj tarifeleri ve kullanıcı fiyat alarmlarıyla birleştirir.

> Bu depo **herkese açık mimari ve ürün vitrinidir**. Kaynak kodlar, fiyat kalibrasyon veri setleri ve Android imzalama anahtarları gizlilik gereği private repoda tutulmaktadır.

---

## Doğrulanmış Katalog Kapsamı

Markadan donanım paketine kadar tam bütünlük denetiminden geçmiş veri tabanı ölçeği:

| Katalog Katmanı | Doğrulanmış Adet | Bütünlük Durumu |
|---|---|---|
| Otomobil Markası | **387** | Modelsiz marka: 0 · %100 yetkili servis ağı kapsamı |
| Araç Modeli | **3.899** | Nesilsiz model: 0 |
| Kasa / Nesil | **6.663** | Paketsiz kasa: 0 |
| Doğrulanmış Donanım Paketi | **28.086** | **1.441.586** donanım kaydı · **118.241** 2. el piyasa istatistiği |
| Fiyat Geçmişi & Kampanyalar | **33.845** fiyat kaydı | Canlı aylık sıfır km kampanya vitrini (`GET /api/campaigns`) |

---

## Temel Özellikler

- **Hassas Türk Otomotiv Vergi Motoru:** 4760 Sayılı ÖTV Kanunu dilimlerini, GTİP 87.04 ticari araç ÖTV hesaplamalarını, KDV ve MTV'yi, içten yanmalı/hibrit/elektrikli güç aktarma profillerini, %40+ yerlilik kurallarını, engelli muafiyet üst limitlerini ve matrah uçurumu analizlerini modeller.
- **Bu Ayın Sıfır Km Kampanyaları Vitrini (`GET /api/campaigns`):** Marka bazlı güncel kampanyalı sıfır km fiyatlarını, indirim oranı ve TL avantajına göre anlık filtreleme/sıralamayla (`only_campaign=1`, `sort=discount_desc`) ana sayfada öne çıkarır.
- **Sıfır Km & Doğrulanmış 2. El Piyasa Değerleme:** Yurt içi ve yurt dışı referans verilerle çok aşamalı otomatik fiyat kalibrasyonu, uydurma/doğrulanmamış 2. el tahminlerini engelleyen veri bütünlüğü politikası ve HD görsel tekilleştirme hatları.
- **Canlı Piyasa & Enerji Tarifesi İşçileri:** Arka plan çalışanları güncel döviz kurlarını, akaryakıt fiyatlarını ve elektrikli araç şarj tarifelerini periyodik yenileyerek yakıt/kullanım maliyeti karşılaştırmalarını güncel tutar.
- **Arama, Filtreleme & Paket Karşılaştırma:** Anlık otomatik tamamlama, odak kaybetmeden yerinde güncellenen donanım matrisi araması ve yan yana donanım/performans karşılaştırması.
- **Kullanıcı Hesapları, Fiyat Alarmları & Web Push:** E-posta doğrulamalı üyelik, şifre sıfırlama, kalıcı hesap silme, favoriler, son incelenen araçlar, paket bazlı fiyat/kampanya alarmları ve **Web Push** (`pywebpush`) bildirimleri.
- **Native Kotlin Android Uygulaması & Kurulabilir PWA:**
  - Gradle ve GitHub Actions CI ile derlenen native **Kotlin** Android uygulaması.
  - Uygulamaya özel fiyat/kampanya çan alarmlarını, bildirim sekmelerini ve döngüsüz donanım geri tuşu geçmiş yönetimini sağlayan Web-Native JS köprüsü (`?app=1` / `OtoAraBulApp/1.0`).
  - Arka planda alarmları kontrol edip yerel bildirim düşüren **`WorkManager`** işçisi ve aşağı çekerek yenileme desteği.
  - Mobil tarayıcılar için kurulabilir **PWA** (`manifest.webmanifest` + Service Worker).

---

## Mühendislik & Güvenlik Öne Çıkanları

- **Salt-Okunur SQLite Canlı Mimarisi (~83 MB Canlı RAM):** Düşük gecikme ve sıfır veritabanı ağ çıkışı (egress) maliyeti için katalog okumaları kalıcı hacme bağlı salt-okunur SQLite veritabanından servis edilir.
- **Sıkı CSP (`unsafe-inline` Olmadan) & Yerel Varlıklar:** Olay delegasyonu ile `Content-Security-Policy` `script-src` sertleştirildi; tüm fontlar ve ikonlar (`Remixicon`, Tailwind CSS) üçüncü parti CDN bağımlılığı olmadan yerel olarak sunuluyor.
- **SSRF Korumalı Görsel Proxy:** Dış görsel isteklerini izin verilen alan adları, IP doğrulaması, MIME türü kontrolü ve dosya boyutu sınırlarıyla güvence altına alır.
- **Trafik & Bot Koruması:** İstek hızı sınırlama (rate limiting), kazıyıcı (scraper) User-Agent engelleme, Gzip sıkıştırma ve önbellek başlıkları.
- **Dinamik SEO, KVKK & Google Play Uyumluluğu:** Sunucu taraflı JSON-LD yapısal veri, Open Graph, dinamik `sitemap.xml` ve tam KVKK + Google Play Store uyumluluk sayfaları (gizlilik, çerez politikası, kullanım koşulları, kalıcı hesap silme, iletişim).
- **Güvenli Konteyner Dağıtımı:** Cloudflare arkasında Railway üzerinde çalışan root olmayan Docker (`python:3.12-slim`) ve Gunicorn kurulumu.

---

## Sistem Mimarisi

```mermaid
flowchart LR
    Web["Web ve PWA İstemcisi (Yerel Tailwind & Varlıklar, Sıkı CSP, Web Push)"]
    Android["Kotlin Android Uygulaması (Native JS Köprüsü, WorkManager Alarmları, Geçmiş Senkronizasyonu)"]
    Backend["Flask ve Gunicorn Sunucusu (Vergi & Kampanya API'leri, SSRF Korumalı Medya Proxy, Rate Limiter)"]
    Storage["Salt-Okunur SQLite Katalog (28.086 Paket) + Kullanıcı Veritabanı"]
    Pipelines["Çevrimdışı Veri Hatları (Fiyat & Kampanya Kalibrasyonu, Denetim, HD Fotoğraf Kürasyonu)"]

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
| **Frontend & PWA** | Vanilla JavaScript (olay delegasyonlu sıkı CSP), Yerel Tailwind CSS v3 & Font/İkonlar, Service Worker |
| **Mobil** | Kotlin, Android Studio / Gradle (KTS), WorkManager, GitHub Actions CI |
| **Altyapı** | Docker (non-root konteyner), Railway, Cloudflare |

---

## Canlı Önizleme & Görseller

- **Canlı Web Platformu:** [https://otoarabul.com.tr](https://otoarabul.com.tr)
- **Teknik İnceleme:** Android uygulama ekranları, kampanya/vergi motoru senaryoları ve mimari kod incelemesi teknik görüşmelerde canlı gösterilebilir.

---

## Kapalı Kaynak Notu

> **Not:** Kaynak kodlar, piyasa değerleme kalibrasyon algoritmaları ve üretim veritabanları ticari ve operasyonel gizlilik nedeniyle kapalıdır. Teknik görüşme sırasında **canlı demo ve kod incelemesi (code walkthrough)** yapılabilir.
