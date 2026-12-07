---
title: "When Did Taproot Activate? Block 709,632, 14 November 2021"
meta_title: "When Did Taproot Activate? Block 709,632, Nov 2021 | MOOD"
description: "Taproot activated at Bitcoin block 709,632 on 14 November 2021 at 05:15 UTC. The lock-in, Speedy Trial, the first Taproot spends and what changed."
date: "2026-12-07"
author: "Vlad"
image: "/images/metaimage.png"
draft: false
categories:
  - "History"
tags:
  - "Bitcoin"
  - "History"
  - "when did taproot activate"
  - "taproot activation date"
  - "taproot activation block"
  - "block 709632"
  - "taproot lock in"
  - "speedy trial bitcoin"
  - "first taproot transaction"
  - "bitcoin taproot upgrade 2021"
  - "bip 341"
  - "schnorr signatures bitcoin"
faq_section_title: "Taproot activation: quick facts"
faqs:
  - title: "When did Taproot activate?"
    content: "At block 709,632, timestamped 14 November 2021, 05:15:27 UTC, mined by F2Pool.[^1] BIP 341 confirms that \"the deployment did activate at height 709632.\"[^2]"
  - title: "When did Taproot lock in?"
    content: "On 12 June 2021, when block 687,284 became the 1,815th of 2,016 blocks in the period to signal (our count from mempool.space data).[^12] CoinDesk reported 687,284; Bitcoin.com and Cointelegraph reported 687,285.[^13][^14][^15] Formally, the LOCKED_IN state began with the next period at block 687,456 on 13 June 2021.[^2][^12]"
  - title: "Why was there a five-month gap between lock-in and activation?"
    content: "Speedy Trial set a minimum activation height of 709,632, so the rules couldn't switch on earlier even after lock-in.[^2] Optech said the delay \"gives time for users to upgrade their nodes.\"[^16]"
  - title: "Who invented Taproot?"
    content: "Greg Maxwell proposed it on bitcoin-dev on 23 January 2018.[^5] The BIPs were written by Pieter Wuille, Jonas Nick, Tim Ruffing (BIP 340) and Anthony Towns (BIPs 341 and 342).[^2][^7][^8]"
  - title: "Which Bitcoin Core version enforces Taproot?"
    content: "Bitcoin Core 0.21.1 (published 1 May 2021) and later.[^3][^16] Wallet support for Taproot addresses came later, in 22.0 and 23.0.[^24][^25]"
  - title: "What was the first Taproot transaction?"
    content: "The first spend of a Taproot output after activation that I found is txid 33e794d0… in block 709,635 (05:40:13 UTC), with the message \"I like Schnorr sigs and I cannot lie. @bitbug42.\"[^20] Four Taproot outputs were spent before activation, without signatures, in July 2021 (block 692,261).[^22]"
  - title: "Do Taproot addresses look different?"
    content: "Yes. They're SegWit version 1 outputs encoded with Bech32m (BIP 350), so mainnet addresses begin with bc1p.[^2][^26]"
  - title: "Is this investment advice?"
    content: "No. This is a history post. MOOD sells T-shirts, not bitcoin or financial products."
