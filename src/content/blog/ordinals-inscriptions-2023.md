---
title: "When Did Bitcoin Ordinals Launch? Inscription 0 in December 2022, ord 0.4.0 on 20 January 2023"
meta_title: "When Did Ordinals Launch? Inscription 0 and ord 0.4.0 | MOOD"
description: "Inscription 0 was mined in block 767,430 on 14 Dec 2022. ord 0.4.0 opened inscriptions to Bitcoin mainnet on 20 Jan 2023. The dates, the Taproot link, the fight."
date: "2026-12-04"
author: "Vlad"
image: "/images/metaimage.png"
draft: false
categories:
  - "History"
tags:
  - "Bitcoin"
  - "History"
faq_section_title: "Bitcoin Ordinals: quick facts"
faqs:
  - title: "When did Bitcoin Ordinals launch?"
    content: "It depends which step you count. The first inscription (inscription 0) was mined on 14 December 2022 in block 767,430.[^10][^11] Inscribing was enabled in ord's code on 9 January 2023,[^5] and ord 0.4.0, which Rodarmor announced as \"finally ready for Bitcoin mainnet,\" was released on 20 January 2023.[^1][^2]"
  - title: "What was the first Ordinals inscription?"
    content: "Inscription 0: a 793-byte PNG at block 767,430, timestamp 2022-12-14 20:32:00 UTC, reveal transaction `6fb976ab…2e442799`.[^10][^12] Casey Rodarmor says he made it.[^6]"
  - title: "What is ord 0.4.0?"
    content: "It's the release of Rodarmor's open-source `ord` wallet and explorer, tagged on 20 January 2023, that he said \"can now be used to make inscriptions on mainnet.\"[^1][^3] It added HTML, SVG, audio and GIF inscriptions, plus Taproot-only wallets.[^4]"
  - title: "Do Ordinals inscriptions need Taproot?"
    content: "Inscription content is stored in Taproot script-path spend scripts, per the Ordinals handbook,[^15] and BIP 342 lifted the 10,000-byte script size limit for those scripts.[^18] Some commentators argue the underlying witness discount dates back to SegWit in 2017.[^21][^22]"
  - title: "When did Taproot activate?"
    content: "At block 709,632, according to BIP 341.[^16] mempool.space gives that block a timestamp of 14 November 2021, 05:15:27 UTC.[^17]"
  - title: "Who created Ordinals?"
    content: "Casey Rodarmor. He made the first commit (to `bitcoin-atoms`) on 12 December 2021, and contributors Liam Scalzulli and Raph joined in 2022, per his account.[^6]"
  - title: "Do Ordinals have a BIP number?"
    content: "No. The pull request opened on 20 January 2023 was closed without a number on 4 March 2026.[^8][^9]"
  - title: "Is this investment advice?"
    content: "No. This is a history post. MOOD sells T-shirts, not inscriptions or financial products."
