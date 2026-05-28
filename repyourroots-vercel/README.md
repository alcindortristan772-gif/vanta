# RepYourRoots Storefront

Vercel-ready React/Vite storefront for RepYourRoots.

## Run locally
```bash
npm install
npm run dev
```

## Deploy to Vercel
1. Upload this folder to GitHub.
2. Import the repo in Vercel.
3. Build command: `npm run build`
4. Output directory: `dist`

## Connect Shopify
Open `src/main.jsx` and replace:
```js
const SHOPIFY_CHECKOUT_URL='https://YOUR-SHOPIFY-STORE.myshopify.com/cart';
```
with your real Shopify cart/product URL or implement Shopify Buy Button / Storefront API.

## Legal notes
Do not use FIFA logos, official tournament marks, federation crests, team logos, or jersey replicas unless licensed. Use original artwork, country flags, country-inspired colors, and your own brand assets.
