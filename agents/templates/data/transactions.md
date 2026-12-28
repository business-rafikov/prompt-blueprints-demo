# Transactions

## Correct at once or after a delay

| Data | At once / delay | Longest delay | What the user sees meanwhile |
|---|---|---|---|

## Rules that must always be true

| Rule | Enforced by | Checked how often |
|---|---|---|
| <for example: the balance is never negative> | <`CHECK`, unique index> | <daily> |

## Operations with one effect

| Operation | Idempotency key from | Key kept for | Way of protection (`data/transactions`, *Order of choice*) |
|---|---|---|---|

- **Isolation of the database:** <product, level by default>
- **Rounding of money:** <rule>
- **Comparison with partners:** <partner, how often, who receives differences>
- **Triggers and cascades that change other tables:** <list, or "none">

## Operations with relaxed isolation

| Operation | Level | Errors that become possible | Protection in the code | Test | Decision |
|---|---|---|---|---|---|
