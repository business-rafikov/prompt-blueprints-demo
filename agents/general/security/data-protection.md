# Data protection

How databases, files and programs fulfil the data protection laws of the countries where the product is used. Read together with `security/privacy`, which holds the technical rules for every project.

**This is not legal advice.** The agent builds the functions, collects facts and names gaps. The user decides about countries, purpose, legal basis, periods and contracts, with a lawyer or data protection officer where the risk is high.

## General rules

### How this file is built

1. ***General rules*** are the base: the General Data Protection Regulation of the EU (GDPR, Regulation (EU) 2016/679), chosen because most newer laws follow it. The sections from *Which data* to *Documents* describe it. Article numbers belong to the GDPR.
2. ***Regions and countries*** names what other laws demand **in addition or differently.**
3. ***Storage inside the country*** says where data may lie.
4. ***Upcoming changes*** lists everything that is decided but not yet in force, or only proposed.

**MUST:** build the base for every product with personal data, whatever the country. Then add the differences of each country where the product is offered.

### Which law applies

- Usually the law of the country **where the people are,** not only that of the owner or the server. Several laws can apply at once.
- **Before the first table with personal data is created,** ask the user for the list of countries, and write it into the project file. A new country is a new decision.
- **The GDPR applies** if the owner is established in the EU or EEA, **or** the product is offered to people there, **or** it observes their behaviour.
- **Several laws at once:** the stricter rule wins. If two contradict each other, for example storing only in one country and answering an authority in another, ask; separate installations may be necessary.
- **Differences between countries are configuration,** not special cases in the code: place of storage, periods, age limits, texts and versions of consent, deadlines for reports. A person belongs to exactly one regional profile, and the change to another one is a defined process.
- **Role,** decided by the user for each kind of processing (names differ between laws):

| Role | Meaning | Effect on the product |
|---|---|---|
| **Controller** | Decides why and how data is processed | All of this file |
| **Processor** | Processes data for a customer | Only on the customer's instruction; data of customers strictly separated; functions with which the customer fulfils the rights of people; return and deletion at the end of the contract |
| **Joint controllers** | Several decide together | Written agreement about who does what |

### Which data

| Kind | Examples | Rule |
|---|---|---|
| **Personal** | Name, e-mail, IP address, identifier of a device, location, photo, voice, content a person wrote, everything linked to an account | This file |
| **Pseudonymous** | Hash, replaced identifier, encrypted record whose key exists | Still personal for everyone who can connect it with a person. A protection, not an exit from the law |
| **Anonymous** | Totals without small groups | The law does not apply, but only if nobody can recognize a person with reasonable means, also not by combining. Say "anonymous" only after this was examined |
| **Special categories** (Article 9) | Health, origin, religion, political opinion, trade union, sex life, genetic and biometric data for identification; also what can be **concluded** from other data | Forbidden without an exception of Article 9: **NEVER** store without the user's decision. Table of its own, narrow rights, encrypted fields, access recorded |
| **Criminal offences** (Article 10) | Convictions, checks of a person | As special categories |
| **Children** | Consent for online services is valid from 13 to 16 years, depending on the country | Ask; do not collect more data only to check the age |

Free text, uploaded files, logs and backups contain personal data too, even if nobody planned it.

### Principles in the data model

| Principle (Article 5) | What it means for the schema and the code |
|---|---|
| **Purpose** | Every field with personal data has a purpose in the inventory (`security/privacy`). A new purpose for existing data needs a decision first |
| **As little as possible** | Year instead of date of birth, country instead of address, yes or no instead of the document. Optional fields may really stay empty |
| **Correct** | Data can be corrected, also in copies |
| **Limited in time** | Every table has a period and a job that deletes (*Deletion*) |
| **Protected** | `security/security`; rights by role, separate accounts of the database |
| **Provable** | Decisions, consents and carried-out deletions are recorded |

- **Data protection by design and by default (Article 25):** new fields are not visible, not exported and not passed on until somebody decides otherwise.
- Personal data is in few places: other tables refer to an internal identifier instead of copying name and e-mail. Copies are listed in the inventory.
- Separate what has different periods: an account, its invoices and its usage data are different tables.
- Personal data is never a primary key, a file name or part of an address.

### Legal basis

Every purpose has exactly one legal basis (Article 6), written in the inventory **before** collecting. It is not exchanged later because another one is more convenient.

