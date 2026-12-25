<div align="center">

# 🩺 Health Deck

**A lightweight, single-file personal health tracking web app built with Material Design 3 (Material You) — standalone or Blogger-ready.**

![Version](https://img.shields.io/badge/version-1.2.0-006495)
![License](https://img.shields.io/badge/license-CC%20BY%204.0-green)
![Languages](https://img.shields.io/badge/languages-EN%20%7C%20PT--BR%20%7C%20ES-blue)
![Architecture](https://img.shields.io/badge/architecture-Single--File%20HTML%20(Blogger%20Ready)-orange)

🇺🇸 **English** &nbsp;|&nbsp; [🇧🇷 Português (Brasil)](README.pt-BR.md) &nbsp;|&nbsp; [🇪🇸 Español](README.es.md)

</div>

> Currently featuring the **Insulin & Blood Glucose Calculator** module, with **Blood Pressure** tracking planned for upcoming releases.

---

## Features

- **Blood Glucose & Insulin Dose Calculator**
  - Automatic correction and carbohydrate bolus calculation based on your active profile (Target, ISF, and Carb-to-Insulin Ratio).
  - Stacking protection toggle (*"Correction taken less than 2 hours ago?"*).
  - High-glucose emergency alert (> 500 mg/dL).
  - Meal/time tags, 1–5 feeling scale, applied doses (Glargine, Lispro, Correction), and notes.
- **Food & Carbohydrate Manager**
  - Enter total carbs manually or build meals from a searchable food list.
  - Register custom foods (grams or units) with local storage and cloud sync.
  - Export food tables to **WhatsApp, PDF, CSV, Excel (.XLSX), TXT, HTML, and PNG Images**.
- **Multiple Calculation Profiles**
  - Switch between preset or custom manual profiles with reference dates.
  - Share profile parameters via WhatsApp, Native Share, TXT, or JSON.
- **Unified History & Rich Exports**
  - Filter by **date range** (interactive dual-thumb slider) and **data source** (*All / Local / Cloud*).
  - Sort by newest, oldest, dose, or blood glucose.
  - Multi-select and export to **WhatsApp, PDF (Portrait/Landscape A4), Social Images (9:16, 1:1, 4:5, 16:9 + preview/zoom/ZIP), Printable HTML Report, CSV, Excel (.XLSX), and TXT**.
- **Google Sheets Cloud Sync (Optional)**
  - Real-time two-way sync via **Google Apps Script** (included inside Settings) with optional CSV fallback.
  - Built-in **Audit Log** and **Deleted Items** viewer.
- **Internationalization (i18n)**
  - Supports **English** (default), **Português (BR)**, and **Español**.
  - Automatic browser language detection with manual override in Settings.
- **Themes & Layout**
  - **Light**, **Dark**, and **AMOLED** themes.
  - Fullscreen App Mode / Embedded Blog Mode toggle.
  - Local **JSON Backup & Restore** (full or selective).

---

## How to Use

### Option 1: Blogger (Recommended)
1. Open [index.html](index.html) and copy its entire contents.
2. In your Blogger dashboard, create a new **Page** or **Post** and switch to **HTML view**.
3. Paste the code and publish.

### Option 2: Local / Static Hosting
1. Clone or download this repository:
   ```bash
   git clone https://github.com/chyri1/health-deck.git
   ```
2. Open `index.html` directly in any modern browser.

---

## Privacy & Data

- All data is stored **locally in your browser** (`localStorage`) by default.
- Cloud sync with Google Sheets is **100% optional** and connects only to the Google Apps Script URL you configure yourself.
- No third-party analytics, trackers, or external backend servers.

---

## Project Timeline & Roadmap

- **Nov 4, 2026** — Project started as a simple, basic single-file insulin dose calculator.
- **Nov 19, 2026** — Added multi-profile support (preset & custom calculation profiles).
- **Nov 20, 2026** — Added real-time Google Sheets cloud sync (Apps Script), audit logs, deleted items tracking, and ID-based profile linking.
- **Dec 21, 2026 (`v1.0.0`)** — First public GitHub release as **Health Deck**, with full `EN / PT-BR / ES` localization, rich exports, and Blogger-safe Unicode support.
- **Upcoming** — Blood Pressure tracking module & unified health dashboard.

---

## Disclaimer

This tool is intended for personal tracking and informational purposes only. It does **not** replace professional medical advice, diagnosis, or treatment. Always follow the prescriptions and guidance of your healthcare provider.

---

## License

Licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE).  
Created by [Chyri](https://www.chyri.com.br/).
