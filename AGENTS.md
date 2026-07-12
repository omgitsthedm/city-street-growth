# AI Tool Entry

Read `.ai/RULES.md` and `.ai/STATE.md` before working, then `CLAUDE.md`.
The shared project rules live in `.ai/RULES.md`; current state in `.ai/STATE.md`.

Static concept microsite (single-page, branch `master`). No forms or payments. Do not push/deploy or mutate production without the required gate (clear, scoped confirmation from David). `git push` to `master` / Netlify deploy = production deploy. Don't read `.env`/secrets. Keep the `netlify.toml` force-404 block that hides `.ai/`, `CLAUDE.md`, `AGENTS.md`, and `*.md`.
