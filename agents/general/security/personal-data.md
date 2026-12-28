# Personal data

Functions with which people see and control their data: account, profile, consent, export, deletion, and work of employees with the data of others. **The law, legal bases and storage are in `security/data-protection`, the technical basis in `security/privacy`, login in `security/security`.** Here is only how the functions behave. Shared rules: `features/general-rules`, *Regulated areas*.

## Collecting

- Every field in a form has a reason in the data inventory. **A field without a reason is left out,** not made voluntary "to be safe". Required and voluntary fields are recognizable.
- Ask at the moment the data is needed, with one sentence why, not everything at registration.
- Free text invites confidential information: a notice at the field, and a limit.
- Names: one field for the full name or as demanded by law; any letters, one-part names, long names. Salutation and sex only if needed, with "no statement".
- Date of birth only if the exact day matters; otherwise "over 18" or the year.
- Do not demand identity documents if another proof is sufficient. If they are needed: delete the picture after checking, keep only result and time.
- Data of **other** people (address book, invited friends, relatives): only what is needed now, no storing of the address book, no advertising to them.

## Account and "My data"

One place in the settings, reachable in at most three steps, in the language of the user:

| Function | Behaviour |
|---|---|
| **See** | All data in understandable words, with purpose, origin, period and recipients; not only the profile |
| **Correct** | By the person; changed e-mail or telephone is confirmed through the new **and** reported to the old address |
| **Export** | Created in the background, notice when ready, download only after login, expires after some days, readable format with a description |
| **Consents** | List with date and one switch each; the same page withdraws and gives |
| **Devices and logins** | Active sessions with approximate place and time, sign out singly and all |
| **Visibility** | Who sees what; the most protective setting is the default; preview "as others see me" |
| **Delete account** | See below |
| **Contact, complaint** | Address for data protection, note about the authority |

## Consent dialog

- **"Refuse" and "agree" stand on the same level,** with the same size and colour. Closing means refusing. No repeated asking after a refusal, except when something really changed.
- One question per purpose, short text, details on demand. Consent is not hidden in the terms.
- The product works fully without voluntary consent, except for the part it is about.
- What happens technically: `security/data-protection`, *Consent*.

## Delete account

- **In the application itself, without contacting support or giving a reason.** The app stores demand this too; Google in addition a way on the web without the app.
- Before confirming, show: what is deleted, what must be kept and how long, what happens to shared contents, running subscription, balance. Offer export.
- Confirm by login. A waiting time (for example 14 days) in which the person can come back is allowed if it is explained; in this time the account is invisible and unused.
- A last message confirms the completion. Contents in shared rooms remain only without a name, if they do not reveal the person themselves.
- **No obstacles:** no hidden buttons, no shaming ("Are you sure you want to lose your friends?"), no telephone call.
- Inactive accounts: notice, period, deletion.
- Special cases: deceased people, organization owns the account, open claims, ban (keep only what recognizes the banned person).

## Work of employees

- See only what is needed for the task: shortened telephone number, e-mail and bank account; showing in full is a separate step with a reason and is recorded.
- **Reading is recorded too.** Unusual amounts cause an alarm.
- Search needs an exact statement (e-mail, number); no scrolling through all people. Export of lists is a separate right with a limit.
- **"Log in as the user"** only with a reason, time limit, visible sign, without payment, password and private messages, recorded and visible to the user.
- Notes about people are written so that the person may read them, because they can demand it.
- Leaving a team ends the access on the same day.

## Sharing and sending

- Before sharing, show with whom and what. Links have an expiry, can be withdrawn, cannot be guessed, and are not found by search engines.
- Lists of recipients are not visible to each other. Notifications on the lock screen contain no content by default.
- Messages about security (new login, changed password) cannot be switched off; advertising can, separately.
- Login and "forgot password" do not reveal whether an address has an account.

## Children

