---
title: "BIP 32 Explained: How Pieter Wuille's 2012 HD Wallet Proposal Became Bitcoin's Key Standard"
meta_title: "BIP 32 HD Wallet: Bitcoin History Explained | MOOD"
description: "Pieter Wuille created BIP 32 on 11 February 2012. How HD wallets derive every key from one seed, what xpub and xprv mean, and why hardened keys came later."
date: "2026-12-31"
author: "Vlad"
image: "/images/metaimage.png"
draft: false
categories:
  - "History"
tags:
  - "BIP 32"
  - "HD Wallets"
  - "Pieter Wuille"
  - "xpub"
  - "Self-Custody"
  - "Bitcoin History"
faq_section_title: "Frequently asked questions"
faqs:
  - title: "What is a BIP 32 HD wallet?"
    content: "It is a hierarchical deterministic wallet: a Bitcoin wallet that generates a tree of keys from one seed according to BIP 32, created by Pieter Wuille in February 2012 [^1]. Branches can represent separate accounts, receiving addresses and change addresses."
  - title: "Who wrote BIP 32?"
    content: "Pieter Wuille is its sole listed author. The specification credits Gregory Maxwell for the original type-2 deterministic wallet idea, Alan Reiner for implementing the scheme in Armory, Eric Lombrozo for review, and Mike Caldwell for the version bytes [^1]."
  - title: "What is the difference between xpub and xprv?"
    content: "An xprv contains an extended private key and can derive and sign for every key below it. An xpub contains the corresponding extended public key and can derive non-hardened public keys for watch-only use [^1]. Both reveal privacy-sensitive information."
  - title: "What does the apostrophe mean in a derivation path?"
    content: "It marks hardened derivation. A hardened child requires the parent private key to derive, which prevents someone with only the parent xpub from calculating it and limits the damage if a child private key leaks [^1][^24]."
  - title: "When did Bitcoin Core add BIP 32?"
    content: "The pull request that added HD key generation to Bitcoin Core was opened in May 2016 and shipped in Bitcoin Core 0.13.0 in August 2016, and even then only new wallets used it [^38][^8][^9]."
