# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Static marketing site (Spanish, `lang="es-ES"`) for a Udemy astrology course ("Astrología desde cero"), served by GitHub Pages at https://cursos-astrologia.github.io. No build step, package manager, linter, or tests: edit the HTML/CSS/JS files directly and push to `master` to deploy. To preview locally, serve the repo root with any static server (e.g. `python3 -m http.server`) — the service worker and absolute nav links assume an HTTP origin.

Stack: jQuery 3.5.1 (CDN) + Materialize CSS/JS (vendored in `css/` and `js/`), Modernizr (used for `.webp`/`.no-webp` classes), Google Ads conversion tag (`AW-595539885`, home only) and Hotjar. There is intentionally no Google Analytics: the owner uses only Google Search Console (verified via `googlecc4d4630c35fdade.html` — don't delete it).

## Architecture

- **`index.html`** — the landing page. Part of its content is rendered by **`js/init.js`** from inline JS arrays: course syllabus (`#contenido-collapsable`), student reviews carousel (`#comments-container`), and prices/discount (`ORIGINAL_PRICE` / `REAL_PRICE` constants written into `[data-purpose=...]` elements). Edit those arrays/constants rather than the HTML to change that content. The article cards (`#blogs-container`) and the FAQ (`#preguntas-frecuentes`) are static HTML in `index.html` so crawlers see them without running JS.
- **Copy voice**: the home page and shared nav/footer use *tú*; the blog articles keep the author's Argentine *vos*. Keep each consistent within its page.
- **`js/main.js`** — builds the Udemy coupon URLs and attaches them to any element with class `.go-to-course`, `.gift-to-course`, or `.buy-to-course`. The coupon code is `CURSOASTRODESC<N>` where `N` = months since Aug 2020 + 1, computed client-side (`monthDiff`). The matching coupon must exist on Udemy each month.
- **`curso-udemy-astrologia.html`** — a JS redirect page that duplicates the coupon logic from `main.js` and redirects to the discount page. Keep both in sync if the coupon scheme changes.
- **Blog/article pages** (`que-es-signo-ascendente.html`, `como-leer-carta-astral.html`, `estudiar-astrologia-online-blog.html`) use **`js/load-layout.js`**: `layout()` injects the shared navbar into `#nav-container`, footer into `#footer-container`, and common `<head>` tags (analytics, meta, manifest). `aprender-astrologia-facil.html`, `success.html`, and `index.html` instead inline their own nav/footer/head, so shared changes must be made in multiple places.
- **CSS loading**: pages load `materialize.min.css` eagerly and defer `css/style.css` + Material Icons via a `<noscript id="all-deferred-styles">` block that inline JS injects after first paint. Custom styles go in `css/style.css`.
- **PWA**: `manifest.json` + `sw.js` (cache-first; precache list `PRECACHE_URLS`, cache name `precache-v1`). Because it's cache-first, bump the `PRECACHE` version when changing precached assets or users may see stale files.
- **SEO**: each page has its own `<title>`, meta description/keywords and canonical link. When adding a page, also add it to `sitemap.xml`/`sitemap.txt`; for articles, add a card in `#blogs-container` (index.html) and a link in the "Sigue leyendo" block of the other articles. Utility pages (`success.html`, redirects, stubs) carry `<meta name="robots" content="noindex, follow">`.

Image files with suffixes like `-dep`, `-deprec`, `-old`, `-no` are unused leftovers.
