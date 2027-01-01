---
title: "Bitcoin's 2017 UASF: How BIP 148 Set an August Deadline for SegWit"
meta_title: "Bitcoin UASF 2017: BIP 148 Explained | MOOD"
description: "Shaolin Fry's BIP 148 set 1 August 2017 for mandatory SegWit signalling. How the 2017 user-activated soft fork, BIP 91 and Bitcoin Cash unfolded."
date: "2027-01-01"
author: "Vlad"
image: "/images/metaimage.png"
draft: false
categories:
  - "History"
tags:
  - "UASF"
  - "BIP 148"
  - "SegWit"
  - "BIP 91"
  - "Soft Fork"
  - "Bitcoin History"
faq_section_title: "Frequently asked questions"
faqs:
  - title: "What is a user-activated soft fork?"
    content: "A user-activated soft fork is a backward-compatible tightening of Bitcoin's rules that users' nodes begin enforcing at a predetermined time, rather than waiting for a share of miners to signal. In 2017, BIP 148 applied this approach to SegWit [^16][^1]."
  - title: "Who wrote BIP 148?"
    content: "Shaolin Fry wrote BIP 148. Fry first posted the SegWit flag-day proposal on 12 March 2017, and it was merged into the official BIP repository on 20 March 2017 [^1][^8][^9]."
  - title: "What happened on 1 August 2017 in Bitcoin?"
    content: "BIP 148 nodes began requiring blocks to signal for SegWit, based on median time past. Miners were already signalling because BIP 91 had activated on 23 July. Later the same day, Bitcoin Cash split from Bitcoin after block 478,558 [^41][^10][^6]."
  - title: "What is the difference between BIP 148 and BIP 91?"
    content: "BIP 148 required SegWit signalling from a fixed date chosen by its users. BIP 91 required the same signal only after miners had signalled for BIP 91 itself in at least 269 of 336 blocks [^1][^2]."
  - title: "Did BIP 148 need users to keep running the UASF client?"
    content: "No. Both proposals were designed to trigger the existing SegWit deployment, which nodes running Bitcoin Core 0.13.1 or later already understood. Once SegWit locked in, BIP 148's extra requirement ended [^1][^13]."
