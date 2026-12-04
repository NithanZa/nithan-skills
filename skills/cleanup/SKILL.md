---
name: cleanup
description: Checks every active planning-skill plan folder and moves finished plans to the archive folder in the plan root. Use when the user asks to clean up plans, archive finished plans, tidy the plan directory, or check which plans are done.
---

# Cleanup

Check each active plan folder in the plan root. Move every finished plan to `<plan root>/archived/<plan name>/`. Leave unfinished plans where they are.

## Hard rules

- Only move plan folders. Do not edit, check off, or delete phase files.
- Do not move a plan unless it is finished, or the user confirms it is.
- Do not overwrite anything in `archived/`.
- Ask the user only when you truly cannot tell whether a plan is finished. Do not ask about plans that are clearly done or clearly not done.

## Find the plan root

Look for the plan root in this order:

1. `docs/plan/`
2. `docs/plans/`
3. `plan/`
4. `plans/`
5. Another planning folder the repository already uses, such as `docs/planning/`.

If none exist, stop and say so. Do not create a plan root.

## List the active plans

An active plan is a folder directly inside the plan root that holds `phase{N}-[phasename].md` files. The `archived/` folder and everything in it is not active.

If there are no active plans, stop and say so.

## Decide whether each plan is finished

A plan is **finished** when every phase file in its folder has at least one acceptance criterion and every acceptance criterion is checked (`- [x]`).

A plan is **not finished** when any acceptance criterion is unchecked (`- [ ]`) and nothing suggests the work is done anyway.

A plan is **unclear** only in cases like these:

- Every box is checked, but the phase numbers have a gap, such as `phase1` and `phase3` with no `phase2`.
- A phase file has no acceptance criteria, or they have no checkboxes.
- Boxes are unchecked, but the code plainly already does what those criteria ask.

For an unclear plan, look at the repository to settle it if you can. If you still cannot tell, ask the user. Name the plan, say in one sentence why it is unclear, and ask whether to archive it. Ask about all unclear plans in one message.

## Archive

For each finished plan, and each unclear plan the user confirms:

1. Create `<plan root>/archived/` if it does not exist.
2. If `<plan root>/archived/<plan name>/` already exists, do not move the plan. Report the clash and ask the user what to do.
3. Move the whole plan folder to `<plan root>/archived/<plan name>/`. Use `git mv` when the folder is tracked by git; otherwise move it normally.

## Report

Keep the final message short. Do not paste phase files.

List:

- Plans archived, with their new paths
- Plans left active, each with one short reason, such as "phase2 has unchecked AC3"
- Plans waiting on the user's answer, if any