| Basis | Typical | What the program must be able to do |
|---|---|---|
| **Contract** | Account, order, delivery | End of the contract starts the periods |
| **Legal obligation** | Invoices | Keep for the legal period, blocked for other uses |
| **Legitimate interest** | Protection against misuse, security logs | Written weighing of interests by the guidelines 1/2024 of the EDPB (final since November 2026); objection possible |
| **Consent** | Newsletter, analytics, advertising | *Consent* |
| **Vital or public interest** | Rare | Ask |

Processing is only "for the contract" if the contract cannot be fulfilled without it. Advertising, analytics and training of AI are not.

### Consent

- Voluntary, separate for each purpose, no box ticked in advance, no service refused only because of it. Withdrawing is as easy as giving.
- **What is stored for each consent:** internal identifier of the person, purpose, version and language of the text shown, time, way (form, app version), and time of withdrawal. Entries are added, not overwritten.
- The state is checked **before each use**, not only when collecting. Withdrawal stops the processing in all systems and at all providers.
- **Storage on the device** (cookies, local storage, identifiers of apps, reading the device) falls under the ePrivacy rules of the countries: consent for everything not strictly necessary, also without personal data. Nothing of it is loaded before consent, checked with the network view of the browser.
- E-mail advertising: consent confirmed by a link (double opt-in), and unsubscribing in every message without login.

### Rights of people

Answer **within one month** of receiving the request; it can be extended by two months for complicated cases, if the person is told in the first month. Usually free of charge.

| Right | Function | Watch out for |
|---|---|---|
| **Information** (13, 14) | Notice where data is collected | Matches the inventory |
| **Access** (15) | Copy of all data, with purposes, recipients, periods and origin | Also logs, files, notes about the person, data at providers; no data of other people |
| **Correction** (16) | Change by the person or support | Copies and search indexes too |
| **Erasure** (17) | *Deletion* | Exceptions, for example invoices: restrict instead of deleting |
| **Restriction** (18) | State "restricted": stored, but not used | All queries and jobs respect it |
| **Notifying recipients** (19) | List of who received the data | Pass on correction and erasure |
| **Portability** (20) | Export as JSON or CSV with described fields | Data the person provided, processed because of consent or contract |
| **Objection** (21) | Stops processing based on legitimate interest; for direct advertising always and at once | A blocking list keeps only what is needed to respect the objection |
| **No purely automatic decision** (22) | Review by a person | Loans, applications, blocking of accounts, prices for one person |

- **Check the identity** first, in the simplest safe way: login, or a link to the stored address. Do not demand a copy of an identity card as a rule.
- Exports are created for the logged-in person, available for a short time, not sent as an open attachment.
- Every request is recorded with date, kind, result and time of the answer, without the exported content.
- With few users, a documented manual process is enough; the queries for it are prepared and tested.

### Deletion

- **Every table, folder, index, queue, log and provider** with personal data has a period and a responsible job. "Unlimited" is not a period; "until the account ends plus 30 days" is.
- **Order:** block the account, tell providers, delete derived data (indexes, caches, exports, embeddings), delete files, delete records, record the completion. The job can be repeated without damage and reports failures (`data/transactions`).
- **Soft deletion is not deletion.** A mark in a column may only bridge a short period, after which the record is really removed.
- **Anonymizing instead of deleting** only if the remaining data really is anonymous: replace the free text and rare values too, not just the name.
- **Legal obligation to keep:** move the necessary records to a separate, restricted place and delete everything else.
- **Backups:** single records are usually not removed from them. Instead: short, documented period, encryption, and a list of deleted identifiers that is applied again after every restoring, before the system opens.
- **Data that cannot be changed** (event stores, archives): personal parts are stored outside, or encrypted with one key per person that is destroyed when deleting.
- A deleted person leaves behind only a record without name: identifier, date, kind.

### By kind of storage

