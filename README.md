# Multi-ATS Remote Job Tracker

A single-file browser web app (HTML/CSS/JS + IndexedDB) that polls public **Greenhouse**, **Ashby**, and **Lever** job boards directly from the browser, evaluates US-remote eligibility conservatively per company, and tracks active vs. delisted listings over time.

## Key Features
- **Zero-backend architecture:** Runs entirely in the browser with local persistence via IndexedDB and JSON backup export.
- **Auto-detected source onboarding:** Paste any Greenhouse, Ashby, or Lever career page URL to automatically resolve its public API endpoint.
- **Per-company US-remote rules & blacklist:** Supports strict US-only, US city/hub, NAMER + US address, and flexible rules with a custom case-sensitive location blacklist.
- **Feed reliability safeguards:** Suspicious-drop protection prevents empty or broken API responses from wiping out existing active job history, alongside 7-day unhealthy and 14-day stale source indicators.
- **Discovery & delisting tracking:** Preserves original discovery timestamps, reconciles delisted listings, supports per-job notes, and auto-archives delisted roles older than 6 months.

## Run Locally
Open `index.html` directly in any modern browser, or deploy the folder as a static site on Vercel / Cloudflare Pages / GitHub Pages.
