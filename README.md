# FAR. — Personal Portfolio

> **Fareed Ahmad Ansari** · Builder · Designer · Thinker  
> A single-file personal portfolio built with vanilla HTML, CSS, and JavaScript.

---

## Overview

A fully self-contained portfolio website for Fareed Ahmad Ansari, a full-stack developer, AI/ML explorer, designer, and speaker based in Nepal. The entire site ships as one `portfolio1.html` file — no build step, no framework, no dependencies to install.

---

## Features

**Sections**
- **Hero** — Animated name reveal, live status chip, key stats counter, scroll hint
- **About** — Bio, photo, 4-stat grid (projects, years, domains, curiosity)
- **Skills** — 7 domain cards: Full Stack Dev, AI/ML, Design, Human Psychology, Strategic Thinking, Communication, Entrepreneurship
- **Projects** — Featured project cards with Live Demo and GitHub links
- **My Aim** — Personal mission statement
- **My Words** — Numbered belief statements with category tags
- **Testimonials** — Card grid, shows 2 by default with Load More / Show Less toggle
- **Journey** — Animated vertical timeline from 2022 to present
- **Contact** — Social link cards (Email, LinkedIn, GitHub, Twitter/X) + CTA button

**UI & Interaction**
- Dark / light mode toggle with smooth transitions
- Accent color picker — 6 presets (Lime, Sky, Pink, Orange, Violet, Emerald), persisted in `localStorage`
- Custom animated cursor (desktop only)
- Scroll-to-top button with pop-in animation, appears after 400px scroll
- Animated page loader with percentage counter
- Fade-up scroll animations via `IntersectionObserver` with mobile fallback
- Mobile hamburger nav drawer
- Three.js particle backgrounds on desktop (hero, skills, projects, aim, journey, contact sections) — disabled on mobile (`≤ 900px`)

**Mobile**
- All Three.js canvases hidden and never initialized on mobile
- Touch-friendly tap highlights and ripple effects
- Single-column layouts for all grids
- Smooth touch scrolling (`-webkit-overflow-scrolling: touch`)

---

## File Structure

```
portfolio1.html   — Entire site (HTML + CSS + JS, single file)
favicon.png       — Browser tab icon
fareed.jpeg       — Profile photo (referenced in About and Hero sections)
```

---

## Customization

All content lives in the `DEFAULT_DATA` object inside the `<script>` block near the bottom of the file. Edit it directly to update your portfolio without touching any other code.

```js
const DEFAULT_DATA = {
  skills: [ /* skill cards */ ],
  projects: [ /* project cards */ ],
  words: [ /* belief statements */ ],
  testimonials: [ /* testimonial cards */ ],
  journey: [ /* timeline items */ ],
  brand: {
    projects: '10+',
    years: '5+',
    status: 'Open to collaborate',
    response: 'Within 48h',
    timezone: 'NPT (GMT+5:45)',
    badges: ['Full Stack', 'AI / ML', 'UI/UX', 'Speaker', 'Designer', 'Solopreneur']
  }
};
```

Data is also read from `localStorage` key `pf_data` — if present, it overrides the defaults. This allows an `admin.html` panel to push updates without editing the source file.

**To update your photo**, replace `fareed.jpeg` in the same directory, or update the `src` attribute on the `<img>` tag inside `#about-photo-el`.

**To update accent colors**, edit the `data-acc` and `data-acc2` attributes on `.nav-tc` elements in the nav, or add new swatch entries.

---

## Fonts

Loaded from Google Fonts:

- **Playfair Display** (700, 900, italic) — headings and display text
- **Plus Jakarta Sans** (300, 400, 600) — body and UI text

---

## Dependencies

| Dependency | Version | Usage |
|---|---|---|
| Three.js | 0.128.0 | Particle backgrounds (desktop only, loaded from CDN) |
| Google Fonts | — | Typography |

No npm, no bundler, no framework. Open `portfolio1.html` directly in a browser.

---

## Browser Support

Works in all modern browsers (Chrome, Firefox, Safari, Edge). Three.js particle effects require WebGL — they gracefully degrade to no background if unavailable. The `cursor: none` custom cursor is automatically disabled on touch/mobile devices.

---

## Deployment

Drop `portfolio1.html`, `favicon.png`, and `fareed.jpeg` into any static host:

- **GitHub Pages** — push to a `gh-pages` branch or the root of a `username.github.io` repo
- **Netlify / Vercel** — drag and drop the folder
- **Any web server** — serve the files as static assets

No server-side logic required.

---

## Contact

- **Email** — thefareedx@gmail.com
- **LinkedIn** — [linkedin.com/in/thefareedx](https://linkedin.com/in/thefareedx/)
- **GitHub** — [github.com/thefareedx](https://github.com/thefareedx/)
- **Twitter / X** — [x.com/thefareedx](https://x.com/thefareedx/)

---

*© 2026 Fareed Ahmad Ansari. All rights reserved.*