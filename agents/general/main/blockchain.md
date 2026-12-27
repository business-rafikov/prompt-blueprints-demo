# Blockchain

Only for projects that use a blockchain, tokens or smart contracts.

## Is it needed?

- **Usually not.** If one organization controls the data, if it must be changed or deleted, or if large amounts are read quickly, use a database. For proof against manipulation, signed entries linked by hashes, a storage that cannot be changed, or the ledger functions of a database are usually sufficient. (Amazon QLDB has been discontinued.)
- A reason exists if several parties who do not trust each other must write to the same register without a central operator. The user decides; record it in `decisions`.
- **Before the first line of code** the user clarifies the law: tokens, exchange and custody of crypto-assets are regulated (in the EU by Regulation 2023/1114, MiCA, whose transition periods ended in July 2026), as are taxes and money laundering. An agent gives no legal or investment advice and does not publish or sell a token.

## Design

- Decide and record: public or restricted; existing network or own (own only with strong reasons); how agreement is reached; who may change the software; costs per transaction.
- **NEVER** put personal data on a chain, not encrypted or as a plain hash either: it cannot be deleted. Addresses can be personal data too. See the EDPB Guidelines 02/2025.
- Only what must be proven is on the chain; everything else is outside, with a reference.
- A block can be replaced: an entry counts as final only after the number of confirmations that fits the network. Show the state honestly.
- Plan for: failure or splitting of the network, growing size, rising fees, failure of the provider of access (use at least two).

## Smart contracts

- **MUST:** OWASP Smart Contract Top 10 (`main/standards`), the [security guide of Ethereum](https://ethereum.org/developers/docs/smart-contracts/security/) and the [security considerations of Solidity](https://docs.soliditylang.org/en/latest/security-considerations.html), or the equivalents of the network.
- Audited standard components (OpenZeppelin) from published versions, not copied or changed. Newest suitable compiler, fixed version, warnings are errors.
- First check, then change own state, then call others. Protection against re-entry. Payments are collected by the receiver. Check results of calls.
- Never `tx.origin` for rights. No secrets and no randomness from the chain itself: everything is visible and can be influenced.
- Prices from an independent source with protection against manipulation, never the momentary price of one exchange. Data from outside can be wrong or missing.
- No loops without a limit. Emergency stop, limits for amounts, and changes only after a waiting time.
- Rights of administrators belong to several keys (multisig) with a delay, never to one.
- Changeable contracts: check the layout of storage before every update.

## Keys

- **NEVER** ask for, display, store or commit private keys or recovery words, not for test networks either if the same key is used elsewhere. Keys of the project are in hardware or a key management service.
- Before signing, the user sees in plain words what is signed (EIP-712). No unlimited permissions for tokens.

## Tests and release

- Unit tests, tests of rules with random input (fuzzing, invariants), static analysis (Slither), tests on a copy of the main network, then a test network for some weeks.
- An independent audit before real money, and again after changes. An audit by an agent does not replace it.
- Putting a contract on a main network, and every transaction with real value, is done by the user.
- Libraries: viem or ethers. `web3.js` has been discontinued.
- Monitoring of events, unusual amounts and changes of rights, with a tested plan for emergencies.