after_faq: |
  ## Sources

  1. <span id="source-1"></span>Shaolin Fry, *BIP 148: Mandatory activation of segwit deployment*, bitcoin/bips GitHub repository: https://github.com/bitcoin/bips/blob/master/bip-0148.mediawiki
  2. <span id="source-2"></span>James Hilliard, *BIP 91: Reduced threshold Segwit MASF*, bitcoin/bips GitHub repository: https://github.com/bitcoin/bips/blob/master/bip-0091.mediawiki
  3. <span id="source-3"></span>mempool.space, block 479,807 (hash 00000000000000000053e2d10bd703ad5b7787614965711d6170b69b133aa366, 2017-08-09 12:08:11 UTC, median time past 2017-08-09 11:33:58 UTC, version 0x20000002, 822 transactions, 998,204 bytes), block 479,808 (hash 0000000000000000012e6060980c6475a9a8e62a1bf44b76c5d51f707d54522c, 2017-08-09 12:36:50 UTC, median time past 2017-08-09 11:43:30 UTC, version 0x20000002, 2,469 transactions, 999,109 bytes); cross-checked against Blockstream: https://mempool.space/block/0000000000000000012e6060980c6475a9a8e62a1bf44b76c5d51f707d54522c
  4. <span id="source-4"></span>mempool.space, block 481,823 (hash 000000000000000000cbeff0b533f8e1189cf09dfbebf57a8ebe349362811b80, 2017-08-24 01:52:51 UTC, median time past 2017-08-24 00:59:24 UTC, version 0x20000002, 1,696 transactions, 998,220 bytes), block 481,824 (hash 0000000000000000001c8018d9cb3b742ef25114f27563e3fc4a1902167f9893, 2017-08-24 01:57:37 UTC, median time past 2017-08-24 01:05:01 UTC, version 0x20000002, 1,866 transactions, 989,323 bytes); cross-checked against Blockstream: https://mempool.space/block/0000000000000000001c8018d9cb3b742ef25114f27563e3fc4a1902167f9893
  5. <span id="source-5"></span>Bitcoin Cash, *UAHF Technical Specification*, version 1.6, 24 July 2017: https://github.com/bitcoincashorg/bitcoincash.org/blob/master/spec/uahf-technical-spec.md
  6. <span id="source-6"></span>Blockchair, raw Bitcoin Cash block 478,559 (hash 000000000000000000651ef99cb9fcbe0dadde1d424bd9f15ff20136191a5eec, previous block 0000000000000000011865af4122fe3b144e2cbeea86142e8ff2fb4107352d43, 2017-08-01 18:12:41 UTC, 1,915,175 bytes): https://api.blockchair.com/bitcoin-cash/raw/block/478559
  7. <span id="source-7"></span>Mike Belshe and others, *Segwit2x Final Steps*, SegWit2x mailing list, 8 November 2017, 16:58 UTC (LearnBitcoin archive): https://www.learnbitcoin.com/archive/lists/segwit2x/t/2017/segwit2x-final-steps
  8. <span id="source-8"></span>Shaolin Fry and replies, *Flag day activation of segwit*, Bitcoin-development mailing list, 12 to 26 March 2017 (LearnBitcoin archive): https://www.learnbitcoin.com/archive/t/2017/flag-day-activation-of-segwit
  9. <span id="source-9"></span>Shaolin Fry, *BIP 148: Mandatory activation of segwit deployment*, bitcoin/bips pull request #501, opened 19 March 2017 and merged 20 March 2017: https://github.com/bitcoin/bips/pull/501
  10. <span id="source-10"></span>mempool.space, block 477,120 (hash 0000000000000000015411ca4b35f7b48ecab015b14de5627b647e262ba0ec40, 2017-07-23 04:46:31 UTC, median time past 2017-07-23 04:11:57 UTC, version 0x20000012, 129 transactions, 45,275 bytes); cross-checked against Blockstream: https://mempool.space/block/0000000000000000015411ca4b35f7b48ecab015b14de5627b647e262ba0ec40
  11. <span id="source-11"></span>Bitcoin Core, src/kernel/chainparams.cpp on master (mainnet SegwitHeight = 481824): https://github.com/bitcoin/bitcoin/blob/master/src/kernel/chainparams.cpp
  12. <span id="source-12"></span>Eric Lombrozo, Johnson Lau and Pieter Wuille, *BIP 141: Segregated Witness (Consensus layer)*, bitcoin/bips GitHub repository: https://github.com/bitcoin/bips/blob/master/bip-0141.mediawiki
  13. <span id="source-13"></span>Bitcoin Core, *Bitcoin Core 0.13.1 Released with Segregated Witness*, 27 October 2016: https://bitcoincore.org/en/2016/10/27/release-0.13.1/
  14. <span id="source-14"></span>Pieter Wuille, Peter Todd, Greg Maxwell and Rusty Russell, *BIP 9: Version bits with timeout and delay*, bitcoin/bips GitHub repository: https://github.com/bitcoin/bips/blob/master/bip-0009.mediawiki
  15. <span id="source-15"></span>Bitcoin Core, src/chainparams.cpp at tag v0.13.1 (SegWit bit 1, start and timeout): https://github.com/bitcoin/bitcoin/blob/v0.13.1/src/chainparams.cpp
  16. <span id="source-16"></span>Shaolin Fry and replies, *Moving towards user activated soft fork activation*, Bitcoin-development mailing list, from 25 February 2017 (LearnBitcoin archive): https://www.learnbitcoin.com/archive/t/2017/moving-towards-user-activated-soft-fork-activation
  17. <span id="source-17"></span>Shaolin Fry, *Add bip for mandatory activation of segwit deployment*, bitcoin/bips commit, 18 March 2017: https://github.com/bitcoin/bips/commit/ccef12cc4226edda0222d98861f2296f6cb9e26d
  18. <span id="source-18"></span>Thomas Kerin and Mark Friedenbach, *BIP 113: Median time-past as endpoint for lock-time calculations*, bitcoin/bips GitHub repository: https://github.com/bitcoin/bips/blob/master/bip-0113.mediawiki
  19. <span id="source-19"></span>Cameron Garnham, *update BIP text for locked-in state*, bitcoin/bips commit, 4 April 2017: https://github.com/bitcoin/bips/commit/5f34ed741a68cb4e2aaf0343d6a4ad5f3119a3d2
  20. <span id="source-20"></span>UASF, *Bitcoin Core v0.14.0 UASF-Segwit:0.3(BIP148)*, GitHub release, 7 April 2017: https://github.com/UASF/bitcoin/releases/tag/v0.14.0-uasfsegwit0.3
  21. <span id="source-21"></span>UASF, *Bitcoin Core v0.14.0 BIP148 (UASF)*, GitHub release, 26 March 2017: https://github.com/UASF/bitcoin/releases/tag/v0.14.0.uasfsegwit
  22. <span id="source-22"></span>UASF, *Bitcoin Core v0.14.0 UASF-Segwit:0.1.1(BIP148)*, GitHub release, 28 March 2017: https://github.com/UASF/bitcoin/releases/tag/v0.14.0.uasfsegwit1.1
  23. <span id="source-23"></span>UASF, *Bitcoin Core v0.14.1 UASF-Segwit:0.3(BIP148)*, GitHub release, 22 April 2017: https://github.com/UASF/bitcoin/releases/tag/v0.14.1-uasfsegwit0.3
  24. <span id="source-24"></span>UASF, *Bitcoin Core v0.14.2 UASF-Segwit:0.3(BIP148)*, GitHub release, 17 June 2017: https://github.com/UASF/bitcoin/releases/tag/v0.14.2-uasfsegwit0.3
  25. <span id="source-25"></span>UASF, *Bitcoin Core v0.14.2 UASF-Segwit:1.0(BIP148)*, GitHub release, 10 July 2017: https://github.com/UASF/bitcoin/releases/tag/v0.14.2-uasfsegwit1.0
  26. <span id="source-26"></span>Gregory Maxwell and replies, *I do not support the BIP 148 UASF*, Bitcoin-development mailing list, 14 April 2017 (LearnBitcoin archive): https://www.learnbitcoin.com/archive/t/2017/i-do-not-support-the-bip-148-uasf
  27. <span id="source-27"></span>Shaolin Fry, *BIP 149: Segregated Witness (second deployment)*, bitcoin/bips GitHub repository: https://github.com/bitcoin/bips/blob/master/bip-0149.mediawiki
  28. <span id="source-28"></span>Shaolin Fry, *Update BIP status*, bitcoin/bips commit, 11 August 2017: https://github.com/bitcoin/bips/commit/d98333302f2a41114c6f006a77a51edc3d1e743b
  29. <span id="source-29"></span>Digital Currency Group, *Bitcoin Scaling Agreement at Consensus 2017*, Medium, 23 May 2017: https://dcgco.medium.com/bitcoin-scaling-agreement-at-consensus-2017-133521fe9a77
  30. <span id="source-30"></span>Sterlin Lujan (Bitcoin.com News), *56 Bitcoin Companies Approve Segwit-2Mb Combined Fork Plan*, 23 May 2017: https://news.bitcoin.com/new-york-bitcoin-miners-tentatively-agree-on-segwit-activation/
  31. <span id="source-31"></span>James Hilliard and replies, *User Activated Soft Fork Split Protection*, Bitcoin-development mailing list, 7 June 2017 (LearnBitcoin archive): https://www.learnbitcoin.com/archive/t/2017/user-activated-soft-fork-split-protection
  32. <span id="source-32"></span>James Hilliard, *Use a smaller deployment period for BIP91 but don't enforce until active.*, bitcoin/bips commit, 16 June 2017: https://github.com/bitcoin/bips/commit/68a1b67325fc2763aa53a10dbbb07e0801f19c15
  33. <span id="source-33"></span>mempool.space, block headers for heights 475,776–479,807 (/api/v1/blocks), 4,032 blocks fetched 1 January 2027, bit-1 counts; first page ending at block 475,790: https://mempool.space/api/v1/blocks/475790
  34. <span id="source-34"></span>Aaron van Wirdum (Bitcoin Magazine), *BIP 91 Has Locked In. Here's What That Means (and What It Does Not)*, 21 July 2017: https://bitcoinmagazine.com/technical/bip-91-has-activated-heres-what-means-and-what-it-does-not
  35. <span id="source-35"></span>mempool.space, block headers for heights 476,448–477,119 (/api/v1/blocks), bit-4 counts; first page ending at block 476,783: https://mempool.space/api/v1/blocks/476783
  36. <span id="source-36"></span>mempool.space, block 476,768 (hash 000000000000000000ea12d5c32f279e88abc01ef71b11519cd4076d58ca3589, 2017-07-21 00:06:48 UTC, median time past 2017-07-20 23:32:09 UTC, version 0x20000012, 2,005 transactions, 999,175 bytes); cross-checked against Blockstream: https://mempool.space/block/000000000000000000ea12d5c32f279e88abc01ef71b11519cd4076d58ca3589
  37. <span id="source-37"></span>Jamie Redman (Bitcoin.com News), *Bitcoin Mining Pools Initiate Segwit Lock-in Period*, 21 July 2017: https://news.bitcoin.com/bitcoin-mining-pools-initiate-segwit-lock-in-period/
  38. <span id="source-38"></span>mempool.space, block 477,092 (hash 000000000000000001430c22990c06963053e37d1bae5d5ac6d1b65aa8c9bbe8, 2017-07-23 01:10:03 UTC, median time past 2017-07-23 00:17:11 UTC, version 0x20000010, 2,266 transactions, 999,290 bytes); cross-checked against Blockstream: https://mempool.space/block/000000000000000001430c22990c06963053e37d1bae5d5ac6d1b65aa8c9bbe8
  39. <span id="source-39"></span>mempool.space, block 478,479 (hash 000000000000000001095286922710d90e681a6bd8f81598b1f05c8d9a1b1400, 2017-08-01 00:19:41 UTC, median time past 2017-07-31 23:38:52 UTC, version 0x20000002, 2,235 transactions, 998,309 bytes); cross-checked against Blockstream: https://mempool.space/block/000000000000000001095286922710d90e681a6bd8f81598b1f05c8d9a1b1400
  40. <span id="source-40"></span>UASF, src/validation.cpp at tag v0.14.2-uasfsegwit1.0, CheckBIP148 and ConnectBlock: https://github.com/UASF/bitcoin/blob/v0.14.2-uasfsegwit1.0/src/validation.cpp
  41. <span id="source-41"></span>mempool.space, block 478,483 (hash 00000000000000000117ec955fd2be5412f28ddb72db26296b91e50744794a12, 2017-08-01 00:40:54 UTC, median time past 2017-07-31 23:57:42 UTC, version 0x20000002, 572 transactions, 998,175 bytes), block 478,484 (hash 000000000000000000df7d0851e1840a4aa1c70ff68ce471fd59cb5a752c0b41, 2017-08-01 00:49:33 UTC, median time past 2017-08-01 00:19:41 UTC, version 0x20000002, 1,026 transactions, 926,151 bytes); cross-checked against Blockstream: https://mempool.space/block/000000000000000000df7d0851e1840a4aa1c70ff68ce471fd59cb5a752c0b41
  42. <span id="source-42"></span>mempool.space, block 478,557 (hash 000000000000000000eb9bc1f9557dc9e2cfe576f57a52f6be94720b338029e4, 2017-08-01 13:11:24 UTC, median time past 2017-08-01 12:16:09 UTC, version 0x20000002, 119 transactions, 58,074 bytes), block 478,558 (hash 0000000000000000011865af4122fe3b144e2cbeea86142e8ff2fb4107352d43, 2017-08-01 13:16:14 UTC, median time past 2017-08-01 12:37:28 UTC, version 0x20000002, 331 transactions, 135,661 bytes); cross-checked against Blockstream: https://mempool.space/block/0000000000000000011865af4122fe3b144e2cbeea86142e8ff2fb4107352d43
  43. <span id="source-43"></span>mempool.space, block 478,559 (hash 00000000000000000019f112ec0a9982926f1258cdcc558dd7c3b7e5dc7fa148, 2017-08-01 13:23:00 UTC, median time past 2017-08-01 13:07:27 UTC, version 0x20000002, 472 transactions, 272,502 bytes); cross-checked against Blockstream: https://mempool.space/block/00000000000000000019f112ec0a9982926f1258cdcc558dd7c3b7e5dc7fa148
  44. <span id="source-44"></span>mempool.space, block 479,707 (hash 0000000000000000008f2e3c9fbd378b02bc2c9ff088ba458a6e6a27fa9493ed, 2017-08-08 18:55:21 UTC, median time past 2017-08-08 18:03:03 UTC, version 0x20000002, 2,659 transactions, 998,295 bytes); cross-checked against Blockstream: https://mempool.space/block/0000000000000000008f2e3c9fbd378b02bc2c9ff088ba458a6e6a27fa9493ed
  45. <span id="source-45"></span>Murch, *process: Final/Active ↦ Deployed*, bitcoin/bips commit, 12 April 2025: https://github.com/bitcoin/bips/commit/5d3ceb37734f80b2ec206fc94245e3bfd6d5b0f0
  46. <span id="source-46"></span>Shaolin Fry and Luke Dashjr, *BIP 8: Version bits with lock-in by height*, bitcoin/bips GitHub repository: https://github.com/bitcoin/bips/blob/master/bip-0008.mediawiki
  47. <span id="source-47"></span>Pieter Wuille, Jonas Nick, Anthony Towns, *BIP 341: Taproot: SegWit version 1 spending rules*, bitcoin/bips GitHub repository: https://github.com/bitcoin/bips/blob/master/bip-0341.mediawiki
