# City Street Growth AI-Ops Rules Header

Project Code:

LFNYC-CSG

Project Name:

City Street Growth (LittleFightNYC concept / demo microsite)

Business Line:

Client Projects under Little Fight NYC

Tier:

Tier 1 — plain static concept/demo microsite (single page; no Functions/forms/booking/payments)

Risk:

Low — internal LiFi concept site. No client data, no forms, no payments. No custom domain.

Canonical Path:

/Users/davidmarsh/Desktop/LiFi NYC/Clients/City Growth Concept/city-street-growth

Remote:

https://github.com/omgitsthedm/city-street-growth.git  (default branch: `master`)

Host:

Netlify — project `littlefightnyc-citystreet-growth`. Static site, existing `netlify.toml` with `publish = "."` (whole repo root), no build. Force-404 redirects for `/.ai/*`, `/CLAUDE.md`, `/AGENTS.md`, `/*.md` were appended during AI-Ops onboarding.

Live URL:

`https://littlefightnyc-citystreet-growth.netlify.app` (Netlify subdomain; no custom domain configured)

Stack:

Static HTML/CSS/JS. Single `index.html` + `app.js` + `styles.css`. No framework, no build step.

## Commands

- Dev / preview: serve the folder statically (e.g. `npx serve .` or Netlify dev); no build needed.
- Build: none (`publish = "."`, static).
- Lint/format: none defined.
- Deploy: `git push origin master` → Netlify auto-publishes IF git-linked (a `.netlify/` state dir is present, suggesting CLI/linked use; verify). **push/deploy = production deploy → gated by clear, scoped confirmation from David**.

## Locked Rules

- Treat the deployed site as production. Branch is `master` (not main).
- Mobile-first, WCAG AA, LiFi footer ("Designed, Hosted and Cared For by LittleFightNYC.com").
- Images `.webp` + explicit `width`/`height` + lazy-load below the fold.
- LFNYC agency pricing is never published.
- `git push` (to `master`) / Netlify deploy = production deploy → gated. `.env`/secrets never read.
- `.ai/`, `CLAUDE.md`, `AGENTS.md` stay private via the `netlify.toml` force-404 redirects — do not remove them.

## City Street Growth QA Harness Map

Observational (agent may run): `git status/log`, read source/config, static local serve, public GET to littlefightnyc-citystreet-growth.netlify.app, read-only Netlify deploy metadata.

Transactional/gated (David-run / approved): `git push` / Netlify deploy; DNS/domain/env changes. (No forms or payments on this site.)
