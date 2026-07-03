# Copado BDR Hub

A single-file, fully offline cold-call companion + practice app for Copado BDRs. Installs to your phone or desktop as a PWA.

**Live app:** _add your GitHub Pages URL here after you deploy_

## What's inside

- **Formula Call** — pick a persona + topic, get a distraction-free Live Call View (opener, no-tool/has-tool toggle, discovery, objections, value, close, voicemail, follow-ups).
- **Director+ Builder** — Hook → Bridge → Open Question assembler for senior/vague titles, with LinkedIn-signal bridge mapping and a shuffle-able question bank.
- **The Pitch** — 5 Copado products (CI/CD, Robotic Testing, Org Intelligence, Agentia, Data Deploy) with a salesy "why it helps your day-to-day" line auto-tailored to the persona's role family.
- **Natural Discovery Bank** — 5 themes, each phrased several conversational ways with a shuffle.
- **Practice** — classic / rapid-fire / hot-seat drills plus roleplay scenarios.

224 persona×topic talk tracks across 29 personas and 13 topics. No internet, CDN, or external calls — everything is inline in `index.html`.

## Files

| File | Purpose |
|------|---------|
| `index.html` | The entire app (HTML + CSS + JS + data, all inline) |
| `sw.js` | Service worker — offline caching. Bump `CACHE` when you change `index.html`. |
| `manifest.json` | PWA metadata (name, icons, colors) |
| `icon-192.png`, `icon-512.png`, `icon-180.png`, `favicon.png` | App icons |

All paths are **relative**, so the app works at any GitHub Pages project path (`https://<user>.github.io/<repo>/`) — no config needed.

## Deploy to GitHub Pages

1. Create a new repository and push these files to the default branch.
2. In the repo: **Settings → Pages → Build and deployment → Source: Deploy from a branch**, pick your branch and `/ (root)`, save.
3. Wait ~1 minute, then open `https://<your-user>.github.io/<your-repo>/`.
4. On iPhone: open in Safari → Share → **Add to Home Screen**.

## Updating

When you change `index.html`, bump the cache version in `sw.js` (e.g. `copado-bdr-app-v1` → `-v2`) so returning users get the new build instead of the cached one.