---

**Bitcoin's 2017 user-activated soft fork (UASF), BIP 148**, was a proposal by **Shaolin Fry** under which participating nodes would, from **1 August 2017**, reject any block that did not signal support for SegWit [^1]. In the end, miners began requiring that signal themselves a week earlier through **BIP 91**, written by **James Hilliard**. SegWit locked in at **block 479,808 on 9 August 2017** and activated at **block 481,824 on 24 August 2017** [^2][^3][^4].

The feared split over BIP 148 never happened. Bitcoin Cash did split away on the same day, 1 August 2017, but through a separate hard fork [^5][^6]. The second half of the May 2017 New York Agreement, a 2 MB hard fork known as SegWit2x, was suspended that November [^7].

![Plain typographic illustration of a Bitcoin block](/images/metaimage.png)

## Quick facts: BIP 148 at a glance

| Field | Verified detail |
|---|---|
| **Author** | Shaolin Fry [^1] |
| **Title** | Mandatory activation of segwit deployment [^1] |
| **Current status** | Deployed; Layer: Consensus (soft fork); Type: Specification [^1] |
| **First mailing-list post** | 12 March 2017, 15:50 UTC [^8] |
| **Assigned** | 2017-03-12; pull request merged into bitcoin/bips 20 March 2017 [^1][^9] |
| **Enforcement window** | 1 August 2017 00:00 UTC to 15 November 2017 00:00 UTC, measured by median time past, unless SegWit locked in [^1] |
| **Required signal** | Block version top three bits `001` plus bit 1 [^1] |
| **BIP 91 activation** | Block **477,120**, 23 July 2017 04:46:31 UTC [^10] |
| **SegWit lock-in** | First locked-in block **479,808**, 9 August 2017 12:36:50 UTC [^3] |
| **SegWit activation** | Block **481,824**, 24 August 2017 01:57:37 UTC [^4][^11] |

