# Personal instructions

## Reviewing code

When reviewing code, through `/code-review` or otherwise, also check each of these on top of the usual review:

- **One source of truth:** every preview (marker, highlight, enabled or disabled state, snap) comes from the same
  function and data as the action it previews, so what the user sees is what happens.
- **Late async replies:** for every async call or worker reply, list the inputs that can change before it returns (the
  document or model, the selected level, the view, what is actually drawn), and check each one is guarded.
- **State that outlives an edit:** state derived from the model, such as a camera, a selection or a cached position,
  stays valid after an edit, an undo or a collaborator's change.
- **Parity with existing features:** find the closest existing feature (for example an existing 3D viewer for rooms) and list
  every check it does that this one doesn't, with a reason to skip each.
- **Cost on hot paths:** what runs per pointer move, per gesture and per edit, and whether any of it repeats work that
  could be computed once and reused.
- **Input parity:** pointer, touch and keyboard are each handled, including a release that no move reported, such as
  over a control.
- **Framing:** the change solves the problem as the user would describe it; the meaning of every visible signal
  (colour, disabled state, snap, toast) is defined for edge objects (furniture, other levels, outdoor or too-small
  rooms) and states (loading, failed load, right after an edit, a collaborator editing); and an existing feature whose
  approach should have been reused or compared against is named.
- **Shortcomings:** list every case where the solution gives a different answer than the ideal one (a bounded search,
  a sampled grid, an approximation), and check each is fixed, tested or documented. Flag a test that locks a known
  mismatch in without saying so.
- **Side effects of the change:** for each new hold, guard, cache, retry or deferred step: what clears it, and what
  happens when that never happens; what happens during a burst of events (rapid edits, agent runs, held-down undo) and
  on failure; and whether it delays or blocks something else.
- **Worst-case cost:** for every loop or search whose cost grows with input size, state the bound and the input that
  hits it; flag unbounded work on a shared thread or worker, where it delays unrelated requests; and give a number,
  estimated or measured, when the bound is unclear.
- **Measures:** check what each size, distance or count is actually measured on, such as a "room" size taken from a
  joined or merged space, or a bounding box instead of the shape.
- **Identity:** every id or object compared across an edit or a reply is checked to survive it, such as room ids
  across a wall move, or a head replaced by a confirmed edit while its model stays the same.
- **Wiring tests:** new behaviour that is a one-line hookup between components still has a test that would fail if
  the line were removed.
- **Fixes of fixes:** when the diff answers review comments, re-check each answer for new side effects, especially
  stuck states and delays, since each answer adds new behaviour.

## Planning

- In a plan, add an "Edge cases" section answering the review checks above before any code is written.

## Before handing off

- Get a review that isn't anchored on my own reading: a fresh agent given only the diff, or the `enforcer` skill locally.
- Test a UI feature myself in the browser (Claude in Chrome) against the running app, including the edge cases above:
  edits while the feature is active, stale or failed loads, and each input method.
