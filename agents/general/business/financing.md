# Financing

How much money may be spent **during development** on:

- **AI systems:** calls of paid models for tests, evaluation and trial runs of the product;
- **CI:** GitHub Actions and similar environments, including computing time, storage, data transfer and other paid runners. In solo mode there is no CI, and what is said about it below does not apply.

Not included are the product in operation (`main/ai`, *Costs and limits*) and the subscription of the agent that develops the product.

**MUST:** each project has exactly one of the four budgets below, chosen by the user and written in the project file. Its limit is **never** reached or exceeded. If no budget is chosen, nothing that costs money is started: ask.

## Micro budget

**MUST:** the total cost stays **below 20 USD**.

- For small tools, prototypes and trials.
- AI tests use imitated answers. Real models are called only for single, short checks, with the cheapest model that can answer the question.
- CI stays within the free allowance where possible: only the quick check, on Linux.

## Midi budget

**MUST:** the total cost stays **below 100 USD**.

- For demos and small products.
- Real models are used for a small, fixed set of cases, not after every change.
- CI runs the quick check for every change and the full check only before a release or after large tasks.

## Professional budget

**MUST:** the total cost stays **below 1000 USD**.

- For products with real users.
- A complete evaluation with the configured model is possible at major steps and before a release.
- CI may use several systems or versions, if the product supports them.

## Business budget

**MUST:** the total cost stays **below 5000 USD**.

- For large products with several developers or high requirements.
- Comparing several models, load tests and extensive test environments are possible, each with a cost estimate and a stated purpose.
- The user receives an overview of the costs by purpose every month.

## Rules for all budgets

**What counts**

- The limit applies to AI systems and CI **together**, for the whole development and all people, agents and sessions. If the user wants another period, for example a month, it is written in the project file.
- Taxes, fees and failed, repeated or cancelled runs count too. Free allowances do not count until they are used up. Other currencies are converted into USD.
- A larger budget is a limit, not a goal: the cheapest way that gives a reliable result is used.

**Before spending**

- Estimate the highest possible cost with the current prices of the provider. Start only if *already spent + running + highest possible cost of this run* stays below the limit. If the cost cannot be estimated or the amount already spent is unknown, do not start: ask.
- A budget is not an approval. New paid services and tests with paid systems still need the user's request (`AGENTS.md`, section 3; `qa/qa`, *Forbidden*).
- Every run has a limit of its own that a program enforces: for AI the number of calls, tokens and repetitions; for CI the limits in `deployment/ci-cd`, *Permission and costs*.

**While spending**

- At **80 %** of the limit, tell the user and start only what the user names.
- If a run could reach the limit, it is stopped, even if it is not finished. The result is reported as incomplete.
- Record every paid run in the project file: date, purpose, estimated and real cost, total. Compare the total with the provider's bill at least once a month, because displays can be delayed.
- **NEVER** avoid the limit by dividing a run, using another account, provider or key, or not recording costs.

**Protection at the provider**

- The user sets a spending limit below the budget at every provider, with separate keys or projects for development. Check that it really **stops** usage: many limits only send a message. In GitHub budgets, the option *Stop usage when budget limit is reached* must be on.
- Limits at providers usually apply per month and begin again. If the budget applies to a longer time, lower them every month by what was already spent.
- Stored artifacts and images cost money as long as they exist: set a short retention period.
- If several providers are used, their limits together stay below the budget.

**Changing the budget**

- Only the user changes to another budget, with a row in `dev/approvals`. An agent may propose it with reasons and an estimate, but never assumes it.