---

## Why SegWit was stuck in early 2017

Segregated Witness, specified in **BIP 141** by Eric Lombrozo, Johnson Lau and Pieter Wuille and assigned on **21 December 2015**, moves signatures into a separate part of a transaction. The specification says this fixes unintentional transaction malleability, which matters for chained unconfirmed transactions and for the [Lightning Network](/blog/lightning-network-whitepaper-2016), and it allows more data in each block [^12].

**Bitcoin Core 0.13.1**, released on **27 October 2016**, included the code for miners to signal support and for nodes to validate SegWit transactions [^13]. Activation used **BIP 9**, under which miners set a chosen bit in the block header's version field. For SegWit that was **bit 1** [^14][^12]. The mainnet signalling window opened on **15 November 2016** and was due to expire on **15 November 2017** [^12][^15].

Under BIP 9, nodes counted the signals once per **2,016-block** difficulty period. At least **1,916** of those blocks, 95%, had to signal. SegWit would then be locked in for one more period and become active after that [^14]. As the Bitcoin Core announcement put it, miners were signalling that they were "willing and able to enforce" the upgrade [^13].

That 95% was still not reached by July 2017. Looking back in November 2017, the organisers of SegWit2x wrote that when their effort began in May, SegWit had only about 30% support among miners [^7]. A minority of hash power could therefore hold it up by not signalling, and if the November 2017 deadline passed without a lock-in, the deployment would fail [^14].

