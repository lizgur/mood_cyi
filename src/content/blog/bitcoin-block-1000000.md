---
title: "When Will Bitcoin Reach Block 1,000,000? Countdown, Issuance Math, and Every 100k Milestone"
meta_title: "When Will Bitcoin Reach Block 1,000,000? Date, Math & History | MOOD"
description: "As of 21 December 2026 (block 981,034), Bitcoin is 18,966 blocks from block 1,000,000—on pace for late April to early May 2027. Full on-chain milestones, subsidy math, and BIP 34 details."
date: "2026-12-21"
author: "Vlad"
image: "/images/metaimage.png"
draft: false
categories:
  - "History"
tags:
  - "Bitcoin"
  - "History"
  - "bitcoin block 1000000"
  - "when will bitcoin reach block 1000000"
  - "bitcoin 1 millionth block"
  - "bitcoin block 1000000 date"
  - "bitcoin block 1000000 reward"
  - "bitcoin block height 1000000"
  - "bitcoin 1000000 block countdown"
  - "bitcoin subsidy schedule"
  - "bitcoin halving"
faq_section_title: "Frequently asked questions"
faqs:
  - title: "When will Bitcoin reach block 1,000,000?"
    content: "Based on live chain height **981,034** on 21 December 2026 (06:32:58 UTC), 18,966 blocks remain.[^1] At the 10-minute protocol target—and at Bitcoin's actual post-2024 halving pace of 9.96 minutes per block—block 1,000,000 lands on **1 May 2027**, with a realistic window of **late April to early May 2027** depending on hashrate changes.[^1][^2][^3]"
  - title: "What is the block reward at Bitcoin block 1,000,000?"
    content: "The block subsidy at height 1,000,000 is **3.125 BTC**, plus whatever transaction fees are included in the block.[^6] Bitcoin remains in its fifth subsidy era from block 840,000 through block 1,049,999; the next halving (to 1.5625 BTC) does not occur until **block 1,050,000**.[^3][^6]"
  - title: "How many bitcoins will have been mined by block 1,000,000?"
    content: "Through block 999,999 (the first 1,000,000 blocks), the theoretical cumulative subsidy is **20,187,500.000 BTC**; including block 1,000,000 brings it to **20,187,503.125 BTC**, or **96.13%** of the 21,000,000 BTC cap.[^6] Actual spendable supply is slightly lower due to the unspendable 50 BTC Genesis coinbase, 100 BTC overwritten in pre-BIP 30 duplicate coinbases, and blocks where miners claimed less than the full subsidy.[^6][^14][^15]"
  - title: "Is Bitcoin block 1,000,000 a halving or a difficulty adjustment?"
    content: "Neither. Halvings occur every 210,000 blocks (the fourth was block 840,000; the fifth is block 1,050,000), and difficulty adjusts every 2,016 blocks (`999,936` is the retarget block immediately before 1,000,000, and `1,001,952` is the next one after).[^3][^6]"
  - title: "Does anything in Bitcoin's code break when block height hits 7 digits?"
    content: "No. BIP 34 encodes block 1,000,000 (`0x0F4240`) in 3 bytes (`03 40 42 0f`), the same byte length used since block 32,768 and valid through block 8,388,607.[^5] Transaction `nLockTime` distinguishes block heights from timestamps up to `500,000,000`, leaving 99.8% of the block-height range unused.[^7]"
  - title: "Who will mine Bitcoin block 1,000,000?"
    content: "Nobody can know in advance. Proof-of-work block discovery is memoryless and probabilistic: whichever mining pool or solo miner finds a valid SHA-256 header below the epoch's target at height 1,000,000 wins the block and can embed a custom message in its coinbase transaction—a tradition that started with Satoshi's headline in [block 0](/blog/genesis-block-message-chancellor-on-brink).[^4][^11]"
