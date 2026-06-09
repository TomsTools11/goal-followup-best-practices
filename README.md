# GOAL — Lead Follow-Up Best Practices (30-Day) Interactive

A single-page interactive guide. The page is served as static HTML.

## Deploy to Vercel

This repo is ready to deploy with zero build configuration.

### Option A — Connect the repo (recommended)

1. Go to [vercel.com/new](https://vercel.com/new) and import this Git repository.
2. Leave **Framework Preset** as **Other** and the build/output settings empty —
   Vercel serves `index.html` from the repo root automatically.
3. Click **Deploy**. Every push to the default branch redeploys; pull requests get
   preview URLs.

### Option B — Vercel CLI

```bash
npm i -g vercel
vercel        # preview deploy
vercel --prod # production deploy
```

## Files

- `index.html` — the page that gets served at `/`.
- `vercel.json` — static-hosting config (clean URLs + basic security headers).
