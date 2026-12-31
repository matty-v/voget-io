# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

`voget-io` is a single-page personal portfolio site (voget.io) built with Vite + React 19 + TypeScript + Tailwind CSS v3, deployed to Firebase Hosting.

## Runtime

Frontend development, CI and Hosting builds require Node.js 22.12 or newer; workflows use Node 22. Mermaid 12 requires ES2024 browsers (Safari 17.4 or newer). The component explicitly keeps the previous dagre layout and classic look with strict security and the custom base theme.

## Commands

```bash
npm run dev          # Vite dev server at http://localhost:5173
npm run build        # tsc -b (typecheck) then vite build → dist/
npm run lint         # ESLint over the repo
npm run test         # Vitest in watch mode
npm run test:run     # Vitest once (used in CI)
npm run test:ui      # Vitest UI
npm run test:e2e     # Playwright e2e (starts dev server automatically)
npm run deploy       # build + firebase deploy (manual; CI normally deploys)
```

Run a single unit test: `npx vitest run src/components/ui/button.test.tsx` (or `npx vitest -t "name"` to filter by test name).
Run a single e2e test: `npx playwright test e2e/home.spec.ts --project=chromium`.

There is no combined "typecheck" script — `npm run build` typechecks via `tsc -b`, and CI runs `npx tsc --noEmit` separately.

## Architecture

- **Client-side routing is hand-rolled** in `src/App.tsx` using the History API (`pushState` + `popstate`) and a `page` state variable — there is no router library. Adding a route means adding a `case` to the `renderContent()` switch and a link that calls the `navigate` helper. Firebase's `rewrites` (in `firebase.json`) send all paths to `index.html` so deep links resolve to the SPA. Routes today: `home`, `privacy`, `terms`.
- **Page content is data-driven** where possible — e.g. the `projects` array near the top of `App.tsx` drives the Projects section. Update that array to change showcased work.
- **UI components follow shadcn/ui conventions** under `src/components/ui/` (`button.tsx`, `card.tsx`): `class-variance-authority` (`cva`) for variants, and the `cn()` helper in `src/lib/utils.ts` (`clsx` + `tailwind-merge`) for className composition. Prefer this pattern for new UI primitives.
- **Import alias**: `@/` maps to `src/` — configured in three places that must stay in sync: `vite.config.ts`, `vitest.config.ts`, and `tsconfig.app.json`.
- **Design system** lives in `src/index.css` as CSS custom properties (`--accent-cyan`, `--accent-purple`, `--accent-pink`, `--bg-primary`, etc.) plus glow/particle/grid background effects. Components reference these via arbitrary-value Tailwind classes like `bg-[var(--accent-cyan)]`. Tailwind theme tokens are in `tailwind.config.js`.

## Dependency overrides

The TypeScript parser alone uses an exact minimatch 11.0.31 override to address GHSA-g3hv-75wg-m249 and GHSA-p9q2-3w37-w9wr. This crosses typescript-estree's declared major range. Remove it once the supported parent adopts patched minimatch. `npm run test:dependency-compat` verifies its actual CommonJS resolution, normal path matching, and the real parser project-service allowlist before the normal CI gates. Legacy minimatch 3 consumers are unchanged.

## Testing

- **Unit tests** (Vitest, jsdom, Testing Library): colocated as `*.test.tsx` next to components; global setup in `src/test/setup.ts`. `globals: true` so `describe/it/expect` need no import.
- **E2E tests** (Playwright): in `e2e/`. Config runs chromium/firefox/webkit locally and auto-starts `npm run dev`. The Chromium CI job uses Ubuntu 24.04 because the locked Playwright browser installer does not support Ubuntu 26.04.

## Deployment

- Firebase Hosting, project `kinetic-object-322814`, hosting target/site `voget-io` (see `.firebaserc` and `firebase.json`; static output from `dist/`).
- **CI/CD** (`.github/workflows/`): app changes pushed to `main` run `deploy.yml` (typecheck, lint, build, conditional Cloud Run gateway source deployment, then Hosting). Cloud Run source builds run only when `gateway/**` changes in the full pushed commit range; frontend/dependency-only changes still build and deploy Hosting. A manual deployment on reviewed main always redeploys both services. After a failed gateway deployment, use that manual deployment to retry it; a later frontend-only push deliberately leaves the gateway alone. Missing/invalid push history stops the job before authentication or deployment. Commits changing only `.github/**` and/or this `CLAUDE.md` do not deploy, avoiding unnecessary cloud builds. For deployment-workflow changes that require a live redeploy, use the deploy workflow's manual `workflow_dispatch` on main; its normal cloud costs still apply.
- PRs run `test.yml` (typecheck, lint, build, unit, gateway/load and E2E tests). Ordinary human PRs also retain their preview/cleanup and automatic AI-review behavior. Dependabot-authored PRs and sol's `security/sol-` branches skip previews, automatic paid AI review, persistent npm cache and Playwright report uploads; the test assertions and execution remain. Comment-triggered AI is unchanged.

## Conventions

- `react-refresh/only-export-components` is enforced by ESLint. A file that exports React components should not also export non-component values, or the lint fails — see `button.tsx`, where `buttonVariants` is exported with an inline `// eslint-disable-next-line` (the established escape hatch when a variants object must be shared).

## Security verification recovery

A successful Actions job does not prove that GitHub accepted its CodeQL results.
Check the stored analyses for the exact default-branch commit and both configured
categories (`/language:actions` and `/language:javascript-typescript`); an ingestion
error or processing timeout remains incomplete verification. Check Dependabot
separately against the current lockfile and GitHub dependency graph/SBOM. Never
manually dismiss an alert merely because its package appears patched.

When results appear stale, check https://www.githubstatus.com/ before changing
repository settings. During the December 2, 2026 incident, GitHub reported lost
push/PR triggering events that could require repeating the original action:
https://www.githubstatus.com/incidents/121bhnw0ptrb. This is a possible explanation
for delayed verification, not proof that every error has that cause.

If GitHub rejects a dynamic CodeQL rerun as non-retryable, stop repeated API
requests. Re-saving an unchanged default setup may return its historical setup
run; check the returned commit and creation time rather than treating HTTP202
as a fresh scan. Preserve scan coverage and existing alert history.

For an approved recovery change, this instructions-only file can carry a fresh
reviewed main push without triggering Hosting or Cloud Run: deploy.yml ignores
CLAUDE.md-only pushes. Review the actual changed paths before relying on that
filter, and verify new stored analyses and alert state afterward. A new event is
not a guarantee of successful ingestion or Dependabot reconciliation. Preserve
request/run IDs and sanitized diagnostics for GitHub Support if it still fails.
