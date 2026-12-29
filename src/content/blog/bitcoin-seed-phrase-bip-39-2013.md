---
title: "BIP 39 Explained: How a 2013 Proposal Standardized the 12-Word Bitcoin Seed Phrase"
meta_title: "BIP 39 Explained: The 2013 Bitcoin Seed Phrase Standard | MOOD"
description: "Assigned on 10 September 2013, BIP 39 turned random wallet entropy into 12- or 24-word recovery phrases. How the 2,048-word list, checksum, and PBKDF2 seed work."
date: "2026-12-29"
author: "Vlad"
image: "/images/metaimage.png"
draft: false
categories:
  - "History"
tags:
  - "BIP 39"
  - "Seed Phrase"
  - "Mnemonic"
  - "HD Wallets"
  - "Self-Custody"
  - "Bitcoin History"
faq_section_title: "Frequently asked questions"
faqs:
  - title: "When was BIP 39 created and who wrote it?"
    content: "BIP 39 was assigned on **10 September 2013** by **Marek Palatinus** (slush), **Pavol Rusnak** (stick), **Aaron Voisine**, and **Sean Bowe** [^1]. It is licensed under the MIT License and carries the status **Deployed** in the official `bitcoin/bips` repository [^1]."
  - title: "Why does the BIP 39 wordlist have exactly 2,048 words?"
    content: "Because `2,048 = 2^11`, meaning every word encodes exactly **11 bits** of data [^1]. Twelve words therefore encode `12 × 11 = 132` bits (128 bits of entropy + 4 bits of checksum), and twenty-four words encode `24 × 11 = 264` bits (256 bits of entropy + 8 bits of checksum) [^1]."
  - title: "Why do you only need the first four letters of each BIP 39 English word?"
    content: "The English BIP 39 wordlist was curated so that **all 2,048 words have unique first four letters** (for 3-letter words like `act` or `zoo`, the full word is already unique) [^1][^2]. Typing or stamping the first four letters unambiguously identifies the exact word in the list [^1]."
  - title: "What happens if you enter a wrong BIP 39 passphrase?"
    content: "BIP 39 has no passphrase verification check. Every passphrase—including an empty string `\"\"` or a single-character typo—is hashed with `\"mnemonic\"` through 2,048 rounds of PBKDF2-HMAC-SHA512 to produce a completely different, valid 512-bit seed [^1]. A typo therefore opens an empty wallet rather than showing an error message."
  - title: "Can you make up your own 12-word BIP 39 phrase?"
    content: "You should not. BIP 39's *Motivation* section explicitly states that the standard is meant to transport **computer-generated randomness**, not human-chosen sentences (\"brainwallets\") [^1]. Humans are predictable, and attackers continuously sweep low-entropy phrases and famous quotes."