- Ask for the age neutrally, without showing which answer opens the door. No going back to change it.
- Below the age limit of the country: consent of the parents with a real check, no advertising profile, no public profile, no contact with strangers, texts that children understand.
- **Age check:** the mildest suitable way that delivers only "old enough: yes or no". Limits by country: `security/data-protection`, *Regions and countries*.

## Legal aspects

### Everywhere

| Subject | What matters |
|---|---|
| **Data protection laws** | Which one applies, periods for answers, place of storage, breaches: `security/data-protection` |
| **Deceiving design** | Forbidden for consent and cancellation in the EU (GDPR, Digital Services Act, consumer law), in several US states, India and South Korea |
| **Biometric data** | Face, voice and fingerprint for recognition have strict laws of their own. Recognition **on the device** through the system (passkeys) is preferred, because nothing reaches the server |
| **Employees and applicants** | Special rules, co-determination, limited value of consent, short periods for refused applicants |
| **Automatic decisions** | Blocking, rating, prices: information, reason and review by a person |
| **Identity check by law** | Banks, gambling and others must keep proofs: separate place, own period (`features/bank-api-integration`, `features/gambling`) |
| **Requests of authorities** | Only through the responsible person; check legal basis and extent; hand over the minimum; record. **An agent never answers them** |
| **Accessibility** | Settings, consent and deletion are operable by keyboard and screen reader (`main/accessibility`) |

### Standard cases by region

Only what changes **screens and functions**. Law, deadlines and storage: `security/data-protection`, *Regions and countries*.

| Region | What the functions must additionally do |
|---|---|
| **USA** | Link "Do Not Sell or Share My Personal Information" and automatic respect of *Global Privacy Control* where state law demands it; requests also through an authorized person; children below 13 only with provable consent of parents; written consent before face or voice recognition (Illinois). Laws on age checks by state: check |
| **EU** | Consent before any cookie that is not necessary, refusing as easy as agreeing; all rights in the account; age for own consent 13 to 16 by country; choice against personalized feeds on large platforms; reasons for blocking an account or content |
| **India** | Notice separate from the terms and available in the official languages; consent through *consent managers*; named contact for complaints; **naming a person who acts after death**; below 18 consent of parents, no tracking and no advertising to children. Main duties from May 2027: build now |
| **China** | **Separate consent** for sensitive data, for passing on and for transfer abroad, each with the name of the recipient; list of all collected data and built-in components; basic functions work without additional data; real name for many services; closing the account without unreasonable conditions; below 14 consent of parents |
| **Middle East** | Texts in Arabic, also from right to left (`main/i18n-l10n`); first clarify the law in the UAE (country or free zone); show transfer abroad; Israel: Hebrew |
| **Russia** | **Consent as a separate document,** not part of the terms, and separately for published data; withdrawal; notice about cookies; login on Russian sites only with permitted methods (telephone number, state portal, Russian services), not with foreign accounts; biometric recognition only through the state system |
| **Japan** | Purpose shown when collecting; consent before passing on, with details about foreign countries; notice about data that the browser sends to third parties; telephone and address in local order, reading of the name (*furigana*) |
| **South Korea** | **Required and optional data and consents separate,** refusing optional ones without disadvantage; important points highlighted; **no resident number** without a law; below 14 consent of the guardian; log of accesses by employees, kept for the prescribed period; advertising at night only with extra consent |
| **Africa** | South Africa: consent before direct advertising by electronic ways, form for objection, named information officer. Nigeria and Kenya: rights similar to the EU, registration by size. Shared telephones: hide contents, short sessions, sign out easily; functions work with little data volume and in local languages |

### Upcoming changes

Only in `security/data-protection`, *Upcoming changes*, among them duties of 2027 for India, California and others.

## Tests

- A person with data everywhere: see, export, correct, delete, and nothing remains (`security/data-protection`, *Automatic checks*).
- A second person tries to reach export, links and pictures of the first.
- Refusing in the consent dialog needs no more clicks than agreeing.
- Employee without a reason, with too many accesses, after leaving.
- Unusual names, changed e-mail during an export, deletion with a running subscription.
