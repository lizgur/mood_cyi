---
title: "When Did SegWit Activate? Block 481,824, 24 August 2017"
meta_title: "When Did SegWit Activate? Block 481,824, Aug 2017 | MOOD"
description: "SegWit activated at Bitcoin block 481,824 on 24 August 2017 at 01:57 UTC. BIP 91, the UASF, the Bitcoin Cash split, lock-in and the first SegWit spends."
date: "2026-12-08"
author: "Vlad"
image: "/images/metaimage.png"
draft: false
categories:
  - "History"
tags:
  - "Bitcoin"
  - "History"
  - "when did segwit activate"
  - "segwit activation date"
  - "segwit activation block"
  - "block 481824"
  - "segwit lock in"
  - "bip 91"
  - "bip 148 uasf"
  - "new york agreement segwit2x"
  - "first segwit transaction"
  - "segregated witness 2017"
  - "bip 141"
faq_section_title: "SegWit activation: quick facts"
faqs:
  - title: "When did SegWit activate?"
    content: "At block 481,824, timestamped 24 August 2017 at 01:57:37 UTC (our conversion of the block timestamp), mined by BTCC.[^1][^22]"
  - title: "What block did SegWit activate at?"
    content: "481,824. Bitcoin Core's chainparams.cpp has `consensus.SegwitHeight = 481824`, with the block hash in a comment.[^2]"
  - title: "When did SegWit lock in?"
    content: "The 95% threshold was crossed at block 479,707 on 8 August 2017 (our count), and the formal LOCKED_IN period began at block 479,808 on 9 August 2017.[^18]"
  - title: "What were BIP 91 and BIP 148?"
    content: "BIP 148 was a user-activated soft fork: from 1 August 2017, nodes running it would reject blocks not signalling for SegWit.[^10] BIP 91 let 80% of miners (269 of 336 blocks, bit 4) enforce the same signalling. It crossed its threshold at block 476,768 and was enforced from block 477,120.[^11][^14]"
  - title: "Did Bitcoin Cash split because of SegWit?"
    content: "Bitcoin Cash split on 1 August 2017, after block 478,558, under a hard-fork specification that required a first block larger than 1,000,000 bytes. SegWit entered its lock-in period on Bitcoin eight days later.[^19][^20][^18] This post sticks to the dates and blocks, not the motives."
  - title: "What was the first SegWit transaction?"
    content: "SegWit spends appear in the activation block itself. By our parse, block 481,824 contains six non-coinbase transactions with witness data, including f91d0a8a…, which spends a native SegWit output created in the same block and says \"Bitbank Inc. Japan supports SegWit!\"[^23]"
  - title: "Did SegWit increase the block size?"
    content: "It replaced the 1 MB size limit with a 4,000,000 weight limit.[^3] Bitcoin Magazine wrote at activation that blocks \"can get up to 4 megabytes big — though some 2 megabytes is a more realistic maximum.\"[^22]"
  - title: "What happened to SegWit2x?"
    content: "Its 2 MB hard fork was suspended on 8 November 2017: \"we are suspending our plans for the upcoming 2MB upgrade.\"[^24]"
