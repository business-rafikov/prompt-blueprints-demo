# Gambling

Games and bets in which **stake, chance and prize** come together: casino, slots, sports bets, lotteries, poker, prize draws with payment; also similar mechanics in games. Shared rules: `features/general-rules`, *Regulated areas*.

## Clarify first

**MUST: no real money, no real players and no public version before the user has shown a licence for each country,** or a written legal opinion that none is needed. Until then only play money without any exchange, in a closed test environment.

- **NEVER** build functions that serve to avoid the law: hiding from authorities, helping blocked countries, disguising payments, false identity checks, different behaviour for examiners. Refuse and tell the user.
- **NEVER** manipulate results for or against single players, or show other chances than the real ones.
- Clarify: kind of game, countries, licence with its number and conditions, technical standard, testing laboratory, provider of games and payments, tax.
- Take games, random generator and platform from **certified** providers if possible. An own one needs its own certification.

## Is it gambling?

| Mechanic | Remark |
|---|---|
| Free game, prizes without value | Usually not; watch age and imitation of casinos |
| **Virtual money that is bought but not paid out** | Not in many countries, but yes in some; own rules of the app stores |
| **Loot boxes, prize wheels** | Forbidden or regulated in some countries (Belgium: treated as gambling). At least publish chances, no sale to minors |
| Virtual money that can be exchanged anywhere, also on foreign markets | **Usually yes** |
| *Sweepstakes casino* with two currencies | Forbidden in a growing number of US states |
| Prize draw with purchase | Often a lottery that needs a permit; a free way to take part is often demanded |
| Fantasy sport, prediction markets, contracts on events | Disputed and different by country; can also be financial products |
| Game of skill with a stake | Depends on the share of chance and the country |

The user decides with a lawyer. In doubt treat it as gambling.

## Game

- **The result is calculated on the server, before it is shown.** The device only displays. Closing the application, a break in the connection or a second click change nothing; an interrupted round continues or is settled by a published rule.
- **Random numbers** from a cryptographically secure generator (`coding/general-rules`), certified by the laboratory, without own "improvements". Map to the range without distortion (discard instead of remainder).
- **The chance does not depend on the player,** the previous course, balance or time, unless the published rules say so. No control of the payout rate during operation without the permitted procedure.
- Payout rate and rules are published, **calculated and simulated** with many millions of rounds, and compared with reality during operation. A deviation causes an alarm and a stop of the game.
- Every round is recorded unchangeably: player, version of game and rules, stake, random values, result, payment, times. It can be reconstructed completely.
- **A new version** of game, rules or generator needs a new examination; checksums prove that the examined version is running.
- Bets: fixed odds and times at acceptance, clear rules for cancellation and wrong odds, stop of acceptance before the event with the time of the server.
- Protection against fraud: several accounts, agreements between players, programs that play, abuse of bonuses, knowledge of results in advance. Employees do not play.

## Money of the players

- An account with entries (`features/accounting`, *Ledger*); stake, prize and payment are each one transaction with protection against repetition (`data/transactions`).
- Money of players is kept **separate** from the money of the company. Bonus and real money are separate, with visible conditions before acceptance.
- **Payment out is as easy as payment in,** without artificial waiting or repeated offers to continue. Outstanding payments cannot be gambled away by pressure.
- Payment out to the same way as payment in, where possible. Payment methods: `features/payment-gateways-integration`; credit cards are forbidden for gambling in some countries.

## Protection of the players

- **Age and identity** are checked before the first stake, by an independent source and not only by a tick.
- **Limits** for deposit, loss, stake and time, asked for at registration. Lowering applies at once, raising only after a waiting time.
- **Exclusion** at once, for a time or forever, through the central register of the country (for example OASIS, GAMSTOP). It applies to all brands and ends all advertising. No function to win people back.
- Visible: time played, balance, loss in the session in **real money**; reminders with a real pause; way to help.
- Recognize signs of harm (rising stakes, chasing losses, night play, several deposits in a row) and react by a defined procedure with trained people. **These data are never used for advertising or for higher stakes.**
- **NEVER** use deceiving design: "almost won" more often than chance gives, celebration of a loss as a prize, false time pressure, hidden buttons for exclusion or payment, fast repeated playing, automatic play where it is forbidden.
- Location is checked at every session and stake, not only by the IP address if the licence demands more.

## Legal aspects

### Everywhere

