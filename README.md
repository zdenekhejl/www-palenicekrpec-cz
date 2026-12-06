# Pálenice Krpec – palenicekrpec.cz

Jednostránkový web pálenice. Běží na Cloudflare Workers (Worker `palenicekrpec`, static assets), po pushi do `main` se nasadí sám přes Workers Builds.

- `public/` – hotový web, který se publikuje. Úpravy dělej přímo tady.
- `wrangler.jsonc` – konfigurace Workeru; `name` se musí shodovat s názvem Workeru v Cloudflare.
- Náhled: `npx wrangler dev`.
