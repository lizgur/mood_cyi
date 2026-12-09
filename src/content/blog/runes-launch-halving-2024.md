---
title: "When Did Runes Launch? Block 840,000 and the April 2024 Halving"
meta_title: "When Did Runes Launch? Block 840,000, 20 April 2024 | MOOD"
description: "Runes went live at Bitcoin block 840,000, the fourth halving, on 20 April 2024 at 00:09 UTC. The code, rune #0, the first etchings and the fee spike."
date: "2026-12-09"
author: "Vlad"
image: "/images/metaimage.png"
draft: false
categories:
  - "History"
tags:
  - "Bitcoin"
  - "History"
  - "when did runes launch"
  - "runes launch date"
  - "bitcoin runes protocol"
  - "block 840000"
  - "2024 bitcoin halving"
  - "fourth bitcoin halving"
  - "first rune etched"
  - "uncommon goods rune"
  - "dog go to the moon rune number 3"
  - "casey rodarmor runes"
  - "runestone op_return"
  - "halving block fees"
faq_section_title: "Runes launch: quick facts"
faqs:
  - title: "When did Runes launch?"
    content: "At Bitcoin block 840,000, timestamped 20 April 2024 at 00:09:27 UTC (our conversion), mined by ViaBTC.[^1] The specification says: \"The Runes protocol activates on block 840,000.\"[^8]"
  - title: "Why did Runes launch at the halving?"
    content: "ord sets the mainnet activation height as four halving intervals, `SUBSIDY_HALVING_INTERVAL * 4`, which is 840,000 (our arithmetic). That's the fourth halving.[^5][^4]"
  - title: "What was the first rune?"
    content: "Rune #0 is UNCOMMON•GOODS (ID 1:0). It's built into ord's index rather than etched.[^6][^18] The first rune etched on-chain is #1, Z•Z•Z•Z•Z•FEHU•Z•Z•Z•Z•Z, in transaction 1 of block 840,000.[^19][^2]"
  - title: "What rune number is DOG•GO•TO•THE•MOON?"
    content: "Number 3, ID 840000:3, etched in the third transaction of block 840,000.[^21]"
  - title: "Did the halving block have record fees?"
    content: "In dollars, by the reports of the time. In BTC, no: block 840,000 paid 37.63 BTC, while block 409,008 in 2016 paid 291.53 BTC.[^1][^30][^26]"
  - title: "Are Runes part of Bitcoin's consensus rules?"
    content: "No. Runestones are ordinary OP_RETURN outputs to Bitcoin nodes. Rune balances come from software like ord reading the chain.[^7][^8]"
