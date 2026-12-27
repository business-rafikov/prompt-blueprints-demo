# Overrides

Rules for `agents/current-project/overrides/`: the record of every general rule that this project replaces, with the reason. It answers "why is it different here?" in one place, and shows after an update of the general rules what must be compared.

- One file per area, named after it: `overrides/dev.md` for all overrides of `agents/general/dev/`, `overrides/legal.md` for `agents/general/legal.md`. A file is created with the first override of the area.
- **The rule that applies** is in its normal topic, for example `dev/git`. The record contains only what is replaced, where the new rule is, why, and when. Neither repeats the other.
- **An override replaces exactly the rule it names.** All other rules under the same heading and in the same topic stay valid. To switch off a whole heading or topic, name it as a whole.
- **Add** a row in the same task as the new rule, and only with the user's agreement.
- **Change or end** an override: do not delete the row, but fill in the column *Ended* with the date and the reason, and correct the topic.
- Choosing one of the *Options*, filling in a placeholder or adding a rule on a subject without a general rule is not an override.
- Overrides that weaken `main/security`, `main/privacy`, `legal/licenses` or `dev/git` are also recorded in `main/approvals`.
- Read the file of an area together with its topics. If a project rule contradicts a general one and there is no row for it, ask the user.

## Template

```markdown
# Overrides: <area>

| Date | General rule that is replaced | New rule is in | Why | Ended |
|---|---|---|---|---|
| YYYY-MM-DD | `<topic>`, *<heading>*: <the rule in a few words> | `<topic>` | <reason> | |
```

## Example

The general rule in `coding/general-rules`, *Size*, proposes 500 lines per file. This project permits 1000 for its older part.

1. The user agrees.
2. The new rule is written in `agents/current-project/coding/general-rules.md`: "Files in `legacy/` may have up to 1000 lines."
3. The record in `agents/current-project/overrides/coding.md`:

```markdown
| 2026-03-02 | `coding/general-rules`, *Size*: 500 lines per file | `coding/general-rules` | The older part is divided step by step | |
```
