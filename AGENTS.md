# AGENTS.md

Gibson Caretaker Services: Cloudflare Worker plus a static public site for a Darlington, WI yard and home-help business. Live site: `https://gibsoncaretakerservices.com`.

Default branch: `main`. This standards branch was cut from `main` at `2fccc72df77b3ec2311ed6172879e9c87a56b664`.

## Source of Truth

When files disagree, trust code on the current branch over older docs.

| Area | Source of Truth |
|---|---|
| Public pages and assets | `public/` (`index.html`, `privacy.html`, `404.html`, `_headers`, images, `robots.txt`, `sitemap.xml`) |
| Worker routes and contact pipeline | `src/index.js` |
| Bindings, assets, email, D1 | `wrangler.jsonc` |
| D1 schema | `migrations/0001_init.sql` |
| npm scripts and lockfile | `package.json`, `package-lock.json` |
| Phone swap | `scripts/set-phone.mjs` |

`README.md`, `HANDOFF.md`, `SETUP.md`, `SETUP-leadbackup-and-spamgate.md`, `THE-ENDGAME-flow-and-reliability.md`, and `CLAUDE-CODE-PROMPT.md` are operator notes. Several still describe a contact form and a `(608) 555-5555` placeholder. Current `public/index.html` uses call, text, and email CTAs and the number `(608) 341-7826`. The Worker still implements `POST /api/contact` and `GET /api/leads`.

`backups/` is historical. `scripts/*.py` are local design and QA helpers; many need Playwright and some target the live site. They are not npm scripts.

No WESTFALL or Jotter manuscript is in this repository.

## Architecture

One Worker named `gibson-caretaker-services`:

- Serves `public/` through the `ASSETS` binding (`not_found_handling`: `404-page`).
- `POST /api/contact`: honeypot, name/phone validation, optional Turnstile (`TURNSTILE_SECRET`), optional D1 lead insert (`DB`), then email through `MAIL` (`mimetext` + `cloudflare:email`).
- `GET /api/leads`: returns 404 unless `ADMIN_KEY` is set and `?key=` matches.

`wrangler.jsonc` sets `compatibility_date` `2025-09-01`, `nodejs_compat`, observability, `send_email` binding `MAIL` to `gibsoncaretakerservices@gmail.com`, and D1 `gibson-leads`. Secrets stay in Cloudflare, not in git. `.gitignore` covers `.dev.vars`, `.env`, `node_modules/`, `.wrangler/`, and `dist/`.

There is no compile or bundler step. HTML, CSS, and JS in `public/` are served as committed.

## Commands

Verified on this Cloud VM (Node 22, npm 10) from the repo root:

```bash
npm ci
npm install
```

`package.json` scripts that exist:

| Script | Command | Notes |
|---|---|---|
| `npm run set-phone -- <10digits>` | `node scripts/set-phone.mjs` | Rewrites phone strings in `public/index.html`. Needs exactly 10 digits. |
| `npm run dev` | `wrangler dev` | Local Worker. Do not run under the hard locks below. |
| `npm run deploy` | `wrangler deploy` | Production publish. Do not run. |
| `npm run db:init` | `wrangler d1 execute gibson-leads --remote --file=migrations/0001_init.sql` | Remote D1. Do not run. |

There is no `build` script and no `test` script. Do not invent either.

Cloud install for agents is `.cursor/environment.json`: `npm ci` in this repo. That file must not run Wrangler or any deploy command.

## Hard locks

- Never push to `main` or `master`. Never merge a PR. Never deploy.
- Never run Wrangler, including `wrangler deploy`, `wrangler dev`, `wrangler d1`, `wrangler secret`, `npx wrangler`, `npm run dev`, `npm run deploy`, and `npm run db:init`.
- Never commit or print secrets, tokens, `.dev.vars`, or `.env` values.
- Work on a feature branch and open a PR for Zac Gibson to review.
- Do not edit a WESTFALL or Jotter manuscript if one appears later.

`HANDOFF.md` and `CLAUDE-CODE-PROMPT.md` tell a human operator to deploy with Wrangler. Those steps are out of scope for agents.

## Proof gate

A change is not done until:

1. `npm ci` exits 0.
2. Touched files still match Source of Truth above.
3. No Wrangler, deploy, or `main` push was used.
4. If `public/` UI changed, the affected pages were checked in a browser or the closest substitute, including related routes that share the same markup.
5. The PR description states what ran and the result. If a check could not run because Wrangler is locked, say that.

Default branch `main` has no `.github/workflows` in tree. Open PR #3 adds a Release Guard workflow on another branch; that is not on `main`. Open PR #2 is a draft README/LICENSE change against an older branch.

## Open PRs at standards-upgrade time

- https://github.com/zgib89/Gibson-Caretaker-Services/pull/3 — release safety (not merged)
- https://github.com/zgib89/Gibson-Caretaker-Services/pull/2 — draft LICENSE/README (not merged)
