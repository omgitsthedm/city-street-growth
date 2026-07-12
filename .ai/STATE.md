# City Street Growth AI-Ops State

## Identity

- Project Code: LFNYC-CSG
- Name: City Street Growth (LittleFightNYC concept / demo microsite)
- Tier: Tier 1 · Risk: Low (internal concept site, no forms/payments)
- Canonical Path: /Users/davidmarsh/Desktop/LiFi NYC/Clients/City Growth Concept/city-street-growth
- Git-backed: yes · Remote: https://github.com/omgitsthedm/city-street-growth.git · Default branch: `master`

## Current Stamp

- Updated: 2026-06-28
- Updated By: Claude
- Basis: AI-Ops onboarding (handoff-ready). Read-only scope on content.
- Git HEAD at onboarding: e10998e

## Rules Version

- 2026-06-27-aiops-foundation-v1

## State Confidence

- High for path/repo/branch/remote/stack/commands and Netlify project name.
- No custom domain (none in HTML/sitemap) — live URL is the Netlify subdomain.

## Current Live Truth

- Live URL: `https://littlefightnyc-citystreet-growth.netlify.app`. Host: Netlify, static, `publish = "."`.
- Netlify `forms` feature: not enabled (no forms — expected).
- Production QA status: not run by AI-Ops.

## Repo State

- Branch `master`, in sync with origin at onboarding; clean working tree.
- Files: `index.html`, `app.js`, `styles.css`, `netlify.toml`. A `.netlify/` dir is present (CLI/link state).
- No `404.html` present — the force-404 redirects still return 404 status (Netlify default 404 body).

## Risk / Compliance

- No forms, no payments, no client data. Internal LiFi concept/demo.

## QA-PENDING

- Confirm whether this is an active client deliverable or an internal concept (affects whether it should stay published). Observational — ask David.
- After next deploy, verify `/.ai/STATE.md`, `/CLAUDE.md`, `/AGENTS.md` return 404 on live. Observational.

## Do Not Touch

- `.env`/secrets.
- The appended `netlify.toml` force-404 redirect block.
- `git push` to `master` / Netlify deploy without clear, scoped confirmation from David.

## Proposed Changes / Inbox

- Consider adding a `404.html` so blocked paths serve a branded 404 (optional, out of onboarding scope).

## Next Steps Queue

- Verify `.ai/*` returns 404 on live after a deploy.
- Confirm project intent (concept vs client deliverable).

## Recent Session History

- 2026-06-28: Claude onboarded City Street Growth to AI-Ops (handoff-ready). Created `.ai/{LOCK,RULES_HEADER,RULES,STATE}.md` + `AGENTS.md` pointer; created `CLAUDE.md` (none existed); appended force-404 redirects to the existing `netlify.toml`. No site content changed. Static single-page site on `master`.

## Next Agent Directive

Read `.ai/RULES.md` + `.ai/STATE.md` + `CLAUDE.md` first. Static concept microsite on `master`, no forms/payments. `git push` / Netlify deploy = production deploy (gated). Keep the `netlify.toml` force-404 block. Don't read `.env`/secrets.

## Emergency / Bypass Notes

- No bypass for deploy/push/production mutations.
- Bypass/YOLO is only an execution accelerator for approved local setup and read-only verification.
- Emergency mode: stop, preserve evidence, smallest reversible action.
