# Maison Atelier — fashion portfolio

Static site, no framework. Requires Node.js only for the tiny gallery script and the local server.

## Add your photos
Put images (jpg, png, webp) in the folders inside `images/`:
Structured gowns, PANTS, Cooperate wears, Others. Add as many as you like per folder; each section slides through its own photos.
After adding or renaming photos, run `npm run gallery` (or just `npm run dev`).

## Run locally (cmd)
    cd atelier-portfolio
    npm run dev
Open the address shown, usually http://localhost:3000. Stop with Ctrl + C.

## Customise
- Brand name, text, contact details: index.html
- Colours, fonts, background: top of css/style.css
- Slide speed: the 4500 (milliseconds) in js/main.js

## Deploy on Vercel
Push the folder to GitHub, import it on vercel.com (Framework Preset: Other). vercel.json already runs the gallery script on every deploy.
Or run `npx vercel` then `npx vercel --prod`.
