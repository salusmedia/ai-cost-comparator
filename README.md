# AI Cost Comparator

A lightweight, standalone web tool for estimating monthly spend across AI coding assistants and cloud GPU rentals, paired with two free practical cost-control checklists.

- **Live URL:** https://ai-cost-comparator-production.up.railway.app
- **Healthcheck:** `/healthz` (`200 OK`)
- **Sitemap:** `/sitemap.xml`
- **Robots:** `/robots.txt`
- **Hosting:** Railway (`ai-cost-comparator` service, `production` environment)
- **Serverless / App Sleeping:** Enabled (`sleepApplication: true` — scales to zero when idle)

## What's Included

- **AI Coding Tools Calculator:** Compare Cursor, Claude API / Code (Sonnet 5.6), and OpenAI Codex / API (GPT-6.2 Sol) across seats, monthly hours, billing mode, and usage intensity.
- **Cloud GPU Rental Calculator:** Compare RunPod, Lambda, and Replicate across GPU class (`H100`, `A100`, `L4`), count, active hours/month, and persistent storage.
- **2 Free Starter Checklists:**
  - *AI Tool Selection Checklist*
  - *10-Minute Cloud GPU Setup & Cost Guardrails*
- **Free Newsletter:** [Med & AI Deep Dive on Substack](https://medaideepdive.substack.com)

> **Pricing Disclaimer:** All numbers are estimated reference pricing as of late 2026. Always verify live pricing on official vendor sites linked from each card. No affiliate tracking links or secrets are included in this repository.

## Local Run

```bash
npm start
# Serves on http://localhost:3000 (or $PORT)
```

Zero external npm dependencies (`node >= 18`).
