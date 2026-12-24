---
title: "BIP 16 and P2SH: How Bitcoin Activated \"3...\" Addresses on 1 April 2012"
meta_title: "BIP 16 & P2SH: How Bitcoin Got \"3...\" Addresses (2012) | MOOD"
description: "On 1 April 2012, BIP 16 activated Pay-to-Script-Hash at block 173,805, enabling \"3...\" multisig addresses after the BIP 16 vs BIP 17 miner vote."
date: "2026-12-24"
author: "Vlad"
image: "/images/metaimage.png"
draft: false
categories:
  - "History"
tags:
  - "Bitcoin"
  - "History"
  - "bitcoin p2sh bip 16"
  - "pay to script hash bitcoin"
  - "bip 16 vs bip 17"
  - "bitcoin 3 addresses origin"
  - "block 173805 bip 16"
  - "block 170060 bip 16 exception"
  - "bitcoin first miner activated soft fork"
faq_section_title: "Frequently asked questions"
faqs:
  - title: "What does P2SH stand for in Bitcoin?"
    content: "P2SH stands for **Pay-to-Script-Hash**, defined in BIP 16. Instead of locking bitcoins to a public-key hash (`1...` address), P2SH locks them to the 20-byte hash of a spending script (`3...` address), which the recipient reveals only when spending the coins.[^1][^3]"
  - title: "When did BIP 16 activate on Bitcoin mainnet?"
    content: "BIP 16 took effect for blocks with timestamps at or after **1 April 2012, 00:00:00 UTC** (Unix time `1333238400`). The first block meeting that rule was **block 173,805**, mined by BTC Guild at 00:43:00 UTC on 1 April 2012.[^1][^2]"
  - title: "Why did BIP 16 beat BIP 17?"
    content: "Both proposals ran coinbase-signaling votes in early 2012 (`/P2SH/` for Gavin Andresen's BIP 16 vs `p2sh/CHV` for Luke Dashjr's BIP 17). BIP 16 was judged simpler and safer for older nodes counting signature operations per block; once major pools including Deepbit adopted `/P2SH/`, BIP 16 crossed 70% hashrate in mid-March 2012 and BIP 17 was closed.[^4][^12][^13][^14]"
  - title: "Why is block 170,060 hardcoded as an exception in Bitcoin Core?"
    content: "On 7 March 2012—before BIP 16 activated—transaction `6a26d2ec...` in block 170,060 spent a `3...` output by pushing only a 1-of-1 multisig `redeemScript` with no signature. That was valid under pre-BIP-16 rules but invalid under BIP 16, so Bitcoin Core exempts block 170,060 in `src/kernel/chainparams.cpp` so nodes can enforce BIP 16 cleanly across the rest of the chain.[^1][^17][^19]"
  - title: "Are \"3...\" P2SH addresses still used today?"
    content: "Yes. P2SH `3...` addresses remain valid on Bitcoin for multisignature scripts and P2SH-wrapped SegWit compatibility, alongside newer native SegWit (`bc1q...`) and Taproot (`bc1p...`) addresses.[^3]"
