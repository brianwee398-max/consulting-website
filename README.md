# consulting-website

Static landing page for an independent consulting business. Plain HTML and CSS: no build step, no dependencies.

## Files

- `index.html` — the page
- `styles.css` — all styles (colours are CSS variables at the top)
- `favicon.svg` — site icon
- `vercel.json` — Vercel settings (clean URLs, basic security headers)

## Deploy on Vercel

1. In Vercel, choose **Add New → Project** and import this repo.
2. Framework preset: **Other**. Leave the build command and output directory empty.
3. Deploy. Every push to `main` redeploys automatically.

## Local preview

```sh
npx serve .
```

## Before going live

Replace the bracketed placeholders in `index.html`: business name, testimonial, email, phone and the LinkedIn link.