after_faq: |
  ## Sources

  1. <span id="source-1"></span>Marek Palatinus, Pavol Rusnak, Aaron Voisine, and Sean Bowe, *BIP 39: Mnemonic code for generating deterministic keys* (Assigned 10 September 2013; Status: Deployed; MIT License), `bitcoin/bips`: https://github.com/bitcoin/bips/blob/master/bip-0039.mediawiki
  2. <span id="source-2"></span>BIP 39 official English wordlist (`english.txt`, 2,048 words, `abandon`–`zoo`), `bitcoin/bips`: https://github.com/bitcoin/bips/blob/master/bip-0039/english.txt
  3. <span id="source-3"></span>BIP 39 localized wordlists index and Japanese ideographic space (`U+3000`) notes (`bip-0039-wordlists.md`), `bitcoin/bips`: https://github.com/bitcoin/bips/blob/master/bip-0039/bip-0039-wordlists.md
  4. <span id="source-4"></span>SatoshiLabs / Trezor, *python-mnemonic* reference implementation test vectors (`vectors.json`, 24 English vectors with passphrase `"TREZOR"`): https://github.com/trezor/python-mnemonic/blob/master/vectors.json
  5. <span id="source-5"></span>Blockstream.info on-chain record for Bitcoin block 257,024 (`0000000000000002ca86d9f5eafc773a86d2b3ed74191b2275751bb4094bfc02`, `2013-09-10T00:19:35Z`, 836 txs, 498,959 bytes): https://blockstream.info/block/0000000000000002ca86d9f5eafc773a86d2b3ed74191b2275751bb4094bfc02
  6. <span id="source-6"></span>Pieter Wuille, *BIP 32: Hierarchical Deterministic Wallets* (Assigned 11 February 2012), `bitcoin/bips`: https://github.com/bitcoin/bips/blob/master/bip-0032.mediawiki
  7. <span id="source-7"></span>Marek Palatinus and Pavol Rusnak, *BIP 43: Purpose Field for Deterministic Wallets* (Assigned 24 April 2014), `bitcoin/bips`: https://github.com/bitcoin/bips/blob/master/bip-0043.mediawiki
  8. <span id="source-8"></span>Marek Palatinus and Pavol Rusnak, *BIP 44: Multi-Account Hierarchy for Deterministic Wallets* (Assigned 24 April 2014), `bitcoin/bips`: https://github.com/bitcoin/bips/blob/master/bip-0044.mediawiki
  9. <span id="source-9"></span>Daniel Weigl, *BIP 49: Derivation scheme for P2WPKH-nested-in-P2SH based accounts* (Assigned 19 May 2016), `bitcoin/bips`: https://github.com/bitcoin/bips/blob/master/bip-0049.mediawiki
  10. <span id="source-10"></span>Pavol Rusnak, *BIP 84: Derivation scheme for P2WPKH based accounts* (Assigned 28 December 2017), `bitcoin/bips`: https://github.com/bitcoin/bips/blob/master/bip-0084.mediawiki
  11. <span id="source-11"></span>Ava Chow, *BIP 86: Key Derivation for Single Key P2TR Outputs* (Assigned 22 June 2021), `bitcoin/bips`: https://github.com/bitcoin/bips/blob/master/bip-0086.mediawiki
  12. <span id="source-12"></span>B. Kaliski (RSA Laboratories), *RFC 2898 — PKCS #5: Password-Based Cryptography Specification Version 2.0* (September 2000, PBKDF2): https://www.rfc-editor.org/rfc/rfc2898.txt
  13. <span id="source-13"></span>Electrum Documentation, *Electrum Seed Version System* (technical critique of BIP 39 wordlist dependency and lack of version numbers): https://electrum.readthedocs.io/en/latest/seedphrase.html
  14. <span id="source-14"></span>Bitcoin Core, *Release Notes v0.13.0* (BIP 32 HD wallet adoption) & *Output Script Descriptors* (`doc/descriptors.md`), plus Pieter Wuille and Ava Chow, *BIP 380: Output Script Descriptors General Operation* (Assigned 27 June 2021): https://github.com/bitcoin/bitcoin/blob/master/doc/release-notes/release-notes-0.13.0.md , https://github.com/bitcoin/bitcoin/blob/master/doc/descriptors.md , and https://github.com/bitcoin/bips/blob/master/bip-0380.mediawiki
  15. <span id="source-15"></span>Pavol Rusnak, Andrew Kozlik, Ondrej Vejpustek, Tomas Susanka, Marek Palatinus, and Jochen Hoenicke, *SLIP-0039: Shamir's Secret-Sharing for Mnemonic Codes* (Created 18 December 2017), `satoshilabs/slips`: https://github.com/satoshilabs/slips/blob/master/slip-0039.md
---

**BIP 39** (*Mnemonic code for generating deterministic keys*), assigned on **10 September 2013** by Marek Palatinus, Pavol Rusnak, Aaron Voisine, and Sean Bowe, is the Bitcoin Improvement Proposal that standardized how modern Bitcoin wallets turn random binary entropy into human-readable **12- to 24-word recovery phrases** [^1]. Rather than asking people to transcribe 32 to 64 hexadecimal characters by hand—or back up a fresh `wallet.dat` file after every few transactions—BIP 39 maps 128 to 256 bits of computer-generated randomness plus a short SHA-256 checksum onto a **2,048-word list** [^1][^2], then stretches that word sentence through **2,048 rounds of PBKDF2-HMAC-SHA512** (with an optional user passphrase) to produce a **512-bit binary seed** for hierarchical deterministic wallets [^1].

