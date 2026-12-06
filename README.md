# swativ.com

Personal portfolio of **Swati Verma**, a backend engineer building payment, scheduling and real-time tracking systems for healthtech with Java and Spring Boot.

Live at **[swativ.com](https://swativ.com)**

## What's here

| File | Purpose |
|------|---------|
| `index.html` | The whole site: one self-contained page with inline CSS and JS |
| `Swati_Verma_Resume.pdf` | Resume linked from the "Download resume" buttons |
| `og-image.png` | 1200×630 preview image for link sharing (Open Graph / Twitter) |

## Run locally

No build step. Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deploy

Hosted on Cloudflare Pages, connected to this repo:

- Framework preset: None
- Build command: *(empty)*
- Build output directory: `/`

Every push to `main` redeploys the site.