---

## February 2017: Shaolin Fry argues that nodes enforce the rules

On **25 February 2017**, Shaolin Fry posted to the Bitcoin-development mailing list in a thread titled "Moving towards user activated soft fork activation" [^16]. Fry listed several problems with letting hash power trigger upgrades. One was that signalling did not prove miners were actually validating: during the BIP 66 soft fork, 95% of hash power had signalled readiness while, according to Fry, about half was not validating the new rules [^16].

Another was what Fry called a "natural veto", which allowed a small share of hash power to block an upgrade for everyone [^16]. Fry also argued that people widely misread signalling as a vote. In Fry's description, miners choose which valid transactions to include and extend the chain, while fully validating nodes decide which blocks are valid [^16]. Readers new to the system can start with our guide to [Satoshi Nakamoto's 2008 whitepaper](/blog/bitcoin-whitepaper-explained).

The proposed alternative was a **flag day**: nodes would begin enforcing new rules at a time announced in advance, while miners could still trigger an earlier activation by signalling [^16]. Jameson Lopp replied the next day with questions about what would happen if only a minority of miners supported such a fork, and whether other miners could orphan its blocks [^16].

---

## March 2017: BIP 148 turns the idea into a SegWit proposal

On **12 March 2017**, Fry posted a draft specifically for SegWit [^8]. Fry argued that many existing nodes already understood SegWit, and that companies had spent time and money integrating it into wallets, libraries and Lightning systems. Replacing the existing deployment with a new one would require another broad round of upgrades [^8].

The proposed shortcut was for users to reject blocks that did not signal for SegWit. To every node already running SegWit-aware software, it would look as though miners had triggered the normal BIP 9 activation [^8]. Fry drew on [pay-to-script-hash (BIP 16)](/blog/bitcoin-p2sh-bip-16-2012), an earlier soft fork that also began on a predetermined date [^8][^1].

The first draft named **1 October 2017** as the flag day, and the text first committed to the bitcoin/bips repository on **18 March 2017** still carried that date [^8][^17]. The current specification says **1 August 2017** [^1]. Fry opened pull request **#501** on 19 March 2017, and it was merged on **20 March 2017** [^9]. The BIP's header date is **12 March 2017**, the day of the first mailing-list post [^1][^8].

---

## How BIP 148 worked

BIP 148 said that all of its times were measured by **median time past** [^1]. Median time past is the median timestamp of 11 consecutive blocks. BIP 113 uses the same measure for transaction lock times, whereas individual block timestamps are not required to be in strict order [^18]. Because the median changes gradually, a miner could not move the flag day simply by writing an unusual time into one block.

The rule was temporary. If SegWit had not locked in or activated before **1 August 2017 00:00:00 UTC**, BIP 148 nodes would require every block to set the top three bits of its version to `001` and to set bit 1. Blocks without that signal would be rejected. The requirement would end when SegWit locked in, or at the latest around the **15 November 2017** expiry [^1].

The first version ended the requirement only when SegWit activated. On **4 April 2017**, changes by Cameron Garnham made the mandatory signalling stop as soon as SegWit was **locked in** [^19]. The UASF client followed on **7 April 2017** [^20].

BIP 148's own text stated a preference for never having to enforce anything: "It is hoped that miners will respond to this BIP by activating segwit early" [^1]. If it did take effect, it would activate the existing deployment, covering BIP 141, the SegWit signature rules in BIP 143 and the NULLDUMMY rule in BIP 147 [^1].

### The UASF client releases

Users who wanted to enforce BIP 148 had to install a modified client. The **UASF/bitcoin** repository on GitHub published its first listed release, based on Bitcoin Core 0.14.0, on **26 March 2017** [^21]. Two days later, a version added a user-agent string identifying the software as `UASF-Segwit`, matching an implementation in **Bitcoin Knots** [^22]. Further releases followed the underlying Bitcoin Core versions in April and June [^23][^24].