| Storage | Rule |
|---|---|
| **SQL** | Foreign keys with a deliberate choice of `CASCADE`, `SET NULL` or `RESTRICT`. Comments on columns mark personal data, and a check compares them with the inventory |
| **Documents, NoSQL** | Embedded copies of personal data are listed; period with the built-in expiry where available |
| **Key-value, cache** | Always with expiry; no personal data in the name of the key |
| **Search index, vector database** | Can be rebuilt; deletion is passed on at once. Embeddings of personal texts are personal data |
| **Queues, events** | Identifier instead of complete data; period for failed messages too |
| **Files, pictures** | Remove place and device from uploaded photos (Exif) unless needed |
| **Logs, monitoring** | IP addresses shortened or with a short period; content of requests not recorded |
| **Analytics, reports** | Totals; hide groups that are too small |
| **AI models** | `main/ai`. Data in a trained model can hardly be removed: no training with personal data without a decision |
| **Development, testing** | Synthetic data only (`data/synthetic-datasets`) |

### Providers and other countries

- **Contract for processing (Article 28)** with every provider that receives personal data, **before** the first real record: hosting, e-mail, monitoring, support, AI. Its subcontractors are known, and changes are watched.
- **Place:** prefer providers and regions in the EU or EEA. Remote access from outside, for example by support, counts as a transfer too.
- Rules of other countries for transfers: *Regions and countries*.
- **Transfer to a country outside** needs one of these, recorded for each provider:
  1. a decision of the Commission that the country is adequate. For the USA this covers only companies certified under the Data Privacy Framework: check the official list;
  2. standard contractual clauses with a written assessment of the risk;
  3. rare exceptions of Article 49, only with a lawyer.
- The product must be able to change the provider, because such decisions have been cancelled by the court before.

### Breach of protection

A breach is not only theft: also a lost backup, a wrong recipient, data that was deleted or could not be reached.

- **Within 72 hours** (other countries: *Regions and countries*) after becoming aware, the controller reports to the supervisory authority, unless a risk to people is unlikely. With a high risk the people concerned are told without delay. A processor tells its customer without delay.
- **The agent never decides that something is harmless and never reports by itself:** it tells the user at once, with time, place, kinds and approximate number of data and people, and measures taken. Secure traces first (`workflow/maintenance`, *Emergencies*).
- Every breach is recorded, also if it was not reported.
- **Prepared in advance:** who decides, address of the authority, text for the people concerned, and logs that show **which** records were read.

### Documents

| Document | When | Where |
|---|---|---|
| Record of processing activities (Article 30) | Practically always, because the exception for fewer than 250 employees does not cover regular processing | Built from the inventory in `security/privacy` |
| Weighing of interests | For each purpose with legitimate interest | Project file |
| **Impact assessment** (Article 35) | **Before** building: large amounts of special categories, systematic observation, evaluation of people, new technology with high risk; lists of the authorities | Prepared by the agent, decided by the user |
| Contracts with providers | Each provider | Outside the repository; the project file names place and date |
| Data protection officer (37), representative in the EU (27) | If the law demands it | The user decides |

### Never

- **NEVER** store a new category of personal data without purpose, legal basis, period and deletion.
- **NEVER** use existing data for a new purpose, such as training AI or advertising, without the user's decision.
- **NEVER** copy production data to development, testing, a notebook or an AI service.
- **NEVER** store or send data to a country before the rules of the person's country for it are clarified.
- **NEVER** say "GDPR compliant" or the same about another law in code, documents or texts for users.

### Automatic checks

- [ ] Every column with personal data is in the inventory, and every entry has a legal basis and period.
- [ ] A test creates a person with data in **all** systems, exports and deletes them, and then searches everywhere for identifier, name and e-mail.
- [ ] A test proves that deleted people do not return after a backup is restored.
- [ ] A browser test proves that nothing unnecessary is stored or loaded before consent, and after refusing.
- [ ] The jobs for deletion run; an alarm reports a failure or records older than their period.
- [ ] Logs of a test run contain no personal data.
- [ ] A program compares the real places of all databases, backups, logs and buckets with the permitted places of each regional profile.
- [ ] For each country of the project: a test with a person of its regional profile checks place of storage, texts, age limit and signals.

## Regions and countries

State: December 2026. The tables name the differences that influence the program; they are not complete, and many details depend on size and industry. **MUST:** before the product is offered in a country, check the official text and the authority of that country. A country without an entry is examined in the same way.

**Look for these points in every country:** place of storage, permission to send data abroad, registration with the authority, form of consent, age limit, deadline for reporting a breach, deadline for answering people, representative in the country.

### Europe outside the EU

