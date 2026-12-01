# C12: Package updates and security check
Tier: Light · Status: complete (A10 waits for me) · Decisions: D19

## Context
R1 (F13, F12). `npm audit` shows 30 advisories (3 critical, 13 high, 12 moderate, 2 low). The critical ones are in next 16.3.8 (9 advisories) and next-auth 4.24.14. Every advisory has a fix inside the current major versions. Dependabot (F12) will catch future ones.

## Current behavior
next and react are pinned exactly (16.3.8, 19.2.8); the rest use `^` ranges. `npm outdated` lists 24 packages behind. No `.github/dependabot.yml`.

## Scope
In: next, eslint-config-next 16.4.6; react, react-dom 19.3.1, @types/react and @types/react-dom to latest 19.x; `npm update` within ranges; plain `npm audit fix`; `overrides` entry `effect` 3.22.5, exact (D19); `.github/dependabot.yml`; vendor advisory pages (Next.js, React, Auth.js) checked, results in Notes; F12 and F13 resolved or updated.
Out (one reason each): eslint 10, typescript 7, prisma 8 (still an RC), @types/node 26: majors with no advisory against the current versions, one finding line each. @playwright/test 1.65: exact-pinned, no advisory, one finding line. Also out: `npm audit fix --force`, app code, schema, `reset.yml`.
Assumptions: React 19.3.1 over 19.2.9; Dependabot targets `portfolio`, weekly, minor and patch grouped, npm and github-actions.

## Must not change
docs/must-not-change.md (`/api/reset`, the `APP_URL` and `RESET_TOKEN` secrets, the 6-hour schedule). `reset.yml` has no diff. App behavior is unchanged.

## Risks
- A minor bump of next or react breaks the build or a page → A5–A7, A10.
- A transitive fix is blocked by a range → remaining advisories listed in Notes with the reason (A1).
- The `effect` override breaks the Prisma CLI → A5, A7 plus the `prisma generate` check (D19).
- The e2e suite wipes the dev database → expected; I stop my dev server first.

## Acceptance
- A1: `npm audit` shows 0 critical and 0 high; every remaining moderate or low advisory is explained in Notes · how: `npm audit` · before: fail: 30 (3 critical, 13 high) · after: pass: 0 vulnerabilities (0 critical, 0 high; was 30), D19
- A2: package.json pins next and eslint-config-next to 16.4.6 and react and react-dom to 19.3.1, exact, and `overrides.effect` is 3.22.5, exact (D19) · how: grep · before: fail: 16.3.8 / 19.2.8 · after: pass: next and eslint-config-next 16.4.6, react and react-dom 19.3.1, overrides.effect 3.22.5, all exact
- A3: `npm outdated` lists only the out-of-scope packages named in Scope · how: `npm outdated` · before: fail: 24 rows · after: pass: 5 rows (@playwright/test, @types/node, eslint, prisma, typescript), all out of scope
- A4: eslint 9, typescript 5, prisma 7 and @types/node 20 are still on their current majors · how: `npm ls` · before: pass: 4 of 4 · after: pass: 4 of 4 (eslint 9.39.5, typescript 5.9.3, prisma 7.10.1, @types/node 20.19.43)
- A5: `npm run build` and `npx tsc --noEmit` exit 0 · how: run both · before: pass: build 0, tsc 0 · after: pass: build 0, tsc 0
- A6: `npm run lint` shows the 8 baseline problems (5 errors, 3 warnings), same entries · how: run · before: pass: lint 8 (5 errors, 3 warnings) · after: pass: lint 8 (5 errors, 3 warnings)
- A7: `npm run test:e2e` passes 39 + 3, exit 0 · how: run (wipes the dev database) · before: pass: 39 + 3, exit 0 · after: pass: 39 + 3, exit 0
- A8: `.github/dependabot.yml` exists with weekly npm and github-actions updates on `portfolio`, and `reset.yml` has no diff · how: file check, `git diff` · before: fail: no file · after: pass: dependabot.yml present (npm and github-actions, weekly, portfolio), reset.yml no diff
- A9: the Next.js, React and Auth.js advisory pages show no open advisory for the new versions · how: manual read, results in Notes · before: – · after: pass: 10 advisories read, none affects the new versions (see Notes)
- A10: When I use the live app on Render, the home page, an event page, login and event creation shall work · how: manual, mine, after deploy · before: n/a · after: waits for me (after deploy)
- A11: the diff holds only `package.json`, `package-lock.json`, `.github/dependabot.yml` and docs · how: `git diff --stat` · before: n/a · after: pass: package.json, package-lock.json, .github/dependabot.yml, CLAUDE.md (current change line) and docs only

## Plan
S1: Upgrade and Dependabot
Do: install the pinned versions, `npm update`, `npm audit fix`, add an `overrides` entry for `effect` 3.22.5 and `npm install`, then check `npx prisma generate` and `npx prisma migrate status` still run (D19); add `dependabot.yml`; file findings for the excluded packages; update F12 and F13; fill After; update progress.md and move R1 to Done.
Don't: `--force`, app code, schema, tests, `reset.yml`.
Verify: A1–A9, A11 and the full existing checks (build, tsc, lint, e2e).
Commit: chore(C12-S1): update packages and add Dependabot

## Rollback
Revert the commit (`package.json`, lockfile). No migration.

## Why
Light tier: all fixes stay within current majors, so no design is needed. Excluding majors keeps the change small, and none has an advisory against our version. The alternative of one big upgrade including majors would be Standard and harder to roll back.

## Notes
- A1: the 3 high advisories left by plain `npm audit fix` were one chain (prisma 7.10.1 → @prisma/config 7.10.1 → effect 3.20.0, GHSA-7589-6fvf-x4pw). Fixed by the `effect` 3.22.5 override (D19); `npx prisma generate` and `migrate status` still work. No moderate or low advisory remains. Remove the override later: F40.
- A9 (read 2026-12-01, vendor GitHub advisory pages, newest advisories of each): Next.js GHSA-2464-fhr4-w9xw (patched 16.4.1), GHSA-pc58-hwjq-p385, GHSA-rhh4-g77r-r9qj, GHSA-vvgp-ww4w-46vf (all up to 16.4.4, patched 16.4.5): not affecting 16.4.6. React GHSA-xqc2-xf4c-x3h3, GHSA-h3gv-c5rc-p453 (patched 19.3.1), GHSA-wx67-qw84-cm4g (patched 19.2.8; react-server-dom-* packages we don't use): not affecting 19.3.1. Auth.js GHSA-7rqj-j65f-68wh, GHSA-x445-f3h2-j279, GHSA-xmf8-cvqr-rfgj (all patched 4.24.15): not affecting 4.24.15. Older advisories not read; the list pages show only the newest. Where an advisory's text and its version table disagreed, the table was used.
- Out of scope, one finding each: eslint 10 (F41), typescript 7 (F42), prisma 8 rc (F43), @types/node 26 (F44), @playwright/test 1.65 (F45).
