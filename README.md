# ATHER Governance Intelligence Platform

## Run locally
1. Download and unzip `ather_governance_platform.zip`.
2. Open `index.html` in a modern browser (Chrome / Edge recommended).
3. Internet access is needed for Google Fonts and Chart.js CDN. Core navigation and page content work locally; charts require Chart.js to load.
4. For a local server (recommended), open a terminal in this folder and run:
   - Windows: `py -m http.server 8000`
   - macOS/Linux: `python3 -m http.server 8000`
   Then visit http://localhost:8000

## Contents
- `index.html` — complete responsive interactive website
- `data/board.csv` — board roster and profile research notes
- `data/ownership.csv` — selected September 2025 shareholder data and caveats
- `data/competitors.csv` — illustrative perceptual-map positioning coordinates
- `data/risks.csv` — analyst-assigned risk register
- `SOURCES_AND_METHODOLOGY.md` — URLs, report dates, page references and data caveats
- `EXECUTIVE_SUMMARY.md` — project summary

## Important
The competitor map and risk scores are analytical illustrations, not survey data or Ather-reported ratings. The shareholder information is a secondary-source snapshot and must be reconciled with the latest BSE/NSE filing. Board biographies and committee assignments should be checked against the latest official director profiles and corporate governance disclosures before final academic submission.

## Sharing with another computer
- Send the ZIP file to the recipient (email, Drive, Teams, etc.). They should extract it and open `index.html`.
- The website is a static site and can be hosted publicly using GitHub Pages, Netlify Drop or another static hosting service. Upload the extracted folder; use `index.html` as the entry point.
- A public clickable URL requires deployment to a hosting account/domain. This project has not been published to a public host, so the download link is a project file, not a public website URL.
- Chart.js and Google Fonts are loaded from CDNs; an internet connection is required for charts/fonts. Review images are remote editorial images and require internet access.
