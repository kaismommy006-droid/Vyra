# Vyra

Personal homepage for **Vyra** (she/her).

## Run

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## Customize

Edit **`config/config.ts`** for profile, socials, Discord, theme, and effects.

- Themes: `config/themes.ts` (default **Rose Milk**, light)
- Fonts: Fraunces (headings) + Figtree (body) in `config/fonts.ts`

## Socials (configured)

| Platform | Handle / ID |
| -------- | ----------- |
| Discord | `x_xnv` · `1258001065509392469` |
| YouTube | [@baby06-s4h](https://www.youtube.com/@baby06-s4h) |
| TikTok | [@lelivyra](https://www.tiktok.com/@lelivyra) |
| Roblox | [kaiso](https://www.roblox.com/users/1539697413/profile) |

## Security

- CSP + frame/nosniff/referrer headers via `middleware.ts`
- Visitor counter rate limiting
- No secrets in client code

## Notes

Visitor counter uses `data/visitors.json` locally; on Vercel it falls back to `localStorage` when writes fail.