after_faq: |
  ## Sources

  1. <span id="source-1"></span>Bitcoin mainnet live tip height (`981,034`) and block header via mempool.space (`000000000000000000012ccb7cad42a098c4c264d079d61dcb2156954423f51c`, 21 Dec 2026, 06:32:58 UTC, AntPool, 5,136 transactions, difficulty `134,676,186,573,113.9`): https://mempool.space/block/000000000000000000012ccb7cad42a098c4c264d079d61dcb2156954423f51c
  2. <span id="source-2"></span>Bitcoin difficulty adjustment telemetry via mempool.space API (epoch progress `62.40%`, `remainingBlocks: 758`, `nextRetargetHeight: 981792`, `timeAvg: 616700` ms = `10.28` min/block, snapshot 21 Dec 2026): https://mempool.space/api/v1/difficulty-adjustment
  3. <span id="source-3"></span>Bitcoin Core `src/kernel/chainparams.cpp` (`nSubsidyHalvingInterval = 210000`, `nPowTargetTimespan = 14 * 24 * 60 * 60`, `nPowTargetSpacing = 10 * 60`): https://github.com/bitcoin/bitcoin/blob/master/src/kernel/chainparams.cpp
  4. <span id="source-4"></span>Bitcoin Genesis block (height `0`) via mempool.space (`000000000019d6689c085ae165831e934ff763ae46a2a6c172b3f1b60a8ce26f`, 3 Jan 2009, 18:15:05 UTC, 1 transaction, difficulty `1`): https://mempool.space/block/000000000019d6689c085ae165831e934ff763ae46a2a6c172b3f1b60a8ce26f
  5. <span id="source-5"></span>Gavin Andresen, *BIP 34: Block v2, Height in Coinbase* (specifying minimal little-endian `CScript` height encoding, genesis height `0`, and `0x03` 3-byte prefix valid up to `2^23 - 1` = `8,388,607` blocks): https://github.com/bitcoin/bips/blob/master/bip-0034.mediawiki
  6. <span id="source-6"></span>Bitcoin Core `src/validation.cpp` (`GetBlockSubsidy` right-shift halving schedule and `ConnectBlock` skipping Genesis block transactions because its coinbase is unspendable): https://github.com/bitcoin/bitcoin/blob/master/src/validation.cpp
  7. <span id="source-7"></span>Bitcoin Core `src/script/script.h` (`LOCKTIME_THRESHOLD{500'000'000}` separating block-height locktimes from Unix timestamps): https://github.com/bitcoin/bitcoin/blob/master/src/script/script.h
  8. <span id="source-8"></span>Bitcoin milestone blocks 100,000 (`000000000003ba27aa200b1cecaad478d2b00432346c3f1f3986da1afd33e506`, 29 Dec 2010, 11:57:43 UTC), 200,000 (`000000000000034a7dedef4a161fa058a2d67a173a90155f3a2fe6fc132e0ebf`, 22 Sep 2012, 10:45:59 UTC), and 300,000 (`000000000000000082ccf8f1557c5d40b21edabb18d2d691cfbf87118bac7254`, 10 May 2014, 06:32:34 UTC, GHash.IO) via mempool.space: https://mempool.space/block/000000000003ba27aa200b1cecaad478d2b00432346c3f1f3986da1afd33e506
  9. <span id="source-9"></span>Bitcoin milestone blocks 400,000 (`000000000000000004ec466ce4732fe6f1ed1cddc2ed4b328fff5224276e3f6f`, 25 Feb 2016, 16:24:44 UTC, BWPool), 500,000 (`00000000000000000024fb37364cbf81fd49cc2d51c09c75c35433c3a1945d04`, 18 Dec 2017, 18:35:25 UTC, CloverPool), and 600,000 (`00000000000000000007316856900e76b4f7a9139cfbfba89842c8d196cd5f91`, 19 Oct 2019, 00:04:21 UTC, BitFury) via mempool.space: https://mempool.space/block/00000000000000000024fb37364cbf81fd49cc2d51c09c75c35433c3a1945d04
  10. <span id="source-10"></span>Bitcoin milestone blocks 700,000 (`0000000000000000000590fc0f3eba193a278534220b2b37e9849e1a770ca959`, 11 Sep 2021, 04:14:32 UTC), 800,000 (`00000000000000000002a7c4c1e48d76c5a37902165a270156b7a8d72728a054`, 24 Jul 2023, 03:17:09 UTC, Carbon Negative), and 900,000 (`000000000000000000010538edbfd2d5b809a33dd83f284aeea41c6d0d96968a`, 6 Jun 2025, 05:41:39 UTC, ViaBTC) via mempool.space: https://mempool.space/block/000000000000000000010538edbfd2d5b809a33dd83f284aeea41c6d0d96968a
  11. <span id="source-11"></span>Satoshi Nakamoto, *Bitcoin: A Peer-to-Peer Electronic Cash System* (31 Oct 2008), Section 4 (Proof-of-Work & moving-average difficulty targeting): https://bitcoin.org/bitcoin.pdf
  12. <span id="source-12"></span>Bitcoin block 840,000 (4th halving, start of Subsidy Era 5 at `3.125 BTC`) via mempool.space (`0000000000000000000320283a032748cef8227873ff4872689bf23f1cda83a5`, 20 Apr 2024, 00:09:27 UTC, ViaBTC, 3,050 transactions): https://mempool.space/block/0000000000000000000320283a032748cef8227873ff4872689bf23f1cda83a5
  13. <span id="source-13"></span>Bitcoin block 939,999 (20,000,000.000 BTC theoretical cumulative subsidy milestone) via mempool.space (`000000000000000000007e95c9885d9eb2d67a3b7027d678376bb487323004ca`, 9 Mar 2026, 13:22:32 UTC, Foundry USA): https://mempool.space/block/000000000000000000007e95c9885d9eb2d67a3b7027d678376bb487323004ca
  14. <span id="source-14"></span>Pieter Wuille, *BIP 30: Duplicate transactions* (documenting the two pre-BIP 30 duplicate coinbase exceptions at blocks `91,842` and `91,880`): https://github.com/bitcoin/bips/blob/master/bip-0030.mediawiki
  15. <span id="source-15"></span>Bitcoin block 501,726 (example of an under-claimed coinbase with `0` satoshis claimed) via mempool.space (`0000000000000000004b27f9ee7ba33d6f048f684aaeb0eea4befd80f1701126`, 30 Dec 2017, 12:55:20 UTC, reward `0`): https://mempool.space/block/0000000000000000004b27f9ee7ba33d6f048f684aaeb0eea4befd80f1701126
  16. <span id="source-16"></span>Mark Friedenbach, BtcDrak, Nicolas Dorier, and kinoshitajona, *BIP 68: Relative lock-time using consensus-enforced sequence numbers* (16-bit relative block-height mask, independent of absolute block height): https://github.com/bitcoin/bips/blob/master/bip-0068.mediawiki
