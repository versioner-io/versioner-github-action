# AGENTS.md — versioner-github-action

TypeScript GitHub Action that sends build/deployment events to the Versioner API. Node 20, `@actions/core`, Axios.

## Cross-repo context

This repo is one of the Versioner app repos.

1. Resolve `versioner-workspace` (nested parent **or** sibling — see that repo's `docs/agent/ECOSYSTEM.md` layout discovery).
2. Read:
   - `docs/agent/ECOSYSTEM.md` (routing / which repo)
   - `docs/agent/CONVENTIONS.md` (branches, PRs, commits)
3. Then follow **this file** for repo-local setup, test, and architecture.

Do **not** use `versioner-dev-docs`, kanban-markdown feature trees, or machine-specific paths like `/Users/phil...`.


## Build & test

```bash
just setup_local_dev    # npm install
just build              # ncc → dist/index.js (committed bundle)
just run_tests          # Jest (80% coverage threshold)
just test_coverage
just lint               # ESLint strict
just format             # Prettier
just ci                 # format → lint → build → test
```

**`dist/` is committed** (required for GitHub Actions consumption). Rebuild and commit dist when source changes.

## Architecture

- `src/index.ts` — entry; routes build vs deployment by `event_type`
- `src/inputs.ts` — input validation (action inputs / env)
- `src/api-client.ts` — Versioner HTTP client; preflight rejections 409/423/428
- `src/github-context.ts` — repo/SHA/branch/actor/workflow; `vi_gh_` env capture
- `src/types.ts` — payloads/responses
- `action.yml` — inputs/outputs

## Pre-commit / pre-PR gate (required)

Mirrors GitHub Actions `ci.yml` on PRs: lint, test, build, and **committed `dist/` must match build**.

| When | Command | Notes |
|------|---------|--------|
| **Final handoff (required)** | `just ci` | format → lint → build → tests |
| CI-equivalent | `npm ci && npm run lint && npm test && npm run build` then ensure `dist/` clean | CI also fails if dist dirty / out of date |
| After source changes | `just build` and **commit `dist/`** | required for Action consumers |

**Rules for agents**
1. Run **`just ci`** before commit/push.
2. If `src/` changed, rebuild and **include `dist/`** in the commit (excluding flaky absolute-path `.map` noise if tooling touches them — CI ignores `.map` diffs in one check but still requires up-to-date bundle).
3. Do not hand off with an outdated `dist/`.
4. Note commands + results on the card/PR.

## Local conventions

- Follow existing patterns
- Blank lines must be completely empty
- Add tests for new behavior; pass before PR
- Prefer editing existing files over creating new ones
