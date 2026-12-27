# Decisions

Records of significant decisions in `agents/current-project/decisions/`, so that people and agents later understand **why** something is the way it is.

Generating decisions documents should not happen often. No more than 1-10 documents per one work week.

- **Write one** when a choice is hard to reverse, affects several components, or will be questioned later: the choice of a database, a storage format, a branch model, a deliberate compromise.
- **Not for** ordinary implementation choices, approvals (`main/approvals`), rejected options (`main/rejections`) or replaced general rules (`overrides`).
- The user makes the decision. The agent prepares the options with a recommendation.
- The resulting rule goes into its own topic in the same task. The record only explains the reason and links to it.
- Accepted records are not rewritten. A new decision gets a new record, and the old one is marked "superseded by NNNN".
- File name: `NNNN-short-title.md`, numbered without gaps. `decisions/README.md` lists number, title and status; it is created with the first record.
- Read the list before changing a documented approach.

## Template

```markdown
# NNNN. <Title: the decision itself>

- Status: proposed | accepted | superseded by NNNN
- Date: YYYY-MM-DD

## Context
<The problem and the conditions that matter>

## Decision
<What was decided>

## Alternatives
<The other options, each linked to its row in `main/rejections`>

## Consequences
<What becomes easier, what becomes harder, what must follow>
```
