---
title: "When Did Bitcoin Cash Fork From Bitcoin? Blocks 478,558 and 478,559, 1 August 2017"
meta_title: "Bitcoin Cash Fork: 1 Aug 2017, Block 478,559 Decoded | MOOD"
description: "Bitcoin Cash split from Bitcoin on 1 Aug 2017. Last shared block: 478,558 (13:16 UTC). First BCH block: 478,559 (18:12 UTC, 1.9 MB). Why it took five hours."
date: "2026-12-12"
author: "Vlad"
image: "/images/metaimage.png"
draft: false
categories:
  - "History"
tags:
  - "Bitcoin"
  - "History"
  - "bitcoin cash fork"
  - "when did bitcoin cash fork"
  - "bitcoin cash split date"
  - "bitcoin cash fork block"
  - "block 478559"
  - "block 478558"
  - "first bitcoin cash block"
  - "uahf"
  - "bitcoin abc"
  - "bitcoin abc 0.14.6"
  - "sighash_forkid replay protection"
  - "bitcoin cash coinbase message"
  - "bch fork 2017"
faq_section_title: "Bitcoin Cash fork: quick facts"
faqs:
  - title: "When did Bitcoin Cash fork from Bitcoin?"
    content: "On 1 August 2017. The last shared block is 478,558, timestamped 13:16:14 UTC. The first Bitcoin Cash block, a different 478,559, has the timestamp 18:12:41 UTC.[^4][^5]"
  - title: "What was the Bitcoin Cash fork block?"
    content: "Block 478,559 on the Bitcoin Cash chain, hash 000000000000000000651ef99cb9fcbe0dadde1d424bd9f15ff20136191a5eec. It is 1,915,175 bytes with 6,985 transactions and was mined by ViaBTC.[^5][^6]"
  - title: "Why didn't the split happen at exactly 12:20 UTC?"
    content: "The activation time was checked against median time past, not the clock. Block 478,558 was the first block whose MTP (12:37:28 UTC) had passed 12:20, so the following block was the first that had to follow the new rules.[^1][^3][^4]"
  - title: "Why did the first Bitcoin Cash block take so long?"
    content: "The fork block had to be bigger than 1,000,000 bytes, and it had to be mined by miners running the new rules, at the same difficulty as block 478,558. It came 4 h 56 min 27 s after block 478,558 (our arithmetic).[^1][^3][^5]"
  - title: "What does the first Bitcoin Cash block's coinbase say?"
    content: "\"/ViaBTC/Welcome to the world, Shuya Yang!/\". ViaBTC posted the same greeting on X, adding \"And Bitcoin cash!\"[^5][^7] We found no source that explains the name."
  - title: "What software created Bitcoin Cash?"
    content: "Bitcoin ABC, the first implementation of the UAHF spec. It was announced at The Future of Bitcoin conference in Arnhem (r/BitcoinABC post, 1 July 2017). The last release before the fork was 0.14.6, out on 29 July 2017.[^9][^12][^13][^15]"
  - title: "What is SIGHASH_FORKID?"
    content: "The replay protection in UAHF spec v1.6. After the fork, Bitcoin Cash transactions must set bit 6 (0x40) of the signature hash type and use an adapted BIP 143 digest, so ordinary BTC-chain signatures aren't valid on Bitcoin Cash. Going the other way would need what the spec calls \"a counter hard fork by legacy chains\".[^1]"
  - title: "Is Bitcoin Cash the \"real\" Bitcoin?"
    content: "That depends on who you ask, and this post doesn't take a side. What the data shows is that both chains share every block up to 478,558 and diverge from 478,559.[^4][^5]"
