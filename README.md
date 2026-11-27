# Ana Margarita Baltodano — portfolio site

Static site, no build step. Open `index.html` in a browser.

## Structure
- `index.html` — the whole site (HTML, CSS, JS). Views are routed on the URL hash:
  `#home`, `#work`, `#about`, `#contact`, and one per project (`#pinko`, `#aquazzura`, `#pedro-del-hierro`, `#urban-cowboy`).
- `images/<project>/<project>-NN-900.jpg` and `-1800.jpg` — web versions of each photo (900px for grids, 1800px for the zoom view).
- Projects, photo order and credits live in the `P` array at the top of the script. Home-page prints are in `HOME`.

## Design
- Paper background with grain, oxblood `#6d1424` as the accent, blush `#f0c6cc`.
- Fonts (Google Fonts): Instrument Serif (display), Pinyon Script (handwritten names), DM Mono (labels and text).
- Home: prints joined by binder rings (Ana's reference). Work: marquee + cards. Project: staggered two-column gallery, credits, prev/next, zoom view.

## Still to do before launch
- About and Contact now use Ana's own text (Nov 27). Instagram not added yet: waiting for her handle.
- Full credits per shoot still needed (photographer, model, hair & make-up).
- Wire the contact form to a mail service (e.g. Formspree or a serverless function); it currently shows a "not connected yet" message.
- Optional: a portrait of Ana for About, page-level meta/OG images, a domain.
