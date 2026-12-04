# GL Business Command Center & SO Field Portal (v44 Cloud Sync)

## Included Files
1. `index.html` — Master Regional Head Command Center (v44 with Two-Way Cloud Sync)
2. `so_portal.html` — SO Field Portal (Gold Loan & Insurance Read-Only View + Live Cloud Retail Leads Entry)
3. `Google_Apps_Script_Backend.gs` — Google Sheet Cloud Sync Backend Script
4. `manifest.json` & `sw.js` — PWA offline & auto-cache-refresh support

## 3-Minute Cloud Sync Setup (SO Phone -> Your Master Portal)
1. Open **Google Sheets** (sheets.google.com) -> Create a new blank sheet.
2. Click **Extensions -> Apps Script**, paste the full code from `Google_Apps_Script_Backend.gs`, and click **Save**.
3. Click **Deploy -> New deployment** -> Type: **Web app** -> Execute as: **Me** -> Who has access: **Anyone** -> **Deploy**.
4. Copy the generated **Web App URL** (`https://script.google.com/macros/s/.../exec`).
5. Open your Master Portal (`index.html`) -> go to **`📋 Retail Leads`** -> paste the Web App URL -> click **Connect Cloud**.
6. Click **Copy SO Portal Link** (or **Send SO Link on WhatsApp**) and share that link with your team. The link automatically carries the Cloud connection so every lead submitted by an SO appears directly in your Master Portal and Google Sheet!