| Country | Law | Different from the base | Report of a breach |
|---|---|---|---|
| **United Kingdom** | UK GDPR, Data Protection Act 2018, Data (Use and Access) Act 2025 | Own contracts for transfers; a procedure for complaints with confirmation within 30 days; own exceptions for cookies | 72 hours |
| **Switzerland** | Federal Act on Data Protection (revised 2023) | Fines against responsible **persons**; information about every country of transfer | As soon as possible, with high risk |
| **Turkey** | Law 6698 (KVKK) | Registration in the register VERBIS for many controllers; own standard contracts, to be reported within 5 working days | 72 hours |

### Russia and neighbouring countries

| Country | Law | Different from the base | Report of a breach |
|---|---|---|---|
| **Russia** | Federal Law 152-FZ | **Localization:** when data of Russian citizens is collected, recording and storing it in databases outside Russia is forbidden; a mirror in Russia of a foreign main database is not sufficient. Notice to Roskomnadzor **before** processing, and a separate one before transfer abroad. Consent is a **separate document,** not part of a contract or of terms of use (since September 2025). Separate consent for data to be published. Answers to people within 10 working days. Fines up to a share of the turnover for repeated leaks | **24 hours,** result of the investigation within 72 hours |
| **Kazakhstan** | Law 94-V, changed in 2026 | Storage in the country; registers of operators and breaches; duties by size of the operator | Check the current deadline |
| **Belarus** | Law 99-Z | Consent is the usual basis; transfer only to listed countries or with an exception; own rules for hosting of online shops | 3 working days |
| **Uzbekistan** | Law ZRU-547, changed in March 2026 | Storage in the country only for biometric and genetic data and for users of telecommunications; list of permitted countries for transfer | Check |

### Asia

| Country | Law | Different from the base | Report of a breach |
|---|---|---|---|
| **China** | PIPL, Cybersecurity Law, Data Security Law | No "legitimate interest". **Separate consent** for sensitive data, publication, passing on and transfer abroad. Transfer needs, by amount, a standard contract, a certificate or an assessment by the authority. Storage in the country for operators of critical infrastructure and large amounts. Representative in the country. Regular audits. Consent of parents below 14 | **4 hours** for serious incidents, 1 hour for critical infrastructure |
| **India** | DPDP Act 2023, Rules 2025 | Main duties only from May 2027 (*Upcoming changes*). Consent or a few listed uses; notice in the languages of the country; consent of parents below 18, no tracking of children | Now: cyber incidents to CERT-In within 6 hours |
| **Japan** | APPI | Consent for passing on to others and for transfer abroad, with information about that country | First report in 3 to 5 days, complete one in 30 |
| **South Korea** | PIPA | Required and optional data separated, with separate consents; numbers of residents only with a basis in law; since September 2026 fines up to 10 % of turnover in severe cases | 72 hours |
| **Vietnam** | Law 91/2025, Decree 356/2025 | Since January 2026: impact assessments for processing **and** for transfer abroad, sent to the authority; wide list of sensitive data, also access data and behaviour online | 72 hours |
| **Indonesia** | Law 27/2022 | Similar to the base; the authority is still being built | 3 × 24 hours, to people too |
| **Singapore** | PDPA | Consent with many exceptions; register "Do Not Call" | 3 days after the assessment, from 500 people or with significant harm |
| **Thailand, Malaysia, Philippines** | PDPA; PDPA 2010, changed in 2024; Data Privacy Act 2012 | Similar to the base; Philippines and Malaysia: officer and in many cases registration | 72 hours |
| **Taiwan, Hong Kong** | PDPA; PDPO | Taiwan: new authority and duties are coming; Hong Kong: strict rules for direct advertising | Taiwan: people are informed; Hong Kong: recommended |

### Middle East and Africa

| Country | Law | Different from the base | Report of a breach |
|---|---|---|---|
| **Saudi Arabia** | PDPL | Transfer abroad only under conditions; registration for many controllers | 72 hours |
| **United Arab Emirates** | Federal PDPL; own laws of the free zones DIFC and ADGM | First clarify which of the three applies | Depends on the law |
| **Israel** | Privacy Protection Law, Amendment 13 (since August 2025) | Officer in many cases, own rules for the security of databases by level | At once for severe incidents |
| **South Africa** | POPIA | Protects **companies** too; registered information officer | As soon as reasonably possible |
| **Nigeria, Kenya** | NDPA 2023; Data Protection Act 2019 | Registration by size; Kenya: storage in the country for some public purposes | 72 hours |

### Western hemisphere

