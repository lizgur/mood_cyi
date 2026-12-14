---
title: "When Was the 2016 Bitcoin Halving? Block 420,000, 9 July 2016"
meta_title: "Bitcoin Halving 2016: Block 420,000, 25 to 12.5 BTC | MOOD"
description: "The second Bitcoin halving came at block 420,000 on 9 July 2016, 16:46 UTC, cutting the subsidy from 25 to 12.5 BTC. The block, its message, the aftermath."
date: "2026-12-14"
author: "Vlad"
image: "/images/metaimage.png"
draft: false
categories:
  - "History"
tags:
  - "Bitcoin"
  - "History"
  - "bitcoin halving 2016"
  - "second bitcoin halving"
  - "block 420000"
  - "bitcoin halving july 2016"
  - "2016 halving date"
  - "bitcoin 25 to 12.5 btc"
  - "chandler guo loves yangyang jin"
  - "f2pool block 420000"
  - "last 25 btc block"
faq_section_title: "Bitcoin Halving 2016: quick facts"
faqs:
  - title: "When was the 2016 Bitcoin halving?"
    content: "At block 420,000, timestamped 9 July 2016, 16:46:13 UTC (our conversion of mempool.space's 1468082773).[^1]"
  - title: "What block was the second Bitcoin halving?"
    content: "Block 420,000, hash `000000000000000002cce816c0ab2c5c269cb081896b7dcb34b8422d6b74ffa1`.[^1]"
  - title: "How much did the block reward drop in 2016?"
    content: "The subsidy fell from 25 BTC to 12.5 BTC per block. Fees are paid on top, so block 420,000's coinbase was 13.07569681 BTC.[^1][^4]"
  - title: "Who mined block 420,000?"
    content: "mempool.space labels it F2Pool, and the coinbase reads \"Mined by zzhhzz\". A same-day Reddit post quoting F2Pool's site said zzhhzz was an F2Pool miner who would get a 1 BTC bonus.[^1][^10]"
  - title: "What does \"Chandler Guo loves YangYang Jin\" mean?"
    content: "It's text the miner put in block 420,000's coinbase, alongside F2Pool's \"Discus Fish\" signature and \"Mined by zzhhzz\". Reddit noticed it within minutes. We found no news report explaining it and won't speculate about the people named.[^1][^11][^12]"
  - title: "What was the last 25 BTC block?"
    content: "Block 419,999, mined by AntPool at 16:41:53 UTC. It contained only its coinbase transaction and no fees.[^2]"
  - title: "Did the hash rate crash after the 2016 halving?"
    content: "No. Bitcoin Magazine estimated a drop of about one percent in the first week. On-chain, the first full post-halving retarget period ran about 6% slow, and difficulty fell 5.43% on 2 August 2016 (our arithmetic).[^17][^8]"
  - title: "When was the next halving after 2016?"
    content: "The third halving was block 630,000 on 11 May 2020 (12.5 → 6.25 BTC).[^22] The fourth was block 840,000 in April 2024, covered in our [Runes post](https://moodcyi.com/blog/runes-launch-halving-2024)."
