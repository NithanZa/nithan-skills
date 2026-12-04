---
name: planning
description: Writes a feature plan as numbered phase files in its own folder under the project's plan root, based on how the repository is already built. Use when the user asks to plan a feature, break work into phases or steps, write a roadmap, or work out how to build something in the repo.
---

# Planning

Plan a feature as a series of phases. Each phase is one markdown file with an outcome, ordered steps, and acceptance criteria that can be checked off. The files go in their own folder so that `follow-plan`, `follow-plan-all`, `critical-path`, and `cleanup` can find them.

Do not use this skill for very small tasks, or for brainstorming that does not involve the repository.

## Choose the plan folder

Every plan gets its own folder inside the plan root:

`<plan root>/<plan name>/phase{N}-[phasename].md`

### Find the plan root

Look for an existing plan root in this order. Paths are relative to the repository root.

1. `docs/plan/`
2. `docs/plans/`
3. `plan/`
4. `plans/`
5. Another planning folder the repository already uses, such as `docs/planning/`.

Use the first one that exists. If several exist, use the one that is used most. If none exist, create `docs/plans/`.

### Choose the plan name

The plan name is a short kebab-case folder name, such as `user-auth`.

- If the user gave a plan name, use it.
- If the repository seems new, use `initial-plan`. A repository seems new when it has no plan folders yet and little or no application code, such as only scaffolding, a README, or a few commits.
- Otherwise, ask the user for a name. Suggest one based on the feature, and wait for the answer before writing files.

If a folder with that name already exists in the plan root or in its `archived/` folder, tell the user and ask whether to add to it or pick another name. Never overwrite existing phase files.

## Learn how the repository works

Answer questions from the repository when you can, rather than asking the user.

Before writing phases, read enough of the repository to see how the feature fits in:

- `README.md` and other relevant docs
- The folder structure, stack, and frameworks
- The components, routes, services, APIs, and database models the feature touches
- Similar features that already exist, and utilities you can reuse
- Relevant dependencies, tests, and configuration

From the request, work out the feature name, what it should do, any constraints, and what "done" looks like.

Build on what is already there. Use the existing libraries, components, and patterns instead of bringing in new ones, and name real file paths and modules in the steps. Do not guess about code you can read.

## Split the feature into phases

Each phase should produce one clear result that can be checked. Order the phases so each one only needs earlier phases. Keep each phase focused, and avoid splitting the work into more phases than it needs. After the last phase, the feature should be complete and working.

Cover what the feature actually needs, such as input validation, auth, database migrations, error and empty states, tests, performance, accessibility, configuration, and docs. Leave out anything that does not apply.

## Write the phase files

Name each file `phase{N}-[phasename].md`. `{N}` is the phase number, starting at 1 in each plan folder. `[phasename]` is a short kebab-case description, for example:

- `phase1-data-model.md`
- `phase2-backend-api.md`
- `phase3-frontend-integration.md`
- `phase4-testing-polish.md`

Put every phase file in the plan folder, never directly in the plan root.

Every phase file uses this template:

```md
# [Feature]

## Outcome

What works after this phase.

## Step-by-step

1. The first step, naming the files or modules it changes.
2. The next step, and how it connects to existing code.
3. Further steps, in the order to do them.

## Acceptance criteria

- [ ] AC1: A specific requirement that can be checked.
- [ ] AC2: A specific requirement that can be checked.
- [ ] AC3: A specific requirement that can be checked.
```

Follow these rules for the template:

- Use the same feature name in the `# [Feature]` heading in every phase file of the plan.
- Write steps as concrete instructions, not general advice. Name files, functions, components, or APIs when you know them.
- Number acceptance criteria `AC1`, `AC2`, and so on, each with a checkbox. Each one must be something a test or a person can check, not a vague goal.
- Do not add other sections unless the project's own conventions call for them.

## Check the plan

Before you finish, confirm that:

1. Everything the user asked for is covered.
2. No phase needs something from a later phase.
3. The steps match how the repository actually works.
4. No steps are repeated and nothing is more complicated than it needs to be.
5. Every phase has acceptance criteria that can be checked.
6. Every phase file is in the plan folder.

## Report

Keep the final message short. Include the plan folder, the phase files you created, and one sentence on each phase. Do not paste the files unless the user asks.

If you could not read the repository, still write a best-effort plan, and say clearly which details are assumptions and which you checked.
