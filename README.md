# Presley Bray — Dancer Portfolio

A responsive, single-page dancer portfolio designed for GitHub Pages.

## Files
- `index.html` — all website content and clearly commented sections.
- `styles.css` — layout, typography, responsive rules, and the color settings at the very top.
- `script.js` — mobile navigation, active navigation state, and footer year.
- `assets/` — add photographs here.

## Quick edits
1. Open `styles.css` and edit the variables under **PRESLEY BRAY — SITE-WIDE DESIGN SETTINGS** to change colors and fonts.
2. Open `index.html` and find the numbered section comments to edit each section.
3. To add a performance, copy the entire **PORTFOLIO ENTRY TEMPLATE** block and paste it inside `<div class="timeline">`, above older entries. Replace the bracketed text and photo filename.
4. Put image files in `assets/`. For example, save a hero photo as `assets/presley-hero.jpg`.
5. Replace `presley@example.com` in the Contact section with Presley's real email address.

## GitHub Pages publishing
1. Sign in to GitHub and create a new public repository named `presley-bray-portfolio` (or another name you prefer).
2. Upload `index.html`, `styles.css`, `script.js`, and the `assets` folder to the repository's root (not inside another nested folder).
3. Open the repository's **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Choose branch **main** and folder **/(root)**, then save.
6. Wait for GitHub Pages to publish. The site address will be shown in the Pages settings, usually `https://YOUR-USERNAME.github.io/presley-bray-portfolio/`.

## Notes
- The current contact action opens the visitor's email app using `mailto:`. A true on-page form with a submit button needs a form service or backend.
- The performance thumbnails are placeholders and are not links yet, as requested.
- The Google Fonts import requires an internet connection. Georgia is the fallback serif font if the font service is unavailable.
