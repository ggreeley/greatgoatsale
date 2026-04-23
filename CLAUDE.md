# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Static single-page website for a hobby goat farm's barn sale and garage sale in SE Minnesota. Hosted on GitHub Pages.

## Deployment

GitHub Pages — push `main` branch; the root `index.html` is the entry point. No build step required.

To preview locally:
```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

Or with any static file server (`npx serve .`, `php -S localhost:8000`, etc.)

## Architecture

Single file: `index.html` — all CSS and JavaScript are embedded inline. No frameworks, no bundler, no dependencies beyond Google Fonts (loaded via CDN).

**Key interactive pieces (all vanilla JS in `<script>` at bottom):**
- Countdown timer targeting `SALE1_OPEN` / `SALE2_OPEN` / `SALE2_CLOSE` date constants — update these when dates change
- Tab switcher for "What's Here" section (Craft Sale / Garage Sale panels)
- Sticky nav shadow on scroll
- IntersectionObserver scroll-fade animation on `.fade-up` elements

## Photo Slots

Every image is currently a styled placeholder `<div class="img-ph">`. Each placeholder has an HTML comment describing the ideal photo and a search query suggestion. To swap in a real photo, replace the `<div class="img-ph ...>` block with a standard `<img>` tag:

```html
<img src="images/your-photo.jpg" alt="Description" style="width:100%;height:100%;object-fit:cover;">
```

Put photos in an `images/` directory. Recommended free sources (no required attribution): **Unsplash.com**, **Pexels.com**.

## Customization Checklist

- `[Your Street Address]` / `[City], MN [Zip Code]` — in the Location section and footer
- `your@email.com` — contact email in Location section
- Social link `href="#"` — update Facebook and Instagram URLs in footer
- Google Maps embed — replace the `.map-wrap` placeholder comment with a real `<iframe>` embed
- `og-image.jpg` — create a 1200×630px social share image for the `<meta property="og:image">` tag
- Sale dates/times — hardcoded in event badges, hours table, and JS date constants

## Design Tokens (CSS custom properties)

```
--red:        #9B2B2B   barn red, primary accent
--sage:       #6B7F5E   secondary green accent
--gold:       #C4832A   eyebrow labels, badge highlights
--cream:      #FFF8EE   section backgrounds
--brown:      #5C3D2E   footer background
--text:       #2C1810   body text
--text-muted: #6B5B4E   secondary text
```

## Event Dates

- **Weekend 1 — Craft Barn Sale**: April 25–26, 2026, 8 am – 4 pm
- **Weekend 2 — Garage Sale**: May 2–3, 2026, 7 am – 3 pm