---

**As of 21 December 2026 at 06:32:58 UTC, Bitcoin sits at block 981,034—leaving 18,966 blocks until block 1,000,000.**[^1] At the protocol's target interval of 10 minutes per block, that puts **block 1,000,000** on **1 May 2027**, with a realistic arrival window of **late April to early May 2027** depending on hashrate growth and difficulty retargets over the next four months.[^1][^2][^3]

When it lands, block 1,000,000 will be the first **seven-digit block height** in Bitcoin's history—and, because the [Genesis block](/blog/genesis-block-message-chancellor-on-brink) is numbered 0, the **1,000,001st block** ever added to the chain.[^4][^5] Nothing in Bitcoin's consensus rules changes at that height: the block subsidy stays **3.125 BTC**, no soft fork activates, and no protocol counter overflows.[^3][^6][^7] What makes the milestone worth understanding is the chain math behind it—how fast Bitcoin has actually marched from block 0 to one million, how much of the 21 million supply cap will already be issued, and which edge cases people get wrong.

![Plain typographic illustration of a Bitcoin block](/images/metaimage.png)

## How far away is Bitcoin block 1,000,000?

On 21 December 2026 at 06:32:58 UTC, AntPool mined block **981,034** (5,136 transactions, network difficulty 134.68 trillion).[^1] That leaves exactly **18,966 blocks** to height 1,000,000.

Because Bitcoin targets a **10-minute average block interval** (`nPowTargetSpacing = 10 * 60` seconds) and recalibrates difficulty every 2,016 blocks (`nPowTargetTimespan = 14 * 24 * 60 * 60` seconds), you can project the arrival date from the live tip—but only as a range, never a fixed calendar appointment.[^3] Whenever aggregate hashrate rises during a 2,016-block epoch, blocks arrive faster than 10 minutes; whenever miners unplug, blocks slow down until the next [difficulty adjustment](/blog/first-bitcoin-difficulty-adjustment-2009).[^2][^3]

| Pace assumption | Average block time | Days from 21 Dec 2026 | Projected UTC date for block 1,000,000 |
| --- | --- | --- | --- |
| Faster hashrate expansion | 9.50 min | +125.1 days | **25 April 2027** |
| All-time average (block 0 → 981,034) | 9.63 min | +126.8 days | **27 April 2027** |
| Post-2017 average (block 500,000 → 981,034) | 9.85 min | +129.7 days | **29 April 2027** |
| Era 5 average (block 840,000 → 981,034) | 9.96 min | +131.2 days | **1 May 2027** (10:11 UTC) |
| Protocol target (`600 s`) | 10.00 min | +131.7 days | **1 May 2027** (23:32 UTC) |
| Current retarget epoch pace (`616.7 s`) | 10.28 min | +135.4 days | **5 May 2027** |
| Slower hashrate / contraction | 10.50 min | +138.3 days | **8 May 2027** |

