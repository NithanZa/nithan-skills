# nithan-skills

Cursor skills for phased feature work and clear writing.

- `planning` writes `phase{N}-[phasename].md` files in a per-plan folder, such as `docs/plans/<plan-name>/`.
- `follow-plan` implements one phase, checks its acceptance criteria after tests pass, and stops.
- `follow-plan-all` implements the remaining phases in order and stops on the same blockers.
- `critical-path` maps phase dependencies and writes the critical path and parallel batches to `critical-path.md` in the plan folder.
- `cleanup` moves finished plans to `<plan root>/archived/<plan-name>/`.
- `write-clearly` makes human-facing writing concise, natural, and well organized.

Each skill is `skills/<name>/SKILL.md`.
