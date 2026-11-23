# C10: roadmap
Tier: Light · Status: complete · Decisions: D17 (docs/decisions.md)

## Context
No place holds planned features in order; findings.md is a backlog of issues, not a queue. docs/roadmap.md adds an ordered queue
(ID prefix R, project-wide, never reused); the top open item is next. It is git-ignored (private, like process-notes.md), so it is never committed.
sdd-start, sdd-close, sdd-quick and sdd-step learn to use it. References: docs/workflow.md v4, D5, D16, C09.

## Current behavior
No roadmap.md and no R prefix. sdd-start accepts an F# or free text. sdd-close, sdd-quick and sdd-step never touch a roadmap.

## Scope
In: docs/roadmap.md, created locally (a 2-line format note, empty "## Open" and "## Done"); `/docs/roadmap.md` in .gitignore, same pattern as process-notes.md;
workflow.md (Naming, phases row); CLAUDE.md (ID prefixes, Working documents, "roadmap.md = planned work, in order" beside the decisions/findings/open-questions lines);
templates.md (Context cites R#); sdd-start (R<n>, "next"); sdd-close, sdd-quick, sdd-step (move the R item to Done, one-line order question); D17; progress.md.
Out: hooks, settings.json (not needed); closed change folders C01–C09 (history); existing decisions and F/Q numbers; sdd-review.
Assumptions (intake defaults, approved):
- Q1: sdd-step's last Light step does the Done move and the order question, since Light changes close there (workflow.md:26).
- Q2: a Quick delivery writes "→ F<n>" (or "→ Q-<slug>") in Done; sdd-quick takes R<n> and uses the item's F# as the review id, else Q-<slug>.
  sdd-start points a Quick-sized R item to /sdd-quick.
- Q3: only I add, reorder or remove Open items; Claude edits roadmap.md on request or when a close moves an item to Done.
- A referenced finding stays open in findings.md until a change resolves it. The spec cites both R# and F# when both apply.
- Git-ignored (my request, in scope): roadmap.md never appears in a diff, review packet or commit. If the file is missing (fresh clone), sdd-start says so and
  continues with F# or free text; "next" or R<n> then stop; sdd-close, sdd-quick and sdd-step skip the move. D17 records the exception to D5 (planning docs are committed).

## Must not change
docs/must-not-change.md (/api/reset, GitHub secrets, 6-hour schedule). Every CLAUDE.md Working rules bullet (15). review-gate.mjs and settings.json.
Existing decisions, F/Q numbers, C01–C09 folders, existing .gitignore lines.

## Risks
1. A Working rule is lost while editing CLAUDE.md → A7.
2. R and F items drift apart (item done, finding still open) → A4 (close and quick update both) and the assumption above.
3. Edits outside the allowed files → A8.
4. Ignored file is lost on a fresh clone or disk failure, and the order lives nowhere else → accepted (my choice); skills handle a missing file (A4).

## Acceptance
- A1: docs/roadmap.md exists locally with "## Open", "## Done", the format note and 0 items, and `git check-ignore docs/roadmap.md` names it · how: read, grep "^R[0-9]" 0, git check-ignore · before: fail: no file, not ignored · after: pass: file exists, check-ignore names it, 2 headings, 0 items
- A2: workflow.md Naming lists R (roadmap item, project-wide, never reused); the phases row for /sdd-start names R# and next · how: grep · before: fail: 0 matches · after: pass: Naming lists R (workflow.md:61), phases row names R# and next (workflow.md:19); Quick line takes R<n>
- A3: CLAUDE.md lists roadmap.md under Working documents (noting it is git-ignored), R under ID prefixes and "roadmap.md = planned work, in order" beside the three definitions · how: grep · before: fail: 0 (the 1 "roadmap" match is the "10-roadmap" current-change line) · after: pass: Working documents entry (CLAUDE.md:19, git-ignored noted), R in ID prefixes (:23), definition line (:30)
- A4: sdd-start accepts R<n> and "next" (empty list or missing file → stop), reads the item; templates.md Context cites the R#; sdd-close, sdd-quick and sdd-step move a delivered R# to Done (→ C<NN>, Quick → F<n> or Q-<slug>), ask the one-line order question and skip when the file is missing · how: read + grep, 4 of 4 skills · before: fail: 0 of 4 skills, 0 in templates.md · after: pass: 4 of 4 skills (sdd-start 1, sdd-close 1, sdd-quick 2, sdd-step 1) and templates.md 1; each handles a missing file
- A5: docs/decisions.md gains D17 only (roadmap.md, R prefix, git-ignored exception to D5); D1–D16 unchanged · how: git diff, additions only · before: fail: no D17 (0 in 4 decisions.md files) · after: pass: D17 added (5 lines), 0 lines removed
- A6 (D18): skills name no change folder (docs/changes/[0-9]) · how: grep in .claude/skills: 0 · before: pass: 0 matches · after: pass: 0 matches in .claude/skills (CLAUDE.md:13 keeps its old C01 reference as an example, outside this criterion)
- A7: CLAUDE.md Working rules: 15 bullets before, none removed · how: diff vs HEAD · before: pass: 15 bullets · after: pass: 15 bullets, none removed (only the ID prefixes line, not a rule, was reworded)
- A8: changed files only in .gitignore (one added line), workflow.md, decisions.md, progress.md, CLAUDE.md, .claude/skills/, docs/changes/10-roadmap/; no roadmap.md in the diff; no hooks, settings.json, C01–C09 · how: git diff --name-only portfolio · before: pass: 1 file (CLAUDE.md, current-change line, allowed) · after: pass: 10 files, all in the allowed set (.gitignore, CLAUDE.md, decisions.md, progress.md, workflow.md, 5 under .claude/skills/) plus the new spec folder; no roadmap.md, hooks, settings.json or C01–C09
- A9: build 0, tsc 0, lint 8 (5 errors, 3 warnings) · how: npm run build, npx tsc --noEmit, npm run lint · before: pass: build 0, tsc 0, lint 8 (5 errors, 3 warnings) · after: pass: build 0, tsc 0, lint 8 (5 errors, 3 warnings)

## Plan
S1: roadmap, naming and skills (validate and close in this commit)
Do:     the In list above; validate A1–A9; close (After filled, CLAUDE.md current change none, process questions).
Don't:  hooks, settings.json, C01–C09 folders, existing decisions, sdd-review, findings.md content, existing .gitignore lines.
Verify: A1–A9.
Commit: chore(C10-S1): roadmap.md (git-ignored), R prefix and skill support

## Rollback
Docs and skills only, no migration: git revert the S1 commit; delete the local docs/roadmap.md if wanted.

## Why
A separate roadmap keeps issues (findings.md) apart from planned work. Rejected: roadmap items inside findings.md, because findings have no order.
Git-ignored because the queue is my private priority list; the cost is no history and no copy on a fresh clone.
