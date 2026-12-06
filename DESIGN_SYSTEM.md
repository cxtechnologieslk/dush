# Visual Design System — Dushan Tours Sri Lanka

## Brand voice
Premium but welcoming, calm, tropical, travel-led, credible and personal. Avoid generic booking dashboards, flashy carousels and fake trust numbers. English-language audience, international visitors.

## Colors
- Navy `#0B3954`: headings, footer, high-contrast information
- Ocean blue `#087EBC`: links, primary buttons, active navigation
- Sky `#68C8EA`: supporting highlights
- Ice `#EAF7FD`: light blue cards and blocks
- White `#FFFFFF`: primary canvas
- Ink `#17364A`, muted `#678094`, border `#DFEAF0`, soft blue-white `#F6FBFE`

## Type
- Main UI: **Plus Jakarta Sans** (fallback `system-ui`)
- Elegant italic words in hero and H2: **Playfair Display** (fallback `Georgia`)
- Headlines using responsive CSS `clamp` and purposeful whitespace. One H1 per page.

## Layout
- Content max-width: 1200px
- Header: 84px desktop, 76px tablet/mobile, sticky white blurred background
- Main sections: ~112px desktop vertical rhythm, 75px tablet, 62px phone
- Desktop 3-up tour cards, 2-up tablets, 1-up mobile
- Page detail sidebars collapse below content on tablet
- Home hero has editorial split; image is intentionally prominent
- Cards radius 20–22px, soft shadows, image hover scale and gentle lift

## Motion
- AOS fade-up/left/right only for a restrained entrance
- CSS hover transitions 200–450ms, no aggressive parallax
- Honor `prefers-reduced-motion` and don't conceal content when animation is disabled

## Imagery
- The included SVG images are original **illustrations for prototyping**, not realistic photo evidence.
- Replace with authentic authorized/Unsplash-licensed destination photographs before launch, with source/credit records in project docs.
- Hero: coastal Sri Lanka wide landscape; tours: Sigiriya, Ella, Kandy, Galle and coast; activity images: relevant real activities.
- Never copy a competitor website's photos without rights.

## Non-negotiable Antigravity rules
- No redesign, no wholesale CSS rewrite, no UI library migration, no unsanctioned component replacement.
- Preserve palette, spacing, rounded corners, heading treatment, hero composition, section order and responsive breakpoints.
- Change visual code only for a bug fix, accessibility correction or explicitly requested design change; explain any such change.
