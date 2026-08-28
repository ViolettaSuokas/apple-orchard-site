# The Apple Orchard

Premium one-page site for an apple orchard with a scroll-driven video flythrough.

**How it works:** the scroll wheel drives a 28-second flythrough video (keyframe-dense encode for smooth scrubbing). Overlay chapters (hero → varieties → selection → farm → press) reveal letter-by-letter as you scroll; the falling-apples finale plays itself once the CTA appears, then rests on a breathing final frame under a minimal glass footer. Includes an intro curtain, a guided auto-tour (Start tour, 1×/1.5×/2×), and a slide-out menu.

**Stack:** vanilla JS + GSAP ScrollTrigger + Lenis (via CDN), single `index.html`, no build step.

## Run locally

Any static server with **HTTP Range support** (required for video scrubbing):

```bash
npx serve .
```

Plain `python3 -m http.server` will NOT work — it lacks Range support and the video won't scrub.

## Deploy

Push to any static host (GitHub Pages, Netlify, Vercel, nginx). All of them support Range requests.

For GitHub Pages: Settings → Pages → Branch: `main` → Save.

## Files

- `index.html` — the whole site
- `orchard-scrub.mp4` — flythrough video, keyframe every 12 frames
- `orchard-poster.jpg` — poster / reduced-motion fallback
