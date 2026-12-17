# scannerfrontexp

Warm-premium **FootScaner** frontend — the same React application that runs on the Raspberry Pi hotspot.

This repository's root serves the built React app (`index.html` + `assets/`), so GitHub Pages shows the current production frontend. The previous static demo pages are kept, unchanged, in [`backup-static-demo/`](backup-static-demo/) as a rollback reference.

## Live UI demo

For stakeholders: **[demo/](demo/)** — starts with the two-step portal consent flow (policy version 2026-12-16, updated intake fields and guardian-consent confirmation), then opens the React app in demo mode. The scan is simulated for 7 seconds and uses the bundled example result; no Pi or backend is required.

The demo includes:

- Enlarged-photo **split left / right flatfoot reference belt** (Option B; left example mirrored, right example as-is)
- Two-section recommendations: routine low-risk products first, then **“Based on clinician advice”**
- Grade-based insole **variants** (`Variant / Вариант` badge) and the **New client / Новый клиент** button in the sidebar
- Static sample reports: specialist **[report_ru.html](report_ru.html)** / **[report_en.html](report_en.html)** and customer **[customer_report_ru.html](customer_report_ru.html)** / **[customer_report_en.html](customer_report_en.html)**
- Footwear intake illustrations: **Twemoji** (CC-BY 4.0, https://github.com/jdecked/twemoji)

Service-only settings are hidden in the demo. Product links are placeholders; recommendation samples use precomputed demo profiles so the page works without a backend.

## What is active

- Warm-premium light theme and Espresso & Bronze dark theme
- Strict RU / EN separation
- Updated portal policy, intake fields and consent confirmation
- Scan flow with progress, result page, and enlarged comparison modal with split foot references
- Recommendation page with standard and clinician sections and grade-based variants
- Static specialist and customer reports (RU/EN)
- TURBO pressure map produced from real scans by the Pi backend
- Service diagnostics, logs, SSH terminal, and Wi-Fi / Hotspot settings

The live device is served at `http://footscaner.local/` (also `192.168.1.221` and hotspot `10.42.0.1`).

## Demo mode

On GitHub Pages, pressing **начать сканирование** runs a 7-second simulated scan and then shows the bundled example result — no Pi backend required. The measurement table is filled with the values of that example image.
