# MOVATREX website

A one-page, SEO-ready pre-launch site for MOVATREX. It is plain HTML, CSS and JavaScript, so it needs no build step and runs on any static host (Netlify, Vercel, Cloudflare Pages, cPanel).

## Before going live

| What | Where | Now |
|---|---|---|
| Domain | `index.html` (canonical, Open Graph, JSON-LD), `robots.txt`, `sitemap.xml` | `https://movatrex.com/` (apex). `www.movatrex.com` isn't connected to the Pages project yet: add it as a custom domain, or redirect it to the apex. |
| Cache busting | `index.html`, `site.webmanifest` | Asset links carry `?v=YYYYMMDD`. When you replace an image, font or icon, bump the value everywhere so browsers fetch the new file instead of a cached copy. |
| Waitlist and partner submissions | `index.html` forms | Open an email draft; visitors must send it. Waitlist forms (hero slide 3 and the waitlist section) go to `waitlist@movatrex.com`, partner enquiries to `hello@movatrex.com`. Replace this handoff with the Google Form URL when provided. |
| Privacy policy | `index.html` footer | Describes the current email-draft handoff and intended use of submitted details. |
| Prices | Premium section and FAQ | ₦1,500 monthly or ₦15,000 yearly in Nigeria; yearly payment saves ₦3,000. |

## What's on the page

Sections, top to bottom:

1. Hero slider with three slides that autoplay with progress tabs. They pause on hover or focus, can be swiped on touch, and respect "reduce motion":
   - **Walk and earn:** the explorer scene, with the official brand mark on the backpack and jacket.
   - **Community:** teams, group walks and leaderboards, shown with real app screens.
   - **Join the waitlist:** an inline sign-up form and the founding-explorer badge.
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

- The hero scene layers `hilltop-city.webp` with the transparent explorer cutout in `explorers.webp`, along with an animated route and treasure details.
- `brand-logo-lime.svg` is `movatrex/web svg/lemon.svg` unchanged. It is the full-colour logo used on dark backgrounds, like the brand sheet cover.
- `brand-logo-color.svg` is the same file with a deep-green wordmark. It is used on light backgrounds: the scrolled header and the footer.
- `favicon.svg`, `favicon.ico`, `favicon-32.png`, `apple-touch-icon.png`, `icon-192.png`, `icon-512.png` and `icon-maskable-512.png` are built from the vector M in `lemon.svg`. Each is a lime tile with a deep-green mark.
- The logo on the explorers' backpack and jacket, in `explorers.webp` and `screens/landing.webp`, is the official M glyph.
- `hero-launch.webp` (1536 × 1024) and `og-image.jpg` (1200 × 630) are composed from the hilltop city, the explorers, the glowing route and the open chest. `hero-launch.webp` is not used on the page; it is for campaigns and social posts.
- Treasure chests are inline SVG symbols in `index.html`: `chest`, `chest-common`, `chest-uncommon`, `chest-rare`, `chest-epic`, `chest-legend`, `chest-myth`, plus open versions `chest-open`, `chest-open-legend` and `chest-open-rare`. The app screens use the same chest artwork.
- The source brand folder is excluded from Git by `.gitignore`; deployed copies live in `assets/`.
- `assets/screens/` holds stills from the design demo.

Replace the hero scene with final photography when it's ready.

## Preview locally

```bash
cd WEBSITE && python3 -m http.server 8080
# open http://localhost:8080
```

Opening `index.html` directly from disk works too. The browser just blocks the self-hosted font there, so the text falls back to a system font.
