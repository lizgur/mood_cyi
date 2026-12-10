---
title: "What Is the Largest Bitcoin Block Ever? The Taproot Wizard Block and the One That Beat It"
meta_title: "Largest Bitcoin Block Ever: Taproot Wizard 774,628 and 832,849 | MOOD"
description: "Block 774,628, the Taproot Wizard block, was 3,955,272 bytes on 1 Feb 2023. Block 832,849 beat it at 3,990,357 bytes in March 2024. Why 4 MB is the ceiling."
date: "2026-12-10"
author: "Vlad"
image: "/images/metaimage.png"
draft: false
categories:
  - "History"
tags:
  - "Bitcoin"
  - "History"
  - "largest bitcoin block ever"
  - "taproot wizard block"
  - "block 774628"
  - "biggest bitcoin block"
  - "bitcoin block size limit"
  - "4mb bitcoin block"
  - "block 832849"
  - "bitcoin block weight"
  - "luxor taproot wizard"
  - "segwit block weight 4000000"
faq_section_title: "Largest Bitcoin block: quick facts"
faqs:
  - title: "What is the largest Bitcoin block ever mined?"
    content: "The largest we found is block 832,849 (2 March 2024, MARA Pool), at 3,990,357 bytes.[^1] Before it, the record was block 774,628, the Taproot Wizard block (1 February 2023, Luxor), at 3,955,272 bytes.[^2]"
  - title: "What is the Taproot Wizard block?"
    content: "Block 774,628, mined by Luxor on 1 February 2023. Almost all of it is one transaction carrying inscription 652, a 3,915,537-byte JPEG that The Block linked to Udi Wertheimer's Taproot Wizards project.[^6][^8]"
  - title: "What is Bitcoin's block size limit?"
    content: "Since SegWit, the consensus limit is a block weight of 4,000,000, where weight is base size × 3 + total size.[^4][^5] In bytes, that means about 1 MB for a block with no witness data, and just under 4 MB for a block that is almost all witness data."
  - title: "Can a Bitcoin block be exactly 4 MB?"
    content: "No. The header, coinbase and transaction inputs and outputs are base data counted four times, so total size always stays a little under 4,000,000 bytes. Block 832,849 had only 906 bytes of base data and still stopped at 3,990,357 bytes (our arithmetic).[^1][^4]"
  - title: "How much did the Taproot Wizard transaction pay in fees?"
    content: "Zero, per mempool.space and ordinals.com.[^3][^6] The \"0.009 BTC\" in some reports is the block's total fees from its other 62 transactions."
  - title: "Who mined the Taproot Wizard block?"
    content: "Luxor. Its coinbase carries the tag \"Powered by Luxor Tech,\" and mempool.space attributes the block to Luxor.[^3]"
