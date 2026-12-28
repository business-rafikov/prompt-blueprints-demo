# General rules

Rules for the descriptions of features in `agents/current/features/`. They describe **what** the product does; how it is built belongs to `main/architecture`.

- One file per feature, named after it: `agents/current/features/export.md`. No numbers in the name.
- The other files of this area are rules for special kinds of features: `features/nlp`, `features/data-visualization`, `features/blockchain`, `features/seo`, and the areas in *Regulated areas*. Their project files stand in the same folder, so no feature gets one of these names.
- Write or change the description **before** the code, and agree on it with the user when the behaviour is new. After the task it describes the real behaviour.
- Precise enough that another developer could build the feature again from it, without reading the code.
- Rules that apply to several features have one home: the topic they belong to, for example `main/ui` or `security/security`.
- Template: `agents/templates/features/feature.md`.
- Not implemented parts are marked "planned". When a feature is removed, its file is deleted and the reason is recorded in `workflow/decisions` if it matters.

## Regulated areas

For `features/accounting`, `features/medical`, `features/gis`, `features/gambling`, `features/payment-gateways-integration`, `features/bank-api-integration` and `security/personal-data`, and in the same way for any other area with laws of its own:

- **MUST: law before code.** The user names the countries. For each one, the permits, duties and prohibitions are clarified, with source and date, and written into the project file. A function without this clarification stays switched off in that country.
- **The agent collects facts and names gaps. The user decides,** with a lawyer or specialist where money, health or a permit is concerned. The agent gives no legal, tax, medical or investment advice.
- **The tables *Standard cases by region* are a starting point, not the law.** Each one covers USA, EU, India, China, Middle East, Russia, Japan, South Korea and Africa, state December 2026. They name what usually changes the program. Before use, check the official text; for a region of many countries, check the single country.
- Follow the law of the country of the **customer** and that of the company; often both apply.
- **Differences between countries are configuration** (rates, periods, texts, limits, permitted methods, switched-on functions), each with a source and "valid from". No conditions by country scattered in the code.
- A country that is not clarified is not offered. If the laws of two countries contradict each other: `security/data-protection`, *Storage inside the country*.
- Prefer a licensed provider or certified component to an own one: it carries a part of the duties.
- **NEVER** state in texts for users or documents that the product is certified, licensed or legally compliant unless the user has shown the proof.
- **Upcoming changes** are checked in every legal audit (`dev/auditing`, *Legal audit*). Decided ones become tasks, proposed ones are only watched.