after_faq: |
  ## Sources

  1. <span id="source-1"></span>bitcoincash.org, ["UAHF Technical Specification,"](https://github.com/bitcoincashorg/bitcoincash.org/blob/master/spec/uahf-technical-spec.md) version 1.6, dated 2017-07-24 (activation 1501590000; definitions of MTP and fork block; REQ-2, REQ-3, REQ-4-1, REQ-6-1 to REQ-6-4, REQ-7), fetched 12 Dec 2026: https://github.com/bitcoincashorg/bitcoincash.org/blob/master/spec/uahf-technical-spec.md (raw: https://raw.githubusercontent.com/bitcoincashorg/bitcoincash.org/master/spec/uahf-technical-spec.md)
  2. <span id="source-2"></span>Bitcoin ABC, tag v0.14.6, [src/consensus/consensus.h](https://github.com/Bitcoin-ABC/bitcoin-abc/blob/v0.14.6/src/consensus/consensus.h) (`ONE_MEGABYTE = 1000000`, `LEGACY_MAX_BLOCK_SIZE`, `DEFAULT_MAX_BLOCK_SIZE = 8 * ONE_MEGABYTE`, `DEFAULT_UAHF_START_TIME = 1501590000`): https://github.com/Bitcoin-ABC/bitcoin-abc/blob/v0.14.6/src/consensus/consensus.h
  3. <span id="source-3"></span>Bitcoin ABC, tag v0.14.6, [src/validation.cpp](https://github.com/Bitcoin-ABC/bitcoin-abc/blob/v0.14.6/src/validation.cpp) (`IsUAHFenabled`: `nMedianTimePast >= config.GetUAHFStartTime()`; fork block ≤ `LEGACY_MAX_BLOCK_SIZE` rejected as `bad-blk-too-small`): https://github.com/Bitcoin-ABC/bitcoin-abc/blob/v0.14.6/src/validation.cpp
  4. <span id="source-4"></span>mempool.space API, BTC-chain blocks 478,545–478,560, fetched 12 Dec 2026. Block 478,558: hash 0000000000000000011865af4122fe3b144e2cbeea86142e8ff2fb4107352d43, timestamp 1501593374, mediantime 1501591048, bits 402736949, 135,661 bytes, pool BTC.com (label CloverPool). Block 478,559: hash 00000000000000000019f112ec0a9982926f1258cdcc558dd7c3b7e5dc7fa148, timestamp 1501593780, 272,502 bytes, pool ViaBTC: https://mempool.space/block/0000000000000000011865af4122fe3b144e2cbeea86142e8ff2fb4107352d43 (API: https://mempool.space/api/v1/block/0000000000000000011865af4122fe3b144e2cbeea86142e8ff2fb4107352d43)
  5. <span id="source-5"></span>Blockchair API, [raw Bitcoin Cash block 478,559](https://api.blockchair.com/bitcoin-cash/raw/block/478559) (1,915,175 bytes), fetched 12 Dec 2026 and parsed by us: header double-SHA256 = 000000000000000000651ef99cb9fcbe0dadde1d424bd9f15ff20136191a5eec; previous block 000…352d43; time 1501611161; bits 0x18014735; 6,985 transactions; Merkle root recomputed and matching; no SegWit-serialized transactions; coinbase txid 220e50ede1bc15f6c8770876cf2c6b6431f66ebeec2f0b88e6fc790ba22db8a4, 64-byte scriptSig, one output of 1,439,738,726 sats: https://api.blockchair.com/bitcoin-cash/raw/block/478559
  6. <span id="source-6"></span>Blockchair API, Bitcoin Cash block dashboards 478,558 (same hash as BTC 478,558; median_time 2017-08-01 12:37:28; guessed_miner BTC.com), 478,559 (time 2017-08-01 18:12:41; 1,915,175 bytes; 6,985 tx; reward 1,439,738,726, fees 189,738,726; guessed_miner ViaBTC) and 478,560 (000000000000000000b15ad892af8f6aca4462d46d0b6e5884cadc033c8f257b; 18:33:06; 43,055 bytes; 75 tx; ViaBTC), fetched 12 Dec 2026: https://api.blockchair.com/bitcoin-cash/dashboards/block/478559 (web: https://blockchair.com/bitcoin-cash/block/478559)
  7. <span id="source-7"></span>ViaBTC (@ViaBTC) on X, ["Welcome to the world, Shuya Yang! And Bitcoin cash!"](https://x.com/ViaBTC/status/892448476826435585), 1 August 2017, created_at 2017-08-01T18:14:32Z (read via the X API, 12 Dec 2026): https://x.com/ViaBTC/status/892448476826435585
  8. <span id="source-8"></span>Jamie Redman, ["Fork Watch: First Bitcoin Cash Block Mined Included Over 6K Transactions,"](https://news.bitcoin.com/fork-watch-first-bitcoin-cash-block-mined-clears-over-6k-transactions/) Bitcoin.com News, 1 August 2017 (datePublished 2017-08-01T20:17:37Z): https://news.bitcoin.com/fork-watch-first-bitcoin-cash-block-mined-clears-over-6k-transactions/
  9. <span id="source-9"></span>u/ftrader, ["Bitcoin ABC (Adjustable Blocksize Cap) announced by /u/deadalnix (TFOB talk),"](https://www.reddit.com/r/BitcoinABC/comments/6ko2cp/bitcoin_abc_adjustable_blocksize_cap_announced_by/) r/BitcoinABC, 1 July 2017 (created 1498928095 = 16:54:55 UTC), with ftrader's first comment (1498928180); read via the Arctic Shift Reddit archive: https://www.reddit.com/r/BitcoinABC/comments/6ko2cp/bitcoin_abc_adjustable_blocksize_cap_announced_by/ (archive: https://arctic-shift.photon-reddit.com/api/posts/ids?ids=6ko2cp)
  10. <span id="source-10"></span>Jamie Redman, ["Segwit2x Beta Released and New UAHF Code Proposal 'ABC' Removes 1MB-Limit,"](https://news.bitcoin.com/segwit2x-beta-released-as-new-uahf-code-proposal-abc-removes-1mb-limit/) Bitcoin.com News, 2 July 2017: https://news.bitcoin.com/segwit2x-beta-released-as-new-uahf-code-proposal-abc-removes-1mb-limit/
  11. <span id="source-11"></span>Bitcoin ABC 0.14.2 [release notes](https://docs.bitcoincashnode.org/doc/release-notes/release-notes-0.14.2/) (archived in the Bitcoin Cash Node documentation): https://docs.bitcoincashnode.org/doc/release-notes/release-notes-0.14.2/
  12. <span id="source-12"></span>Bitcoin ABC 0.14.6 [release notes](https://docs.bitcoincashnode.org/doc/release-notes/release-notes-0.14.6/) (archived in the Bitcoin Cash Node documentation): https://docs.bitcoincashnode.org/doc/release-notes/release-notes-0.14.6/
  13. <span id="source-13"></span>u/ftrader, ["Bitcoin ABC 0.14.6 is out,"](https://www.reddit.com/r/BitcoinABC/comments/6q8glz/bitcoin_abc_0146_is_out/) r/BitcoinABC, 29 July 2017 (created 1501294960 = 02:22:40 UTC); read via the Arctic Shift Reddit archive: https://www.reddit.com/r/BitcoinABC/comments/6q8glz/bitcoin_abc_0146_is_out/ (archive: https://arctic-shift.photon-reddit.com/api/posts/ids?ids=6q8glz)
  14. <span id="source-14"></span>freetrader, ["freetrader's ABC dispatches - volume 6: Signatures of sixth Bitcoin ABC binary release (29 July 2017)"](https://ftrader.github.io/posts/bitcoin_abc/20170729-bitcoin-abc-0006-1.html): https://ftrader.github.io/posts/bitcoin_abc/20170729-bitcoin-abc-0006-1.html
  15. <span id="source-15"></span>Bitcoin ABC on GitHub, tag v0.14.6 → commit a46e63c2bb3d189beb846a8d34a0d33fd563fa7b, ["Add release notes for 0.14.6"](https://github.com/Bitcoin-ABC/bitcoin-abc/commit/a46e63c2bb3d189beb846a8d34a0d33fd563fa7b) (authored 2017-07-28T13:44:34Z, committed 2017-07-29T00:02:02Z, Amaury Sechet): https://github.com/Bitcoin-ABC/bitcoin-abc/commit/a46e63c2bb3d189beb846a8d34a0d33fd563fa7b
  16. <span id="source-16"></span>download.bitcoinabc.org, [0.14.6 directory](https://download.bitcoinabc.org/0.14.6/) (build .yml files dated 29-Jul-2017): https://download.bitcoinabc.org/0.14.6/
  17. <span id="source-17"></span>Bitcoin ABC 0.14.5 [release notes](https://docs.bitcoincashnode.org/doc/release-notes/release-notes-0.14.5/) (archived in the Bitcoin Cash Node documentation): https://docs.bitcoincashnode.org/doc/release-notes/release-notes-0.14.5/
  18. <span id="source-18"></span>Aaron van Wirdum, ["The Future Of 'Bitcoin Cash:' An Interview With Bitcoin ABC Lead Developer Amaury Séchet,"](https://bitcoinmagazine.com/technical/future-bitcoin-cash-interview-bitcoin-abc-lead-developer-amaury-sechet) Bitcoin Magazine, 28 July 2017: https://bitcoinmagazine.com/technical/future-bitcoin-cash-interview-bitcoin-abc-lead-developer-amaury-sechet
  19. <span id="source-19"></span>Jamie Redman, ["Block 478,559: Bitcoin Cash Fans Worldwide Celebrate the Cryptocurrency's 3rd Anniversary,"](https://news.bitcoin.com/block-478559-bitcoin-cash-fans-worldwide-celebrate-the-cryptocurrencys-3rd-anniversary/) Bitcoin.com News, 1 August 2020: https://news.bitcoin.com/block-478559-bitcoin-cash-fans-worldwide-celebrate-the-cryptocurrencys-3rd-anniversary/
  20. <span id="source-20"></span>Bitcoin ABC, tag v0.14.6, [src/chainparams.cpp](https://github.com/Bitcoin-ABC/bitcoin-abc/blob/v0.14.6/src/chainparams.cpp) (`ANTI_REPLAY_COMMITMENT = "Bitcoin: A Peer-to-Peer Electronic Cash System"`; mainnet `antiReplayOpReturnSunsetHeight = 530000`): https://github.com/Bitcoin-ABC/bitcoin-abc/blob/v0.14.6/src/chainparams.cpp
  21. <span id="source-21"></span>Satoshi Nakamoto, ["Bitcoin: A Peer-to-Peer Electronic Cash System"](https://bitcoin.org/bitcoin.pdf) (PDF, title page): https://bitcoin.org/bitcoin.pdf
  22. <span id="source-22"></span>[BIP 148](https://github.com/bitcoin/bips/blob/master/bip-0148.mediawiki), "Mandatory activation of segwit deployment" (active from MTP 1501545600, "midnight August 1st 2017"): https://github.com/bitcoin/bips/blob/master/bip-0148.mediawiki
  23. <span id="source-23"></span>mempool.space, [block 481,824](https://mempool.space/block/0000000000000000001c8018d9cb3b742ef25114f27563e3fc4a1902167f9893), SegWit activation height (0000000000000000001c8018d9cb3b742ef25114f27563e3fc4a1902167f9893, timestamp 1503539857): https://mempool.space/block/0000000000000000001c8018d9cb3b742ef25114f27563e3fc4a1902167f9893
  24. <span id="source-24"></span>Blockchair API, [Bitcoin Cash stats](https://api.blockchair.com/bitcoin-cash/stats) (best_block_height 981,381, best_block_time 2026-12-12 06:24:29), fetched 12 Dec 2026: https://api.blockchair.com/bitcoin-cash/stats
  25. <span id="source-25"></span>mempool.space, [BTC tip height 979,767](https://mempool.space/api/blocks/tip/height), fetched 12 Dec 2026: https://mempool.space/api/blocks/tip/height
---

**Bitcoin Cash split from Bitcoin on Tuesday 1 August 2017. The last block the two chains share is 478,558, timestamped 13:16:14 UTC.[^4][^6] The first Bitcoin Cash block is a different block 478,559, mined by ViaBTC with the timestamp 18:12:41 UTC. It is 1,915,175 bytes, holds 6,985 transactions, and its coinbase reads "/ViaBTC/Welcome to the world, Shuya Yang!/".[^5][^6] The rules came from the UAHF specification and its first implementation, Bitcoin ABC. They had a start time of 12:20 UTC, measured by "median time past," and they required the first block on the new chain to be bigger than 1,000,000 bytes.[^1][^2][^3] That's why the split point is block 478,558 rather than 12:20 on the dot, and why the first Bitcoin Cash block arrived almost five hours after the last shared one (our arithmetic).**

Times are block timestamps from mempool.space and Blockchair, shown in UTC (our conversion). Miners write block timestamps themselves, so read the seconds as "what the block says," not a stopwatch reading. Anything marked "our arithmetic" is ours, worked from the cited data. A note on names: this post calls the two chains "BTC" and "Bitcoin Cash (BCH)". It doesn't take a side on which one deserves the name "Bitcoin". Their supporters disagree, and that argument isn't something chain data can settle.

![Plain typographic illustration of a Bitcoin block](/images/metaimage.png)

## The split at a glance

| | Value | Source |
|---|---|---|
| UAHF activation time | 1501590000 = Tue 1 Aug 2017, 12:20:00 UTC, measured as median time past | UAHF spec v1.6,[^1] Bitcoin ABC 0.14.6[^2] |
| Last shared block | 478,558, hash 0000000000000000011865af4122fe3b144e2cbeea86142e8ff2fb4107352d43, 13:16:14 UTC, mined by BTC.com | mempool.space,[^4] Blockchair (BCH)[^6] |
| First Bitcoin Cash block | 478,559, hash 000000000000000000651ef99cb9fcbe0dadde1d424bd9f15ff20136191a5eec, 18:12:41 UTC | Blockchair raw block, our parse[^5] |
| Its size / transactions | 1,915,175 bytes / 6,985 | our parse,[^5] Blockchair[^6] |
| Its miner and coinbase text | ViaBTC; "/ViaBTC/Welcome to the world, Shuya Yang!/" | our parse,[^5] Blockchair,[^6] ViaBTC on X[^7] |
| Its reward | 14.39738726 BCH = 12.5 subsidy + 1.89738726 fees | our parse,[^5] Blockchair[^6] |
| Gap after block 478,558 | 4 h 56 min 27 s | our arithmetic[^4][^5] |
| First BTC-chain block 478,559 | hash 00000000000000000019f112ec0a9982926f1258cdcc558dd7c3b7e5dc7fa148, 13:23:00 UTC, 272,502 bytes, ViaBTC | mempool.space[^4] |

We checked block 478,559 ourselves rather than trusting an explorer page. We pulled the raw 1,915,175-byte block from Blockchair and double-SHA256'd its 80-byte header, which gives exactly the hash above. We also rebuilt the Merkle root from all 6,985 transactions, and it matches the header (c896c91a…4baaab). The header's "previous block" field is block 478,558's hash, and its difficulty bits (0x18014735) are the same as block 478,558's.[^4][^5]

![Timeline of 1 August 2017 in UTC: 12:20 activation time, 12:37:28 median time past reached by block 478,558, 13:16:14 block 478,558, 13:23:00 BTC-chain block 478,559, 18:12:41 BCH-chain block 478,559](/images/blog/bitcoin-cash-fork-2017-timeline.svg)

## Why the split happened after block 478,558 and not at 12:20

You'll often read that Bitcoin Cash forked "at 12:20 UTC." That's the configured activation time, not the moment the chains split. The UAHF spec defines activation by **median time past (MTP)**, the median timestamp of a block and its 10 predecessors. The "fork block" is "the first block built on top of a chain tip whose MTP is greater than or equal to the activation time."[^1] Bitcoin ABC 0.14.6 implements that literally: `IsUAHFenabled` returns `nMedianTimePast >= config.GetUAHFStartTime()`, and the default start time is `DEFAULT_UAHF_START_TIME = 1501590000`.[^2][^3]

So we recomputed the MTP of each block around noon from mempool.space's timestamps (our arithmetic):[^4]

| Chain tip | Median of the 11 timestamps ending at it | Past 12:20:00? |
|---|---|---|
| 478,556 | 11:35:49 UTC | No |
| 478,557 | 12:16:09 UTC | No |
| 478,558 | **12:37:28 UTC** | **Yes** |

Block 478,558 was the first tip whose MTP had passed 12:20, so the next block, 478,559, was the first that had to follow the new rules. mempool.space and Blockchair both report the same 12:37:28 median time for block 478,558, which matches our count.[^4][^6]

That also explains a detail in the coverage at the time. Bitcoin.com wrote that "Bitcoin Cash miners initiated the beginning of the fork on August 1 at 12:37 p.m. UTC at block height 478558."[^8] 12:37:28 is block 478,558's median time past, while the block's own timestamp is 13:16:14. Both numbers describe the same block; they're just different clocks.

## Why the first Bitcoin Cash block took nearly five hours

The UAHF spec's REQ-3 says the client "shall enforce a block size larger than 1,000,000 bytes for the fork block." Its stated rationale: this "enforces the hard fork from the original 1MB chain and prevents a re-organization of the forked chain to the original chain."[^1] In Bitcoin ABC's code, a fork block of 1,000,000 bytes or less is rejected as `bad-blk-too-small`.[^3]

So block 478,559 on the new chain couldn't be just any block. It had to be a big one, built under the new rules by miners who chose to run them. On the BTC chain, by contrast, the next block arrived 6 minutes 46 seconds after 478,558 (our arithmetic). That block was also mined by ViaBTC, at 13:23:00 UTC, and it was 272,502 bytes.[^4] The Bitcoin Cash block 478,559 followed at 18:12:41, carrying the same difficulty as block 478,558.[^5] Our count puts it 4 hours 56 minutes 27 seconds after 478,558 and 5 hours 52 minutes 41 seconds after the 12:20 activation time. Contemporary reports rounded this to "six hours."[^8] When Bitcoin.com published its report that evening (20:17 UTC), it put Bitcoin Cash's hashrate at "247 PH/s or 3.9% of the BTC network hashrate."[^8]

Bitcoin ABC had planned for a thin start. Its 0.14.2 release notes describe a change to the difficulty adjustment "which decreases the difficulty in case the hashrate becomes very low", adding that "it would not kick in if the hashrate stays above 8% of the global hashrate."[^11] The spec's REQ-7 sets the rule: if the tip's MTP is 12 hours or more after the MTP six blocks earlier, the target loosens by 25%, which is a 20% difficulty cut.[^1]

The second Bitcoin Cash block, 478,560, came at 18:33:06 UTC. It was also from ViaBTC, and only 43,055 bytes.[^6] Only the fork block had to be big.

## What does the first Bitcoin Cash block say?

We decoded the 64-byte coinbase scriptSig of transaction 220e50ed…2db8a4 from the raw block:[^5]

| Bytes | Hex | What it is |
|---|---|---|
| 0–3 | `03 5f4d07` | Push of 3 bytes: 0x074d5f little-endian = **478,559**, the block height (BIP 34 style) |
| 4 | `2a` | Push of the next 42 bytes |
| 5–46 | `2f5669614254432f…2f` | ASCII **`/ViaBTC/Welcome to the world, Shuya Yang!/`** |
| 47–63 | `107101cb0095b9d433e199d8cd30630000` | 17 bytes of binary data. We couldn't confirm what they encode, so we don't interpret them |

![Byte map of BCH block 478,559's 64-byte coinbase scriptSig: height 478,559, then the text '/ViaBTC/Welcome to the world, Shuya Yang!/', then 17 binary bytes](/images/blog/bitcoin-cash-fork-2017-coinbase.svg)

The coinbase has one output: 14.39738726 BCH to a single pay-to-pubkey-hash script (hash 536ffa99…a7a679a53a; 18cBEMRxXHqzWWCxZNtU91F5sbUNKhL5PX in legacy address format, our encoding). That's the 12.5 subsidy plus 1.89738726 in fees, which matches Blockchair's figures.[^5][^6] None of the 6,985 transactions uses the SegWit serialization (our parse).[^5] That fits Bitcoin ABC's description of itself as "Core 0.14.1 with SegWit and RBF removed."[^9]

At 18:14:32 UTC, 1 minute 51 seconds after the block's timestamp (our arithmetic), ViaBTC posted on X: "Welcome to the world, Shuya Yang! And Bitcoin cash!"[^7] Bitcoin.com quoted that post in its report that evening.[^8] Neither the coinbase, the post nor the report says who Shuya Yang is. We found no primary source that does, so we won't guess.

If you want to see how other miners have used the coinbase, compare it with [the genesis block's "Chancellor on brink" headline](https://moodcyi.com/blog/genesis-block-message-chancellor-on-brink) and with [block 500,000](https://moodcyi.com/blog/bitcoin-block-500000-2017), whose coinbase carries only the pool tag "/BTC.COM/".

## Bitcoin ABC: the software behind the fork

**The announcement.** Bitcoin ABC was presented at The Future of Bitcoin conference in Arnhem, the Netherlands, by its lead developer Amaury Séchet.[^10][^18] On 1 July 2017 at 16:54:55 UTC, co-developer freetrader posted to r/BitcoinABC: "Bitcoin ABC (Adjustable Blocksize Cap) announced by /u/deadalnix (TFOB talk)". In the first comment he wrote: "Bitcoin ABC is the first available client implementation of the UAHF. It is Core 0.14.1 with SegWit and RBF removed and with configurable blocksize and the UAHF forking features implemented."[^9] Bitcoin.com reported the reveal on 2 July. It noted that the project matched Bitmain's UAHF contingency plan, but that "Bitmain has not officially made any statements concerning the endorsement of the Bitcoin ABC project."[^10]

**The release before the fork.** The last release before 1 August was Bitcoin ABC 0.14.6. Its release notes begin: "Bitcoin ABC version 0.14.6 is now available from: https://download.bitcoinabc.org/0.14.6/".[^12] freetrader posted "Bitcoin ABC 0.14.6 is out" to r/BitcoinABC on 29 July 2017 at 02:22:40 UTC, ending: "Please remember to upgrade your nodes! :-)".[^13] His signed checksums for the gitian-built binaries are dated the same day.[^14] The `v0.14.6` tag points to Séchet's commit "Add release notes for 0.14.6", committed 29 July 2017 at 00:02:02 UTC. It says: "We are on a very fast release cycle before the release, we'll slow things down a bit after."[^15] The build files on download.bitcoinabc.org are dated 29 July 2017.[^16]

**What the code enforced.** Bitcoin ABC 0.14.6's `consensus.h` sets `LEGACY_MAX_BLOCK_SIZE = ONE_MEGABYTE` ("before the UAHF"), `DEFAULT_MAX_BLOCK_SIZE = 8 * ONE_MEGABYTE`, and `DEFAULT_UAHF_START_TIME = 1501590000`.[^2] The 8 MB default meets spec REQ-4-1, which requires the post-fork limit to be configured to "at least 8,000,000 (bytes)."[^1] By our arithmetic, block 478,559 used about 24% of that.

**The name on screen.** The 0.14.5 release notes list "Enforce strong replay protection (require SIGHASH_FORKID and SCRIPT_VERIFY_STRICTENC compliance)" and "Change currency units in user interface from BTC -> BCC".[^17] Bitcoin Magazine also used "BCC" before the fork.[^18] Later coverage uses BCH, the ticker in Bitcoin.com's third-anniversary piece in 2020, for example.[^19]

## Replay protection, and the whitepaper's title as a kill switch

After a split, a transaction valid on both chains could be "replayed" from one to the other. Spec v1.6 deals with this through **SIGHASH_FORKID**. After activation, a transaction on the new chain is valid only if its signature hash type "has bit 6 set (SIGHASH_FORKID, mask 0x40)". It must also be signed with an adapted version of the BIP 143 digest.[^1] Ordinary BTC signatures don't do that, so they aren't valid on Bitcoin Cash. The spec adds that making FORKID transactions valid on another chain "does require a counter hard fork by legacy chains". So a Bitcoin Cash signature doesn't carry over to BTC either (our reading of the spec).[^1]

The spec kept an earlier, opt-in mechanism too, and it's my favourite detail of the fork. REQ-6-1 makes a transaction invalid on the new chain if its only output is an OP_RETURN carrying exactly this 46-character text:

> Bitcoin: A Peer-to-Peer Electronic Cash System

That rule held "until block 530,000 inclusive."[^1] Bitcoin ABC hard-codes the same string as `ANTI_REPLAY_COMMITMENT` and sets `antiReplayOpReturnSunsetHeight = 530000`.[^20] The string is word for word the title of Satoshi's whitepaper.[^21] The spec itself says v1.6's mandatory SIGHASH_FORKID made this opt-out "unnecessary." It stayed only because removing it "would constitute a hard fork vis-a-vis the existing network."[^1] For the paper behind that title, see our [Bitcoin whitepaper explainer](https://moodcyi.com/blog/bitcoin-whitepaper-explained).

## Why 1 August 2017?

The date wasn't arbitrary. BIP 148, the user-activated soft fork (UASF) for SegWit, was set to be active from MTP 1501545600, "midnight August 1st 2017," if SegWit had not locked in by then.[^22] Bitcoin Magazine described the UAHF as "first announced as Bitmain's contingency plan in case of a chain-split caused by the BIP148 user activated soft fork."[^18] The spec says it moved from a flag day to a time-based fork "due to miner requests," with the time kept configurable "to adapt easily to UASF activation time changes."[^1]

In the same 28 July interview, Séchet said the UASF threat had faded but the UAHF went ahead anyway: "By the time it was known that the UASF wouldn't happen, it was also very clear that there was strong market demand for the UAHF anyways." He named ViaBTC and OKCoin as backers that had "gone public."[^18] On the BTC chain, SegWit activated at block 481,824 on 24 August 2017, 3,266 blocks after the last shared block (our arithmetic).[^23] The full story, including BIP 91 and BIP 148, is in our [SegWit activation post](https://moodcyi.com/blog/segwit-activation-2017).

## What happened to coins held before the split?

In chain terms, both chains contain the same history up to and including block 478,558. So every unspent output that existed at that point exists on both (our reading of the shared history).[^4][^5][^6] Bitcoin Magazine put it as anyone holding bitcoin "at 12:20 UTC precisely" receiving the same amount in BCC.[^18] Strictly, the cut-off was the last shared block, 478,558, timestamped 13:16:14. A transaction confirmed on BTC after that block isn't in Bitcoin Cash's history unless it was also mined there. Since SIGHASH_FORKID made the two chains' signatures incompatible, spending an output on one chain didn't automatically spend it on the other.[^1]

That's an explanation of the mechanics, not wallet advice. If you're dealing with old keys today, use current documentation for the wallet and chain in question.

## The two chains today

The two chains have different blocks at the same height from 478,559 onwards. The heights don't even line up any more. On the morning of 12 December 2026, Blockchair reported Bitcoin Cash's best block as 981,381,[^24] while mempool.space reported BTC's tip as 979,767.[^25] That puts Bitcoin Cash 1,614 blocks ahead (our arithmetic). So "block 478,559" or "block 500,000" means different blocks depending on which chain you ask. Always check the hash, not just the height. Our [explorer guide](https://moodcyi.com/blog/find-genesis-block-pizza-transaction-explorer) shows how.

The two chains took different routes to more capacity. Bitcoin Cash raised the size limit. BTC adopted SegWit, which counts block weight instead of raw bytes. With witness data included, BTC blocks can now go well past 1,000,000 bytes, as our post on the [largest Bitcoin block ever](https://moodcyi.com/blog/largest-bitcoin-block-taproot-wizard-2023) shows. The Bitcoin Cash split falls on 1 August in our [Bitcoin anniversaries calendar](https://moodcyi.com/blog/bitcoin-anniversaries-calendar). Its tenth anniversary is Sunday 1 August 2027.

Mood prints the moments every Bitcoin chain shares: the [Genesis tee](https://moodcyi.com/products/genesis-t-shirt) (block 0, in the history of both chains), the [Whitepaper tee](https://moodcyi.com/products/whitepaper-t-shirt) (the title that ended up in Bitcoin Cash's replay rule) and the [Pizza tee](https://moodcyi.com/products/pizza-t-shirt). The whole range is under [Bitcoin T-shirts](https://moodcyi.com/bitcoin-t-shirts).
