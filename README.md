# Ruhi Mart — React E-commerce (Vite)

Features: product listing, search/filter/sort, product page, cart drawer, Add to cart, Buy now, checkout with order confirmation. Cart persists in localStorage.

## Run locally
```bash
npm install
npm run dev
```
## Build
```bash
npm run build && npm run preview
```
## Deploy to Netlify
1. Push to GitHub, then Netlify → **Add new site → Import an existing project**.
2. Build command `npm run build`, publish directory `dist` (already set in `netlify.toml`). Deploy.
3. Or drag-and-drop: run `npm run build` and drop the `dist` folder on app.netlify.com/drop.
`netlify.toml` and `public/_redirects` make /shop and /checkout work on refresh.

## Preview file
`npm run build:preview` makes one self-contained HTML file in `preview-dist/`.

## Deploy to Vercel
1. Push this folder to GitHub (`git init && git add . && git commit -m "init"`).
2. On vercel.com choose **Add New → Project**, import the repo.
3. Framework preset: **Vite** (auto-detected). Build: `npm run build`, output: `dist`. Click Deploy.
`vercel.json` already handles page refreshes on routes like /shop.

## Vercel quick steps
CLI (no GitHub needed): `npm install -g vercel`, then inside this folder run `vercel` and later `vercel --prod`.
GitHub: push the folder, then vercel.com → Add New → Project → Import → Deploy.
