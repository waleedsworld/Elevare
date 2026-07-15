<div align="center">
  <img src="logo.png" alt="Elevare logo" width="104" />

  # Elevare

  ### Grow. Connect. Elevate.

  **A single-file landing page that turns scrollers into a community — for the young founders, freelancers, and students who are done grinding alone.**

  <p>
    <img alt="Made with HTML5" src="https://img.shields.io/badge/HTML5-semantic-E34F26?logo=html5&logoColor=white" />
    <img alt="Tailwind CSS" src="https://img.shields.io/badge/Tailwind_CSS-CDN-06B6D4?logo=tailwindcss&logoColor=white" />
    <img alt="Vanilla JS" src="https://img.shields.io/badge/JavaScript-vanilla-F7DF1E?logo=javascript&logoColor=black" />
    <img alt="Build step" src="https://img.shields.io/badge/build_step-none-22c55e" />
    <img alt="Deploy" src="https://img.shields.io/badge/deploy-Cloudflare_Pages-F38020?logo=cloudflare&logoColor=white" />
    <img alt="License MIT" src="https://img.shields.io/badge/license-MIT-blue" />
  </p>

  <em>One file. Zero build step. All vibes.</em>
</div>

<p align="center">
  <img src="assets/demo.gif" alt="Elevare in motion — animated hero, scroll reveals, and theme toggle" width="100%" />
  <br/>
  <sub><i>▶ Live walkthrough — drop a screen recording at <code>assets/demo.gif</code> to light this up. Static shots below in the meantime.</i></sub>
</p>

<p align="center">
  <img src="docs/media/hero-dark.png" alt="Elevare hero section" width="100%" />
</p>

---

## Table of contents