after_faq: |
  ## Sources

  1. <span id="source-1"></span>mempool.space, [block 481,824](https://mempool.space/block/0000000000000000001c8018d9cb3b742ef25114f27563e3fc4a1902167f9893) (hash 0000000000000000001c8018d9cb3b742ef25114f27563e3fc4a1902167f9893; timestamp 1503539857; pool BTCC; 1,866 transactions; weight 3,954,880; size 989,323 bytes; version 0x20000002), with the coinbase text "/BTCC/ Support /NYA/" read from the raw block; plus blocks 478,557 (median time 1501589769, before the UAHF cut-off), 478,558 (0000000000000000011865af4122fe3b144e2cbeea86142e8ff2fb4107352d43, timestamp 1501593374, median time 1501591048, CloverPool) and 478,559 (00000000000000000019f112ec0a9982926f1258cdcc558dd7c3b7e5dc7fa148, 1501593780, ViaBTC)
  2. <span id="source-2"></span>Bitcoin Core, [src/kernel/chainparams.cpp](https://github.com/bitcoin/bitcoin/blob/master/src/kernel/chainparams.cpp) on master (`consensus.SegwitHeight = 481824; // 0000000000000000001c8018d9cb3b742ef25114f27563e3fc4a1902167f9893`)
  3. <span id="source-3"></span>BIP 141, ["Segregated Witness (Consensus layer),"](https://github.com/bitcoin/bips/blob/master/bip-0141.mediawiki) Eric Lombrozo, Johnson Lau, Pieter Wuille, Assigned 2015-12-21, Status: Deployed (malleability, block weight, witness commitment, P2WPKH nested in P2SH, version upgrades, Deployment section, acknowledgements)
  4. <span id="source-4"></span>BIP 143, ["Transaction Signature Verification for Version 0 Witness Program,"](https://github.com/bitcoin/bips/blob/master/bip-0143.mediawiki) Johnson Lau, Pieter Wuille, Assigned 2016-01-03, Status: Deployed
  5. <span id="source-5"></span>BIP 144, ["Segregated Witness (Peer Services),"](https://github.com/bitcoin/bips/blob/master/bip-0144.mediawiki) Eric Lombrozo, Pieter Wuille, Assigned 2016-01-08, Status: Deployed
  6. <span id="source-6"></span>BIP 9, ["Version bits with timeout and delay,"](https://github.com/bitcoin/bips/blob/master/bip-0009.mediawiki) Pieter Wuille, Peter Todd, Greg Maxwell, Rusty Russell ("These are tallied each retarget period"; "The threshold is ≥1916 blocks (95% of 2016)"; DEFINED / STARTED / LOCKED_IN / ACTIVE states)
  7. <span id="source-7"></span>bitcoincore.org, ["Bitcoin Core 0.13.1 Released with Segregated Witness,"](https://bitcoincore.org/en/2016/10/27/release-0.13.1/) dated October 27, 2016 (segwit timeline, weighting, "about 70% more transactions," testing history)
  8. <span id="source-8"></span>Bitcoin Core, [src/chainparams.cpp](https://github.com/bitcoin/bitcoin/blob/v0.13.1/src/chainparams.cpp) at tag v0.13.1 (`DEPLOYMENT_SEGWIT].bit = 1`; `nStartTime = 1479168000; // November 15th, 2016`; `nTimeout = 1510704000; // November 15th, 2017`)
  9. <span id="source-9"></span>GitHub, bitcoin/bitcoin pull request [#8149](https://github.com/bitcoin/bitcoin/pull/8149), "Segregated witness rebased," by sipa (Pieter Wuille), opened 2016-06-06T13:06:01Z, merged 2016-06-24T16:09:44Z by laanwj
  10. <span id="source-10"></span>BIP 148, ["Mandatory activation of segwit deployment,"](https://github.com/bitcoin/bips/blob/master/bip-0148.mediawiki) Shaolin Fry, Status: Deployed
  11. <span id="source-11"></span>BIP 91, ["Reduced threshold Segwit MASF,"](https://github.com/bitcoin/bips/blob/master/bip-0091.mediawiki) James Hilliard, Status: Deployed (segsignal, bit 4, 269 of 336, start June 1st 2017)
  12. <span id="source-12"></span>Digital Currency Group, ["Bitcoin Scaling Agreement at Consensus 2017,"](https://dcgco.medium.com/bitcoin-scaling-agreement-at-consensus-2017-133521fe9a77) Medium, May 23, 2017 (read via a web fetch because curl returned 403; signatory list "as of May 25" includes BTCC)
  13. <span id="source-13"></span>Sterlin Lujan (Bitcoin.com News), ["56 Bitcoin Companies Approve Segwit-2Mb Combined Fork Plan,"](https://news.bitcoin.com/new-york-bitcoin-miners-tentatively-agree-on-segwit-activation/) published May 23, 2017, 5:12 PM EDT
  14. <span id="source-14"></span>mempool.space, block headers for heights 476,448–477,119 (via /api/v1/blocks), including [block 476,768](https://mempool.space/block/000000000000000000ea12d5c32f279e88abc01ef71b11519cd4076d58ca3589) (000000000000000000ea12d5c32f279e88abc01ef71b11519cd4076d58ca3589, timestamp 1500595608, BWPool, version 0x20000012) and 477,120 (0000000000000000015411ca4b35f7b48ecab015b14de5627b647e262ba0ec40, timestamp 1500785191, BATPOOL); bit-4 count is ours
  15. <span id="source-15"></span>Jamie Redman (Bitcoin.com News), ["Bitcoin Mining Pools Initiate Segwit Lock-in Period,"](https://news.bitcoin.com/bitcoin-mining-pools-initiate-segwit-lock-in-period/) published Jul 21, 2017, 1:06 AM EDT
  16. <span id="source-16"></span>Aaron van Wirdum (Bitcoin Magazine), ["BIP 91 Has Locked In. Here's What That Means (and What It Does Not),"](https://bitcoinmagazine.com/technical/bip-91-has-activated-heres-what-means-and-what-it-does-not) July 21, 2017
  17. <span id="source-17"></span>mempool.space, block headers for heights 475,776–477,791 (via [/api/v1/blocks/477791](https://mempool.space/api/v1/blocks/477791)); bit-1 count (1,440 of 2,016) and last non-signalling block (477,092, CanoePool, timestamp 1500772203) are ours
  18. <span id="source-18"></span>mempool.space, block headers for heights 477,792–479,807 (via /api/v1/blocks; bit-1 count of 2,016 of 2,016 and block 479,707, BitClub, timestamp 1502218521, are ours), and [block 479,808](https://mempool.space/block/0000000000000000012e6060980c6475a9a8e62a1bf44b76c5d51f707d54522c) (0000000000000000012e6060980c6475a9a8e62a1bf44b76c5d51f707d54522c, timestamp 1502282210, Waterhole)
  19. <span id="source-19"></span>["UAHF Technical Specification,"](https://github.com/bitcoincashorg/bitcoincash.org/blob/master/spec/uahf-technical-spec.md) version 1.6, dated 2017-07-24, activation 1501590000 (REQ-3 "fork block must be > 1MB"; SIGHASH_FORKID), bitcoincash.org specification repository
  20. <span id="source-20"></span>Blockchair, [raw Bitcoin Cash block 478,559](https://api.blockchair.com/bitcoin-cash/raw/block/478559) (our parse: hash 000000000000000000651ef99cb9fcbe0dadde1d424bd9f15ff20136191a5eec, previous block 0000000000000000011865af4122fe3b144e2cbeea86142e8ff2fb4107352d43, timestamp 1501611161, 1,915,175 bytes, coinbase "/ViaBTC/Welcome to the world, Shuya Yang!/"); and mempool.space block 478,558 as in note 1.
  21. <span id="source-21"></span>Alyssa Hertig (CoinDesk), ["SegWit Goes Live: Why Bitcoin's Big Upgrade Is a Blockchain Game-Changer,"](https://web.archive.org/web/20170824094137/https://www.coindesk.com/50-blocks-segwit-bitcoins-coming-upgrade-blockchain-game-changer/) Aug 23, 2017 at 19:24 UTC (read via the Wayback Machine capture of 24 Aug 2017)
  22. <span id="source-22"></span>Aaron van Wirdum (Bitcoin Magazine), ["Segregated Witness Activates on Bitcoin: This is What to Expect,"](https://bitcoinmagazine.com/technical/segregated-witness-activates-bitcoin-what-expect) August 24, 2017
  23. <span id="source-23"></span>mempool.space, raw block 481,824 (`/api/block/{hash}/raw`, parsed by us: 7 SegWit-serialized transactions at positions 0, 12, 14, 22, 223, 532, 562) and transactions da917699… (coinbase, witness commitment), 8f907925d2ebe48765103e6845c06f1f2bb77c6adc1cc002865865eb5cfd5c1c, b6e7c5365351ec7f8d29725afcdace8d76cf63a83bc9b58b9ff7cba61670b2be, c586389e5e4b3acb9d6c8be1c19ae8ab2795397633176f5a6442a261bbdefc3a, d09e2a5edbb6a0ac390a52a1b5292d88667f5445eb8e507441737a7bdd7157ee, dfcec48bb8491856c353306ab5febeb7e99e4d783eedf3de98f3ee0812b92bad, [f91d0a8a78462bc59398f2c5d7a84fcff491c26ba54c4833478b202796c8aafd](https://mempool.space/tx/f91d0a8a78462bc59398f2c5d7a84fcff491c26ba54c4833478b202796c8aafd) (OP_RETURN hex decoded by us)
  24. <span id="source-24"></span>Mike Belshe, ["Segwit2x Final Steps,"](https://www.learnbitcoin.com/archive/lists/segwit2x/t/2017/segwit2x-final-steps) bitcoin-segwit2x mailing list, Nov 8, 2017, 16:58 UTC (the original lists.linuxfoundation.org pipermail page returned 418; read via the LearnBitcoin list archive and the full-text repost in [BitcoinTalk topic 2376285](https://bitcointalk.org/index.php?topic=2376285.0))
  25. <span id="source-25"></span>bitcoincore.org, ["Bitcoin Core 0.16.0 Released,"](https://bitcoincore.org/en/2018/02/26/release-0.16.0/) published February 26, 2018 ("full support for segwit in the wallet and user interfaces"; "BIP173 (Bech32) Address support")
  26. <span id="source-26"></span>BIP 341, ["Taproot: SegWit version 1 spending rules"](https://github.com/bitcoin/bips/blob/master/bip-0341.mediawiki) ("a new SegWit version 1 output type"; "The deployment did activate at height 709632 on Bitcoin mainnet")
  27. <span id="source-27"></span>BIP 173, ["Base32 address format for native v0-16 witness outputs,"](https://github.com/bitcoin/bips/blob/master/bip-0173.mediawiki) Pieter Wuille, Greg Maxwell, Assigned 2017-03-20, Status: Deployed
  28. <span id="source-28"></span>Ordinals documentation, ["Inscriptions"](https://docs.ordinals.com/inscriptions.html) (content "stored in taproot script-path spend scripts")
---

**Segregated Witness (SegWit) activated at Bitcoin block 481,824. mempool.space records that block's timestamp as 1503539857, which is Thursday 24 August 2017 at 01:57:37 UTC (our conversion). The block was mined by BTCC, and its coinbase carries the tag "/BTCC/ Support /NYA/".[^1] Bitcoin Core still hard-codes the height today: `consensus.SegwitHeight = 481824`.[^2] Miners had locked SegWit in about two weeks earlier, after a summer of brinkmanship that included BIP 91, the BIP 148 "user-activated soft fork" deadline and the Bitcoin Cash split on 1 August 2017.[^11][^10][^19]**


![Plain typographic illustration of a protocol upgrade](/images/metaimage.png)

## SegWit activation at a glance

| Fact | Value | Source |
|---|---|---|
| Activation block | 481,824, hash 0000000000000000001c8018d9cb3b742ef25114f27563e3fc4a1902167f9893 | mempool.space[^1], Bitcoin Core[^2] |
| Block timestamp | 1503539857 = 24 Aug 2017, 01:57:37 UTC (our conversion) | mempool.space[^1] |
| Mined by | BTCC (1,866 transactions, weight 3,954,880) | mempool.space[^1] |
| What activated | BIP 141 (consensus), BIP 143 (signature hashing), with BIP 144 for peer-to-peer relay | BIPs[^3][^4][^5] |
| Code merged into Bitcoin Core | Pull request #8149, merged 24 Jun 2016 | GitHub[^9] |
| Activation code shipped | Bitcoin Core 0.13.1, announced 27 Oct 2016 | bitcoincore.org[^7] |
| Signalling | Version bit 1, from 15 Nov 2016 to 15 Nov 2017, threshold 1,916 of 2,016 blocks (95%) | BIP 141, BIP 9[^3][^6] |
| Threshold reached | Block 479,707, 8 Aug 2017 (BitClub), by our count | mempool.space[^18] |
| Locked in | From block 479,808, 9 Aug 2017, 12:36:50 UTC | mempool.space[^18] |
| First SegWit spends | In block 481,824 itself: 6 transactions with witness data, by our parse | mempool.space[^23] |


## What SegWit is, in one paragraph

SegWit moves the signatures, the "witness" data, out of the part of a transaction that its ID is calculated from. BIP 141, by Eric Lombrozo, Johnson Lau and Pieter Wuille, lists the first benefit as "Nonintentional malleability becomes impossible," because "signature data is no longer part of the transaction hash."[^3] It also replaced Bitcoin's 1 MB block size limit with a weight limit: "Block weight is defined as Base size * 3 + Total size," and "The new rule is block weight ≤ 4,000,000."[^3] BIP 143, by Johnson Lau and Pieter Wuille, defines a new way of hashing transactions for signatures, and BIP 144, by Eric Lombrozo and Pieter Wuille, covers how nodes pass the new data to each other.[^4][^5]

The Bitcoin Core 0.13.1 announcement put the weighting in plain words: "each byte of a segregated witness is given a weight of 1, each other byte in a block is given a weight of 4, and the maximum allowed weight of a block is 4 million." It estimated that "if all wallets switch to using segwit, the network will be able to support about 70% more transactions."[^7] That 70% is the developers' 2016 estimate, not a measurement.

## Why malleability mattered

Before SegWit, signatures were part of the data a transaction ID is calculated from, so changing how a transaction was signed could change its ID without changing what it paid; BIP 141 says that after SegWit, "changes to how the transaction was signed are no longer relevant to transaction identification."[^3] It adds that fixing this fixing this "enables the building of unconfirmed transaction dependency chains in a trust-free manner," and names the payoff: such chains are "a fundamental building block of more sophisticated payment networks, such as duplex micropayment channel and the Lightning Network."[^3] Our [Lightning Network whitepaper post](https://moodcyi.com/blog/lightning-network-whitepaper-2016) covers that design. (Transaction malleability also comes up in our [Mt. Gox post](https://moodcyi.com/blog/mt-gox-collapse-2014).)

BIP 141 also made future script upgrades easier. It notes that "programs with unknown versions are always considered as anyone-can-spend script," so "it is possible to introduce any new script system with a soft fork."[^3] That is exactly what happened four years later: BIP 341 describes Taproot as "a new SegWit version 1 output type."[^26] See our [Taproot activation post](https://moodcyi.com/blog/taproot-activation-2021).

## From proposal to code: 2015–2016

The Bitcoin Core 0.13.1 announcement gives the development history from the developers' side. "October 2015 was when a developer described how segwit could be implemented in Bitcoin as a soft fork." "December 2015 ended with the launch of a special segwit-specific testnet (called segnet)." "April 2016 opened with a pull request for segwit made to Bitcoin Core," and "May 2016 marked the activation of segwit on Bitcoin's testnet."[^7] BIP 141 was assigned its number on 21 December 2015, and it thanks "Gregory Maxwell for originating many of the ideas in this BIP and Luke-Jr for figuring out how to deploy this as a soft fork."[^3] CoinDesk wrote in 2017 that SegWit "was first proposed in 2015 by Bitcoin Core contributor Pieter Wuille as a possible 'compromise' to the scaling debate."[^21]

The code itself landed as Pieter Wuille's pull request #8149, "Segregated witness rebased." It was opened on 6 June 2016 and merged by Wladimir van der Laan on 24 June 2016.[^9] (Van der Laan turns up in our [Bitcoin Core name post](https://moodcyi.com/blog/bitcoin-core-name-v0-9-2014) too.)

## The 95% rule: Bitcoin Core 0.13.1

The switch-on rules shipped in Bitcoin Core 0.13.1, announced on 27 October 2016. Its timeline:

> Miners will be able to signal that they are willing and able to enforce segwit starting at the beginning of the first 2,016-block retarget period on or after 15 November 2016 (UTC). If 95% of blocks within any retarget period signal support for segwit, it locks-in. After another 2,016-block (roughly two week) retarget period, segwit will activate.[^7]

This used BIP 9 "version bits." BIP 141 assigns SegWit "bit 1," a start time of "midnight 15 November 2016 UTC (Epoch timestamp 1479168000)" and a timeout of "midnight 15 November 2017 UTC (Epoch timestamp 1510704000)."[^3] The same numbers are in Bitcoin Core 0.13.1's chainparams.cpp.[^8] BIP 9 sets the threshold at "≥1916 blocks (95% of 2016)."[^6] (BIP 9 tallies the votes "each retarget period," the same 2,016-block window used for difficulty adjustments;[^6] our [first difficulty adjustment post](https://moodcyi.com/blog/first-bitcoin-difficulty-adjustment-2009) explains where it comes from.)

Miners did not get to 95% for months. By our count of mempool.space block headers, as late as the period from block 475,776 (14 July 2017) to 477,791, only 1,440 of 2,016 blocks signalled bit 1, 71.43% (our count and arithmetic).[^17]

## The summer of 2017: three plans at once

Three proposals ended up pushing in the same direction, for different reasons.

**BIP 148, the UASF.** BIP 148, by the pseudonymous Shaolin Fry, said nodes would enforce SegWit signalling themselves from "midnight August 1st 2017 (epoch time 1501545600)" if SegWit was "not locked-in or activated" by then: "Blocks that do not signal as required will be rejected." It "will cease to be active when segwit is locked-in."[^10]

**The New York Agreement.** On 23 May 2017, Digital Currency Group published the "Bitcoin Scaling Agreement at Consensus 2017." Its signatories agreed to "Activate Segregated Witness at an 80% threshold, signaling at bit 4" and "Activate a 2 MB hard fork within six months."[^12] The plan was later called SegWit2x. The count of signatories depends on the date: DCG's own page now says "As of May 25, this group represents: 58 companies located in 22 countries" and "83.28% of hashing power," while Bitcoin.com reported on 23 May "56 Bitcoin companies" from 21 countries.[^12][^13] DCG's page also notes that "BitGo was erroneously included in this initial published list."[^12]

**BIP 91.** James Hilliard's BIP 91 turned the 80% idea into code. It used "bit 4" under the name "segsignal," with a "269 block activation threshold and 336 block confirmation window." Once active, "all blocks must set … bit field (1&lt;&lt;1)" (SegWit's bit 1), and "Blocks that do not signal as required will be rejected."[^11] In other words, a smaller majority of miners would force the 95% vote for the original SegWit deployment.

## BIP 91 locks in: block 476,768

I counted the BIP 91 windows myself from mempool.space headers. In the 336-block window from 476,448 to 476,783, 284 blocks signalled bit 4, about 84.5% (our count). The 269th, the one that crossed the threshold, was **block 476,768**, mined by BWPool with timestamp **21 July 2017, 00:06:48 UTC**.[^14] BIP 91 then became active after one more window, at **block 477,120**, mined by BATPOOL on **23 July 2017 at 04:46:31 UTC**.[^14]

Bitcoin Magazine reported the lock-in on 21 July: "Up to 90 percent of all hash power signaled support," and "after another 336 blocks, a little over two days from now, all BIP 91–compatible nodes will reject any block that doesn't include bit 1."[^16] Bitcoin.com's Jamie Redman gave the same block and time but a different date: "At approximately 00:06:48 UTC today, July 20, at block height #476768."[^15] The block timestamp is 21 July in UTC, so we use 21 July. (00:06 UTC on 21 July was still the evening of 20 July in US time zones; we haven't checked whether that explains the slip.)

The effect shows up in the headers. By our count, the last block that did not signal bit 1 was 477,092 (CanoePool, 23 July 2017, 01:10:03 UTC), 28 blocks before BIP 91 enforcement began. Every block from 477,093 through 479,807 signalled for SegWit.[^17][^18]

## 1 August 2017: BIP 148's date and the Bitcoin Cash split

Two things were scheduled for 1 August 2017.

BIP 148's enforcement date arrived with SegWit not yet locked in. Its rule would have rejected non-signalling blocks, but by our count there weren't any to reject: every block in the retarget period that began on 27 July signalled bit 1.[^10][^18] That is our reading of the headers. We are not claiming how many nodes actually ran BIP 148.

The same day, a different group left. The UAHF (user-activated hard fork) specification behind Bitcoin Cash, version 1.6 dated 24 July 2017, set an activation time of 1501590000, which is 1 August 2017, 12:20:00 UTC (our conversion). It required the first block after that time to be bigger than the old limit: "The client shall enforce a block size larger than 1,000,000 bytes for the fork block." It also added a new "SIGHASH_FORKID" signature type for replay protection.[^19]

On-chain, block 478,558 (timestamp 13:16:14 UTC, labelled CloverPool on mempool.space) is the last block the two chains share; its median time past, 12:37:28 UTC, was the first past the cut-off; block 478,557's was 12:16:09 UTC (our check).[^1][^20] On the Bitcoin chain, block 478,559 followed at 13:23:00 UTC. On the Bitcoin Cash chain, the first block at height 478,559 had timestamp 18:12:41 UTC, measured 1,915,175 bytes, and carried the coinbase text "/ViaBTC/Welcome to the world, Shuya Yang!/" (our parse of the raw block from Blockchair).[^20] That makes it 4 hours 56 minutes after the last shared block (our arithmetic).

The split was designed not to heal: the spec says the bigger fork block "prevents a re-organization of the forked chain to the original chain."[^19] Our [March 2013 chain fork post](https://moodcyi.com/blog/bitcoin-chain-fork-march-2013) covers a very different, accidental split.

## Lock-in: block 479,707 and block 479,808

Under BIP 9, the vote is counted per retarget period. By our count of all 2,016 headers in the period from block 477,792 (27 July 2017, 11:03:54 UTC) to 479,807 (9 August 2017, 12:08:11 UTC), **all 2,016 blocks signalled bit 1**.[^18] The 1,916th signalling block, the one that made lock-in certain, was **479,707**, mined by BitClub on 8 August 2017 at 18:55:21 UTC.[^18]

The formal LOCKED_IN state starts with the next period, at **block 479,808**, mined by Waterhole on **9 August 2017 at 12:36:50 UTC**.[^18][^6] So you will see both 8 and 9 August cited as "lock-in day." Both are right about different things.

BIP 9 then requires one more full period before the rules switch on.[^6] 479,808 + 2,016 = 481,824 (our arithmetic). The wall-clock gap between those two blocks was 14 days, 13 hours, 20 minutes and 47 seconds (our arithmetic), close to the "roughly two week" period Bitcoin Core promised.[^7]

## 24 August 2017: block 481,824

CoinDesk's Alyssa Hertig opened her 23 August 2017 piece with two words, "Block 481,824," and said SegWit "will activate on bitcoin late today or tomorrow morning." She called the change "perhaps the biggest ever made to the bitcoin software."[^21] The next day, Bitcoin Magazine's Aaron van Wirdum reported: "As of block height 481,824, found at 1:57 UTC by BTCC, all SegWit ready nodes started enforcing the new SegWit consensus rules."[^22] That matches the block's timestamp on mempool.space.[^1]

There is a small irony in the coinbase. The block that switched SegWit on was mined by BTCC, a New York Agreement signatory, and is tagged "/BTCC/ Support /NYA/."[^1][^12]

Van Wirdum also warned against expecting bigger blocks overnight: "At the time of activation, of course, no bitcoins were locked up in SegWit addresses whatsoever," and "some 2 megabytes is a more realistic maximum" for block size, not the theoretical 4.[^22]

## The first SegWit transactions

Some people expect the first SegWit spends to come a block or two later. They didn't. I downloaded block 481,824's raw data from mempool.space and parsed every transaction. Seven of the 1,866 use the SegWit serialization. One is the coinbase, which carries the witness commitment BIP 141 requires. The other six spend outputs with witness data (our parse).[^23][^3]

Three of them left messages in OP_RETURN outputs (decoded by us):[^23]

- "BIP141 \o/ Hello SegWit :-) keep it strong! LLAP Bitcoin twitter.com/khs9ne" (txid 8f907925…)
- "Hello SegWit! :-) Conio welcomes breakthrough innovations. www.conio.com" (txid b6e7c536…)
- "Bitbank Inc. Japan supports SegWit!" (txid f91d0a8a…)

The Bitbank one is neat. Transaction dfcec48b… in the same block created a native SegWit (P2WPKH) output, and f91d0a8a… spent it in the same block, paying to two more native SegWit outputs.[^23] By mempool.space's labels, f91d0a8a… is the only transaction in the block that spends a native P2WPKH output. The other five spend P2SH outputs whose witness data is a signature and a public key, the "P2WPKH nested in P2SH" form BIP 141 describes for backward compatibility (our reading of the witness data).[^23][^3]


## What happened to SegWit2x

The second half of the New York Agreement never happened. On 8 November 2017 at 16:58 UTC, BitGo CEO Mike Belshe emailed the SegWit2x mailing list under the subject "Segwit2x Final Steps." He wrote that "Segwit2x found its first success in August, as it broke the deadlock and quickly led to Segwit's successful activation," but that "it is clear that we have not built sufficient consensus for a clean blocksize upgrade at this time." His conclusion: "we are suspending our plans for the upcoming 2MB upgrade." The email was signed "Mike Belshe, Wences Casares, Jihan Wu, Jeff Garzik, Peter Smith and Erik Voorhees."[^24]

I won't try to settle here who deserves the credit: miners and the NYA, BIP 148 users, or both. The chain only records what happened: BIP 91 enforced bit 1 from block 477,120, every block signalled from 477,093, lock-in followed, and activation came at 481,824.[^14][^17][^18]

## After activation: wallets and bc1 addresses

Activation only made SegWit possible; wallets had to adopt it. Bitcoin Core's own wallet got "full support for segwit in the wallet and user interfaces" in version 0.16.0, published on 26 February 2018, along with "BIP173 (Bech32) Address support ('bc1…' addresses)."[^25] BIP 173, by Pieter Wuille and Greg Maxwell, defines that address format for "native v0-16 witness outputs."[^27]

The SegWit version system later carried Taproot. BIP 341 says: "The deployment did activate at height 709632 on Bitcoin mainnet."[^26] The Ordinals documentation says inscription content is "stored in taproot script-path spend scripts."[^28] See our [Taproot activation post](https://moodcyi.com/blog/taproot-activation-2021) and [Ordinals post](https://moodcyi.com/blog/ordinals-inscriptions-2023).

## SegWit timeline

![Timeline of SegWit: 21 Dec 2015 BIP 141 assigned; 24 Jun 2016 code merged into Bitcoin Core; 27 Oct 2016 Bitcoin Core 0.13.1; 15 Nov 2016 signalling opens; 23 May 2017 New York Agreement; 21 Jul 2017 BIP 91 threshold reached (block 476,768); 23 Jul 2017 BIP 91 enforced (block 477,120); 1 Aug 2017 BIP 148 date and Bitcoin Cash split; 9 Aug 2017 lock-in period begins (block 479,808); 24 Aug 2017 activation at block 481,824](/images/blog/segwit-activation-2017-timeline.svg)

- **21 Dec 2015:** BIP 141 assigned.[^3]
- **24 Jun 2016:** Pull request #8149 merged into Bitcoin Core.[^9]
- **27 Oct 2016:** Bitcoin Core 0.13.1 announced with the SegWit deployment.[^7]
- **15 Nov 2016:** Signalling window opens (bit 1, 95%).[^3][^6]
- **23 May 2017:** New York Agreement published by DCG.[^12]
- **21 Jul 2017, 00:06:48 UTC:** Block 476,768 crosses the BIP 91 threshold (our count).[^14]
- **23 Jul 2017, 04:46:31 UTC:** BIP 91 enforced from block 477,120.[^14]
- **1 Aug 2017:** BIP 148 date; Bitcoin Cash splits after block 478,558.[^10][^19][^20]
- **8 Aug 2017, 18:55:21 UTC:** Block 479,707, the 1,916th signalling block (our count).[^18]
- **9 Aug 2017, 12:36:50 UTC:** LOCKED_IN from block 479,808.[^18]
- **24 Aug 2017, 01:57:37 UTC:** SegWit active from block 481,824.[^1][^2]
- **8 Nov 2017:** SegWit2x's 2 MB hard fork suspended.[^24]
- **26 Feb 2018:** Bitcoin Core 0.16.0 adds full SegWit wallet support and bc1 addresses.[^25]

From 24 August 2017 to today, 8 December 2026, is 3,393 days (our arithmetic).

![Bar graphic of SegWit signalling by retarget period: 1,440 of 2,016 blocks (71.43%) in 475,776–477,791, then 2,016 of 2,016 (100%) in 477,792–479,807, against a threshold of 1,916, recreated as typography](/images/blog/segwit-activation-2017-signalling.svg)

## Wear the history

SegWit is the upgrade that made Lightning practical and set up Taproot, but at MOOD we print the moments it was built on: the [Genesis T-shirt](https://moodcyi.com/products/genesis-t-shirt) with block 0 (the story is in our [genesis block post](https://moodcyi.com/blog/genesis-block-message-chancellor-on-brink)), the [Whitepaper T-shirt](https://moodcyi.com/products/whitepaper-t-shirt) (see our [whitepaper explainer](https://moodcyi.com/blog/bitcoin-whitepaper-explained)), and the [Pizza T-shirt](https://moodcyi.com/products/pizza-t-shirt) from [Bitcoin Pizza Day](https://moodcyi.com/blog/bitcoin-pizza-day-transaction). Browse them all at [Bitcoin T-shirts](https://moodcyi.com/bitcoin-t-shirts). For more dates like 24 August, see our [Bitcoin anniversaries calendar](https://moodcyi.com/blog/bitcoin-anniversaries-calendar); for the end of the same year, our post on the [first bitcoin futures in December 2017](https://moodcyi.com/blog/first-bitcoin-futures-cboe-cme-2017).