after_faq: |
  ## Sources

  1. <span id="source-1"></span>mempool.space, [block 420,000](https://mempool.space/block/000000000000000002cce816c0ab2c5c269cb081896b7dcb34b8422d6b74ffa1) (hash 000000000000000002cce816c0ab2c5c269cb081896b7dcb34b8422d6b74ffa1; timestamp 1468082773; F2Pool; 1,257 txs; 999,838 bytes; weight 3,999,352; total fees 57,569,681 sats; reward 1,307,569,681 sats; coinbaseRaw 03a06806…), and its coinbase transaction 5787c3d0740f13f280118404405f1c93fb7a63a953fa482b13e23c3b03a14bd4 (one output, 13.07569681 BTC to 1KFHE7w8BhaENAswwryaoccDb6qcT6DbYY), fetched 14 Dec 2026; header double-SHA256 and scriptSig UTF-8 decode done by us: https://mempool.space/block/000000000000000002cce816c0ab2c5c269cb081896b7dcb34b8422d6b74ffa1 and https://mempool.space/tx/5787c3d0740f13f280118404405f1c93fb7a63a953fa482b13e23c3b03a14bd4
  2. <span id="source-2"></span>mempool.space, [block 419,999](https://mempool.space/block/000000000000000003035bc31911d3eea46c8a23b36d6d558141d1d09cc960cf) (hash 000000000000000003035bc31911d3eea46c8a23b36d6d558141d1d09cc960cf; timestamp 1468082513; AntPool; 1 tx; 210 bytes; fees 0; coinbase 3c3cf3cea4349a6b1c7831bafad01c752c5853c99990a74e15240b1a35821b59 paying 25 BTC): https://mempool.space/block/000000000000000003035bc31911d3eea46c8a23b36d6d558141d1d09cc960cf
  3. <span id="source-3"></span>mempool.space, [block 420,001](https://mempool.space/block/000000000000000004db7eebf333b81f2529835102f7f7e86eca889287148885) (hash 000000000000000004db7eebf333b81f2529835102f7f7e86eca889287148885; timestamp 1468082787; BTCC; 40 txs; coinbase 78d6bcc28342c7ce5af4a72d35b1fc48a60b18dbd99c9ba9701f96430cc5399e paying 12.51263172 BTC): https://mempool.space/block/000000000000000004db7eebf333b81f2529835102f7f7e86eca889287148885
  4. <span id="source-4"></span>Bitcoin Core source at tag v0.12.1 (tag commit dated 2016-04-14): src/main.cpp (`GetBlockSubsidy`; "coinbase pays too much … bad-cb-amount"), src/chainparams.cpp (`consensus.nSubsidyHalvingInterval = 210000`), src/consensus/consensus.h (`MAX_BLOCK_SIZE = 1000000`, `COINBASE_MATURITY = 100`), src/amount.h (`COIN = 100000000`, `MAX_MONEY = 21000000 * COIN`): https://github.com/bitcoin/bitcoin/blob/v0.12.1/src/main.cpp, https://github.com/bitcoin/bitcoin/blob/v0.12.1/src/chainparams.cpp, https://github.com/bitcoin/bitcoin/blob/v0.12.1/src/consensus/consensus.h, https://github.com/bitcoin/bitcoin/releases/tag/v0.12.1
  5. <span id="source-5"></span>Bitcoin Core master, fetched 14 Dec 2026: src/validation.cpp (`GetBlockSubsidy`) and src/kernel/chainparams.cpp (`consensus.nSubsidyHalvingInterval = 210000`): https://github.com/bitcoin/bitcoin/blob/master/src/validation.cpp and https://github.com/bitcoin/bitcoin/blob/master/src/kernel/chainparams.cpp
  6. <span id="source-6"></span>BIP 42, "A finite monetary supply for Bitcoin," Pieter Wuille, Assigned 2014-04-01, Status: Deployed (a deliberately humorous write-up; "the genesis coinbase output, which is not actually spendable"); GitHub PR #3842, "Fix for GetBlockValue() after block 13,440,000," by ditto-b, opened 2014-03-11, merged 2014-04-03 by gavinandresen: https://github.com/bitcoin/bips/blob/master/bip-0042.mediawiki and https://github.com/bitcoin/bitcoin/pull/3842
  7. <span id="source-7"></span>mempool.space, [block 210,000](https://mempool.space/block/000000000000048b95347e83192f69cf0366076336c639f9b7228e9ba171342e) (hash 000000000000048b95347e83192f69cf0366076336c639f9b7228e9ba171342e; timestamp 1354116278; difficulty 3,438,908.96; 457 txs; labelled Braiins Pool): https://mempool.space/block/000000000000048b95347e83192f69cf0366076336c639f9b7228e9ba171342e
  8. <span id="source-8"></span>mempool.space API, blocks 419,327, 419,328, 421,343, 421,344, 423,359 and 423,360 (timestamps and difficulty; 419,328 = 2016-07-04 23:16:01 UTC, difficulty 213,398,925,331.32; 421,344 = 2016-07-18 23:22:42 UTC, 213,492,501,107.51; 423,360 = 2016-08-02 18:50:42 UTC, 201,893,210,853.06); period lengths and percentages are ours: https://mempool.space/api/block-height/423360
  9. <span id="source-9"></span>mempool.space API, outspends of 5787c3d0…03a14bd4 (spent by abcec0c2d451ae50e7ae27de36b0d4517c15fb3f5f4ec467f26a6e39f3b7c235, input 9, block 420,212, block time 1468200894): https://mempool.space/tx/abcec0c2d451ae50e7ae27de36b0d4517c15fb3f5f4ec467f26a6e39f3b7c235
  10. <span id="source-10"></span>Reddit r/Bitcoin, u/HeadCRasher, ["Congratulations to F2Pool miner zzhhzz, who mined block 420000. He will receive 1 BTC from the pool as bonus. Thanks!"](https://www.reddit.com/r/Bitcoin/comments/4s14aq/congratulations_to_f2pool_miner_zzhhzz_who_mined/) ("Seen on https://www.f2pool.com/"), 9 July 2016: https://www.reddit.com/r/Bitcoin/comments/4s14aq/congratulations_to_f2pool_miner_zzhhzz_who_mined/
  11. <span id="source-11"></span>Reddit r/Bitcoin, u/HeadCRasher, ["The first 1/4 Block is a profession of love: Chandler Guo loves YangYang Jin."](https://www.reddit.com/r/Bitcoin/comments/4s14po/the_first_14_block_is_a_profession_of_love/), 9 July 2016: https://www.reddit.com/r/Bitcoin/comments/4s14po/the_first_14_block_is_a_profession_of_love/
  12. <span id="source-12"></span>Reddit r/btc, u/Drunkenaardvark, ["Congratulations to Chandler & YangYang! - Message from block #420,000,"](https://www.reddit.com/r/btc/comments/4s1ht9/congratulations_to_chandler_yangyang_message_from/) 9 July 2016: https://www.reddit.com/r/btc/comments/4s1ht9/congratulations_to_chandler_yangyang_message_from/
  13. <span id="source-13"></span>f2pool, Ashton Playsted, ["Genesis: A look back on the origins of Bitcoin mining in China,"](https://f2pool.io/mining/insights/20201119-genesis-origins-of-bitcoin-mining-in-china/) 19 November 2020 ("Shixing Mao, popularly known as Discus Fish … co-founders of f2pool"; "launched to the public in April 2013"): https://f2pool.io/mining/insights/20201119-genesis-origins-of-bitcoin-mining-in-china/
  14. <span id="source-14"></span>The Book of Bitcoin, ["Mining pools"](https://thebookofbitcoin.github.io/html/mining/mining_pools.html) (F2Pool "also known as Discus Fish … in operation since May of 2013 … coinbase signature 七彩神仙魚, the handle of one of their operators"): https://thebookofbitcoin.github.io/html/mining/mining_pools.html
  15. <span id="source-15"></span>Aaron van Wirdum, ["Bitcoin Miners Share Optimism as Second Bitcoin Halving Approaches,"](https://bitcoinmagazine.com/technical/bitcoin-miners-share-optimism-as-second-bitcoin-halving-approaches-1467824114) Bitcoin Magazine, 6 July 2016: https://bitcoinmagazine.com/technical/bitcoin-miners-share-optimism-as-second-bitcoin-halving-approaches-1467824114
  16. <span id="source-16"></span>Aaron van Wirdum, ["The Halving: Then & Now – a Bitcoin Magazine Infographic,"](https://bitcoinmagazine.com/technical/the-halving-then-now-a-bitcoin-magazine-infographic-1468082535) Bitcoin Magazine, 9 July 2016: https://bitcoinmagazine.com/technical/the-halving-then-now-a-bitcoin-magazine-infographic-1468082535
  17. <span id="source-17"></span>Aaron van Wirdum, ["How Bitcoin's Second Halving Came and Went, and Not Much Happened,"](https://bitcoinmagazine.com/technical/how-bitcoin-s-second-halving-came-and-went-and-not-much-happened-1468856719) Bitcoin Magazine, 18 July 2016: https://bitcoinmagazine.com/technical/how-bitcoin-s-second-halving-came-and-went-and-not-much-happened-1468856719
  18. <span id="source-18"></span>Fitz Tepper, ["The reward for mining Bitcoin was just cut in half,"](https://techcrunch.com/2016/07/09/the-reward-for-mining-bitcoin-was-just-cut-in-half/) TechCrunch, 9 July 2016 (17:15 UTC): https://techcrunch.com/2016/07/09/the-reward-for-mining-bitcoin-was-just-cut-in-half/
  19. <span id="source-19"></span>BBC News, ["Bitcoin rewards halve for virtual cash money miners,"](https://www.bbc.com/news/technology-36763524) 11 July 2016: https://www.bbc.com/news/technology-36763524
  20. <span id="source-20"></span>Neil Fincham, ["Dissecting Bitcoin Block 420,000,"](https://mineforeman.com/2016/07/10/dissecting-bitcoin-block-420000/) MineForeman.com, 10 July 2016: https://mineforeman.com/2016/07/10/dissecting-bitcoin-block-420000/
  21. <span id="source-21"></span>Satoshi Nakamoto, ["Bitcoin: A Peer-to-Peer Electronic Cash System,"](https://bitcoin.org/bitcoin.pdf) section 6 "Incentive": https://bitcoin.org/bitcoin.pdf
  22. <span id="source-22"></span>mempool.space, [block 630,000](https://mempool.space/block/000000000000000000024bead8df69990852c202db0e0097c1a12ea637d7e96d) (hash 000000000000000000024bead8df69990852c202db0e0097c1a12ea637d7e96d; timestamp 1589225023; AntPool; 3,134 txs): https://mempool.space/block/000000000000000000024bead8df69990852c202db0e0097c1a12ea637d7e96d
  23. <span id="source-23"></span>BIP 34, ["Block v2, Height in Coinbase,"](https://github.com/bitcoin/bips/blob/master/bip-0034.mediawiki) Status: Deployed (height as "the first item in the coinbase transaction's scriptSig … little-endian"): https://github.com/bitcoin/bips/blob/master/bip-0034.mediawiki
  24. <span id="source-24"></span>mempool.space, [block 840,000](https://mempool.space/block/0000000000000000000320283a032748cef8227873ff4872689bf23f1cda83a5) (hash 0000000000000000000320283a032748cef8227873ff4872689bf23f1cda83a5; timestamp 1713571767; ViaBTC; total fees 3,762,561,499 sats): https://mempool.space/block/0000000000000000000320283a032748cef8227873ff4872689bf23f1cda83a5
---

**The second Bitcoin halving happened at block 420,000, which mempool.space timestamps 1468082773: Saturday 9 July 2016 at 16:46:13 UTC (our conversion). F2Pool mined it. From that block on, the new-coin subsidy for each block fell from 25 BTC to 12.5 BTC.[^1] Nobody switched anything on. Bitcoin Core's `GetBlockSubsidy` function halves the subsidy every 210,000 blocks, and 420,000 is the second multiple of 210,000.[^4] The block's coinbase claimed exactly 12.5 BTC plus 0.57569681 BTC in fees. Its miner also wrote a line of text into it: "Chandler Guo loves YangYang Jin."[^1]**

Times in this post are UTC, as recorded in block headers. Day counts, percentages and supply totals are our own arithmetic from those headers and from Bitcoin Core's code, and we say so where they appear.

![Plain typographic illustration of a Bitcoin block](/images/metaimage.png)

## The 2016 halving at a glance

| Fact | Value | Source |
|---|---|---|
| Block height | 420,000 | mempool.space[^1] |
| Block hash | `000000000000000002cce816c0ab2c5c269cb081896b7dcb34b8422d6b74ffa1` | mempool.space[^1] (header hash rechecked by us) |
| Timestamp | 1468082773 = 9 Jul 2016, 16:46:13 UTC (our conversion) | mempool.space[^1] |
| Mined by | F2Pool (pool label); coinbase says "Mined by zzhhzz" | mempool.space, our decode[^1] |
| Transactions | 1,257 | mempool.space[^1] |
| Size | 999,838 bytes (the limit was 1,000,000) | mempool.space, Bitcoin Core 0.12.1[^1][^4] |
| Fees | 0.57569681 BTC | mempool.space[^1] |
| Coinbase output | 13.07569681 BTC = 12.5 subsidy + 0.57569681 fees, one output | mempool.space[^1] |
| Subsidy before / after | 25 BTC / 12.5 BTC | Bitcoin Core `GetBlockSubsidy`[^4] |
| Last 25 BTC block | 419,999, AntPool, 16:41:53 UTC, 1 transaction (coinbase only) | mempool.space[^2] |
| Days since first halving | 1,319 (block 210,000 to block 420,000; our arithmetic) | mempool.space[^7][^1] |
| Scheduled issuance before this block | 15,750,000 BTC, 75% of the ~21 million cap (our arithmetic) | Bitcoin Core code[^4] |

## Why block 420,000?

Bitcoin creates new coins in one place only: the first transaction of each block, called the coinbase. The rule for how much it may create sits in one short function. Here it is as it stood in Bitcoin Core v0.12.1, a release tagged in April 2016, three months before the halving:[^4]

```
CAmount GetBlockSubsidy(int nHeight, const Consensus::Params& consensusParams)
{
    int halvings = nHeight / consensusParams.nSubsidyHalvingInterval;
    // Force block reward to zero when right shift is undefined.
    if (halvings >= 64)
        return 0;

    CAmount nSubsidy = 50 * COIN;
    // Subsidy is cut in half every 210,000 blocks which will occur approximately every 4 years.
    nSubsidy >>= halvings;
    return nSubsidy;
}
```

On mainnet, `nSubsidyHalvingInterval` is set to 210000 in `chainparams.cpp`, and `COIN` is 100,000,000 satoshis.[^4] The function hasn't changed. Today it lives in `validation.cpp`, line for line the same, and the mainnet interval is still 210000.[^5]

So the arithmetic is simple (ours). For block 419,999, 419,999 ÷ 210,000 rounds down to 1. That gives one halving, 50 → 25 BTC. For block 420,000, the quotient is exactly 2, so 5,000,000,000 satoshis shifted right twice is 1,250,000,000 satoshis, or 12.5 BTC. The 2016 halving fell on a Saturday afternoon in UTC only because that's when block 420,000 happened to be found. The calendar date was never written anywhere in the code.

The protocol enforces this rule. Bitcoin Core 0.12.1 rejects a block whose coinbase "pays too much", with the error code `bad-cb-amount`.[^4] A miner may claim less than subsidy plus fees, but never more.

## The three blocks around the halving

The blocks on either side of 420,000 tell the story better than any single number. All data is from mempool.space, and the coinbase texts are our own decoding of the raw scriptSig bytes.[^1][^2][^3]

| Block | Pool (mempool.space label) | Time (UTC) | Txs | Coinbase paid | Coinbase text (our decode) |
|---|---|---|---|---|---|
| 419,999 | AntPool | 16:41:53 | 1 | 25 BTC (0 fees) | "Mined by AntPool bj13" plus binary data |
| 420,000 | F2Pool | 16:46:13 | 1,257 | 13.07569681 BTC | "七彩神仙鱼 Chandler Guo loves YangYang Jin.🐟Mined by zzhhzz" |
| 420,001 | BTCC | 16:46:27 | 40 | 12.51263172 BTC | "/BTCC/ Welcome to 12.5 BTC blocks! BTCC & Bitcoin Forever!" |

A few things stand out (the readings are ours):

- **The last 25 BTC block was empty.** Block 419,999 holds only its coinbase transaction: 210 bytes, zero fees, one 25 BTC output.[^2] The final block of the 25 BTC era carried no one's payments.
- **The first 12.5 BTC block was full.** Block 420,000 is 999,838 bytes.[^1] That's 162 bytes short of the 1,000,000-byte `MAX_BLOCK_SIZE` in Bitcoin Core 0.12.1 (our arithmetic).[^4] SegWit wasn't active yet; it came a year later, as our [SegWit activation post](https://moodcyi.com/blog/segwit-activation-2017) explains.
- **The gaps were short.** 420,000 arrived 4 minutes 20 seconds after 419,999. BTCC's 420,001 followed only 14 seconds later (our arithmetic from the timestamps).[^1][^2][^3] Header timestamps are set by miners and aren't exact clocks, so treat those intervals as approximate.
- **Each block's height is inside it.** The scriptSig starts with the bytes `a0 68 06`. Read little-endian, that's 420,000. BIP 34 requires the block's height as the first item in the coinbase scriptSig, "little-endian" after a length byte that "will be 0x03 on main net" for a long time.[^23] Block 419,999 starts with `9f 68 06` (our decode).[^1][^2]

![Three-block strip recreated as typography: block 419,999, AntPool, 16:41:53 UTC, 1 transaction, 25 BTC; block 420,000, F2Pool, 16:46:13 UTC, 1,257 transactions, 12.5 BTC + 0.57569681 BTC fees; block 420,001, BTCC, 16:46:27 UTC, 40 transactions, 'Welcome to 12.5 BTC blocks!'](/images/blog/bitcoin-halving-2016-three-blocks.svg)

## What does the coinbase message in block 420,000 say?

The bytes after the height push decode as UTF-8 to: `七彩神仙鱼`, then " Chandler Guo loves YangYang Jin.", then a fish emoji (U+1F41F 🐟), then "Mined by zzhhzz", followed by zero padding (our decode of the scriptSig mempool.space returns).[^1]

The first part is a pool signature. 七彩神仙鱼 means "Discus Fish". The Book of Bitcoin says F2Pool "publishes blocks using the coinbase signature 七彩神仙魚, the handle of one of their operators," hence the pool's alias Discus Fish.[^14] F2Pool's own history names its co-founder Shixing Mao, "popularly known as Discus Fish."[^13] One small mismatch: the Book of Bitcoin prints the traditional character 魚. The block actually contains the simplified 鱼 (U+9C7C, bytes `e9 b1 bc`), by our decode.[^14][^1]

"Mined by zzhhzz" names the pool worker who found the block. The same afternoon, a Reddit post in r/Bitcoin said: "Congratulations to F2Pool miner zzhhzz, who mined block 420000. He will receive 1 BTC from the pool as bonus," and gave its source as "Seen on https://www.f2pool.com/".[^10] We couldn't find an archived copy of F2Pool's homepage from that week, so the bonus rests on that Reddit post, not on F2Pool directly. (Four years earlier, Slush's pool also gave a bonus to the miner of block 210,000. That story is in our [first halving post](https://moodcyi.com/blog/first-bitcoin-halving-2012).)

The middle part, "Chandler Guo loves YangYang Jin.", got noticed right away. Within minutes, an r/Bitcoin post called it "The first 1/4 Block is a profession of love."[^11] Later that day, an r/btc post congratulated "Chandler & YangYang" on a block "carved with the message."[^12] That's as far as the record we could fetch goes. We found no news article about the line, and we won't guess at the story behind it or the people named. It's a personal message in a public block, and it will stay there as long as the chain does. Bitcoin's first coinbase message was very different: a newspaper headline, covered in our [Genesis block post](https://moodcyi.com/blog/genesis-block-message-chancellor-on-brink).

If you want to read it yourself, open block 420,000 on any explorer, click the first transaction (`5787c3d0…03a14bd4`) and look at the input's scriptSig. Our [explorer how-to](https://moodcyi.com/blog/find-genesis-block-pizza-transaction-explorer) walks through the same steps for the Genesis block. Be aware that some explorers strip the Chinese characters and the emoji and show only "Chandler Guo loves YangYang Jin. Mined by zzhhzz". The raw bytes contain all of it.[^1]

## What happened to the 13.07 BTC?

The coinbase pays its single output to `1KFHE7w8BhaENAswwryaoccDb6qcT6DbYY`.[^1] Coinbase coins can't be spent until 100 blocks have passed (`COINBASE_MATURITY = 100` in Bitcoin Core 0.12.1).[^4] mempool.space shows the output spent as input #9 of transaction `abcec0c2…f3b7c235` in block 420,212. That block is timestamped 10 July 2016, 01:34:54 UTC, about nine hours after the halving block (our conversion).[^9] Where it went after that is pool accounting, and we didn't trace it.

## How did 2016 compare with the first halving?

Our [first halving post](https://moodcyi.com/blog/first-bitcoin-halving-2012) covers block 210,000 (28 Nov 2012, 15:24:38 UTC). Putting the two blocks side by side shows how much changed in 210,000 blocks (mempool.space data, our arithmetic):[^7][^1]

| | Block 210,000 (2012) | Block 420,000 (2016) |
|---|---|---|
| Subsidy change | 50 → 25 BTC | 25 → 12.5 BTC |
| Transactions | 457 | 1,257 |
| Fees in the block | ~13.56 BTC (per our 2012 post) | 0.57569681 BTC |
| Difficulty | ~3.44 million | ~213.4 billion (about 62,000× higher) |
| Time since previous halving | ~1,425 days from Genesis | 1,319 days |

The interval is the surprising part. The code comment says 210,000 blocks "will occur approximately every 4 years."[^4] Across that era, blocks actually came about every 542.7 seconds, roughly 9 minutes 3 seconds instead of 10 (our arithmetic: 113,966,495 seconds ÷ 210,000). So the second halving arrived in 1,319 days, about 3.6 years. MineForeman's side-by-side published the next day gives the gap as "3 years, 7 months, 11 days, 1 hour, 21 min, 35 sec," which agrees.[^20] Bitcoin's [difficulty adjustment](https://moodcyi.com/blog/first-bitcoin-difficulty-adjustment-2009) tracks hashrate, but it reacts after the fact, every 2,016 blocks. While hashrate keeps rising, blocks keep arriving a bit early.

The fee row stands out too. Our 2012 post records people stuffing transactions with big fees to get into the historic block. Block 420,000 paid less than 0.6 BTC in total fees, about 4.4% of its coinbase (our arithmetic).[^1] We found no sign of a similar fee rush in 2016. Contrast the fourth halving: block 840,000 paid 37.62561499 BTC in fees on the day Runes launched (mempool.space; see our [Runes post](https://moodcyi.com/blog/runes-launch-halving-2024)).[^24]

![Comparison card: first halving, block 210,000, 28 Nov 2012, 457 transactions, about 13.56 BTC fees; second halving, block 420,000, 9 Jul 2016, 1,257 transactions, 0.58 BTC fees; 1,319 days apart](/images/blog/bitcoin-halving-2016-2012-vs-2016.svg)

## What did people expect, and what happened?

Bitcoin Magazine's Aaron van Wirdum wrote three days before the halving that "three-quarters of all bitcoins have been mined" and that the subsidy would "decrease from 25 bitcoins per block to 12.5."[^15] The miners he interviewed were mostly calm. Genesis Mining's Marco Krohn predicted "any drop in hash rate will be relatively small, like 10 to 25 percent". Slush Pool's Marek Palatinus said "the halving will not be a problem." The same piece noted that Coinbase CEO Brian Armstrong and "some Bitcoin Core developers" worried about a hashrate "death spiral."[^15] On the day itself, van Wirdum wrote that "the sensational '25 bitcoin'-era is coming to an end."[^16]

Nine days later, his follow-up was titled "How Bitcoin's Second Halving Came and Went, and Not Much Happened." He wrote that "hash rate hardly dropped at all," with estimates suggesting it "decreased only by about one percent – or less."[^17] He also noted that one company, KnCMiner, had "declared bankruptcy last May in anticipation of the halving."[^17] The BBC, citing Reuters, reported the same about KnCMiner.[^19]

We checked the chain to see what happened after that article (our arithmetic from mempool.space headers):[^8]

- The halving fell inside the retarget period running from block 419,328 (4 Jul 2016) to 421,343 (18 Jul 2016). That period's 2,015 block intervals took 13.99 days, averaging 600.0 seconds a block. At 421,344, difficulty rose by 0.04%.
- The first period entirely after the halving, 421,344 to 423,359, took 14.80 days, an average of 634.8 seconds a block. At block 423,360 (2 Aug 2016), difficulty fell 5.43%.

So the "about one percent" estimate was fair for the first week. But the first full post-halving period ran about 6% slow, and the next adjustment cut difficulty by about 5.4%. Block discovery is random, so this doesn't prove miners switched off because of the halving. It does mean the chain shows a modest dip in the weeks that followed, smaller than Krohn's 10–25% guess but bigger than one percent. As far as we could find, nobody reported anything like the "death spiral."[^17]

On price, we only repeat what was reported at the time. Bitcoin Magazine put the exchange rate at "about $650 at the time of halving."[^17] The BBC said "about £500 ($645)."[^19] TechCrunch calculated miner revenue "assuming a price of $650."[^18] None of this is a forecast, and we draw no conclusion from it.

## Where did the 2016 halving leave Bitcoin's supply?

From the code, the scheduled issuance up to block 419,999 is 210,000 × 50 + 210,000 × 25 = 15,750,000 BTC. That's 75% of the cap, matching Bitcoin Magazine's "three-quarters" (our arithmetic).[^4][^15] The 12.5 BTC era (blocks 420,000–629,999) added at most another 2,625,000 BTC. At the target of 144 blocks a day, daily issuance went from 3,600 to 1,800 BTC (our arithmetic; real days varied with block times). These are scheduled maximums. Miners may claim less, and the Genesis output can't be spent (BIP 42 notes "the genesis coinbase output, which is not actually spendable").[^6] We didn't audit the actual supply.

Adding the shifts all the way down gives a hard ceiling of 20,999,999.9769 BTC, not a round 21 million (our arithmetic from `GetBlockSubsidy`).[^4] The whitepaper anticipated exactly this path: "Once a predetermined number of coins have entered circulation, the incentive can transition entirely to transaction fees and be completely inflation free."[^21] Our [whitepaper explainer](https://moodcyi.com/blog/bitcoin-whitepaper-explained) covers that section.

## Discrepancies and corrections

1. **"Every four years."** The BBC wrote that the halving "is scheduled to take place every four years."[^19] Bitcoin Core's own comment says "approximately every 4 years."[^4] The schedule is set in blocks, not years. The first era took about 1,425 days and the second 1,319 (our arithmetic).[^7][^1]
2. **"Zero after 64 halving events."** TechCrunch wrote that the reward "is reduced to zero after 64 halving events." The same article also says "we have 30 more halvings ahead of us."[^18] Neither is right as stated. In the code, `halvings >= 64` is only a guard against undefined behaviour in C++ right shifts. It was added in 2014 by PR #3842 and written up, tongue in cheek, as BIP 42.[^6][^4] In practice, 5,000,000,000 satoshis shifted right 32 times is 1 satoshi, and shifted 33 times is 0. So the subsidy reaches zero at the 33rd halving, height 6,930,000. After the 2016 halving, 31 more cuts were left, not 30 (our arithmetic).
3. **"Bitcoins in existence."** MineForeman's table lists 15,750,012.5 "Bitcoins in Existence" after block 420,000.[^20] That's the scheduled issuance including block 420,000's subsidy, not an audited supply (see above).
4. **Coinbase text.** Some explorers show only "Chandler Guo loves YangYang Jin. Mined by zzhhzz". The raw bytes also hold 七彩神仙鱼 and 🐟 (our decode).[^1] The Book of Bitcoin spells the signature with 魚; the block uses 鱼.[^14]
5. **F2Pool's start date.** F2Pool's history says it "launched to the public in April 2013." The Book of Bitcoin says "since May of 2013."[^13][^14] That doesn't matter for this post, but we note it.
6. **The 1 BTC bonus.** It comes only from a same-day Reddit post quoting F2Pool's homepage. We couldn't confirm it from F2Pool.[^10]

## Timeline

- **3 Jan 2009:** Genesis block, 50 BTC subsidy (see our [Genesis post](https://moodcyi.com/blog/genesis-block-message-chancellor-on-brink)).
- **28 Nov 2012, 15:24:38 UTC:** First halving, block 210,000, 50 → 25 BTC.[^7]
- **1 Apr 2014:** BIP 42 assigned. It formalises the 64-halving guard from PR #3842 (merged 3 Apr 2014).[^6]
- **6 Jul 2016:** Bitcoin Magazine's miner survey ahead of the halving.[^15]
- **4 Jul 2016, 23:16:01 UTC:** Retarget period containing the halving begins at block 419,328.[^8]
- **9 Jul 2016, 16:41:53 UTC:** Block 419,999, AntPool, the last 25 BTC block, coinbase only.[^2]
- **9 Jul 2016, 16:46:13 UTC:** Block 420,000, F2Pool, the first 12.5 BTC block.[^1]
- **9 Jul 2016, 16:46:27 UTC:** Block 420,001, BTCC: "Welcome to 12.5 BTC blocks!"[^3]
- **10 Jul 2016, 01:34:54 UTC:** Block 420,000's coinbase output is spent in block 420,212.[^9]
- **18 Jul 2016:** Bitcoin Magazine: "not much happened."[^17]
- **2 Aug 2016:** Difficulty falls 5.43% at block 423,360 (our arithmetic).[^8]
- **11 May 2020:** Third halving, block 630,000 (mempool.space labels it AntPool), 12.5 → 6.25 BTC.[^22]

## The 2016 halving and the Mood tees

At Mood we put Bitcoin's primary sources on cotton. The [Whitepaper tee](https://moodcyi.com/products/whitepaper-t-shirt) carries the document that promised coins would enter circulation at a "predetermined" pace, and block 420,000 was that promise being kept for the second time. The [Genesis tee](https://moodcyi.com/products/genesis-t-shirt) carries the block where the 50 BTC era began. The [Pizza tee](https://moodcyi.com/products/pizza-t-shirt) marks 2010, when 10,000 BTC was a lunch order and the subsidy was still 50. All three are in the [Bitcoin T-shirts collection](https://moodcyi.com/bitcoin-t-shirts). Halving days are in our [Bitcoin anniversaries calendar](https://moodcyi.com/blog/bitcoin-anniversaries-calendar).
