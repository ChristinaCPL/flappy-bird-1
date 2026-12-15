# Hootwave

A one-tap neon arcade flyer inspired by Flappy Bird. Keep a little robot owl aloft between glowing pillars and moving laser gates, grab coins and power-ups, and chase medals. It is an installable progressive web app (PWA) that also plays offline.

## Play

- **Tap, click or press Space / Up / W** to flap. **P** or **Esc** pauses, **M** toggles music.
- **Modes:** Easy, Normal and Hard, each with its own best score.
- **Obstacles:** neon pillars at first. Moving laser gates appear as your score climbs.
- **Power-ups:** Shield (survives one hit), Slow-mo, Magnet (pulls coins in), 2x score.
- **Coins:** add to your score and to a bank you can spend in the Hangar on 5 skins and 5 trails.
- **Medals:** Bronze 10 · Silver 25 · Gold 50 · Platinum 100.

Progress (best scores, coins, unlocks, sound settings) is saved in the browser's `localStorage`, per device.

## Install as an app

- **Android / Chrome / Edge (desktop):** use the **Install app** button on the menu, or the install icon in the address bar.
- **iPhone / iPad (Safari):** tap **Share → Add to Home Screen**.

Once installed it opens full screen, with no browser bars, and works offline.

## Project layout

```
public/                  ← everything that gets deployed
  index.html             ← the whole game (HTML, CSS and JS in one file)
  manifest.webmanifest   ← PWA manifest (name, colours, icons, screenshots)
  sw.js                  ← service worker: precaches the game for offline play
  icons/                 ← app icon (SVG sources + PNG sizes, maskable variants, favicons)
  fonts/                 ← self-hosted Audiowide + Chakra Petch (SIL Open Font License)
  screenshots/           ← shown in the richer install dialog on Android/desktop
vercel.json              ← static deploy config + caching headers
package.json             ← local dev server script only; no build step or dependencies
```

## Run locally

```bash
npm run dev        # serves ./public at http://localhost:3000
```

Any static server works. The service worker only registers on `https://` or `localhost`.

## Deploy to Vercel

1. Import this repository at [vercel.com/new](https://vercel.com/new).
2. Keep the defaults. `vercel.json` already sets **no framework, no build command, output directory `public`**.
3. Deploy. Vercel serves over HTTPS, so the app is installable right away.

Or from the CLI: `npx vercel` (preview) / `npx vercel --prod`.

## Releasing an update

The service worker caches the game for offline play. When you change files in `public/`, **bump `VERSION` in `public/sw.js`** (for example `hootwave-v2`). Installed copies will then pick up the new version on their next launch.

## Icons

`public/icons/icon.svg` is the source artwork: the neon robo-owl in front of a striped synthwave sun. `icon-maskable.svg` is the same scene with the owl inside the maskable safe zone, and `favicon.svg` is a simplified version for browser tabs. The PNGs are renders of these SVGs at 512, 192, 180 (Apple touch), 32 and 16 px.