after_faq: |
  ## Sources

  1. <span id="source-1"></span>Pieter Wuille, *BIP 32: Hierarchical Deterministic Wallets*, bitcoin/bips GitHub repository: https://github.com/bitcoin/bips/blob/master/bip-0032.mediawiki
  2. <span id="source-2"></span>Pieter Wuille, *BIP 0032*, first Bitcoin Wiki revision 26198, 7 May 2012: https://en.bitcoin.it/w/api.php?action=query&prop=revisions&revids=26198&rvprop=content|timestamp&format=json&rvslots=main
  3. <span id="source-3"></span>thanke, warning about sharing derived private keys in type-2 deterministic wallets, Bitcointalk, 2 October 2012: https://bitcointalk.org/index.php?topic=19137.msg1238141#msg1238141
  4. <span id="source-4"></span>Pieter Wuille, reply to thanke, Bitcointalk, 2 October 2012: https://bitcointalk.org/index.php?topic=19137.msg1240342#msg1240342
  5. <span id="source-5"></span>Pieter Wuille, announcement of changes to BIP 32 adding secret derivation, Bitcointalk, 16 April 2013: https://bitcointalk.org/index.php?topic=19137.msg1856770#msg1856770
  6. <span id="source-6"></span>Bitcoin Wiki, revision history of *BIP 0032* (MediaWiki API): https://en.bitcoin.it/w/api.php?action=query&prop=revisions&titles=BIP_0032&rvlimit=500&rvdir=newer&rvprop=ids|timestamp|user|comment|size&format=json
  7. <span id="source-7"></span>Gregory Maxwell (gmaxwell), *Deterministic wallets*, Bitcointalk, 18 June 2011: https://bitcointalk.org/index.php?topic=19137.msg239768#msg239768
  8. <span id="source-8"></span>Bitcoin Core, *Bitcoin Core version 0.13.0* release notes, section "Hierarchical Deterministic Key Generation": https://github.com/bitcoin/bitcoin/blob/master/doc/release-notes/release-notes-0.13.0.md
  9. <span id="source-9"></span>Wladimir J. van der Laan, *Bitcoin Core 0.13.0 released*, Bitcoin-dev mailing list, 23 August 2016: https://mirror.b10c.me/lists/bitcoindev/20160823152338.GA3176@amethyst.visucore.com/
  10. <span id="source-10"></span>mempool.space API, block 166,249: https://mempool.space/api/block/0000000000000a16057ae8ce9b59017f318b5e53a002867f60263ea7473d8c3b ; Blockstream API, same block: https://blockstream.info/api/block/0000000000000a16057ae8ce9b59017f318b5e53a002867f60263ea7473d8c3b ; mempool.space API, block 166,248: https://mempool.space/api/block/0000000000000a752edee71c86036446603a5a107394a1d56540ce0c4a3468ea
  11. <span id="source-11"></span>Satoshi Nakamoto, *Bitcoin: A Peer-to-Peer Electronic Cash System*, 2008, section 10, "Privacy": https://bitcoin.org/bitcoin.pdf
  12. <span id="source-12"></span>da2ce7, *[RFD] Bitcoin Deterministic wallet*, Bitcointalk, 3 June 2011: https://bitcointalk.org/index.php?topic=11665.msg164145#msg164145
  13. <span id="source-13"></span>Human Rights Foundation, *About Pieter Wuille and Gregory Maxwell*, Finney Prize: https://hrf.org/program/financial-freedom/finney-prize/about-peter-wuille-and-gregory-maxwell/
  14. <span id="source-14"></span>Pieter Wuille, *Spent per txout*, bitcoin/bitcoin commit, 17 March 2011: https://github.com/bitcoin/bitcoin/commit/335e878be8f30ae1f7a23fbd3686fdd80c600282
  15. <span id="source-15"></span>Pieter Wuille, *Automatically rescan after restoring wallet.dat*, bitcoin/bitcoin commit, 13 April 2011: https://github.com/bitcoin/bitcoin/commit/6a76c60e6c4c21c6355c5580f9f770fcc9f978ef
  16. <span id="source-16"></span>Eric Lombrozo, Johnson Lau and Pieter Wuille, *BIP 141: Segregated Witness (Consensus layer)*: https://github.com/bitcoin/bips/blob/master/bip-0141.mediawiki
  17. <span id="source-17"></span>Pieter Wuille, *My work*: https://wuille.net/work/
  18. <span id="source-18"></span>Pieter Wuille, *Version bytes*, Bitcoin-development mailing list, 7 July 2011: https://mirror.b10c.me/lists/bitcoindev/20110707111557.GA5231@ulyssis.org/
  19. <span id="source-19"></span>Pieter Wuille, reply in *[BIP 15] Aliases*, Bitcoin-development mailing list, 16 December 2011: https://mirror.b10c.me/lists/bitcoindev/20111216084631.GB20470@ulyssis.org/
  20. <span id="source-20"></span>Thomas Voegtlin (ThomasV), *[ANNOUNCE] Electrum - Lightweight Bitcoin Client*, Bitcointalk, 5 November 2011 (opening post later edited): https://bitcointalk.org/index.php?topic=50936.msg607510#msg607510
  21. <span id="source-21"></span>freemoney458, reply praising Electrum deterministic key generation, Bitcointalk, 5 November 2011: https://bitcointalk.org/index.php?topic=50936.msg607670#msg607670
  22. <span id="source-22"></span>Alan Reiner (etotheipi), describing Armory and the HMAC-based deterministic wallet construction, Bitcointalk, 21 February 2012: https://bitcointalk.org/index.php?topic=19137.msg760691#msg760691
  23. <span id="source-23"></span>Alan Reiner (etotheipi), on Sipa's test branch for deterministic wallets, Bitcointalk, 21 February 2012: https://bitcointalk.org/index.php?topic=19137.msg761095#msg761095
  24. <span id="source-24"></span>Marek Palatinus and Pavol Rusnak, *BIP 44: Multi-Account Hierarchy for Deterministic Wallets*: https://github.com/bitcoin/bips/blob/master/bip-0044.mediawiki
  25. <span id="source-25"></span>Thomas Voegtlin (ThomasV), on adding a warning to Electrum, Bitcointalk, 2 October 2012: https://bitcointalk.org/index.php?topic=19137.msg1238828#msg1238828
  26. <span id="source-26"></span>Pieter Wuille, reply in *BIP 32 HD wallets, accounts should be labels not numbers*, Bitcoin-development mailing list, 3 December 2012: https://mirror.b10c.me/lists/bitcoindev/20121203204438.GA30654@vps7135.xlshosting.net/
  27. <span id="source-27"></span>Mike Koss, *String-based Hierarchical Deterministic Keys - Alternative to BIP 32*, Bitcoin-development mailing list, 4 December 2012 (5 December 2012 UTC): https://www.mail-archive.com/bitcoin-development@lists.sourceforge.net/msg01673.html
  28. <span id="source-28"></span>Gregory Maxwell, reply on recoverability of string-based hierarchical keys, Bitcoin-development mailing list, 5 December 2012 UTC: https://mirror.b10c.me/lists/bitcoindev/CAAS2fgQxQEAtspRQixU7KAqhcXYnev=20-hbDpMCO9nTEKT+RQ@mail.gmail.com/
  29. <span id="source-29"></span>Gregory Maxwell, reply on separating address generation from spending, Bitcoin-development mailing list, 5 December 2012 UTC: https://mirror.b10c.me/lists/bitcoindev/CAAS2fgRfAJhqhgxRzZ6fyBdOBCGtTb5OXJO0gEbTry8KxvXvCg@mail.gmail.com/
  30. <span id="source-30"></span>Peter Todd, *Archive Revision as of 16:12, 18 October 2013*, bitcoin/bips commit, 21 October 2013: https://github.com/bitcoin/bips/commit/d0ae2739773ef6ac476f514a6f99920da1882ca6
  31. <span id="source-31"></span>Marek Palatinus, Pavol Rusnak, Aaron Voisine and Sean Bowe, *BIP 39: Mnemonic code for generating deterministic keys*: https://github.com/bitcoin/bips/blob/master/bip-0039.mediawiki
  32. <span id="source-32"></span>Marek Palatinus and Pavol Rusnak, *BIP 43: Purpose Field for Deterministic Wallets*: https://github.com/bitcoin/bips/blob/master/bip-0043.mediawiki
  33. <span id="source-33"></span>Daniel Weigl, *BIP 49: Derivation scheme for P2WPKH-nested-in-P2SH based accounts*: https://github.com/bitcoin/bips/blob/master/bip-0049.mediawiki
  34. <span id="source-34"></span>Pavol Rusnak, *BIP 84: Derivation scheme for P2WPKH based accounts*: https://github.com/bitcoin/bips/blob/master/bip-0084.mediawiki
  35. <span id="source-35"></span>Ava Chow, *BIP 86: Key Derivation for Single Key P2TR Outputs*: https://github.com/bitcoin/bips/blob/master/bip-0086.mediawiki
  36. <span id="source-36"></span>Thomas Voegtlin, *Electrum 2.0 has been tagged*, Bitcoin-development mailing list, 1 March 2015: https://mirror.b10c.me/lists/bitcoindev/54F32EED.6040103@electrum.org/
  37. <span id="source-37"></span>Pavol Rusnak, reply in *Securing wallet on paper*, Bitcoin-development mailing list, 22 January 2015: https://mirror.b10c.me/lists/bitcoindev/54C0C6F2.7070300@gk2.sk/
  38. <span id="source-38"></span>Jonas Schnelli (jonasschnelli), *[Wallet] Add simplest BIP32/deterministic key generation implementation*, bitcoin/bitcoin pull request #8035: https://github.com/bitcoin/bitcoin/pull/8035
  39. <span id="source-39"></span>Bitcoin Core, annotated Git tag v0.13.0, 22 August 2016 (GitHub API): https://api.github.com/repos/bitcoin/bitcoin/git/tags/d8b35587d591f451cf533bd38e969343d3be2def
  40. <span id="source-40"></span>Pieter Wuille and Ava Chow, *BIP 380: Output Script Descriptors General Operation*: https://github.com/bitcoin/bips/blob/master/bip-0380.mediawiki
