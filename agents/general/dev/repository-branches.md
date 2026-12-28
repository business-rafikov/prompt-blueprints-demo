# Repository branches

Main branch is "master" or "main". The project file names it, the chosen mode and the branching model. If nothing is chosen, ask before creating a branch.

## Options: mode

### Solo or demo development

No long-lived branches. All features go in separate commits to the main branch of the repository. In a local session the user makes these commits. In a cloud session the agent commits and pushes directly to the main branch, without a task branch or pull request (`dev/git`, *Cloud sessions in solo mode*). There is **no CI**: the checks run in the session or on the user's computer (`dev/automatic-checks`), and delivery follows `deployment/ci-cd`, *Solo mode*.

### Team or production development

Every change reaches the main branch through a pull request that a person reviews. One of 3 branching models:

- **a) Variants:** the main branch contains the common logic, separate long-lived branches contain different brands, domains or variations of it.
- **b) Releases:** the main branch is the released copy of the software; separate short-lived branches contain particular features, fixes etc.
- **c) Combination** of a and b.

## Rules for variants (models a and c)

- The project file lists which paths belong to a variant. Everything else is common and changes only in the main branch.
- Changes flow from the main branch into the variants, never directly between variants. Files are divided so that these merges cause no conflicts.
- Before a change, check that the current branch is the right one: common logic in a variant branch, or special logic in the main branch, is reported to the user, who decides.
- Consider first whether configuration, a feature switch or a module would be enough. Every long-lived branch costs work permanently.

## Names of task branches

`<yyyymmdd>-<type>-<description>`: the date of creation, a type from `dev/git`, *Commit messages*, and a short readable description in lowercase with hyphens, for example `20260115-fix-invoice-rounding`. In models a and c, the name of a variant goes in front: `<variant>-<yyyymmdd>-<type>-<description>`. If the environment prescribes a name, use that and mention it.
