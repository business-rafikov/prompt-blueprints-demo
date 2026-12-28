# General rules

Rules for the descriptions of features in `agents/current/features/`. They describe **what** the product does; how it is built belongs to `main/architecture`.

- One file per feature, named after it: `agents/current/features/export.md`. No numbers in the name.
- The other files of this area are rules for special kinds of features: `features/nlp`, `features/data-visualization`, `features/blockchain`. Their project files stand in the same folder, so no feature gets one of these names.
- Write or change the description **before** the code, and agree on it with the user when the behaviour is new. After the task it describes the real behaviour.
- Precise enough that another developer could build the feature again from it, without reading the code.
- Rules that apply to several features have one home, usually in `main`.
- Not implemented parts are marked "planned". When a feature is removed, its file is deleted and the reason is recorded in `decisions` if it matters.

## Template

```markdown
# <Feature>

Status: planned | in progress | done
Purpose: <what the user achieves with it, in one or two sentences>

## Behaviour
<Numbered steps or rules, with limits, defaults and rights>

## Special cases and errors
<Empty, too large, not allowed, unavailable, simultaneous changes>

## Data
<What is stored, exported or sent; links to `data` topics>

## Acceptance
- [ ] <Statement that can be checked>

## Out of scope
<What it deliberately does not do>
```
