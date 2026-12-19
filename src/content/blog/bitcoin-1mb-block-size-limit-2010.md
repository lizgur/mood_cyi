---
title: "Why Is Bitcoin's Block Size Limit 1 MB? Satoshi's 2010 Commits, Decoded"
meta_title: "Why Is Bitcoin's Block Size Limit 1 MB? The 2010 Origin | MOOD"
description: "Satoshi Nakamoto added Bitcoin's 1,000,000-byte block size limit quietly across three 2010 commits—15 July, 7 September, and 19 September—without mentioning it in a single changelog."
date: "2026-12-19"
author: "Vlad"
image: "/images/metaimage.png"
draft: false
categories:
  - "History"
tags:
  - "Bitcoin"
  - "History"
  - "bitcoin 1mb block size limit"
  - "bitcoin block size limit 2010"
  - "satoshi nakamoto 1mb limit"
  - "MAX_BLOCK_SIZE bitcoin"
  - "why is bitcoin block size 1mb"
  - "block 79400 bitcoin"
  - "jeff garzik block size patch 2010"
  - "bitcoin block weight 4mb"
faq_section_title: "Bitcoin's 1 MB block size limit: quick facts"
faqs:
  - title: "When was Bitcoin's 1 MB block size limit added?"
    content: "Satoshi Nakamoto added `MAX_BLOCK_SIZE = 1000000` on **15 July 2010 at 00:18:45 UTC** (commit `a30b56e`) as a miner block-creation policy only.[^1] He made it a consensus rejection rule on **7 September 2010** (commit `8c9479c`, v0.3.12), activating after block **79,400** (12 September 2010), and removed the height gate on **19 September 2010** (commit `172f006`).[^2][^3][^14]"
  - title: "Was the 1 MB block size limit in the original Bitcoin whitepaper or v0.1?"
    content: "No. Neither the [Bitcoin whitepaper](https://moodcyi.com/blog/bitcoin-whitepaper-explained) nor Bitcoin v0.1 had a 1 MB block size limit. In v0.1, `main.h` only enforced `MAX_SIZE = 0x02000000` (33,554,432 bytes, or 32 MiB).[^5]"
  - title: "Is Bitcoin's original 1 MB limit 1,000,000 bytes or 1,048,576 bytes?"
    content: "It was literally **1,000,000 bytes** (decimal 1 MB, or ~976.56 KiB): `static const unsigned int MAX_BLOCK_SIZE = 1000000;`.[^1]"
  - title: "Why didn't Satoshi mention the 1 MB limit in the 2010 release notes?"
    content: "Satoshi never explained why the cap was omitted from the v0.3.1, v0.3.12, and v0.3.13 announcements and commit messages.[^1][^2][^3][^7][^8][^9] The primary record shows only the code itself—which paired the size cap with `MAX_BLOCK_SIGOPS` and progressive fee scaling—and Satoshi's October 2010 warning not to run an incompatible unilateral patch.[^2][^11]"
  - title: "Did Satoshi say the 1 MB limit could be raised later?"
    content: "Yes. On 3–4 October 2010, replying to Jeff Garzik's 7.17 MB patch on BitcoinTalk, Satoshi wrote: \"We can phase in a change later if we get closer to needing it,\" and sketched a height-activated upgrade (`if (blocknumber > 115000) maxblocksize = largerlimit`).[^11][^12]"
  - title: "Is Bitcoin's block size limit still 1 MB today?"
    content: "No. Segregated Witness (BIP 141), activated at block 481,824 on 24 August 2017, replaced the 1,000,000-byte limit with a **4,000,000-weight-unit** limit (`MAX_BLOCK_WEIGHT`).[^17][^18] Today, Bitcoin blocks routinely exceed 1 MB in raw byte size and can approach 4 MB depending on how much witness data they contain."