---

**BIP 32**, the Bitcoin Improvement Proposal titled **Hierarchical Deterministic Wallets**, was created by **Pieter Wuille** and dates from **11 February 2012** in the official BIP repository, where it is now marked **Deployed** [^1]. It defines how a wallet derives a whole tree of private and public keys from a single seed, so one backup covers every address, and how selected branches can be shared without giving away the ability to spend [^1]. The specification was first saved on the Bitcoin Wiki as a draft, and Wuille continued to revise its mechanics into 2014 [^1][^2].

The BIP 32 design most wallets use today is not exactly the design recorded in 2012. **Hardened derivation**, the barrier that stops a leaked account key from exposing the rest of a wallet, was added only in **April 2013**, after a Bitcointalk user pointed out a weakness Wuille admitted he had not considered [^1][^3][^4][^5].

![Plain typographic illustration of a Bitcoin block](/images/metaimage.png)

## Quick facts: BIP 32 at a glance

| Field | Verified detail |
|---|---|
| **Author** | Pieter Wuille (sipa) [^1] |
| **Header date** | Assigned: 2012-02-11 (the May 2012 wiki version reads "Created: 11-02-2012") [^1][^2] |
| **Current status** | Deployed; Layer: Applications; Type: Informational; License: BSD-2-Clause [^1] |
| **First Bitcoin Wiki revision** | 7 May 2012, 18:57 UTC, by Sipa [^6] |
| **Precursor** | Gregory Maxwell's type-1 and type-2 deterministic wallets, Bitcointalk, 18 June 2011 [^7] |
| **Hardened derivation** | Added 16 April 2013; renamed "hardened" 15 January 2014 [^1] |
| **Mainnet version bytes** | `0x0488B21E` for xpub, `0x0488ADE4` for xprv [^1] |
| **Bitcoin Core support** | Version 0.13.0, announced 23 August 2016 [^8][^9] |
| **On-chain benchmark** | Block **166,249** (`2012-02-11 00:00:55 UTC`, creation day) [^10] |

