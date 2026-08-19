# Likenew Laundry — Item Lookup (Public Page)

Standalone, static customer-facing page — no build step, no dependencies.
Customers search for items they left behind by name, ID, or phone number.

It calls the **Likenew Laundry** backend's public search API
(`/api/public/customer-items/search`), which lives in the main
`likenew-laundry` project.

## Local testing

1. Make sure the main `likenew-laundry` backend is running (`npm run dev` in
   that project — defaults to `http://localhost:3000`).
2. Open `index.html` directly in a browser, or serve it locally:
   ```
   npx serve .
   ```
3. Search for something in the seeded data (e.g. "Ahmed Zaki" or "11250").

## Before going live

Open `index.html` and update the `API_BASE` constant near the top of the
`<script>` block to your production backend URL, e.g.:

```js
const API_BASE = "https://likenew-laundry.vercel.app";
```

## Deploying

This is a single static HTML file — it can be deployed anywhere:
- **Vercel**: `vercel deploy` from this folder (zero config needed), or drag-and-drop this folder in the Vercel dashboard.
- **Netlify**, **GitHub Pages**, or any static host — just upload `index.html`.

Once deployed, point your custom domain at it from that host's dashboard.
