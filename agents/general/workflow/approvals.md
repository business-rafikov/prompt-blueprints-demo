# Approvals

Every individual approval the user has given for something the rules otherwise forbid or reserve to the user: dependencies, licence and gate exceptions, permissions, external tools, spending and changes to local settings. One row per approval, with its date, scope and conditions. An approval covers exactly its row; anything beyond needs a new one.

- **Add** a row in the same task as the approval. **NEVER** add a row without the user's explicit approval.
- **Change or withdraw** an approval only on the user's request: edit the row and say so in the *Scope* column with the date. Rows are not deleted while the approved item is in use.
- **Not here:** rejected options (`workflow/rejections`), replaced general rules (`workflow/overrides`), and the reasons behind significant choices (`workflow/decisions`). Those may refer to a row but do not repeat it.
- Approval of a plan covers the plan. It does not need a row unless it includes something from the list above.