---

## Why early Bitcoin wallets needed repeated backups

Fresh addresses were part of Bitcoin's privacy design from the beginning. Section 10 of [Satoshi Nakamoto's 2008 whitepaper](/blog/bitcoin-whitepaper-explained) recommends using a new key pair for each transaction to keep payments from being linked to a common owner [^11]. That advice created a practical burden: every new key was something the owner had to save.

[Bitcoin v0.1, released in January 2009](/blog/bitcoin-v0-1-release-2009), ran the node and the wallet together, and the reference client continued for years to generate keys randomly. BIP 32 describes the workaround it used: a default pool of **100 reserve keys**, so users did not have to make a backup after every transaction [^1]. Once that pool ran out and the wallet generated more keys, an older backup could no longer recover everything.

Those wallets were also awkward to share. Encrypting the wallet and withholding the password could produce a wallet that could not spend, but BIP 32 notes that such a "neutered" wallet also lost the ability to generate new public keys [^1]. A merchant who wanted a website to hand each customer a fresh address had no clean separation between receiving and spending.

Bitcoin's ledger starts with [the Genesis Block on 3 January 2009](/blog/genesis-block-message-chancellor-on-brink). Managing wallet keys mattered more as people began spending and receiving coins, as in [the 10,000 BTC pizza transaction of May 2010](/blog/bitcoin-pizza-day-transaction). By 2011, Maxwell was arguing that the cost of poor backups justified making deterministic wallets the default [^7].

---

## June 2011: Gregory Maxwell's type-1 and type-2 deterministic wallets

On **3 June 2011**, a Bitcointalk user called da2ce7 posted a request for discussion proposing an optional deterministic wallet generated from a password and a nonce [^12]. Two weeks later, on **18 June 2011**, **Gregory Maxwell** opened a separate thread, titled "Deterministic wallets." He said he had discussed the subject enough on IRC that he wanted to put it somewhere more lasting [^7].

Maxwell defined a deterministic wallet as one you back up once and that stays backed up, because all future addresses are determined in advance. He considered the old 100-key pool dangerous in a subtle way: it gave people enough protection to feel safe, but not enough to make carelessness acceptable [^7].

He then split the design space in two:

- **Type-1:** private keys are hashes of a counter, a random seed, and a key type that separates receiving and change addresses. Every address generator needs the secret seed [^7].
- **Type-2:** each private key is a master private key plus a hashed offset. Because Bitcoin uses elliptic curve cryptography, the same offset can be applied to the master public key, producing matching public keys without the master private key [^7].

For type-2, Maxwell used the example of an e-commerce website. An attacker who broke into the front-end server could list the shop's addresses and damage its privacy, but could not steal the money sent to them [^7]. BIP 32 later reused almost exactly this webshop scenario, and its acknowledgements begin by thanking Maxwell "for the original idea of type-2 deterministic wallets, and many discussions about it" [^1].

---

## Pieter Wuille and the road to BIP 32

Pieter Wuille, a Belgian computer scientist who writes code as **sipa**, first heard about Bitcoin in 2010 and began contributing to the reference client in 2011 [^13]. One of his earliest commits in that repository, dated **17 March 2011**, concerned tracking spent transaction outputs; another, from **13 April 2011**, made the client automatically rescan the blockchain after restoring `wallet.dat` [^14][^15]. He later co-authored the Segregated Witness specification, BIP 141, assigned in December 2015 [^16], and lists libsecp256k1 among the software he authored or co-authored [^17].

