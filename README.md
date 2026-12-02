# umino-bba.com

Static site served by the Cloudflare Worker `umino-bba-com` (static assets only) on
the custom domain `umino-bba.com`. Moved from Cloudflare Pages on 2026-12-03; like
Pages, unknown paths get `index.html` (`not_found_handling`).

Deploy: pushing to `main` deploys it (Workers Builds runs `npx wrangler deploy`);
by hand, `npx wrangler deploy` (or any wrangler 4).
