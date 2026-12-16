# shayesapps.com

The website for Shayes Apps LLC: plain HTML and one stylesheet, with no build step.

## Hosting

shayesapps.com runs on Cloudflare Workers as static assets, set up the same way as
recurrence-app.com, progresstracker-app.com and countdowns-app.com. The `shayesapps-web`
Worker is connected to this repository with Workers Builds:

- There's no build command. Pushes to `main` deploy with `npx wrangler deploy`; other
  branches get a preview URL on workers.dev.
- `wrangler.jsonc` serves the repo root, so `/apps` serves `apps.html` (and `/apps.html`
  redirects to `/apps`), and unknown paths get `404.html` with a 404 status.
  `.assetsignore` keeps repo-only files such as `wrangler.jsonc`, `README.md`, `LICENSE`
  and `CNAME` off the site. Add any new repo-only file there.
- `_headers` sets security headers, cache lifetimes, and `noindex` on workers.dev.
- `_redirects` holds the 301s for retired URLs. The app deep-link pages (`/countdowns`,
  `/birthdays` and the rest) are ordinary pages that open the app, not redirects.
- Both custom domains go in `wrangler.jsonc` `routes`, and Cloudflare manages their DNS
  records and certificates. A hostname that still has other DNS records fails the deploy,
  so when moving the domains from GitHub Pages, delete the GitHub A records and the `www`
  CNAME just before the deploy that adds them. Leave the iCloud Mail, Google, Apple and
  Bluesky records alone. The `www` to root redirect is a zone Redirect Rule.

To check the site locally the way Cloudflare serves it, with the headers, redirects and
404 page, run `npx wrangler dev` (http://localhost:8787).