- **Law of the player's country applies,** not only that of the company. A licence from one country (Malta, Curaçao) does not permit offers everywhere. Without a permit: block access, registration **and** payment.
- Offering without a licence is a **crime** in many countries, also for providers of technology, payment and advertising.
- **Money laundering:** knowledge of the customer, origin of the money, sanctions lists, politically exposed persons, reports of suspicion. Whoever is reported is **not** told. The responsible person decides, not an agent.
- **Advertising:** not to minors or excluded persons, no promise of income, required notices; responsibility for advertising partners as well.
- **App stores:** real money only with a licence for each country, blocking of other places, age limit, free download, **no payment through the store**, own application at the store.
- **Data:** gambling behaviour is sensitive and can reveal an illness. Automatic blocking of accounts: `security/data-protection`, *Rights of people*.
- Taxes on stakes or prizes differ by country and can be due from the operator.

### Standard cases by region

State in December 2026; check at the authority.

| Region | State | Also matters |
|---|---|---|
| **USA** | By state. Sports bets in many states, online casino only in a few. Federal laws on transmission between states and on payments in addition | Age usually 21. Exact place at **every** stake. Sweepstakes casinos forbidden in a growing number of states; prediction markets disputed |
| **EU** | No common law: **a licence for each country**, some with a monopoly | Germany: authority GGL, central registers for exclusion and limits, deposit limit usually 1,000 € a month, slots 1 € a round and at least 5 seconds. Loot boxes: Belgium treats them as gambling |
| **India** | **Online games with money are forbidden,** also those of skill (law of 2025, in force with its rules since 1 May 2026) | Advertising and payment for them are forbidden too. E-sport and social games are permitted and regulated |
| **China** | **Forbidden** except for the lotteries of the state; also offers from abroad to people in China. Macao and Hong Kong have their own law | Games need a permit; chances of loot boxes are published; time limits and real names for minors |
| **Middle East** | **Mostly forbidden and punishable.** Exception UAE: licence of the authority GCGRA, very few operators, only in emirates that permit it. Israel: only the operators named by law | Advertising and links can be punishable. Even imitation of a casino can be refused |
| **Russia** | Online casinos forbidden. Bets only through licensed bookmakers, with payment through the unified centre | Identification, register of excluded persons, strict limits for advertising |
| **Japan** | **Forbidden,** also playing at foreign casinos. Exceptions: public races, lotteries, football pools | Since 25 September 2025 offering such pages or apps and **leading to them by links** is forbidden too. Loot boxes: collecting parts for a prize (*complete gacha*) is forbidden, limits for prizes with purchases |
| **South Korea** | **Forbidden** except for operators named by law (sports bets of the state system, lotteries, races). Citizens are punished for playing abroad too | **Chances of loot boxes must be published** in the game since March 2024. Games with virtual casino: age limit and limits for spending |
| **Africa** | **South Africa:** sports bets with a licence of the province, online casino forbidden. **Nigeria:** matter of the single states since the judgment of 2024. **Kenya:** new law of 2025, regulations of 2026 partly stopped by a court. **Egypt:** online offers forbidden | Payment by mobile money makes stakes very easy: limits for small amounts too, and check of age against the identity document |

**Other countries:**

| Country | State |
|---|---|
| **United Kingdom** | Gambling Commission with technical standards (RTS). Online slots: highest stake 5 £, for ages 18 to 24 only 2 £. No automatic play. Tax on online casinos 40 % since April 2026 |
| **Brazil** | Licences since 2025, but a **provisional measure has forbidden online bets and casinos since 25 September 2026**: see upcoming changes |
| **Australia, New Zealand** | Australia: online casinos forbidden, bets with licence. New Zealand: licences for online casinos by a law in force since May 2026 |

### Upcoming changes

| From | Change |
|---|---|
| **March 2027 at the latest** | Brazil: the provisional measure loses its effect without the approval of the Congress; a permanent ban or a permission only for sports bets are being discussed |
| **10 July 2027** | EU: money laundering regulation (2024/1624): checks of customers from 2,000 € for gambling, cash at most 10,000 € |
| **In stages** | United Kingdom: financial risk checks, further rules for deposit limits: dates at the Gambling Commission |
| **Continuing** | USA: further states forbid sweepstakes casinos; prediction markets before the courts |

## Tests

- Simulation of the payout rate and distribution, statistical tests of the random generator, complete reconstruction of single rounds.
- Break of connection at every point, double click, two devices at once, limits exactly at the border, exclusion during a session.
- Blocked country, wrong age, excluded person: no way through registration, payment or an old session.
- **Independent examination by an accredited laboratory** (for example by GLI-19 or the standard of the authority) before starting and after changes. An agent does not replace it.
