---
name: sdd-step
description: Implement one plan step of the current change, then stage it and write a review packet.
argument-hint: "[S#]"
disable-model-invocation: true
model: sonnet
---
# Implement step $ARGUMENTS

Rules: ${CLAUDE_PROJECT_DIR}/docs/workflow.md. Packet template: ${CLAUDE_PROJECT_DIR}/.claude/skills/sdd-start/templates.md.

1. Read CLAUDE.md, the current change's spec.md, decisions.md, design.md and plan.md if present, and docs/progress.md. Find step $ARGUMENTS, or the next undone step if none is given.
2. Describe your approach in about 10 lines (target): files you'll change, callers you'll check, how you'll verify. Wait for my go.
3. Implement within the step's Do and Don't (hard rule). Small local choices: decide, and note them in the packet.
4. If anything requires leaving Do/Don't, touching a must-not-change item, or changing the spec, design or plan: stop and make no code change for it. Report it as a deviation and classify it (decision, finding, progress note). For a decision, draft the entry and the exact document edits, spec first, then design, then plan, each tagged with the D#. Apply them only after I approve; add rework steps if done steps are affected.
5. Run the step's Verify and the full existing check set (build, tsc, lint compared with the spec's baseline). Fill the result columns this step covers with a verdict plus a number. Light, last step: Verify includes validating every criterion, and the close (After filled, CLAUDE.md current change none, process questions) goes in the same commit. If the change delivered an R item, move it to Done in docs/roadmap.md as "R<n>: <title> → C<NN>" and ask me in one line whether the order still holds; skip if the file is missing (git-ignored, never staged).
6. Update docs/progress.md. Stage exactly the step's files, docs included, with git add <paths>; never git add -A.
7. Write the review packet to .claude/state/review-packet.md and show it.
8. Finish with the summary from templates.md (target ≤ 5 lines: done, result, what I do). Next: I run /sdd-review.
   If the step changed src/, prisma/ or tests/, add the line "Recap: /sdd-recap" (optional).
