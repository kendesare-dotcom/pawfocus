# Paw Focus

A study timer, focus checklist, study tracker database, calendar and habit tracker with XP levels.
One static site, no build step, no secrets. Data stays in the visitor's browser (local storage).
Installable as an app (PWA) and works offline after the first visit.

## Deploy on Vercel (from GitHub)
1. Push this folder to a GitHub repo, with `index.html` at the top level.
2. In Vercel choose **Add New → Project**, import the repo.
3. Leave **Framework Preset** as "Other". Build command and install command stay empty, output directory `.` (already set in `vercel.json`).
4. Click **Deploy**. Every push to `main` redeploys automatically.

## Deploy on Netlify
Import the repo, leave the build command empty and set the publish directory to `.`. Headers come from `_headers`.

## After the first deploy
Your real address replaces the one inside `index.html`, `robots.txt` and `sitemap.xml`
(canonical link, social preview image, sitemap). Currently they use `https://pawfocus.netlify.app`:

    grep -rl pawfocus.netlify.app . --include=*.html --include=*.xml --include=*.txt | xargs sed -i 's#https://pawfocus.netlify.app#https://YOUR-VERCEL-ADDRESS#g'

## Files
- `index.html` the whole app
- `404.html` custom not-found page (served automatically by Vercel and Netlify)
- `vercel.json` Vercel settings and security headers
- `_headers` the same security headers for Netlify
- `sw.js`, `manifest.webmanifest`, `icon-*.png`, `apple-touch-icon.png` install and offline support
- `robots.txt`, `sitemap.xml`, `favicon.svg`, `og-image.png`
