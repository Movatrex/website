# MOVATREX website

A one-page, SEO-ready pre-launch site for MOVATREX. It is plain HTML, CSS and JavaScript, so it needs no build step and runs on any static host (Netlify, Vercel, Cloudflare Pages, cPanel).

## Before going live

| What | Where | Now |
|---|---|---|
| Domain | `index.html` (canonical, Open Graph, JSON-LD), `robots.txt`, `sitemap.xml` | `https://www.movatrex.com/` is a placeholder. Search and replace it with the real domain. |
| Waitlist and partner submissions | `index.html` forms | Currently open an email draft to `hello@movatrex.com`; visitors must send it. Replace this handoff with the Google Form URL when provided. |
| Privacy policy | `index.html` footer | Describes the current email-draft handoff and intended use of submitted details. |
| Prices | Premium section and FAQ | ₦1,500 monthly or ₦15,000 yearly in Nigeria; yearly payment saves ₦3,000. |

## What's on the page

Sections, top to bottom:

1. Hero with a MOVATREX explorer scene sourced from the requirements folder, with the approved brand mark on the backpack and clothing.
2. City marquee.
3. How it works: an animated map where a walker's footprints charge the Radar, a scan reveals treasures, and the walker follows the route to a chest that opens with coins. Its four steps advance in sync with the map.
4. Features grid.
5. App-screen carousel. Phones swipe, drag and autoplay.
6. Grand Hunt banner with a live countdown to the last Saturday of the month.
7. Free and Premium plans.
8. Safety.
9. Launch cities.
10. Waitlist form.
11. FAQ.
12. Partner options and enquiry form.

The design uses African touches: a kente-style stripe, a mud-cloth pattern, warm sand and earth tones, and the brand lime, forest and violet.

## SEO

- The title and description carry the keywords people search for.
- Social descriptions are written for the pre-launch waitlist.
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

MOVATREX imagery and identity assets:

- `hero-launch.webp` is based on `REQUIREMENT DOC/movat.png`; the old clothing marks were replaced with the approved brand monogram.
- `brand-logo-white.svg` and `brand-logo-dark.svg` are copied from `movatrex/web svg/`.
- The app icons and social image use the approved icon artwork from `movatrex/icon/`.
- The source brand folder is excluded from Git by `.gitignore`; deployed copies live in `assets/`.
- `assets/screens/` holds stills from the design demo.

Replace the hero with final photography when it's ready, keeping the same file name.

## Preview locally

```bash
cd WEBSITE && python3 -m http.server 8080
# open http://localhost:8080
```

Opening `index.html` directly from disk works too. The browser just blocks the self-hosted font there, so the text falls back to a system font.