Wuille was discussing deterministic wallets on the Bitcoin-development mailing list within weeks of Maxwell's post. On **7 July 2011**, he proposed standardizing version bytes for different kinds of Bitcoin data. He explained that the discussion had started because Stefan Thomas wanted a format for master keys used to derive deterministic wallet keys, and suggested separate identifiers so software could warn someone who had entered a private key instead of an address [^18]. On **16 December 2011**, he again described elliptic-curve methods for separating a wallet host from an entity that generates addresses [^19].

Meanwhile, alternative wallets were already shipping their own solutions. **Electrum**, by Thomas Voegtlin (ThomasV), was announced on Bitcointalk on **5 November 2011**; a user replying that same day praised both its speed and its deterministic key generation [^20][^21]. **Armory**, written by Alan Reiner, implemented another type-2 design with a root key and a chain code [^1][^22]. On **21 February 2012**, ten days after the BIP 32 creation date, Reiner wrote that he preferred the HMAC-based construction discussed by Maxwell and Wuille, and that Wuille had a test branch implementing it [^22][^23].

---

## February to May 2012: a proposal with two different dates

The current GitHub header of BIP 32 reads **Assigned: 2012-02-11** [^1]. The blockchain entered that UTC day with **block 166,249**, hash `0000000000000a16057ae8ce9b59017f318b5e53a002867f60263ea7473d8c3b`, timestamped **2012-02-11 00:00:55 UTC**. It contained 74 transactions and was 31,928 bytes; the preceding block, 166,248, is timestamped 23:52:14 UTC on 10 February 2012 [^10]. This block is a time marker only; BIP 32 itself did not require any change to Bitcoin's consensus rules.

The Bitcoin Wiki records the first revision of the BIP 32 page almost three months later, on **7 May 2012 at 18:57 UTC**, with the edit summary "first commit" [^6]. That version lists the status as **Draft**, the creation date as **11-02-2012**, and empty Compatibility and Test Vectors sections [^2].

Comparing that first saved text with today's specification shows how much changed [^1][^2]:

| Feature | First wiki revision, 7 May 2012 | Current specification |
|---|---|---|
| **Child key calculation** | Parent key multiplied by the derived value `I_L` | Derived value added to the parent key, modulo the curve order |
| **Derivation modes** | One mode, based on the parent public key | Normal (non-hardened) and hardened modes |
| **Account path** | `m/i/0/k` for receiving addresses | `m/i'/0/k` for receiving addresses |
| **Serialization** | One version byte; 74, 75 or 107 bytes | Four version bytes; fixed 78 bytes |
| **Test vectors** | None | Several, starting with test vector 1 |

The abstract, however, already stated the goal that survived every revision: wallets that can be shared partially or entirely with different systems, each with or without the ability to spend [^1][^2]. Wuille's argument for a hierarchy was that a single chain of deterministic keys could only be shared all or nothing. A webshop server needs receiving addresses, but it does not need the merchant's change addresses [^1].

---

## How a BIP 32 HD wallet derives keys from one seed

A BIP 32 wallet starts with a random seed between **128 and 512 bits**, with **256 bits** advised [^1]. The wallet runs HMAC-SHA512 using the text `"Bitcoin seed"` as the key and the seed as the data. The 512-bit result is split in half: 256 bits become the **master private key**, and the other 256 bits become the **master chain code** [^1].

Every key in the tree carries its own 32-byte chain code. Together, a key and its chain code are called an **extended key**. A corresponding private key and public key share the same chain code. This extra data means that deriving children depends on more than the key itself [^1].

Each extended key has two sets of 2,147,483,648 possible children:

- **Non-hardened (normal) children**, indexes 0 through 2³¹ − 1. Derivation hashes the **parent public key** and the index, using the parent chain code as the HMAC key.
- **Hardened children**, indexes 2³¹ through 2³² − 1. Derivation hashes the **parent private key**, prefixed by a zero byte, and the index [^1].

In both cases, the left half of the HMAC output is added to the parent private key to produce the child private key, and the right half becomes the child chain code [^1]. The specification says an invalid result is extraordinarily unlikely, with probability below 1 in 2¹²⁷; if it happens, the wallet moves to the next index [^1].

BIP 32 writes the master private key as `m` and the master public key as `M`. Most wallet interfaces mark hardened steps with an apostrophe, as BIP 44 does: in `m/44'/0'/0'/0/0`, the first three steps are hardened [^24].

---

