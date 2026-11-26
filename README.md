# OTO•ARA•BUL — Automotive Catalog, Market Valuation & TR Tax Engine

[![Live Site](https://img.shields.io/badge/Live%20Site-otoarabul.com.tr-0ea5e9?style=flat-square&logo=googlechrome&logoColor=white)](https://otoarabul.com.tr)
[![Status](https://img.shields.io/badge/Status-Closed--Source%20Showcase-334155?style=flat-square)](#closed-source-notice)

[🇬🇧 English](README.md) · [🇹🇷 Türkçe](README.tr.md)

> **🇹🇷 Türkçe Özet:** **OTO•ARA•BUL** ([otoarabul.com.tr](https://otoarabul.com.tr)), **387** marka, **3.899** model, **6.663** kasa/nesil ve **28.086** doğrulanmış donanım paketini kapsayan; Türkiye ÖTV/KDV/MTV/87.04 ticari vergi simülasyonu, bu ayın sıfır km kampanyaları vitrini, sıfır & 2. el piyasa değerleme, fiyat alarmı ve teknik karşılaştırma sunan web, PWA ve native Android (Kotlin) platformudur. Detaylı Türkçe dokümantasyon için [README.tr.md](README.tr.md) dosyasına geçebilirsiniz.

---

## Overview

**OTO•ARA•BUL** is a production automotive intelligence platform live at **[otoarabul.com.tr](https://otoarabul.com.tr)** across Web, installable PWA, and a native **Kotlin Android** companion application. It unifies an exhaustive global and Turkish vehicle catalog with precision Turkish tax modeling, monthly OEM zero-km campaign tracking, verified market valuation, real-time FX/energy tariff tracking, and proactive user price alerts.

> This repository is a **public architecture & product showcase**. Application source code, valuation datasets, and Android build signing keys are kept private.

---

## Verified Catalog Scale

Audited database integrity across the full brand-to-trim hierarchy:

| Catalog Dimension | Verified Count | Integrity Status |
|---|---|---|
| Automotive Brands | **387** | 0 brands without models · 100% service-network coverage |
| Vehicle Models | **3,899** | 0 models without generations |
| Vehicle Generations | **6,663** | 0 generations without trims |
| Verified Trim Packages | **28,086** | **1,441,586** trim feature records · **118,241** second-hand market stats |
| Tracked Price History & Campaigns | **33,845** price snapshots | Live monthly zero-km OEM campaign showcase (`GET /api/campaigns`) |

---

## Core Features

- **Precision Turkish Automotive Tax Engine:** Models Turkish vehicle taxation rules (Law No. 4760 ÖTV brackets, GTİP 87.04 commercial vehicle ÖTV, KDV, MTV, ICE/Hybrid/EV powertrain profiles, >=40% local-assembly rules, disabled tax-exemption thresholds, and tax-bracket cliff detection).
- **Monthly Zero-KM Campaigns Showcase (`GET /api/campaigns`):** Dedicated hero spotlight and instant discount filtering/sorting (`only_campaign=1`, `sort=discount_desc`) highlighting verified manufacturer promotional pricing across Turkish dealers.
- **Zero-Km & Verified Second-Hand Valuation:** Multi-stage calibration pipelines across domestic and international reference datasets enforcing strict zero-fabricated-estimate standards and curated HD vehicle media deduplication.
- **Live Market & Energy Refresh Workers:** Background workers keep live FX rates, fuel prices, and EV charging tariffs synchronized for real-time ownership and operating cost comparisons.
- **Discovery & Side-by-Side Comparison:** Instant autocomplete search, multi-criteria technical filtering, in-place feature matrix search, and trim-level comparison (`/api/compare`).
- **Accounts, Price Alerts & Web Push:** Full user account lifecycle (email verification, password reset, permanent account deletion), favorites, recent views, trim-specific price & campaign alerts, and **Web Push** (`pywebpush`) notifications.
- **Native Kotlin Android App & Installable PWA:**
  - Native **Kotlin** Android app built via Gradle and automated GitHub Actions CI.
  - Web-to-Native JavaScript bridge (`?app=1` / `OtoAraBulApp/1.0`) enabling app-exclusive price/campaign bell alerts, notification tabs, and clean history-stack back navigation without redirect loops.
  - Background **`WorkManager`** worker polling user alerts to deliver native local Android notifications, paired with pull-to-refresh.
  - Installable **PWA** (`manifest.webmanifest` + Service Worker) for mobile browsers.

---

## Engineering & Security Highlights

- **Read-Only SQLite Production Serving (~83 MB Live RAM):** Catalog reads run on a volume-mounted read-only SQLite database for deterministic, sub-millisecond read latency and zero database egress overhead.
- **Strict CSP (`script-src` Hardening) & Self-Hosted Assets:** Eliminated `unsafe-inline` from `Content-Security-Policy` via event delegation and migrated all webfonts and icons (`Remixicon`, Tailwind CSS) to self-hosted static assets for privacy, speed, and zero external CDN reliance.
- **SSRF-Hardened Media Proxy:** Validates and restricts outbound image proxy requests with strict host allowlisting, IP validation, MIME-type verification, and max byte caps.
- **Traffic & Scraper Protection:** Custom request rate limiting, automated scraper User-Agent blocking, Gzip compression, and smart cache-control headers.
- **Dynamic SEO, KVKK & Google Play Compliance:** Server-rendered JSON-LD structured data, Open Graph / Twitter Cards, `sitemap.xml`, and full Turkish **KVKK** + Google Play Store compliance routes (privacy, cookie policy, terms, permanent self-service account deletion, and contact).
- **Hardened Container Runtime:** Non-root Docker (`python:3.12-slim`) running Gunicorn on **Railway** behind Cloudflare with automated `/health` probes.

---

## System Architecture

```mermaid
flowchart LR
    Web["Web and PWA Client (Self-Hosted Tailwind & Assets, Strict CSP, Web Push)"]
    Android["Kotlin Android App (Native JS Bridge, WorkManager Alerts, History Sync)"]
    Backend["Flask and Gunicorn Server (TR Tax & Campaign APIs, SSRF-Safe Media Proxy, Rate Limiter)"]
    Storage["Read-Only SQLite Catalog (28,086 Trims) + User Accounts DB"]
    Pipelines["Offline Data Pipelines (Price & Campaign Calibration, Audit, HD Photo Curation)"]

    Web -->|"HTTPS and Web Push"| Backend
    Android -->|"Native User-Agent and Background Sync"| Backend
    Backend -->|"Zero-Egress Reads and Alert Queries"| Storage
    Pipelines -->|"Audited and Calibrated Catalog Snapshots"| Storage
```

---

## Tech Stack

| Layer | Technologies |
|---|---|
| **Backend & Workers** | Python 3.12, Flask, Gunicorn, Waitress, `pywebpush`, `curl_cffi`, BeautifulSoup4, `cryptography` |
| **Database** | SQLite (read-only production catalog + user DB), MySQL/TiDB migration tooling |
| **Frontend & PWA** | Vanilla JavaScript (event-delegated strict CSP), Self-Hosted Tailwind CSS v3 & Fonts/Icons, Service Worker |
| **Mobile** | Kotlin, Android Studio / Gradle (KTS), WorkManager, GitHub Actions CI |
| **Infrastructure** | Docker (non-root container), Railway, Cloudflare |

---

## Screenshots & Live Preview

- **Live Web Platform:** [https://otoarabul.com.tr](https://otoarabul.com.tr)
- **Technical Walkthrough:** Detailed screenshots, Android app flows, and valuation/tax engine code walkthroughs are available during technical interviews.

---

## Closed-Source Notice

> **Note:** Source code, valuation calibration pipelines, and production databases are private for commercial and operational reasons. A **live demonstration and full code walkthrough** are available during technical interviews.