| Country | Law | Different from the base | Report of a breach |
|---|---|---|---|
| **USA** | No general federal law. About 20 states with laws of their own, above all California (CCPA) | Mostly **objection instead of consent:** link "Do Not Sell or Share", and the signal **Global Privacy Control** is obeyed automatically in several states. Consent for sensitive data in many states. Requests within 45 days. California: risk assessments | Laws of all states, different deadlines |
| **USA, by subject** | HIPAA (health), COPPA (children below 13), GLBA (finance), BIPA in Illinois (biometric data) | COPPA: provable consent of parents, separate for passing on. HIPAA: contract (BAA) with every provider. BIPA: written consent, claims by single persons | HIPAA: at the latest 60 days |
| **USA, transfer abroad** | Rule of the Department of Justice on bulk sensitive data (2025) | Limits access from certain countries, among them China and Russia, to large amounts of sensitive data | – |
| **Canada** | PIPEDA; Law 25 in Quebec | Consent as the usual basis. Quebec: responsible person named, impact assessment before transfer out of the province, protective settings as default, French texts | As soon as feasible, with real risk of significant harm |
| **Brazil** | LGPD | Ten legal bases; officer named; own standard contracts. The EU and Brazil recognize each other since January 2026 | 3 working days |
| **Mexico** | New law of March 2025 | Privacy notice in prescribed form; new authority | People without delay |
| **Chile** | Law 21.719 | Close to the base; for the beginning see *Upcoming changes* | Without undue delay |
| **Argentina, Colombia, Peru, Uruguay** | Law 25.326; Law 1581; Law 29733 with regulation of 2025; Law 18.331 | Registration of databases; consent as the usual basis | Different, check |

### Oceania

| Country | Law | Different from the base | Report of a breach |
|---|---|---|---|
| **Australia** | Privacy Act 1988 | Since 10 December 2026 the privacy policy describes important automatic decisions; responsible for recipients abroad | As soon as practicable, assessment within 30 days |
| **New Zealand** | Privacy Act 2020 | Since May 2026 people are informed if their data comes from others | As soon as practicable |

### Consequences for the architecture

- **The shortest deadline decides about the preparation:** the process for a breach must be able to report within 24 hours, with China within 4.
- Consent is stored separately for each purpose and each form a law demands, so that one text can be replaced for one country only.
- **Age** is checked by country: 13, 14, 16 or 18 years.
- The signal Global Privacy Control is evaluated on the server and in the browser and counts as objection for the account too.

## Storage inside the country

Some laws forbid storing personal data outside the country, or allow it only after storing it inside (*localization*). This decides about provider, region and architecture. How it is carried out in the cloud: `deployment/cloud`, *Place of storage*.

**MUST:** for every country on the project's list, the project file states one of the four levels **before** a provider or region is chosen.

| Level | Meaning | Where it applies | Consequence |
|---|---|---|---|
| **1. Only inside** | No copy abroad | India: payment data. China: critical infrastructure, large amounts and "important data", unless the authority permits the transfer. In many countries: state systems, health, banks, telecommunications | Complete installation in the country, also backups, logs and support |
| **2. First inside** | Collected, recorded and stored in the country first; a copy abroad under conditions | **Russia:** all personal data of citizens. **Kazakhstan.** Uzbekistan: biometric, genetic and telecommunications data | Main database in the country. Abroad only a secondary copy, after the notice or permission the law demands |
| **3. On demand or by kind of company** | Duty for certain services or after an order of the authority | Vietnam (certain online services), Indonesia (state systems, banks), Turkey (banks, payment, state), United Arab Emirates (health, finance), Saudi Arabia (state, finance; a general rule is proposed) | Ask a lawyer whether the project is concerned; choose an architecture that can be divided later |
| **4. Transfer under conditions** | Storing abroad is permitted with contract, adequacy or consent | EU and EEA, United Kingdom, Switzerland, Brazil, Japan, South Korea, Canada and most others | *Providers and other countries*; a region inside is still the simplest |