after_faq: |
  ## What Ordinals has to do with a T-shirt

  Inscription 0 sits at block 767,430. The block everything started from is block 0. Our [Genesis T-shirt](/products/genesis-t-shirt) prints Bitcoin's first block and its [Chancellor headline](/blog/genesis-block-message-chancellor-on-brink), the text Satoshi left in block 0. Text on the chain didn't start with Ordinals. The [Whitepaper T-shirt](/products/whitepaper-t-shirt) carries [the paper itself](/blog/bitcoin-whitepaper-explained). Both are in the [Bitcoin T-shirt collection](/bitcoin-t-shirts). For more dates like this one, see our [Bitcoin anniversaries calendar](/blog/bitcoin-anniversaries-calendar). For the next big 2020s milestone, read [the spot bitcoin ETF approval](/blog/spot-bitcoin-etf-approval-2024).

  <a href="/products/genesis-t-shirt" className="btn btn-primary">Shop the Genesis T-shirt</a>

  ## Sources

  1. <span id="source-1"></span>Casey Rodarmor, ["Inscribing Mainnet,"](https://rodarmor.com/blog/inscribing-mainnet/) Casey Rodarmor's Blog, dated 1.20.2023 ("ord version 0.4.0 has been released. Inscriptions are finally ready for Bitcoin mainnet.")
  2. <span id="source-2"></span>ordinals/ord [GitHub release 0.4.0](https://github.com/ordinals/ord/releases/tag/0.4.0) (API: created_at 2023-01-20T18:37:59Z, published_at 2023-01-20T18:45:16Z; data: https://api.github.com/repos/ordinals/ord/releases/tags/0.4.0)
  3. <span id="source-3"></span>ordinals/ord [annotated git tag 0.4.0](https://api.github.com/repos/ordinals/ord/git/tags/3cd3e66f892d6eff753bd0c16e1977b4cb48bafa) (tagger Casey Rodarmor, 2023-01-20T18:37:59Z, message "Release 0.4.0", commit de6203740a24…)
  4. <span id="source-4"></span>ordinals/ord [CHANGELOG.md](https://github.com/ordinals/ord/blob/master/CHANGELOG.md) (0.2.0 and 0.2.1 dated 2022-12-14; 0.3.0 2022-12-16; 0.4.0 2023-01-19, including #1170, HTML/SVG, audio, GIF, taproot-only wallets; 0.4.1 and 0.4.2 2023-01-24, video and PDF)
  5. <span id="source-5"></span>ordinals/ord [pull request #1170, "Remove mainnet restrictions,"](https://github.com/ordinals/ord/pull/1170) opened 2023-01-07T06:44:27Z, merged 2023-01-09T18:13:00Z (diff removes "is unstable and not yet supported on mainnet" from `ord wallet inscribe`)
  6. <span id="source-6"></span>Casey Rodarmor, ["How Ordinals Came to Be,"](https://rodarmor.com/blog/how-ordinals-came-to-be/) Casey Rodarmor's Blog, dated 9.05.2024
  7. <span id="source-7"></span>Casey Rodarmor (@rodarmor), [post on X](https://x.com/rodarmor/status/1616567899719860230), January 20, 2023, text via X's public oEmbed endpoint
  8. <span id="source-8"></span>bitcoin/bips [pull request #1408, "New BIP: Ordinal Numbers,"](https://github.com/bitcoin/bips/pull/1408) by casey (created 2023-01-20T23:46:13Z; closed, not merged, 2026-03-04T19:32:13Z)
  9. <span id="source-9"></span>Casey Rodarmor, ["The BIP,"](https://rodarmor.com/blog/the-bip/) Casey Rodarmor's Blog, dated 3.16.2026
  10. <span id="source-10"></span>ordinals.com, [Inscription 0](https://ordinals.com/inscription/0) (id 6fb976ab…2e442799i0; image/png, 793 bytes; height 767430; fee 322; timestamp 2022-12-14 20:32:00 UTC)
  11. <span id="source-11"></span>mempool.space, [block 767,430](https://mempool.space/block/000000000000000000029730547464f056f8b6e2e0a02eaf69c24389983a04f5) (hash 000000000000000000029730547464f056f8b6e2e0a02eaf69c24389983a04f5; timestamp 1671049920 = 2022-12-14 20:32:00 UTC; 2,332 transactions; block timestamps are miner-set)
  12. <span id="source-12"></span>mempool.space, [transaction 6fb976ab49dcec017f1e201e84395983204ae1a7c2abf7ced0a85d692e442799](https://mempool.space/tx/6fb976ab49dcec017f1e201e84395983204ae1a7c2abf7ced0a85d692e442799) (spends a v1_p2tr output; witness script contains "ord", "image/png" and a PNG header; fee 322 sats)
  13. <span id="source-13"></span>ordinals.com, [Inscription 1](https://ordinals.com/inscription/1) (image/png, 20,266 bytes; height 767753; timestamp 2022-12-17 04:49:30 UTC)
  14. <span id="source-14"></span>Casey Rodarmor, ["Ordinal Theory,"](https://rodarmor.com/blog/ordinal-theory/) Casey Rodarmor's Blog, dated 7.21.2022
  15. <span id="source-15"></span>Ordinal Theory Handbook, ["Inscriptions"](https://docs.ordinals.com/inscriptions.html) (Taproot script-path storage, witness discount, commit/reveal, envelope format, 520-byte push limit)
  16. <span id="source-16"></span>[BIP 341](https://github.com/bitcoin/bips/blob/master/bip-0341.mediawiki), "Taproot: SegWit version 1 spending rules," Deployment section ("min_activation_height is block 709632"; "The deployment did activate at height 709632 on Bitcoin mainnet.")
  17. <span id="source-17"></span>mempool.space, [block 709,632](https://mempool.space/block/0000000000000000000687bca986194dc2c1f949318629b44bb54ec0a94d8244) (hash 0000000000000000000687bca986194dc2c1f949318629b44bb54ec0a94d8244; timestamp 1636866927 = 2021-11-14 05:15:27 UTC)
  18. <span id="source-18"></span>[BIP 342](https://github.com/bitcoin/bips/blob/master/bip-0342.mediawiki), "Validation of Taproot Scripts" (script size limit of 10000 bytes does not apply; 520-byte stack element limit remains)
  19. <span id="source-19"></span>Frederick Munawa, ["Bitcoin Community Erupts in Existential Debate Over NFT Project Ordinals,"](https://web.archive.org/web/20230201154736/https://www.coindesk.com/tech/2023/01/31/bitcoin-community-erupts-in-existential-debate-over-nft-project-ordinals/) CoinDesk, Jan 31, 2023, 2:55 a.m. UTC (updated 3:59 p.m. UTC), Internet Archive capture 20230201154736
  20. <span id="source-20"></span>Jason Nelson, ["Ordinals Launches NFTs on Bitcoin, Unsurprisingly Sparking Controversy,"](https://decrypt.co/120250/ordinals-launches-nfts-on-bitcoin-triggers-controversy) Decrypt, Jan 31, 2023
  21. <span id="source-21"></span>Jason Nelson, ["Bitcoin NFT Mints Are Rising—But So Are Transaction Fees,"](https://decrypt.co/120573/bitcoin-nft-mints-rising-transaction-fees) Decrypt, Feb 3, 2023 (Dune: 1,000+ total, 420 on Thursday; YCharts $1.53; Dashjr and Seth For Privacy posts)
  22. <span id="source-22"></span>Tim Copeland, ["Luxor mines largest Bitcoin block ever, contains Taproot Wizard NFT,"](https://www.theblock.co/news/ecosystems/2023-02-02-luxor-mines-largest-bitcoin-block-ever-contains-taproot-wizard-nft-207986) The Block, February 2, 2023, 7:10AM EST (fetched via WebFetch; curl got a 403)
  23. <span id="source-23"></span>ordinals.com, [Inscription 652](https://ordinals.com/inscription/0301e0480b374b32851a9462db29dc19fe830a7f7d7a88b81612b9d42099c0aei0) (image/jpeg, 3,915,537 bytes; height 774628; timestamp 2023-02-01 20:38:33 UTC)
  24. <span id="source-24"></span>mempool.space, [block 774,628](https://mempool.space/block/0000000000000000000515e202c8ae73c8155fc472422d7593af87aa74f2cf3d) (hash 0000000000000000000515e202c8ae73c8155fc472422d7593af87aa74f2cf3d; size 3,955,272 bytes; weight 3,992,769; 63 transactions; timestamp 1675283913 = 2023-02-01 20:38:33 UTC)
  25. <span id="source-25"></span>Sam Reynolds, ["Bitcoin Network Activity Spikes to Two-Year High Thanks to NFTs, CryptoQuant Says,"](https://web.archive.org/web/20230211034737/https://www.coindesk.com/markets/2023/02/09/cryptoquant-bitcoin-network-activity-spikes-to-two-year-high-thanks-to-nfts/) CoinDesk, Feb 9, 2023, Internet Archive capture 20230211034737
---

**Bitcoin Ordinals launched in two steps. The first inscription, inscription 0, was mined in block 767,430 on 14 December 2022 at 20:32:00 UTC (block timestamp).[^10][^11] Its creator, Casey Rodarmor, says he made it himself.[^6] Then on 20 January 2023 Rodarmor released ord 0.4.0 and wrote: "Inscriptions are finally ready for Bitcoin mainnet."[^1][^2] Everything about inscriptions depends on Taproot, which activated at block 709,632 in November 2021.[^16][^15] Within two weeks of 0.4.0, Bitcoiners were arguing over whether inscriptions were art or an "attack."[^19]**

![MOOD blog: Bitcoin Ordinals inscriptions, 2022–2023](/images/metaimage.png)

## The Ordinals launch at a glance

| Fact | Value | Source |
|---|---|---|
| First mainnet inscription | Inscription 0, block 767,430, 14 Dec 2022, 20:32:00 UTC (miner-set block time) | ordinals.com,[^10] mempool.space[^11] |
| Who made it | Casey Rodarmor, by his own account | Rodarmor[^6] |
| Inscribing unlocked in ord's code | PR #1170 "Remove mainnet restrictions," merged 9 Jan 2023 | GitHub[^5] |
| ord 0.4.0 tagged and released | 20 Jan 2023, 18:37:59 UTC (tag); release published 18:45:16 UTC | GitHub[^2][^3] |
| Date in ord's own CHANGELOG | 2023-01-19 | CHANGELOG[^4] |
| Announcement | "Inscribing Mainnet" blog post, dated 1.20.2023; tweet the same day | Rodarmor,[^1] X[^7] |
| Ordinals BIP pull request | Opened 20 Jan 2023, closed without a number on 4 Mar 2026 | GitHub,[^8] Rodarmor[^9] |
| What made it possible | Taproot (BIP 341/342), active at block 709,632 | BIP 341,[^16] BIP 342[^18] |
| First "full block" moment | Taproot Wizard, inscription 652, block 774,628, 1 Feb 2023 | ordinals.com,[^23] mempool.space,[^24] The Block[^22] |

![Timeline of the Ordinals launch: 12 Dec 2021 first commit to bitcoin-atoms; 22 Feb 2022 draft ordinals BIP posted to bitcoin-dev; 14 Nov 2021 Taproot active at block 709,632; 14 Dec 2022 inscription 0 in block 767,430; 9 Jan 2023 mainnet restrictions removed from ord; 20 Jan 2023 ord 0.4.0 released, 'Inscribing Mainnet' post, BIP pull request opened; 1 Feb 2023 Taproot Wizard in block 774,628; 4 Mar 2026 BIP pull request closed](/images/blog/ordinals-inscriptions-2023-timeline.svg)

## What are Ordinals and inscriptions?

Two ideas sit under one name.

**Ordinals** are serial numbers for satoshis. In his July 2022 post "Ordinal Theory," Rodarmor described a numbering scheme for sats that "allows tracking and transferring individual sats." Sats are "numbered in the order in which they're mined, and transferred from transaction inputs to transaction outputs in first-in-first-out order." He added: "Ordinals don't require a separate token, another blockchain, or any changes to Bitcoin."[^14]

**Inscriptions** put content on a numbered sat. The project's handbook describes them as inscribing "sats with arbitrary content, creating bitcoin-native digital artifacts, more commonly known as NFTs." The content is "entirely on-chain, stored in taproot script-path spend scripts."[^15] In the announcement post, Rodarmor put it this way: "They do not require a separate token, a side chain, or changing Bitcoin."[^1]

He prefers "digital artifacts" to "NFTs." His argument, in his own words: "digital artifacts are NFTs, but not all NFTs are digital artifacts," because "for an NFT to be a digital artifact, it must be decentralized, immutable, on-chain, and unrestricted."[^1] That's his definition, not a standard one.

## Before launch: atoms, a draft BIP, and $2,000 for a domain

Rodarmor's 2024 post "How Ordinals Came to Be" gives the project's early dates:[^6]

- **12 Dec 2021:** first commit to a repo called `bitcoin-atoms`. "Atoms" were an earlier idea that would "hop from coin to coin with each transaction."
- **5 Jan 2022:** the repo was renamed `ord`.
- **22 Feb 2022:** a draft of the ordinals BIP went to the bitcoin-dev mailing list.
- **9 Mar 2022:** he bought ordinals.com, ordinals.net and ordinals.org. "The .net and .org were free, but the .com was for sale for $2000."
- **8 Jun 2022:** a workshop at BTC++ in Austin, built on an earlier off-chain NFT scheme.

He wrote that the off-chain scheme "had a lot of issues," so he "started trying to figure out where I could stuff content into the Bitcoin blockchain." Taproot scripts won because, unlike most script types, they "had no limit." He also wrote: "Funnily enough, these script-based NFTs were originally called 'runes', but we switched to 'inscriptions' and it stuck."[^6]

## 14 December 2022: inscription 0

"On 2022-12-14 I made the first mainnet inscription," Rodarmor wrote, "followed quickly thereafter by the second mainnet inscription by Rijndael."[^6]

The record matches. On ordinals.com, inscription 0 is a 793-byte `image/png`, inscribed at height 767,430 with a 322-sat fee, timestamp 2022-12-14 20:32:00 UTC.[^10] On mempool.space, block 767,430 carries that same timestamp and holds 2,332 transactions.[^11] (Block timestamps are set by miners.)

You can check this from the raw transaction. Reveal transaction `6fb976ab…2e442799` spends a Taproot (`v1_p2tr`) output. Its witness script contains the bytes `ord`, then `image/png`, then a PNG file header.[^12] That is exactly the "envelope" format the handbook describes: `OP_FALSE OP_IF`, a push of "ord," a content-type field, then the content.[^15] By our reading of the PNG header, the image is 100 × 100 pixels. If you've never opened a raw transaction, our guide to [finding the genesis block and the pizza transaction in an explorer](/blog/find-genesis-block-pizza-transaction-explorer) shows how.

Inscription 1 followed at block 767,753, timestamp 2022-12-17 04:49:30 UTC: a 20,266-byte PNG.[^13] It's the one Rodarmor attributes to Rijndael.[^6]

So why isn't 14 December the launch date? Because, as the next section shows, ord's own code still refused to inscribe on mainnet.

## 9 January 2023: the mainnet lock comes off

Until January, ord's own code blocked inscribing on mainnet. Before pull request #1170, `ord wallet inscribe` called a function that stopped with the message: "`{command}` is unstable and not yet supported on mainnet." Rodarmor opened #1170, "Remove mainnet restrictions," on 7 January 2023 ("We're removing these soon, and they complicate #1158, so let's just get rid of them now"). It was merged on 9 January 2023 at 18:13 UTC.[^5] His own summary: "on 2023-1-9 we enabled it."[^6]

ord's CHANGELOG lists that change under 0.4.0,[^4] so the first tagged release that let anyone inscribe on mainnet was 0.4.0.

## 20 January 2023: ord 0.4.0 and "Inscribing Mainnet"

This is the date the backlog asked us to pin down, so here's the full primary record:

- **The git tag.** Tag `0.4.0` ("Release 0.4.0") was created by Casey Rodarmor and is dated 2023-01-20T18:37:59Z.[^3]
- **The GitHub release.** Release 0.4.0 was created at 18:37:59 UTC and published at 18:45:16 UTC on 20 January 2023.[^2]
- **The CHANGELOG.** ord's CHANGELOG dates 0.4.0 as **2023-01-19**, a day earlier.[^4] We go with the tag and release timestamps, which GitHub recorded automatically, and note the CHANGELOG's date as a discrepancy.
- **The blog post.** "Inscribing Mainnet," dated 1.20.2023, opens: "ord version 0.4.0 has been released. Inscriptions are finally ready for Bitcoin mainnet."[^1]
- **The tweet.** On X, Rodarmor posted: "Inscriptions are finally ready for Bitcoin mainnet. Inscriptions are like NFTs, but are true digital artifacts: decentralized, immutable, always on-chain, and native to Bitcoin." X dates it January 20, 2023.[^7] Decoding the post ID's built-in timestamp gives 22:46:36 UTC (our arithmetic).
- **The BIP request.** At 23:46:13 UTC the same day, Rodarmor opened bitcoin/bips pull request #1408, "New BIP: Ordinal Numbers."[^8] He later wrote: "That same day I opened the now infamous PR requesting a BIP number for ordinals."[^6]

In the post, Rodarmor said 0.4.0 "has been tested carefully, and can now be used to make inscriptions on mainnet," and that those inscriptions "will not break due to a future protocol change." He also called ord "experimental software" that "comes with no warranty or guarantees."[^1] He was open about what was missing: "Two key features are missing: provenance and decentralized markets."[^1]

According to the CHANGELOG, 0.4.0 added "Support HTML and SVG inscriptions," "Audio inscriptions," "Support GIFs," "Create taproot-only wallets" and an RSS feed.[^4] Four days later, 0.4.1 (24 January) added video and PDF inscriptions.[^4]

By our arithmetic, 37 days passed between inscription 0 and the 0.4.0 release.

## Why Ordinals needed Taproot

Taproot is three BIPs: 340, 341 and 342. BIP 341's deployment section sets the mainnet `min_activation_height` at block 709632. It also records the outcome: "The deployment did activate at height 709632 on Bitcoin mainnet."[^16] On mempool.space, block 709,632 has the timestamp 2021-11-14 05:15:27 UTC.[^17]

The detail Ordinals relies on is in BIP 342, which defines the scripting rules for Taproot:

- "The maximum script size of 10000 bytes does not apply. Their size is only implicitly bounded by the block weight limit."[^18]
- "The existing limit of maximum 520 bytes per stack element remains."[^18]

That's why the handbook says "multiple data pushes must be used for large inscriptions, as one of taproot's few restrictions is that individual data pushes may not be larger than 520 bytes."[^15] It also notes that Taproot scripts "receive the witness discount, making inscription content storage relatively economical," and explains the two-step "commit/reveal" process, because "taproot script spends can only be made from existing taproot outputs."[^15]

By our arithmetic, inscription 0 came 57,798 blocks and 395 days after Taproot activated.

**Did Taproot alone make it possible? That's disputed.** CoinDesk wrote that Ordinals "wouldn't be possible without Bitcoin's 2017 Segregated Witness (SegWit) upgrade and the more recent 2021 Taproot upgrade."[^19] The Block said the discount inscriptions use was "mostly introduced by Segwit in 2017 (but has been largely associated with Taproot due to a widely read blog post on the topic)."[^22] Decrypt quoted a post by Seth For Privacy: "This has been possible since SegWit," and "Taproot didn't enable this, it just made it (very) slightly easier and cheaper."[^21] For the SegWit side of the story, see our post on [the Lightning Network whitepaper](/blog/lightning-network-whitepaper-2016).

## Two weeks later: "an attack" or "good for Bitcoin"?

The argument started fast. All of the following are opinions, attributed to the people who held them:

- **Luke Dashjr**, described by CoinDesk as a longtime Bitcoin Core developer, told CoinDesk that Ordinals is an "attack" on Bitcoin.[^19] On 3 February he posted: "We can have NFTs and collectables on Bitcoin without spamming/attacking the network."[^21]
- **Adam Back**, Blockstream's CEO, wrote in a since-deleted tweet quoted by CoinDesk: "It's also fair game for miners to censor the crap as a form of discouragement." He then posted: "We can recognize we can't really stop them and it's a free world with anonymous miners."[^19] On 29 January he tweeted about "the sheer waste and stupidity of an encoding."[^20]
- **Dan Held** tweeted: "Ordinals = NFTs on Bitcoin. This is good for Bitcoin."[^19]
- **Casey Rodarmor** told CoinDesk: "Bitcoin isn't really for anything, it just exists. It has really transcended the intentions of its creator." On fees, he pointed to Bitcoin's "fee market pricing mechanism."[^19] To Decrypt he said: "I actually love the haters," and: "in order for Bitcoin to be secure, blocks must be full — that is part of the Bitcoin security model."[^20]

Bitcoin has argued about its rules before. Our post on [the March 2013 chain fork](/blog/bitcoin-chain-fork-march-2013) covers a much more urgent case. CoinDesk's subsidy point, that block rewards halve every 210,000 blocks, is the same schedule we cover in [the first halving](/blog/first-bitcoin-halving-2012).[^19]

## 1 February 2023: the Taproot Wizard block

On 1 February 2023, the mining company Luxor mined block 774,628. It contained one very large inscription.

- The Block reported that Luxor "mined the largest ever Bitcoin block on Feb. 1." It was "3.96 MB in size, just shy of Bitcoin's 4 MB limit," and held an NFT based on the "magic internet money" meme, branded Taproot Wizards. The Block described it as a collaboration with developer Udi Wertheimer.[^22]
- mempool.space shows block 774,628 at 3,955,272 bytes, weight 3,992,769, 63 transactions, timestamp 2023-02-01 20:38:33 UTC.[^24]
- ordinals.com lists inscription 652 in that block: an `image/jpeg` of 3,915,537 bytes.[^23]

By our arithmetic, that one image takes up about 99% of the block's bytes. The block came 7,198 blocks after inscription 0.

![Bar graphic, block 774,628: 3,955,272 bytes in total, of which 3,915,537 bytes are one JPEG inscription (about 99%)](/images/blog/ordinals-inscriptions-2023-block-774628.svg)

## How fast inscriptions took off

The early numbers are third-party counts from the time, so we attribute each one:

- **Decrypt, 3 Feb 2023:** "More than 1,000 total Bitcoin NFTs have been minted via Ordinals," per Dune data, including 420 new inscriptions on Thursday 2 February. Decrypt said the average fee that day hit its highest level "in more than a month," at $1.53, per YCharts.[^21]
- **CoinDesk, 9 Feb 2023:** "over 13,000 Ordinals minted since December," citing BitMEX Research. CryptoQuant's seven-day average of Bitcoin transactions reached 345,000, "a figure not seen since the second quarter of 2021."[^25]

Rodarmor described the rush in 2024: "There was a trickle of inscriptions, then more, and then a rush, filling every block."[^6]

## The BIP that never got a number

Pull request #1408 stayed open for more than three years. GitHub shows it closed, not merged, on 4 March 2026.[^8] Rodarmor wrote that it was "finally closed by Bryan Bishop, seemingly unilaterally, with the comment 'I am rejecting this proposal to merge Ordinals into the BIP repository and will not be assigning a number.'"[^9] That's Rodarmor's account. We didn't fetch a separate statement from the BIP editors.

So Ordinals has releases, a handbook and a public explorer, but no BIP number.[^8][^15]

As of today, 4 December 2026, ord 0.4.0 is 1,414 days old (our arithmetic).
