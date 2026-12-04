---
name: follow-plan
description: Implements one planning-skill phase file in the current repository, then stops so a person can review. Use when the user asks to follow the plan, implement a phase, do the next phase, execute phase N, or work through a phase file in a plan folder.
---

# Follow-plan

Implement one phase of a plan, then stop so a person can review it. To keep going through the remaining phases, use `follow-plan-all`.

## Hard rules

- Do one phase per run. If the user names a phase, do only that one. Never start the next phase.
- Only read `phase{N}-[phasename].md` files in a plan folder. Do not invent another plan format.
- Never add notes or a status section to the phase file. Checked boxes are the only progress record.
- If a step disagrees with the existing code, stop and ask the user. Do not change the step to fit, and do not do it as written.

## Find the plan folder

Each plan lives in its own folder inside the plan root: `<plan root>/<plan name>/phase{N}-[phasename].md`.

Look for the plan root in this order:

1. `docs/plan/`
2. `docs/plans/`
3. `plan/`
4. `plans/`
5. Another planning folder the repository already uses, such as `docs/planning/`.

A plan folder is a folder directly inside the plan root that holds phase files. Ignore `archived/`, which holds finished plans. If there are no plan folders, stop and say so. Never create a plan root or plan folder.

Choose one plan folder:

1. If the user names a plan, use that folder. If none matches, list the plan folders and stop.
2. Otherwise, if only one plan folder has unchecked acceptance criteria, use it.
3. Otherwise, list the plan folders that have unchecked acceptance criteria and ask which plan. Do not pick one yourself.

If every plan is fully checked, stop and say so.

## Choose the phase

Only look at phase files in the chosen folder.

If the user names a phase by number, filename, or title, use that phase:

- If the name matches more than one file, list the matches and stop.
- If no file matches, list the phase files that exist and stop.
- If every acceptance criterion in it is already checked, say so and stop. Only redo it if the user asks.

If the user does not name a phase, use the lowest-numbered phase that still has unchecked acceptance criteria.

## Check the phase file

A phase file is usable when it has:

- A `# [Feature]` heading
- An `## Outcome` section
- A `## Step-by-step` section
- An `## Acceptance criteria` section whose items have IDs and checkboxes, such as `- [ ] AC1: ...`

Extra sections are fine. If a required section is missing or empty, or the criteria have no IDs or checkboxes, stop and say which part is unusable. Do not rewrite the file or make up criteria.

## Implement the phase

Work through the steps in order. If the code already does what a step asks, move on to the next step.

A step disagrees with the code when it points at the wrong module, goes against a pattern the repository already uses, or would replace something that already works with a different approach. Code that is missing because this phase is meant to add it is not a disagreement.

When a step disagrees, stop before changing anything for that step, and tell the user:

- The step number and what it says to do
- The file path and what the code does now
- The disagreement, in one or two sentences

Then ask whether to follow the step, follow the code, or revise the phase file. Wait for the answer.

## Run the tests

The phase is done only when every acceptance criterion is met and the project's tests pass.

Find the test command in the repository. Look in `package.json` scripts, `Makefile`, `pyproject.toml`, `Cargo.toml`, `go.mod`, `README.md`, and CI config, then run it.

If you cannot find a test command, do not mark the phase done. Say so and ask which command to use.

If tests fail because of this phase, fix them and run the tests again. If the failures come from outside this phase, or you cannot fix them, stop and leave the phase unchecked.

## Record progress

When the phase is done, change every `- [ ]` in its acceptance criteria to `- [x]` in one edit.

If you stop before the phase is done, leave the file exactly as it was. Do not check some of the boxes.

## Report

Keep the final message short. Do not paste the phase file, and do not name or start the next phase.

Include the phase file you used, one sentence on what changed, whether the criteria were checked, and the test command with its result. If you stopped early, say why, what you need from the user, and that the phase file is unchanged.
