---
title: "The Biggest Bitcoin Fee? Block 409,008's 291 BTC Mistake (2016)"
meta_title: "Biggest Bitcoin Fee: 291 BTC in Block 409,008 (2016) | MOOD"
description: "On 26 Apr 2016 one transaction paid a 291.24 BTC fee in block 409,008, mined by BitClub. What the chain shows, who got it, and where half of it went."
date: "2026-12-16"
author: "Vlad"
image: "/images/metaimage.png"
draft: false
categories:
  - "History"
tags:
  - "Bitcoin"
  - "History"
  - "biggest bitcoin fee"
  - "largest bitcoin transaction fee"
  - "highest bitcoin fee in btc"
  - "block 409008"
  - "291 btc fee"
  - "bitclub 291 btc"
  - "bitcoin fee mistake"
  - "bitcoin foundation bitclub donation"
  - "cc455ae816e6cdaf"
faq_section_title: "Biggest Bitcoin fee: quick facts"
faqs:
  - title: "What is the biggest Bitcoin transaction fee ever paid?"
    content: "In BTC, the largest known is 291.2409 BTC, paid by transaction `cc455ae8…631c570d` in block 409,008 on 26 April 2016. Cointelegraph calls it the largest \"in Bitcoin terms.\" We haven't verified that against every transaction.[^2][^14]"
  - title: "Who received the 291 BTC fee?"
    content: "The miner of block 409,008, which mempool.space labels BitClub. Its coinbase text reads \"/BitClub Network/SEGWIT/\", and the coinbase paid 316.53275103 BTC to one address.[^1]"
  - title: "Why was the fee so high?"
    content: "Nobody has publicly explained it. Commentators called it an error. BitcoinBlog.de read it as swapped amount and fee fields, and a BitClub staffer guessed at a malfunctioning payment script or mixer. Both are guesses.[^7][^8]"
  - title: "Did BitClub refund the fee?"
    content: "No refund was reported. BitClub offered one to anyone who could prove ownership, but nobody did. It then gave 146 BTC to the Bitcoin Foundation, and the use of the other ~145 BTC was never reported.[^7][^10][^11]"
  - title: "How much was 291 BTC worth then?"
    content: "Bitcoinist put it at about $136,000 on 27 April 2016.[^7] We don't convert it to today's prices."
  - title: "How much of the transaction was fee?"
    content: "Everything except 0.0001 BTC: 291.2409 of 291.241 BTC, or 99.99997% (our arithmetic).[^2]"
  - title: "Is block 409,008 the block with the most fees?"
    content: "It paid 291.53275103 BTC in fees, far more than the 37.63 BTC of the 2024 halving block. BitcoinBlog.de called it the most lucrative block to date in 2016. We haven't ranked every block.[^1][^20][^8]"
  - title: "Can a miner return a mistaken fee?"
    content: "Only voluntarily, by sending coins back in a new transaction. The chain can't reverse it. GHash.IO did that in 2014 for a 2.8 BTC mistake, according to the sender.[^18]"
  - title: "Was the 2024 halving block's fee a record?"
    content: "Only in dollars. In BTC, block 840,000's 37.63 BTC is far below block 409,008's 291.53 BTC (see our [Runes post](https://moodcyi.com/blog/runes-launch-halving-2024)).[^20][^1]"
