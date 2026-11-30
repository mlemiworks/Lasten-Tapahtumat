# C11: sdd-recap, a learner's explanation of a change
Tier: Light · Status: done, A11 waits for you · Decisions: none

## Context
I want to understand the code Claude writes, as a business IT student. A new optional skill, /sdd-recap, explains a diff in plain words:
what, where, why, how, terms with analogies, and self-check questions. A private glossary grows with each recap. sdd-step points to it when
code changed. References: docs/workflow.md v4, D5 (the learning log stays outside the repo), D12, D16.

## Current behavior
No skill explains a change. Step summaries are 5 lines for approval, not for learning. No docs/learning/ folder.

## Scope
In: .claude/skills/sdd-recap/SKILL.md (new); `/docs/learning/` in .gitignore; sdd-step step 8 (one conditional "Recap: /sdd-recap" line);
CLAUDE.md procedures list; workflow.md (phases table row and Models line, /sdd-recap optional after /sdd-step); progress.md.
Out: hooks, settings.json, review-gate (not needed); other skills' logic (your scope); closed change folders C01–C10 (history);
F39 (hard-rules list): not named in the scope, so it stays a finding.
Assumptions (defaults):
- Frontmatter: name, description, argument-hint "[commit | C<NN> | F<n>]", disable-model-invocation: true, context: fork, agent: general-purpose
  (it must write to docs/learning/), model: sonnet. allowed-tools: Read Grep Glob Write Edit Bash(git diff *) Bash(git log *) Bash(git show *).
  "Read-only on code" is an instruction: write only under docs/learning/. allowed-tools pre-approves tools, it doesn't restrict them.
- Argument → diff and id: none → `git diff --cached`, id = the review packet's id if present, else `staged-<YYYY-MM-DD>`; a hash → `git show`, id = short hash;
  C<NN> → every commit whose subject has `(C<NN>-`, id C<NN>; F<n> → commits with `(F<n>)`, id F<n>. Empty diff or no match → say so and stop.
- Why comes from the change's spec criteria (A#) or the finding text; Where uses docs/codebase-map.md for each file's role in the app.
- Glossary: one `## Term` heading per entry (plain explanation, analogy, tag [Next.js] [React] [Prisma] [TypeScript] or [general]).
  A recap links to an existing entry (`../glossary.md#term`) and explains it fully only if it is new; the file is created if missing.
- The recap is written to docs/learning/recaps/<id>.md (overwritten on rerun) and shown in full, then the 3-line skill summary.
- No workflow version raise (an optional skill, not a process edit).

## Must not change
docs/must-not-change.md (/api/reset, GitHub secrets, 6-hour schedule). Every CLAUDE.md Working rules bullet (15). review-gate.mjs, settings.json,
the other skills except sdd-step's added line, existing decisions, F/Q/R numbers, C01–C10 folders, existing .gitignore lines.

## Risks
1. A recap edits code or docs outside docs/learning/ → instruction in the skill, A11 checks git status after a run.
2. Recaps go public by accident → .gitignore line, A5.
3. Jargon slips through and the recap doesn't teach → audience rules in the skill, A11 read by you.
4. sdd-step's logic changes by accident → A6 (one line added, none removed).

## Acceptance
- A1: SKILL.md exists with the frontmatter above · how: read · before: fail: no file (0 of 1) · after: pass: 1 of 1
- A2: the skill handles 4 argument forms and stops on an empty diff or no match · how: read, 4 of 4 + stop rule · before: fail: 0 of 4 · after: pass: 4 of 4 + stop rule
- A3: the skill names the 6 sections in order (What 2–4 lines, Where, Why, How it works, Terms and patterns, Check yourself 2–3 questions) and the audience rules · how: grep, 6 of 6 · before: fail: 0 of 6 · after: pass: 6 of 6
- A4: the skill sets the glossary rule (link if present, else explain and add; create if missing) and the save path docs/learning/recaps/<id>.md · how: read · before: fail: 0 matches · after: pass: rule + path present
- A5: `git check-ignore docs/learning/glossary.md` names it; 1 line added to .gitignore, 0 removed · how: git check-ignore, git diff · before: fail: check-ignore exit 1 (not ignored) · after: pass: check-ignore exit 0, +1 -0
- A6: sdd-step step 8 adds the Recap line only when the step changed src/, prisma/ or tests/; 0 other lines changed · how: git diff · before: fail: 0 "sdd-recap" matches in sdd-step · after: pass: 1 match, +1 -0
- A7: CLAUDE.md procedures and workflow.md (phases row, Models) name /sdd-recap as optional, after /sdd-step · how: grep · before: fail: 0 matches in CLAUDE.md, 0 in workflow.md · after: pass: CLAUDE.md 2, workflow.md 2
- A8: CLAUDE.md Working rules: 15 bullets, none removed · how: diff vs HEAD · before: pass: 15 bullets · after: pass: 15 bullets
- A9: changed files only in the In list plus docs/changes/11-sdd-recap/; no docs/learning/, hooks, settings.json, other skills, C01–C10 · how: git diff --name-only portfolio · before: pass: 0 files · after: pass: 5 files + new skill + change folder
- A10: build 0, tsc 0, lint 8 (5 errors, 3 warnings) · how: npm run build, npx tsc --noEmit, npm run lint · before: pass: build 0, tsc 0, lint 8 (5 errors, 3 warnings) · after: pass: build 0, tsc 0, lint 8 (5 errors, 3 warnings)
- A11 (manual, you): `/sdd-recap 79eeb29` (C07-S3, form change) writes recaps/79eeb29.md with 6 sections and creates glossary.md;
  a second run on b1f31ea links terms already in the glossary instead of re-explaining them; git status shows no change outside docs/learning/ after both · how: run + read · before: n/a (skill missing) · after: —

## Plan
S1: recap skill, sdd-step line, docs (validate and close in this commit)
Do:     the In list; validate A1–A11; close (After filled, CLAUDE.md current change none, process questions).
Don't:  hooks, settings.json, review-gate, other skills (sdd-step: only the one line), C01–C10 folders, existing decisions, findings.md content, existing .gitignore lines.
Verify: A1–A11 (A11 by you, after staging).
Commit: chore(C11-S1): sdd-recap skill for learner explanations

## Rollback
Skills and docs only, no migration: git revert the S1 commit; delete docs/learning/ locally if wanted.

## Why
A forked Sonnet recap explains from the repository alone, like the reviewer, so it can't lean on the implementing conversation, and it costs less.
Rejected: longer sdd-step summaries, because they would mix approval and teaching and make every step longer.
A git-ignored glossary keeps learning notes private (D5) and avoids explaining the same term twice.
