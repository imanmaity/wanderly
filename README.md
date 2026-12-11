# Wanderly

Trip planner for India. A static site with no build step.

```
index.html              the app (HTML, CSS and JS in one file)
assets/                 logo, header mark, favicons, social preview image
favicon.ico
manifest.webmanifest
sw.js                   service worker (offline + install). Bump VERSION when you release
CHANGELOG.md
vercel.json             headers and caching
```

## Deploy

**CLI**
```bash
npm i -g vercel
cd wanderly
vercel --prod
```
When asked, leave "Build Command" and "Output Directory" empty (framework: Other).

**GitHub**
Push this folder to a repo, then Import it at vercel.com/new. No settings needed.

## After the first deploy

In `index.html`, change `og:image` from `/assets/og-image.png` to your full URL
(for example `https://wanderly.vercel.app/assets/og-image.png`) so WhatsApp, X and
LinkedIn can show the preview card.

## Releasing a new version

1. Edit `index.html`.
2. Bump the version in `package.json`, `sw.js` (`VERSION`), the `application-version` meta tag and the footer label in `index.html`.
3. Add a line to `CHANGELOG.md`, then `git push` (or `vercel --prod`).

Bumping `VERSION` in `sw.js` is what makes installed copies pick up the new files.

## Analytics, domain, Git

- Vercel dashboard → Analytics → Enable. The tracking script is already in `index.html`.
- Settings → Domains → add `wanderly.vercel.app` if it is free.
- Push this folder to GitHub and use "Connect Git" so every push redeploys.
