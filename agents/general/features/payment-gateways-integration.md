# Payment gateways integration

Accepting payments through a provider: card, wallets, direct debit, bank transfer, local methods, subscriptions. Direct connection to banks: `features/bank-api-integration`. Shared rules: `features/general-rules`, *Regulated areas*. Repetition, locks and comparison: `data/transactions`. What the user sees while waiting: `main/ui`, *Transactions*.

## Clarify first

- Countries, currencies, methods, one-time or subscription, who sells (own company, marketplace, app store), highest amounts, taxes, refunds.
- **The user** opens the account, signs the contract, enters bank data and live keys, and switches to real payments. An agent never does this.
- Fees are not only the percentage: fixed part, currency exchange, refunds, disputes, monthly costs. Compare for the expected average amount.
- At large turnover a second provider, behind an own interface with few functions: create, confirm, cancel, refund, query.

## Data of cards

- **NEVER** receive, store, record or transmit card numbers through the own server. Entry only in the **page or embedded field of the provider**. We store its token, brand, last four digits and expiry.
- **NEVER** store the check number (CVC), anywhere and for any time, not encrypted either.
- If a card number arrives anyway (chat, e-mail, support), remove it and tell the user. Filter it out of logs and error reports.
- **PCI DSS applies to every shop,** also with the page of the provider; the effort only becomes smaller (usually questionnaire *SAQ A*).
- **Foreign scripts on the payment page** can steal data, even beside an embedded field: only necessary ones, listed with a reason, protected with Content Security Policy and checksums, and watched for changes. Best: complete forwarding to the page of the provider.

## Course of a payment

```text
created → waiting for the customer → authorized → captured → paid out
              ↓                         ↓            ↓
        expired, refused            cancelled   refunded (partly), disputed
```

- **Amount, currency and goods are determined by the server** from the stored order, never by the browser. Amounts are sent in the unit of the provider; watch currencies with 0 and 3 decimal places.
- Order and payment are separate records: an order can have several attempts. **The order number is sent along** and appears at the provider.
- Every creating, capturing and refunding request has an idempotency key.
- **The page to which the customer returns proves nothing.** Only the signed message of the provider (*webhook*) or a query by our server counts. The customer can close the browser: delivery works anyway.
- **Messages of the provider:** signature and processing as in `main/api`, *Webhooks*. They arrive twice, late and in the wrong order: query the present state at the provider, and allow only permitted transitions. Compare amount, currency, account and mode (test or real) with the order.
- **Unclear result** (no answer): not "failed". Query with the same key; do not start a second payment.
- A job asks for all payments that are open too long. **A daily comparison** of orders, payments at the provider, payouts and bookkeeping finds differences.
- Authorizations expire after some days: capture in time or renew.
- Goods are reserved for a limited time and released after expiry. A payment that arrives after it is refunded or decided by a person.

## Refund, dispute, fraud

- Refund only to the original method, never more than paid, in total over all parts. Right, limit and second person above an amount set by the user. The fee is usually not returned.
- **Disputes** (*chargeback*) have periods of a few days: alarm, collect proofs, stop delivery. Too many of them lead to losing the account.
- **Testing of stolen cards** shows as many small attempts: limits by address, device, card and account, and a test against programs. Message to the customer: "The payment was refused", without the exact reason.
- Strong authentication (3-D Secure) through the provider. Exceptions only by its rules, because liability changes.
- Blocking a customer automatically: with review by a person (`security/data-protection`, *Rights of people*).

## Subscriptions

- The provider or a ready system calculates periods; own rules only for what is missing. Define: beginning, end of month (31st), change up and down, pause, trial, price change, tax change, time zone.
- **Failed payment:** repeat by a plan within the rules of the card networks, inform the customer, period of grace, then restrict. Do not delete data at once.
- Reminder before the end of a trial and before a long extension. **Cancelling is as easy as subscribing,** in the account and without a conversation.
- The right to use is derived from the confirmed payment with an expiry, and checked on the server.

## Security and operation

- Secret keys only on the server, separate for test and real, with the smallest rights, exchanged regularly (`security/security`, *Secrets*). Test keys in production and real ones in testing prevent the start (`environment/environment`).
- Use the current official library and a **fixed version of the interface**. Watch announcements about discontinuation.
- Alarm on: falling success rate by method and country, missing messages, rising refunds, disputes, differences.
- Failure of the provider: the order is kept, the customer is told honestly, no loss of the shopping basket.
- Emergency switch for single methods and for refunds.

## Legal aspects

### Everywhere

