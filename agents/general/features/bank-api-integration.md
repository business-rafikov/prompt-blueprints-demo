# Bank API integration

Direct connection to banks: reading accounts, initiating transfers, statements, checking of accounts. Payments in a shop: `features/payment-gateways-integration`. Shared rules: `features/general-rules`, *Regulated areas*. Entries: `features/accounting`, *Ledger*.

## Clarify first

**Which way, and who has the licence?**

| Way | Suitable for | Remark |
|---|---|---|
| **Interface of the own bank** for own accounts (corporate API, EBICS, host-to-host) | Own bookkeeping, payment of salaries and suppliers | Contract with the bank, usually no licence |
| **Aggregator or licensed provider** | Accounts of customers at many banks | **Usual choice.** The provider has the licence and maintains the connections |
| **Own connection to open banking** | Only as a licensed institution | Registration, certificates (EU: eIDAS), supervision, large effort |
| Exchange of files (camt, pain, MT940, CSV) | Small amounts, old banks | Simple and robust |

- **NEVER** ask for, store or pass on bank access data of customers (PIN, password, TAN), and never read the pages of a bank with their login (*screen scraping*).
- **The user** signs contracts, receives certificates and live access, and approves the first real payment.
- Reading and paying are separate: separate accesses, rights and, if possible, components. **Build reading first.**

## Connection

- OAuth 2.0 and OpenID Connect with the **FAPI 2.0 Security Profile** where the bank offers it: pushed authorization requests, PKCE (S256), tokens bound to the sender (mTLS or DPoP), no secrets in the browser. Only ready, certified libraries.
- **Certificates and private keys** in a key management service or hardware, never in the repository; alarm 60, 30 and 7 days before expiry; exchange is practised.
- Fixed addresses of the bank, complete checking of its certificate, no forwarding to other hosts. Check the signature of answers and messages if offered.
- Each bank interprets standards differently: one adapter per bank or provider, one common internal format, and the **raw answer is kept** encrypted for a limited time.
- Respect limits of requests (without the customer present in the EU usually 4 a day per account), maintenance times, closing times, and bank holidays of the country.
- The test environment of a bank is often different from the real one: write down deviations.

## Reading accounts

- **Consent** states accounts, extent, purpose and end. Show the end, renew in time (EU: new authentication at least every 180 days), withdraw in the product **and** at the bank.
- Fetch only necessary accounts and periods. Purposes, recipients and texts of transactions reveal health, religion and party: treat them as special categories (`security/data-protection`).
- **Recognize transactions again:** identifiers of the bank can be missing or change between "booked" and "pending". Use a key of account, date, amount, reference and position, with a rule for real equal transactions. Only booked ones count.
- Check completeness: opening balance + transactions = closing balance for every statement. A difference stops the processing.
- Date of booking and value date are different. Sign, currency and decimal places are explicit.
- Automatic assignment to categories is a proposal and not a basis for decisions about credit without examination of the law.

## Paying

- **Two separate steps by two people:** create and approve, above an amount set by the user. Strong authentication for approval. **An agent or AI model never approves a payment.**
- Approval refers to exact amount, currency, recipient and account (*dynamic linking*). Any later change deletes the approval.
- **Changed bank data of a recipient** is the most frequent fraud: confirm over a second known way, waiting time, notice to a second person, and never because of an e-mail.
- **Check of name and IBAN** (*verification of payee*) before approval. Show "no match" clearly, and do not hide it.
- IBAN: structure, length by country and checksum (ISO 13616) with a ready library. Correct format does not prove that the account exists.
- Limits for amount per payment, day and recipient, a list of permitted recipients for automatic payments, an emergency stop.
- States: created, approved, sent, **accepted by the bank, executed**, refused, returned, unknown. "Accepted" is not "paid". Refusals and returns can come days later.
- **Unknown result is never repeated blindly:** first query with the own identifier (`EndToEndId`), then decide. Banks do not always recognize doubles.
- Instant payments are final within seconds and cannot be called back.
- Batches: number and total before sending, check of the confirmation (`pain.002`) for **each** payment.

## Formats

- **ISO 20022:** `pain.001` (transfer), `pain.008` (direct debit), `pain.002` (status), `camt.052/053/054` (statement, notice). Exact version and the guide of the bank or country; check against the schema; read as in `data/files`, *XML*.
- Old formats (MT940, DTA) only for existing connections. In international bank transfers the old MT messages for payments were replaced in November 2025.
- Addresses of recipients in structured fields: the free form is no longer accepted in many places since November 2026.
- Permitted characters and lengths by scheme: convert visibly, do not cut off names silently.

## Operation

- Daily comparison of ledger, sent orders and bank statement. Every difference has a responsible person.
- Unchangeable log: who created, changed, approved what, with which data; own right to read.
- Alarm on: failed connection by bank, expiring consent and certificate, returned payments, unusual amounts or times, missing statement.
- Plan for failure of a bank or provider: second way, payment by hand, order of urgent payments.
- Account numbers in lists shortened; complete ones only on demand and recorded (`security/personal-data`, *Work of employees*).