after_faq: |
  ## Sources

  1. <span id="source-1"></span>mempool.space, [block 709,632](https://mempool.space/block/0000000000000000000687bca986194dc2c1f949318629b44bb54ec0a94d8244) (API /api/block and /api/v1/block): hash 0000000000000000000687bca986194dc2c1f949318629b44bb54ec0a94d8244, timestamp 1636866927, median time 1636861723, 2,043 transactions, size 1,410,904 bytes, weight 3,881,749, pool F2Pool, previous block 709,631 (AntPool, 1636865834); full transaction list fetched via `/api/block/{hash}/txs`
  2. <span id="source-2"></span>BIP 341, ["Taproot: SegWit version 1 spending rules,"](https://github.com/bitcoin/bips/blob/master/bip-0341.mediawiki) Pieter Wuille, Jonas Nick, Anthony Towns, Status: Deployed, Assigned 2020-01-19 (Abstract, Motivation, Deployment section with mainnet parameters and "The deployment did activate at height 709632 on Bitcoin mainnet," Acknowledgements)
  3. <span id="source-3"></span>bitcoincore.org, ["Bitcoin Core 0.21.1"](https://bitcoincore.org/en/releases/0.21.1/) release notes, "published on May 01, 2021" (section "Taproot Soft Fork," "Updated RPCs" on BIP 350, change log #21377, #21686, #20861)
  4. <span id="source-4"></span>bitcoin/bitcoin source at tag v0.21.1, [src/chainparams.cpp](https://github.com/bitcoin/bitcoin/blob/v0.21.1/src/chainparams.cpp), mainnet DEPLOYMENT_TAPROOT: bit 2, nStartTime 1619222400 ("April 24th, 2021"), nTimeout 1628640000 ("August 11th, 2021"), min_activation_height 709632 ("Approximately November 12th, 2021")
  5. <span id="source-5"></span>Gregory Maxwell, ["[bitcoin-dev] Taproot: Privacy preserving switchable scripting,"](https://gnusha.org/pi/bitcoindev/CAAS2fgTXg5kk6TyUM9dS=tf5N0_Z-GKVmzMLwTW1HxUgrqdo+Q@mail.gmail.com/) Date: Tue, 23 Jan 2018 00:30:06 +0000 (raw message, gnusha.org public-inbox archive)
  6. <span id="source-6"></span>Pieter Wuille, ["[bitcoin-dev] Taproot proposal,"](https://gnusha.org/pi/bitcoindev/CAPg+sBg6Gg8b7hPogC==fehY3ZTHHpQReqym2fb4XXWFpMM-pQ@mail.gmail.com/) Date: Mon, 6 May 2019 10:57:57 −0700, list-received 17:58:12 UTC (raw message, gnusha.org public-inbox archive)
  7. <span id="source-7"></span>BIP 340, ["Schnorr Signatures for secp256k1,"](https://github.com/bitcoin/bips/blob/master/bip-0340.mediawiki) Pieter Wuille, Jonas Nick, Tim Ruffing, Status: Deployed, Assigned 2020-01-19 ("64-byte Schnorr signatures," DER "up to 72 bytes," batch verification)
  8. <span id="source-8"></span>BIP 342, ["Validation of Taproot Scripts,"](https://github.com/bitcoin/bips/blob/master/bip-0342.mediawiki) Pieter Wuille, Jonas Nick, Anthony Towns, Status: Deployed, Assigned 2020-01-19 (Resource limits: "The maximum script size of 10000 bytes does not apply"; Deployment "identically to Taproot")
  9. <span id="source-9"></span>GitHub, bitcoin/bitcoin pull request #19953, ["Implement BIP 340-342 validation (Schnorr/taproot/tapscript),"](https://github.com/bitcoin/bitcoin/pull/19953) by sipa, opened 2020-09-14T04:53:20Z, merged 2020-10-15T08:23:21Z by laanwj, merge commit 3caee16946575e71e90ead9ac531f5a3a1259307 ("No signing or wallet support of any kind is included")
  10. <span id="source-10"></span>GitHub, bitcoin/bitcoin pull request #21377, ["Speedy trial support for versionbits,"](https://github.com/bitcoin/bitcoin/pull/21377) by ajtowns, opened 2021-03-06, merged 2021-04-15T02:05:16Z by fanquake
  11. <span id="source-11"></span>GitHub, bitcoin/bitcoin pull request #21686, ["Speedy trial activation parameters for Taproot,"](https://github.com/bitcoin/bitcoin/pull/21686) by achow101, opened 2021-04-15T02:37:31Z, merged 2021-04-15T08:20:34Z by maflcko
  12. <span id="source-12"></span>mempool.space block headers for heights 685,440–687,455 (API `/api/v1/blocks/{height}`, all 2,016 fetched); signalling counted by us as version top bits 001 with bit 2 set), plus [block 687,284](https://mempool.space/block/00000000000000000001fed67d51f261ca3ca19fb281e52c6173f1c5f889c84e) (00000000000000000001fed67d51f261ca3ca19fb281e52c6173f1c5f889c84e, F2Pool, 1623499440), 687,285 (0000000000000000000c1c6ccceb78d9f17895b7c0a376865d02e9eb836c6ca5, Braiins Pool, 1623500321) and 687,456 (0000000000000000000a8efe0a1e90a140eba888af012c95571367b2ceea50ac, 1623614836)
  13. <span id="source-13"></span>Christie Harkin (CoinDesk), ["Locked In: Bitcoin's Taproot Upgrade Gets Its 90% Mandate,"](https://web.archive.org/web/20211204180243/https://www.coindesk.com/tech/2021/06/12/locked-in-bitcoins-taproot-upgrade-gets-its-90-mandate/) published 12 Jun 2021, 12:08:37 UTC (read via the Wayback Machine capture of 4 Dec 2021 because coindesk.com returned 429)
  14. <span id="source-14"></span>Cointelegraph Magazine, ["Bitcoin Taproot locked in to improve privacy and introduce smart contracts,"](https://cointelegraph.com/magazine/bitcoin-taproot-locked-in-to-improve-privacy-and-introduce-smart-contracts) published 26 Jun 2021
  15. <span id="source-15"></span>Jamie Redman (Bitcoin.com News), ["Taproot Lock-in Achieved — Bitcoin Network Set to Activate Biggest Upgrade in Four Years,"](https://news.bitcoin.com/taproot-lock-in-achieved-bitcoin-network-set-to-activate-biggest-upgrade-in-four-years/) published 12 Jun 2021, 3:30 PM EDT
  16. <span id="source-16"></span>Bitcoin Optech [Newsletter #153](https://bitcoinops.org/en/newsletters/2021/06/16/), 16 Jun 2021 ("Taproot locked in")
  17. <span id="source-17"></span>Alyssa Hertig (CoinDesk), ["Taproot, Bitcoin's Long-Anticipated Upgrade, Has Activated,"](https://web.archive.org/web/20211206133320/https://www.coindesk.com/tech/2021/11/13/taproot-bitcoins-long-anticipated-upgrade-activates-this-weekend/) first published 13 Nov 2021 01:54 UTC, updated 14 Nov 2021 05:15 UTC and 15 Nov 2021 17:48 UTC (read via the Wayback Machine capture of 6 Dec 2021 because coindesk.com returned 429)
  18. <span id="source-18"></span>Wolfie Zhao (The Block), ["Bitcoin's long-anticipated Taproot upgrade is activated,"](https://www.theblock.co/news/ecosystems/2021-11-14-bitcoin-taproot-activated-124276) published 14 Nov 2021, 00:49 EST (read via a web fetch because curl returned 403)
  19. <span id="source-19"></span>Bitcoin Optech [Newsletter #175](https://bitcoinops.org/en/newsletters/2021/11/17/), 17 Nov 2021 ("Taproot activated"; "BitGo wallets support taproot")
  20. <span id="source-20"></span>mempool.space transactions and blocks: tx 5849051cf3ce36257a1d844e28959f368a35adc9520fb9679175f6cdf8c1f1d1 (block 709,632, OP_RETURN "Taproot FTW! @bitbug42," 88,480-sat P2TR output); tx 777c998695de4b7ecec54c058c73b2cab71184cf1655840935cd9388923dc288 (block 709,632, "gm taproot 🥕"); [tx 33e794d097969002ee05d336686fc03c9e15a597c1b9827669460fac98799036](https://mempool.space/tx/33e794d097969002ee05d336686fc03c9e15a597c1b9827669460fac98799036) (block 709,635, 64-byte witness, fee 21,250 sats, "I like Schnorr sigs and I cannot lie. @bitbug42"); and blocks 709,633–709,638 scanned via `/api/block/{hash}/txs` (709,635: 00000000000000000001f9ee4f69cbc75ce61db5178175c2ad021fe1df5bad8f, Foundry USA, 1636868413)
  21. <span id="source-21"></span>mempool.space, [tx 905ecdf95a84804b192f4dc221cfed4d77959b81ed66013a7e41a6e61e7ed530](https://mempool.space/tx/905ecdf95a84804b192f4dc221cfed4d77959b81ed66013a7e41a6e61e7ed530) (block 709,635, P2TR input with four witness items, OP_RETURN "Thx Satoshi! ∞/21mil First Taproot multisig spend -BitGo")
  22. <span id="source-22"></span>0xB10C, ["On anyone-can-spend Pay-to-Taproot outputs before activation,"](https://b10c.me/blog/007-spending-p2tr-pre-activation/) dated Friday, July 23, 2021, with notes added 2021-07-24 (tx b10c007c60e14f9d087e0291d4d0c7869697c6681d979c6639dbd960792b4d41 in block 692,261); confirmed on mempool.space (four v1_p2tr inputs, no witness)
  23. <span id="source-23"></span>GitHub, bitcoin/bitcoin pull request #23536, ["Enforce Taproot script flags whenever WITNESS is set,"](https://github.com/bitcoin/bitcoin/pull/23536) by maflcko, opened 2021-11-17, merged 2022-03-25T13:12:03Z by laanwj (debug log quoting block 692,261); and current [src/kernel/chainparams.cpp](https://github.com/bitcoin/bitcoin/blob/master/src/kernel/chainparams.cpp) on master, fetched 7 Dec 2026 (`// Taproot exception`)
  24. <span id="source-24"></span>bitcoincore.org, ["Bitcoin Core 22.0"](https://bitcoincore.org/en/releases/22.0/) release notes, "published on September 13, 2021" (Taproot descriptors; #22051, #22154, #22156)
  25. <span id="source-25"></span>bitcoincore.org, ["Bitcoin Core 23.0"](https://bitcoincore.org/en/releases/23.0/) release notes, "published on April 25, 2022" (automatically generated tr() descriptor)
  26. <span id="source-26"></span>BIP 350, ["Bech32m format for v1+ witness addresses,"](https://github.com/bitcoin/bips/blob/master/bip-0350.mediawiki) Pieter Wuille, Status: Deployed (bc1p test vectors)
  27. <span id="source-27"></span>Ordinals documentation, ["Inscriptions"](https://docs.ordinals.com/inscriptions.html) ("stored in taproot script-path spend scripts"), and mempool.space [block 767,430](https://mempool.space/block/000000000000000000029730547464f056f8b6e2e0a02eaf69c24389983a04f5) (000000000000000000029730547464f056f8b6e2e0a02eaf69c24389983a04f5, 2022-12-14 20:32:00 UTC)
  28. <span id="source-28"></span>BIP 9, ["Version bits with timeout and delay"](https://github.com/bitcoin/bips/blob/master/bip-0009.mediawiki) (states: LOCKED_IN "for one retarget period after the first retarget period with STARTED blocks of which at least threshold have the associated bit set"; ACTIVE "for all blocks after the LOCKED_IN retarget period")
---

**Taproot activated at Bitcoin block 709,632. mempool.space records that block's timestamp as 1636866927, which is 14 November 2021 at 05:15:27 UTC (our conversion). The block was mined by F2Pool.[^1] The height wasn't a surprise. BIP 341 had fixed 709,632 as the earliest possible activation height, and it now says: "The deployment did activate at height 709632 on Bitcoin mainnet."[^2] Miners had locked the upgrade in five months earlier, in June 2021, under a method called Speedy Trial.[^3][^12]**


![Plain typographic illustration of a protocol upgrade](/images/metaimage.png)

## Taproot activation at a glance

| Fact | Value | Source |
|---|---|---|
| Activation block | 709,632, hash 0000000000000000000687bca986194dc2c1f949318629b44bb54ec0a94d8244 | mempool.space[^1] |
| Block timestamp | 1636866927 = 14 Nov 2021, 05:15:27 UTC (our conversion) | mempool.space[^1] |
| Mined by | F2Pool (2,043 transactions) | mempool.space[^1] |
| What activated | BIP 340 (Schnorr signatures), BIP 341 (Taproot), BIP 342 (Tapscript) | BIPs[^2][^7][^8] |
| Proposed | Greg Maxwell, "Taproot: Privacy preserving switchable scripting," bitcoin-dev, 23 Jan 2018 | Mailing list[^5] |
| Code merged into Bitcoin Core | Pull request #19953, merged 15 Oct 2020 | GitHub[^9] |
| Activation rules shipped | Bitcoin Core 0.21.1, published 1 May 2021 | bitcoincore.org[^3] |
| Signalling | Version bit 2, threshold 1,815 of 2,016 blocks (90%) | BIP 341[^2] |
| Threshold reached | Block 687,284, 12 Jun 2021 (F2Pool), by our count | mempool.space[^12] |
| First Taproot spend after activation | Block 709,635, 05:40:13 UTC, txid 33e794d0… | mempool.space[^20] |


![Timeline of Taproot: 23 Jan 2018 Greg Maxwell's 'Taproot' email; 6 May 2019 Pieter Wuille's draft BIPs; 19 Jan 2020 BIPs 340–342 assigned; 15 Oct 2020 code merged into Bitcoin Core; 1 May 2021 Bitcoin Core 0.21.1; 12 Jun 2021 the 1,815th signalling block (687,284); 13 Jun 2021 lock-in period begins at 687,456; 14 Nov 2021 activation at block 709,632](/images/blog/taproot-activation-2021-timeline.svg)

## What Taproot is, in one paragraph

Taproot is three Bitcoin Improvement Proposals that activated together. BIP 340 defines "64-byte Schnorr signatures over the elliptic curve secp256k1," replacing the variable-size DER encoding of ECDSA signatures, which can be "up to 72 bytes," and allowing batch verification.[^7] BIP 341 adds "a new SegWit version 1 output type, with spending rules based on Taproot, Schnorr signatures, and Merkle branches."[^2] BIP 342 sets the rules for the scripts inside those outputs, which it calls tapscript.[^8] All three list Pieter Wuille and Jonas Nick as authors. Tim Ruffing is the third author of BIP 340, and Anthony Towns is the third author of BIPs 341 and 342.[^2][^7][^8]

BIP 341 states the goal in one sentence: to "improve privacy, efficiency, and flexibility of Bitcoin's scripting capabilities without adding new security assumptions."[^2] In practice, an output can be spent either with a single key or by revealing one script from a tree of scripts. As long as the key is used, "it is not revealed whether a script path was permitted as well."[^2]

## Where the idea came from: Greg Maxwell, January 2018

The name comes from an email. On 23 January 2018 (00:30:06 UTC), Greg Maxwell posted "Taproot: Privacy preserving switchable scripting" to the bitcoin-dev mailing list.[^5] He noted that most interesting contracts have a branch where everyone simply signs, and argued that "_any_ contract with a fixed finite participant set upfront can be and should be represented as an OR between an N-of-N and whatever more complex contract you might want to represent."[^5]

His key point:

> The special case of a top level "threshold-signature OR arbitrary-conditions" can be made indistinguishable from a normal one-party signature, with no overhead at all, with a special delegating CHECKSIG which I call Taproot.[^5]

He illustrated it with Alice and Bob: if both sign, "no one can tell that the contract alternative exists."[^5] BIP 341 credits that email, saying the BIP "builds on top of earlier published proposals such as Taproot by Greg Maxwell," with "direct contributions from Greg Maxwell and others."[^2]

## From email to code: 2019–2020

Pieter Wuille turned the idea into specifications. On 6 May 2019 he posted "[bitcoin-dev] Taproot proposal," with "two BIP drafts that specify a proposal for a Taproot softfork," plus the Schnorr draft discussed the year before.[^6] His list of ideas included Taproot "to make all outputs and cooperative spends indistinguishable from eachother," Merkle branches "to hide the unexecuted branches in scripts," and replacing OP_CHECKMULTISIG with OP_CHECKSIGADD. He put the consensus changes at "around 520 LoC" (lines of code), excluding the Schnorr module in libsecp256k1.[^6]

The drafts got their numbers, 340, 341 and 342, on 19 January 2020.[^2][^7][^8] The consensus code followed later that year. Wuille's pull request #19953, "Implement BIP 340-342 validation (Schnorr/taproot/tapscript)," was opened on 14 September 2020 and merged by Wladimir van der Laan on 15 October 2020.[^9] (Back in November 2013, van der Laan had opened the GitHub issue that gave Bitcoin Core its name, as our [Bitcoin Core name post](/blog/bitcoin-core-name-v0-9-2014) tells.) The PR is explicit that "No signing or wallet support of any kind is included."[^9] The rules were in the code, but switched off until activation.

## Speedy Trial: how miners locked Taproot in

How to switch the rules on took longer to settle than the rules themselves. The method that shipped was a variant of BIP 9 version bits called Speedy Trial. Two pull requests were merged on 15 April 2021: Anthony Towns's #21377, "Speedy trial support for versionbits," and Andrew Chow's #21686, "Speedy trial activation parameters for Taproot."[^10][^11]

BIP 341 sets out the mainnet parameters: start time "midnight 24 April 2021 UTC," timeout "midnight 11 August 2021 UTC," a threshold of "1815 blocks (90%) instead of 1916 blocks (95%)," and a "min_activation_height" of block 709632.[^2] The same numbers are in Bitcoin Core 0.21.1's chainparams.cpp, where the comment next to 709632 reads "Approximately November 12th, 2021."[^4] Miners signalled with version bit 2.[^2]

The 0.21.1 release notes, published on bitcoincore.org on 1 May 2021, explained it in plain words. If 90% of blocks in a 2,016-block retarget period "(about two weeks)" signalled before the timeout, "the soft fork will be locked in, and taproot will then be active as of block 709632 (expected in early or mid November)."[^3] They also said what would happen otherwise: "a follow-up activation mechanism will be deployed."[^3]

The minimum activation height was the unusual part. Under plain BIP 9, a deployment stays LOCKED_IN "for one retarget period" and then becomes active.[^28] Speedy Trial gave miners a short window to lock in early, then set a fixed date months later so node operators had time to upgrade.[^2][^3]

## The lock-in: block 687,284 or 687,285?

Here the reporting disagrees by one block, so I counted myself.

Using mempool.space's block headers, I checked all 2,016 blocks in the retarget period from 685,440 (30 May 2021, 01:18:41 UTC) to 687,455 (13 June 2021, 20:06:21 UTC). By my count, 1,983 of the 2,016 signalled bit 2, about 98.4% (our count and arithmetic). The 1,815th signalling block, the one that reached the threshold, was **687,284**, mined by F2Pool with timestamp 12 June 2021, 12:04:00 UTC. The next block, 687,285, came at 12:18:41 UTC from the pool mempool.space now labels Braiins Pool, which the 2021 press called Slush Pool.[^12][^14][^15]

![Bar graphic of the lock-in period, blocks 685,440 to 687,455: 1,983 of 2,016 blocks signalled bit 2, against a threshold of 1,815, recreated as typography](/images/blog/taproot-activation-2021-lock-in.svg)


How the press reported it:

- CoinDesk's Christie Harkin, in a story published 12 June 2021 at 12:08 UTC, wrote: "During this second difficulty period, at block 687284, that benchmark was met."[^13] That matches my count.
- Bitcoin.com News (Jamie Redman, 12 June 2021) wrote that the lock-in "was locked in at block height 687,285 and mined by the mining pool Slushpool," citing taproot.watch.[^15]
- Cointelegraph Magazine (26 June 2021) also gave 687,285, but described it as "the 1,816th to include a signal for Taproot activation," which means it was the block after the threshold.[^14]

So the block that crossed 1,815 was 687,284 (our count). 687,285 is the Slush Pool block many celebrated. And neither block marks the formal state change: under BIP 341 the deployment counts as LOCKED_IN from the next retarget period, which began at block 687,456 (13 June 2021, 20:07:16 UTC).[^2][^12] That's why some sources say Taproot locked in on 12 June and others on 13 June.

Cointelegraph called it fitting that Slush Pool, which it says mined the first signalling block in May, "was also brought forth by the miner responsible for actually locking in the upgrade."[^14] (Slush Pool was also Bitcoin's first mining pool, as our [Slush Pool post](/blog/first-bitcoin-mining-pool-slush-2010) explains.) Bitcoin.com quoted Poolin's Alejandro De La Torre: "Taproot has locked-in… Bitcoin protocol upgrade now set to activate in November."[^15]

Bitcoin Optech's newsletter of 16 June 2021 put it this way: "Taproot will be safe to use after block 709,632, which is expected in early or mid November. The delay gives time for users to upgrade their nodes."[^16]

## 14 November 2021: block 709,632

Then came the wait: 22,176 blocks, exactly 11 retarget periods, from 687,456 to 709,632 (our arithmetic). 709,632 is itself a period boundary, 352 × 2,016 (our arithmetic).

The block before it, 709,631, was mined by AntPool at 04:57:14 UTC. Then F2Pool mined 709,632, timestamp 05:15:27 UTC, 14 November 2021. It held 2,043 transactions and weighed 3,881,749 weight units.[^1] The comment in chainparams said "approximately November 12th"; the block arrived two days later than that estimate.[^4]

Contemporaneous reports agree on the time:

- CoinDesk (Alyssa Hertig, story updated 14 Nov 2021): "At 5:15 UTC (00:15 EST) on Sunday, Nov. 14, Taproot, the long-anticipated Bitcoin upgrade, activated at block 709,632."[^17]
- The Block (Wolfie Zhao, 14 Nov 2021): the upgrade "went live when the Bitcoin blockchain reached block 709,632 at 5:15 UTC time on Sunday, which was mined and replayed by F2Pool," calling it "the first major upgrade to the network's code since the introduction of Segregated Witness in 2017."[^18]

CoinDesk also wrote that "only a little more than half of known Bitcoin nodes" were then signalling support for the upgrade, and that wallets would need new code before users could send or receive the new type of transaction.[^17] Bitcoin Optech, three days later, confirmed that "the taproot soft fork activated at block height 709,632," but warned that "several large mining pools are not mining blocks containing taproot spends," which "may indicate that they were falsely signaling readiness."[^19] Its advice: run your own Taproot-enforcing node, "such as Bitcoin Core 22.0."[^19]

## The first Taproot spends

Was block 709,632 full of Taproot transactions? Not quite. I scanned every transaction in it through mempool.space. Nine transactions created Taproot (SegWit v1) outputs, but none spent one.[^1][^20] Two of them carried messages: "gm taproot 🥕" and "Taproot FTW! @bitbug42."[^20] (Creating such outputs was already possible before activation; spending them under the new rules wasn't.)

The first spends came three blocks later. Blocks 709,633 and 709,634 (both AntPool) had none. Block 709,635, mined by Foundry USA at 05:40:13 UTC, contained 16 transactions spending Taproot outputs (our scan).[^20] That's about 25 minutes after the activation block (our arithmetic).

The first of them in block order, transaction 33e794d0…, spends the 88,480-sat Taproot output that "Taproot FTW! @bitbug42" had created in block 709,632. Its witness is a single 64-byte signature, a key-path spend. It pays 21,250 sats in fees and carries the message:[^20]

> I like Schnorr sigs and I cannot lie. @bitbug42

Further down the same block, a transaction with a four-item witness, a script-path spend, carries: "Thx Satoshi! ∞/21mil First Taproot multisig spend -BitGo."[^21] Optech's 17 November newsletter separately reported that "BitGo announced support for both sending from and receiving to taproot outputs using their API."[^19]


## The odd one out: a Taproot spend in July 2021

There's a footnote to "first spend." Before activation, nodes didn't check Taproot outputs at all, so anyone could spend them. In a post dated 23 July 2021, the developer known as 0xB10C described six P2TR outputs already on mainnet, the first created on 17 December 2019 in a purse.io withdrawal test.[^22] With F2Pool's help, he spent four of them in transaction b10c007c… (159,087 sats, donated to brink.dev, with no miner fee), which landed in block 692,261.[^22]

That transaction has no witness at all.[^22] Under Taproot's rules it would be invalid. When Bitcoin Core later applied the Taproot script checks to all historic blocks (pull request #23536, merged 25 March 2022), that block failed with "Witness program was passed an empty witness," so it was added as a named exception.[^23] Today's chainparams.cpp still lists it: `// Taproot exception`, block 0000000000000000000f14c35b2d841e986ab5441de8c585d5ffe55ea1e395ad.[^23] 0xB10C had flagged the downside himself in a note added a day later: with that spend on chain, "the activation height needs to be kept as part of the consensus logic."[^22]

## What changed for users, and when

Activation didn't mean wallets were ready. Bitcoin Core 0.21.1 could pay Taproot addresses, but its notes said it did "not include any code that allows anyone to directly use taproot."[^3] It also implemented BIP 350, the Bech32m address format for "v1+ witness addresses," which is why Taproot addresses start with bc1p.[^3][^26] Wallet support came in steps:

- **Bitcoin Core 22.0** (published 13 September 2021) added Taproot descriptors, which "can be imported into the wallet only after activation has occurred."[^24]
- **Bitcoin Core 23.0** (published 25 April 2022): "Newly created descriptor wallets will contain an automatically generated tr() descriptor which allows for creating single key Taproot receiving addresses."[^25]

CoinDesk's activation story had predicted this pace: "it could take months or years for wallets to board the train."[^17] It also named one long-term use: Taproot "offers the possibility" for Lightning Network transactions "to look just like any other transaction."[^17] (Our [Lightning whitepaper post](/blog/lightning-network-whitepaper-2016) covers where Lightning came from.)

## Taproot's unexpected heir: Ordinals

One small rule in BIP 342 mattered more than anyone expected. For tapscript, "The maximum script size of 10000 bytes does not apply. Their size is only implicitly bounded by the block weight limit."[^8] The Ordinals documentation says inscription content is "stored in taproot script-path spend scripts," and that "Taproot scripts have very few restrictions on their content."[^27]

Inscription 0 landed in block 767,430 on 14 December 2022, 57,798 blocks after Taproot activated (our arithmetic).[^27] Our [Ordinals post](/blog/ordinals-inscriptions-2023) tells that story. To be clear: Taproot's authors don't describe inscriptions as a goal anywhere I found. That's the link between the two events, made by me, not by them.

## What I'm not claiming

- **Node and wallet adoption numbers.** I quote CoinDesk's "a little more than half" of nodes at activation, attributed.[^17] I didn't fetch a node-count dataset, so I give no figure of my own, then or now.
- **Who mined the first signalling block.** Cointelegraph says Slush Pool, in May 2021.[^14] I counted only the lock-in period, not the earlier ones, so that's Cointelegraph's claim.
- **That no one spent Taproot outputs before 709,635 after activation.** My scan covered blocks 709,632 to 709,638. The first spends I found were in 709,635. Blocks 709,632–709,634 had none.[^1][^20]
- **What Taproot did to fees or privacy in practice.** That needs data I haven't sourced.

## What this has to do with a T-shirt

Taproot changed how coins can be locked, but every rule it added sits on top of a chain that starts at block 0, the block printed on our [Genesis T-shirt](/products/genesis-t-shirt). The [Whitepaper T-shirt](/products/whitepaper-t-shirt) carries the nine pages Bitcoin started from (our [whitepaper explainer](/blog/bitcoin-whitepaper-explained) walks through them), years before anyone had heard of Schnorr signatures in Bitcoin. And the [Pizza Day T-shirt](/products/pizza-t-shirt) remembers the first time the network bought something real. All three are in the [Bitcoin T-shirt collection](/bitcoin-t-shirts).

For more on how Bitcoin's rules are changed, and occasionally break, read about the [March 2013 chain fork](/blog/bitcoin-chain-fork-march-2013) and the [first difficulty adjustment](/blog/first-bitcoin-difficulty-adjustment-2009), at block 32,256, which is 16 × 2,016, the same kind of boundary as 709,632 (our arithmetic). Earlier in 2021 there was [Tesla's bitcoin disclosure](/blog/tesla-bitcoin-purchase-2021). The [Bitcoin anniversaries calendar](/blog/bitcoin-anniversaries-calendar) has more dates like this one.

As of today, 7 December 2026, it's 1,849 days since block 709,632 (our arithmetic).