| Subject | What matters |
|---|---|
| **Holding foreign money** | Whoever receives money for others and passes it on (marketplace, donations, wallet, vouchers for others) often needs a **licence as a payment service**. Solution: product of the provider for marketplaces, where the money never belongs to us. Clarify **before** building |
| **Duties before the order** | Total price with taxes and shipping, main features, duration and cancellation, identity of the seller |
| **Taxes and receipts** | Tax at the place of the customer for digital services in many countries. Invoice: `features/accounting` |
| **App stores** | Digital contents in the app are normally sold through the payment of the store; exceptions differ by country and change often. Physical goods and services: own payment |
| **Place of storage** | Data of payments often stays in the country: `security/data-protection`, *Storage inside the country* |
| **Sanctions** | Check countries, banks and customers; the user decides |
| **Forbidden goods** | Each provider has a list (gambling, medicines, adult contents and others): check before building |
| **Crypto-assets** | `features/blockchain` |

### Standard cases by region

| Region | Usual methods | Licence, authentication | Also matters |
|---|---|---|---|
| **USA** | Cards, wallets, bank debit (ACH), payment by instalments | *Money transmitter* by state. No general duty for a second factor, so more risk of disputes for the shop | ACH debits can come back up to 60 days later. Clear consent and simple cancellation for subscriptions (ROSCA and state laws). Surcharges limited by state and card network. Marketplaces: identity of large sellers (INFORM Act) |
| **EU** | Cards, SEPA, wallets; strong local methods (iDEAL and Wero, Bancontact, BLIK, invoice) | PSD2 licence; **strong customer authentication** | Button says that the order costs money. 14 days withdrawal, **since 19 June 2026 with a function for it on the website**; digital contents at once only with express consent. No surcharge for usual consumer cards. Button for cancelling in Germany and France. Reports about sellers (DAC7) |
| **India** | **UPI,** RuPay and other cards, net banking, wallets | Licence as *payment aggregator* (rules of September 2025), separate for foreign trade. **Two factors** by the rules in force since 1 April 2026 | Data of payments only in India. Shops store no card numbers, only tokens. Repeated debits: mandate, notice before each debit, additional confirmation above a limit |
| **China** | **Alipay, WeChat Pay,** UnionPay; QR code | Only licensed institutions; from abroad through a partner with a licence | Website and app need registration in the country; foreign cards rarely work; *fapiao* on demand; money transfer abroad controlled |
| **Middle East** | Cards, local networks (mada in Saudi Arabia, KNET in Kuwait, Benefit in Bahrain), instalments, **cash on delivery** | Central bank of each country (SAMA, CBUAE and others); 3-D Secure is usual | **Three decimal places** for KWD, BHD, OMR and JOD. Arabic receipts. Instalments without interest are widespread. Israel: own networks and tax rules |
| **Russia** | Mir, system for fast payments (SBP), wallets of banks | Licensed banks and payment operators; 3-D Secure of Mir | **Receipt of an online cash register for each payment** (54-FZ) to the tax service and the customer, also for advance payment and refund. Value added tax 22 % since 2026. Foreign cards and many foreign providers do not work |
| **Japan** | Cards (also JCB), payment in the convenience store, PayPay and other wallets, bank transfer | Registration for transfer of money, **since 1 June 2026 also for many cross-border collections**. 3-D Secure expected for online shops since 2025; card data not kept by shops | Payment in the store comes days later: reserve goods accordingly. Page with the prescribed details of the seller. Sold credits and points: deposit of money from a threshold |
| **South Korea** | Local cards, KakaoPay, Naver Pay, Toss, bank transfer | Registration as *payment gateway*; **since 17 December 2026 the money of the shops is kept separately in full** | Foreign shops usually need a local provider. Own steps of authentication in apps of the card companies. Alternative payment in app stores by law |
| **Africa** | **Mobile money** (M-Pesa, MTN MoMo and others), bank transfer, local cards (Verve), cash | Central bank of each country, often one provider for several countries | Confirmation on the telephone (USSD or PIN) comes later: always process asynchronously. Fees and limits by amount, reversal difficult. Control of currency, francs (XOF, XAF) without decimals. Weak network: repeat safely |

### Upcoming changes

| From | Change |
|---|---|
| **About end of 2028** | EU: new Payment Services Regulation (PSR) and PSD3. Approved by the Parliament in December 2026; **the date depends on publication** (21 months after entry into force). More liability for fraud, new rules for authentication |
| **10 July 2027** | EU: money laundering regulation 2024/1624, cash at most 10,000 € |
| **Watch** | New editions of PCI DSS (state: 4.0.1) and the rules of the app stores about foreign payments |

## Tests

- In the test environment of the provider: success, refusal, authentication successful and failed, expired card, insufficient funds, delayed method, partial and complete refund, dispute.
- Message twice, in the wrong order, with a wrong signature, wrong amount, for a foreign order, and never.
- Browser closed after payment, double click, two tabs, "back", provider away, timeout after a successful payment.
- Changed price in the browser has no effect.
- The first real payment with a small amount, its refund and the payout are done by the user.
