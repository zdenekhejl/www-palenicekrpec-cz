# Pálenice Krpec – palenicekrpec.cz

Jednostránkový web pálenice. Běží na Cloudflare Workers (Worker `palenicekrpec`, static assets), po pushi do `main` se nasadí sám přes Workers Builds.

- `public/` – hotový web, který se publikuje. Úpravy dělej přímo tady.
- `wrangler.jsonc` – konfigurace Workeru; `name` se musí shodovat s názvem Workeru v Cloudflare.
- Náhled: `npx wrangler dev`, nebo jen `python -m http.server --directory public`.

## Struktura webu

- `public/index.html` – celá stránka včetně malého skriptu (galerie, zvýraznění menu).
- `public/palenice.css` – vzhled (barvy v proměnných na začátku souboru).
- `public/galerie/` – fotky; ke každé `<název>.jpg` patří náhled `<název>-nahled.jpg` (šířka 800 px).
- `public/favicon.svg`, `public/ikona-180.png` – ikona webu (kapka).

## Nová sezóna

Datum otevření je na webu na více místech, při změně uprav všechna:

- `index.html`: úvod („Otevřeno od …“) a karta Otevírací doba.
- `index.html`: strukturovaná data v `<head>` (`validFrom` a `validThrough` u otevírací doby), podle nich ukazují otevírací dobu vyhledávače.