## xpub and xprv: what extended keys contain

BIP 32 serializes an extended key into a **78-byte** structure before checksum [^1]:

| Bytes | Contents |
|---|---|
| 4 | Version: mainnet `0x0488B21E` (public), `0x0488ADE4` (private); testnet `0x043587CF` (public), `0x04358394` (private) |
| 1 | Depth: 0 for the master key, 1 for its children, and so on |
| 4 | Parent key fingerprint: the first 32 bits of the parent's Hash160 identifier |
| 4 | Child index |
| 32 | Chain code |
| 33 | Compressed public key, or the private key prefixed by a zero byte |

The wallet appends a 32-bit checksum from a double SHA-256 hash and encodes the result in Base58. The result is exactly **111 characters**, beginning with **xpub** or **xprv** on mainnet and **tpub** or **tprv** on testnet [^1]. Wuille credited Mike Caldwell for choosing version bytes that produce these recognizable strings [^1].

The official **test vector 1** uses the 16-byte seed `000102030405060708090a0b0c0d0e0f`. For the master key `m`, it gives this extended public key [^1]:

`xpub661MyMwAqRbcFtXgS5sYJABqqG9YLmC4Q1Rdap9gSE8NqtwybGhePY2gZ29ESFjqJoCu1Rupje8YtGqsefD265TMg7usUDFdp6W1EGMcet8`

For this article, we recomputed the master xpub from that seed and got the same 111-character string. The seed is published, so anyone can derive its private keys; it must never be used for real funds.

An **xprv** gives full control over its branch. An **xpub** lets software generate every non-hardened public key below that branch, but it cannot derive hardened children or any private key on its own [^1]. BIP 32 also advises against turning an extended key's identifier into a Base58 address, because wallet software is not required to accept payments sent to the chain key itself [^1].

---

## Sharing only part of a wallet

The second half of BIP 32 defines a default wallet layout. The wallet is divided into accounts, starting with account 0. Each account has an **external chain** for receiving addresses, `m/i'/0/k`, and an **internal chain** for change and other keys the user does not need to communicate, `m/i'/1/k` [^1].

Wuille listed several ways to distribute these branches [^1]:

- **Full sharing:** two systems that both need to spend share the master extended private key.
- **Auditing:** an auditor receives the extended public keys of all accounts and can see payments without any secret key.
- **Separate offices:** a business gives each office its own hardened account while headquarters keeps a wallet that oversees all of them.
- **Recurring payments:** a business partner receives the xpub of one external chain, which acts like a "super address" producing a new address for every payment. The BIP also suggests this for mining pool payouts.
- **Online shops:** a web server receives only the external-chain xpub of one account.

Keeping spending keys away from an internet-facing server limits what a break-in on that server can do. It also lets the merchant retain control of the coins, rather than handing custody to an exchange, a risk that became widely known after [the Mt. Gox collapse in 2014](/blog/mt-gox-collapse-2014). BIP 32 is careful about the limit, though: an attacker who takes that server's xpub can still see all incoming payments [^1].

![Diagram of a BIP 32 key tree growing from one seed into a master key, separate accounts, and receiving and change address chains](/images/blog/bitcoin-hd-wallets-bip-32-2012-tree.svg)

---

## October 2012: the forum warning that exposed a weakness

On **2 October 2012**, a Bitcointalk user named **thanke** warned that Electrum and Armory users should never share any private key derived in a type-2 wallet. As an example, thanke mentioned funding an Mt. Gox account through its option to redeem a private key [^3]. If an attacker knew the public information used to generate addresses, one leaked child private key could reveal the master private key. The same post quoted BIP 32 and argued that the issue affected it too [^3].

Thomas Voegtlin responded the same day that he had added a warning to Electrum [^25]. Wuille replied: "Thanks for noticing this. I must admit that I never considered this scenario." [^4]

The question carried over to the mailing list. In **December 2012**, developers discussed BIP 32's choice of compressed public keys and whether accounts should use labels instead of numbers [^26]. On **4 December 2012** (US Pacific time), Mike Koss of CoinLab proposed an alternative using named paths such as a store name instead of numbered indexes [^27]. Maxwell objected that named paths would themselves need to be backed up, whereas numbered paths can be searched again from the root. He also defended type-2 wallets because merchants need to separate address generation from spending, and because fresh addresses are essential to Bitcoin's limited privacy [^28][^29].

---

## April 2013 to January 2014: hardened keys and the final format