- The lists are examples. Rules for single industries often come from other authorities (bank, health, telecommunications) and are stricter than the data protection law: ask about the industry too.
- **What counts as storing:** main database, copies for reading, backups, search index, cache, queues, logs, crash reports, analytics, exports, e-mail, support tickets, data at an AI provider. One forgotten place breaks the rule.
- **Access from abroad counts as a transfer** in most laws, even if the data stays inside.
- **Encryption does not remove the duty.** Encrypted or pseudonymous data still counts as personal.
- **Which country a person belongs to** is asked or decided by a rule in the project file (for example country of the account), not guessed from the IP address alone. Russia protects its citizens: if citizenship is unknown, the user decides how it is treated.
- If the rules of two countries cannot be fulfilled together, or no permitted provider exists, the product is not offered there until the user decides.
- **NEVER** place data in a country, move it out or copy it for a trial without the user's approval of exactly this place.

## Upcoming changes

> **State: December 2026. Nothing in this section is in force yet,** unless a row says so. Check every row at the official source before relying on it, in every legal audit (`dev/auditing`, *Legal audit*), and at least every quarter if the country is on the project's list. A change that has come into force moves to the other sections.

**MUST:** a **decided** change is planned as a task if the product will be in use on that date. A **proposed** one is only watched: nothing is built or left out because of it. Deadlines and periods are configuration, so that a change needs no new program.

### Decided, not yet in force

| From | Country | Change | What to prepare |
|---|---|---|---|
| **1 January 2027** | USA: California | Rules for automatic decisions with important effect | Notice before use, objection, explanation |
| **1 January 2027** | USA: Oklahoma, Louisiana (check), Delaware (changes), Colorado (automatic decisions) | New or changed laws of the states | Regional profile, objection |
| **16 January 2027** | Indonesia | Regulation 33/2026 for carrying out the law | Beginning of the deadline for breaches, details |
| **1 March 2027** | Russia | Law 200-FZ changes the rules for special categories (Article 10) | Check whether such data is processed |
| **1 May 2027** | USA: Alabama | New law | Regional profile |
| **13 May 2027** | **India** | Main duties of the DPDP Act: notice, consent, rights, children, security, breaches (at once, details within 72 hours) | Complete regional profile |
| **1 July 2027** | South Korea | Certificate ISMS-P becomes obligatory for certain operators | Clarify whether the owner is concerned |
| **15 October 2027** | **Chile** | Law 21.719. Parliament postponed it in November 2026 from 1 December 2026. **Check whether the postponement was published; without it the law is already in force** | Complete regional profile |
| **10 December 2027** | Australia | Code for the online privacy of children | Protective settings, texts for children |
| **1 April 2028** | USA: California | First reports about risk assessments and security audits, by size | Keep proofs from now on |
| **At the latest July 2028** | Japan | Revised APPI: first administrative fines, protection of children and face data. Higher criminal penalties already from 17 January 2027 | Watch the regulations |
| **Date open** | Taiwan | Changed PDPA: report to the authority, probably within 72 hours | Process for breaches |

### Proposed, may still change or fail

| Country | Proposal | State |
|---|---|---|
| **EU** | "Digital Omnibus": among others report of a breach only with high risk and within 96 instead of 72 hours, fewer consent banners, own rule for pseudonymous data | Discussed in the Parliament; position of the Council since October 2026 |
| **EU and USA** | The Data Privacy Framework is in force, but an appeal is pending at the Court of Justice (C-703/25 P) | Keep a second basis for transfers and a replacement for the provider ready |
| **EU** | Guidelines of the EDPB on pseudonymous (01/2025) and anonymous data (02/2026) | Drafts. Until then, treat pseudonymous data as personal |
| **Canada** | Bill C-36: new law instead of PIPEDA, new authority, impact assessment before transfer abroad | In the House of Commons |
| **Russia** | Limits for foreign cloud services and programs of companies; further tightening for leaks | Drafts |
| **Saudi Arabia** | Storage in the country as a rule | Consultation ended in November 2026 |
| **Australia** | Second part of the reform: end of the exception for small companies, right to sue | Announced |

## Sources

[text of the GDPR](https://eur-lex.europa.eu/eli/reg/2016/679/oj), [guidelines of the EDPB](https://www.edpb.europa.eu/our-work-tools/general-guidance/guidelines-recommendations-best-practices_en), [adequate countries](https://commission.europa.eu/law/law-topic/data-protection/international-dimension-data-protection/adequacy-decisions_en), [Data Privacy Framework list](https://www.dataprivacyframework.gov/list), [comparison of UNCTAD](https://unctad.org/page/data-protection-and-privacy-legislation-worldwide), and the official law gazette and authority of each country.
