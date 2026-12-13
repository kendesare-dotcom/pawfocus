# Paw Focus (Netlify version)

A study timer, calendar and habit tracker with XP levels. One static page, no build step, no secrets.
Your data stays in the visitor’s browser (local storage).

## Easiest: drag and drop (no Git needed)
1. Unzip this folder.
2. Go to https://app.netlify.com/drop and sign in.
3. Drag the whole folder onto the page. Your site is live in seconds.

## Or from GitHub
1. Push this folder to a GitHub repo.
2. In Netlify choose Add new site, then Import an existing project, and pick the repo.
3. Leave the build command empty and set the publish directory to `.` (a dot). Deploy.

## After the first deploy
Replace the placeholder address with your real one, in `index.html`, `robots.txt` and `sitemap.xml`:

    grep -rl YOUR-SITE . --include=*.html --include=*.xml --include=*.txt | xargs sed -i 's#https://YOUR-SITE.netlify.app#https://YOUR-REAL-ADDRESS#g'

Then deploy again. Until you do, the social preview image and sitemap point to a placeholder.

## Files
`index.html` the app, `404.html` custom not-found page (Netlify serves it automatically), `_headers` security headers, `robots.txt`, `sitemap.xml`, `favicon.svg`, `og-image.png`.
