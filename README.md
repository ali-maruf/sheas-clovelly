<div align="center">

<img src="public/assets/celtic-knot.svg" width="64" height="64" alt="">

# 🍺 Shea's Clovelly

**A scroll-driven website front end for an Irish bar & restaurant**
211 & 213 Clovelly Road, Clovelly NSW 2031

[**🌐 Live preview →**](https://sheas-clovelly.vercel.app)

![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind-v4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-000000?style=flat-square&logo=threedotjs&logoColor=white)
![GSAP](https://img.shields.io/badge/GSAP-88CE02?style=flat-square&logo=greensock&logoColor=black)
![Vercel](https://img.shields.io/badge/deploy-Vercel-000000?style=flat-square&logo=vercel&logoColor=white)

</div>

---

## 🎬 The idea: The Perfect Pour

Sections settle the way a pint of stout settles: the dark body rises, then the cream head forms.

It's a **front end only** single-page site, with no backend. Built with Vite, React 19, TypeScript, Tailwind CSS v4, React Three Fiber + drei, GSAP ScrollTrigger and Lenis.

## 🚀 Run it locally

**You need:** [Node.js](https://nodejs.org/) 20.19+ or 22+.

1. **Clone and install**
   ```bash
   git clone https://github.com/ali-maruf/sheas-clovelly.git
   cd sheas-clovelly
   npm install
   ```
2. **Start the dev server**
   ```bash
   npm run dev
   ```
   Open 👉 <http://localhost:5173>
3. **Build for production** (static files land in `dist/`)
   ```bash
   npm run build
   npm run preview
   ```

| Command | What it does |
|---|---|
| `npm run dev` | 🔥 Dev server with hot reload |
| `npm run build` | 📦 Type-check, then build to `dist/` |
| `npm run preview` | 👀 Serve the built site |
| `npm run lint` | 🧹 Lint with oxlint |

## ✍️ Placeholders to fill

Nothing below has been made up. Until real content arrives, each slot shows as a clearly marked placeholder. To hide unfilled slots in production, set `VITE_HIDE_PLACEHOLDERS=true`.

| | Placeholder | Where | Notes |
|---|---|---|---|
| 🖼️ | **Logo** `/public/assets/logo-sheas.png` | header, hero, preloader, gift card, footer | The original white script logo on a transparent background, used unchanged. Until the file exists, a neutral "SHEA'S" text label stands in. |
| 🎵 | `{{WEEKLY_EVENTS}}` | `src/data/events.json` | Add entries to each day's `events` array, e.g. `{ "title": "Live music", "time": "7pm", "kind": "music" }`. An empty array shows "What's on: to be announced". |
| ⭐ | `{{GOOGLE_RATING}}` | `src/data/reviews.json`, `src/data/business.json` | e.g. `"4.6"` |
| 💬 | `{{REVIEW_1}}` … `{{REVIEW_5}}` | `src/data/reviews.json` | Real review text, plus `author`. |
| 📸 | Gallery photos | `/public/assets/gallery/` | Use the filenames in `src/data/gallery.json`: `food.jpg`, `terrace.jpg`, `live-music.jpg`, `match-day.jpg`, `bar.jpg`. A styled panel shows until each photo is added. |
| 🍽️ | Menu highlight copy | `src/data/menu.json` | Names only for now. Add descriptions or prices only from the real menu. |

## ⚙️ How it behaves

- 📞 **Bookings are by phone.** Every "Book a Table" is a `tel:` link. On Sundays (walk-ins only), booking prompts change to "Walk-ins today".
- 🕒 **Live status** updates every 30 seconds in Sydney time ("Open now · until midnight" / "Closed · opens 8am tomorrow"). Today's hours are highlighted in Visit and on the beer mats.
- 📊 **Analytics:** every conversion element has a `data-cta` attribute. `initCtaTracking()` sends clicks to `track()` in `src/lib/analytics.ts`. Connect your provider there.
- ⚡ **Performance:** three.js is code-split and only loads when a scene is near the viewport. The hero waits for the first interaction, and canvases pause when off-screen. A baked SVG still is the poster and the fallback.
- ♿ **Reduced motion / low power** (reduced-motion preference, Save-Data, <4 cores, <4 GB RAM, or no WebGL): no WebGL and no smooth scroll. Stills are shown instead, and the gallery becomes a native horizontal scroller. Use `?3d=1` or `?3d=0` to force either mode.
- 🔍 **SEO:** the title, meta tags and a `BarOrPub`/`Restaurant` JSON-LD block (address, phone, opening hours) are in `index.html`.

🛠️ **Dev-only helpers:** `?p=0.5` freezes the pour at a given progress, and `?smooth=0` turns off Lenis.

## 🗂️ Project structure

```
src/
├── styles/tokens.css        🎨 colour, type and motion tokens
├── data/                    📄 business, hours, events, menu, reviews, gallery (JSON)
├── lib/
│   ├── hours.ts             🕒 live open/closed status (Australia/Sydney)
│   ├── analytics.ts         📊 data-cta click tracking, pushes to window.dataLayer
│   ├── scroll.ts            🌀 Lenis + ScrollTrigger, scroll-scrubbed progress hook
│   └── motion.ts            ♿ reduced-motion / low-power detection, deferred start
├── three/                   🧊 WebGL scenes (lazy-loaded)
│   ├── PintScene.tsx        🍺 the pour: glass, liquid shader, tap, shamrock
│   ├── PubScene.tsx         🏠 isometric cutaway that assembles, then lights up
│   └── PassScene.tsx        🍽️ plates slide onto the pass, with steam
└── components/
    ├── Header.tsx, MobileBar.tsx
    ├── ui/                  Logo, Shamrock seal, status chip + BookCta, SceneGate, Reveal
    └── chapters/            one component per chapter, 0–9 + Footer
```

## ☁️ Deploy

It's a static Vite build (`dist/`). Import the repo on [Vercel](https://vercel.com/new) and it's detected automatically, with no config needed.

---

<div align="center"><sub>☘️ Sláinte!</sub></div>
