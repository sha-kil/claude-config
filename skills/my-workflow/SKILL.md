---
name: my-workflow
description: My ticket workflow. Invoke it right before the FIRST code change of a session (the first Edit/Write to source or test files) — only once per session; if it already ran in this session, do not invoke it again. Covers gathering information, a plan file, a Linear ticket, implementation, then code-review, refactor-instruction and pre-commit-review.
---

# My workflow

Run these steps in order. Do not skip ahead; each step says when to stop for me.

## 1. Gather information

- Read the code the change touches, its callers, the tests and the scoped `AGENTS.md` files.
- Look for existing helpers, hooks, components and test utilities to reuse.
- Frame the problem before the solution: who uses it and with which inputs (pointer, touch, keyboard); which existing
  feature solves a similar problem (for example an existing 3D viewer for rooms, or an editor that already places objects) and how; and the
  alternative designs, with why I'd pick one. Bring the alternatives into the UX questions.
- Define what every visible signal (colour, disabled state, snap, toast) means in every state: edge objects
  (furniture, other levels, outdoor or too-small rooms), loading and failed loads, right after an edit, and while a
  collaborator edits.
- If the subsystem is unfamiliar to me, explain how it works first, then ask the design and UX questions you need answered
  (AskUserQuestion). Do not guess at UX.
- Stop when you can describe every change you will make.

## 2. Write the plan

- Write `~/projects/<project>/<short-slug>-plan.md`: goal, decisions I made (with my answers), files to change, numbered
  steps, edge cases (answering the review checks in `~/.claude/CLAUDE.md`), tests, open questions. Also these sections:
  - **Shortcomings:** every case where the solution's answer differs from the ideal one (a bounded search, a sampled
    grid, an approximation), each marked fix, document in the PR description, or ticket.
  - **Side effects:** what the change does to features nearby: shared viewers, workers and caches, other tabs, undo,
    collaborators, and other products that use the shared packages.
  - **Performance budget:** for each piece of work, by when it runs (per pointer move, per gesture, per edit, per load):
    where it runs (main thread, shared worker, server), its worst-case size with the input that triggers it, and a
    number, estimated or measured. Measure when the cost grows with the size of a room, a list or a building.
  - **Stuck and runaway states:** for every hold, guard, retry or cache, what clears it, and what happens when that
    never happens, during a burst of events, and on failure.
  - **Identity assumptions:** the ids or objects relied on to stay the same across an edit (room ids, model or head
    objects), each checked in the code.
- Show me the plan and wait for my OK before going on.

## 3. Create the Linear ticket

- Draft the title and a short human-readable description (goal + scope; agent detail in a collapsible "Agent notes"
  section). My team, assigned to me. Check `list_issues` for a duplicate first.
- Show me the draft; create it only after I approve. Then add the ticket id and link to the plan file and rename it to
  `~/projects/<project>/<TICKET>-<short-slug>-plan.md`.
- Create the branch from the main branch: `feature/<ticket-lowercase>-<short-slug>`. Never stack on an unmerged branch unless I
  say so.

## 4. Implement

- Follow the plan step by step; keep changes minimal and reuse instead of copying.
- Update the plan file as steps finish or change.
- After each fix, including fixes for review comments, write down in a few lines what new behaviour it causes, and run
  the "Side effects" and "Stuck and runaway states" checks on the fix itself before handing it back.
- Do not commit. Run the targeted tests and the typecheck once, at the end.

## 5. Code review

- Invoke the `code-review` skill on the working-tree diff.
- Show me the findings, fix the ones I agree with.
- Measure the worst cases the plan's performance budget names, not just test them, and put the numbers in the PR
  description.
- Put every accepted shortcoming in the PR description's "Decisions and known limitations", so reviewers see it was a
  choice.

## 6. Refactor

- Invoke the `refactor-instruction` skill and apply it to the diff.
- Re-run the affected tests afterwards.

## 7. Pre-commit review

- `pre-commit-review` can only be started by me: ask me to type `/pre-commit-review`, then follow it.
