---
name: critical-path
description: Maps the dependencies between a plan's phase files and finds its critical path and which phases can run at the same time. Use when the user asks for critical path analysis, phase dependencies, which phases can run in parallel, or the order to work a plan in.
---

# Critical-path

Read the phase files in one plan folder. Work out which phases depend on which. Find the critical path and the phases that can run at the same time. Write the result to `critical-path.md` in the plan folder.

## Hard rules

- Analyze one plan folder per run.
- Do not edit phase files. Do not renumber, merge, or split phases.
- Infer dependencies from the phase files and the repository. Do not guess when the repository can answer.
- Every dependency you record must have a one-line reason.

## Find the plan folder

Each plan lives in its own folder inside the plan root: `<plan root>/<plan name>/phase{N}-[phasename].md`.

Look for the plan root in this order:

1. `docs/plan/`
2. `docs/plans/`
3. `plan/`
4. `plans/`
5. Another planning folder the repository already uses, such as `docs/planning/`.

A plan folder is a folder directly inside the plan root that holds `phase{N}-[phasename].md` files. Ignore `archived/`.

Choose the plan folder:

1. If the user names a plan, use that folder. If no folder matches, list the plan folders and stop.
2. Otherwise, use the plan the user has been working on in this session, such as one just written by the planning skill or one being followed.
3. Otherwise, if exactly one active plan folder exists, use it.
4. Otherwise, list the active plan folders and ask which plan. Do not pick one.

If the folder has no phase files, stop and say so.

## Read the phases

For each phase file, note:

- What it produces: files, modules, APIs, schema, config, or behavior that exist after the phase
- What it needs: anything from that list it reads, calls, extends, or tests
- The files it will likely create or change
- Whether every acceptance criterion is already checked

Check the repository for anything a phase needs. If it already exists, the phase does not depend on whichever phase was meant to produce it.

## Map the dependencies

Phase B depends on phase A when either is true:

- **Needs output:** B needs something that A produces and the repository does not already have.
- **Same files:** A and B both change the same file or the same small, tightly linked set of files, so working them at the same time would cause conflicts. Order them by phase number.

Phase numbers alone are not a dependency. The planning skill numbers phases in a valid order, but two phases may not actually need each other.

Keep only direct dependencies. If C depends on B and B depends on A, do not also record C depends on A unless C needs something from A directly.

If the dependencies form a cycle, stop. Report the phases in the cycle and the reason for each link. Do not write the file.

## Estimate effort

Give each unfinished phase an effort score from 1 to 5, based on the number of steps, the files involved, and how hard the work looks. A phase with every acceptance criterion checked scores 0. Dependencies on finished phases are already met.

## Find the critical path and parallel batches

The **critical path** is the chain of dependent phases with the highest total effort. It sets the shortest possible time to finish the plan.

**Parallel batches** group the unfinished phases by when they can start:

- Batch 1 holds every unfinished phase whose dependencies are all finished.
- Each later batch holds the phases whose dependencies are all in earlier batches or finished.

For each phase off the critical path, note its **slack**: how much total effort it can be delayed without delaying the plan.

## Write `critical-path.md`

Write the file in the plan folder. If one already exists, replace it.

Use this structure:

~~~md
# [Feature]: critical path

## Dependencies

| Phase | Depends on | Reason | Effort |
| --- | --- | --- | --- |
| phase1-data-model | none | | 2 |
| phase2-backend-api | phase1-data-model | Uses the `Order` table that phase 1 adds | 3 |

## Graph

```mermaid
graph LR
  phase1-data-model --> phase2-backend-api
```

## Critical path

phase1-data-model → phase2-backend-api → phase4-testing-polish (total effort 8)

## Parallel batches

1. phase1-data-model
2. phase2-backend-api, phase3-settings-ui
3. phase4-testing-polish

## Slack

- phase3-settings-ui: 1
~~~

Rules:

- Use the same feature name as the phase files' `# [Feature]` heading.
- List finished phases in the table with effort 0 and mark them `(done)`. Leave them out of the batches.
- Use phase filenames without `.md` everywhere.

## Report

Keep the final message short. Do not paste the file.

Include:

- The path to `critical-path.md`
- The critical path in one line
- The number of parallel batches and the largest batch
- Any dependency you were unsure about, with one sentence on why
