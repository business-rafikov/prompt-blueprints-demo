# Decisions

Records of significant decisions in `agents/current/workflow/decisions/`, so that people and agents later understand **why** something is the way it is.

Records are rare: at most 1 to 10 in a working week. If there are more, the choices are probably too small to be recorded.

- **Write one** when a choice is hard to reverse, affects several components, or will be questioned later: the choice of a database, a storage format, a branch model, a deliberate compromise.
- **Not for** ordinary implementation choices, approvals (`dev/approvals`), rejected options (`dev/rejections`) or replaced general rules (`workflow/overrides`).
- The user makes the decision. The agent prepares the options with a recommendation.
- The resulting rule goes into its own topic in the same task. The record only explains the reason and links to it.
- Accepted records are not rewritten. A new decision gets a new record, and the old one is marked "superseded by NNNN".
- File name: `NNNN-short-title.md`, numbered without gaps. `workflow/decisions/README.md` lists number, title and status; it is created with the first record.
- Templates: `agents/templates/workflow/decisions/`.
- Read the list before changing a documented approach.
