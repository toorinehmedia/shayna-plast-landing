# AGENTS.md — Shayna Plast landing page

## What this is
A single-page, static corporate landing page for Shayna Plast (Import & Export). It is a temporary official site while the full website is built. No backend, database, forms, e-commerce or product catalog — by explicit client request.

## Architecture
- `public/` is the Netlify publish directory; there is **no build step** (`netlify.toml` sets `command = ""`).
- `public/index.html` — the whole page: header/nav, hero (with status notice and SVG globe visual), About, Contact, footer. Includes SEO meta, Open Graph tags and Organization JSON-LD.
- `public/styles.css` — all styling. Brand tokens are CSS variables in `:root` (navy `#2B3990`, light gray `#D6DCDB`, white).
- `public/main.js` — vanilla progressive enhancement only: mobile menu, header shadow, `.reveal` scroll animations, active nav state. The `<html>` starts with `no-js` so content stays visible if JS fails.
- `brand/` — original uploaded logo, kept for reference; not deployed.

## Conventions and non-obvious decisions
- **Logo must never be redrawn, recolored, cropped into parts or distorted.** `public/img/shayna-plast-logo.png` is the original with only the surrounding whitespace trimmed. Always render it with its native aspect ratio (1245×993).
- Images are served through the Netlify Image CDN: `/.netlify/images?url=/img/<file>&w=<width>&fm=webp`. Plain `npx serve` will not resolve these URLs; use `netlify dev`.
- The hero visual is an inline SVG (globe, orbit rings, trade-route arcs) — deliberately no stock photography.
- Content restrictions from the client: do not invent company history, certifications, offices, partners, achievements, or any product/technical information. Keep copy to what the client supplied.
- Chairman name is displayed as "Farshad ValiZadeh" per the client's contact-section copy (the brief also spells it "Vali-Zadeh"; confirm with the client before changing).
- All animations respect `prefers-reduced-motion` and only animate `transform`/`opacity`/SVG dash offsets.
- Do not touch the domain's email DNS records (MX, SPF, DKIM, DMARC).
