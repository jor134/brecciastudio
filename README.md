# Brecciastudio website

The studio site: home page, one page per game, served as static files by a Cloudflare Worker (`wrangler.toml`, files in `public/`).
Deploys from this repo through Workers Builds. To change the contact email, edit it in `public/index.html`.