On **16 April 2013**, Wuille edited the Bitcoin Wiki page under the summary "Private derivation" [^6]. That evening he explained the change on Bitcointalk: users could now choose "public derivation," the older type-2 style, or "secret derivation," the safer type-1 style, at every step. The default layout would use secret derivation for accounts, so leaking an account key could not reveal the master secret [^5].

The current security section states the risk plainly: a parent extended public key together with any non-hardened private key below it is equivalent to knowing the parent extended private key. That is why BIP 32 says extended public keys deserve more care than ordinary public keys, and why its default layout hardens accounts [^1].

The remaining revisions followed over the next nine months [^1][^6]:

- **30 April 2013:** Wuille switched child-key calculation from multiplication to addition, which the changelog describes as faster and easier to implement.
- **25 May 2013:** test vectors were added, letting independent implementations check that they produce identical keys.
- **22 June 2013:** Wuille changed the wiki status in an edit summarized "BIP32 is accepted."
- **21 October 2013:** Peter Todd archived the BIP 32 text in the bitcoin/bips GitHub repository, where the canonical copy lives today [^30].
- **15 January 2014:** keys with indexes of `0x80000000` or higher were renamed **hardened keys**, and explicit conversion functions were added.

---

## BIP 39, BIP 43, BIP 44 and later derivation paths

BIP 32 does not define recovery words. Its seed is raw binary data. **[BIP 39](/blog/bitcoin-seed-phrase-bip-39-2013)**, assigned on **10 September 2013** by Marek Palatinus, Pavol Rusnak, Aaron Voisine and Sean Bowe, describes how to turn a mnemonic sentence into a 512-bit binary seed, which can then initialize a BIP 32 wallet [^31].

BIP 32 also says its wallet layout is advisory: a compatible client only needs to import an extended key and use its direct descendants [^1]. That flexibility caused interoperability problems. **BIP 43**, assigned on **24 April 2014** by Palatinus and Rusnak, the creators of [Trezor](/blog/first-bitcoin-hardware-wallet-trezor-2014), noted that two wallets could both claim BIP 32 compatibility and still produce different structures. It reserved the first level of the tree for a hardened **purpose** field, `m / purpose' / *` [^32].

**BIP 44**, assigned the same day by the same authors, uses purpose 44 and fixes five levels: purpose, coin type, account, change, and address index [^24]. Later proposals kept that layout and changed only the purpose number, matching each new address type:

| Standard | Assigned | First receiving key for Bitcoin account 0 | Address type |
|---|---|---|---|
| **BIP 32** default | 11 Feb 2012 | `m/0'/0/0` | No specific address type [^1] |
| **BIP 44** | 24 Apr 2014 | `m/44'/0'/0'/0/0` | Original general-purpose multi-account layout [^24] |
| **BIP 49** | 19 May 2016 | `m/49'/0'/0'/0/0` | SegWit nested in pay-to-script-hash (P2SH) [^33] |
| **BIP 84** | 28 Dec 2017 | `m/84'/0'/0'/0/0` | Native SegWit (P2WPKH) [^34] |
| **BIP 86** | 22 Jun 2021 | `m/86'/0'/0'/0/0` | Single-key Taproot (P2TR) [^35] |

BIP 49 was assigned in May 2016, more than a year before [SegWit activated in August 2017](/blog/segwit-activation-2017), while BIP 86 arrived a few months before [Taproot activated in November 2021](/blog/taproot-activation-2021) [^33][^35]. The underlying lesson for anyone restoring a wallet is that the seed alone does not say which branch to scan. BIP 44 sets a gap limit of 20 unused addresses during scanning and says wallet software should warn users who try to exceed it [^24].

---

## Adoption: Electrum in 2015, Bitcoin Core in 2016

Electrum built its early wallet on its own derivation method. On **1 March 2015**, Thomas Voegtlin announced that he had tagged **Electrum 2.0**, saying the long gap since the previous releases came from deciding on the new seed derivation method and wallet structure [^36]. Its release notes list new address derivation using BIP 32, a gap limit of 20, multisignature wallets built from parallel BIP 32 derivations, and continued support for old Electrum seeds. Its new seed phrases were explicitly **not compatible with BIP 39** [^36]. Electrum is therefore a useful reminder that BIP 32 and BIP 39 are separate standards.

Bitcoin Core took longer. In January 2015, a Bitcoin-development mailing-list discussion still referred to Bitcoin Core as lacking HD wallet support [^37]. On **10 May 2016**, Jonas Schnelli opened pull request **#8035**, describing it as probably the simplest possible HD implementation. It used only hardened derivation along `m/0'/0'/k'`, and was merged on **14 June 2016** [^38].