All projections above are computed directly from block 981,034's on-chain timestamp (`1797834778`) and live mempool.space retarget telemetry (epoch progress 62.4%, average block interval 616.7 seconds as of 21 December 2026).[^1][^2]

Notice how tight the cluster is: whether Bitcoin runs at its post-2024 halving pace (9.96 min/block) or its nominal 10.00-minute target, block 1,000,000 lands on **1 May 2027**. Sustained hashrate surges or drawdowns over the remaining nine difficulty epochs could easily nudge it a few days into late April or the first week of May.

## Every 100,000-block milestone from Genesis to 900,000

At a strict 10 minutes per block, 100,000 blocks should take **694.44 days** (just under 23 months). On-chain timestamps show that Bitcoin has beaten that schedule in **eight of its nine completed 100,000-block legs**—because global mining hashrate has spent most of the last eighteen years growing faster than difficulty can chase it.[^4][^8][^9][^10]

| Block height | UTC date & time | Days since prior 100k | Avg min / block | Difficulty | Txs | Pool (mempool.space) |
| --- | --- | --- | --- | --- | --- | --- |
| **0 (Genesis)** | 3 Jan 2009, 18:15:05 | — | — | 1.00 | 1 | Unknown[^4] |
| **100,000** | 29 Dec 2010, 11:57:43 | 724.74 | 10.44 | 14,484.16 | 4 | Unknown[^8] |
| **200,000** | 22 Sep 2012, 10:45:59 | 632.95 | 9.11 | 2.86M | 388 | Unknown[^8] |
| **300,000** | 10 May 2014, 06:32:34 | 594.82 | 8.57 | 8.00B | 237 | GHash.IO[^8] |
| **400,000** | 25 Feb 2016, 16:24:44 | 656.41 | 9.45 | 163.49B | 1,660 | BWPool[^9] |
| **500,000** | 18 Dec 2017, 18:35:25 | 662.09 | 9.53 | 1.87T | 2,701 | CloverPool[^9] |
| **600,000** | 19 Oct 2019, 00:04:21 | 669.23 | 9.64 | 13.01T | 1,925 | BitFury[^9] |
| **700,000** | 11 Sep 2021, 04:14:32 | 693.17 | 9.98 | 18.42T | 1,276 | Unknown[^10] |
| **800,000** | 24 Jul 2023, 03:17:09 | 680.96 | 9.81 | 53.91T | 3,721 | Carbon Negative[^10] |
| **900,000** | 6 Jun 2025, 05:41:39 | 683.10 | 9.84 | 126.98T | 1,562 | ViaBTC[^10] |
| **1,000,000** | *Est. late Apr – early May 2027* | *~690–699* | *~9.9–10.1* | *TBD* | *TBD* | *TBD* |

![Bar chart of days per 100,000-block leg from Genesis through block 900,000 plus the projected block 1,000,000 in late April to early May 2027, against the 694.44-day target line](/images/blog/bitcoin-block-1000000-milestones.svg)

Three historical patterns jump straight off that ledger:

1. **The first leg (0 → 100,000) was the only one slower than 10 minutes per block** (724.74 days, 10.44 min/block)—largely because [Bitcoin v0.1](/blog/bitcoin-v0-1-release-2009) sat idle for nearly six days between block 0 (3 January 2009) and block 1 (9 January 2009) before early CPU mining ramped up.[^4][^8]
2. **The fastest leg (200,000 → 300,000) took just 594.82 days** (8.57 min/block) during the 2013–2014 transition from GPUs and FPGAs to dedicated SHA-256 ASICs, when difficulty surged nearly 2,800-fold from 2.86 million to 8.00 billion.[^8]
3. **The tightest leg to target (600,000 → 700,000) took 693.17 days** (9.98 min/block)—almost dead on the 694.44-day nominal clock—because two massive hashrate shocks (the March 2020 crash and the May–July 2021 China mining exodus) offset the bull-market hardware expansion.[^9][^10]

Across the entire span from Genesis to block 900,000, difficulty climbed from **1** to **126.98 trillion**—more than fourteen orders of magnitude—while the average block time stayed within 4% of Satoshi's original 10-minute design from the [2008 Bitcoin whitepaper](/blog/bitcoin-whitepaper-explained).[^4][^10][^11]