after_faq: |
  ## Sources

  1. <span id="source-1"></span>Gavin Andresen, "BIP 16: Pay to Script Hash," 3 January 2012, Bitcoin BIPs repository: https://github.com/bitcoin/bips/blob/master/bip-0016.mediawiki
  2. <span id="source-2"></span>Bitcoin block 173,805 (`00000000000000ce80a7e057163a4db1d5ad7b20fb6f598c9597b9665c8fb0d4`, 1 April 2012, 00:43:00 UTC, 106 transactions, BTC Guild `/P2SH/` coinbase `ee1ddad7...`), mempool.space: https://mempool.space/block/00000000000000ce80a7e057163a4db1d5ad7b20fb6f598c9597b9665c8fb0d4
  3. <span id="source-3"></span>Gavin Andresen, "BIP 13: Address Format for pay-to-script-hash," 18 October 2011, Bitcoin BIPs repository: https://github.com/bitcoin/bips/blob/master/bip-0013.mediawiki
  4. <span id="source-4"></span>Luke Dashjr, "BIP 17: OP_CHECKHASHVERIFY (CHV)," 18 January 2012, Bitcoin BIPs repository: https://github.com/bitcoin/bips/blob/master/bip-0017.mediawiki
  5. <span id="source-5"></span>Gavin Andresen, "BIP 16 status update," `bitcoin-development` mailing list, 27 February 2012, 16:10 UTC (archived on LearnBitcoin): https://www.learnbitcoin.com/archive/t/2012/bip-16-status-update
  6. <span id="source-6"></span>Gavin Andresen, "BIP 16 switchover date pushed to April 1," BitcoinTalk topic 66514, 27 February 2012, 16:19:45 UTC: https://bitcointalk.org/index.php?topic=66514.0
  7. <span id="source-7"></span>Gavin Andresen, "Deadlines and moving forward (BIP 16/17 support)," BitcoinTalk topic 61922, 30 January 2012, 17:49:15 UTC: https://bitcointalk.org/index.php?topic=61922.0
  8. <span id="source-8"></span>Gavin Andresen, "BIP 11: M-of-N Standard Transactions," 18 October 2011, Bitcoin BIPs repository: https://github.com/bitcoin/bips/blob/master/bip-0011.mediawiki
  9. <span id="source-9"></span>Gavin Andresen, "BIP 12: OP_EVAL," 17 October 2011, Bitcoin BIPs repository: https://github.com/bitcoin/bips/blob/master/bip-0012.mediawiki
  10. <span id="source-10"></span>BIP 17 mainnet example transaction `b8fd633e7713a43d5ac87266adc78444669b987a56b3a65fb92d58c2c4b0e84d` (block 163,685, 24 January 2012, 18:42:52 UTC), mempool.space: https://mempool.space/tx/b8fd633e7713a43d5ac87266adc78444669b987a56b3a65fb92d58c2c4b0e84d
  11. <span id="source-11"></span>Peter Todd, "BIP 65: OP_CHECKLOCKTIMEVERIFY," 1 October 2014, Bitcoin BIPs repository: https://github.com/bitcoin/bips/blob/master/bip-0065.mediawiki
  12. <span id="source-12"></span>Gavin Andresen, "BIP 17," BitcoinTalk topic 60433, 20 January 2012, 16:53:31 UTC: https://bitcointalk.org/index.php?topic=60433.0
  13. <span id="source-13"></span>Gavin Andresen, "April 1 BIP16 switchover time is definite," `bitcoin-development` mailing list, 16 March 2012, 17:44 UTC (archived on LearnBitcoin): https://www.learnbitcoin.com/archive/t/2012/april-1-bip16-switchover-time-is-definite
  14. <span id="source-14"></span>Gavin Andresen, "IMPORTANT: April 1 deadline for BIP16 support," BitcoinTalk topic 71226, 21 March 2012, 16:17:32 UTC: https://bitcointalk.org/index.php?topic=71226.0
  15. <span id="source-15"></span>"Bitcoin Core version 0.6.0 released," 30 March 2012, bitcoin.org (and `doc/release-notes/release-notes-0.6.0.md`): https://bitcoin.org/en/release/v0.6.0
  16. <span id="source-16"></span>Transaction `9c08a4d78931342b37fd5f72900fb9983087e6f46c4a097d8a1f52c74e28eaf6` (block 170,052, 7 March 2012, 15:51:16 UTC, paying 0.004 BTC to `342ftSRCvFHfCeFFBuz4xwbeqnDw6BGUey`), mempool.space: https://mempool.space/tx/9c08a4d78931342b37fd5f72900fb9983087e6f46c4a097d8a1f52c74e28eaf6
  17. <span id="source-17"></span>Transaction `6a26d2ecb67f27d1fa5524763b49029d7106e91e3cc05743073461a719776192` (block 170,060, `00000000000002dc756eebf4f49723ed8d30cc28a5f108eb94b1ba88ac4f9c22`, 7 March 2012, 16:33:03 UTC), mempool.space: https://mempool.space/tx/6a26d2ecb67f27d1fa5524763b49029d7106e91e3cc05743073461a719776192
  18. <span id="source-18"></span>"Pay to script hash," Bitcoin Wiki: https://en.bitcoin.it/wiki/Pay_to_script_hash
  19. <span id="source-19"></span>Bitcoin Core `src/kernel/chainparams.cpp` (`BIP16 exception` for block `00000000000002dc756eebf4f49723ed8d30cc28a5f108eb94b1ba88ac4f9c22`), GitHub: https://github.com/bitcoin/bitcoin/blob/master/src/kernel/chainparams.cpp
  20. <span id="source-20"></span>Bitcoin block 173,804 (`00000000000006ce101199431bcc76609454139cde25d55557165cc9c575fc1d`, 31 March 2012, 23:58:36 UTC, timestamp `1333238316`), mempool.space: https://mempool.space/block/00000000000006ce101199431bcc76609454139cde25d55557165cc9c575fc1d
  21. <span id="source-21"></span>Transaction `2597f4819e1902750b9e1fa1515df22bbf14f3a78a2b82aa7d62a8109d83289d` (block 174,717, 8 April 2012, 00:35:12 UTC, 0.01 BTC to `37paP4uTjmA4Pi85LG6CF9huift3Dw1kFT`), mempool.space: https://mempool.space/tx/2597f4819e1902750b9e1fa1515df22bbf14f3a78a2b82aa7d62a8109d83289d
  22. <span id="source-22"></span>Murch and bca-0353f40e, "What was the first ever BIP 16 transaction? (Read: Not BIP 13)," Bitcoin Stack Exchange, 22 February 2023 / 20 November 2024: https://bitcoin.stackexchange.com/questions/117321/what-was-the-first-ever-bip-16-transaction-read-not-bip-13
  23. <span id="source-23"></span>Transaction `7eaa56d72ef929deaf1323b18c1781b87ba203c2653a5278840b43aaa3f8586d` (block 174,718, 8 April 2012, 00:42:10 UTC), mempool.space: https://mempool.space/tx/7eaa56d72ef929deaf1323b18c1781b87ba203c2653a5278840b43aaa3f8586d
  24. <span id="source-24"></span>Transaction `e5779b9e78f9650debc2893fd9636d827b26b4ddfa6a8172fe8708c924f5c39d` (block 174,719, 8 April 2012, 00:54:43 UTC, `redeemScript` `5357`), mempool.space: https://mempool.space/tx/e5779b9e78f9650debc2893fd9636d827b26b4ddfa6a8172fe8708c924f5c39d
  25. <span id="source-25"></span>Gavin Andresen, "BIP 34: Block v2, Height in Coinbase," 6 July 2012, Bitcoin BIPs repository: https://github.com/bitcoin/bips/blob/master/bip-0034.mediawiki
  26. <span id="source-26"></span>Pieter Wuille, Peter Todd, Greg Maxwell, and Rusty Russell, "BIP 9: Version bits with timeout and delay," 4 October 2015, Bitcoin BIPs repository: https://github.com/bitcoin/bips/blob/master/bip-0009.mediawiki
