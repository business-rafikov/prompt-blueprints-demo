# Accounting

Bookkeeping, invoices, taxes, and exports for tax advisers and authorities. Shared rules for regulated areas: `features/general-rules`, *Regulated areas*. Correct saving under simultaneous changes: `data/transactions`.

## Is it needed?

- **Usually not as an own ledger.** Most products only need invoices and an export to an accounting program. Take a ready program or service for the books (licence: `business/legal`, *Licenses*).
- An own ledger is justified if the product is an accounting program, or keeps balances of customers.
- Clarify first: countries, legal form, accounting standard, currency of the books, financial year, kinds of tax, who is responsible for the content (tax adviser).

## Ledger

- **Double entry:** every transaction has at least two lines, and debit equals credit **in each currency of the books**. The database or one single function enforces this, not every caller.
- **Posted entries are never changed or deleted.** Mistakes are corrected by a reversing entry that names the original. Drafts are a separate state.
- Every entry has: consecutive number, document with its file, **date of the document, date of posting, period**, account, amount, currency, text, user, time of recording, origin (by hand, import, automatic).
- **Balances are calculated from entries.** Stored totals are only a copy, and a daily job compares them.
- **Closed periods accept nothing.** Reopening needs a special right and a reason, and is recorded.
- Accounts and tax rates have a validity in time. **The rate that counts is the one of the legally relevant date,** usually the date of delivery, not of today.
- Rights are separated: whoever creates a payment does not approve it alone.

## Amounts, currencies, rounding

- Exact decimal types (`coding/general-rules`). Number of decimal places by ISO 4217: 0 for JPY, 3 for KWD, not always 2.
- The rounding rule is written down: when (per line or total), how (commercial or to even), and where the difference is posted. Tax per line and per invoice can differ by a cent: the country decides which is permitted.
- Dividing an amount: the parts add up to the whole again, and the remainder goes to a defined part.
- Foreign currency: store original amount, rate, source and date of the rate. Differences in rates are entries of their own.

## Invoices

- An issued invoice is **unchangeable**. Corrections through a cancellation or credit note that refers to it.
- **Numbers** are unique and assigned only on issuing. If gaps are not allowed, they are assigned in the same transaction, not by a sequence of the database, which leaves gaps after a rollback.
- Name, address, prices and tax are **copied into** the invoice, because the master data changes later.
- Required contents, texts for exemptions and reverse charge come from a table for each country with its source, not from the program text.
- **Electronic invoices:** the structured part is the original, the picture only a view. Create and check with ready libraries for EN 16931 (UBL, CII, ZUGFeRD/Factur-X, Peppol) and the **official checking rules**. Read foreign files with the rules for XML (`data/files`).
- States: created, sent, delivered, accepted, refused, paid, cancelled. A refusal by the platform of the state is a task for a person.

## Imports and exports

- Every import can be repeated without doubling, shows a preview, and can be undone as a whole.
- Exports in the format expected in the country (for example DATEV, SAF-T), with period, number of entries and total for control.
- **Matching payments** with open items: automatic only if amount and reference are clear, otherwise as a proposal.

## Artificial intelligence

- Reading of documents and proposals for accounts are proposals: a person confirms them, or a limit set by the user applies. **Calculation is done by the program, never by the model** (`main/ai`).

## Legal aspects

### Everywhere

| Subject | What matters |
|---|---|
| **Duty to keep proper books** | Complete, correct, in time, ordered, unchangeable. Many countries demand a description of the procedure |
| **Periods for keeping** | By document and country, 5 to 10 years as a rule, in China up to 30. Readable **and evaluable by machine** the whole time, also after a change of system. The period blocks deletion of personal data but permits no other use (`security/data-protection`, *Deletion*) |
| **Access of the authority** | Export of all data for an examination, with a description |
| **Accounting standards** | National law, IFRS or US GAAP. Differences are separate books or entries, not changed originals |
| **Cash registers** | Technical protection or certification in many countries; online payments can be included (`features/payment-gateways-integration`) |
| **Tax advice** | The product gives no individual tax or legal advice; many countries reserve this for certain professions |

### Standard cases by region

