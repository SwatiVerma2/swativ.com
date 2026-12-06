# swativ.com

Personal portfolio of **Swati Verma**, a backend engineer building payment, scheduling and real-time tracking systems for healthtech with Java and Spring Boot.

Live at **[swativ.com](https://swativ.com)**

## What's here

| Path | Purpose |
|------|---------|
| `public/index.html` | The whole site: one page with inline CSS and JS, no build step |
| `public/assets/logos/` | Company logos for the Experience rows (see below) |
| `public/assets/favicons/` | `favicon.svg` and `apple-touch-icon.png` |
| `public/Swati_Verma_Resume.pdf` | Resume linked from the "Download resume" buttons |
| `public/og-image.png` | 1200×630 preview image for link sharing |
| `wrangler.jsonc` | Cloudflare config: serves `public/` as static assets |

## Run locally

No build step. Open `public/index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000 --directory public
# then visit http://localhost:8000
```

## Company logos

The Experience rows show these as 48px rounded squares, falling back to an initials tile ("VH", "TM") if a file is missing:

- `public/assets/logos/valeo.png`
- `public/assets/logos/techmahindra.png`

Use square images with their own background colour; they fill the tile edge to edge. 96×96 or larger keeps them sharp on retina screens.

## Terminal cursor

On desktop (a mouse or trackpad), the site replaces the pointer with a blinking block like the one in the "SV" monogram. Over links and buttons it stops blinking and types a short shell-style hint. Touch devices, keyboard users and visitors without JavaScript keep the normal cursor.

- **Add a hint:** put `data-cursor="your text"` on any element, for example `<a href="#talks" data-cursor="cd ./talks">`. Links and buttons without one say `open`.
- **Hint after a click:** add `data-cursor-done="copied"` to show different text for 1.5 seconds after a click.
- **Turn it off:** remove `term-cursor` from `<html class="term-cursor">` in `public/index.html`. The normal cursor comes back and nothing else changes.
- **Colour:** set by `--cursor-color` in the CSS (mint on dark, royal blue on light).

## Deploy

Hosted on Cloudflare Workers (static assets), connected to this repo with Workers Builds:

- Build command: *(empty)*
- Deploy command: `npx wrangler deploy`

Every push to `main` redeploys the site.