## Bitcoin issuance and halving math at block 1,000,000

Bitcoin's subsidy schedule is defined in eleven lines of C++ inside Bitcoin Core's `GetBlockSubsidy` function (`src/validation.cpp`):[^6]

```cpp
int halvings = nHeight / consensusParams.nSubsidyHalvingInterval;
if (halvings >= 64)
    return 0;
CAmount nSubsidy = 50 * COIN;
nSubsidy >>= halvings;
return nSubsidy;
```

With `nSubsidyHalvingInterval = 210,000` (`src/kernel/chainparams.cpp`), dividing `1,000,000` by `210,000` gives `halvings = 4` (with a remainder of 160,000 blocks).[^3][^6] That places block 1,000,000 deep inside **Subsidy Era 5**—the fifth issuance era, which began at the fourth halving (block **840,000**, mined 20 April 2024 at 00:09:27 UTC by ViaBTC, the same block that saw the [Runes protocol launch](/blog/runes-launch-halving-2024)):[^12]

- **Block subsidy at height 1,000,000:** **3.125 BTC** (`312,500,000` satoshis), plus transaction fees.[^6]
- **Theoretical cumulative subsidy through block 999,999** (the first 1,000,000 blocks): **20,187,500.000 BTC** (**96.1310%** of the 21,000,000 BTC cap).[^6]
- **Theoretical cumulative subsidy including block 1,000,000** (1,000,001 blocks): **20,187,503.125 BTC** (**96.1310%** of 21,000,000 BTC).[^6]
- **Blocks remaining to the 5th halving (block 1,050,000):** exactly **50,000 blocks** (~347 days at 10 minutes per block, pointing to spring 2028), when the subsidy drops from 3.125 BTC to **1.5625 BTC**.[^3][^6]

For context on how close Bitcoin already is to its asymptotic ceiling: the **20,000,000.000 BTC** theoretical subsidy mark was crossed just nine months ago at **block 939,999**, mined by Foundry USA on **9 March 2026 at 13:22:32 UTC**.[^13] Here is how the cumulative subsidy builds era by era up to block 1,000,000:

| Era | Block heights | Subsidy per block | Blocks counted | Era issuance (BTC) | Cumulative theoretical BTC |
| --- | --- | --- | --- | --- | --- |
| Era 1 | 0 – 209,999 | 50.000 BTC | 210,000 | 10,500,000.000 | 10,500,000.000 |
| Era 2 | 210,000 – 419,999 | 25.000 BTC | 210,000 | 5,250,000.000 | 15,750,000.000 |
| Era 3 | 420,000 – 629,999 | 12.500 BTC | 210,000 | 2,625,000.000 | 18,375,000.000 |
| Era 4 | 630,000 – 839,999 | 6.250 BTC | 210,000 | 1,312,500.000 | 19,687,500.000 |
| Era 5 (to 999,999) | 840,000 – 999,999 | 3.125 BTC | 160,000 | 500,000.000 | **20,187,500.000** |
| **Block 1,000,000** | **1,000,000** | **3.125 BTC** | **1** | **3.125** | **20,187,503.125** |

![Diagram of Subsidy Era 5 from block 840,000 to 1,049,999 at 3.125 BTC, marking the fourth halving, the 20 million BTC mark, the 21 December 2026 snapshot, block 1,000,000, and the fifth halving](/images/blog/bitcoin-block-1000000-era5.svg)

### Why actual spendable supply is slightly lower

The table above gives the *maximum* issuance allowed by `GetBlockSubsidy`. Actual spendable supply on-chain is slightly smaller for three verifiable protocol reasons:

1. **The Genesis block's 50 BTC is unspendable:** Bitcoin Core's `ConnectBlock` in `src/validation.cpp` explicitly skips connecting the Genesis block's transactions to the UTXO set (`// its coinbase is unspendable`).[^6]
2. **Two pre-BIP 30 duplicate coinbases destroyed 100 BTC:** Before BIP 30 outlawed duplicate transaction IDs, blocks **91,842** and **91,880** reused the exact coinbase TXIDs of two earlier blocks, overwriting 100 BTC of unspent coinbase outputs.[^14]
3. **Miners occasionally under-claim the allowed reward:** Consensus enforces a *ceiling*, not a floor. On 30 December 2017 at 12:55:20 UTC, for example, **block 501,726** claimed a total coinbase reward of **0 satoshis**, permanently forfeiting 12.5 BTC.[^15]

