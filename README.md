# Mirox Energy – Website

Static one-page website for **Mirox Energy** (photovoltaic installation in Germany).
Plain HTML/CSS/JS with no build step and no dependencies. It deploys to Vercel as is.

## Project structure

```
index.html            Main page (all styles and scripts inline)
404.html              Custom error page (Vercel serves it automatically)
impressum.html        Legal notice (placeholders – see checklist)
datenschutz.html      Privacy policy (placeholders – see checklist)
img/                  Photos as WebP (800px + 1600px versions)
fonts/                Self-hosted fonts (GDPR: no Google Fonts requests)
favicon.ico, logo-mark.svg, apple-touch-icon.png, icon-*.png
og-image.jpg          Social share preview (1200×630)
site.webmanifest      Web app manifest
robots.txt, sitemap.xml
vercel.json           Vercel config: clean URLs, caching, security headers
.htaccess             Only used if hosted on Apache (IONOS, Strato…), ignored by Vercel
serve.mjs             Local preview server (not deployed)
```

## Local preview

```bash
npm run dev                 # http://localhost:3000
PORT=3047 npm run dev       # if port 3000 is taken
```

The local server supports clean URLs (`/impressum`) and the 404 page, just like Vercel.

## 1. Push to GitHub

The repository is already initialised with a first commit. Create an **empty** repository on GitHub (without README or .gitignore), then:

```bash
git remote add origin https://github.com/<user>/mirox-energy.git
git push -u origin main
```

Working material (`photo/`, `ref.png`, the brief, `CLAUDE.md`, screenshots) is excluded via `.gitignore` and stays on your machine only.

## 2. Deploy to Vercel

1. Go to [vercel.com/new](https://vercel.com/new) → **Import** the GitHub repository.
2. Settings:
   - **Framework Preset:** `Other`
   - **Build Command:** leave empty
   - **Output Directory:** leave empty (the project root is served)
   - **Install Command:** leave empty
3. Click **Deploy**. Every later `git push` to `main` deploys automatically, and pull requests get preview URLs.

## 3. Connect the domain

1. Vercel → Project → **Settings → Domains** → add `mirox-energy.de` **and** `www.mirox-energy.de`.
2. Set `www` to redirect to `mirox-energy.de` (Vercel offers this when you add the domain).
3. Create the DNS records Vercel shows you at your domain registrar. HTTPS is set up automatically.

> If the real domain is **not** `mirox-energy.de`, search and replace it in:
> `index.html` (canonical, Open Graph, JSON-LD), `impressum.html`, `datenschutz.html`, `robots.txt`, `sitemap.xml`, `.htaccess`.

## Before going live – checklist

- [x] **Phone and email**: +49 151 24495513 · miroxenergy@gmail.com (contact section, call buttons, JSON-LD, Impressum, Datenschutz).
- [ ] **Address**: replace the placeholder in the contact section of `index.html`, add it to the JSON-LD and the Impressum.
- [ ] **Impressum / Datenschutz**: fill in all yellow `<mark>` placeholders and have the privacy policy legally reviewed. Then change `noindex, follow` to `index, follow` in both files.
- [ ] **Forms**: both forms only show a success message for now. Connect them to a form service (e.g. Formspree, Web3Forms, Basin) or a Vercel function. See `// TODO` in the script of `index.html`.
- [x] **Instagram**: https://www.instagram.com/miroxenergy (contact section + JSON-LD `sameAs`).
- [ ] **LinkedIn / WhatsApp**: these two icons in the contact section still point to `#`.
- [ ] **Testimonials**: replace the example reviews with real ones.
- [ ] **Google Search Console**: add the domain and submit `https://mirox-energy.de/sitemap.xml`.

## Notes on editing text

Headings and paragraphs use `&nbsp;` and `<span class="nw">…</span>` on purpose, to prevent single words on a line and lines ending with short words (auf, der, und…). Keep them in place when editing text, and check the result on a phone afterwards.
