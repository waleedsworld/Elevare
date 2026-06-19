<div align="center">
  <img src="logo.png" alt="Elevare logo" width="96" />

  # Elevare — Grow. Connect. Elevate.

  **The community landing page for young founders, builders, and students who are done grinding alone.**

  _One file. Zero build step. All vibes._
</div>

<p align="center">
  <img src="docs/media/hero-dark.png" alt="Elevare hero section" width="100%" />
</p>

---

## What is this?

Elevare is a single-page landing site for a WhatsApp community aimed at young founders, freelancers, and students. The pitch is simple: your glow-up isn't a solo mission. The page sells that idea with a punchy hero, a "what you unlock" grid, a level-up timeline, four community tracks to pick from, some social proof, and a no-🧢 FAQ — then funnels everyone into the WhatsApp group.

It's built as **one self-contained `index.html`** — no framework, no bundler, no `node_modules` graveyard. Tailwind, Lucide icons, and the fonts all load from CDN, so you can open the file and it just... works. (We like it that way.)

## Why it's kind of cool

- **A living 3D hero** — an interactive spinning-ring background (via UnicornStudio) that reacts to scroll and cursor.
- **AI-style text reveals** — headings and copy animate in character-by-character with a blur-to-focus effect as you scroll.
- **Dark & light mode** — a real theme toggle that remembers your choice in `localStorage`.
- **Animated stat counters** — the social-proof numbers count up when they scroll into view.
- **A signup that actually does something** — email validation, friendly inline feedback, local persistence, then a smooth handoff to WhatsApp.
- **Genuinely mobile-first** — a sticky "Join the Group" bar on phones, responsive grids everywhere, and a `prefers-reduced-motion` escape hatch for the animations.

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

## Get it running (beginner-friendly, promise)

You don't need Node, npm, or any build tools. You just need a way to serve a folder over HTTP. Here's the absolute-zero-assumptions path.

### Prerequisites

- **A modern browser** (Chrome, Firefox, Safari, or Edge — anything from the last couple of years).
- **Python 3** _or_ **Node.js** — you almost certainly already have one. Check with:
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

**Python (already installed on most machines):**
```bash
python3 -m http.server 4808
```

**Node (via the zero-install `serve` package):**
```bash
npx serve -l 4808
```

### 3. Open it

Visit **http://localhost:4808** in your browser. That's it. You're in. 🎉

Press `Ctrl + C` in the terminal to stop the server when you're done.

---

## Project structure

```
Elevare/
├── index.html        # The entire site — markup, styles, and scripts
├── logo.png          # Elevare mark (also used as the favicon)
├── wrangler.jsonc    # Cloudflare Pages/Workers static-asset config
├── docs/media/       # Screenshots used in this README
└── README.md         # You are here
```

## Make it yours

Everything is tunable right inside `index.html`:

- **Brand colors** live in the Tailwind config near the top (`elevare.navy`, `elevare.sky`, …) and mirror into CSS custom properties in the `<style>` block.
- **The WhatsApp link** is the constant `WHATSAPP_URL` in the signup script, plus the `href`s on the CTA buttons. Search-and-replace `chat.whatsapp.com/...` to repoint the whole site.
- **Copy & sections** are plain semantic HTML — the hero, the "What You Unlock" grid, the timeline, the tracks, stats, and FAQ are each clearly commented. Edit the text in place.
- **Fonts** are Space Grotesk (headings) and Inter (body), loaded from Google Fonts.

## Tech stack

- **HTML5** — one semantic, hand-written file.
- **Tailwind CSS** (CDN) — utility-first styling.
- **Vanilla JavaScript** — theme toggle, scroll animations, count-ups, form handling. No framework.
- **Lucide** — clean icon set.
- **UnicornStudio** — the animated 3D ring background.

## Deploying

The repo ships with a `wrangler.jsonc` that serves the folder as static assets, so **Cloudflare Pages** (or Workers Static Assets) is the natural home — point it at the repo, no build command needed. Any static host works too: Netlify, GitHub Pages, Vercel, or an S3 bucket. It's just files.

---

<div align="center">
  <sub>Built with ☕ and a bias for shipping. <b>Grow • Connect • Elevate.</b></sub>
</div>
