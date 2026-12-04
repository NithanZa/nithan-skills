---
name: follow-plan-all
description: Implements every remaining planning-skill phase file in order, then stops. Use when the user asks to finish the plan, do every remaining phase, run the rest of the plan, or implement all phases.
---

# Follow-plan-all

Implement every unfinished phase of one plan, in number order. Stop when the plan is done or when a phase cannot be finished. Unlike `follow-plan`, which does one phase and stops, this skill moves on to the next phase by itself.

## Hard rules

- Finish one phase and check it off before you start the next. Never skip an unfinished phase to work on a later one.
- Only read `phase{N}-[phasename].md` files in a plan folder. Do not invent another plan format.
- Never add notes or a status section to a phase file. Checked boxes are the only progress record.
- If a step disagrees with the existing code, stop the run and ask the user. Do not change the step to fit, and do not do it as written.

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
2. If the user names a phase file, use the folder that holds it. If it matches files in several folders, list them and ask which plan.
3. Otherwise, if only one plan folder has unchecked acceptance criteria, use it.
4. Otherwise, list the plan folders that have unchecked acceptance criteria and ask which plan. Do not pick one yourself.

## Choose the phases

The run list is every phase file in the chosen folder that still has unchecked acceptance criteria, from the lowest number to the highest. If there are none, stop and say the plan is complete.

If the user names a phase but an earlier phase is unfinished, start at the earlier phase and say so.

## Check each phase file

A phase file is usable when it has:

- A `# [Feature]` heading
- An `## Outcome` section
- A `## Step-by-step` section
- An `## Acceptance criteria` section whose items have IDs and checkboxes, such as `- [ ] AC1: ...`

Extra sections are fine. If a required section is missing or empty, or the criteria have no IDs or checkboxes, stop the run at that file and say which part is unusable. Do not rewrite the file or make up criteria.

## Implement each phase

Work through the phase's steps in order. If the code already does what a step asks, move on to the next step.

A step disagrees with the code when it points at the wrong module, goes against a pattern the repository already uses, or would replace something that already works with a different approach. Code that is missing because this phase is meant to add it is not a disagreement.

When a step disagrees, stop before changing anything for that step, and tell the user:

- The phase file and step number
- What the step says to do
- The file path and what the code does now
- The disagreement, in one or two sentences

Then ask whether to follow the step, follow the code, or revise the phase file. Wait for the answer.

## Run the tests

A phase is done only when every acceptance criterion is met and the project's tests pass.

Find the test command once, at the start of the run. Look in `package.json` scripts, `Makefile`, `pyproject.toml`, `Cargo.toml`, `go.mod`, `README.md`, and CI config. Run it after each phase.

If you cannot find a test command, stop the run without marking the current phase done, and ask which command to use.

If tests fail because of this phase, fix them and run the tests again. If the failures come from outside this phase, or you cannot fix them, stop the run and leave this phase unchecked. Phases that already passed stay checked.

## Record progress

When a phase is done, change every `- [ ]` in its acceptance criteria to `- [x]` in one edit, then start the next phase.

If you stop partway through a phase, leave its file exactly as it was. Do not check some of the boxes.

## Report

Keep the final message short, and do not paste phase files.

Give one line for each phase finished in this run: the filename, that its criteria are checked, and that the tests passed. Then say whether the plan is complete. If the run stopped early, say why, what you need from the user, and that the current phase file is unchanged.
