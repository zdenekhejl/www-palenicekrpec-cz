# Pálenice Krpec – palenicekrpec.cz

Jednostránkový web pálenice. Běží na Cloudflare Workers (Worker `palenicekrpec`, static assets), po pushi do `main` se nasadí sám přes Workers Builds.

- `public/` – hotový web, který se publikuje (kopie sestavená z původního Netlify nasazení, 2026-12-06).
- `wrangler.jsonc` – konfigurace Workeru; `name` se musí shodovat s názvem Workeru v Cloudflare.
- Ostatní soubory v kořeni (`index.html`, `css/`, `js/`, `package.json` s Parcelem) jsou původní zdroj z doby Netlify. Do `public/` se z nich nic automaticky nesestavuje, úpravy dělej přímo v `public/`.
- Náhled: `npx wrangler dev`.