**UASF-Segwit 1.0**, based on Bitcoin Core 0.14.2 and published on **10 July 2017**, added preferential connections to other nodes enforcing BIP 148 to reduce the risk of the network partitioning. It also checked historical blocks for BIP 148 compliance. The `-bip148` option was on by default [^25].

---

## Criticism and the alternative in BIP 149

Not everyone who supported SegWit supported BIP 148. On the day Fry posted the draft, **David Vorick** warned that without most transaction-accepting nodes rejecting non-signalling blocks, a UASF would become a minority chain. He suggested getting written cooperation from large exchanges and payment companies first [^8].

On **14 April 2017**, **Gregory Maxwell**, whom BIP 141 credits with originating many of SegWit's ideas, opened a mailing-list thread titled "I do not support the BIP 148 UASF" [^26][^12]. Maxwell wrote that forcing the existing deployment almost guaranteed at least a minor level of disruption, whereas SegWit had been designed so that unmodified miners could continue operating. He added that he did not oppose user-activated soft forks in general [^26].

The same day, Fry's **BIP 149** was assigned. It described a second, separate SegWit deployment to be used only if the original one failed to lock in before 15 November 2017 [^27]. Its current status is **Closed**; on 11 August 2017 Fry had marked it Withdrawn [^27][^28].

---

## May 2017: the New York Agreement and BIP 91

Meanwhile, a group of businesses proposed a compromise. On **23 May 2017**, after a meeting connected with the Consensus 2017 conference, Barry Silbert's **Digital Currency Group** published the "Bitcoin Scaling Agreement at Consensus 2017", better known as the **New York Agreement** [^29][^30]. It committed its signatories to two upgrades:

- Activate SegWit at an **80% threshold**, signalling on **bit 4**.
- Activate a **2 MB hard fork** within six months [^29].

Bitcoin.com News reported that day that 56 companies from 21 countries supported it [^30]. The DCG page later gave figures as of 25 May 2017: 58 companies in 22 countries, claiming 83.28% of hashing power [^29]. This package became known as **SegWit2x** [^7].

**James Hilliard** wrote the mechanism for the first half. **BIP 91**, titled "Reduced threshold Segwit MASF", was assigned on **22 May 2017** [^2]. MASF stands for miner-activated soft fork, a term also used in BIP 149 [^27]. Hilliard presented BIP 91 as a way to implement the first part of the agreement independently of the hard fork [^30].

BIP 91 miners signalled with **bit 4**. It needed **269 of 336 blocks**, about 80%, rather than 1,916 of 2,016. Once active, BIP 91 nodes rejected blocks that did not signal SegWit support on bit 1, exactly the signal BIP 148 required [^2][^1].

On **7 June 2017**, Hilliard wrote that the SegWit2x calendar was too slow to start mandatory signalling before BIP 148, and proposed a faster variant to prevent a chain split ahead of 1 August [^31]. The BIP 91 text itself changed in mid-June to use a smaller deployment period [^32].

| Proposal | Who started enforcement | Trigger | Result |
|---|---|---|---|
| **BIP 141 / BIP 9** | Existing SegWit-aware nodes | 1,916 of 2,016 blocks on bit 1 | SegWit locked in and activated through this existing mechanism [^14][^12][^4] |
| **BIP 148 (UASF)** | Users running BIP 148 clients | Date: 1 August 2017 | Applied from 1 August until lock-in; no main-chain block failed its test [^1][^33] |
| **BIP 91 (MASF)** | Nodes enforcing BIP 91, mainly miners | 269 of 336 blocks on bit 4 | Enforced bit 1 from block 477,120 [^2][^10][^34] |
| **BIP 149** | A fallback UASF | After 15 November 2017 | Not needed; withdrawn [^27][^28] |
| **Bitcoin Cash (UAHF)** | Users and miners running new hard-fork software | 1 August 2017 12:20 UTC | Separate chain from block 478,559 [^5][^6] |

![Diagram comparing BIP 148, which users enforced from a fixed date, with BIP 91, which miners activated through their own signalling](/images/blog/bitcoin-uasf-bip-148-2017-proposals.svg)

---

## July 2017: BIP 91 locks in and activates before the deadline

In the BIP 91 window from block **476,448 to 476,783**, 284 of 336 blocks signalled bit 4 [^35]. The 269th of them was **block 476,768**, timestamped **21 July 2017 00:06:48 UTC** [^35][^36]. In the United States it was still the evening of 20 July, which explains the mixed dates in contemporary coverage [^37]. The window itself closed after block 476,783.

BIP 91 then waited a second period of 336 blocks. Mandatory signalling began with **block 477,120**, timestamped **23 July 2017 04:46:31 UTC** [^2][^10].

Aaron van Wirdum of Bitcoin Magazine wrote on 21 July that BIP 91 locking in should make BIP 148 obsolete and 1 August "a non-event", while cautioning that SegWit itself was technically no closer to activation at that moment [^34]. He also noted that BIP 91 would probably be enforced mostly by miners, because few economically relevant nodes recognised bit 4 [^34].

