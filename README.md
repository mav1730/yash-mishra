# Yash Mishra — Applied AI Engineer

Personal portfolio site for **Yash Mishra** (SIES GST, Mumbai). Static Vite + React SPA — no backend, no API keys.

**Live:** [yash-mishra-seven.vercel.app](https://yash-mishra-seven.vercel.app)

For the full system map (libraries, page flow, motion), see **[ARCHITECTURE.md](./ARCHITECTURE.md)**.

---

## Stack

| Layer | Choice |
| --- | --- |
| Language | TypeScript |
| UI | React 19 |
| Routing | react-router-dom 7 |
| Build | Vite 8 (`appType: 'spa'`) |
| Motion | GSAP + ScrollTrigger |
| Scroll | Lenis |
| Lint | oxlint |
| Fonts | Playfair Display, Newsreader, Oswald (Google Fonts) |
| Hosting | Static `dist/` on Vercel (Netlify-ready via `public/_redirects`) |

---

## Features & sections

| Path | What it is |
| --- | --- |
| `/` | Home — bill-style hero, intro + portrait, selected work, quote, license card, footer |
| `/work` | Case studies (shipped + in-build samples, clearly labeled) |
| `/playground` | Experiments and linked live pieces |
| `/manifesto` | Stuff list with hover image trail |
| `/pinart` | ASCII self-portrait field + mouse image trail |
| `*` | 404 |

Nav: **Work · Playground · Manifesto · PINART · Talk** (Talk opens a contact window; details stay on-site, not in this README).

Copy, titles, and links live in `src/data/content.ts`.

---

## Local development

Requires Node 20+ and npm.

```bash
git clone https://github.com/mav1730/yash-mishra.git
cd yash-mishra
npm install
npm run dev
```

Vite prints a local URL (usually `http://127.0.0.1:5173`).

| Script | What it does |
| --- | --- |
| `npm run dev` | Dev server + HMR |
| `npm run lint` | oxlint |
| `npm run build` | `tsc -b` then Vite production bundle |
| `npm run preview` | Serve `dist/` locally |

Skip the boot wipe while developing: `http://127.0.0.1:5173/?ready=1`

Jump to a home section: `http://127.0.0.1:5173/?ready=1&section=license`

---

## Project structure

```
src/
  main.tsx                 entry — strips the HTML boot splash, mounts React
  App.tsx                  router + shell (grain, cursor, nav, routes)
  index.css                design tokens and layout
  data/content.ts          profile, nav, projects, stuff, playground
  context/Transition.tsx   boot + page wipe
  lib/                    Lenis + page reveal hooks
  pages/                   one file per route
  components/              nav, talk modal, license, trail, footer
public/
  images/                  photos and stills
  _redirects               Netlify SPA fallback
  favicon.svg
vercel.json                Vercel SPA rewrite to index.html
```

---

## Deploy

Static SPA: build to `dist/`, rewrite unknown paths to `index.html`.

**Vercel** (current host): Framework Vite · build `npm run build` · output `dist`. `vercel.json` rewrites `/(.*)` → `/index.html`.

**Netlify:** same build settings; `public/_redirects` has `/*    /index.html   200`.

```bash
npm run lint
npm run build
```

---

## License

Private portfolio. Photos are Yash’s. Do not republish the stills as your own.