| Region | Books and keeping | Tax and invoices |
|---|---|---|
| **USA** | US GAAP; listed companies: controls by the Sarbanes-Oxley Act. Tax records usually 3 to 7 years | No value added tax. **Sales tax** of states, counties and cities, from thresholds of sales in the state also without an office there: use a service for the rates. No general duty for electronic invoices |
| **EU** | National law, IFRS for groups on the stock exchange. Germany: GoBD, 10 years for books, 8 for vouchers. SAF-T or similar files in several countries | Value added tax: place of supply, reverse charge, One-Stop-Shop, check of tax numbers (VIES) with stored proof. Electronic invoices by country: next table |
| **India** | Companies Act: 8 years. The accounting program must have a **log of changes that cannot be switched off**; daily backup on a server in India | GST, divided by state (CGST and SGST, or IGST), code HSN/SAC. Electronic invoice with number from the portal of the state (IRN) and QR code from a turnover of 5 crore rupees |
| **China** | Chinese standards, calendar year, books in Chinese and renminbi. Vouchers and books **30 years**; transfer of archives abroad limited | New law on value added tax since 1 January 2026. Fully digital invoice (*fapiao*) from the platform of the tax authority in the whole country; no own invoice design replaces it |
| **Middle East** | Mostly IFRS; Arabic texts on invoices or on demand | **Saudi Arabia:** 15 %, electronic invoices through the platform *Fatoora* in waves by turnover, also cryptographic stamp and QR code. **UAE:** 5 %, Peppol through accredited providers, obligatory from 2027. **Israel:** number from the authority for invoices above a threshold |
| **Russia** | Russian standards (FSBU, PBU); accounting documents at least 5 years; chart of accounts prescribed | Value added tax 22 % since 1 January 2026 (reduced 10 %). Electronic exchange (EDO) through an operator with qualified signature, format UPD 5.03; obligatory for traceable goods, otherwise agreed |
| **Japan** | Japanese standards or IFRS. 7 years, up to 10 with losses. **Data received electronically must be kept electronically** and searchable by date, amount and partner | Consumption tax 10 % and 8 %. *Qualified invoice* with registration number of the issuer, otherwise reduced deduction. Peppol voluntary. Yen has no decimals |
| **South Korea** | K-IFRS or K-GAAP. Books usually 10 years by commercial law, tax records 5 | 10 %. **Electronic tax invoice** for all companies, and for sole traders above a turnover of 80 million won, transmitted to the tax service by the following day |
| **Africa** | IFRS in many countries; 17 states of West and Central Africa use SYSCOHADA | **Egypt:** platform of the tax authority, also electronic receipts. **Kenya:** eTIMS; costs without such an invoice are not deductible. **Nigeria:** in stages by size. **South Africa:** no duty yet, being prepared |

**Electronic invoices between companies in the EU,** state in December 2026:

| Country | State |
|---|---|
| Italy | Obligatory for years through the platform SdI |
| Belgium | Obligatory since 1 January 2026 through Peppol |
| Poland | KSeF since February and April 2026, by size |
| France | Receiving: all since 1 September 2026. Issuing: large and medium companies |
| Germany | Receiving since 2025, issuing by stages (below) |

### Upcoming changes

| From | Change |
|---|---|
| **1 January 2027** | Germany: issuing for companies with more than 800,000 € turnover in the previous year |
| **1 January 2027** | Poland: KSeF for the smallest companies too, and penalties |
| **1 January 2027** | UAE: electronic invoices for companies with a turnover from 50 million AED; from 1 July 2027 for the others concerned |
| **1 January 2027** | IFRS 18 replaces IAS 1: new structure of the income statement |
| **July 2027** | Nigeria: next stage, smaller companies |
| **1 September 2027** | France: issuing for small companies too |
| **1 January 2028** | Germany: issuing for all |
| **6 October 2028** | Spain: requirements for invoicing programs (*Verifactu*), postponed in November 2026 by a decree; check whether the parliament confirmed it |
| **1 July 2030** | EU (*ViDA*): electronic invoice and digital reporting for cross-border business in the EU |

## Tests

- For random sequences of entries: debit equals credit, the sum of all accounts is zero, stored equals calculated balance.
- Known examples checked by an expert for each country and rate, including change of the tax rate on the turn of the year, credit note, part payment, foreign currency.
- Created electronic invoices pass the official checking tool.
- Attempts to change a posted entry or closed period fail, also directly in the database with the account of the application.
