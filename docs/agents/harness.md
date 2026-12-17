# Harness config

Read by the harness SDLC skills (`implement`, `verify`, `review-gate`, `commit`, `pr`, `implement-loop`, `release`). Keep each value to one line; point at a file for anything longer.

## Repo

- Base branch: `main`
- Branch name: `<type>/<slug>`
- Commit style: `type(scope): imperative summary (ISSUE-ID)`; scope optional; scopes: `web`, `api`
- Writing rules: sentence-case UI labels (`CLAUDE.md`)

## Tracker

- Kind: local markdown, one file per issue under `docs/issues/` (created with the first issue)
- Team or project: none
- States: start `In Progress`, finish `In Review`; `Done` is human (a `Status:` line in each issue file)
- Triage labels: `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix` (a `Labels:` line in each issue file)
- Implement loop methodology: default

## Specs and domain docs

- Specs: `docs/specs/<feature>.md` (criteria `AC-n`, tickets cite them; folder created with the first spec); feature docs in `docs/*.md` (budgets, trips, google-sheets, ...)
- Glossary: `GLOSSARY.md` at the root; ADRs: `docs/adr/` (neither exists yet)

## Commands

Run from the repo root unless noted. Touched-files forms preferred.

- Format: `npx oxfmt <files>` from `api/` or `web/`
- Lint: `npx oxlint <files>` from `api/` or `web/`; whole repo `npm run check`
- Typecheck or build: api `npx tsc -p tsconfig.build.json --noEmit` (in `api/`); web `npx tsc --noEmit -p .` (in `web/`)
- Unit tests (one file): `npx vitest run <file> --maxWorkers=2` from `api/` or `web/`
- Full local CI: `npm run check && (cd web && npx tsc --noEmit -p .) && npm test` (mirrors the `check` job in `.github/workflows/docker-build.yml`)
- Heavy-command limits: `--maxWorkers=2` for vitest; run via the core `quiet.sh`

## Worktrees and servers

- Issue worktree: `git worktree add` under `.claude/worktrees/<issue>`; run `npm run install:all` there
- Dev server: `npm run dev` (API :3003, web http://localhost:5173); usually the user's, don't touch it
- Second server for a worktree: core `dev-server.sh start <name> -- <dev command>`; ask first if ports clash

## Verify

- UI: http://localhost:5173; browser order Claude in Chrome, Playwright MCP, none
- Test account: local `dev@localhost` (open the app once, then `npm run seed:demo --prefix api`; `-- --remove` undoes it); other users via `X-Dev-User` header, non-production only (`docs/users-and-access.md`)
- Special data or scratch env: mock bank provider (`BANKING_PROVIDER=mock`, see `api/src/bank-connections/config/banking.config.ts`); file-imported transactions stay in the browser
- API or CLI: curl http://localhost:3003 with `X-Finkit: 1` on changing requests (Origin is not checked locally), optional `X-Dev-User`

## Review and ship

- Review record: harness default
- Extra review lanes: rules in `CLAUDE.md` (DB, security, UI components, new pages); `docs/api-architecture.md`, `docs/web-architecture.md`
- PR screenshots host: `pr-assets` orphan branch (not created yet; the pr skill creates it on first use)
- CI on PRs: yes (`check` job for api and web; Docker builds don't push on PRs)

## Project skills

- none
