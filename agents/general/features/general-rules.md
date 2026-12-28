# General rules

Rules for the descriptions of features in `agents/current/features/`. They describe **what** the product does; how it is built belongs to `main/architecture`.

- One file per feature, named after it: `agents/current/features/export.md`. No numbers in the name.
- The other files of this area are rules for special kinds of features: `features/nlp`, `features/data-visualization`, `features/blockchain`. Their project files stand in the same folder, so no feature gets one of these names.
- Write or change the description **before** the code, and agree on it with the user when the behaviour is new. After the task it describes the real behaviour.
- Precise enough that another developer could build the feature again from it, without reading the code.
- Rules that apply to several features have one home, usually in `main`.
- Template: `agents/templates/features/feature.md`.
- Not implemented parts are marked "planned". When a feature is removed, its file is deleted and the reason is recorded in `decisions` if it matters.
