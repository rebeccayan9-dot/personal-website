[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-22041afd0340ce965d47ae6ef1cefeee28c7c493a6346c4f15d667ab976d596c.svg)](https://classroom.github.com/a/9Yu-ry0Z)

# Rebecca Yang — Portfolio

A cinematic portfolio site built with plain HTML, React (via CDN), and a custom design system. No build step required.

## How to run

You need a local HTTP server — opening the HTML files directly in a browser will not work because the browser blocks loading local `.jsx` files over `file://`.

**Option 1 — Python (no install needed):**

```bash
python3 -m http.server 3456
```

Then open: http://localhost:3456/ui_kits/portfolio/index.html

**Option 2 — Node (if you have Node installed):**

```bash
npx serve . -p 3456
```

Then open: http://localhost:3456/ui_kits/portfolio/index.html

## Pages

| Page | URL |
|------|-----|
| Home | `/ui_kits/portfolio/index.html` |
| Works | `/ui_kits/portfolio/works.html` |
| Fun | `/ui_kits/portfolio/fun.html` |
| About Me | `/ui_kits/portfolio/about.html` |

## Project structure

```
├── colors_and_type.css          # Design system tokens (colors, type, spacing, shadows)
├── fonts/                       # Inter variable font files
│   ├── Inter-VariableFont_opsz_wght.ttf
│   └── Inter-Italic-VariableFont_opsz_wght.ttf
└── ui_kits/portfolio/
    ├── index.html               # Home page
    ├── works.html               # Works page (UX + Branding)
    ├── fun.html                 # Fun page (coming soon)
    ├── about.html               # About Me page
    ├── Nav.jsx                  # Sticky nav with page links
    ├── Hero.jsx                 # Animated hero with rotating phrases
    ├── ProjectCard.jsx          # Full-width case study row
    ├── AboutCard.jsx            # Portrait + stats card
    ├── StatRow.jsx              # Years / Projects / Industries stats
    ├── Footer.jsx               # Social links + footer
    ├── Button.jsx               # Primary / secondary / tertiary / text buttons
    └── tweaks-panel.jsx         # Floating design tweaks panel
```

## Notes

- React and Babel are loaded from CDN — no `npm install` needed.
- The tweaks panel (accent color, font size, card radius) activates via the Claude Design host protocol.
- Photography is placeholder gradients. Drop real images into `/assets/` to replace them.
- Fonts: Inter (local files), DM Serif Display + Caveat (Google Fonts).