- [What is this?](#what-is-this)
- [Highlights](#highlights)
- [Screenshots](#screenshots)
- [Quickstart](#quickstart)
- [Usage — make it yours](#usage--make-it-yours)
- [Architecture](#architecture)
- [Tech stack](#tech-stack)
- [Deploying](#deploying)
- [License](#license)

---

## What is this?

Elevare is a single-page landing site for a WhatsApp community aimed at young founders, freelancers, and students. The pitch is simple: your glow-up isn't a solo mission. The page sells that idea with a punchy hero, a "what you unlock" grid, a level-up timeline, four community tracks to pick from, some social proof, and a no-cap FAQ — then funnels everyone into the WhatsApp group.

It's built as **one self-contained `index.html`** — no framework, no bundler, no `node_modules` graveyard. Tailwind, Lucide icons, and the fonts all load from CDN, so you can open the file and it just... works. We like it that way.

## Highlights

- **A living 3D hero** — an interactive spinning-ring background (via UnicornStudio) that reacts to scroll and cursor.
- **AI-style text reveals** — headings and copy animate in character-by-character with a blur-to-focus effect as you scroll.
- **Dark & light mode** — a real theme toggle that remembers your choice in `localStorage`.
- **Animated stat counters** — the social-proof numbers count up when they scroll into view.
- **A signup that actually does something** — email validation, friendly inline feedback, local persistence, then a smooth handoff to WhatsApp.
- **Genuinely mobile-first** — a sticky "Join the Group" bar on phones, responsive grids everywhere, and a `prefers-reduced-motion` escape hatch for the animations.
- **SEO-ready out of the box** — semantic markup, meta description, Open Graph and Twitter cards, and a favicon already wired up.

## Screenshots

| Community tracks | On your phone |
| :--: | :--: |
| <img src="docs/media/tracks-dark.png" alt="Choose your character tracks" width="100%"/> | <img src="docs/media/hero-mobile.png" alt="Elevare on mobile" width="230"/> |

## Live demo

**Live demo — deploying soon.** _(A `.pages.dev` link will live here once it's shipped.)_

Here's a scroll-through of the actual page so you can see the reveals, timeline, and counters in motion:

<p align="center">
  <img src="assets/demo.gif" alt="Scroll-through of the Elevare landing page" width="100%" />
</p>

In the meantime, running it locally takes about 15 seconds. Keep reading.

---

## Quickstart

No Node, no npm, no build tools. You just need a way to serve a folder over HTTP. Here's the absolute-zero-assumptions path.

### Prerequisites

- **A modern browser** (Chrome, Firefox, Safari, or Edge — anything from the last couple of years).
- **Python 3** _or_ **Node.js** — you almost certainly already have one:
  ```bash
  python3 --version   # e.g. Python 3.11.x
  # or
  node --version      # e.g. v20.x
  ```
  If neither prints a version, grab Python from [python.org](https://www.python.org/downloads/) or Node from [nodejs.org](https://nodejs.org/).

> **Why not just double-click `index.html`?** You _can_, and most of it works. But a couple of niceties (the 3D background and CDN assets) behave best when the page is served over `http://` instead of `file://`. A tiny local server fixes that.

### 1. Get the code

```bash
git clone https://github.com/waleedsworld/Elevare.git
cd Elevare
```

### 2. Serve it locally

Pick whichever you have:

```bash
# Python — already installed on most machines
python3 -m http.server 4808

# …or Node, via the zero-install serve package
npx serve -l 4808
```

### 3. Open it

Visit **http://localhost:4808** in your browser. That's it. You're in.

Press `Ctrl + C` in the terminal to stop the server when you're done.

---

## Usage — make it yours

Everything is tunable right inside `index.html`:

- **Brand colors** live in the Tailwind config near the top (`elevare.navy`, `elevare.sky`, …) and mirror into CSS custom properties in the `<style>` block.
- **The WhatsApp link** is the constant `WHATSAPP_URL` in the signup script, plus the `href`s on the CTA buttons. Search-and-replace `chat.whatsapp.com/...` to repoint the whole site.
- **Copy & sections** are plain semantic HTML — the hero, the "What You Unlock" grid, the timeline, the tracks, stats, and FAQ are each clearly commented. Edit the text in place.
- **Fonts** are Space Grotesk (headings) and Inter (body), loaded from Google Fonts — swap the `<link>` and the CSS variables to change them.

## Architecture

Elevare is deliberately a **single document**. All markup, styles, and behavior live in `index.html`; there is no build pipeline and nothing to compile.

```
Browser request
      │
      ▼
┌─────────────────────────────────────────────┐
│                 index.html                   │
│                                              │
│  <head>                                      │
│   ├─ SEO + Open Graph / Twitter meta         │
│   ├─ Tailwind (CDN) + inline theme config    │
│   └─ <style> design tokens & keyframes       │
│                                              │
│  <body>                                      │
│   ├─ Hero  ── UnicornStudio 3D ring          │
│   ├─ "What You Unlock" grid                  │
│   ├─ Level-up timeline                       │
│   ├─ Community tracks                        │
│   ├─ Social-proof stats (count-up)           │
│   ├─ FAQ                                      │
│   └─ Signup ── validate → localStorage →     │
│                 WhatsApp handoff             │
│                                              │
│  <script> vanilla JS                         │
│   ├─ theme toggle (localStorage)             │
│   ├─ IntersectionObserver scroll reveals     │
│   ├─ animated counters                       │
│   └─ form handling + reduced-motion guard    │
└─────────────────────────────────────────────┘
      │
      ▼
CDN assets: Tailwind · Lucide icons · UnicornStudio · Google Fonts
```

```
Elevare/
├── index.html        # The entire site — markup, styles, and scripts
├── logo.png          # Elevare mark (also used as the favicon)
├── wrangler.jsonc    # Cloudflare Pages/Workers static-asset config
├── assets/           # Optional demo GIF / walkthrough media
├── docs/media/       # Screenshots used in this README
├── LICENSE           # MIT
└── README.md         # You are here
```

**Why one file?** Fewer moving parts, nothing to build, and a page you can read top-to-bottom in one sitting. Load it over HTTP and it renders — that's the whole deal.

## Tech stack

| Layer | Choice | Notes |
| :-- | :-- | :-- |
| Markup | **HTML5** | One semantic, hand-written file |
| Styling | **Tailwind CSS** (CDN) | Utility-first, configured inline |
| Behavior | **Vanilla JavaScript** | Theme toggle, scroll reveals, count-ups, form handling — no framework |
| Icons | **Lucide** | Clean, consistent icon set |
| 3D background | **UnicornStudio** | The animated spinning-ring hero |
| Fonts | **Google Fonts** | Space Grotesk (headings) + Inter (body) |

## Deploying

The repo ships with a `wrangler.jsonc` that serves the folder as static assets, so **Cloudflare Pages** (or Workers Static Assets) is the natural home — point it at the repo, no build command needed. Any static host works too: Netlify, GitHub Pages, Vercel, or an S3 bucket. It's just files.

## License

Released under the **MIT License** — see [`LICENSE`](LICENSE) for the full text. Use it, remix it, ship your own community page.

---

<div align="center">
  <sub>Built with a bias for shipping. <b>Grow • Connect • Elevate.</b></sub>
</div>
