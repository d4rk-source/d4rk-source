# Alex Cipher — smart contract security

Smart contract security researcher in Kaunas, focused on **economic and money-flow flaws that drain audited protocols** — the bugs that pass a code review but break when you follow the money.

🔎 **Open to DeFi security work** — audits, scoped economic/mechanism reviews, and Foundry test-suite / invariant development.

## Featured — ERC-4626 vault audit walkthrough
**[Walkthrough of auditing a custom ERC-4626 vault](https://github.com/d4rk-source/Walkthrough-of-auditing-a-custom-ERC-4626-vault)** — a full teardown of a vault I'd never seen: threat model, money-flow map, manual review, a Foundry PoC for every finding, and the audit report. It's how I work through a protocol start to finish — this one's a vault; the same approach runs on lending and yield.

## How I work
I follow the money. Most protocols that get drained were audited first — the code passed, but the economics didn't. I trace how funds move through a protocol, where the accounting can be bent, and how a design choice turns into someone's payday. Vaults, lending, yield — anything that holds and moves pooled money. Manual review, invariant and fuzz testing, and exploit PoCs — mostly in Foundry.

## Track record
- **Critical** finding — BulkSender
- **Medium** finding — Megapot (Code4rena)
- Private audits — KoinArcade, BulkSender
- Responsible disclosures — Fableborne, Apeiron, MoTZ (Ronin ecosystem)

## Projects
- **Never-Poor-Again** — deliberately vulnerable DeFi protocol with a full Foundry exploit suite (public CTF)
- **Two-Chain-Bridge-Lab** — cross-chain token bridging lab
- **DiceFate**, **StakeKarting** — on-chain games (Solidity)

## Tools
Solidity · Foundry · Python · Bash · Slither · Arch Linux

## Reach me
- Site — [alexcipher.xyz](https://alexcipher.xyz)
- Code4rena — [@Alex_Cipher](https://code4rena.com/@Alex_Cipher)
- X — [@_AlexCipher](https://x.com/_AlexCipher)
- Email — adamas.vensl@gmail.com

Got a protocol with real money logic — a vault, a lending market, a yield strategy? If you want someone who'll actually chase how it breaks, reach out.