after_faq: |
  ## Sources

  1. <span id="source-1"></span>mempool.space, [block 832,849](https://mempool.space/block/00000000000000000000e37d10aa5a5ece8dba4a20f011280ae3d1880414ff7e) (hash 00000000000000000000e37d10aa5a5ece8dba4a20f011280ae3d1880414ff7e; timestamp 1709402109; size 3,990,357; weight 3,993,075; 7 tx; pool MARA Pool; total fees 59,930,422 sats; coinbase "/MARA Pool (v122723)/")
  2. <span id="source-2"></span>mempool.space, [block 774,628](https://mempool.space/block/0000000000000000000515e202c8ae73c8155fc472422d7593af87aa74f2cf3d) (hash 0000000000000000000515e202c8ae73c8155fc472422d7593af87aa74f2cf3d; timestamp 1675283913; size 3,955,272; weight 3,992,769; 63 tx)
  3. <span id="source-3"></span>mempool.space, [block 774,628 transactions and pool data](https://mempool.space/tx/0301e0480b374b32851a9462db29dc19fe830a7f7d7a88b81612b9d42099c0ae) (pool Luxor; total fees 875,047 sats; reward 625,875,047 sats; coinbase "Powered by Luxor Tech"; tx 0301e0480b374b32851a9462db29dc19fe830a7f7d7a88b81612b9d42099c0ae, 3,938,383 bytes, weight 3,938,665, fee 0)
  4. <span id="source-4"></span>BIP 141, ["Segregated Witness (Consensus layer),"](https://github.com/bitcoin/bips/blob/master/bip-0141.mediawiki) section "Block size"
  5. <span id="source-5"></span>Bitcoin Core, [src/consensus/consensus.h](https://github.com/bitcoin/bitcoin/blob/master/src/consensus/consensus.h)
  6. <span id="source-6"></span>ordinals.com, [inscription 652](https://ordinals.com/inscription/652) (image/jpeg, 3,915,537 bytes, height 774,628, fee 0)
  7. <span id="source-7"></span>ordinals.com, [inscription 63,026,232](https://ordinals.com/inscription/fdb2df5d2b16db1ebcbf09e2d23b3f4e417db44b58e712c99b61f26b52c7cbb5i0) (image/webp, 3,965,824 bytes, height 832,849, fee 59,838,660; address 1A1zP1eP5QGefi2DMPTfTL5SLmv7DivfNa; 112,384 children as of 10 Dec 2026)
  8. <span id="source-8"></span>Tim Copeland, ["Luxor mines largest Bitcoin block ever, contains Taproot Wizard NFT,"](https://www.theblock.co/news/ecosystems/2023-02-02-luxor-mines-largest-bitcoin-block-ever-contains-taproot-wizard-nft-207986) The Block, 2 February 2023, 7:10AM EST
  9. <span id="source-9"></span>Casey Wagner and David Canellis, ["Luxor Mining and crypto developer Udi Wertheimer mined the largest-ever bitcoin block,"](https://blockworks.com/news/inside-bitcoin-biggest-block) Blockworks, 2 February 2023
  10. <span id="source-10"></span>mempool.space, [transaction fdb2df5d…](https://mempool.space/tx/fdb2df5d2b16db1ebcbf09e2d23b3f4e417db44b58e712c99b61f26b52c7cbb5) (3,988,961 bytes; weight 3,989,243; fee 59,838,660 sats)
  11. <span id="source-11"></span>Jamie Redman, ["Marathon Mines Record-Breaking 4 MB Bitcoin Block Linked to Runestone Airdrop,"](https://news.bitcoin.com/marathon-mines-record-breaking-4-mb-bitcoin-block-linked-to-runestone-airdrop/) Bitcoin.com News, 4 March 2024
  12. <span id="source-12"></span>mempool.space, [genesis coinbase transaction](https://mempool.space/tx/4a5e1e4baab89f3a32518a88c31bc87f618f76673e2cc77ab2127b7afdeda33b) (block 0, one 50 BTC P2PK output)
  13. <span id="source-13"></span>mempool.space, [transaction 2e0008b7…](https://mempool.space/tx/2e0008b7931f22492cd0a81b8fe8fbae85b1e6fba12ee752db7493b5e9ce9811) (block 835,352, block time 1710849099; output of 112,385 sats to 1A1zP1eP5QGefi2DMPTfTL5SLmv7DivfNa)
  14. <span id="source-14"></span>mempool.space, [address 1A1zP1eP5QGefi2DMPTfTL5SLmv7DivfNa](https://mempool.space/address/1A1zP1eP5QGefi2DMPTfTL5SLmv7DivfNa) (83,794 funded outputs, 0 spent, as of 10 Dec 2026)
  15. <span id="source-15"></span>mempool.space, [tip height 979,517](https://mempool.space/api/blocks/tip/height) on 10 Dec 2026
  16. <span id="source-16"></span>Bitcoin Core, [src/kernel/chainparams.cpp](https://github.com/bitcoin/bitcoin/blob/master/src/kernel/chainparams.cpp), mainnet `consensus.SegwitHeight = 481824`
  17. <span id="source-17"></span>ordinals/ord GitHub release [0.4.0](https://github.com/ordinals/ord/releases/tag/0.4.0) (published 2023-01-20)
  18. <span id="source-18"></span>Bitcoin Core, [src/policy/policy.h](https://github.com/bitcoin/bitcoin/blob/master/src/policy/policy.h), `DEFAULT_MIN_RELAY_TX_FEE`
  19. <span id="source-19"></span>BIP 341, ["Taproot: SegWit version 1 spending rules,"](https://github.com/bitcoin/bips/blob/master/bip-0341.mediawiki) deployment section
---

**The largest Bitcoin block we could find is block 832,849, mined by MARA Pool on 2 March 2024 at 17:55:09 UTC: 3,990,357 bytes, with only 7 transactions.[^1] It took the record from block 774,628, the "Taproot Wizard" block, which Luxor mined on 1 February 2023 at 20:38:33 UTC: 3,955,272 bytes, with 63 transactions.[^2][^3] Both are just under 4 MB because Bitcoin limits blocks by *weight*, not bytes. Since SegWit, the cap is 4,000,000 weight units, and a block made almost entirely of witness data can get close to, but never reach, 4,000,000 bytes.[^4][^5]**

Times are block timestamps from mempool.space converted to UTC (our conversion). "Largest" here means serialized size in bytes. We say "largest we could find" because we didn't rank all ~979,000 blocks ourselves. More on that below.

![Plain typographic illustration of a Bitcoin block](/images/metaimage.png)

## The two record blocks at a glance

| | Block 774,628 ("Taproot Wizard") | Block 832,849 |
|---|---|---|
| Date (UTC) | Wed 1 Feb 2023, 20:38:33 | Sat 2 Mar 2024, 17:55:09 |
| Pool | Luxor; coinbase tag "Powered by Luxor Tech" | MARA Pool; coinbase tag "/MARA Pool (v122723)/" |
| Size | 3,955,272 bytes | 3,990,357 bytes |
| Weight | 3,992,769 (99.82% of the cap) | 3,993,075 (99.83% of the cap) |
| Transactions | 63 | 7 |
| Largest transaction | 3,938,383 bytes, fee 0 | 3,988,961 bytes, fee 0.5983866 BTC |
| What it carried | Inscription 652, a 3,915,537-byte JPEG | Inscription 63,026,232, a 3,965,824-byte WebP |
| Total fees | 0.00875047 BTC | 0.59930422 BTC |
| Sources | mempool.space,[^2] ordinals.com[^6] | mempool.space,[^1] ordinals.com[^7] |

Percentages, and the difference between the two (35,085 bytes, 58,221 blocks, 395 days), are our arithmetic.

![Side-by-side card, recreated as typography: block 774,628 (1 Feb 2023, Luxor, 63 transactions, 3,955,272 bytes, weight 3,992,769) and block 832,849 (2 Mar 2024, MARA Pool, 7 transactions, 3,990,357 bytes, weight 3,993,075)](/images/blog/largest-bitcoin-block-taproot-wizard-2023-comparison.svg)

## Why can't a Bitcoin block be bigger than 4 MB?

Before SegWit, the rule was simple. BIP 141 puts it plainly: "Blocks are currently limited to 1,000,000 bytes (1MB) total size." SegWit replaced that with a new rule: "*block weight* ≤ 4,000,000."[^4] Bitcoin Core still has both numbers in its consensus code today: `MAX_BLOCK_WEIGHT{4'000'000}` and `MAX_BLOCK_SERIALIZED_SIZE{4'000'000}`.[^5]

Weight is defined in BIP 141 as "*Base size* \* 3 + *Total size*."[^4] Base size is the block without witness data (signatures and other data spenders attach), and total size is everything. So:

- A block with no witness data at all counts every byte four times and is capped at 1,000,000 bytes, the old limit.
- A block that is nearly all witness data counts most of its bytes once, so it can approach 4,000,000 bytes.
- It can never hit exactly 4,000,000 bytes, because the 80-byte header, the coinbase transaction and every transaction's inputs and outputs are base data, counted ×4.

You can see this in the two record blocks. Solving the weight formula for base size (our arithmetic): block 774,628 had 12,499 bytes of base data, and block 832,849 had only 906. That is how the later block squeezed in 35,085 more bytes while staying under the same weight cap. SegWit activated at block 481,824 in August 2017;[^16] our [SegWit activation post](https://moodcyi.com/blog/segwit-activation-2017) covers how that happened.

![Diagram of the block weight rule: weight = base size × 3 + total size, capped at 4,000,000; the smaller the base part, the closer total size can get to 4 MB](/images/blog/largest-bitcoin-block-taproot-wizard-2023-weight.svg)

## 1 February 2023: the Taproot Wizard block (774,628)

Ordinals had gone live on mainnet less than two weeks earlier. ord 0.4.0 shipped on 20 January 2023[^17] (our [Ordinals launch post](https://moodcyi.com/blog/ordinals-inscriptions-2023) has the full timeline). Ordinals inscriptions put files in the witness of a Taproot spend, which is exactly the data the weight rule discounts.

On-chain, the block looks like this:[^2][^3]

- **Block 774,628**, hash 0000…f2cf3d, timestamp 1675283913, which is Wednesday 1 February 2023, 20:38:33 UTC.
- **63 transactions, 3,955,272 bytes, weight 3,992,769.**
- **One transaction dominates it.** Transaction 0301e048…99c0ae is 3,938,383 bytes, about 99.57% of the block (our arithmetic). It spends one Taproot (v1_p2tr) output, and its witness has three items. The middle one is 3,938,182 bytes.
- **The file.** ordinals.com lists that transaction as the reveal for inscription 652: content type image/jpeg, content length 3,915,537 bytes. The JPEG alone is about 99.0% of the whole block (our arithmetic).[^6]
- **The fee was zero.** mempool.space reports a fee of 0 for the inscription transaction, and ordinals.com lists inscription 652's fee as 0.[^3][^6] All 62 other transactions together paid 0.00875047 BTC, and Luxor's coinbase collected 6.25875047 BTC: the 6.25 BTC subsidy plus those fees.[^3]

The zero fee matters. Bitcoin Core nodes don't relay a transaction that pays less than their minimum relay fee by default (`DEFAULT_MIN_RELAY_TX_FEE`),[^18] and a zero-fee transaction pays nothing, so the most likely reading is that the transaction went straight to Luxor and Luxor put it in its own block. That's our inference from the on-chain data. The Block's report hedged the same way, saying the NFT's fee was "potentially just paid to itself."[^8]

### What the press said at the time

- **The Block** (Tim Copeland, 2 February 2023): Luxor "mined the largest ever Bitcoin block on Feb. 1 in order to promote what seems to be a potential NFT collection." It was "3.96 MB in size, just shy of Bitcoin's 4 MB limit," and held an NFT "based on the original 'magic internet money' meme but featuring the name Taproot Wizards." It described the project as a collaboration with developer Udi Wertheimer, and quoted Luxor on Twitter: "Behold, the Taproot Wizard, untethered and freed from his bondage!"[^8]
- **Blockworks** (Casey Wagner and David Canellis, 2 February 2023) called it "the largest-ever bitcoin block," "3.96MB large," and said the inscription's transaction "made up 3.94MB, about 99.5%." It quoted Luxor's head of research and content, Colin Harper: "The image is higher resolution so it contains more pixels (and thus more bytes)."[^9]

Two details in the coverage don't match the chain, so we don't repeat them:

1. **The fee.** The Block wrote that "the NFT cost $209 in transaction fees," and Blockworks said Luxor "earned an additional 0.009 BTC ($209) in fees." On-chain, 0.00875047 BTC (≈0.009) is the block's **total** fees from the other 62 transactions. The inscription transaction itself paid 0.[^2][^3][^8][^9]
2. **The day.** Blockworks says Luxor announced the block "Tuesday." The block's timestamp is Wednesday 1 February 2023, 20:38:33 UTC (our conversion), which is still Wednesday afternoon in US time zones.[^2][^9] We use the block timestamp.

We also don't repeat any dollar figures, and we don't take a side on whether inscriptions belong on Bitcoin. That argument was live at the time, and our Ordinals post quotes both sides.

## 2 March 2024: block 832,849 takes the record

Thirteen months later, a bigger one arrived. mempool.space shows:[^1]

- **Block 832,849**, hash 0000…14ff7e, timestamp 1709402109, which is Saturday 2 March 2024, 17:55:09 UTC.
- **MARA Pool**, coinbase tag "/MARA Pool (v122723)/".
- **7 transactions, 3,990,357 bytes, weight 3,993,075.**
- **One transaction is 99.97% of the block** (our arithmetic): fdb2df5d…c7cbb5, 3,988,961 bytes, with a 3,988,760-byte witness item. Unlike the Wizard, it paid a fee: 0.5983866 BTC.[^10]
- **The file.** ordinals.com lists it as inscription 63,026,232: content type image/webp, 3,965,824 bytes. As of 10 December 2026 it shows 112,384 child inscriptions.[^7]

Bitcoin.com (Jamie Redman, 4 March 2024) reported it as "the most sizable block by byte size ever recorded," "3.99 MB," "tied to the anticipated Runestone airdrop, an Ordinals project spearheaded by Leonidas." It quoted Trevor, co-host of The Ordinal Show, on X: "A bigger block may not even ever be possible."[^11] We attribute the Runestone link to Bitcoin.com; we didn't check who created the inscription.

One detail fits a Mood post. ordinals.com shows the inscription now sits at 1A1zP1eP5QGefi2DMPTfTL5SLmv7DivfNa.[^7] That is how explorers display the public key paid by block 0's coinbase, Satoshi's [genesis block](https://moodcyi.com/blog/genesis-block-message-chancellor-on-brink).[^12] mempool.space shows the transfer, transaction 2e0008b7…ce9811, confirmed in block 835,352 at 11:51:39 UTC on 19 March 2024 (our conversion).[^13] Coins and inscriptions sent there are, in practice, a tribute. Nobody is known to be able to spend from it. That address has received tens of thousands of such sends over the years; mempool.space counts 83,794 funded outputs and 0 spent.[^14] Our [explorer guide](https://moodcyi.com/blog/find-genesis-block-pizza-transaction-explorer) shows how to look it up yourself.

## Is block 832,849 still the largest Bitcoin block?

It's the largest we know of, as of 10 December 2026, with three caveats:

- **We didn't rank every block.** We checked both blocks directly on mempool.space, but we didn't sort all blocks up to today's tip (979,517 when we checked)[^15] by size ourselves. A bulk query to another explorer was rate-limited, so we didn't get a ranked list.
- **Records are measured in bytes.** By weight, both blocks are within 0.2% of the cap. Plenty of ordinary blocks are "full" by weight while being far smaller in bytes.
- **The ceiling is close.** Block 832,849 is 9,643 bytes short of 4,000,000 (our arithmetic). Any new record would have to beat it within that margin.

If a bigger block turns up with a primary source, we'll update this post.

## Why this matters for Bitcoin history

The Taproot Wizard block didn't break a rule; it showed what the 2017 rule always allowed. Before August 2017 a block over 1,000,000 bytes was invalid. After SegWit, a nearly 4 MB block was valid as long as most of it was witness data, and Taproot (active since block 709,632 in November 2021,[^19] see our [Taproot post](https://moodcyi.com/blog/taproot-activation-2021)) made it practical to put large files there. Ordinals turned that into a public demonstration, and [Runes](https://moodcyi.com/blog/runes-launch-halving-2024) later moved a lot of the same activity elsewhere in the block.

Bitcoin's history is written on-chain. You can still look up any of these blocks yourself: block 0, the [pizza transaction](https://moodcyi.com/blog/bitcoin-pizza-day-transaction), or 774,628. Mood's tees print the moments that started it: the [Genesis tee](https://moodcyi.com/products/genesis-t-shirt) (block 0), the [Whitepaper tee](https://moodcyi.com/products/whitepaper-t-shirt) and the [Pizza tee](https://moodcyi.com/products/pizza-t-shirt). The whole range is under [Bitcoin T-shirts](https://moodcyi.com/bitcoin-t-shirts), and more dates are in our [Bitcoin anniversaries calendar](https://moodcyi.com/blog/bitcoin-anniversaries-calendar).
