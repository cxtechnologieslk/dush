# Dushan Tours Sri Lanka

Official website for **Dushan Tours Sri Lanka** — bespoke private tours, chauffeur-guide experiences, and curated island journeys across Sri Lanka.

## Tech Stack

- **Framework:** React 19 + Vite 8 + React Router 7
- **Styling:** Custom responsive CSS design system (`src/styles/index.css`) with Plus Jakarta Sans & Playfair Display typography
- **Icons & Motion:** `react-icons` + `aos` (with `prefers-reduced-motion` support)
- **SEO & Hosting:** Static route pre-rendering (`scripts/prerender-seo.js`), canonical sitemap generation, and Cloudflare Pages security headers (`public/_headers`, `public/_routes.json`)

---

## Getting Started

### Installation

```bash
npm install
```

### Local Development

```bash
npm run dev
```

Starts the Vite development server at `http://127.0.0.1:5173`.

### Production Build & Local Preview

```bash
npm run build
npm run preview
```

`npm run build` executes:
1. Pre-build release safety guard (`scripts/verify-release-safety.js --pre-build`)
2. Sitemap generation and canonical count verification (`scripts/generate-sitemap.js`, `scripts/verify-sitemap.js`)
3. Vite production bundle (`vite build`)
4. Static SEO HTML pre-rendering across all routes (`scripts/prerender-seo.js`)
5. Post-build release & commercial safety guard (`scripts/verify-release-safety.js --post-build`)

---

### Environment Configuration

No custom `.env` variables are required for local development, preview, or production builds. All centralized business contact details, social URLs, and verification flags live in [`src/config/site.js`](src/config/site.js):
- Confirmed channels: phone & WhatsApp (`+94 77 190 4869`), email (`dushanp45@gmail.com`), Wattala business address, Facebook, and TikTok.
- Unconfirmed social channels (Tripadvisor, Instagram) remain disabled (`verified: false`).

### Photography Attribution & Media Policy

- Attribution records for Creative Commons, Public Domain, and AI-generated assets are stored in [`src/data/destinationImagesManifest.json`](src/data/destinationImagesManifest.json) and rendered in the **Photography & Attribution** section on `/about`.
- The 13 curated traveler photographs in `public/images/gallery/` and the 4 Home Hero photographs in `public/images/hero/` are protected by `scripts/verify-release-safety.js`.

### Publication Verification & Deployment Limitations

```bash
# Run publication readiness gate (expected to block until media approvals are confirmed)
npm run verify:publication
```

- **Local builds (`npm run build`):** Succeed for local review and preview (`dist/`), with 26 integrity-verified Gallery WebP assets.
- **Public deployment (`npm run verify:publication`):** Intentionally blocked (`GALLERY_PUBLICATION_CLEARED = false`) until explicit traveler media publication consent and official SLTDA chauffeur-guide registration verification are confirmed by the owner.
- **Staging headers:** Keep `X-Robots-Tag: noindex, nofollow, noarchive` in `public/_headers` until cleared for public search indexing.
- See [`docs/CLOUDFLARE_PAGES_DEPLOYMENT.md`](docs/CLOUDFLARE_PAGES_DEPLOYMENT.md) for deployment configuration details.

---

## Running Safety & Quality Checks

```bash
# ESLint validation
npm run lint

# Release safety guard & commercial data protection tests
node scripts/test-release-safety.js
node scripts/test-commercial-safety.js
node scripts/test-migration-utility.js

# Publication gate check
npm run verify:publication
```
