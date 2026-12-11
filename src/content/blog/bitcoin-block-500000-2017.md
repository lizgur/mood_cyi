---
title: "When Was Bitcoin Block 500,000 Mined? The 18 December 2017 Milestone, Decoded"
meta_title: "Bitcoin Block 500,000: Mined 18 Dec 2017 by BTC.com | MOOD"
description: "Bitcoin block 500,000 was mined on 18 Dec 2017 at 18:35:25 UTC by BTC.com, now CloverPool: 2,701 transactions and a 12.5 BTC subsidy. What its coinbase says."
date: "2026-12-11"
author: "Vlad"
image: "/images/metaimage.png"
draft: false
categories:
  - "History"
tags:
  - "Bitcoin"
  - "History"
  - "bitcoin block 500000"
  - "block 500000"
  - "500000th bitcoin block"
  - "bitcoin block 500000 date"
  - "bitcoin block milestones"
  - "btc.com block 500000"
  - "cloverpool btc.com"
  - "bitcoin coinbase message"
  - "bitcoin block height"
  - "bitcoin halving schedule"
  - "bitcoin subsidy schedule"
faq_section_title: "Bitcoin block 500,000: quick facts"
faqs:
  - title: "When was Bitcoin block 500,000 mined?"
    content: "On 18 December 2017. Its timestamp is 1513622125, which is 18:35:25 UTC.[^1]"
  - title: "Who mined block 500,000?"
    content: "BTC.com. Its coinbase carries the tag `/BTC.COM/` and pays a BTC.com address.[^2][^5] mempool.space labels it \"CloverPool\" because BTC.com rebranded under that name in September 2024.[^6][^7]"
  - title: "Is block 500,000 the 500,000th Bitcoin block?"
    content: "Strictly, it's the 500,001st, because heights start at 0 with the genesis block (BIP 34 defines the genesis block as height zero).[^8] \"The 500,000th block\" is the usual shorthand for height 500,000."
  - title: "Does block 500,000's coinbase contain a message?"
    content: "Only the pool tag `/BTC.COM/`. The rest is the block height, a 4-byte value, a merged-mining commitment and binary extra-nonce data.[^2][^10] We found no milestone message."
  - title: "Did anything change in Bitcoin at block 500,000?"
    content: "No. The subsidy stayed at 12.5 BTC. It only halves at multiples of 210,000, so the next change came at block 630,000 in May 2020.[^11][^17]"
  - title: "How much bitcoin had been issued by block 500,000?"
    content: "By the subsidy schedule, 16,750,012.5 BTC across blocks 0–500,000, about 79.76% of the 21 million cap. That's our arithmetic from GetBlockSubsidy, and it's a schedule figure, not an audit of spendable coins.[^11][^13]"
  - title: "Was block 500,000 related to the CME bitcoin futures launch?"
    content: "Only by date. CME's futures went live on Sunday 17 December 2017 for a trade date of 18 December, the day block 500,000 was mined.[^16]"