---

**On Sunday, 1 April 2012, at 00:43:00 UTC, Bitcoin activated BIP 16 (Pay-to-Script-Hash, or P2SH) at block 173,805, the first block with a timestamp at or after Unix time 1333238400 (1 April 2012, 00:00:00 UTC).[^1][^2] Written by Gavin Andresen and paired with BIP 13's Base58Check address format, P2SH introduced Bitcoin addresses starting with `3` and moved the burden of specifying complex spending rules—such as multisignature wallets—from the sender to the recipient.[^1][^3] Activation followed Bitcoin's first open, miner-signalled soft-fork contest: BIP 16 (`/P2SH/`) against Luke Dashjr's competing BIP 17 (`p2sh/CHV`), after an earlier 15 February 2012 deadline was missed and pushed back twice.[^1][^4][^5][^6]**

Before 2012, Satoshi Nakamoto had shipped consensus changes directly in new client releases—including the emergency patch during [the August 2010 value overflow incident](/blog/bitcoin-value-overflow-incident-2010)—and expected the network to upgrade.[^7] By the time of [Satoshi's final messages in April 2011](/blog/satoshi-last-message-2011), that era was over. BIP 16 was the first test of how Bitcoin could change its consensus rules without a founder calling the shot.

![Plain typographic illustration of a Bitcoin block](/images/metaimage.png)

## Why P2SH was needed: from BIP 11 multisig to "3..." addresses

When [Bitcoin v0.1 launched in January 2009](/blog/bitcoin-v0-1-release-2009), standard payments went either to a raw public key or to a 20-byte public-key hash—what we now call Pay-to-Public-Key-Hash (P2PKH), encoded as addresses starting with `1`. Yet Bitcoin's scripting language already included `OP_CHECKMULTISIG`, which lets funds require `M` of `N` signatures to spend.

In October 2011, Gavin Andresen published **BIP 11** (*M-of-N Standard Transactions*), defining a standard format for bare multisignature outputs and sketching use cases like a "wallet protection service" using 2-of-2 signing so a compromised computer could not drain a wallet alone.[^8] Bare multisig had a practical flaw: the **sender** had to know and embed every public key of the recipient's spending policy inside the output's `scriptPubKey`. That meant longer, heavier transactions paid for by the sender, no way to paste a compact address or scan a simple QR code, and no privacy for the recipient's wallet setup before the coins were spent.[^1][^3]

Andresen's answer was to split the job into two BIPs:

- **BIP 13** (*Address Format for pay-to-script-hash*, assigned 18 October 2011): encode the 20-byte hash of a spending script using the same Base58Check layout as `1...` addresses—`[1-byte version][20-byte hash][4-byte checksum]`—with version byte `5` on mainnet (which produces a leading `3`) and version byte `196` on testnet (leading `2`).[^3]
- **BIP 16** (*Pay to Script Hash*, assigned 3 January 2012): define a new standard output template, `OP_HASH160 [20-byte-hash-value] OP_EQUAL`, where the spender supplies the serialized script (the `redeemScript`) plus the required signatures in `scriptSig`.[^1]

When a BIP 16 node validates a spend of that output, it runs two checks: first, `scriptSig` may contain only data pushes, and the `HASH160` of the top item (`redeemScript`) must match the 20-byte hash committed in the output; second, the node pops `redeemScript` off the stack, deserializes it, and executes it as a script against the remaining stack items.[^1] Older, un-upgraded nodes still see `OP_HASH160 <hash> OP_EQUAL` as a valid script that merely checks the hash matches—making BIP 16 a backwards-compatible **soft fork**.[^1]

## Three competing designs: BIP 12, BIP 16, and BIP 17

BIP 16 was not the first proposal to solve script hashing, nor the only one on the table in early 2012.

| Proposal | Author | Assigned | Mechanism | Coinbase vote string | Outcome |
| --- | --- | --- | --- | --- | --- |
| **BIP 12** (*OP_EVAL*) | Gavin Andresen | 17 Oct 2011 | New opcode redefining `OP_NOP1` to pop and execute a serialized script | None (withdrawn) | Withdrawn / replaced by BIP 16[^1][^9] |
| **BIP 16** (*Pay to Script Hash*) | Gavin Andresen | 3 Jan 2012 | Special validation rule for `OP_HASH160 [20-byte] OP_EQUAL` outputs | `/P2SH/` | Deployed on 1 April 2012 (block 173,805)[^1][^2] |
| **BIP 17** (*OP_CHECKHASHVERIFY*) | Luke Dashjr | 18 Jan 2012 | Redefines `OP_NOP2` to hash everything in `scriptSig` after the last `OP_CODESEPARATOR` | `p2sh/CHV` | Closed (did not reach 60% threshold)[^4] |

Andresen's first attempt, **BIP 12** (`OP_EVAL`), was more general—it allowed executing arbitrary scripts pushed onto the stack—but drew security objections over recursion, denial-of-service risks, and static signature-operation counting.[^1][^9] BIP 16 intentionally narrowed the rule to a single output pattern. Andresen acknowledged the trade-off plainly in BIP 16's Rationale section: *"Recognizing one 'special' form of scriptPubKey and performing extra validation when it is detected is ugly. However, the consensus is that the alternatives are either uglier, are more complex to implement, and/or expand the power of the expression language in dangerous ways."*[^1]

Fifteen days later, on 18 January 2012, Luke Dashjr published **BIP 17** (*OP_CHECKHASHVERIFY*, or CHV), redefining `OP_NOP2` so the redeeming opcodes sat directly in `scriptSig` after an `OP_CODESEPARATOR` rather than inside a serialized data push.[^4] Dashjr even broadcast an example chain of BIP 17 transactions on mainnet on 24 January 2012—including transaction `b8fd633e7713a43d5ac87266adc78444669b987a56b3a65fb92d58c2c4b0e84d` in block 163,685, whose second output still sits on-chain using `OP_NOP2`.[^4][^10] (Years later, in 2015, BIP 65 repurposed that same `OP_NOP2` opcode into `OP_CHECKLOCKTIMEVERIFY`, which is why modern block explorers decode Dashjr's 2012 BIP 17 test output as `OP_CLTV`.[^10][^11])

When Andresen opened a BitcoinTalk thread on 20 January 2012 to evaluate BIP 17, he granted its aesthetic appeal—the opcodes were not "hidden" as serialized bytes—but argued that BIP 16 was safer for older nodes counting signature operations per block and simpler to deploy alongside existing infrastructure.[^12] Both proposals ultimately left the choice to miners via coinbase strings: `/P2SH/` for BIP 16 (550 of the prior week's ~1,000 blocks, roughly 55%) and `p2sh/CHV` for BIP 17 (60% over the prior 7 days).[^1][^4]

## The first community soft-fork vote: missed deadlines and the April 1 switchover

BIP 16's original text called for a tally on **1 February 2012**, with activation on **15 February 2012** if at least 550 blocks in the prior seven days carried `/P2SH/`.[^1] BIP 17 set its tally for **8 February 2012** and switchover for **23 February 2012**.[^4]

Neither proposal hit its target on time. On 30 January 2012, Andresen posted on BitcoinTalk that BIP 16 and BIP 17 would miss their initial go/no-go dates and reminded the community why the process felt unfamiliar: *"in the past, Satoshi made changes like this by simply changing the code and then expecting everybody to upgrade. This is the first time we've used a more open, community-driven process."*[^7] He proposed moving the evaluation to 1 March with a 15 March switchover.[^7]

By **27 February 2012**, BIP 16 still sat below 50% of hashrate. Andresen emailed the `bitcoin-development` mailing list and reposted on BitcoinTalk to push the schedule out one more time: re-evaluate on **15 March**, switch over on **1 April 2012**, and restart upgraded nodes with `-paytoscripthashtime=1333238400`.[^5][^6] He added that Tycho, operator of Deepbit—then one of Bitcoin's largest mining pools—planned to merge and test BIP 16 support, which would carry signaling well past 55%.[^5][^6]

Deepbit's upgrade tipped the scales. On **16 March 2012**, Andresen wrote to the mailing list that BIP 16 support had been *"approximately 70% of hashing power for the last two days, and is 54% over the last week,"* declaring the 1 April switchover final.[^13] Five days later, on **21 March 2012**, he posted an urgent notice to pool operators and solo miners on BitcoinTalk reporting that support over the prior week was *"well over 70%"* and warning miners on software older than 0.6.0rc3 that they risked mining invalid blocks after 1 April.[^14] On **30 March 2012**, Bitcoin-Qt / bitcoind **v0.6.0** shipped officially—two days before activation—with BIP 13 and BIP 16 support included (two years before the client was renamed in [the Bitcoin Core v0.9 release of 2014](/blog/bitcoin-core-name-v0-9-2014)).[^15]

![Timeline of the 2012 BIP 16 activation from 3 January assignment through the 1 February miss, 27 February delay, 7 March block 170,060 exception, 30 March v0.6.0 release, and 1 April block 173,805 switchover](/images/blog/bitcoin-p2sh-bip-16-2012-timeline.svg)

## Block 170,060: the pre-activation test that became a permanent exception

While miners were still upgrading in early March 2012, a single pair of mainnet transactions exposed a quirk of timestamp-based soft forks that still lives in Bitcoin Core's source code today.

On **7 March 2012 at 15:51:16 UTC**, transaction `9c08a4d78931342b37fd5f72900fb9983087e6f46c4a097d8a1f52c74e28eaf6` was mined in **block 170,052**, sending 0.004 BTC (400,000 satoshis) to the P2SH address `342ftSRCvFHfCeFFBuz4xwbeqnDw6BGUey` (`OP_HASH160 19a7d869032368fd1f1e26e5e73a4ad0e474960e OP_EQUAL`).[^16] Forty-two minutes later, at **16:33:03 UTC**, transaction `6a26d2ecb67f27d1fa5524763b49029d7106e91e3cc05743073461a719776192` spent that 0.004 BTC output in **block 170,060** (hash `00000000000002dc756eebf4f49723ed8d30cc28a5f108eb94b1ba88ac4f9c22`), paying 0.0035 BTC to `19E6FV3m3kEPoJD5Jz6dGKdKwTVvjsWUvu` with a 0.0005 BTC fee.[^17]

Here was the catch: the spending transaction's `scriptSig` pushed **only** the 37-byte `redeemScript` (`5121029b6d2c97b8b7c718c325d7be3ac30f7c9d67651bce0c929f55ee77ce58efcf8451ae`, a 1-of-1 `OP_CHECKMULTISIG` script) with **no signature at all**.[^17] Under the old pre-BIP-16 rules, that spend was completely valid—the hash of the 37-byte push matched `19a7d869...` and `OP_EQUAL` returned true. Under BIP 16 rules, executing the `redeemScript` fails immediately because there is no signature on the stack.

Because BIP 16 was not yet active on 7 March 2012, block 170,060 was valid on mainnet—yet early 0.6.0 release-candidate nodes that had been configured with an earlier switchover time stalled at block 170,059.[^18] BIP 16 explicitly cites transaction `6a26d2ec...` as proof that pre-activation blocks cannot be validated under the new rules.[^1] In modern Bitcoin Core (`src/kernel/chainparams.cpp`), instead of checking the 1 April 2012 timestamp on every historical block, the client enforces BIP 16 from genesis and carves out a single hardcoded mainnet exemption: block 170,060 (`00000000000002dc756eebf4f49723ed8d30cc28a5f108eb94b1ba88ac4f9c22`), commented `// BIP16 exception`.[^19]

![Diagram of block 170,060 exception transaction 6a26d2ec spending 0.004 BTC from 342ftSRCvFHfCeFFBuz4xwbeqnDw6BGUey with a 37-byte 1-of-1 multisig redeemScript and no signature](/images/blog/bitcoin-p2sh-bip-16-2012-exception.svg)

## 1 April 2012: activation at block 173,805 and the first real P2SH spends

At the end of March 2012, the activation clock ran down to the wire:

- **Block 173,804** (`00000000000006ce101199431bcc76609454139cde25d55557165cc9c575fc1d`): timestamp `1333238316` (**31 March 2012, 23:58:36 UTC**)—just 84 seconds before the `1333238400` cutoff.[^20]
- **Block 173,805** (`00000000000000ce80a7e057163a4db1d5ad7b20fb6f598c9597b9665c8fb0d4`): timestamp `1333240980` (**1 April 2012, 00:43:00 UTC**), 106 transactions, 52,958 bytes, mined by **BTC Guild** with `BTC Guild /P2SH/` embedded in its coinbase transaction `ee1ddad7899f13b0118693800a719e337eb3fb355986346fa68848dc1bbe5276`.[^2]

Block 173,805 was the first mainnet block subject to BIP 16's full P2SH validation rules.[^1][^2]

Real post-activation P2SH usage arrived a week later on **8 April 2012**:

1. **First post-activation P2SH output (block 174,717, 00:35:12 UTC):** transaction `2597f4819e1902750b9e1fa1515df22bbf14f3a78a2b82aa7d62a8109d83289d` sent 0.01 BTC (1,000,000 satoshis) to `37paP4uTjmA4Pi85LG6CF9huift3Dw1kFT`.[^21][^22]
2. **Second funding output (block 174,718, 00:42:10 UTC):** transaction `7eaa56d72ef929deaf1323b18c1781b87ba203c2653a5278840b43aaa3f8586d` funded `37paP4uTjmA4Pi85LG6CF9huift3Dw1kFT` with 0.02 BTC.[^22][^23]
3. **First post-activation P2SH spend (block 174,719, 00:54:43 UTC):** transaction `e5779b9e78f9650debc2893fd9636d827b26b4ddfa6a8172fe8708c924f5c39d` spent that 0.02 BTC output using a two-byte `redeemScript` (`5357`, i.e., `OP_3 OP_7`, which pushes 3 and 7 and evaluates true), sending 0.01 BTC back to `19LMHomRQx5LvgzJpHGMcmnTf5v1eojydd` and paying 0.01 BTC in fees.[^22][^24]

P2SH also carried one lasting technical ceiling noted in BIP 16 itself: because the serialized `redeemScript` is pushed onto the stack as a single data element, it cannot exceed Bitcoin's **520-byte push limit**. Even though `OP_CHECKMULTISIG` allows up to 20 public keys, a P2SH multisig script with 33-byte compressed keys tops out at **15 public keys** (`3 + 15 × 34 = 513` bytes).[^1]

## What BIP 16 changed forever: from multisig to SegWit, BIP 34, and BIP 9

BIP 16 did far more than launch `3...` multisig wallets.

First, it became Bitcoin's compatibility bridge for later upgrades. When [SegWit activated in August 2017](/blog/segwit-activation-2017), wallets that did not yet understand native `bc1q...` Bech32 addresses could still send to SegWit users via **P2SH-wrapped SegWit** (`3...` addresses)—giving the ecosystem years of smooth transition before native SegWit and [Taproot's `bc1p...` addresses in November 2021](/blog/taproot-activation-2021) took over.

Second, BIP 16 taught Bitcoin developers how *not* to activate a soft fork. Relying on a hardcoded flag-day timestamp with a 55% signaling threshold meant non-upgraded miners could—and did—produce invalid blocks after activation, while nodes with mismatched switchover dates stalled on pre-activation blocks like 170,060.[^18] In his 16 March 2012 email confirming the 1 April switchover, Andresen wrote: *"I've learned a lot, and have started writing up a document that suggests how we can make the next upgrade process less painful for everybody."*[^13] Less than four months later, on 6 July 2012, he published **BIP 34** (*Block v2, Height in Coinbase*), which moved activation logic on-chain using block-version signaling and raised the enforcement bar—a framework that later evolved into **BIP 9** (*Version bits with timeout and delay*, 2015) with a 95% miner-signaling threshold.[^25][^26] (The community would also learn a separate hard lesson about unplanned database upgrades during [the March 2013 chain fork](/blog/bitcoin-chain-fork-march-2013).)

## Common discrepancies and what the primary sources show

| Claim seen online | What primary sources and on-chain data show |
| --- | --- |
| *"Address `342ftSRCvFHfCeFFBuz4xwbeqnDw6BGUey` received its first payment in block 160,720"* (Bitcoin Wiki bottom note)[^18] | On-chain query of `342ftSRCvFHfCeFFBuz4xwbeqnDw6BGUey` shows only three transactions ever; its first was in **block 170,052** on 7 March 2012 (`9c08a4d7...`), spent in block 170,060 (`6a26d2ec...`).[^16][^17] |
| *"Block 170,052 was mined on 3 March 2012"* | Block 170,052 has on-chain timestamp **7 March 2012, 15:51:16 UTC**.[^16] |
| *"Block 170,052 was the first BIP 16 transaction"* | It was a pre-activation **BIP 13** (`3...`) output mined 25 days before BIP 16 enforced its rules; its spend in block 170,060 actually *violates* BIP 16. The first post-activation P2SH output was in **block 174,717** and first spend in **block 174,719** on 8 April 2012.[^16][^17][^21][^22][^24] |
| *"BIP 16 activated on 15 February 2012"* | 15 February 2012 was the **original proposed mainnet date** (missed) and the **testnet** switchover date; mainnet activated on **1 April 2012** at block 173,805.[^1][^2][^18] |
| *"P2SH multisig supports up to 20 keys"* | `OP_CHECKMULTISIG` supports 20 keys, but Bitcoin's 520-byte push limit caps P2SH `redeemScript` at **15 compressed public keys** (513 bytes).[^1] |

Every address format on Bitcoin carries a piece of its history—from the earliest `1...` outputs in the wake of [the Bitcoin whitepaper](/blog/bitcoin-whitepaper-explained) to the `3...` multisig breakthrough of 1 April 2012 (one of the milestones we track in our [Bitcoin anniversaries calendar](/blog/bitcoin-anniversaries-calendar)). At MOOD, we put verifiable Bitcoin history on heavyweight 100% cotton tees—explore the full [Bitcoin T-shirts collection](/bitcoin-t-shirts), including the [Genesis Block T-shirt](/products/genesis-t-shirt), the [Bitcoin Pizza Day T-shirt](/products/pizza-t-shirt), and the [Whitepaper T-shirt](/products/whitepaper-t-shirt).