**Bitcoin Core 0.13.0** followed: the final release was tagged on **22 August 2016**, and Wladimir J. van der Laan announced it on **23 August 2016** [^39][^9]. According to the release notes [^8]:

- Newly created wallets used BIP 32 with the path `m/0'/0'/k'`; existing wallets kept traditional key generation.
- A backup of an HD wallet could regenerate keys that had not yet been generated when the backup was made.
- Encrypting the wallet created a new seed, which required a new backup.
- Users could disable HD generation only for new wallets, with `-usehd=0`.
- This implementation made no distinction between internal (change) and external keys.
- HD wallets could not be opened by older versions of Bitcoin Core.

So even after Core adopted BIP 32, its first implementation did not follow the BIP 44 tree. Later, **BIP 380**, assigned on **27 June 2021** to Pieter Wuille and Ava Chow, defined general output script descriptors, a way to describe the scripts a wallet should watch [^40].

---

## Timeline: BIP 32 from idea to Taproot

| Date | Event |
|---|---|
| 18 Jun 2011 | Gregory Maxwell describes type-1 and type-2 deterministic wallets [^7] |
| 5 Nov 2011 | Electrum announced on Bitcointalk [^20] |
| **11 Feb 2012** | **BIP 32 creation date recorded in its header** [^1] |
| 7 May 2012 | First saved BIP 32 revision on the Bitcoin Wiki [^6] |
| 2 Oct 2012 | thanke warns about leaking derived private keys [^3] |
| **16 Apr 2013** | **Private derivation, later called hardened derivation, added** [^1][^5] |
| 10 Sep 2013 | BIP 39 mnemonic standard assigned [^31] |
| 24 Apr 2014 | BIP 43 and BIP 44 assigned [^32][^24] |
| 1 Mar 2015 | Electrum 2.0 tagged with BIP 32 derivation [^36] |
| **23 Aug 2016** | **Bitcoin Core 0.13.0 announced with HD wallets** [^9] |
| 22 Jun 2021 | BIP 86 defines the Taproot derivation path [^35] |

![Timeline from Gregory Maxwell's June 2011 deterministic wallet post through BIP 32 in February 2012, hardened derivation in April 2013, Electrum 2.0 in 2015, and Bitcoin Core 0.13.0 in 2016](/images/blog/bitcoin-hd-wallets-bip-32-2012-timeline.svg)

---

## Common myths about BIP 32

| Common claim | What the record shows |
|---|---|
| **"BIP 32 introduced the first deterministic Bitcoin wallet."** | False. Bitcointalk users discussed deterministic wallets in June 2011, and Electrum launched with deterministic keys in November 2011 [^12][^7][^21]. |
| **"BIP 32 is the standard for 12-word seed phrases."** | False. BIP 32 starts from a binary seed; BIP 39, from September 2013, defines a mnemonic way to produce one [^1][^31]. |
| **"Hardened derivation was part of BIP 32 from the start."** | False. The May 2012 wiki text had only public-key-based derivation; the second mode was added in April 2013 [^1][^2]. |
| **"Sharing an xpub can never put coins at risk."** | Misleading. An xpub alone cannot spend, but combined with a non-hardened descendant private key it exposes the parent private key [^1]. |
| **"All BIP 32 wallets restore the same addresses from the same seed."** | False. Wallets can use different paths; Bitcoin Core 0.13.0, for example, used `m/0'/0'/k'` rather than BIP 44 [^8][^32]. |

---

## Public history, private keys

The useful distinction at the heart of BIP 32 is between what can safely be published and what cannot. A fresh receiving address can go to a customer; an xpub should go only to someone trusted with the history of that branch; an xprv should stay offline. You can trace how Bitcoin's earlier milestones led to this design on our [Bitcoin anniversaries calendar](/blog/bitcoin-anniversaries-calendar).

The only Bitcoin data we put on clothing is public history. The [Whitepaper T-Shirt](/products/whitepaper-t-shirt) carries all nine pages of Satoshi's paper, including the privacy section that recommended a new key pair for every transaction. The [Genesis T-Shirt](/products/genesis-t-shirt) prints the headline from block 0, and the [Pizza T-Shirt](/products/pizza-t-shirt) puts the public pizza transaction hash on its cuffs. You will find all three in our [Bitcoin T-shirts collection](/bitcoin-t-shirts).