after_faq: |
  ## Sources

  1. <span id="source-1"></span>Satoshi Nakamoto (`s_nakamoto`), commit [`a30b56ebe76ffff9f9cc8a6667186179413c6349`](https://github.com/bitcoin/bitcoin/commit/a30b56ebe76ffff9f9cc8a6667186179413c6349) ("fix openssl linkage problems, disable minimize to tray on Linux…", SVN `trunk@103`), 15 Jul 2010, 00:18:45 UTC, GitHub (`bitcoin/bitcoin`): https://github.com/bitcoin/bitcoin/commit/a30b56ebe76ffff9f9cc8a6667186179413c6349
  2. <span id="source-2"></span>Satoshi Nakamoto (`s_nakamoto`), commit [`8c9479c6bbbc38b897dc97de9d04e4d5a5a36730`](https://github.com/bitcoin/bitcoin/commit/8c9479c6bbbc38b897dc97de9d04e4d5a5a36730) ("cleanup, catch some recoverable exceptions and continue -- version 0.3.12 release", SVN `trunk@148`), 7 Sep 2010, 01:12:53 UTC, GitHub (`bitcoin/bitcoin`): https://github.com/bitcoin/bitcoin/commit/8c9479c6bbbc38b897dc97de9d04e4d5a5a36730
  3. <span id="source-3"></span>Satoshi Nakamoto (`s_nakamoto`), commit [`172f006020965ae8763a0610845c051ed1e3b522`](https://github.com/bitcoin/bitcoin/commit/172f006020965ae8763a0610845c051ed1e3b522) ("only accept transactions sent by IP address if -allowreceivebyip is specified", SVN `trunk@156`), 19 Sep 2010, 21:20:34 UTC, GitHub (`bitcoin/bitcoin`): https://github.com/bitcoin/bitcoin/commit/172f006020965ae8763a0610845c051ed1e3b522
  4. <span id="source-4"></span>Satoshi Nakamoto (`s_nakamoto`), commit [`9b8eb4d6907502e9b1e74b62a850a11655d50ab5`](https://github.com/bitcoin/bitcoin/commit/9b8eb4d6907502e9b1e74b62a850a11655d50ab5) ("changed free transactions per block threshold", SVN `trunk@157`), 23 Sep 2010, 16:01:44 UTC, GitHub (`bitcoin/bitcoin`): https://github.com/bitcoin/bitcoin/commit/9b8eb4d6907502e9b1e74b62a850a11655d50ab5
  5. <span id="source-5"></span>Satoshi Nakamoto, [`main.h` line 17](https://github.com/bitcoin/bitcoin/blob/4405b78d6059e536c36974088a8ed4d9f0f29898/main.h) (`static const unsigned int MAX_SIZE = 0x02000000;`), initial commit `4405b78d6059e536c36974088a8ed4d9f0f29898`, GitHub (`bitcoin/bitcoin`): https://github.com/bitcoin/bitcoin/blob/4405b78d6059e536c36974088a8ed4d9f0f29898/main.h
  6. <span id="source-6"></span>Gavin Andresen, commit [`9d2174b6f5f3fac2463c7ebc2dbb9004b3740d23`](https://github.com/bitcoin/bitcoin/commit/9d2174b6f5f3fac2463c7ebc2dbb9004b3740d23) ("version 0.3.1 rc1"), 19 Jul 2010, 01:02:04 UTC, GitHub (`bitcoin/bitcoin`): https://github.com/bitcoin/bitcoin/commit/9d2174b6f5f3fac2463c7ebc2dbb9004b3740d23
  7. <span id="source-7"></span>Satoshi Nakamoto, ["Bitcoin 0.3.1 released,"](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/193/) BitcoinTalk, 15 Jul 2010, 17:05:54 UTC (archived at Satoshi Nakamoto Institute #193): https://satoshi.nakamotoinstitute.org/posts/bitcointalk/193/
  8. <span id="source-8"></span>Satoshi Nakamoto, ["Version 0.3.12,"](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/440/) BitcoinTalk, 7 Sep 2010, 19:17:55 UTC (archived at Satoshi Nakamoto Institute #440): https://satoshi.nakamotoinstitute.org/posts/bitcointalk/440/
  9. <span id="source-9"></span>Satoshi Nakamoto, ["Version 0.3.13, please upgrade,"](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/472/) BitcoinTalk, 1 Oct 2010 (archived at Satoshi Nakamoto Institute #472): https://satoshi.nakamotoinstitute.org/posts/bitcointalk/472/
  10. <span id="source-10"></span>Jeff Garzik and `theymos`, ["[PATCH] increase block size limit,"](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/233/) BitcoinTalk (topic 1347), 3 Oct 2010, 20:13:42–20:28:39 UTC (archived at Satoshi Nakamoto Institute Thread #233): https://satoshi.nakamotoinstitute.org/posts/bitcointalk/threads/233/
  11. <span id="source-11"></span>Satoshi Nakamoto, ["Re: [PATCH] increase block size limit,"](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/478/) BitcoinTalk, 3 Oct 2010, 21:07:28 UTC (archived at Satoshi Nakamoto Institute #478): https://satoshi.nakamotoinstitute.org/posts/bitcointalk/478/
  12. <span id="source-12"></span>Satoshi Nakamoto, ["Re: [PATCH] increase block size limit,"](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/485/) BitcoinTalk, 4 Oct 2010, 19:48:40 UTC (archived at Satoshi Nakamoto Institute #485): https://satoshi.nakamotoinstitute.org/posts/bitcointalk/485/
  13. <span id="source-13"></span>Bitcoin on-chain data via mempool.space: [block 67,482](https://mempool.space/block/0000000001e326853f7fda39f4d25feb5a6a8421837e57dad61cd2fd709a167d) (`0000000001e326853f7fda39f4d25feb5a6a8421837e57dad61cd2fd709a167d`, 15 Jul 2010, 00:17:19 UTC, 1 tx, 216 bytes) and [block 67,483](https://mempool.space/block/0000000003aff12575a4f7902df877761a7303f9f131a4743024ac094a709f06) (`0000000003aff12575a4f7902df877761a7303f9f131a4743024ac094a709f06`, 15 Jul 2010, 00:19:06 UTC, 3 txs, 699 bytes): https://mempool.space/block/0000000003aff12575a4f7902df877761a7303f9f131a4743024ac094a709f06
  14. <span id="source-14"></span>Bitcoin on-chain data via mempool.space: [block 79,400](https://mempool.space/block/000000000021d821ec06be7173f413690bc5c4bc648dfa70b3b6763236f055b7) (`000000000021d821ec06be7173f413690bc5c4bc648dfa70b3b6763236f055b7`, 12 Sep 2010, 22:37:01 UTC, 3 txs, 844 bytes) and [block 79,401](https://mempool.space/block/0000000000539783559ffe9cf1d7fdc316e52ba267cc9e4ca20cb4ed83d27af5) (`0000000000539783559ffe9cf1d7fdc316e52ba267cc9e4ca20cb4ed83d27af5`, 12 Sep 2010, 22:53:07 UTC, 13 txs, 3,277 bytes): https://mempool.space/block/0000000000539783559ffe9cf1d7fdc316e52ba267cc9e4ca20cb4ed83d27af5
  15. <span id="source-15"></span>Bitcoin on-chain data via mempool.space: [block 115,000](https://mempool.space/block/000000000000e58392f3b59350e72cdaa81655460a0bd5547319522702799993) (`000000000000e58392f3b59350e72cdaa81655460a0bd5547319522702799993`, 25 Mar 2011, 15:27:29 UTC, 5 txs, 1,247 bytes): https://mempool.space/block/000000000000e58392f3b59350e72cdaa81655460a0bd5547319522702799993
  16. <span id="source-16"></span>Jeff Garzik, [BIP 102: "Block size increase to 2MB,"](https://github.com/bitcoin/bips/blob/master/bip-0102.mediawiki) 23 Jun 2015, GitHub (`bitcoin/bips`): https://github.com/bitcoin/bips/blob/master/bip-0102.mediawiki
  17. <span id="source-17"></span>Eric Lombrozo, Johnson Lau, and Pieter Wuille, [BIP 141: "Segregated Witness (Consensus layer),"](https://github.com/bitcoin/bips/blob/master/bip-0141.mediawiki) GitHub (`bitcoin/bips`): https://github.com/bitcoin/bips/blob/master/bip-0141.mediawiki — activated at [block 481,824](https://mempool.space/block/0000000000000000001c8018d9cb3b742ef25114f27563e3fc4a1902167f9893) (`0000000000000000001c8018d9cb3b742ef25114f27563e3fc4a1902167f9893`, 24 Aug 2017, 01:57:37 UTC, 1,866 txs, 989,323 bytes, 3,954,880 weight units): https://mempool.space/block/0000000000000000001c8018d9cb3b742ef25114f27563e3fc4a1902167f9893
  18. <span id="source-18"></span>Bitcoin Core, [`src/consensus/consensus.h`](https://github.com/bitcoin/bitcoin/blob/master/src/consensus/consensus.h) (`MAX_BLOCK_WEIGHT{4'000'000}`, `MAX_BLOCK_SERIALIZED_SIZE{4'000'000}`, `MAX_BLOCK_SIGOPS_COST{80'000}`), GitHub (`bitcoin/bitcoin`): https://github.com/bitcoin/bitcoin/blob/master/src/consensus/consensus.h
---

**Satoshi Nakamoto introduced Bitcoin's 1,000,000-byte ("1 MB") block size limit in stages between 15 July and 19 September 2010—not at Bitcoin's 2009 launch—and never mentioned the cap in any of the three commit messages or release announcements that shipped it.**[^1][^2][^3][^7][^8][^9] Before July 2010, Bitcoin blocks were bounded only by a general 32 MiB serialization ceiling (`MAX_SIZE = 0x02000000`, or 33,554,432 bytes).[^5] Seven years later, Segregated Witness (BIP 141) replaced the 1,000,000-byte cap with a 4,000,000-weight-unit limit at block 481,824 on 24 August 2017.[^17][^18]

Few lines of C++ have started bigger arguments than `static const unsigned int MAX_BLOCK_SIZE = 1000000;`. Yet most retellings compress three separate 2010 code changes into a single date, confuse decimal megabytes with binary mebibytes, and treat later speculation about Satoshi's motives as if it were written in the original changelog. The primary record—Git commits, BitcoinTalk release posts, and the 2010 blockchain itself—tells a much sharper story.

![Plain typographic illustration of a Bitcoin block](/images/metaimage.png)

## The 2010 block size limit at a glance

| Detail | Verified record |
| --- | --- |
| **Original pre-July 2010 ceiling** | `MAX_SIZE = 0x02000000` (33,554,432 bytes / 32 MiB) in `main.h`[^5] |
| **Constant added (miner policy only)** | 15 July 2010, 00:18:45 UTC — commit `a30b56e` (SVN `trunk@103`), `MAX_BLOCK_SIZE = 1000000`[^1] |
| **Exact size of the cap** | 1,000,000 bytes (decimal 1 MB, or ~976.56 KiB — not 1,048,576 bytes)[^1] |
| **Real block sizes that hour** | Block 67,482 (00:17:19 UTC): 216 bytes; Block 67,483 (00:19:06 UTC): 699 bytes[^13] |
| **Consensus rule added (height-gated)** | 7 September 2010, 01:12:53 UTC — commit `8c9479c` (SVN `trunk@148`, v0.3.12), `nHeight > 79400`[^2] |
| **First block governed by consensus cap** | Block 79,401 — 12 September 2010, 22:53:07 UTC (13 txs, 3,277 bytes)[^14] |
| **Height gate removed (unconditional)** | 19 September 2010, 21:20:34 UTC — commit `172f006` (SVN `trunk@156`), moved into `CheckBlock()`[^3] |
| **Miner soft cap lowered to 500 KB** | 23 September 2010, 16:01:44 UTC — commit `9b8eb4d` (SVN `trunk@157`), `MAX_BLOCK_SIZE_GEN = MAX_BLOCK_SIZE/2`[^4] |
| **Garzik's ~7.17 MB patch & Satoshi's reply** | 3–4 October 2010 on BitcoinTalk (topic 1347): "We can phase in a change later if we get closer to needing it"[^10][^11][^12] |
| **Replaced by block weight (4 MWU)** | 24 August 2017, 01:57:37 UTC — SegWit (BIP 141) at block 481,824[^17][^18] |

## Before July 2010: Bitcoin's 32 MiB ceiling

Bitcoin did not launch with a 1 MB block size limit. In the initial [Bitcoin v0.1 release](https://moodcyi.com/blog/bitcoin-v0-1-release-2009) codebase, `main.h` defined a single network serialization constant:

```cpp
static const unsigned int MAX_SIZE = 0x02000000;
```

In decimal, `0x02000000` is **33,554,432 bytes**—exactly 32 mebibytes (32 MiB).[^5] `CBlock::CheckBlock()` checked that a block was non-empty and that neither its transaction count nor its serialized size exceeded `MAX_SIZE`.[^2]

In practice, early blocks were nowhere near 32 MiB—or even 1 MB. Throughout 2009 and the first half of 2010, most blocks contained only the coinbase transaction (around 216 bytes) or a handful of transfers.

## Step 1: 15 July 2010 — the quiet miner soft cap (`a30b56e`)

On **15 July 2010 at 00:18:45 UTC**, Satoshi Nakamoto pushed SVN revision `trunk@103` (Git commit `a30b56ebe76ffff9f9cc8a6667186179413c6349`).[^1] The commit message did not mention blocks, block sizes, or scaling at all:

> "fix openssl linkage problems, disable minimize to tray on Linux because it has too many problems including a CPU peg bug"[^1]

Tucked inside that seven-file diff were two critical additions. In `main.h`, directly beneath `MAX_SIZE = 0x02000000;`, Satoshi added one line:

```cpp
static const unsigned int MAX_BLOCK_SIZE = 1000000;
```

And in `main.cpp`, inside `BitcoinMiner()`, Satoshi added three lines so newly mined blocks would stop adding transactions once they approached the ceiling:

```cpp
unsigned int nTxSize = ::GetSerializeSize(tx, SER_NETWORK);
if (nBlockSize + nTxSize >= MAX_BLOCK_SIZE - 10000)
    continue;
```

Two details in that commit are often missed:

1. **It was a mining policy, not yet a consensus rule.** Commit `a30b56e` did *not* change `CheckBlock()` or `AcceptBlock()`. Nodes running this code stopped building blocks above ~990,000 bytes, but they would still accept an incoming block larger than 1,000,000 bytes from another miner.[^1]
2. **Real blocks were tiny that night.** On-chain data shows block **67,482** (mined at `2010-07-15 00:17:19 UTC`, 86 seconds before the commit) had 1 transaction and weighed **216 bytes**; block **67,483** (mined at `00:19:06 UTC`, 21 seconds after the commit) had 3 transactions and weighed **699 bytes**—less than 0.07% of the new cap.[^13]

Later that same day, at **17:05:54 UTC on 15 July 2010**, Satoshi announced **Bitcoin 0.3.1** on BitcoinTalk as "a bugfix maintenance release."[^7] The changelog listed a Portuguese translation, a Windows non-ASCII username fix, Laszlo Hanyecz's thread-priority fix, `libcrypto` linkage, and Gavin Andresen's startup option—with zero mention of `MAX_BLOCK_SIZE`.[^7] (Gavin Andresen's parallel Git mirror commit `9d2174b` for `version 0.3.1 rc1` carries the same diff four days later, on 19 July 2010.)[^6]

![Side-by-side comparison card: decimal 1 MB (1,000,000 bytes, Satoshi's MAX_BLOCK_SIZE) versus binary 1 MiB (1,048,576 bytes) and Bitcoin's original MAX_SIZE ceiling (0x02000000 = 33,554,432 bytes)](/images/blog/bitcoin-1mb-block-size-limit-2010-comparison.svg)

## Step 2: 7 September 2010 — consensus enforcement at block 79,400 (`8c9479c`)

Nearly eight weeks later—and three weeks after the [August 2010 value overflow incident](https://moodcyi.com/blog/bitcoin-value-overflow-incident-2010)—Satoshi turned the 1,000,000-byte limit into a consensus rule.

On **7 September 2010 at 01:12:53 UTC**, Satoshi committed SVN `trunk@148` (Git commit `8c9479c6bbbc38b897dc97de9d04e4d5a5a36730`, released as **version 0.3.12**).[^2] Again, the commit message gave no hint of a block size rule: `"cleanup, catch some recoverable exceptions and continue -- version 0.3.12 release"`.[^2]

Inside `CBlock::AcceptBlock()` in `main.cpp`, however, Satoshi added two height-gated rejection checks:

```cpp
// Check size
if (nHeight > 79400 && ::GetSerializeSize(*this, SER_NETWORK) > MAX_BLOCK_SIZE)
    return error("AcceptBlock() : over size limit");

// Check that it's not full of nonstandard transactions
if (nHeight > 79400 && GetSigOpCount() > MAX_BLOCK_SIGOPS)
    return error("AcceptBlock() : too many nonstandard transactions");
```

The same commit defined `MAX_BLOCK_SIGOPS = MAX_BLOCK_SIZE/50` (20,000 signature operations per block) and introduced progressive fee scaling in `main.h` (`// Raise the price as the block approaches full`) once a block passed half of `MAX_BLOCK_SIZE`.[^2]

At the time of the commit, the chain was near height 78,440 (block 78,440 was mined at `2010-09-07 01:49:49 UTC`), giving nodes roughly five days before height 79,400 arrived.[^2] Yet when Satoshi announced **Version 0.3.12** on BitcoinTalk at **19:17:55 UTC on 7 September 2010**, the release notes listed only JSON-RPC error objects, CLI exit codes, `backupwallet`, and exception recovery—still not a word about `MAX_BLOCK_SIZE` or block 79,400.[^8]

Five days later, **block 79,400** was mined on **12 September 2010 at 22:37:01 UTC** (3 transactions, 844 bytes).[^14] Sixteen minutes later, **block 79,401** (`2010-09-12 22:53:07 UTC`, 13 transactions, 3,277 bytes) became the very first Bitcoin block legally bound by the 1,000,000-byte consensus rule.[^14]

## Step 3: 19–23 September 2010 — unconditional rule (`172f006`) and the 500 KB miner cap (`9b8eb4d`)

Once the network was safely past block 79,400, Satoshi made the cap permanent and unconditional.

On **19 September 2010 at 21:20:34 UTC**, in SVN `trunk@156` (commit `172f006020965ae8763a0610845c051ed1e3b522`, commit message `"only accept transactions sent by IP address if -allowreceivebyip is specified"`), Satoshi deleted the `nHeight > 79400` checks from `AcceptBlock()` and moved both limits into `CBlock::CheckBlock()`—the context-free validation routine that runs before a node even saves an orphan block:[^3]

```cpp
if (vtx.empty() || vtx.size() > MAX_BLOCK_SIZE || ::GetSerializeSize(*this, SER_NETWORK) > MAX_BLOCK_SIZE)
    return error("CheckBlock() : size limits failed");
```

Four days later, on **23 September 2010 at 16:01:44 UTC** (commit `9b8eb4d6907502e9b1e74b62a850a11655d50ab5`, `"changed free transactions per block threshold"`), Satoshi added `MAX_BLOCK_SIZE_GEN = MAX_BLOCK_SIZE/2` (500,000 bytes) in `main.h` and switched `BitcoinMiner()` to cap newly generated blocks at `MAX_BLOCK_SIZE_GEN`, while also tightening free-transaction space.[^4] When **Version 0.3.13** was announced on **1 October 2010**, Satoshi's changelog once again made no mention of the block size cap.[^9]

## 3–4 October 2010: Jeff Garzik's 7 MB patch and Satoshi's "phase in" reply

The first public debate over the 1,000,000-byte cap erupted on BitcoinTalk two days after v0.3.13 shipped.

On **3 October 2010 at 20:13:42 UTC**, developer Jeff Garzik posted a thread titled `[PATCH] increase block size limit` (topic 1347), arguing: "We should be able to at least match Paypal's average transaction rate..."[^10] His patch replaced `1000000` with:

```cpp
static const unsigned int TX_PER_MINUTE = 1400;
static const unsigned int TX_AVG_SIZE_GUESS = 256;
static const unsigned int MAX_BLOCK_SIZE =
    TX_PER_MINUTE * TX_AVG_SIZE_GUESS * 10 * 2;
```

That product equals **7,168,000 bytes** (~7.17 MB).[^10] Fifteen minutes later (20:28:39 UTC), forum admin `theymos` replied with one sentence: "Applying this patch will make you incompatible with other Bitcoin clients."[^10]

Satoshi weighed in at **21:07:28 UTC on 3 October 2010**:

> "+1 theymos. Don't use this patch, it'll make you incompatible with the network, to your own detriment. We can phase in a change later if we get closer to needing it."[^11]

When Garzik pushed back—calling the limit "a marketing thing" because it was hard to get people to buy into a system that appeared technically capped—Satoshi returned the next day, **4 October 2010 at 19:48:40 UTC**, and sketched how a future hard-fork increase could be coordinated:

> "It can be phased in, like:
> `if (blocknumber > 115000)`
> `    maxblocksize = largerlimit`
> It can start being in versions way ahead, so by the time it reaches that block number and goes into effect, the older versions that don't have it are already obsolete. When we're near the cutoff block number, I can put an alert to old versions to make sure they know they have to upgrade."[^12]

Block **115,000** arrived on **25 March 2011 at 15:27:29 UTC**—with 5 transactions and a total size of **1,247 bytes**.[^15] By then, no increase was needed, and Satoshi was weeks away from his final emails. The 1,000,000-byte constant stayed untouched in consensus code for nearly seven years.

## Why did Satoshi add the 1 MB limit? What the primary record shows—and doesn't

Because Satoshi never wrote a public rationale in the July or September 2010 commits or release notes, later debates often filled the gap with competing theories. Keeping strictly to what is directly observable in the 2010 source code:

- **Anti-spam and DoS protection is visible right beside the cap.** Commit `8c9479c` paired `MAX_BLOCK_SIZE` with `MAX_BLOCK_SIGOPS = MAX_BLOCK_SIZE/50` (to block blocks stuffed with expensive signature-checking operations) and a steep fee multiplier as a block approached full, while `9b8eb4d` explicitly tightened free-transaction thresholds alongside `MAX_BLOCK_SIZE_GEN`.[^2][^4]
- **Satoshi never stated in 2010 that 1,000,000 bytes was meant to be permanent.** On 3–4 October 2010, he explicitly described phasing in a larger limit via a future block-height cutoff if the network got closer to needing it.[^11][^12]
- **Nor did Satoshi leave a formula for when or how big an increase should be.** When blocks finally began approaching 1,000,000 bytes years later, that silence—combined with the fact that raising `MAX_BLOCK_SIZE` directly requires a backward-incompatible hard fork—helped trigger the 2015–2017 Blocksize War (including Garzik's own 2015 2 MB proposal, BIP 102, which never activated).[^16]

## From 1 MB to 4 million weight units (2017–today)

The 1,000,000-byte rule outlived early scares like the [March 2013 chain fork](https://moodcyi.com/blog/bitcoin-chain-fork-march-2013), when a large block at height 225,430 split v0.8 and v0.7 nodes over Berkeley DB lock limits rather than `MAX_BLOCK_SIZE`. Its real turning point came in August 2017:

1. **1 August 2017 — Bitcoin Cash forks off.** Supporters of a direct hard-fork block size increase split from Bitcoin at block 478,559 to launch [Bitcoin Cash](https://moodcyi.com/blog/bitcoin-cash-fork-2017) with an 8 MB cap.
2. **24 August 2017 — SegWit replaces `MAX_BLOCK_SIZE` with block weight.** At block **481,824** (`01:57:37 UTC`), [Segregated Witness (BIP 141)](https://moodcyi.com/blog/segwit-activation-2017) activated as a soft fork, replacing the 1,000,000-byte limit with `MAX_BLOCK_WEIGHT = 4,000,000` weight units (`Base size * 3 + Total size`).[^17][^18] Non-witness data stays under 1,000,000 bytes so legacy nodes remain compatible, while witness data is discounted, allowing real blocks to exceed 1 MB—even reaching nearly 4 MB, as in the [February 2023 Taproot Wizard block](https://moodcyi.com/blog/largest-bitcoin-block-taproot-wizard-2023).

In Bitcoin Core's `src/consensus/consensus.h` today, `MAX_BLOCK_SIZE = 1000000` is gone, replaced by `MAX_BLOCK_WEIGHT{4'000'000}`, `MAX_BLOCK_SERIALIZED_SIZE{4'000'000}`, and `MAX_BLOCK_SIGOPS_COST{80'000}`.[^18]

## Common discrepancies in the record

- **14 July vs. 15 July 2010:** Several secondary summaries date `MAX_BLOCK_SIZE` to **14 July 2010**. The Git/SVN commit timestamp for `a30b56e` is **`2010-07-15 00:18:45 UTC`**—which fell on the evening of 14 July in U.S. time zones (20:18 EDT / 17:18 PDT), explaining the one-day offset.[^1]
- **15 July vs. 19 July 2010:** Some histories point to Gavin Andresen's commit `9d2174b` (**19 July 2010, 01:02:04 UTC**, `version 0.3.1 rc1`), which mirrored Satoshi's change four days after Satoshi's original SVN commit `a30b56e` and v0.3.1 release post on 15 July.[^1][^6][^7]
- **19 September vs. 20 September 2010:** A few timelines date the removal of the `79400` height gate to 20 September; commit `172f006` is stamped **`2010-09-19 21:20:34 UTC`**.[^3]
- **1 MB (1,000,000 bytes) vs. 1 MiB (1,048,576 bytes):** Satoshi wrote `1000000` in base 10—not `1024 * 1024`.[^1] Calling it "1 MB" is accurate only in the decimal SI sense (~0.954 MiB).
- **"Added as a consensus rule on 15 July 2010":** Commit `a30b56e` only capped blocks *generated* by `BitcoinMiner()` (at `MAX_BLOCK_SIZE - 10000`). Consensus rejection of blocks over 1,000,000 bytes was committed on **7 September 2010** (`8c9479c`) and took effect after block **79,400** on **12 September 2010**.[^1][^2][^14]

![Three-step code timeline of Satoshi's 2010 block size commits: a30b56e (15 Jul 2010, miner soft cap at 990,000 bytes), 8c9479c (7 Sep 2010, AcceptBlock consensus check for nHeight > 79400), and 172f006 (19 Sep 2010, unconditional CheckBlock rule)](/images/blog/bitcoin-1mb-block-size-limit-2010-timeline.svg)

Bitcoin's early years are packed with quiet decisions that shaped everything that followed—from the [Genesis block headline](https://moodcyi.com/blog/genesis-block-message-chancellor-on-brink) and the [nine-page whitepaper](https://moodcyi.com/blog/bitcoin-whitepaper-explained) to the [2008–2010 timeline](https://moodcyi.com/blog/bitcoin-history-timeline-2008-2010) that gave us `MAX_BLOCK_SIZE = 1000000`. If you want to wear real Bitcoin history instead of generic crypto slogans, explore the [MOOD Bitcoin T-shirts collection](https://moodcyi.com/bitcoin-t-shirts)—including the [Genesis T-Shirt](https://moodcyi.com/products/genesis-t-shirt), the [Whitepaper T-Shirt](https://moodcyi.com/products/whitepaper-t-shirt), and the [Pizza T-Shirt](https://moodcyi.com/products/pizza-t-shirt).