## Legal aspects

### Everywhere

| Subject | What matters |
|---|---|
| **Licence** | Reading accounts of others and initiating payments are regulated in many countries, also free of charge. Without an own licence only through a licensed provider, in a clearly defined role |
| **Bank secrecy, data protection** | Bank data only for the agreed purpose; both laws apply. Place of storage: `security/data-protection`, *Storage inside the country* |
| **Money laundering and sanctions** | Checking customers and recipients is the task of the obliged institution; clarify by contract. An agent does not decide about a hit. Whoever is reported is not told |
| **Outsourcing** | Banks pass their duties on by contract: proofs of security, right to examine, reports of incidents, plan for leaving |
| **Liability** | Unauthorized payments: often the bank or payment service pays first; own mistakes can lead to recourse. Clarify insurance |
| **Assessment of credit** | Information, reason and review by a person; no own model without a decision |
| **Keeping** | Statements and orders are documents of bookkeeping (`features/accounting`) |

### Standard cases by region

State in December 2026; check at the central bank or authority.

| Region | Access to accounts | Payments and also matters |
|---|---|---|
| **USA** | **No enforceable national duty:** the rule for section 1033 of 2024 is stopped by a court, and a new version is awaited. In practice contracts, aggregators and the FDX standard | ACH (cheap, can come back), Fedwire, RTP and FedNow (instant, final). Account number and routing number, check of the account before the first debit. Protection of consumers: Regulation E; data: GLBA |
| **EU** | PSD2: licence for reading (AISP) or initiating (PISP), eIDAS certificates; interfaces of the Berlin Group, STET and others | SEPA transfer, instant payment, direct debit (back within 8 weeks, without a mandate 13 months). Euro countries: instant payment and *verification of payee* since October 2025. **DORA** since January 2025, also for suppliers of banks |
| **India** | *Account Aggregator* with licence and consent for each purpose; the aggregator does not see the contents | UPI, IMPS, NEFT, RTGS; code IFSC. Data of payments only in the country; two factors since April 2026 |
| **China** | No general right to access: single contracts with banks, consent separate for each purpose | CNAPS, for cross-border business CIPS; control of currency and purpose of the payment; names in Chinese exactly as in the account; storage in the country |
| **Middle East** | **UAE:** open finance obligatory for licensed institutions, through the central platform *Al Tareq*. **Saudi Arabia:** first licences in March 2026, for reading accounts. Bahrain and Israel have rules of their own | IBAN is usual; instant payment through Aani (UAE) and Sarie (Saudi Arabia). Working week and holidays differ. Exact check of sanctions |
| **Russia** | Standards for open interfaces of the Bank of Russia, duties in stages: check the state. Usual: direct interface of the own bank or exchange with the accounting program | System for fast payments (SBP), code BIK and account of 20 digits, **no IBAN**; purpose of the payment with tax details. Storage in the country; foreign connections limited by sanctions |
| **Japan** | Registration as *electronic payment intermediary* and a **contract with each bank**; foreign providers need a representative | Zengin system: code of bank and branch, name in *katakana* with limited characters. Batch files in the format of Zengin are usual |
| **South Korea** | *MyData* with a licence for collecting financial data, only through the standard interfaces; common open banking system for reading and paying, with conditions for participants | Transfer at once, day and night; real name of the holder is checked. Strict rules for security and separation of networks |
| **Africa** | **Nigeria:** rules exist, beginning was moved several times: check. **Kenya, South Africa:** no binding frame yet, contracts with single banks or aggregators | Mobile money often matters more than bank accounts: interfaces of the operators, final amounts by callback and daily comparison. Control of currency, several currencies, own systems for each country; PAPSS between countries |

**Other countries:** United Kingdom: Open Banking Standard, supervised by the FCA, being extended to further financial data. Brazil: Open Finance and Pix, supervised by the central bank. Australia: *Consumer Data Right*.

### Upcoming changes

| From | Change |
|---|---|
| **10 July 2027** | EU: money laundering regulation (2024/1624) |
| **2 December 2027** | EU: duties of the AI Act for high-risk systems such as credit assessment (postponed) |
| **About end of 2028** | EU: PSR and PSD3 replace PSD2: better interfaces, overview of consents at the bank, more liability. Approved in December 2026; the date depends on publication |
| **Open** | EU: regulation on access to further financial data (FiDA). USA: new rule for section 1033 |

## Tests

- Test environment of the bank **and** an own imitation that shows errors the bank does not offer: timeout after sending, double answer, wrong order, changed identifiers, half a statement.
- Expired and withdrawn consent, expired certificate, bank holiday, change of the clocks, leap year.
- Payment with changed data after approval, approval by the creator, exceeded limit, blocked recipient: all refused.
- Unknown result: no second payment arises.
- The first real transfer is a minimal amount to an own account, carried out by the user.
