# AI Cost Comparator

A lightweight, standalone web tool for estimating monthly spend across frontier coding APIs, Cursor seats, and cloud GPU rentals, paired with two free practical cost-control checklists.

- **Live URL:** https://ai-cost-comparator-production.up.railway.app
- **Healthcheck:** `/healthz` (`200 OK`)
- **Sitemap:** `/sitemap.xml`
- **Robots:** `/robots.txt`
- **Hosting:** Railway (`ai-cost-comparator` service, `production` environment)
- **Serverless / App Sleeping:** Enabled (`sleepApplication: true` — scales to zero when idle)

## What's Included

- **AI Coding & API Calculator:** Compare Cursor, Claude Opus 5.6 (optional Sonnet 5.6), GPT-6.3 Astra, and Gemini Neon across seats, active coding hours, intensity, cache hits, and retry overhead. Every API card shows uncached input, cached input, and output math.
- **Cloud GPU Rental Calculator:** Compare RunPod, Lambda, and Replicate across GPU class (`H100`, `A100`, `L4`), count, active hours/month, and persistent storage. Proxy SKUs and 24/7 break-even hours are labeled on the page.
- **2 Free Starter Checklists:**
  - *AI Tool Selection Checklist*
  - *10-Minute Cloud GPU Setup & Cost Guardrails*
- **Free Newsletter:** [Med & AI Deep Dive on Substack](https://medaideepdive.substack.com)

> **Pricing Disclaimer:** Default rates were checked against official vendor pages and marked **Verified as of Dec 2026**. Lambda filesystem storage is an editable reference rate because the live price is shown when a filesystem is created. Always confirm live pricing on the official links from each card. No affiliate tracking links or secrets are included in this repository.

## Local Run

```bash
npm start
# Serves on http://localhost:3000 (or $PORT)
```

Zero external npm dependencies (`node >= 18`).
