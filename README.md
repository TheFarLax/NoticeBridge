# NoticeBridge
**Consensus-based multilingual public-notice review using GenLayer Intelligent Contracts.**

A translated public notice can silently change a deadline, eligibility rule or mandatory condition. NoticeBridge lets a publisher register a source notice, designate a separate translator, review aligned source/target clauses with GenLayer, and approve a translation only when all clauses preserve material meaning.

## Workflow
1. Publisher calls `register_notice(key, translator, source_language, clauses)` with 1–5 source clauses as a JSON array.
2. The designated translator calls `submit_translation(case_id, notice_id, target_language, clauses)`, with exactly one translated clause per source clause. Current language codes: en, hi, es, fr, bn.
3. Publisher calls `review_translation(case_id)`. Each validator independently compares the original and translated clause, considering deadlines, numbers, dates, requirements, eligibility, exceptions, negation and unsupported additions. Consensus compares the category, not prose or JSON validity alone.
4. All match → eligible; any material change → needs_revision; otherwise uncertainty → needs_review.
5. Publisher alone can call `approve_translation` for an eligible translation. A corrected translation requires a new case ID, preserving prior review history.
6. Read `get_notice`, `get_translation` and `info` without a wallet.

## Verify on StudioNet
- Chain ID: 61999
- [Contract explorer](https://explorer-studio.genlayer.com/address/0xf8cf376247d1e07b56dd6D734c805Cc33986b4C9)
- [Deployment transaction](https://explorer-studio.genlayer.com/tx/0x3af9ddae22b6b71398118c5bc11310140ca95e85bc5eabd5ba56d88841bcd597)
- See [STUDIONET.json](STUDIONET.json) for transaction status, readbacks, and exact deployed source SHA-256. A transaction hash alone is not proof of successful execution.

The demonstration uses a fictional library notice in English and Spanish. It does not verify that a notice originates from a government or other real public authority. Comparisons cover only the aligned clauses provided, not external documents or omitted source clauses. Publisher approval is an additional human-controlled gate, not a certified translation or legal review. Validators can disagree; failed consensus does not advance the state. All inputs are public: never submit sensitive information.

Source: [contracts/noticebridge.py](contracts/noticebridge.py). [GenLayer equivalence principle](https://docs.genlayer.com/developers/intelligent-contracts/equivalence-principle).

## Reproduce
Install Node.js 22+ and run `npm install`, then `npm run smoke`. This deploys a **new** contract on StudioNet and uses newly generated disposable funded test accounts. The script writes its result to `SMOKE_RESULT.json`, does not save or print private keys, and checks the chain ID and per-transaction test fee before writing. No mainnet funds are used. If StudioNet cannot finalize a transaction, the run stops without claiming success.

## Host-side regression checks
Run `python tests/test_logic.py -v` (Python 3.10+). Ten tests simulate independent leader/validator results and verify authorization, immutability, disagreement, uncertainty and approval gates. These are test doubles, not GenVM execution. The separate StudioNet evidence records real network results.

## Verified StudioNet results (27 December 2026)

All eight transactions finalized. The expected invalid approval produced a finalized execution error and left the rejected state unchanged. Both semantic review transactions had three agree votes and two idle, and neither used leader-only execution.

| Case | Final readback | Evidence |
|---|---|---|
| Positive review | `eligible` | [Finalized transaction](https://explorer-studio.genlayer.com/tx/0xb604ad27a7025e73c93e61df63cbfe88f2ad6148ada9d4ea4551308d35a861f4) |
| Owner approval | `approved` | [Finalized transaction](https://explorer-studio.genlayer.com/tx/0xabc747f10917ba5ac45ea65d4a87b7c8a2473c1a387f08649f3aa28b9eb277f3) |
| Negative review | `needs_revision` | [Finalized transaction](https://explorer-studio.genlayer.com/tx/0xfabb7bcff5489bb105a6db71bc58e0eebe76716a83d95133b688bded1c2b122b) |
| Invalid approval | `needs_revision` | [Finalized transaction](https://explorer-studio.genlayer.com/tx/0xfc96155b3ea61e3c88decdd6374843bcff5484e5fd7a535f1e9ed6b77ef8ff1c) |

Published contract source SHA-256: `bb449f469e0ce9ff095475f9ce41f5bc9cf6cd2065256e5045547faea1335d05`. The deployment transaction source and local code matched byte-for-byte.
