# Privacy

These are technical rules for every project, not legal advice. Which laws apply is decided by the user. What the laws of single countries demand, among them the GDPR: `security/data-protection`.

All rules on personal data are in this area:

| Topic | Question |
|---|---|
| `security/privacy` | What applies in every project, also without knowing the country? |
| `security/data-protection` | What do the laws demand, and how do databases and programs fulfil it? |
| `security/personal-data` | What do users and employees see and do: account, consent, export, deletion? |

## Collecting

- Collect only the data the product needs. Each kind of personal data has a purpose, a place, a retention period and a way to be deleted.
- Prefer not to collect, then to shorten or summarize. A hash of an e-mail address or number is still personal data, because it can be guessed.
- The most protective setting is the default. Storage on the user's device and analytics that are not strictly necessary start only after consent; refusing is as easy as agreeing.
- **Data inventory:** the project file lists every category of stored personal data. A task that adds, changes or removes one updates the inventory in the same task.

## Using and passing on

- **NEVER** send personal data to a third party (analytics, crash reports, AI providers, maps, fonts) without the user's approval and an entry in the inventory.
- **NEVER** write personal data, passwords, tokens or content created by users into logs, file names, addresses (URLs), error reports or notifications.
- **NEVER** use real personal data for development, tests, screenshots or examples (`data/synthetic-datasets`).

## Rights of people

- Prepare functions to show, correct, export and delete all data of one person, in all systems of the inventory (`data/general-rules`, *Identifiers*).
- Deleting really deletes, including files, search indexes and caches. Backups follow a documented period.

## Legal texts

- Tell the user when a change affects the privacy policy, consent texts or declarations in an app store. Legal texts are prepared as drafts only and checked by a person.
