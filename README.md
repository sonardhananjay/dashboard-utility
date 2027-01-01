# Dashboard Utility

A free-standing browser-based job search tracker and graphical dashboard. No backend, installation, API keys or account login is required. It tracks applications and career portal registrations, separates verified submissions from drafts, and prevents obvious duplicates.

**Live app:** https://job-search-dashboard-ds.djay1984.chatgpt.site

## Files

| File | Purpose |
| --- | --- |
| [index.html](index.html) | Complete application; open locally in a modern browser |
| [sample.csv](sample.csv) | Fictional demonstration data, with several outcomes and verification states |
| [blank-template.csv](blank-template.csv) | Empty, ready-to-fill CSV with required headers |
| [USER_GUIDE.md](USER_GUIDE.md) | Detailed step-by-step setup, column reference, and troubleshooting |

## Quick start

1. Open the live app or download/clone the repository and open `index.html` in Chrome, Edge, Firefox, or Safari.
2. Download `sample.csv` and choose **Import CSV**. The demo produces 4 confirmed applications, 2 verified registrations, 1 pending response, 2 positive outcomes, and 1 rejection (9 records including unverified ones).
3. To start your own tracker, remove the fictional example rows using **Clear all local records** (only after backing up any real records). Open `blank-template.csv` in Excel or Google Sheets and add your own records.
4. Save the completed sheet as CSV UTF-8, then import it. Or use **Add record** for one-at-a-time updates.
5. Filter, update statuses, export records, and print/save a PDF of the chart dashboard.

## Privacy

Your records are stored in browser-local storage, not on a server. This application does not connect to your email, LinkedIn or other portals and cannot verify submissions itself. Only import data you have permission to use. Use fictional data for demos. Export backups regularly: clearing browser storage removes local records. Never include passwords, OTPs, identification numbers or confidential attachments in the CSV.

See [USER_GUIDE.md](USER_GUIDE.md) for complete instructions and the supported field values.