after_faq: |
  ## Sources

  1. <span id="source-1"></span>mempool.space, [block 409,008](https://mempool.space/block/0000000000000000042450ad2be4f2b6439ed39f70716a7575440d462cf165d9) (hash 0000000000000000042450ad2be4f2b6439ed39f70716a7575440d462cf165d9; timestamp 1461680122; pool BitClub; 1,962 txs; 998,129 bytes; total fees 29,153,275,103 sats; reward 31,653,275,103 sats; median fee 10,000 sats; median fee rate 25 sat/vB; coinbase raw 03b03d06…2f426974436c7562204e6574776f726b2f5345475749542f), API /api/block, /api/v1/block, /api/block/…/txids and all /txs pages; we sorted all 1,962 fees and rechecked the header hash ourselves: https://mempool.space/block/0000000000000000042450ad2be4f2b6439ed39f70716a7575440d462cf165d9
  2. <span id="source-2"></span>mempool.space, [transaction cc455ae816e6cdafdb58d54e35d4f46d860047458eacf1c7405dc634631c570d](https://mempool.space/tx/cc455ae816e6cdafdb58d54e35d4f46d860047458eacf1c7405dc634631c570d) (13 inputs, 29,124,100,000 sats; 1 output, 10,000 sats; fee 29,124,090,000 sats; 1,963 bytes; output unspent), API /api/tx, /hex, /outspends: https://mempool.space/tx/cc455ae816e6cdafdb58d54e35d4f46d860047458eacf1c7405dc634631c570d
  3. <span id="source-3"></span>mempool.space, [address 1QgTYzMYqStzZBQx8gguYaJQMjFRbagbh](https://mempool.space/address/1QgTYzMYqStzZBQx8gguYaJQMjFRbagbh) (15 txs; 14 funded outputs totalling 29,124,125,193 sats; 13 spent), API /api/address and /txs/chain: https://mempool.space/address/1QgTYzMYqStzZBQx8gguYaJQMjFRbagbh
  4. <span id="source-4"></span>mempool.space, [address 1DsB8CHc7fa87GUm6qs6YGoCRgQpBo2TJZ](https://mempool.space/address/1DsB8CHc7fa87GUm6qs6YGoCRgQpBo2TJZ) (3 funded outputs totalling 115,000 sats, none spent): https://mempool.space/address/1DsB8CHc7fa87GUm6qs6YGoCRgQpBo2TJZ
  5. <span id="source-5"></span>mempool.space, [block 409,008 coinbase transaction d717489881978796c5aae8552965b20e2f12346102d0635ad5a10bc4829082d4](https://mempool.space/tx/d717489881978796c5aae8552965b20e2f12346102d0635ad5a10bc4829082d4) (one output, 31,653,275,103 sats to 155fzsEBHy9Ri2bMQ8uuuR3tv1YzcDywd4) and its spend 58c46a7a6d093d2b8eb2e971e421dd4f77701dd072db34f5d7467c3b95dfdeaf (block 420,335, timestamp 1468273641, 50 inputs): https://mempool.space/tx/d717489881978796c5aae8552965b20e2f12346102d0635ad5a10bc4829082d4
  6. <span id="source-6"></span>BitcoinTalk, ["Unluckiest transaction ever? 291 BTC miners fee, mined by BitClub,"](https://bitcointalk.org/index.php?topic=1451969.0) topic 1451969, opened by alani123 on 26 Apr 2016, 08:21:08 PM (forum time, UTC for guests), with replies by DannyHamilton, cjmoles and others: https://bitcointalk.org/index.php?topic=1451969.0
  7. <span id="source-7"></span>Jamie Redman, ["BitClub Network Mines a Colossal Fee,"](https://bitcoinist.com/bitclub-network-mines-colossal-fee/) Bitcoinist, last updated 27 Apr 2016, 9:18 am: https://bitcoinist.com/bitclub-network-mines-colossal-fee/
  8. <span id="source-8"></span>Christoph Bergmann, ["Mining-Pool will 291 Bitcoin spenden, die 'zwielichte Quelle' versehentlich als Gebühr bezahlt hat,"](https://bitcoinblog.de/2016/04/27/mining-pool-will-291-bitcoin-spenden-die-zwielichte-quelle-versehentlich-als-gebuehr-bezahlt-hat/) BitcoinBlog.de, 27 Apr 2016 (German; quotations are our translation): https://bitcoinblog.de/2016/04/27/mining-pool-will-291-bitcoin-spenden-die-zwielichte-quelle-versehentlich-als-gebuehr-bezahlt-hat/
  9. <span id="source-9"></span>["Пул Bitclub вернет пользователю ошибочную комиссию в 291 BTC"](https://bits.media/pul-bitclub-vernet-polzovatelyu-oshibochnuyu-komissiyu-v-291-btc/) (Bitclub pool will return the mistaken 291 BTC fee to the user), Bits.media, page dated 28 Apr 2016 (Russian; our translation): https://bits.media/pul-bitclub-vernet-polzovatelyu-oshibochnuyu-komissiyu-v-291-btc/
  10. <span id="source-10"></span>Axel Kannenberg, ["291 Bitcoin Transaktionsgebühr: Mining-Pool spendet Hälfte des Geldes,"](https://www.heise.de/meldung/291-Bitcoin-Transaktionsgebuehr-Mining-Pool-spendet-Haefte-des-Geldes-3208545.html) heise online, 13 May 2016 (German; quotations are our translation): https://www.heise.de/meldung/291-Bitcoin-Transaktionsgebuehr-Mining-Pool-spendet-Haefte-des-Geldes-3208545.html
  11. <span id="source-11"></span>Sujha Sundararanjan, ["Mystery Mining Pool BitClub Gives $65,000 To Bitcoin Foundation,"](https://econotimes.com/Mystery-Mining-Pool-BitClub-Gives-$65000-To-Bitcoin-Foundation-207860) EconoTimes, 13 May 2016, 5:27 AM UTC (relays CoinDesk's 12 May 2016 report and BitClub's email): https://econotimes.com/Mystery-Mining-Pool-BitClub-Gives-$65000-To-Bitcoin-Foundation-207860
  12. <span id="source-12"></span>Jamie Redman, ["Bitcoin Foundation Has a Few Months Left, Recent Gift Not Enough,"](https://news.bitcoin.com/bitcoin-foundation-gift-still-not-enough/) Bitcoin.com News, 7 Jun 2016: https://news.bitcoin.com/bitcoin-foundation-gift-still-not-enough/
  13. <span id="source-13"></span>Reddit r/Bitcoin, ["Hey @BitClub_Network. Will you do the right thing? The entire community is watching. Your chance to demonstrate your principles -@aantonop"](https://www.reddit.com/r/Bitcoin/comments/4gkira/hey_bitclub_network_will_you_do_the_right_thing/) (link post, April 2016): https://www.reddit.com/r/Bitcoin/comments/4gkira/hey_bitclub_network_will_you_do_the_right_thing/
  14. <span id="source-14"></span>Cointelegraph, ["Bitcoin user pays $3.1M transaction fee for 139 BTC transfer,"](https://www.tradingview.com/news/cointelegraph:5cddfa176094b:0-bitcoin-user-pays-3-1m-transaction-fee-for-139-btc-transfer/) 23 Nov 2023, as syndicated on TradingView News: https://www.tradingview.com/news/cointelegraph:5cddfa176094b:0-bitcoin-user-pays-3-1m-transaction-fee-for-139-btc-transfer/
  15. <span id="source-15"></span>Andrew Throuvalas, ["Bitcoiner Overpays $3.1 Million In Largest Ever Transaction Fee,"](https://cryptopotato.com/bitcoiner-over-pays-3-1-million-in-largest-ever-transaction-fee/) CryptoPotato, 23 Nov 2023: https://cryptopotato.com/bitcoiner-over-pays-3-1-million-in-largest-ever-transaction-fee/
  16. <span id="source-16"></span>Mat Di Salvo, ["Bitcoin Sender Overpays Record-Breaking $3 Million Transaction Fee,"](https://decrypt.co/207263/bitcoin-sender-overpays-record-breaking-3-million-transaction-fee) Decrypt, 23 Nov 2023: https://decrypt.co/207263/bitcoin-sender-overpays-record-breaking-3-million-transaction-fee
  17. <span id="source-17"></span>mempool.space, [block 818,087](https://mempool.space/block/0000000000000000000022d1fbfb5ea34357dc2c341b160abdf2e8c5a774f847) (hash 0000000000000000000022d1fbfb5ea34357dc2c341b160abdf2e8c5a774f847; AntPool; 23 Nov 2023, 09:59:58 UTC; total fees 85.21634113 BTC; largest fee 8,365,497,568 sats): https://mempool.space/block/0000000000000000000022d1fbfb5ea34357dc2c341b160abdf2e8c5a774f847
  18. <span id="source-18"></span>BitcoinTalk, ["2.8 btc transaction fee paid, help please. Final update: REFUNDED by GHash.IO!"](https://bitcointalk.org/index.php?topic=602152.0), topic 602152, 9 May 2014: https://bitcointalk.org/index.php?topic=602152.0; transaction 80477c3a1129cb81bc783d483999b0fa307c3f3398ce5b783475eac36b3bb0e0 (fee 280,000,000 sats, block 299,885) on mempool.space: https://mempool.space/tx/80477c3a1129cb81bc783d483999b0fa307c3f3398ce5b783475eac36b3bb0e0
  19. <span id="source-19"></span>Bitcoin Core v0.12.1 source: [src/wallet/wallet.h](https://github.com/bitcoin/bitcoin/blob/v0.12.1/src/wallet/wallet.h) (`DEFAULT_TRANSACTION_MAXFEE = 0.1 * COIN`) and [src/init.cpp](https://github.com/bitcoin/bitcoin/blob/v0.12.1/src/init.cpp) (`-maxtxfee` help text): https://github.com/bitcoin/bitcoin/blob/v0.12.1/src/wallet/wallet.h and https://github.com/bitcoin/bitcoin/blob/v0.12.1/src/init.cpp
  20. <span id="source-20"></span>mempool.space, [block 840,000](https://mempool.space/block/0000000000000000000320283a032748cef8227873ff4872689bf23f1cda83a5) (hash 0000000000000000000320283a032748cef8227873ff4872689bf23f1cda83a5; ViaBTC; 20 Apr 2024, 00:09:27 UTC; total fees 3,762,561,499 sats; largest fee 799,987,800 sats): https://mempool.space/block/0000000000000000000320283a032748cef8227873ff4872689bf23f1cda83a5
  21. <span id="source-21"></span>US Attorney's Office, District of New Jersey, ["Bitclub,"](https://www.justice.gov/usao-nj/bitclub) case page for United States v. Matthew Brent Goettsche et al., 19-CR-877: https://www.justice.gov/usao-nj/bitclub
  22. <span id="source-22"></span>RT Watson, ["DOJ to drop charges against man accused in $722 million BitClub crypto Ponzi scheme: Bloomberg,"](https://www.theblock.co/post/407931/doj-drop-charges-against-man-accused-722-million-bitclub-crypto-ponzi-scheme-bloomberg) The Block, 10 Jul 2026: https://www.theblock.co/post/407931/doj-drop-charges-against-man-accused-722-million-bitclub-crypto-ponzi-scheme-bloomberg
  23. <span id="source-23"></span>Bitcoin Core v0.12.1 source, [src/consensus/consensus.h](https://github.com/bitcoin/bitcoin/blob/v0.12.1/src/consensus/consensus.h) (`MAX_BLOCK_SIZE = 1000000`): https://github.com/bitcoin/bitcoin/blob/v0.12.1/src/consensus/consensus.h
  24. <span id="source-24"></span>mempool.space, [block 420,000](https://mempool.space/block/000000000000000002cce816c0ab2c5c269cb081896b7dcb34b8422d6b74ffa1) (hash 000000000000000002cce816c0ab2c5c269cb081896b7dcb34b8422d6b74ffa1; F2Pool; timestamp 2016-07-09 16:46:13 UTC; reward 13.07569681 BTC = 12.5 + fees): https://mempool.space/block/000000000000000002cce816c0ab2c5c269cb081896b7dcb34b8422d6b74ffa1
  25. <span id="source-25"></span>Satoshi Nakamoto, ["Bitcoin: A Peer-to-Peer Electronic Cash System,"](https://bitcoin.org/bitcoin.pdf) section 6 "Incentive": https://bitcoin.org/bitcoin.pdf
---

**On 26 April 2016 one Bitcoin transaction paid a fee of 291.2409 BTC (29,124,090,000 satoshis). It's transaction `cc455ae8…631c570d` in block 409,008, which mempool.space timestamps 1461680122: 14:15:22 UTC (our conversion). mempool.space labels the block BitClub. The transaction spent 291.241 BTC and sent just 0.0001 BTC on, so the miner kept everything else.[^1][^2] Nobody has ever publicly explained why. The sender never came forward in the reports we found. BitClub offered to return the coins to anyone who could prove they owned them. When no one did, it gave 146 BTC to the Bitcoin Foundation in May 2016, and what happened to the other ~145 BTC was never reported.[^7][^10][^11] Cointelegraph has called it the largest Bitcoin fee "in Bitcoin terms." We haven't scanned the whole chain to confirm that, so read it as the largest single fee we know of, measured in BTC.[^14]**

Times in this post are UTC, as recorded in block headers. Percentages, ratios, day counts and the coinbase decode are our own arithmetic from mempool.space data, and we say so where they appear. Dollar figures are only the ones reporters gave at the time.

![Plain typographic illustration of a Bitcoin block](/images/metaimage.png)

## Block 409,008's fee at a glance

| Fact | Value | Source |
|---|---|---|
| Transaction | `cc455ae816e6cdafdb58d54e35d4f46d860047458eacf1c7405dc634631c570d` | mempool.space[^2] |
| Block | 409,008, hash `0000000000000000042450ad2be4f2b6439ed39f70716a7575440d462cf165d9` | mempool.space[^1] (header hash rechecked by us) |
| Time | 1461680122 = Tue 26 Apr 2016, 14:15:22 UTC (our conversion) | mempool.space[^1] |
| Mined by | BitClub (pool label); coinbase text ends "/BitClub Network/SEGWIT/" | mempool.space, our decode[^1] |
| Inputs | 13, all from `1QgTYzMYqStzZBQx8gguYaJQMjFRbagbh`, total 291.241 BTC | mempool.space[^2][^3] |
| Outputs | 1: 0.0001 BTC (10,000 sats) to `1DsB8CHc7fa87GUm6qs6YGoCRgQpBo2TJZ`, still unspent | mempool.space[^2][^4] |
| Fee | 291.2409 BTC (29,124,090,000 sats) | mempool.space[^2] |
| Size / fee rate | 1,963 bytes; ~14.84 million sat/byte (our arithmetic) | mempool.space[^2] |
| Block fees, all 1,962 txs | 291.53275103 BTC | mempool.space[^1] |
| Block reward | 316.53275103 BTC = 25 BTC subsidy + fees | mempool.space[^1][^5] |
| Dollar value at the time | "136,000 dollar" (Bitcoinist, 27 Apr 2016) | Bitcoinist[^7] |
| What happened next | BitClub offered a refund on proof of ownership; 146 BTC went to the Bitcoin Foundation (reported 12–13 May 2016) | Bitcoinist, heise, EconoTimes[^7][^10][^11] |

## What does the transaction actually show?

Here is the whole transaction, from mempool.space's API.[^2]

- **13 inputs, one address.** Every input came from `1QgTYzMYqStzZBQx8gguYaJQMjFRbagbh`. They range from 4.999 BTC to 29.657 BTC and add up to exactly 291.241 BTC (29,124,100,000 satoshis).
- **One output.** It sends 10,000 satoshis (0.0001 BTC) to `1DsB8CHc7fa87GUm6qs6YGoCRgQpBo2TJZ`. There's no change output.
- **The fee is whatever is left.** Bitcoin has no "fee" field. A transaction's fee is just inputs minus outputs, and the miner who includes it may claim that difference. Here it was 29,124,100,000 − 10,000 = 29,124,090,000 satoshis. That's 99.99997% of what went in (our arithmetic).

![Transaction diagram recreated as typography: 13 inputs from one address totalling 291.241 BTC on the left, one output of 0.0001 BTC on the right, and 291.2409 BTC labelled 'fee to the miner' falling out of the middle](/images/blog/biggest-bitcoin-fee-block-409008-2016-tx.svg)

The address history adds two observations (ours, from mempool.space):[^3][^4]

- **The money arrived the same day, in 13 deposits.** The first two landed in block 408,964 at 07:00:46 UTC and the last in block 409,004 at 13:44:46 UTC. Most were round amounts: 29, 28, 19 BTC. The sweep was mined 30 minutes 36 seconds after the last deposit (our arithmetic). Each deposit transaction had two outputs.
- **Neither address did much afterwards.** The sending address got one more tiny deposit, 0.00025193 BTC, on 29 April (block 409,474), and has never spent it. The receiving address got 0.001 BTC later on 26 April and 0.00005 BTC on 8 May, and has never spent anything. All 14 outputs funded to the sending address total 291.24125193 BTC, so no coins ever came back to that address. A refund could have gone to any other address, though, so this proves nothing about refunds either way.

We don't know who controlled either address, and we won't guess.

### How big was it next to everything else in the block?

Huge. The other 1,960 non-coinbase transactions in block 409,008 paid 0.29185103 BTC in fees between them. This one transaction was 99.90% of the block's fee income and 92.0% of its total reward. It paid 11.65 times the 25 BTC subsidy (all our arithmetic).[^1] mempool.space puts the block's median fee rate at 25 sat/vB. At 1,963 bytes, this transaction paid about 14,836,521 sat/byte, roughly 593,000 times that median (our arithmetic).[^1][^2]

| | Block 409,008 | Source |
|---|---|---|
| Transactions | 1,962 (incl. coinbase) | mempool.space[^1] |
| Size | 998,129 bytes | mempool.space[^1] |
| Total fees | 291.53275103 BTC | mempool.space[^1] |
| Biggest fee | 291.2409 BTC (`cc455ae8…`) | mempool.space[^1][^2] |
| Second-biggest fee | 0.00547071 BTC | mempool.space (our sort of all 1,962 txs)[^1] |
| Median fee per tx | 10,000 sats | mempool.space[^1] |
| Median fee rate | 25 sat/vB | mempool.space[^1] |

The block was nearly full: 998,129 bytes against the 1,000,000-byte limit of the time. That cap was `MAX_BLOCK_SIZE = 1000000` in Bitcoin Core v0.12.1, more than a year before SegWit replaced it with block weight (our [SegWit activation post](https://moodcyi.com/blog/segwit-activation-2017) covers that).[^1][^23] The subsidy was 25 BTC, the level set by the [first halving in 2012](https://moodcyi.com/blog/first-bitcoin-halving-2012). It dropped to 12.5 BTC at block 420,000 on 9 July 2016, 74 days later (our arithmetic).[^1][^5][^24]

### What the coinbase says

Block 409,008's coinbase transaction (`d7174898…829082d4`) pays all 316.53275103 BTC to one address, `155fzsEBHy9Ri2bMQ8uuuR3tv1YzcDywd4`. Its scriptSig opens with `03 b0 3d 06`: a 3-byte push of `0x063db0` read little-endian, which is 409,008 (BIP 34's height rule). Later it contains the ASCII text "ckpool" and "/BitClub Network/SEGWIT/" (our decode of mempool.space's raw coinbase).[^1][^5] We don't read anything into the "SEGWIT" tag beyond the text itself.

## Why did someone pay a 291 BTC fee?

**We don't know, and as far as we can find, nobody has ever said.** No one has publicly identified as the sender in any source we could load. Here is everything the record offers, with its weight.

1. **Almost everyone called it an error.** (CoinDesk's original report returned an HTTP 429 when we tried to load it, so we don't quote it directly.) Bitcoinist wrote that "most community members agree the transaction fee was a significant error on the user's end."[^7] The BitcoinTalk thread that started at 20:21 UTC the same day was titled "Unluckiest transaction ever? 291 BTC miners fee, mined by BitClub." It opens with the txid and "Best of luck to that person!"[^6] (The forum shows guests UTC times. We checked its clock against ours.)
2. **One reading: amount and fee swapped.** BitcoinBlog.de's Christoph Bergmann put it this way (our translation): an unknown sender "didn't send 291 Bitcoin with a fee of 0.0001 Bitcoin, but, you can imagine."[^8] That's his interpretation. The output really is exactly 0.0001 BTC, though. A documented case like this happened in 2014: a BitcoinTalk user said he had filled in "the fields of bitcoins amount and transaction fee inverted" in his blockchain.info wallet and paid 2.8 BTC.[^18]
3. **BitClub's own guess: a script or mixer.** BitcoinBlog.de quotes "DavidRindfleisch from the BitClub support team" on Reddit. He said the transaction looked at first glance as if it came "from a mixing service or some kind of automated payment script that malfunctioned" (our translation of BitcoinBlog.de's German).[^8] We couldn't load the original Reddit comment, so this is second-hand.[^13]
4. **Some suspected something odd.** One forum reply wondered whether it was "an 'Ouch!' or a 'Nice manipulation!'", noting a similar fee about a month earlier.[^6] Nobody offered evidence, and neither do we.

What the chain can say: the coins were gathered into one address over about seven hours and then swept out in a single transaction with no change output.[^3][^2] That fits a script or an exchange-style sweep. It also fits a person pasting the wrong number. The chain can't tell those apart.

One more piece of context: the software didn't stop it. Bitcoin Core's wallet at the time (v0.12.1) had a `-maxtxfee` setting, "Maximum total fees … to use in a single wallet transaction," with a default of 0.1 BTC.[^19] So whatever built this transaction wasn't applying that kind of limit. Either it wasn't Bitcoin Core's wallet with default settings, or the limit was changed. We don't know which. Nodes and miners also don't check whether a fee is sensible. A valid transaction is a valid transaction.

## Did BitClub give the money back?

**No refund was ever reported, because no claimant was ever reported.** Here is the sequence, in the sources' own words.

**The offer (26–28 April 2016).** BitClub said it would return the fee to whoever could prove the transaction was theirs. As relayed by EconoTimes from BitClub's email: "We are currently waiting for someone to reach out to us and claim their mistake so that we can verify them and send their bitcoin back, but so far as of this posting nobody has been able to verify it."[^11] Bitcoinist printed a slightly different version that ends: "If we cannot verify the details then we are giving it all back to the Bitcoin community!" It said the sender had one week, after which BitClub would donate the fee "to either a well-known Bitcoin charity, core development, or the Bitcoin Foundation."[^7] Bits.media reported that BitClub had approached the Bitcoin Foundation with that offer.[^9]

The pressure was public. A Reddit link post on r/Bitcoin carried a tweet signed "@aantonop": "Hey @BitClub_Network. Will you do the right thing? The entire community is watching. Your chance to demonstrate your principles."[^13] Bitcoinist also noted the opposite view: R3's Tim Swanson said BitClub shouldn't feel obligated to return anything.[^7] BitClub itself framed the offer as reputational. BitcoinBlog.de quotes Rindfleisch (our translation): it "gives us the opportunity to prove that we're one of the good guys, despite the stigma of being an MLM."[^8]

**The donation (12–13 May 2016).** heise online reported on 13 May that BitClub's appeal had "apparently gone unanswered." It said 146 bitcoin had gone as a donation to the Bitcoin Foundation, "as a spokesperson for the association confirmed to the trade service Coindesk," and that BitClub gave no information about the remaining 145 bitcoin (our translation).[^10] EconoTimes, relaying the same CoinDesk report, said the Foundation received 146 BTC ($65,000). It quoted the Foundation's executive director Bruce Fenton: "The Bitcoin Foundation funding will be used for existing projects as well as new initiatives…"[^11] Bitcoin.com News later called it "a $55-65 thousand dollar donation Brock Pierce secured from the BitClub mining organization."[^12]

**The rest.** We found no source saying where the other ~145 BTC went. 291.24 − 146 = 145.24 BTC is our arithmetic.

**One on-chain footnote (ours).** Block 409,008's coinbase output, the 316.53 BTC that included the fee, stayed unspent until block 420,335 on 11 July 2016, 21:47:21 UTC. That's 76 days after it was mined and two months after the donation (our arithmetic). It was then swept together with 49 other inputs.[^5] So the 146 BTC the Foundation received on 12 May can't have been those exact coins. Bitcoin is fungible, and the pool could pay from any wallet, so this says nothing about whether the donation was "from" the fee in an accounting sense. It just means you can't follow the fee to the Foundation on the chain.

### Who was BitClub?

In 2016, press coverage described BitClub Network as a mining pool run through multi-level marketing. Bitcoinist wrote that it "has been referred to as a Ponzi scheme," and BitClub's own statement acknowledged "the stigma of being an MLM."[^7][^8] In December 2019 a federal grand jury in New Jersey indicted people behind it (the indictment is dated 5 December 2019). The US Attorney's Office case page describes BitClub Network, from April 2014 through December 2019, as "a fraudulent scheme that solicited money from investors in exchange for shares of purported cryptocurrency mining pools," and it lists guilty-plea hearings.[^21] In July 2026, The Block, citing Bloomberg, reported that the Justice Department planned to drop the charges against Matthew Goettsche, the alleged ringleader, while three co-defendants had pleaded guilty.[^22] None of those documents mention the 2016 fee, and we don't connect them. The block itself is real, valid and in the chain.

## Is it the biggest Bitcoin fee ever?

**In BTC, it's the largest single fee we know of, and the largest any source we loaded points to. In dollars, it isn't.**

- **Cointelegraph (23 Nov 2023)**, writing about a later mistake: "The largest fee in Bitcoin terms was paid in 2016 when someone accidentally sent 291 BTC in transaction fees."[^14]
- **BitcoinTalk, 26 Apr 2016:** a long-time forum member first replied that he'd seen bigger accidental fees. Then he retracted: the ones he remembered "actually had smaller fees than I had remembered," so "Perhaps is actually is the 'unluckiest transaction ever'."[^6]
- **BitcoinBlog.de** called block 409,008, with its 316 BTC reward, "the most lucrative so far in the history of Bitcoin mining" (our translation). That's a 2016 claim about whole blocks, not single fees, and we haven't checked it.[^8]

We haven't scanned every transaction since 2009, so we label this "the largest known in BTC terms (per Cointelegraph)," not a verified all-time record.

Dollars tell a different story. On 23 November 2023 a single transaction in block 818,087 (AntPool) paid about 83.6 BTC. Decrypt called it "the largest such payment in the history of Bitcoin," in dollar terms ("a record-breaking $3 million").[^16] Cointelegraph called it "the largest Bitcoin transaction fee ever paid in dollar terms."[^14] mempool.space's fee data for that block puts its largest fee at 83.65497568 BTC.[^17] That's about 3.5 times smaller than 2016's in BTC (our arithmetic). CryptoPotato's subhead called it "the eighth largest in Bitcoin's history, and the most valuable by far in USD terms."[^15] It didn't say how it ranked the other seven, so we don't repeat a ranking.

| Case | Block | Fee (BTC) | Measure | What happened | Sources |
|---|---|---|---|---|---|
| May 2014, swapped fields | 299,885 | 2.8 | single tx | Refunded by GHash.IO (per the user's thread) | BitcoinTalk, mempool.space[^18] |
| **Apr 2016, this one** | **409,008** | **291.2409** | **single tx** | **No claimant; 146 BTC donated** | mempool.space, press[^2][^10] |
| Nov 2023 | 818,087 | 83.65497568 | single tx (largest in block) | Not covered in our sources | mempool.space, Decrypt[^17][^16] |
| Apr 2024, halving + Runes | 840,000 | 37.62561499 | whole block | Normal fees, not a mistake | mempool.space[^20] |

### The Runes "record," revisited

This is the 2016 block we pointed to in our [Runes and 2024 halving post](https://moodcyi.com/blog/runes-launch-halving-2024). There we noted that CoinDesk's "record-high 37.6 BTC fee" for block 840,000 only holds in dollars. Now we can put numbers on it. Block 840,000 paid 37.62561499 BTC in fees across all its transactions, and its biggest single fee was 7.999878 BTC.[^20] Block 409,008 paid 291.53275103 BTC, 7.7 times as much, nearly all from one transaction (our arithmetic).[^1] For other blocks that broke a different kind of record, see our post on the [largest Bitcoin block](https://moodcyi.com/blog/largest-bitcoin-block-taproot-wizard-2023).

## Discrepancies and corrections

As in our other history posts, here is every place the sources don't line up:

1. **"A transaction worth 316 Bitcoins."** Bitcoinist's lead says that, with 291 BTC going to the fee.[^7] The transaction moved 291.241 BTC. 316.53 BTC is the block's whole reward (25 + 291.53).[^2][^1]
2. **26 or 27 April?** EconoTimes and the CoinDesk text it relays say BitClub received the fee "on 27th April."[^11] The block timestamp is 26 April, 14:15:22 UTC.[^1]
3. **Who sent what to whom.** EconoTimes says BitClub "sent a fee of 291 BTC … to the foundation." That garbles it: the unknown sender paid the fee to BitClub, and BitClub later sent 146 BTC to the Foundation.[^11][^10]
4. **"Average" fees.** EconoTimes (relaying CoinDesk) gives the average cost as "31 satoshis," and Bits.media gives "25 thousand satoshi."[^11][^9] Neither says which unit. mempool.space gives block 409,008 a median fee of 10,000 sats per transaction and a median rate of 25 sat/vB. We use those.[^1]
5. **BitClub's statement** shows up in two wordings (EconoTimes vs Bitcoinist). We quote both and attribute each.[^11][^7]
6. **The donation's size in dollars:** "$65,000" (EconoTimes) vs "$55-65 thousand" (Bitcoin.com).[^11][^12] The BTC figure, 146, is consistent.
7. **The thread title.** The BitcoinTalk OP's title says 291 BTC, but early replies quote "249 BTC," which suggests the title was edited (the post shows a later edit time).[^6]
8. **"Largest ever."** Cointelegraph says largest in BTC terms. Decrypt says the 2023 fee was "the largest … in the history of Bitcoin," meaning dollars. CryptoPotato ranks the 2023 fee "eighth." These measure different things, and we haven't independently ranked fees.[^14][^16][^15]

## Timeline

- **9 May 2014, 14:57:46 UTC:** a 2.8 BTC mistaken fee in block 299,885, later refunded by GHash.IO (per the sender's thread).[^18]
- **26 Apr 2016, 07:00:46 UTC:** first deposits to `1QgTYz…` (block 408,964).[^3]
- **26 Apr 2016, 13:44:46 UTC:** last of 13 deposits (block 409,004).[^3]
- **26 Apr 2016, 14:15:22 UTC:** block 409,008 (BitClub) confirms `cc455ae8…`, with a 291.2409 BTC fee.[^1][^2]
- **26 Apr 2016, 20:21:08 UTC:** BitcoinTalk thread "Unluckiest transaction ever?"[^6]
- **27–28 Apr 2016:** Bitcoinist, BitcoinBlog.de and Bits.media report BitClub's refund offer and one-week deadline.[^7][^8][^9]
- **12–13 May 2016:** the Bitcoin Foundation confirms receiving 146 BTC from BitClub.[^10][^11]
- **9 Jul 2016, 16:46:13 UTC:** second halving at block 420,000. The subsidy falls from 25 to 12.5 BTC.[^24]
- **11 Jul 2016, 21:47:21 UTC:** block 409,008's coinbase output is spent in block 420,335.[^5]
- **5 Dec 2019:** federal indictment of people behind BitClub Network (announced 10 Dec 2019).[^21]
- **23 Nov 2023:** an 83.65 BTC fee in block 818,087, the record in dollars.[^16][^17]
- **20 Apr 2024:** block 840,000, 37.63 BTC in total fees, called a "record" in dollars.[^20]
- **Jul 2026:** reports that the DOJ plans to drop charges against Goettsche.[^22]

![Timeline strip: 26 Apr 2016 07:00 UTC first deposit; 13:44 UTC last deposit; 14:15:22 UTC block 409,008; 20:21 UTC BitcoinTalk thread; 12 May 2016 146 BTC to the Bitcoin Foundation; 11 Jul 2016 block reward output spent](/images/blog/biggest-bitcoin-fee-block-409008-2016-timeline.svg)

## How to check it yourself

Open any block explorer and paste the txid `cc455ae816e6cdafdb58d54e35d4f46d860047458eacf1c7405dc634631c570d`. Add up the 13 inputs (291.241 BTC), subtract the one output (0.0001 BTC), and you get the fee. Then open block 409,008 and compare its fee total with the 25 BTC subsidy. Our [explorer how-to](https://moodcyi.com/blog/find-genesis-block-pizza-transaction-explorer) walks through the same steps for the Genesis block and the pizza transaction.

## Block 409,008 and the Mood tees

At Mood we put Bitcoin's primary sources on cotton. The [Pizza tee](https://moodcyi.com/products/pizza-t-shirt) remembers 10,000 BTC spent on two pizzas in 2010 (the story is in our [Pizza Day post](https://moodcyi.com/blog/bitcoin-pizza-day-transaction)). Six years later someone paid 291 BTC for a 1,963-byte transaction that moved 0.0001 BTC. The [Whitepaper tee](https://moodcyi.com/products/whitepaper-t-shirt) carries the document that defines exactly what happened here: "If the output value of a transaction is less than its input value, the difference is a transaction fee that is added to the incentive value of the block."[^25] The [Genesis tee](https://moodcyi.com/products/genesis-t-shirt) carries block 0, where it all started. All three are in the [Bitcoin T-shirts collection](https://moodcyi.com/bitcoin-t-shirts), and dates like this one are in our [Bitcoin anniversaries calendar](https://moodcyi.com/blog/bitcoin-anniversaries-calendar).
