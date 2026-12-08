# Newgen Esports (NWG) — Portfolio Website

Official portfolio website for **Newgen Esports (NWG)** (`newgen.page`), built for **Cloudflare Workers Static Assets**.

## Quick Deploy to Cloudflare Workers

1. Push this repository to GitHub (`newgen-esports`).
2. In **Cloudflare Dashboard → Workers & Pages → Create → Import a repository**, select `newgen-esports`.
3. Leave build command empty, set deploy command to `npx wrangler deploy`, and deploy.
4. Once live, go to **Worker Settings → Domains & Routes → Add Custom Domain** and add `newgen.page` (after pointing Porkbun nameservers to Cloudflare).

## Updating Social Media Links

Open `public/index.html` and edit the `SOCIAL_LINKS` object near the top of `<script>`:

```js
const SOCIAL_LINKS = {
  instagram: "https://instagram.com/yourhandle",
  discord: "https://discord.gg/yourinvite",
  youtube: "https://youtube.com/@yourchannel",
  x: "https://x.com/yourhandle"
};
```