after_faq: |
  ## Sources

  1. <span id="source-1"></span>mempool.space, [block 840,000](https://mempool.space/block/0000000000000000000320283a032748cef8227873ff4872689bf23f1cda83a5) (hash 0000000000000000000320283a032748cef8227873ff4872689bf23f1cda83a5; timestamp 1713571767 = 2024-04-20 00:09:27 UTC; pool ViaBTC; coinbase "/ViaBTC/Mined by buzz120/"; 3,050 transactions; size 2,325,617 bytes; weight 3,993,281; total fees 3,762,561,499 sats; reward 4,075,061,499 sats; median fee 200 sat/vB; fee range top 3,604,819 sat/vB; fee percentile top 799,987,800 sats); API: [https://mempool.space/api/v1/block/0000000000000000000320283a032748cef8227873ff4872689bf23f1cda83a5](https://mempool.space/api/v1/block/0000000000000000000320283a032748cef8227873ff4872689bf23f1cda83a5)
  2. <span id="source-2"></span>mempool.space, [raw block 840,000](https://mempool.space/api/block/0000000000000000000320283a032748cef8227873ff4872689bf23f1cda83a5/raw), parsed by us (3,050 transactions; 2,004 with an OP_RETURN + OP_13 runestone; 755 with the etching flag set, before any validity checks; 1,196 minting rune ID 1:0; transactions 1–3 etch Z•Z•Z•Z•Z•FEHU•Z•Z•Z•Z•Z, DECENTRALIZED and DOG•GO•TO•THE•MOON)
  3. <span id="source-3"></span>Bitcoin Core, [src/validation.cpp](https://github.com/bitcoin/bitcoin/blob/master/src/validation.cpp), GetBlockSubsidy ("CAmount nSubsidy = 50 * COIN"; "Subsidy is cut in half every 210,000 blocks which will occur approximately every 4 years")
  4. <span id="source-4"></span>Bitcoin Core, [src/kernel/chainparams.cpp](https://github.com/bitcoin/bitcoin/blob/master/src/kernel/chainparams.cpp) (mainnet "consensus.nSubsidyHalvingInterval = 210000")
  5. <span id="source-5"></span>ord, [crates/ordinals/src/rune.rs](https://github.com/ordinals/ord/blob/master/crates/ordinals/src/rune.rs) at commit 7fb5ed2 (first_rune_height: SUBSIDY_HALVING_INTERVAL × 4 for Network::Bitcoin, × 12 testnet, × 0 regtest/signet; UNLOCK_INTERVAL = SUBSIDY_HALVING_INTERVAL / 12)
  6. <span id="source-6"></span>ord, [src/index.rs](https://github.com/ordinals/ord/blob/master/src/index.rs) at commit 7fb5ed2 (mainnet runes index seeded with Rune(2055900680524219742), `RuneId { block: 1, tx: 0 }`, number 0, spacers 128, symbol U+29C9, amount 1, cap u128::MAX, height SUBSIDY_HALVING_INTERVAL × 4 to × 5)
  7. <span id="source-7"></span>Ordinal Theory Handbook, ["Runes"](https://docs.ordinals.com/runes.html)
  8. <span id="source-8"></span>Ordinal Theory Handbook, ["Specification"](https://docs.ordinals.com/runes/specification.html) (runes; "The Runes protocol activates on block 840,000. Runestones in earlier blocks are ignored."; name unlocking every 17,500 blocks; commitment with six confirmations; "strongly encouraged to use ord itself")
  9. <span id="source-9"></span>Casey Rodarmor, ["Runes,"](https://rodarmor.com/blog/runes/) Casey Rodarmor's Blog, dated 9.25.2023
  10. <span id="source-10"></span>ord [CHANGELOG.md](https://github.com/ordinals/ord/blob/master/CHANGELOG.md) (0.16.0 2024-03-11 incl. #3236; 0.17.0 2024-03-31 incl. #3426; 0.18.0 2024-04-10; 0.18.2 2024-04-17 incl. #3523; 0.18.3 2024-04-19)
  11. <span id="source-11"></span>GitHub, ordinals/ord pull request [#3236](https://github.com/ordinals/ord/pull/3236), "Enable indexing runes on mainnet," merged 2024-03-07T19:03:44Z
  12. <span id="source-12"></span>GitHub, ord release [0.16.0](https://github.com/ordinals/ord/releases/tag/0.16.0), published 2024-03-11T20:46:01Z
  13. <span id="source-13"></span>GitHub, ordinals/ord pull request [#3426](https://github.com/ordinals/ord/pull/3426), "Seed index with genesis rune," merged 2024-03-31T19:08:02Z
  14. <span id="source-14"></span>GitHub, ord release [0.17.0](https://github.com/ordinals/ord/releases/tag/0.17.0), published 2024-03-31T20:55:01Z
  15. <span id="source-15"></span>GitHub, ord release [0.18.0](https://github.com/ordinals/ord/releases/tag/0.18.0), created 2024-04-11T04:07:12Z, published 2024-04-11T04:11:15Z
  16. <span id="source-16"></span>GitHub, ordinals/ord pull request [#3523](https://github.com/ordinals/ord/pull/3523), "Forbid etching below rune activation height," merged 2024-04-11T21:02:28Z
  17. <span id="source-17"></span>GitHub, ord release [0.18.3](https://github.com/ordinals/ord/releases/tag/0.18.3), published 2024-04-19T22:05:48Z
  18. <span id="source-18"></span>ordinals.com, rune [UNCOMMON•GOODS](https://ordinals.com/rune/UNCOMMON•GOODS) (number 0; id 1:0; etching block 1; mint start 840000, end 1050000; amount 1 ⧉; premine 0) (fetched via WebFetch; curl got a 403); [runes list](https://ordinals.com/runes)
  19. <span id="source-19"></span>ordinals.com, rune [Z•Z•Z•Z•Z•FEHU•Z•Z•Z•Z•Z](https://ordinals.com/rune/Z•Z•Z•Z•Z•FEHU•Z•Z•Z•Z•Z) (number 1; id 840000:1; timestamp 2024-04-20 00:09:27 UTC; premine 99%; cap 1,111,111) (via WebFetch)
  20. <span id="source-20"></span>ordinals.com, rune [DECENTRALIZED](https://ordinals.com/rune/DECENTRALIZED) (number 2; id 840000:2; premine 100%) (via WebFetch)
  21. <span id="source-21"></span>ordinals.com, rune [DOG•GO•TO•THE•MOON](https://ordinals.com/rune/DOG•GO•TO•THE•MOON) (number 3; id 840000:3; premine 100%; divisibility 5) (via WebFetch)
  22. <span id="source-22"></span>mempool.space, [transaction 2bb85f4b…](https://mempool.space/tx/2bb85f4b004be6da54f766c17c1e855187327112c231ef2ff35ebad0ea67c69e) (fee 673,200,000 sats; weight 747)
  23. <span id="source-23"></span>mempool.space, [transaction 152b928e…](https://mempool.space/tx/152b928e97bb9e874da1bd4abdf766ae0cdc7a2f260dad5542967cb414c58489) (fee 799,987,800 sats)
  24. <span id="source-24"></span>mempool.space, [transaction e7913408…](https://mempool.space/tx/e79134080a83fe3e0e06ed6990c5a9b63b362313341745707a2bff7d788a1375) (fee 290,773,010 sats; confirmed in block 840,000)
  25. <span id="source-25"></span>mempool.space API, blocks 839,985–839,999 and 840,000–840,014 (timestamps, pools, transaction counts, total fees, median fee rates): [https://mempool.space/api/v1/blocks/839999](https://mempool.space/api/v1/blocks/839999) and [https://mempool.space/api/v1/blocks/840014](https://mempool.space/api/v1/blocks/840014)
  26. <span id="source-26"></span>Jamie Crawley and Sam Reynolds, ["The Bitcoin Halving Is Here, and With It a Giant Surge in Transaction Fees,"](https://web.archive.org/web/20260805102354/https://www.coindesk.com/tech/2024/04/20/bitcoin-blockchain-has-fourth-halving-in-15-year-history-in-show-of-monetary-policy-set-by-code) CoinDesk, published Apr 20, 2024, 00:16 UTC (Apr 19, 8:16 p.m. EDT), Internet Archive capture 20260805102354 (live page returned 429)
  27. <span id="source-27"></span>Daniel Kuhn, ["Runes Protocol Launches on Bitcoin, Sending Fees Soaring as Users Rush to Mint Tokens,"](https://web.archive.org/web/20260624140706/https://www.coindesk.com/markets/2024/04/20/runes-protocol-launches-on-bitcoin-sending-fees-soaring-as-users-rush-to-mint-tokens) CoinDesk, published Apr 20, 2024, 1:35 a.m. (UTC per the archive rendering), Internet Archive capture 20260624140706 (live page returned 429)
  28. <span id="source-28"></span>Bradley Keoun, ["Bitcoin Miners Reap Windfall as 'Runes' Debut Sends Transaction Fees to Record Highs,"](https://web.archive.org/web/20261021055116/https://www.coindesk.com/tech/2024/04/21/bitcoin-miners-reap-windfall-as-runes-debut-sends-transaction-fees-to-record-highs) CoinDesk, published Apr 21, 2024, Internet Archive capture 20261021055116 (live page returned 429)
  29. <span id="source-29"></span>Tom Mitchelhill, ["Bitcoin users spend record $2.4M in fees on halving block,"](https://cointelegraph.com/news/bitcoin-halving-users-spend-record-millions-block-space-runes-rare-satoshis) Cointelegraph, published 2024-04-20T03:12:15Z
  30. <span id="source-30"></span>mempool.space, [block 409,008](https://mempool.space/block/0000000000000000042450ad2be4f2b6439ed39f70716a7575440d462cf165d9) (hash 0000000000000000042450ad2be4f2b6439ed39f70716a7575440d462cf165d9; timestamp 2016-04-26 14:15:22 UTC; BitClub; total fees 291.53275103 BTC; largest fee 29,124,090,000 sats)
  31. <span id="source-31"></span>Casey Rodarmor, ["Ordinal Theory,"](https://rodarmor.com/blog/ordinal-theory/) Casey Rodarmor's Blog, dated 7.21.2022 ("epic: The first sat of each halving epoch")
  32. <span id="source-32"></span>mempool.space, [block 420,000](https://mempool.space/block/000000000000000002cce816c0ab2c5c269cb081896b7dcb34b8422d6b74ffa1) (hash 000000000000000002cce816c0ab2c5c269cb081896b7dcb34b8422d6b74ffa1; timestamp 2016-07-09 16:46:13 UTC; F2Pool)
  33. <span id="source-33"></span>mempool.space, [block 630,000](https://mempool.space/block/000000000000000000024bead8df69990852c202db0e0097c1a12ea637d7e96d) (hash 000000000000000000024bead8df69990852c202db0e0097c1a12ea637d7e96d; timestamp 2020-05-11 19:23:43 UTC; AntPool)
  34. <span id="source-34"></span>mempool.space, [block 839,999](https://mempool.space/block/0000000000000000000172014ba58d66455762add0512355ad651207918494ab) (hash 0000000000000000000172014ba58d66455762add0512355ad651207918494ab; timestamp 1713571533 = 2024-04-20 00:05:33 UTC; SBI Crypto; fees 104,455,386 sats; reward 729,455,386 sats; median 90 sat/vB)
  35. <span id="source-35"></span>mempool.space API, [chain tip height 979,384](https://mempool.space/api/blocks/tip/height) (fetched 2026-12-09)
---

**Runes launched at Bitcoin block 840,000, the block that carried out the fourth halving. mempool.space records its timestamp as 1713571767, which is Saturday 20 April 2024 at 00:09:27 UTC (our conversion). ViaBTC mined it.[^1] The launch height wasn't a coincidence. ord, the software that defines Runes, sets the mainnet activation height as four halving intervals: `SUBSIDY_HALVING_INTERVAL * 4`, or 840,000 (our arithmetic).[^5] The protocol's own specification says: "The Runes protocol activates on block 840,000. Runestones in earlier blocks are ignored."[^8] The block subsidy fell from 6.25 to 3.125 BTC, and the same block paid 37.63 BTC in fees.[^1][^3]**


![Plain typographic illustration of a protocol launch](/images/metaimage.png)

## The Runes launch at a glance

| Fact | Value | Source |
|---|---|---|
| Launch block | 840,000, hash 0000…1cda83a5 | mempool.space[^1] |
| Time | 20 Apr 2024, 00:09:27 UTC (block timestamp, our conversion) | mempool.space[^1] |
| Miner | ViaBTC; coinbase tag "/ViaBTC/Mined by buzz120/" | mempool.space[^1] |
| Why that height | ord: first rune height = halving interval × 4 | ord source[^5] |
| Subsidy | 3.125 BTC (was 6.25); 840,000 ÷ 210,000 = 4 halvings (our arithmetic) | Bitcoin Core[^3][^4] |
| Fees in the block | 37.62561499 BTC; total reward 40.75061499 BTC | mempool.space[^1] |
| Rune #0 | UNCOMMON•GOODS, ID 1:0, written into ord's code rather than etched | ord source,[^6] ordinals.com[^18] |
| First etched runes | #1 Z•Z•Z•Z•Z•FEHU•Z•Z•Z•Z•Z, #2 DECENTRALIZED, #3 DOG•GO•TO•THE•MOON, transactions 1–3 of block 840,000 | ordinals.com,[^19][^20][^21] our parse[^2] |
| Proposed in | "Runes," Casey Rodarmor's blog post dated 25 Sep 2023 | Rodarmor[^9] |
| ord release before the halving | 0.18.3, published 19 Apr 2024 | GitHub[^17] |

## What Runes are, in plain words

Runes is a way to create tokens directly on Bitcoin. The Ordinal Theory Handbook puts it like this: "Runes allow Bitcoin transactions to etch, mint, and transfer Bitcoin-native digital commodities." It contrasts them with inscriptions: "Whereas every inscription is unique, every unit of a rune is the same. They are interchangeable tokens."[^7]

Three verbs do the work:

- **Etch.** Create a new rune and fix its properties: a name, its divisibility, an optional symbol, an optional premine for the creator, and optional terms for an open mint. The handbook says that once set, "these properties are immutable, even to its etcher."[^7]
- **Mint.** While a rune's mint is open, anyone can make a transaction that "creates a fixed amount of new units of that rune."[^7]
- **Transfer.** Rune balances live in ordinary Bitcoin outputs and move with them. Instructions called edicts say which output gets how much.[^7]

The messages that carry these instructions are called runestones. Per the handbook, "A runestone output's script pubkey begins with an OP_RETURN, followed by OP_13, followed by zero or more data pushes," and "A transaction may have at most one runestone."[^7] Runes get IDs made of the etching block and the transaction's position inside it, written `BLOCK:TX`.[^7] That's why the first runes etched on Bitcoin have IDs starting with 840000.

Runes are not part of Bitcoin's consensus rules. To a node, a runestone is just an OP_RETURN output; balances come from software reading the chain, and the spec says services "are strongly encouraged to use ord itself."[^8] So "Runes launched at 840,000" means ord began counting runestones there, not that Bitcoin changed — unlike the soft forks in our [SegWit](https://moodcyi.com/blog/segwit-activation-2017) and [Taproot](https://moodcyi.com/blog/taproot-activation-2021) posts.

## From a blog post in 2023 to a protocol

Runes started as a blog post. On 25 September 2023, Casey Rodarmor, who created Ordinals (our [Ordinals launch post](https://moodcyi.com/blog/ordinals-inscriptions-2023) covers that), published "Runes." It opens with doubt:

> "I'm not sure creating a new fungible token protocol for Bitcoin is a good idea. Fungible tokens are 99.9% scams and memes."[^9]

He went on to argue that a good protocol "might bring significant transaction fee revenue, developer mindshare, and users to Bitcoin," and that one with "a small on-chain footprint" that "encouraged responsible UTXO management" might be "harm reduction compared to existing protocols," naming BRC-20 as one that "has the undesirable consequence of UTXO proliferation."[^9] He compared BRC-20, RGB, Counterparty, Omni Layer and Taproot Assets, then proposed his own, "called 'runes', because it sounds cool."[^9]

His closing section, "Hand Wringing," asks: "Should such a thing exist? I don't know."[^9] We quote the author's own framing, not to take a side; whether Runes are good for Bitcoin is still argued about.

**What changed between the post and the launch.** The 2023 design isn't the one that went live. Two differences you can check in the sources:

- **The marker.** The 2023 post says a protocol message is an output whose script "contains an OP_RETURN followed by a data push of the ASCII uppercase letter R."[^9] The live handbook says OP_RETURN followed by **OP_13**.[^7]
- **Names.** The 2023 post used a base-26 "SYMBOL" and admitted "No attempt is made to avoid symbol squatting." It suggested one fix: only allow "symbols above a certain length, with that length decreasing over time."[^9] That idea did ship. The specification says that at launch "all rune names of length thirteen and longer" were unlocked, and "every 17,500 block period, the next shortest length of rune names is continuously unlocked," down to one-letter names "between block 1,032,500 and block 1,050,000."[^8] In ord's code the interval is `SUBSIDY_HALVING_INTERVAL / 12`, which is 210,000 ÷ 12 = 17,500 (our arithmetic).[^5] The spec also added a commitment rule against front-running: an etching of a chosen name must commit to it in an input "where the output being spent has at least six confirmations."[^8]

So the 2023 post is the idea; the rules are the spec and ord's code, and the spec says that if they diverge because of a bug, "this document will be amended to agree with ord's actual behavior."[^8]

## Why block 840,000: the halving math

Bitcoin's block subsidy halves every 210,000 blocks. Bitcoin Core's mainnet parameters set `consensus.nSubsidyHalvingInterval = 210000`.[^4] The subsidy function starts at `50 * COIN`, works out `halvings = nHeight / consensusParams.nSubsidyHalvingInterval`, and shifts the subsidy right by that many places. Its comment reads: "Subsidy is cut in half every 210,000 blocks which will occur approximately every 4 years."[^3]

Here is our arithmetic for block 840,000. 840,000 ÷ 210,000 = 4, so the subsidy is 50 BTC halved four times, which is 3.125 BTC. Block 839,999 was the last block at 6.25 BTC. That was the fourth halving:

| Halving | Block | Date (UTC) | Subsidy after | Source |
|---|---|---|---|---|
| 1st | 210,000 | 28 Nov 2012 | 25 BTC | our [2012 halving post](https://moodcyi.com/blog/first-bitcoin-halving-2012) |
| 2nd | 420,000 | 9 Jul 2016, 16:46:13 | 12.5 BTC | mempool.space[^32] |
| 3rd | 630,000 | 11 May 2020, 19:23:43 | 6.25 BTC | mempool.space[^33] |
| 4th | 840,000 | 20 Apr 2024, 00:09:27 | 3.125 BTC | mempool.space[^1] |

(Dates are block timestamps, our conversions. Subsidies are our arithmetic from Bitcoin Core's subsidy function.[^3])

The chain agrees. mempool.space lists block 839,999 (SBI Crypto, 00:05:33 UTC) with 1.04455386 BTC in fees and a total reward of 7.29455386 BTC, which is 6.25 BTC plus fees. Block 840,000 has 37.62561499 BTC in fees and a reward of 40.75061499 BTC, which is 3.125 BTC plus fees (our arithmetic).[^34][^1]

ord ties Runes to this schedule in code. In `crates/ordinals/src/rune.rs`, `first_rune_height` returns `SUBSIDY_HALVING_INTERVAL` times a per-network multiplier, and the multiplier for `Network::Bitcoin` is `4`.[^5] Testnet uses 12, and regtest and signet use 0.[^5] So the launch height is the fourth halving by construction, not by luck.

A second reason the block drew attention comes from Ordinals. Rodarmor's "Ordinal Theory" (2022) defines an "epic" sat as "The first sat of each halving epoch."[^31] By our arithmetic that's sat 1,968,750,000,000,000, in block 840,000's coinbase. CoinDesk reported miners "competing actively for the block" because of it.[^26] We make no claim about who holds it or what it's worth.

## Getting ord ready: the release trail

ord's changelog and GitHub show how the software got to launch day:[^10]

- **7 Mar 2024:** pull request #3236, "Enable indexing runes on mainnet," merged at 19:03:44 UTC.[^11] It shipped in **ord 0.16.0**, published 11 Mar 2024.[^10][^12]
- **31 Mar 2024:** pull request #3426, "Seed index with genesis rune," merged at 19:08:02 UTC.[^13] It shipped in **ord 0.17.0**, published the same day.[^10][^14] That's the change that writes UNCOMMON•GOODS into the index (more below).
- **11 Apr 2024:** **ord 0.18.0** published at 04:11:15 UTC. Its notes include "Check etching commit confirmations correctly" and "Add etching turbo flag."[^15] The same day, pull request #3523, "Forbid etching below rune activation height," was merged.[^16]
- **19 Apr 2024:** **ord 0.18.3** published at 22:05:48 UTC, about two hours before block 840,000 (our arithmetic). Its notes include "Check rune minimum at height before sending."[^17]

**A small date mismatch:** ord's CHANGELOG dates 0.18.0 "2024-04-10"; GitHub shows it published 11 April 2024 UTC.[^10][^15] Note too that no single release "turned on" Runes: the height was already in the code and mainnet indexing existed since 0.16.0.[^5][^11] At 840,000, runestones simply started to count.

## Block 840,000 itself

These are the raw facts of the block, from mempool.space:[^1]

- **Hash:** 0000000000000000000320283a032748cef8227873ff4872689bf23f1cda83a5
- **Timestamp:** 1713571767, which is 20 Apr 2024, 00:09:27 UTC (our conversion). That's 3 minutes 54 seconds after block 839,999 (our arithmetic).[^34]
- **Pool:** ViaBTC. The coinbase script contains the text "/ViaBTC/Mined by buzz120/".
- **Transactions:** 3,050. **Size:** 2,325,617 bytes. **Weight:** 3,993,281, which is 99.83% of the 4,000,000 limit (our arithmetic).
- **Fees:** 37.62561499 BTC. **Median fee rate:** 200 sat/vB. **Total reward:** 40.75061499 BTC, all to one coinbase output.

For context, mempool.space puts the median fee rate of block 839,999 at 90 sat/vB.[^34] Of 3,050 transactions in block 840,000, our parse of the raw block found 2,004 with a runestone (an OP_RETURN followed by OP_13), which is 65.7%.[^2]

## Rune #0: UNCOMMON•GOODS

The first rune in the ordering wasn't etched by anyone. It's written into ord. When ord builds a runes index on mainnet, `src/index.rs` inserts a rune with ID `RuneId { block: 1, tx: 0 }`, number `0`, an all-zero etching txid, symbol `'\u{29C9}'` (⧉), divisibility 0, no premine, and open mint terms: `amount: Some(1)`, `cap: Some(u128::MAX)`, and a height window from `SUBSIDY_HALVING_INTERVAL * 4` to `SUBSIDY_HALVING_INTERVAL * 5`.[^6] The stored name is `Rune(2055900680524219742)` with spacer bits `128`. Decoding it with the spec's base-26 scheme gives UNCOMMONGOODS, and spacer bit 7 adds a bullet after the eighth letter: UNCOMMON•GOODS (our decode).[^6][^8] The handbook uses the same name as its example: "UNCOMMONGOODS might be etched as UNCOMMON•GOODS."[^7]

ordinals.com, the explorer run on ord, agrees. It lists UNCOMMON•GOODS as number 0, ID 1:0, etching block 1, timestamp "1970-01-01 00:00:00 UTC," mint start 840000, end 1050000, amount 1 ⧉, and premine 0.[^18]

So, in plain words: anyone could mint one unit of UNCOMMON•GOODS per transaction from block 840,000 until just before block 1,050,000, which is the fifth halving (5 × 210,000, our arithmetic). Its mint window covers exactly one halving epoch. Our parse found 1,196 runestones in block 840,000 that mint ID 1:0.[^2] CoinDesk wrote that night that "The first Runes project to mint was Rodamor's own UNCOMMON•GOODS project" (CoinDesk's spelling of the name).[^27]

## The first etched runes

Transactions 1, 2 and 3 of block 840,000, the first three after the coinbase, each etch a rune. ordinals.com numbers them 1, 2 and 3. Our own decode of the raw block finds the same names in the same positions:[^19][^20][^21][^2]

| No. | Rune | ID | Etching tx | Fee paid (mempool.space) |
|---|---|---|---|---|
| 0 | UNCOMMON•GOODS ⧉ | 1:0 | none (built into ord) | none |
| 1 | Z•Z•Z•Z•Z•FEHU•Z•Z•Z•Z•Z ᚠ | 840000:1 | 2bb85f4b… | 6.732 BTC[^22] |
| 2 | DECENTRALIZED ⚡ | 840000:2 | 152b928e… | 7.999878 BTC[^23] |
| 3 | DOG•GO•TO•THE•MOON 🐕 | 840000:3 | e7913408… | 2.9077301 BTC[^24] |

Some details from the sources:

- **#1, Z•Z•Z•Z•Z•FEHU•Z•Z•Z•Z•Z.** ordinals.com shows a premine of 110,000,000 ᚠ (99%), an open mint capped at 1,111,111 mints that's now closed, and symbol ᚠ.[^19] Its transaction paid a fee rate of about 3,604,819 sat/vB (our arithmetic: fee ÷ (weight ÷ 4)), which is the top of mempool.space's fee range for the block.[^22][^1]
- **#2, DECENTRALIZED.** It was a 100% premine of 21,000,000,000 ⚡ with no open mint.[^20] Its fee of 7.999878 BTC is the largest single fee in the block. It matches the top of mempool.space's fee percentiles, 799,987,800 sats.[^23][^1]
- **#3, DOG•GO•TO•THE•MOON.** It was a 100% premine of 100,000,000,000 🐕 with divisibility 5 and no open mint.[^21] CoinDesk called it "Leonidas's DOG•GO•TO•THE•MOON token" and said it "has the honor of being 'Rune Number 3.'"[^27] Who etched it is CoinDesk's attribution. We haven't checked it.

By our arithmetic, these three transactions paid 17.6396081 BTC together, about 46.9% of all fees in block 840,000.[^22][^23][^24][^1] Being early cost real money, and the fee market priced the top three slots of the block very high.

**How many runes were etched in block 840,000?** No official number here. Our parse found 755 runestones with the etching flag set,[^2] but we didn't check commitments or cenotaphs, so that's attempts, not valid runes. CoinDesk reported that "Less than an hour after the launch, 853 of the runes had already been etched, according to the website runealpha.xyz."[^26] The next day it cited RuneAlpha again: "as of April 21 some 4,923 runes had already been etched."[^28] Those are RuneAlpha's counts as reported by CoinDesk, and we haven't checked them.

## The fee spike, block by block

The fee numbers are on-chain, so we checked them ourselves. Here are total fees per block from mempool.space, in BTC:[^25]

| Block | Time (UTC) | Pool | Txs | Fees (BTC) | Median sat/vB |
|---|---|---|---|---|---|
| 839,997 | 19 Apr 23:58:04 | AntPool | 2,633 | 1.18 | 98 |
| 839,998 | 19 Apr 23:58:42 | Foundry USA | 2,254 | 0.86 | 85 |
| 839,999 | 20 Apr 00:05:33 | SBI Crypto | 2,328 | 1.04 | 90 |
| **840,000** | **20 Apr 00:09:27** | **ViaBTC** | **3,050** | **37.63** | **200** |
| 840,001 | 00:10:54 | Braiins Pool | 2,823 | 4.49 | 100 |
| 840,002 | 00:17:08 | Foundry USA | 4,216 | 6.99 | 553 |
| 840,003 | 00:23:53 | AntPool | 5,288 | 16.07 | 1,476 |
| 840,004 | 00:33:22 | AntPool | 5,328 | 24.01 | 2,286 |
| 840,005 | 01:00:06 | AntPool | 5,136 | 29.82 | 2,892 |
| 840,006 | 01:07:55 | Poolin | 4,837 | 23.16 | 2,205 |

(Times are block timestamps, our conversions. Fees rounded to two decimals.)

Our arithmetic: in the 15 blocks before the halving (839,985–839,999), fees ranged from 0.70 to 2.48 BTC per block. Every one of the 15 blocks from 840,000 to 840,014 paid more than the new 3.125 BTC subsidy in fees alone, and together they paid 279.27 BTC.[^25]

The coverage at the time matched this. CoinDesk's halving report (Jamie Crawley and Sam Reynolds) said the halving "took place at 00:09 UTC on Saturday when the 840,000th block was added," that the block "saw a record-high 37.6 BTC fee," and that "Several of the ensuing blocks also came with more than $1 million of fees."[^26] It quoted developer Jimmy Song on a livestream hosted by Tone Vays: "We've not had anything like this in the history of Bitcoin... We're stressing the network in a different way."[^26] It also reported a post-halving median of "1,805 sats/vByte," versus "closer to 100 sats/vByte" on 19 April. That's consistent with the medians above, but we didn't match its exact figure or the moment it was measured.[^26]

The next day, CoinDesk's Bradley Keoun wrote that the "simultaneous launch of Casey Rodarmor's new Runes protocol" had caused "massive network congestion, sending transaction fees to record levels." He cited BitInfoCharts and YCharts for record average fees and miner revenue on 20 April (UTC), in dollar terms.[^28] Cointelegraph (Tom Mitchelhill) called block 840,000 "the most expensive block ever mined in Bitcoin's history."[^29] We leave out the dollar figures. They depend on the exchange rate, and this post is about the chain.

![Bar graphic of total fees per block from 839,995 to 840,014: about 1 BTC per block before the halving, 37.63 BTC in block 840,000, then 4.49 to 29.82 BTC per block in the following two hours, against a 3.125 BTC subsidy line, recreated as typography](/images/blog/runes-launch-halving-2024-fees.svg)

## Discrepancies we found

Like our earlier history posts, this one lists every place the sources don't line up:

1. **"Record" fees: true in dollars, not in BTC.** CoinDesk called 37.6 BTC "record-high," and Cointelegraph called the block "the most expensive block ever mined."[^26][^29] In BTC, it isn't the record. mempool.space shows block 409,008 (BitClub, 26 Apr 2016, 14:15:22 UTC, our conversion) with 291.53275103 BTC in total fees, and one fee alone in that block was 291.2409 BTC.[^30] The "record" claims only hold in dollar terms, which is how both outlets framed them ("worth more than $2.4 million"; "record $2.4M").[^26][^29] We haven't researched why the 2016 transaction paid so much, so we make no claim about it.
2. **Cointelegraph's time and total.** Cointelegraph wrote "At 12:09 m UTC on April 20" and gave the fees as "37.7 Bitcoin" and later "37.67 BTC."[^29] The block timestamp is 00:09:27 UTC, and mempool.space gives 37.62561499 BTC.[^1] We use the on-chain figures. CoinDesk's "00:09 UTC" and "37.6 BTC" match them.[^26]
3. **"Minting before the halving."** CoinDesk wrote that "A number of Runes projects were already starting to mint before the halving happened."[^27] The spec says "Runestones in earlier blocks are ignored," and ord forbids etching below the activation height,[^8][^16] so this can't have been protocol-level rune minting. We don't guess what CoinDesk meant.
4. **"78.6 BTC in fees" after about nine blocks.** CoinDesk's figure for Runes minters[^27] can't be checked from block totals: all fees in 840,000–840,008 sum to 172.02 BTC (our arithmetic).[^25] It may count Runes transactions only, from a source we didn't fetch. Not used.
5. **ord 0.18.0's date.** The CHANGELOG says 2024-04-10, and GitHub's release says 11 Apr 2024 UTC.[^10][^15] Both are kept above.
6. **The 2023 design vs the live protocol.** The September 2023 post's "R" marker and free-for-all symbols aren't what shipped. The live protocol uses OP_13 and a name-unlocking schedule.[^9][^7][^8]

## After the launch: names unlock until the next halving

The name schedule runs to the next halving. The spec unlocks one shorter name length every 17,500 blocks from 840,000, until one-letter names unlock "between block 1,032,500 and block 1,050,000."[^8] By our arithmetic, 1,050,000 = 5 × 210,000, the fifth halving, where Bitcoin Core's function gives a subsidy of 1.5625 BTC.[^3] The UNCOMMON•GOODS mint ends at the same height.[^6][^18] mempool.space puts the chain tip at block 979,384 today; by our arithmetic from ord's `minimum_at_height`, that is in the window where five-letter names unlock, and ordinals.com's runes list does show five-letter names such as BANGS.[^35][^5][^18]

As of today, 9 December 2026, block 840,000 is 963 days old (our arithmetic). The halving is the reason the date is easy to remember. Runes chose it on purpose.

## Runes launch timeline

- **21 Jul 2022:** Rodarmor's "Ordinal Theory" defines "epic" sats, the first sat of each halving epoch.[^31]
- **25 Sep 2023:** "Runes" blog post.[^9]
- **7 Mar 2024:** ord merges "Enable indexing runes on mainnet" (#3236).[^11]
- **11 Mar 2024:** ord 0.16.0.[^12]
- **31 Mar 2024:** ord merges "Seed index with genesis rune" (#3426), and ord 0.17.0 is released.[^13][^14]
- **11 Apr 2024:** ord 0.18.0. ord merges "Forbid etching below rune activation height" (#3523).[^15][^16]
- **19 Apr 2024, 22:05:48 UTC:** ord 0.18.3.[^17]
- **20 Apr 2024, 00:05:33 UTC:** block 839,999, the last 6.25 BTC subsidy.[^34]
- **20 Apr 2024, 00:09:27 UTC:** block 840,000. Fourth halving, Runes active, runes #1–#3 etched.[^1][^19][^20][^21]
- **Block 1,050,000 (future):** fifth halving. The UNCOMMON•GOODS mint closes and the last one-letter names will have unlocked (our reading of the spec and ord's code).[^6][^8]

![Timeline of the Runes launch: 25 Sep 2023 Casey Rodarmor's 'Runes' blog post; 7 Mar 2024 ord merges 'Enable indexing runes on mainnet'; 11 Mar 2024 ord 0.16.0; 31 Mar 2024 ord 0.17.0 seeds the genesis rune; 11 Apr 2024 ord 0.18.0; 19 Apr 2024 ord 0.18.3; 20 Apr 2024 00:09:27 UTC block 840,000, the fourth halving, Runes active; next halving and end of the UNCOMMON•GOODS mint at block 1,050,000](/images/blog/runes-launch-halving-2024-timeline.svg)

## Wear the history

Halvings mark time in Bitcoin, and block 840,000 is one of the easiest to remember. At MOOD we print the moments the whole schedule started from. The [Genesis T-shirt](https://moodcyi.com/products/genesis-t-shirt) carries block 0, mined when the subsidy was 50 BTC (the story is in our [genesis block post](https://moodcyi.com/blog/genesis-block-message-chancellor-on-brink), and you can look it up yourself with our [explorer guide](https://moodcyi.com/blog/find-genesis-block-pizza-transaction-explorer)). The [Whitepaper T-shirt](https://moodcyi.com/products/whitepaper-t-shirt) carries the document that described it (see our [whitepaper explainer](https://moodcyi.com/blog/bitcoin-whitepaper-explained)). The [Pizza T-shirt](https://moodcyi.com/products/pizza-t-shirt) is from [Bitcoin Pizza Day](https://moodcyi.com/blog/bitcoin-pizza-day-transaction). Browse them all at [Bitcoin T-shirts](https://moodcyi.com/bitcoin-t-shirts). For 2024's other big date, see our post on the [spot bitcoin ETF approval](https://moodcyi.com/blog/spot-bitcoin-etf-approval-2024). For more days like 20 April, see the [Bitcoin anniversaries calendar](https://moodcyi.com/blog/bitcoin-anniversaries-calendar).