after_faq: |
  ## Sources

  1. <span id="source-1"></span>mempool.space API, [block 500,000](https://mempool.space/block/00000000000000000024fb37364cbf81fd49cc2d51c09c75c35433c3a1945d04) (hash 00000000000000000024fb37364cbf81fd49cc2d51c09c75c35433c3a1945d04; timestamp 1513622125; 2,701 tx; size 1,048,581; weight 3,992,793; total fees 339,351,625 sats; reward 1,589,351,625 sats; median fee 340 sat/vB; pool label CloverPool), fetched 11 Dec 2026: https://mempool.space/api/v1/block/00000000000000000024fb37364cbf81fd49cc2d51c09c75c35433c3a1945d04
  2. <span id="source-2"></span>mempool.space, [coinbase transaction 2157b554…cc1dd6](https://mempool.space/tx/2157b554dcfda405233906e461ee593875ae4b1b97615872db6a25130ecc1dd6) (75-byte scriptSig; output 1: 15.89351625 BTC to 34qkc2iac6RsyxZVfyE2S5U5WcRsbg2dpK; output 2: OP_RETURN aa21a9ed… witness commitment)
  3. <span id="source-3"></span>mempool.space, [raw block 500,000](https://mempool.space/api/block/00000000000000000024fb37364cbf81fd49cc2d51c09c75c35433c3a1945d04/raw) (1,048,581 bytes) and header, parsed by us: header double-SHA256 equals the block hash; Merkle root recomputed from 2,701 txids matches; 167 SegWit-serialized transactions including the coinbase; stripped size 981,404
  4. <span id="source-4"></span>mempool.space, blocks 499,999 (0000000000000000007962066dcd6675830883516bcf40047d42740a85eb2919, timestamp 1513622087) and [500,001](https://mempool.space/block/0000000000000000005c9959b3216f8640f94ec96edea69fe12ad7dee8b74e92) (0000000000000000005c9959b3216f8640f94ec96edea69fe12ad7dee8b74e92, timestamp 1513622285, pool CloverPool)
  5. <span id="source-5"></span>mempool/mining-pools, [pools-v2.json](https://github.com/mempool/mining-pools/blob/master/pools-v2.json), entry id 6 "CloverPool" (tags "/BTC.COM/", "/BTC.com/", "btccom", "cloverpool"; addresses incl. 34qkc2iac6RsyxZVfyE2S5U5WcRsbg2dpK)
  6. <span id="source-6"></span>CloverPool, ["9-year-old crypto service provider BTC.com rebranded to CloverPool,"](https://medium.com/@CloverPool_com/9-year-old-crypto-service-provider-btc-com-rebranded-to-clover-pool-7e3ee2df3a90) Medium, 23 September 2024
  7. <span id="source-7"></span>CloverPool Help Center, ["Announcement on Brand Upgrade to CloverPool"](https://help.cloverpool.com/hc/en-us/articles/37617380694425-Announcement-on-Brand-Upgrade-to-CloverPool) (updated 14 February 2025)
  8. <span id="source-8"></span>BIP 34, ["Block v2, Height in Coinbase"](https://github.com/bitcoin/bips/blob/master/bip-0034.mediawiki)
  9. <span id="source-9"></span>BIP 141, ["Segregated Witness (Consensus layer),"](https://github.com/bitcoin/bips/blob/master/bip-0141.mediawiki) section "Commitment structure" (`0x6a24aa21a9ed`)
  10. <span id="source-10"></span>Bitcoin Wiki, ["Merged mining specification,"](https://en.bitcoin.it/wiki/Merged_mining_specification) section "Merged mining coinbase" (magic 0xfa 0xbe 'm' 'm', block_hash, merkle_size, merkle_nonce)
  11. <span id="source-11"></span>Bitcoin Core, [src/validation.cpp](https://github.com/bitcoin/bitcoin/blob/master/src/validation.cpp), `GetBlockSubsidy`
  12. <span id="source-12"></span>Bitcoin Core, [src/kernel/chainparams.cpp](https://github.com/bitcoin/bitcoin/blob/master/src/kernel/chainparams.cpp), mainnet `nSubsidyHalvingInterval = 210000` and `SegwitHeight = 481824`
  13. <span id="source-13"></span>Bitcoin Core, [src/consensus/amount.h](https://github.com/bitcoin/bitcoin/blob/master/src/consensus/amount.h), `MAX_MONEY{21'000'000 * COIN}`
  14. <span id="source-14"></span>u/ningrim, ["Block #500,000 mined!"](https://www.reddit.com/r/Bitcoin/comments/7kn5qx/block_500000_mined/), r/Bitcoin, 18 December 2017 (created 1513622323 = 18:38:43 UTC; 625 points, 99 comments as archived 7 Jan 2018); post and comments read via the Arctic Shift Reddit archive: https://arctic-shift.photon-reddit.com/api/posts/ids?ids=7kn5qx
  15. <span id="source-15"></span>ICOLINK, ["More than 500,000 blocks are produced in the Bitcoin network,"](https://icolink.com/ico-news/more-than-500-000-blocks-are-produced-in-the-bitcoin-network.html) 20 December 2017
  16. <span id="source-16"></span>CME Group, ["CME Group Self-Certifies Bitcoin Futures to Launch Dec. 18,"](https://www.prnewswire.com/news-releases/cme-group-self-certifies-bitcoin-futures-to-launch-dec-18-300564891.html) PR Newswire, 1 December 2017
  17. <span id="source-17"></span>mempool.space, blocks 0 (timestamp 1231006505), 210,000 (1354116278), [420,000](https://mempool.space/block/000000000000000002cce816c0ab2c5c269cb081896b7dcb34b8422d6b74ffa1) (1468082773) and 630,000 (1589225023) (others via `https://mempool.space/api/block-height/<height>`)
  18. <span id="source-18"></span>mempool.space, [block 481,824](https://mempool.space/block/0000000000000000001c8018d9cb3b742ef25114f27563e3fc4a1902167f9893), SegWit activation height (0000000000000000001c8018d9cb3b742ef25114f27563e3fc4a1902167f9893, timestamp 1503539857)
  19. <span id="source-19"></span>mempool.space, [tip height 979,653](https://mempool.space/api/blocks/tip/height) on 11 Dec 2026
---

**Bitcoin block 500,000 was mined on Monday 18 December 2017, with a block timestamp of 18:35:25 UTC. The pool behind it was BTC.com, which renamed itself CloverPool in 2024. The block holds 2,701 transactions and paid its miner 15.89351625 BTC: the 12.5 BTC subsidy plus 3.39351625 BTC in fees.[^1][^2][^5][^6] Its coinbase has no message beyond the pool's tag "/BTC.COM/". There was no protocol event at this height. The network just kept going, though r/Bitcoin noticed within about three minutes.[^2][^14]**

Times are block timestamps from mempool.space, converted to UTC (our conversion). Block timestamps are written by the miner, so treat the seconds as "what the block says," not a stopwatch reading. Every number marked "our arithmetic" is ours, worked from the cited data.

![Plain typographic illustration of a Bitcoin block](/images/metaimage.png)

## Block 500,000 at a glance

| | Block 500,000 | Source |
|---|---|---|
| Hash | 00000000000000000024fb37364cbf81fd49cc2d51c09c75c35433c3a1945d04 | mempool.space[^1] |
| Timestamp | 1513622125 = Mon 18 Dec 2017, 18:35:25 UTC | mempool.space[^1] |
| Pool | BTC.com (mempool.space labels it CloverPool) | mempool.space,[^1] mining-pools list[^5] |
| Transactions | 2,701 (166 of them SegWit, plus a SegWit-style coinbase) | mempool.space,[^1] our parse[^3] |
| Size / weight | 1,048,581 bytes / 3,992,793 weight units | mempool.space,[^1] our parse[^3] |
| Miner reward | 15.89351625 BTC = 12.5 subsidy + 3.39351625 fees | mempool.space[^1][^2] |
| Median fee rate | 340 sat/vB | mempool.space[^1] |
| Previous block | 499,999 at 18:34:47 UTC, 38 seconds earlier | mempool.space[^4] |
| Next block | 500,001 at 18:38:05 UTC, also BTC.com | mempool.space[^4] |

We checked the hash ourselves: double-SHA256 of the 80-byte header from mempool.space gives exactly the hash above. We also rebuilt the Merkle root from all 2,701 transactions in the raw block, and it matches the header (31951c69…31621f).[^3] The block's weight is 99.82% of the 4,000,000 cap (our arithmetic), so it was full. For what "full" means in weight terms, see our post on the [largest Bitcoin block ever](https://moodcyi.com/blog/largest-bitcoin-block-taproot-wizard-2023).

## Who mined block 500,000: BTC.com or CloverPool?

Same pool, two names. Here's how we checked rather than assumed:

1. **The coinbase tag.** The block's coinbase scriptSig contains the ASCII text `/BTC.COM/`.[^2]
2. **The payout address.** The whole 15.89351625 BTC went to one P2SH address, 34qkc2iac6RsyxZVfyE2S5U5WcRsbg2dpK.[^2] mempool.space's open-source pool list attributes both that address and the tag `/BTC.COM/` to the pool it now calls CloverPool.[^5]
3. **The rename.** On 23 September 2024 CloverPool wrote that "BTC.com, a multi-currency mining developer and pool operator, announced that they are rebranding, bringing all its products under a single and new brand: CloverPool."[^6] Its help-centre notice says the brand upgrade launched "in September 2024" with the new site cloverpool.com.[^7]

So in December 2017 this block was mined by **BTC.com**. "CloverPool" is today's label for the same pool. BTC.com also mined the very next block, 500,001.[^4]

## What does block 500,000's coinbase say?

Not much. We decoded the 75-byte coinbase scriptSig of transaction 2157b554…cc1dd6 byte by byte.[^2] Here's all of it:

| Bytes | Hex | What it is |
|---|---|---|
| 0–3 | `03 20a107` | Push of 3 bytes: 0x07a120 little-endian = **500,000**, the block height. BIP 34 requires the height as the first item in every coinbase.[^8] |
| 4–8 | `04 6f0a385a` | Push of 4 bytes. Read as a little-endian Unix time it is 1513622127, 18:35:27 UTC, two seconds after the header timestamp (our reading; the pool didn't document it) |
| 9 | `63` | One byte (ASCII "c") |
| 10–18 | `2f4254432e434f4d2f` | ASCII **`/BTC.COM/`**, the pool tag |
| 19–62 | `fabe6d6d` + 32 bytes + `01000000` + `00000000` | The merged-mining header from the Bitcoin Wiki spec: magic `0xfa 0xbe 'm' 'm'`, a 32-byte aux-chain hash, merkle_size 1 and merkle_nonce 0.[^10] The 32 bytes are bdd0ee86…e0974a |
| 63–74 | `01283da9a172020000000000` | Further binary data, most likely extra-nonce space. We couldn't confirm what it encodes. |

![Byte map of block 500,000's 75-byte coinbase scriptSig: height 500,000, a 4-byte value, the text '/BTC.COM/', a merged-mining marker and a 32-byte hash, then extra nonce bytes](/images/blog/bitcoin-block-500000-2017-coinbase.svg)

The only readable text is `/BTC.COM/` (some explorers show it as `8Zc/BTC.COM/` because they render the bytes before it as characters). There's no headline, greeting or "500,000" note anywhere in it. The merged-mining header means the pool was also committing work for another proof-of-work chain. The coinbase doesn't say which one, so we won't guess.

The coinbase has a second output too: an OP_RETURN starting `aa21a9ed`. That's the SegWit witness commitment defined in BIP 141, which a block must carry when any of its transactions has witness data.[^9] Block 500,000 came 18,176 blocks after SegWit activated at block 481,824 (our arithmetic), and 166 of its 2,700 non-coinbase transactions used it. See our [SegWit activation post](https://moodcyi.com/blog/segwit-activation-2017).[^3][^12][^18]

If you want to compare with a coinbase that *does* carry a message, read our post on [the genesis block's "Chancellor on brink" headline](https://moodcyi.com/blog/genesis-block-message-chancellor-on-brink).

## Did anyone mark the milestone at the time?

Yes, in a small way. The best contemporaneous record we found is a Reddit post. At 18:38:43 UTC, 3 minutes 18 seconds after the block's timestamp (our arithmetic), u/ningrim posted "Block #500,000 mined!" to r/Bitcoin, linking to the block on blockexplorer.com. When an archive captured it on 7 January 2018, it had 625 points and 99 comments.[^14] The replies were mostly jokes about the round number:

- "YAY!! Arbitrary milestone whoo!" (top comment, 18:46 UTC)
- "it would have been funny if a special bonus reward was written into the protocol for mining this block, like a 500,000th customer prize" (the poster, 18:50 UTC)
- "130,000 blocks to go before the Great 2020 BTC Halving occurs" (20:01 UTC)[^14]

That last comment's arithmetic is right: 630,000 − 500,000 = 130,000 (ours).

We also found one short news item. ICOLINK, an ICO-listing site, ran "More than 500,000 blocks are produced in the Bitcoin network" on 20 December 2017. It said: "On December 18, a block numbered 500,000 appeared in the blockchain. This event does not bear any technical or fundamental consequences." It also noted that this "coincided with the launch of trading Bitcoin futures on the CME exchange."[^15] (Its opening line calls the block "yesterday," which doesn't fit a 20 December date. We use the 18 December date from the chain.)

We found no statement from BTC.com, no developer announcement and no special coinbase text marking the block. So we're not calling it a "celebration."

## The CME futures connection

That ICOLINK line is right about the timing. CME Group's 1 December 2017 release says its Bitcoin futures would be available on CME Globex "effective on Sunday, December 17, 2017 for a trade date of December 18."[^16] So block 500,000 was mined on CME's first trade date. The two events are unrelated in mechanism, since futures contracts don't touch the chain, but they share a date. The full futures story, including Cboe's start a week earlier, is in our [first Bitcoin futures post](https://moodcyi.com/blog/first-bitcoin-futures-cboe-cme-2017).

## Where block 500,000 sits in the halving schedule

Block 500,000 changed nothing in the rules. Bitcoin Core's `GetBlockSubsidy` divides the height by `nSubsidyHalvingInterval`, which is 210,000 on mainnet, and halves 50 BTC that many times.[^11][^12] So the subsidy only changes at multiples of 210,000:

| Era | Heights | Subsidy | First block of the era (UTC) |
|---|---|---|---|
| 1 | 0 – 209,999 | 50 BTC | Genesis, 3 Jan 2009, 18:15:05[^17] |
| 2 | 210,000 – 419,999 | 25 BTC | 28 Nov 2012, 15:24:38[^17] |
| 3 | 420,000 – 629,999 | **12.5 BTC** | 9 Jul 2016, 16:46:13[^17] |
| 4 | 630,000 – 839,999 | 6.25 BTC | 11 May 2020, 19:23:43[^17] |

Subsidies follow from GetBlockSubsidy. Dates are from mempool.space.

![Timeline of the subsidy eras: 50 BTC from block 0, 25 BTC from 210,000, 12.5 BTC from 420,000 with block 500,000 marked 80,000 blocks in, 6.25 BTC from 630,000](/images/blog/bitcoin-block-500000-2017-subsidy.svg)

Block 500,000 falls in the third era, 80,000 blocks after block 420,000. That's 38.1% of the way through the era (our arithmetic). The first halving, at block 210,000, is covered in our [first halving post](https://moodcyi.com/blog/first-bitcoin-halving-2012), and the fourth, at block 840,000, in our [Runes post](https://moodcyi.com/blog/runes-launch-halving-2024).

**Remaining-subsidy math (all ours, from the schedule above):**

- Subsidy scheduled for blocks 0 through 500,000: 210,000 × 50 + 210,000 × 25 + 80,001 × 12.5 = **16,750,012.5 BTC**.
- That's about **79.76%** of 21,000,000. Bitcoin Core's `MAX_MONEY` is 21,000,000 BTC,[^13] and summing the schedule exactly gives 20,999,999.9769 BTC.
- That leaves about **4,249,987.5 BTC** of subsidy for every block after 500,000.

This is the schedule's maximum, not a count of coins in circulation or coins anyone can spend. Treat the figures as the protocol's issuance curve, not a supply audit.

**Pace check (ours):** from the genesis timestamp to block 500,000's timestamp is about 3,271 days, an average of about 9.42 minutes per block, slightly faster than the 10-minute target.[^1][^17] Block 630,000 then arrived about 875 days after block 500,000.[^17]

## Block 500,000 today

On 11 December 2026 mempool.space reported a chain tip of 979,653,[^19] so 479,653 blocks have been mined on top of block 500,000 (our arithmetic). 18 December 2026 is its ninth anniversary, 3,287 days after the block (our arithmetic). Block 1,000,000 is 20,347 blocks past today's tip. At the 10-minute target that's roughly 141 days, but that's a back-of-envelope figure, not a forecast.

You can look up any of these blocks yourself, by height or by hash. Our [explorer guide](https://moodcyi.com/blog/find-genesis-block-pizza-transaction-explorer) shows how. More dates like this one are in our [Bitcoin anniversaries calendar](https://moodcyi.com/blog/bitcoin-anniversaries-calendar).

Mood prints the moments that started it all: the [Genesis tee](https://moodcyi.com/products/genesis-t-shirt) (block 0), the [Whitepaper tee](https://moodcyi.com/products/whitepaper-t-shirt) and the [Pizza tee](https://moodcyi.com/products/pizza-t-shirt). The whole range is under [Bitcoin T-shirts](https://moodcyi.com/bitcoin-t-shirts).
