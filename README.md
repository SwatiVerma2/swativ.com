# swativ.com

Personal portfolio of **Swati Verma**, a backend engineer building payment, scheduling and real-time tracking systems for healthtech with Java and Spring Boot.

Live at **[swativ.com](https://swativ.com)**

## What's here

| File | Purpose |
|------|---------|
| `public/index.html` | The whole site: one self-contained page with inline CSS and JS |
| `public/Swati_Verma_Resume.pdf` | Resume linked from the "Download resume" buttons |
| `public/og-image.png` | 1200×630 preview image for link sharing (Open Graph / Twitter) |
| `wrangler.jsonc` | Cloudflare config: serves the `public/` folder as static assets |

## Run locally

No build step. Open `public/index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000 --directory public
# then visit http://localhost:8000
```

## Deploy

Hosted on Cloudflare Workers (static assets), connected to this repo with Workers Builds:

- Build command: *(empty)*
- Deploy command: `npx wrangler deploy`

Every push to `main` redeploys the site.