More than a decade later, BIP 39 remains one of the most consequential user-experience standards in Bitcoin's history. It sits quietly behind nearly every hardware wallet and mobile self-custody app in circulation—even though both **Electrum** and **Bitcoin Core** deliberately chose different recovery designs and documented sharp technical critiques of the standard [^13][^14].

![Plain typographic illustration of a Bitcoin block](/images/metaimage.png)

## Quick facts: BIP 39 at a glance

| Field | Verified detail |
|---|---|
| **Proposal number & title** | BIP 39 — *Mnemonic code for generating deterministic keys* [^1] |
| **Assigned date** | 10 September 2013 [^1] |
| **Authors** | Marek Palatinus, Pavol Rusnak, Aaron Voisine, Sean Bowe [^1] |
| **Layer / Type / Status** | Applications · Specification · Deployed (MIT License) [^1] |
| **On-chain benchmark (10 Sep 2013)** | Block **257,024** (`2013-09-10 00:19:35 UTC`, 836 txs, 498,959 bytes, difficulty 86,933,017.77) [^5] |
| **Supported entropy (ENT)** | 128, 160, 192, 224, or 256 bits (multiples of 32 bits) [^1] |
| **Mnemonic lengths (MS)** | 12, 15, 18, 21, or 24 words (11 bits per word) [^1] |
| **English wordlist size** | 2,048 words (`abandon` at index 0 through `zoo` at index 2047); all 2,048 have unique first 4 letters [^2] |
| **Seed derivation function** | PBKDF2-HMAC-SHA512, 2,048 iterations, salt `"mnemonic" + passphrase` (UTF-8 NFKD), 512-bit output [^1][^12] |
| **Reference implementation** | `trezor/python-mnemonic` (24 English test vectors using passphrase `"TREZOR"`) [^1][^4] |
| **Proposed successor** | SLIP-0039 (Shamir's Secret-Sharing for Mnemonic Codes, created 18 Dec 2017) [^1][^15] |

---

## Why Bitcoin wallets needed BIP 39 in 2013

In Bitcoin's earliest years, backing up a wallet was fragile and unforgiving. When Satoshi Nakamoto released [Bitcoin v0.1 in January 2009](/blog/bitcoin-v0-1-release-2009) shortly after embedding the [Genesis Block headline](/blog/genesis-block-message-chancellor-on-brink) into block 0, the software generated a pool of independent, randomly chosen private keys stored inside a local `wallet.dat` file. Every time you received coins or spent change into a new address past the pre-generated keypool, an older backup file became stale. Lose the latest file and you could lose funds that had arrived after your last copy.

Two breakthroughs solved that problem in stages:

1. **Hierarchical Deterministic (HD) wallets — BIP 32 (11 February 2012):** Pieter Wuille proposed BIP 32, allowing a single master seed to deterministically derive an entire tree of private and public keys [^6]. Back up the master seed once, and you could recover every past and future address generated from that tree.
2. **Human-readable seed encoding — BIP 39 (10 September 2013):** A raw BIP 32 seed is still a long string of binary or hexadecimal digits. One transposed hex character on a sheet of paper renders a backup useless. Marek Palatinus—already famous in Bitcoin history for launching [Slush Pool, the first Bitcoin mining pool, in December 2010](/blog/first-bitcoin-mining-pool-slush-2010)—and Pavol Rusnak were building the first hardware wallet at SatoshiLabs, where users needed a way to write down a recovery backup on a small paper card without a computer touching the secret. Together with Aaron Voisine and Sean Bowe, they authored BIP 39 so any wallet could represent computer-generated randomness as plain English words [^1].

On the day BIP 39 was assigned—**10 September 2013**, when Bitcoin's blockchain opened the UTC day at **block 257,024** (`00:19:35 UTC`, 836 transactions, difficulty 86.93 million) [^5]—most retail users still left their coins on centralized exchanges. Five months later, the [collapse of Mt. Gox in February 2014](/blog/mt-gox-collapse-2014) turned self-custody from an enthusiast hobby into an urgent survival lesson. BIP 39 arrived just in time to become the lingua franca of non-custodial backups.

---

## How BIP 39 works, step by step

BIP 39 deliberately separates its specification into **two independent stages**: (1) encoding random entropy into a mnemonic sentence, and (2) stretching that mnemonic sentence into a 512-bit binary seed [^1].

### Stage 1: From random entropy to a 12- or 24-word mnemonic

The specification requires an initial random bitstring—called **ENT** (entropy)—whose length is a multiple of 32 bits between **128 and 256 bits** [^1]. Crucially, the BIP 39 *Motivation* section warns that the standard is designed to transport **computer-generated randomness**, not user-invented phrases ("brainwallets") [^1].

Here is the exact encoding procedure [^1]:

1. **Generate ENT bits of cryptographically secure randomness** (for example, 128 bits for a 12-word phrase, or 256 bits for a 24-word phrase).
2. **Compute the SHA-256 hash of ENT** and take its first `CS = ENT / 32` bits as a **checksum**.
   - For 128-bit entropy, `CS = 4` bits.
   - For 256-bit entropy, `CS = 8` bits.
3. **Append the checksum to the end of ENT**, producing `ENT + CS` total bits (always a multiple of 11).
4. **Split the bitstring into 11-bit chunks.** Each 11-bit integer ranges from `0` to `2047` (`2^11 - 1`).
5. **Map each integer to its corresponding word** in the 2,048-word BIP 39 wordlist [^1][^2].

| Entropy (ENT) | Checksum (CS) | Total bits (ENT + CS) | Mnemonic words (MS) | Possible valid phrases | Random-error miss rate |
|---|---|---|---|---|---|
| **128 bits** | 4 bits | 132 bits | **12 words** | `2^128` (~3.40 × 10^38) | 1 in 16 (6.25%) |
| **160 bits** | 5 bits | 165 bits | **15 words** | `2^160` (~1.46 × 10^48) | 1 in 32 (3.125%) |
| **192 bits** | 6 bits | 198 bits | **18 words** | `2^192` (~6.28 × 10^57) | 1 in 64 (1.5625%) |
| **224 bits** | 7 bits | 231 bits | **21 words** | `2^224` (~2.70 × 10^67) | 1 in 128 (0.78125%) |
| **256 bits** | 8 bits | 264 bits | **24 words** | `2^256` (~1.16 × 10^77) | 1 in 256 (0.390625%) |

Notice why the last word of a BIP 39 phrase is never purely random: it carries the 4- to 8-bit checksum. For a 12-word phrase, the 12th word contains 7 bits of entropy plus the 4-bit checksum; for a 24-word phrase, the 24th word contains 3 bits of entropy plus the 8-bit checksum.

### Worked example: Official BIP 39 test vector #0

The official `trezor/python-mnemonic` reference repository publishes 24 English test vectors so every wallet developer can verify their implementation byte for byte [^1][^4]. Vector #0 uses 128 bits of all-zero entropy [^4]:

- **Input entropy (128 bits hex):** `00000000000000000000000000000000`
- **First 11 words:** Every 11-bit chunk is `00000000000` (index `0`), which maps to the first word of the English list: `abandon` [^2][^4].
- **12th word:** The remaining 7 entropy bits are `0000000`, followed by the first 4 bits of `SHA-256(16 zero bytes)`—which are `0011` (decimal `3`). Combining them gives `00000000011` = index `3`, which maps to `about` [^2][^4].
- **Resulting 12-word mnemonic:** `abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon about` [^4].
- **PBKDF2 seed (with passphrase `"TREZOR"`):** `c55257c360c07c72029aebc1b53c05ed0362ada38ead3e3e9efa3708e53495531f09a6987599d18264c1e1c92f2cf141630c7a3c4ab7c81b2f001698e7463b04` [^4].
- **Derived BIP 32 master private key:** `xprv9s21ZrQH143K3h3fDYiay8mocZ3afhfULfb5GX8kCBdno77K4HiA15Tg23wpbeF1pLfs1c5SPmYHrEpTuuRhxMwvKDwqdKiGJS9XFKzUsAF` [^4].

*(Never send real Bitcoin to a test-vector seed—everyone in the world knows its private keys.)*

### Stage 2: From mnemonic + optional passphrase to a 512-bit seed

Once you have a mnemonic sentence, BIP 39 converts it into a **512-bit (64-byte) binary seed** using **PBKDF2** (defined in RFC 2898) [^1][^12]:

- **Password:** the mnemonic sentence, normalized to UTF-8 **NFKD** (Normalization Form Compatibility Decomposition) [^1].
- **Salt:** the literal string `"mnemonic"` concatenated with an optional user **passphrase** (also UTF-8 NFKD). If no passphrase is used, the passphrase is an empty string `""`, so the salt is simply `"mnemonic"` [^1].
- **Pseudorandom function:** `HMAC-SHA512` [^1].
- **Iterations:** `2048` [^1].
- **Derived key length:** `512` bits (64 bytes) [^1].

That 512-bit output is fed straight into **BIP 32** to derive the master extended private key and every child key beneath it [^1][^6].

Because **every** passphrase produces a mathematically valid 512-bit seed—there is no "wrong passphrase" error—BIP 39 notes that passphrases offer **plausible deniability** [^1]: a user can keep a small decoy balance on the empty-passphrase wallet and a larger balance behind a memorized passphrase. The flip side is unforgiving: a single typo in your passphrase silently opens a brand-new, empty wallet.

![Diagram showing the BIP 39 pipeline from 128 or 256 bits of random entropy through SHA-256 checksum, 11-bit word indices, and 2,048 rounds of PBKDF2-HMAC-SHA512 into a 512-bit binary wallet seed](/images/blog/bitcoin-seed-phrase-bip-39-2013-pipeline.svg)

---

## Inside the 2,048-word English wordlist

BIP 39's English wordlist (`english.txt`) was engineered for real-world handwriting, voice readback, and small hardware-wallet screens [^1][^2]:

- **Exact size:** **2,048 words** (`2^11`), running alphabetically from `abandon` (index 0) to `zoo` (index 2047) [^2].
- **Unique 4-letter prefixes:** Every single word in the English list is uniquely identified by its **first four letters**—verified across all 2,048 entries [^1][^2]. That is why steel seed plates often stamp only four characters per word and why hardware wallets can autocomplete a word as soon as you type four letters.
- **Short, distinct words:** Every word in the English list is between **3 and 8 letters** long (from `act`, `add`, `age` up to `abstract`, `accident`, `category`) [^2], and the specification explicitly avoids visually or phonetically similar pairs such as `build`/`built`, `woman`/`women`, or `quick`/`quickly` [^1].
- **Alphabetically sorted:** Sorting allows wallets to run fast binary searches or compress the list into a prefix tree (trie) inside tiny hardware-wallet microcontrollers [^1].

Although the `bitcoin/bips` repository maintains **10 official wordlists**—English, Japanese, Korean, Spanish, Chinese (Simplified), Chinese (Traditional), French, Italian, Czech, and Portuguese [^3]—**BIP 39 itself strongly discourages using non-English wordlists** [^1]. Because Stage 2 hashes the literal words rather than the underlying entropy, a French or Japanese mnemonic produces a completely different 512-bit seed than the English translation of the same entropy, and most wallets only ship the English list [^1][^3]. (Japanese phrases also carry a notorious implementation quirk: the wordlist documentation specifies separating words with the ideographic space `U+3000`, UTF-8 `0xE38080`, which NFKD normalization converts to a regular ASCII space during seed derivation [^3].)

---

## How BIP 39 connects to BIP 32, BIP 44, SegWit, and Taproot

A BIP 39 mnemonic only gets you as far as a 512-bit root seed. To find your actual Bitcoin addresses on the blockchain, a wallet still needs to know **which derivation path** to follow down the BIP 32 tree. Over the next eight years, Bitcoin developers layered a sequence of companion standards on top of BIP 32 and BIP 39:

| Standard | Assigned date | Author(s) | Purpose / Address type |
|---|---|---|---|
| **BIP 32** | 11 Feb 2012 | Pieter Wuille | Hierarchical Deterministic (HD) wallet key trees [^6] |
| **BIP 39** | 10 Sep 2013 | Palatinus, Rusnak, Voisine, Bowe | 12–24 word mnemonic sentences and PBKDF2 seed derivation [^1] |
| **BIP 43** | 24 Apr 2014 | Palatinus, Rusnak | Reserves the first hardened derivation level (`m / purpose'`) [^7] |
| **BIP 44** | 24 Apr 2014 | Palatinus, Rusnak | Multi-account legacy P2PKH hierarchy (`m/44'/0'/0'`) [^8] |
| **BIP 49** | 19 May 2016 | Daniel Weigl | Nested SegWit P2WPKH-in-P2SH accounts (`m/49'/0'/0'`) [^9] |
| **BIP 84** | 28 Dec 2017 | Pavol Rusnak | Native SegWit (`bc1q...`) accounts (`m/84'/0'/0'`) [^10] |
| **SLIP-0039** | 18 Dec 2017 | Rusnak, Kozlik, Palatinus et al. | Shamir's Secret-Sharing mnemonic successor from SatoshiLabs [^15] |
| **BIP 86** | 22 Jun 2021 | Ava Chow | Single-key Taproot (`bc1p...`) accounts (`m/86'/0'/0'`) [^11] |
| **BIP 380** | 27 Jun 2021 | Pieter Wuille, Ava Chow | Output Script Descriptors for unambiguous wallet backups [^14] |

Every major Bitcoin protocol upgrade—from [SegWit activation in August 2017](/blog/segwit-activation-2017) to [Taproot activation in November 2021](/blog/taproot-activation-2021)—worked seamlessly with existing BIP 39 seed phrases simply by assigning a new BIP 43 purpose number (`49'`, `84'`, `86'`) [^7][^9][^10][^11]. Yet that exact layering also exposed BIP 39's biggest design trade-off.

![Timeline of Bitcoin wallet standards from BIP 32 (2012) and BIP 39 (2013) through BIP 44, BIP 49, BIP 84, BIP 86, SLIP-0039, and BIP 380 output script descriptors](/images/blog/bitcoin-seed-phrase-bip-39-2013-standards.svg)

---

## Why Electrum and Bitcoin Core pushed back on BIP 39

Despite its near-universal adoption across hardware and mobile wallets, BIP 39 was never universally loved by Bitcoin's core wallet engineers. In fact, the **Shortcomings** section of BIP 39 itself—together with Electrum's official documentation—lists four concrete technical weaknesses [^1][^13]:

1. **No version number or script-type metadata:** A BIP 39 phrase does not tell recovery software whether your coins live on legacy BIP 44 addresses, nested SegWit BIP 49 addresses, native SegWit BIP 84 addresses, Taproot BIP 86 addresses, or a multisig vault [^1][^13]. As Electrum's Seed Version System documentation argues, relying on future wallets to guess every historical derivation path is fragile: if a future wallet stops scanning a deprecated path, a user restoring a valid BIP 39 phrase could see an empty balance [^13]. That is why **Electrum 2.0+** designed its own versioned mnemonic scheme (embedding a version prefix in `HMAC-SHA512("Seed version", seed_phrase)`) and refuses to generate new BIP 39 seeds [^13].
2. **Wordlist dependency for checksums:** Because Stage 1 validates the checksum by mapping words back to 11-bit indices in a fixed wordlist, wallets must ship the exact wordlist forever—yet Stage 2 hashes the raw text, so translating a phrase into another language changes the derived keys [^1][^13].
3. **One-way conversion:** You cannot encode an arbitrary existing BIP 32 seed as a BIP 39 mnemonic sentence; the PBKDF2 hash runs only in one direction [^1].
4. **Modest checksum with no error correction:** A 4-bit checksum (12 words) misses 1 in 16 random mistakes, and an 8-bit checksum (24 words) misses 1 in 256—and neither checksum helps correct a smudged or transposed word [^1].

**Bitcoin Core** followed a different path as well. When Bitcoin Core 0.13.0 introduced HD wallets, it adopted **BIP 32** directly (initially on `m/0'/0'/k'`) rather than BIP 39 [^14]. Later, Bitcoin Core moved to **Output Script Descriptors** (standardized in **BIP 380**, assigned 27 June 2021 by Pieter Wuille and Ava Chow), which explicitly record both the key material and the exact script template (`pkh`, `wpkh`, `sh(wpkh)`, `tr`, multisig, and more) [^14]. Even BIP 39's own specification now acknowledges that descriptor wallets largely mitigate BIP 39's lack of versioning when backed up alongside the seed [^1], and BIP 39's authors at SatoshiLabs later proposed **SLIP-0039** (created 18 December 2017) as a Shamir secret-sharing successor addressing BIP 39's shortcomings [^1][^15].

---

## Common myths about BIP 39 seed phrases

| Common claim | What the specification actually says |
|---|---|
| **"Your 12 words are stored on the Bitcoin blockchain."** | False. BIP 39 is purely a local key-derivation standard [^1]. The blockchain only ever sees public keys, script hashes, and signatures—never your mnemonic words. |
| **"A BIP 39 passphrase is a '25th word' chosen from the 2,048-word list."** | Misleading. A BIP 39 passphrase can be any UTF-8 string of any length—it does not come from the 2,048-word list and is appended to `"mnemonic"` as the PBKDF2 salt [^1]. |
| **"24 words is twice as hard to brute-force as 12 words."** | Technically true in bit length (256 vs. 128 bits), but 128 bits of entropy (`2^128` ≈ 3.40 × 10^38 combinations) already matches the ~128-bit security level of Bitcoin's secp256k1 elliptic curve cryptography. |
| **"Translating your English seed words into Spanish gives the same wallet."** | False. PBKDF2 hashes the literal words, so translating a mnemonic to another language creates a completely different 512-bit seed and wallet [^1]. |
| **"Bitcoin Core uses BIP 39 natively."** | False. Bitcoin Core implemented BIP 32 HD wallets in v0.13.0 and later standardized around Output Script Descriptors (BIP 380) rather than BIP 39 mnemonics [^14]. |

---

## Carrying Bitcoin's history off the screen

Bitcoin's story isn't only block heights and price charts—it's the quiet engineering choices that let ordinary people hold their own keys without trusting a bank or an exchange. From [Satoshi's 2008 whitepaper](/blog/bitcoin-whitepaper-explained) and the [3 January 2009 Genesis Block](/blog/genesis-block-message-chancellor-on-brink) to [Bitcoin Pizza Day in May 2010](/blog/bitcoin-pizza-day-transaction) and BIP 39's 2013 seed-phrase standard, every milestone on our [Bitcoin anniversaries calendar](/blog/bitcoin-anniversaries-calendar) helped turn an experimental protocol into durable money.

At MOOD, we put those primary historical artifacts on heavyweight 100% cotton—no loud crypto slogans, just the real moments that built the network. Explore the full [Bitcoin T-shirts collection](/bitcoin-t-shirts), including the [Genesis T-Shirt](/products/genesis-t-shirt) with the verbatim *Times* headline from block 0, the [Pizza T-Shirt](/products/pizza-t-shirt) carrying the verified 10,000 BTC transaction hash on its cuffs, and the [Whitepaper T-Shirt](/products/whitepaper-t-shirt) printing all nine pages of Satoshi's 2008 paper.
