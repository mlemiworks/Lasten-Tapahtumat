# Decisions (project-wide)

Project-wide decisions only. Decisions for a single change live in that change's folder: `docs/changes/<name>/decisions.md` (Change 01: `docs/changes/security-patch/decisions.md`). IDs are one sequence across all decisions.md files: check them all for the next free number (D10).

D1: Use a separate Supabase project for development. .env = development, .env.production.local = production (used only through dev:prod).
Why: the production database powers the public demo. Experiments, migrations and test data must not touch it.
Trade-off: a second database that has to be kept in sync by running migrations on both.

D5: Working documents live in docs/ inside the repo, committed. The learning log stays outside the repo.
Why: the change protocol commits docs with code, and visible specs and decisions show the process to recruiters.
Trade-off: the planning documents are public, so they must never contain secrets or private notes.
Affects: CLAUDE.md (working documents section), all future changes.
→ Decision log location refined by D10.

D10: Split the decision log. Project-wide decisions stay in docs/decisions.md; decisions for one change live in docs/changes/<name>/decisions.md. IDs stay one sequence across all files and are never renumbered.
Refines: D5 (where working documents live).
Why: most decisions so far (D2–D4, D6–D9) only concern Change 01. Keeping them next to the change's spec makes each change self-contained and keeps the project-wide log short.
Trade-off: finding the next free ID means checking every decisions.md, and references across files need the file location.
Affects: CLAUDE.md (working documents, change protocol), docs/decisions.md, docs/changes/security-patch/ (new decisions.md; spec.md references), findings.md, progress.md. D2–D4 and D6–D9 moved to docs/changes/security-patch/decisions.md unchanged.

D11: Adopt project guide v2 naming conventions.
Refines: D5, D10.
Why: v1 names conflicted (docs/spec.md vs change spec.md; CLAUDE.md said <NN-name>, the folder was security-patch). Specs need stable IDs to cite findings and questions.
Trade-off: D2–D10 and the C01 spec keep old paths: docs/changes/security-patch/ = docs/changes/01-security-patch/; docs/spec.md = docs/must-not-change.md.
Affects: docs/ layout, CLAUDE.md, progress.md, findings.md (F#), open-questions.md (Q#).

D12: Run the SDD workflow fully in Claude Code; retire the chat role.
     Supersedes: project guide v2 sections 2, 6, 8, 10 (chat drafts, reviews, handoffs).
     Why: copying between chat and terminal was the main friction (C01, C02 process notes); skills load procedures on demand and a hook enforces the review gate.
     Trade-off: no separate Opus planner; review independence rests on a forked subagent; the gate covers Claude's git commit only, not merges or my own commits.
     Affects: CLAUDE.md, .claude/, docs/workflow.md, all future changes; sessions start in eventsforkids/.

D13: /sdd-review approves when no failed check is blocking; minor issues become notes.
     Supersedes: sdd-review "approve only if every check passes" (C03 draft).
     Why: three C03 rejections were for a glued line, a stale stat and a miscount; full re-review rounds cost more than they caught.
     Trade-off: minor errors can land in a commit; they are fixed in the next commit or logged in progress.md.
     Affects: .claude/skills/sdd-review/SKILL.md; every future review.

D16: Adopt workflow v4: a Quick tier, sizes and counts as targets, leaner docs.
     Supersedes: workflow v3.1 hard size and criteria limits; guide v2 "at most = hard limit".
     Why: the process cost the same for a one-line fix as for a docs change, and v3 limits produced trimming work with no value. C01-C02 followed guide v2, C03-C08 v3.x; v4 applies from C09.
     Trade-off: targets can be overrun without a trigger; the hard-rule list and the 1.5x summary rule are the only brake.
     Affects: docs/workflow.md, templates.md, all skills (model frontmatter, no step 0, summaries, sdd-quick), CLAUDE.md, progress.md, findings.md, open-questions.md (S2).

D17: Add docs/roadmap.md, an ordered queue of planned features with ID prefix R. The file is git-ignored.
     Refines: D5 (working documents are committed); roadmap.md is the exception, like process-notes.md.
     Why: findings.md is an unordered backlog of issues; planned work needs an order the skills can read ("next" = top open item).
     Trade-off: no history and no copy on a fresh clone; skills skip the roadmap when the file is missing.
     Affects: docs/roadmap.md, .gitignore, workflow.md (Naming, phases), CLAUDE.md, sdd-start, sdd-close, sdd-quick, sdd-step, templates.md.

D18: Narrow C10 criterion A6 to .claude/skills (was: skills and CLAUDE.md).
     Refines: C10 spec A6 (acceptance criterion changed after close).
     Why: the check was always a grep in .claude/skills, so it never covered CLAUDE.md. CLAUDE.md:13 keeps the C01 folder name on purpose, as an example of the per-change decisions.md.
     Trade-off: A6 now promises less than its first wording. A change-folder reference in CLAUDE.md is not caught by this criterion.
     Affects: docs/changes/10-roadmap/spec.md (A6, tagged D18).
