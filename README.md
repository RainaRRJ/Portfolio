# Raina Rose Jinson – Portfolio

My personal portfolio website: a dark, full-screen, animated site covering my work as an Implementation Executive at GBG, my Prismora data products, automation work and how I build with AI.

## Features

- Liquid cursor reveal hero (SVG goo filter mask)
- Curved horizon section transitions
- Layered right-side navigation drawer
- Pixel-dissolve buttons
- Live Prismora demos (synthetic data only)
- No cookies, analytics or third-party requests; all fonts self-hosted
- Built for WCAG 2.2 AA: keyboard navigation, skip link, focus states, screen-reader text and a pause-motion control

## Works on its own

`index.html` is fully self-contained: the demos, policy pages, screenshots and fonts are built into it, so it works even if you open or share that one file. The other folders are kept for GitHub and so the policy pages also have their own addresses.

## Structure

```
index.html          main site
privacy.html        Privacy Policy (UK GDPR)
cookies.html        Cookie Policy (PECR)
demos/              Prismora live demos (synthetic data)
img/                project screenshots
fonts/              self-hosted fonts + OFL.txt licence
```

## Run locally

Open `index.html` in a browser, or serve the folder:

```
python -m http.server 8000
```

then visit http://localhost:8000

## Deploy with GitHub Pages

1. Push this folder to a GitHub repository.
2. Go to **Settings → Pages**, choose **Deploy from a branch**, pick `main` and `/ (root)`.
3. Your site will be live at `https://<your-username>.github.io/<repo-name>/`.

## Fonts and licences

- Archivo, IBM Plex Mono, Lora, DM Sans – SIL Open Font License 1.1 (see `fonts/OFL.txt`)
- Clash Display (optional, headings) – not included. It's free from Fontshare under the ITF Free Font License. To use it, add the `.woff2` files to `fonts/` and point the `@font-face` rule at them.

All graphics and screenshots are my own.

© Raina Rose Jinson
