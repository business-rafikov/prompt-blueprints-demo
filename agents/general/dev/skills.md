# Skills

A skill is a described procedure in a folder of its own that an agent's tool loads only when it is needed. **Skills are not used at present.** This section records the idea and the conditions for introducing it.

- Until then, procedures are ordinary topics, for example `dev/large-run` and `workflow/release`, found through the index in `AGENTS.md`. **NEVER** create a skill without the user's approval.
- **Why not yet:** the folders and features for skills differ between tools, while `agents/` works with every tool that reads `AGENTS.md`.
- **Difference:** a rule says what must always be true and stays in `agents/`. A skill says how to carry out one procedure step by step, possibly with scripts.
- **Good candidates:** large run, release, database migration, adding a dependency with its licence check, adding a language, security audit.
- **When to propose it:** the procedure is repeated, has several fixed steps, is long enough to burden unrelated tasks, and the tools used in the project support skills.
- **How:** the skill refers to the topic for all rules and contains only the steps and scripts, so that nothing is written twice. Without skills support, the topic alone must still be sufficient.