The chain shows the change clearly. Across the difficulty period from **475,776 to 477,791**, only **1,440 of 2,016** blocks signalled for SegWit on bit 1, far short of 1,916 [^33]. The last block in that period without the signal was **477,092**, on **23 July 2017 at 01:10:03 UTC** [^33][^38]. From block 477,120 through block 479,807, every block on Bitcoin's main chain signalled for SegWit [^33].

---

## 1 August 2017: the UASF date and the Bitcoin Cash fork

The first Bitcoin block whose own timestamp fell on 1 August 2017 (UTC) was **478,479**, at **00:19:41 UTC**. Its median time past was still 31 July [^39]. The UASF client checked the median time past of the block it was validating [^40]. The first block for which that value had reached 1 August was **block 478,484**, timestamped **00:49:33 UTC**, with a median time past of **00:19:41 UTC**. Its version was `0x20000002`, a valid SegWit signal [^41].

Later that day, Bitcoin Cash began through a **user-activated hard fork (UAHF)**. Its specification set a default activation time of **1 August 2017 12:20:00 UTC**, measured by the median time past of the chain tip [^5]. The first fork block had to be larger than [1,000,000 bytes](/blog/bitcoin-1mb-block-size-limit-2010), which made it invalid under Bitcoin's existing rules, and later transactions had to use a different signature method to protect against transactions being replayed on both chains [^5].

Both chains share **block 478,558**, timestamped **1 August 2017 13:16:14 UTC**. Its median time past was **12:37:28 UTC**; the previous block's was 12:16:09 UTC [^42]. At height **478,559**, the chains diverged [^43]:

- **Bitcoin block 478,559**, timestamped **13:23:00 UTC**, was 272,502 bytes and contained 472 transactions [^43].
- **Bitcoin Cash block 478,559**, timestamped **18:12:41 UTC**, was **1,915,175 bytes**. Its coinbase data begins "/ViaBTC/Welcome to the world, Shuya Yang!/" [^6].

Both blocks at that height point to the same parent, block 478,558 [^43][^6]. Our [Bitcoin Cash fork post](/blog/bitcoin-cash-fork-2017) covers that split in more detail. An earlier, accidental split is the subject of our article on [the March 2013 chain fork](/blog/bitcoin-chain-fork-march-2013).

---

## August 2017: SegWit locks in and activates

Every one of the **2,016** blocks from **477,792 to 479,807** signalled for SegWit [^33]. The 1,916th signal arrived in **block 479,707**, timestamped **8 August 2017 18:55:21 UTC** [^33][^44]. From that point it was certain that the period would meet the threshold.

BIP 9, however, changes state only at the end of a period [^14]. The next period began with **block 479,808**, timestamped **9 August 2017 12:36:50 UTC**, the first block in which SegWit was locked in [^3]. BIP 148's mandatory signalling ended at lock-in [^1].

Two days later, on **11 August 2017**, Shaolin Fry committed a change marking both BIP 148 and BIP 91 as **Final** [^28]. In April 2025 the repository renamed that status to **Deployed** [^45].

After another 2,016 blocks, **block 481,824** activated SegWit on **24 August 2017 at 01:57:37 UTC**. It contained 1,866 transactions; Bitcoin Core's current source records this height as the mainnet SegWit activation point [^4][^11]. The preceding block, 481,823, had arrived at 01:52:51 UTC [^4]. Our [SegWit activation article](/blog/segwit-activation-2017) covers the first SegWit transactions in that block.

| Block | Header timestamp (UTC) | Significance |
|---|---|---|
| 476,768 | 2017-07-21 00:06:48 | 269th bit-4 block; BIP 91 reaches its threshold [^36][^35] |
| 477,120 | 2017-07-23 04:46:31 | BIP 91 mandatory signalling begins [^10] |
| 478,484 | 2017-08-01 00:49:33 | First block under BIP 148's signalling requirement [^41][^40] |
| 478,558 | 2017-08-01 13:16:14 | Last common block of Bitcoin and Bitcoin Cash [^42] |
| 478,559 | 2017-08-01 13:23:00 | Bitcoin's next block after the split [^43] |
| 478,559 (Bitcoin Cash) | 2017-08-01 18:12:41 | First Bitcoin Cash block [^6] |
| 479,707 | 2017-08-08 18:55:21 | 1,916th SegWit signal of the period [^44] |
| 479,808 | 2017-08-09 12:36:50 | SegWit locked in [^3] |
| 481,824 | 2017-08-24 01:57:37 | SegWit active [^4] |

---

## November 2017: SegWit2x is suspended

The second half of the New York Agreement never took effect. On **8 November 2017 at 16:58 UTC**, Mike Belshe posted "Segwit2x Final Steps" to the SegWit2x mailing list, signed with Wences Casares, Jihan Wu, Jeff Garzik, Peter Smith and Erik Voorhees [^7]. They wrote that they had not built sufficient consensus for a clean block-size upgrade and that continuing could divide the community, and announced: "we are suspending our plans for the upcoming 2MB upgrade" [^7].

