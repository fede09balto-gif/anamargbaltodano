# Ana Margarita Baltodano — portfolio site

Live at **https://anamargbaltodano.com**. Static site, no build step: open `index.html` in a browser.

## Hosting
- Served by **GitHub Pages** from the `main` branch, root folder. Every push to `main` redeploys in a minute or two.
- `CNAME` holds the custom domain. Don't delete it, or the site falls back to the github.io address.
- Domain registered at **Namecheap** (renews Nov 27, 2027). DNS: four A records for `@` (185.199.108.153, .109.153, .110.153, .111.153) and a CNAME `www` → `fede09balto-gif.github.io`.
- **Enforce HTTPS** is on (since Nov 27, 2026): http and www both redirect to https://anamargbaltodano.com.

## Structure
- `index.html` — the whole site (HTML, CSS, JS). Views are routed on the URL hash:
  `#home`, `#work`, `#about`, `#contact`, and one per project (`#pinko`, `#aquazzura`, `#pedro-del-hierro`, `#urban-cowboy`).
- `images/<project>/<project>-NN-900.jpg` and `-1800.jpg` — web versions of each photo (900px for grids, 1800px for the zoom view).
- Projects, photo order and credits live in the `P` array at the top of the script. Home-page prints are in `HOME`.
- `og.jpg` — 1200x630 link-preview card used by WhatsApp, iMessage, Instagram, LinkedIn and X.
- `favicon.ico`, `favicon-32.png`, `apple-touch-icon.png` — AB monogram icons.
- `tools/og-card.html`, `tools/icon.html` — sources for the preview card and icon. Re-render them when the cover shoots change.

## Adding a shoot
1. Export each photo at 1800px and 900px on the long edge as `images/<id>/<id>-NN-1800.jpg` and `-900.jpg`.
2. Add an entry to `P` in `index.html`: id, name, kind, `imgs` as `[file number, width, height]` in display order, and credits.
3. Push to `main`.

The scrolling brand banner on Work builds itself from the credits: every brand credited in a project appears once, after the names in `FEATURED` (Adidas, Saint Laurent, Juan Vidal). People's roles (Photographer, Stylist, Makeup & Hair, Model) are skipped.

## Design
- Paper background with grain, oxblood `#6d1424` as the accent, blush `#f0c6cc`.
- Fonts (Google Fonts): Instrument Serif (display), Pinyon Script (handwritten names), DM Mono (labels and text).
- Home: prints joined by binder rings (Ana's reference). Work: marquee + cards. Project: staggered two-column gallery, credits, prev/next, zoom view.

## Still to do
- Instagram handle for the Contact page.
- Full credits per shoot (photographer, model, hair & make-up).
- Optional: a portrait of Ana for About, an email on the domain, a Spanish version, Google Search Console.
