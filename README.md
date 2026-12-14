# Carnicería La Barraca — cinematic site

Five-page cinematic walkthrough with a working counter order flow, bilingual ES/EN, live opening status, and WhatsApp checkout.

## Run locally

Any static server from this folder, then open `index.html`:

```bash
npx serve .
```

## Deploy

GitHub Pages: push `index.html` and `assets/` to the `main` branch, then **Settings → Pages → Deploy from a branch → main / root**.

## What is here

- `index.html` — all markup, styles and app logic (66 KB)
- `assets/media/` — five cinematic frames extracted from the original single-file version
- `assets/new/` — thirteen high-resolution WebP product and board photographs supplied by the client, max 1800 px
- `assets/` — the six original clean photographs

The low-clarity embedded frames and product shots were replaced with the high-resolution set. The canvas cross-dissolve now holds each frame for two thirds of its beat instead of blending at 50/50, which removes the double-exposure blur.

Scrolling is completely free. The hero is one normal viewport, not a scroll track, so one scroll reaches the counter section. The five-frame film starts on load and loops continuously on a 12-second timer; there is no play button. Page scroll never drives or stops it. Chapter pills jump to a frame without moving the page, and the **Visit & FAQ** link jumps straight to that page. Under `prefers-reduced-motion` the film stays on its first frame. The distracting "Daily Cuts" and "Jamón Ibérico + Add" hotspots were removed from the hero.

Routing: each page has a real URL fragment (`#cuts`, `#jamon`, `#pantry`, `#visit`) pushed with the History API. Browser Back and Forward work, refresh restores the page, and chapter links are shareable. A direct load of `/#jamon` opens the Jamón page.

Expanded copy: a three-move craft section, the Edu and Abdul founding story from the Las Provincias interview, a real Google reviews section, and extra blocks on all four chapter pages. New copy carries `data-en` / `data-es` so the ES/EN toggle translates it too.

Restored from the published site: the **Detrás del Mostrador / Meet Edu and Abdul** section with the photo of the two butchers and the **Cocido Pack** order button; the two original burger photos on the Cuts page; the three board product cards on the Jamón page; and the Abdul & Edu counter photo plus Desuflí jam and Laumarsol honey photos on the Pantry page. Those images are in `assets/restored/`.

## Implemented on top of the supplied build

- Extracted all base64 media to files: 3.59 MB HTML → 66 KB, with images now cacheable and lazy-friendly.
- Removed unsupported "dry-aged" product claims; wording now matches the verified research.
- `document.documentElement.lang` follows the ES/EN toggle.
- Order bag persists in `localStorage` across reloads.
- Autoplay and dust particles are disabled under `prefers-reduced-motion`.
- Added a meta description, an inline SVG favicon, a skip link, and `ButcherShop` JSON-LD with real address, phone, hours, coordinates and Instagram.

## Known gaps

- The hero is a five-frame canvas cross-dissolve with zoom, not true video. If real footage or the enhanced Gemini clip arrives, it should replace the frame sequence.
- JS-swapped page views mean search engines see mostly the home view. Real per-chapter URLs or static pages are the next SEO step.
- Tailwind and Lucide still load from CDNs (the zero-build tradeoff). A compiled CSS build would remove the production console warning.
- Instagram reels are still not pulled; the login handoff timed out.