The same email credited SegWit2x with breaking the deadlock and leading quickly to SegWit's activation [^7]. Fry had argued from the start that users announcing they would run the new client would force miners to signal [^8][^1]. The blockchain records when miners changed their signals; it does not record why each of them did so. Bitcoin reached the original BIP 9 timeout a week later, on **15 November 2017**, with SegWit already active [^12][^4].

The question of how to activate upgrades returned with Taproot. **BIP 8**, by Shaolin Fry and Luke Dashjr, defined an alternative to BIP 9 with an optional guaranteed activation [^46]. Taproot ultimately used a lower threshold of **1,815 of 2,016 blocks (90%)** and activated at **block 709,632** [^47]. Taproot itself is a SegWit version 1 output type; see our [Taproot activation article](/blog/taproot-activation-2021). All of these upgrades changed the rules of the same chain that began with [the Genesis Block in January 2009](/blog/genesis-block-message-chancellor-on-brink).

---

## Timeline: the 2017 UASF and SegWit

| Date (UTC) | Event |
|---|---|
| 21 Dec 2015 | BIP 141, Segregated Witness, assigned [^12] |
| 27 Oct 2016 | Bitcoin Core 0.13.1 released with SegWit support [^13] |
| 15 Nov 2016 | SegWit mainnet signalling window opens [^12] |
| 25 Feb 2017 | Shaolin Fry proposes moving towards user-activated soft forks [^16] |
| 12 Mar 2017 | Fry posts the SegWit flag-day draft, initially for 1 October [^8] |
| 20 Mar 2017 | BIP 148 merged into bitcoin/bips [^9] |
| 26 Mar 2017 | First listed UASF client release [^21] |
| 4 Apr 2017 | BIP 148 changed to stop mandatory signalling at lock-in [^19] |
| 14 Apr 2017 | Maxwell posts his objection; BIP 149 assigned as a fallback [^26][^27] |
| 22 May 2017 | James Hilliard's BIP 91 assigned [^2] |
| 23 May 2017 | New York Agreement published [^29] |
| 10 Jul 2017 | UASF-Segwit 1.0 released [^25] |
| 21 Jul 2017 | BIP 91 reaches its threshold at block 476,768 [^36] |
| 23 Jul 2017 | BIP 91 activates at block 477,120 [^10] |
| **1 Aug 2017** | **BIP 148 enforcement begins; Bitcoin Cash splits off separately** [^41][^6] |
| 8 Aug 2017 | SegWit reaches 1,916 signals at block 479,707 [^44] |
| 9 Aug 2017 | SegWit locked in from block 479,808 [^3] |
| **24 Aug 2017** | **SegWit activates at block 481,824** [^4] |
| 8 Nov 2017 | SegWit2x organisers suspend the 2 MB hard fork [^7] |

![Timeline from SegWit signalling in November 2016 through BIP 148 in March 2017, the New York Agreement in May, SegWit activation on 24 August 2017, and the suspension of SegWit2x in November](/images/blog/bitcoin-uasf-bip-148-2017-timeline.svg)

---

## Common myths about the 2017 Bitcoin UASF

| Common claim | What the record shows |
|---|---|
| **"BIP 148 created Bitcoin Cash."** | False. Bitcoin Cash was a separate hard fork with its own activation time and rules. It shares the date 1 August 2017 with BIP 148 [^5][^1]. |
| **"BIP 148 started at midnight for anyone watching a clock."** | Not exactly. BIP 148 used median time past; the first block the UASF client applied it to was 478,484, timestamped 00:49:33 UTC [^1][^41][^40]. |
| **"UASF nodes rejected many Bitcoin blocks in August."** | False. Every main-chain block from BIP 91's activation until SegWit lock-in signalled for SegWit [^33]. |
| **"SegWit locked in on 21 July 2017."** | False. That date was BIP 91 reaching its own threshold. SegWit locked in at block 479,808 on 9 August [^36][^3][^34]. |
| **"Bitcoin adopted the 2 MB hard fork as part of SegWit."** | False. The SegWit2x hard fork was suspended on 8 November 2017 [^7]. |
| **"Everyone who wanted SegWit supported BIP 148."** | False. Gregory Maxwell supported SegWit but objected to BIP 148 because of the disruption it could cause [^26]. |

---

## Keeping the record public

The summer of 2017 left two kinds of evidence: the mailing-list arguments, and the version fields written into each block. You can place these dates alongside other milestones on our [Bitcoin anniversaries calendar](/blog/bitcoin-anniversaries-calendar), or read how people first began buying and selling bitcoin in our post on [the 10,000 BTC pizza transaction](/blog/bitcoin-pizza-day-transaction).

MOOD prints that public history on clothing. The [Whitepaper T-Shirt](/products/whitepaper-t-shirt) carries all nine pages of Satoshi's paper, the [Genesis T-Shirt](/products/genesis-t-shirt) prints the headline from block 0, and the [Pizza T-Shirt](/products/pizza-t-shirt) puts the public pizza transaction hash on its cuffs. You will find all three in our [Bitcoin T-shirts collection](/bitcoin-t-shirts).