Even without a single forfeited satoshi, integer truncation in `nSubsidy >>= halvings` caps Bitcoin's lifetime theoretical issuance across all 33 subsidy eras at **20,999,999.9769 BTC**—0.0231 BTC shy of a round 21 million.[^6]

## Does anything break at block 1,000,000?

**No.** From a consensus standpoint, block 1,000,000 is an ordinary block—neither a halving nor a difficulty adjustment. Dividing `1,000,000` by `2,016` gives `496` with a remainder of `64`, meaning block 1,000,000 falls **64 blocks into difficulty epoch 497** (64 blocks after retarget block 999,936 and 1,952 blocks before retarget block 1,001,952).[^3]

Three protocol fields people often ask about handle height 1,000,000 without blinking:

- **BIP 34 coinbase height encoding stays 3 bytes:** Since 2013, BIP 34 has required every block's coinbase `scriptSig` to begin with the block height as a minimally encoded little-endian signed integer (`CScriptNum`).[^5] In hexadecimal, `1,000,000` is `0x0F4240`, which serializes as `03 40 42 0f` (push 3 bytes, least-significant byte first). Because the highest bit of `0x0F` is `0`, no extra sign byte is needed. As BIP 34 itself notes, the 3-byte prefix (`0x03`) holds all the way to block **8,388,607** (`2^23 - 1`)—more than 140 years away.[^5]
- **`nLockTime` has 99.8% headroom left:** In `src/script/script.h`, `LOCKTIME_THRESHOLD` is `500,000,000`—values below that threshold are interpreted as block heights, and values at or above it as Unix timestamps.[^7] Block 1,000,000 uses just **0.2%** of the block-height locktime range.
- **BIP 68 relative lock-times are unaffected:** Relative block-height timelocks use a 16-bit delta (`0` to `65,535` blocks) measured from a transaction's confirmation height, independent of the absolute height of the chain.[^16]

What *does* change at block 1,000,000 is purely human and presentational: **six digits become seven**. Any block explorer table, wallet UI, CSV script, or custom coinbase parser that hardcoded a 6-character width for block heights will encounter its first 7-digit integer (`1,000,000`)—just as [block 500,000 on 18 December 2017](/blog/bitcoin-block-500000-2017) marked the halfway point to one million during the 2017 cycle.

## Discrepancies & common mistakes

- **"The 1,000,000th block" vs "the 1,000,001st block":** Because Bitcoin starts counting at **block 0** (the Genesis block), **block 999,999** is the 1,000,000th block ever mined, and **block 1,000,000** is the 1,000,001st.[^4][^5] Most headlines will still call block 1,000,000 "the millionth block"; both refer to height `1,000,000`, so check whether a total-block count includes Genesis.
- **"Era 4" vs "Era 5":** In Bitcoin Core's `GetBlockSubsidy`, `halvings` evaluates to `4` at height 1,000,000 (zero-indexed: 0, 1, 2, 3, 4).[^6] In plain English, four halvings have already happened, making this the **fifth subsidy era** (50 → 25 → 12.5 → 6.25 → 3.125 BTC). Both labels describe the same 3.125 BTC reward.
- **Single-day countdown predictions:** Countdown widgets often display a single calendar date (and sometimes an exact hour) months in advance. Because Bitcoin's block arrival is a Poisson process retargeted every 2,016 blocks, any estimate four months out carries a natural drift of roughly plus or minus one to two weeks.[^2][^3]
- **"20,187,503.125 BTC in circulation":** That figure is the *theoretical maximum subsidy* through block 1,000,000 inclusive. Actual spendable supply is lower by at least 150 BTC from the unspendable Genesis coinbase and the two BIP 30 duplicate coinbases, plus under-claimed blocks such as 501,726—before even counting lost private keys.[^6][^14][^15]

Every milestone on the [Bitcoin anniversaries calendar](/blog/bitcoin-anniversaries-calendar)—from the 31 October 2008 whitepaper and the 3 January 2009 Genesis block to the [first halving](/blog/first-bitcoin-halving-2012) and the road to block 1,000,000—is part of one unbroken proof-of-work ledger. If you want to wear the earliest chapters of that history, browse our collection of [Bitcoin T-shirts](/bitcoin-t-shirts): the [Genesis T-Shirt](/products/genesis-t-shirt) with Block 0's *Times* headline, the [Whitepaper T-Shirt](/products/whitepaper-t-shirt) printed with all nine pages of Satoshi's 2008 paper, and the [Pizza T-Shirt](/products/pizza-t-shirt) commemorating 22 May 2010.
