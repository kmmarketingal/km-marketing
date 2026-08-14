# KM Marketing

Modern AI-powered marketing agency website (Albanian).

**Live demo structure** — single-page static site ready for Vercel / Netlify / GitHub Pages.

## Features

- Responsive design (mobile + desktop)
- Smooth scroll navigation
- Contact form with success feedback
- Infinite marquee
- Scroll reveal animations
- Brand colors: orange `#FF6200`, cream background

## Deploy on Vercel (recommended)

### Option 1 — From GitHub (best)

1. Create a new repository on GitHub
2. Upload the contents of this folder (`index.html` + `README.md`)
3. Go to [vercel.com](https://vercel.com) → **Add New Project**
4. Import your GitHub repository
5. Click **Deploy** (no build settings needed)

Your site will be live at `https://your-project.vercel.app`

### Option 2 — Vercel CLI

```bash
npm i -g vercel
cd km-marketing
vercel
```

### Option 3 — Drag & drop

1. Go to [vercel.com/new](https://vercel.com/new)
2. Drag the entire `km-marketing` folder
3. Deploy

## Local preview

Just open `index.html` in any browser, or run:

```bash
npx serve .
```

## Customize

- **Phone / WhatsApp / Email** → search for `+355 69 000 0000` and `info@km-marketing.al` in `index.html`
- **Social links** → search for `instagram.com`, `facebook.com`, etc.
- **Colors** → Tailwind config at the top of `index.html`

## Tech

- HTML + Tailwind CSS (CDN)
- Vanilla JavaScript
- No build step required
