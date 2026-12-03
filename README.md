# MOVATREX website

A one-page, SEO-ready download site for the MOVATREX app. It is plain HTML, CSS and JavaScript, so it needs no build step and runs on any static host (Netlify, Vercel, Cloudflare Pages, cPanel).

## Before going live

| What | Where | Now |
|---|---|---|
| Domain | `index.html` (canonical, Open Graph, JSON-LD), `robots.txt`, `sitemap.xml` | `https://www.movatrex.com/` is a placeholder. Search and replace it with the real domain. |
| App Store and Google Play links | `index.html`, the `STORE` object at the top of the script | Empty. Until it is filled in, the buttons scroll to the download section. |
| Terms, privacy, partner and contact links | `index.html` footer, the `data-link` anchors | `#` placeholders. |
| Prices | Premium section and FAQ | ₦1,500 a month (Nigeria), from the membership plans. |

## What's on the page

Sections, top to bottom:

1. Hero with a moving scene: the explorers on the hilltop, a glowing route with flowing light, bobbing pins, and a chest that opens every few seconds. The step and distance chips are live counters.
2. City marquee.
3. How it works: an animated map where a walker's footprints charge the Radar, a scan reveals treasures, and the walker follows the route to a chest that opens with coins. Its four steps advance in sync with the map.
4. Features grid.
5. App-screen carousel. Phones swipe, drag and autoplay.
6. Grand Hunt banner with a live countdown to the last Saturday of the month.
7. Free and Premium plans.
8. Safety.
9. Launch cities.
10. FAQ.
11. Download section.

The design uses African touches: a kente-style stripe, a mud-cloth pattern, warm sand and earth tones, and the brand lime, forest and violet.

## SEO

- The title and description carry the keywords people search for.
- Canonical URL, Open Graph and Twitter cards, with `assets/og-image.jpg` (1200 × 630).
- JSON-LD for Organization, WebSite, MobileApplication and FAQPage. The FAQ answers can show as rich results.
- Semantic landmarks and one `h1`, with alt text on every image.
- `robots.txt`, `sitemap.xml`, web manifest, favicon and touch icons.
- Performance:
  - The font is self-hosted and preloaded.
  - Images are WebP and below-the-fold images are lazy-loaded.
  - There are no external scripts.
  - Animations pause when off screen and respect "reduce motion".

## Images

All images were made for MOVATREX:

- `hilltop-city.webp` and `explorers.webp` are from the generated brand images in `REQUIREMENT DOC/`.
- `assets/screens/` holds stills from the design demo.

Replace them with final photography when it's ready, keeping the same file names.

## Preview locally

```bash
cd WEBSITE && python3 -m http.server 8080
# open http://localhost:8080
```

Opening `index.html` directly from disk works too. The browser just blocks the self-hosted font there, so the text falls back to a system font.
