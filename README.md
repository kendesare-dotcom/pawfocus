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

## Site address
The live address `https://pawfocus.netlify.app` is set in `index.html` (canonical and social preview tags), `robots.txt` and `sitemap.xml`. If you add a custom domain, update it in those three files.

## Files
`index.html` the app, `404.html` custom not-found page (Netlify serves it automatically), `_headers` security headers, `robots.txt`, `sitemap.xml`, `favicon.svg`, `og-image.png`.
