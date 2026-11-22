# OTO•ARA•BUL — Automotive Catalog, Market Valuation & TR Tax Engine

[![Live Site](https://img.shields.io/badge/Live%20Site-otoarabul.com.tr-0ea5e9?style=flat-square&logo=googlechrome&logoColor=white)](https://otoarabul.com.tr)
[![Status](https://img.shields.io/badge/Status-Closed--Source%20Showcase-d4af37?style=flat-square)](#closed-source-notice)
[![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/Flask-Gunicorn-000000?style=flat-square&logo=flask&logoColor=white)](https://flask.palletsprojects.com/)
[![SQLite](https://img.shields.io/badge/SQLite-Read--Only%20Catalog-003B57?style=flat-square&logo=sqlite&logoColor=white)](https://www.sqlite.org/)
[![Kotlin](https://img.shields.io/badge/Android-Kotlin%20%2B%20WorkManager-7F52FF?style=flat-square&logo=kotlin&logoColor=white)](https://kotlinlang.org/)
[![PWA](https://img.shields.io/badge/PWA-Web%20Push%20%26%20Service%20Worker-5A0FC8?style=flat-square)](#core-features)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-UI-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Docker](https://img.shields.io/badge/Docker-Non--Root%20Prod-2496ED?style=flat-square&logo=docker&logoColor=white)](https://www.docker.com/)

[🇬🇧 English](README.md) · [🇹🇷 Türkçe](README.tr.md)

> **🇹🇷 Türkçe Özet:** **OTO•ARA•BUL** ([otoarabul.com.tr](https://otoarabul.com.tr)), 387 marka, 3.899 model, 6.663 kasa/nesil ve 27.965 doğrulanmış donanım paketini kapsayan; Türkiye ÖTV/KDV/MTV vergi simülasyonu, sıfır & 2. el piyasa değerleme, fiyat alarmı ve teknik karşılaştırma sunan web, PWA ve native Android (Kotlin) platformudur. Detaylı Türkçe dokümantasyon için [README.tr.md](README.tr.md) dosyasına geçebilirsiniz.

---

## Overview

**OTO•ARA•BUL** is a production automotive intelligence platform live at **[otoarabul.com.tr](https://otoarabul.com.tr)** across Web, installable PWA, and a native **Kotlin Android** companion application. It unifies an exhaustive global and Turkish vehicle catalog with precision Turkish tax modeling, multi-stage market valuation, real-time FX/energy tariff tracking, and proactive user price alerts.

> This repository is a **public architecture & product showcase**. Application source code, valuation datasets, and Android build signing keys are kept private.

---

## Verified Catalog Scale

Audited database integrity across the full brand-to-trim hierarchy:

| Catalog Dimension | Verified Count | Integrity Status |
|---|---|---|
| Automotive Brands | **387** | 0 brands without models |
| Vehicle Models | **3,899** | 0 models without generations |
| Vehicle Generations | **6,663** | 0 generations without trims |
| Verified Trim Packages | **27,965** | 0 orphan trims · 100% feature & service-network coverage |

---

## Core Features

- **Precision Turkish Automotive Tax Engine:** Models Turkish vehicle taxation rules (Law No. 4760 ÖTV brackets, KDV, MTV, ICE/Hybrid/EV powertrain profiles, >=40% local-assembly rules, disabled tax-exemption thresholds, and tax-bracket cliff detection).
- **Zero-Km & Second-Hand Market Valuation:** Automated multi-stage calibration pipelines across domestic and international reference datasets with strict zero-unverified-price enforcement and curated HD vehicle media deduplication.
- **Live Market & Energy Refresh Workers:** Background workers keep live FX rates, fuel prices, and EV charging tariffs synchronized for real-time ownership and operating cost comparisons.
- **Discovery & Side-by-Side Comparison:** Instant autocomplete search, multi-criteria technical filtering, and trim-level comparison (`/api/compare`).
- **Accounts, Price Alerts & Web Push:** Full user account lifecycle (email verification, password reset), favorites, recent views, trim-specific price & campaign alerts, and **Web Push** (`pywebpush`) notifications.
- **Native Kotlin Android App & Installable PWA:**
  - Native **Kotlin** Android app built via Gradle and automated GitHub Actions CI.
  - Web-to-Native JavaScript bridge enabling app-exclusive price/campaign bell alerts and notification tabs.
  - Background **`WorkManager`** worker polling user alerts to deliver native local Android notifications, paired with pull-to-refresh and hardware back navigation.
  - Installable **PWA** (`manifest.webmanifest` + Service Worker) for mobile browsers.

---

## Engineering & Security Highlights

- **Read-Only SQLite Production Serving:** Migrated catalog reads from remote TiDB/MySQL into a volume-mounted read-only SQLite database for deterministic, sub-millisecond read latency and zero database egress overhead.
- **SSRF-Hardened Media Proxy:** Validates and restricts outbound image proxy requests with strict host allowlisting, IP validation, MIME-type verification, and max byte caps.
- **Traffic & Scraper Protection:** Custom request rate limiting, automated scraper User-Agent blocking, Gzip compression, and smart cache-control headers.
- **Dynamic SEO & Legal Compliance:** Server-rendered JSON-LD structured data, Open Graph / Twitter Cards, `sitemap.xml`, and full Turkish **KVKK** compliance routes (privacy, cookie policy, terms, account deletion, and contact).
- **Hardened Container Runtime:** Non-root Docker (`python:3.12-slim`) running Gunicorn behind reverse-proxy trust configuration and automated `/health` probes.

---

## System Architecture

```mermaid
flowchart LR
    Web["Web and PWA Client (Tailwind CSS, Service Worker, Web Push)"]
    Android["Kotlin Android App (Native JS Bridge, WorkManager Alerts)"]
    Backend["Flask and Gunicorn Server (TR Tax Engine, SSRF-Safe Media Proxy, Rate Limiter, FX/Fuel Workers)"]
    Storage["Read-Only SQLite Catalog + User Accounts DB"]
    Pipelines["Offline Data Pipelines (Price Calibration, Audit, HD Photo Curation)"]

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
| **Frontend & PWA** | Vanilla JavaScript, Tailwind CSS, Service Worker, Web App Manifest |
| **Mobile** | Kotlin, Android Studio / Gradle (KTS), WorkManager, GitHub Actions CI |
| **Infrastructure** | Docker (non-root container), Reverse Proxy / Cloudflare-ready |

---

## Screenshots & Live Preview

- **Live Web Platform:** [https://otoarabul.com.tr](https://otoarabul.com.tr)
- **Technical Walkthrough:** Detailed screenshots, Android app flows, and valuation/tax engine code walkthroughs are available during technical interviews.

---

## Closed-Source Notice

> **Note:** Source code, valuation calibration pipelines, and production databases are private for commercial and operational reasons. A **live demonstration and full code walkthrough** are available during technical interviews.
