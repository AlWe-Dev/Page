# Meine Edelmetalle — project website

This repository contains the static website for the **Meine Edelmetalle** Android app. The site introduces the app, links to its Google Play listing, and provides the privacy policy and legal notice in German and English.

## Website contents

- `docs/index.html` — bilingual landing page with app features and screenshots.
- `docs/datenschutz-impressum.html` — privacy policy and legal notice.
- `docs/pics/` — app icon, promotional graphics, and screenshots used by the pages.

The website uses plain HTML, CSS, and JavaScript. It has no build step or package dependencies.

## Preview locally

From the repository root, start a local static server:

```powershell
python -m http.server 8000 --directory docs
```

Then open <http://localhost:8000>. If `python` is not available on Windows, try `py -m http.server 8000 --directory docs`.

You can also open `docs/index.html` directly, but a local server gives the closest preview of how the pages behave when hosted.

## Publishing

If this repository is configured to use GitHub Pages, set its publishing source to the desired branch and the `/docs` folder. The `docs` folder contains the site entry point (`index.html`) and all assets, so no build command is needed.

## Updating the site

- Keep image references relative to the HTML files so they work both in local previews and when hosted.
- When changing the privacy policy or legal notice, update the German and English sections together.
- Preview the landing page in both languages and follow the privacy link to check both policy versions after making changes.
