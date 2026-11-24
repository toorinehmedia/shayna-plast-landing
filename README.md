# Shayna Plast — Corporate Landing Page

The official temporary corporate website for **Shayna Plast**, an international Import & Export company, served at [shaynaplast.net](https://shaynaplast.net) while the full company website is under development.

The page presents the company identity, a clear "website under development" notice, a short About section and complete contact details (phone, mobile, WhatsApp and email — all clickable).

## Technology

- Plain semantic HTML5, hand-written CSS and a small vanilla JavaScript file — no frameworks, no build step, no runtime dependencies.
- Google Fonts: Archivo (display), Manrope (body), Instrument Serif (accent).
- The logo is delivered through the Netlify Image CDN (`/.netlify/images`) so visitors receive resized WebP versions instead of the full-resolution PNG.
- Hosted on Netlify; configuration lives in `netlify.toml`.

## Project structure

```
public/            Everything that is deployed
  index.html       The landing page
  styles.css       All styles (brand colors as CSS variables at the top)
  main.js          Mobile menu, scroll reveals, active-section highlighting
  404.html         Branded "page not found" page
  img/             Logo and social-share image
  favicon.ico, apple-touch-icon.png, robots.txt, sitemap.xml
brand/             Original uploaded logo file (archive, not deployed)
netlify.toml       Publish directory and HTTP headers
```

## Running locally

Any static file server works, for example:

```bash
npx serve public
```

To also emulate the Netlify Image CDN (used for the logo), run:

```bash
netlify dev
```

## Deployment

Netlify publishes the `public/` directory as-is; there is no build command. The custom domain `shaynaplast.net` is attached in the Netlify project's domain settings. Connecting the domain only requires the website (A/CNAME) records — existing email DNS records (MX, SPF, DKIM, DMARC) must be left untouched.
