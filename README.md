# GravCap merge

Merged GravCap Brewing back-office and TV ticker app (Cloudflare Worker, D1, vanilla front end). Secrets stay in `.dev.vars` or Wrangler secrets, not in the repo.

**Live site (shared back-office worker):** https://gravcap-backoffice.gravcapbrewing.workers.dev

## Tech

Cloudflare Workers, D1, and static assets in `public/`. Copy `.dev.vars.example` to `.dev.vars`, then `npm install` and `npm run dev`. See `SETUP.md`.

Built with Grok Bot.
