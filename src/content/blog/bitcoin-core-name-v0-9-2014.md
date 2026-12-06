---
title: "When Did Bitcoin Core Get Its Name? Version 0.9.0, 19 March 2014"
meta_title: "When Did Bitcoin Core Get Its Name? v0.9.0, March 2014 | MOOD"
description: "Bitcoin-Qt became Bitcoin Core with version 0.9.0, announced 19 March 2014. The GitHub debate, the 'painting sheds' decision, the 40-byte OP_RETURN and the dates."
date: "2026-12-06"
author: "Vlad"
image: "/images/metaimage.png"
draft: false
categories:
  - "History"
tags:
  - "Bitcoin"
  - "History"
  - "bitcoin core name"
  - "when was bitcoin core named"
  - "bitcoin-qt to bitcoin core"
  - "bitcoin core 0.9.0"
  - "bitcoin core 0.9.0 release date"
  - "why is it called bitcoin core"
  - "bitcoin reference client"
  - "op_return 40 bytes"
  - "bitcoin-cli introduced"
faq_section_title: "Bitcoin Core name: quick facts"
faqs:
  - title: "When did Bitcoin-Qt become Bitcoin Core?"
    content: "With version 0.9.0, announced on 19 March 2014.[^1][^2] The code change that renamed it (pull request #3408) was merged on 16 December 2013, so the new name was in the code about three months before the release.[^7]"
  - title: "Why is it called Bitcoin Core?"
    content: "\"To reduce confusion between Bitcoin-the-network and Bitcoin-the-software,\" in the release notes' words.[^1] The developers wanted the program to stop being called just \"Bitcoin.\"[^4][^7]"
  - title: "Who decided the name?"
    content: "Wladimir van der Laan opened the rename issue on 5 November 2013, crediting the proposal to Gavin Andresen.[^4] After weeks of debate, Andresen wrote on 12 December 2013, \"I'm tired of painting sheds. This is how it is gonna be.\"[^5]"
  - title: "Was the release on 18 or 19 March 2014?"
    content: "The v0.9.0 tag was signed on 18 March 2014 at 17:00:23 UTC.[^3] The release was announced and dated 19 March 2014.[^1][^2] Most people use 19 March."
  - title: "Did the program files get renamed?"
    content: "No, not in 0.9.0. The release notes still refer to bitcoind and bitcoin-qt, and added bitcoin-cli as a separate program.[^1] The rename PR changed only \"messages and documentation.\"[^7]"
  - title: "How many bytes could OP_RETURN carry in 0.9.0?"
    content: "40 bytes for standard relay. 80 had been planned, and Jeff Garzik's pull request #3737 cut it to 40 on 26 February 2014, a few weeks before release.[^13][^14][^15]"
  - title: "What came right after 0.9.0?"
    content: "Bitcoin Core 0.9.1 on 8 April 2014, a security update for the OpenSSL \"heartbleed\" bug.[^18]"
  - title: "Is this investment advice?"
    content: "No. This is a history post. MOOD sells T-shirts, not bitcoin or financial products."
after_faq: |
  ## Sources

  1. <span id="source-1"></span>bitcoin.org, ["Bitcoin Core version 0.9.0 released,"](https://bitcoin.org/en/release/v0.9.0) dated 19 March 2014 (sections "Rebranding to Bitcoin Core," "OP_RETURN and data in the block chain," "Autotools build system," "Bitcoin-cli," "Transaction malleability-related fixes," "Transaction Fees," full change list, Credits; now marked "not available for security reasons")
  2. <span id="source-2"></span>Gavin Andresen, ["[Bitcoin-development] Bitcoin Core version 0.9.0 released,"](https://gnusha.org/pi/bitcoindev/CABsx9T3wa-ZnkDrYfeHYEy4UftgE+Bwcco2tR0Yn7KqtXHBrAg@mail.gmail.com/) email to bitcoin-development@lists.sourceforge.net, Date: Wed, 19 Mar 2014 09:26:15 −0400, received by the list server 19 Mar 2014 13:26:23 +0000 (raw message, gnusha.org public-inbox archive)
  3. <span id="source-3"></span>GitHub API, bitcoin/bitcoin [annotated tag v0.9.0](https://api.github.com/repos/bitcoin/bitcoin/git/tags/7a2670dbd78f4687715f31b655c90e60692298b5), object 7a2670dbd78f4687715f31b655c90e60692298b5: tagger Gavin Andresen, 2014-03-18T17:00:23Z (payload "1395162023 -0400"), message "Version 0.9.0", points at commit 92d25e4eebbc20c4b056faeab688b2cef5790bac, verification "valid" ([tag page](https://github.com/bitcoin/bitcoin/releases/tag/v0.9.0))
  4. <span id="source-4"></span>GitHub, bitcoin/bitcoin issue #3203, ["Rebrand client to 'Bitcoin Core',"](https://github.com/bitcoin/bitcoin/issues/3203) opened by laanwj (Wladimir J. van der Laan) 2013-11-05T12:54:19Z, closed 2014-05-02 (comments by luke-jr, laanwj, gavinandresen, sipa, mikehearn, jgarzik, super3, Diapolo, qubez quoted above)
  5. <span id="source-5"></span>Gavin Andresen, comment on issue #3203, 2013-12-12T01:00:23Z (["I'm tired of painting sheds"](https://github.com/bitcoin/bitcoin/issues/3203#issuecomment-30380658))
  6. <span id="source-6"></span>GitHub, bitcoin/bitcoin pull request #3400, ["Bitcoin Core branding,"](https://github.com/bitcoin/bitcoin/pull/3400) by luke-jr, opened 2013-12-12, closed unmerged 2013-12-13 (comments by laanwj, mikehearn, jgarzik)
  7. <span id="source-7"></span>GitHub, bitcoin/bitcoin [pull request #3408](https://github.com/bitcoin/bitcoin/pull/3408), "Rebrand to `Bitcoin Core`," by laanwj, opened 2013-12-13T06:49:25Z, merged 2013-12-16T11:23:55Z, merge commit af49377d64d216710ed63a302ff375691b89d238, 11 files changed (description, file diffs, and comments by petertodd and laanwj quoted above)
  8. <span id="source-8"></span>bitcoin.org, ["Bitcoin Core version 0.8.6 released,"](https://bitcoin.org/en/release/v0.8.6) dated 9 December 2013 (body: "Bitcoin-Qt version 0.8.6 is now available")
  9. <span id="source-9"></span>bitcoin.org, ["Bitcoin Core version 0.5.0 released,"](https://bitcoin.org/en/release/v0.5.0) dated 21 November 2011 (body: "Bitcoin-Qt version 0.5.0 is now available for download"; new Qt interface)
  10. <span id="source-10"></span>Satoshi Nakamoto, ["Bitcoin v0.1 released,"](https://satoshi.nakamotoinstitute.org/emails/cryptography/16/) Cryptography Mailing List, dated January 8, 2009 at 19:27:40 UTC (Satoshi Nakamoto Institute archive)
  11. <span id="source-11"></span>[Wayback Machine capture of bitcoin.org/en/download](https://web.archive.org/web/20140122054343/http://bitcoin.org/en/download), 22 January 2014, 05:43:43 UTC ("Download Bitcoin-Qt," "Latest version : 0.8.6")
  12. <span id="source-12"></span>[Wayback Machine capture of bitcoin.org/en/download](https://web.archive.org/web/20140603223205/http://bitcoin.org/en/download), 3 June 2014, 22:32:05 UTC ("Download Bitcoin Core," "Latest version: 0.9.1")
  13. <span id="source-13"></span>Jeff Garzik, ["[Bitcoin-development] On OP_RETURN in upcoming 0.9 release,"](https://gnusha.org/pi/bitcoindev/CAJHLa0PXHY1qisXhN98DMxgp11ouqkzYMBvrTTNOtwX09T1kZg@mail.gmail.com/) Date: Mon, 24 Feb 2014 11:03:04 −0500 (raw message, gnusha.org public-inbox archive)
  14. <span id="source-14"></span>GitHub, bitcoin/bitcoin pull request #3737, ["script: reduce OP_RETURN standard relay bytes to 40,"](https://github.com/bitcoin/bitcoin/pull/3737) by jgarzik, opened 2014-02-24T17:09:08Z, merged 2014-02-26T18:52:56Z by gavinandresen (body: "Per mailing list discussion")
  15. <span id="source-15"></span>bitcoin/bitcoin source at tag v0.9.0, [src/script.h](https://github.com/bitcoin/bitcoin/blob/v0.9.0/src/script.h), line 26: `static const unsigned int MAX_OP_RETURN_RELAY = 40;      // bytes`
  16. <span id="source-16"></span>GitHub, bitcoin/bitcoin pull request #2738, ["Relay OP_RETURN data TxOut as standard transaction type.,"](https://github.com/bitcoin/bitcoin/pull/2738) by jgarzik, opened 2013-06-04, merged 2013-10-22T05:47:24Z by gavinandresen ("provably prunable")
  17. <span id="source-17"></span>Pete Rizzo (CoinDesk), ["Bitcoin Version 0.9.0 Brings Transaction Malleability Fixes, Branding Change,"](https://web.archive.org/web/20230128132851/https://www.coindesk.com/markets/2014/03/19/bitcoin-version-090-brings-transaction-malleability-fixes-branding-change/) published 19 Mar 2014, 14:45:52 UTC (quotes Gavin Andresen's tweet and Mike Hearn; read via the Wayback Machine capture of 28 Jan 2023 because coindesk.com returned 429)
  18. <span id="source-18"></span>bitcoin.org, ["Bitcoin Core version 0.9.1 released,"](https://bitcoin.org/en/release/v0.9.1) dated 8 April 2014 (OpenSSL 1.0.1g, CVE-2014-0160 "heartbleed")
  19. <span id="source-19"></span>bitcoin/bitcoin repository, [README.md](https://github.com/bitcoin/bitcoin/blob/master/README.md) on master, fetched 6 Dec 2026 ("Bitcoin Core integration/staging tree"; "What is Bitcoin Core?"), and the current source files src/bitcoind.cpp and src/bitcoin-cli.cpp
  20. <span id="source-20"></span>bitcoin/bitcoin source at tag v0.9.0, [doc/release-notes.md](https://github.com/bitcoin/bitcoin/blob/v0.9.0/doc/release-notes.md) (first line: "Bitcoin Core version 0.9.0rc3 is now available from:")
---

**The software most people mean by "Bitcoin Core" was called Bitcoin-Qt until version 0.9.0. The release notes, dated 19 March 2014, say: "To reduce confusion between Bitcoin-the-network and Bitcoin-the-software we have renamed the reference client to Bitcoin Core."[^1] Gavin Andresen announced the release on the developers' mailing list at 13:26 UTC that day,[^2] a day after he signed the v0.9.0 git tag (18 March 2014, 17:00:23 UTC).[^3] The rename itself had been argued over on GitHub since 5 November 2013[^4] and merged into the code on 16 December 2013.[^7]**

![Plain typographic illustration of a client rename](/images/metaimage.png)

## Bitcoin Core's name at a glance

| Fact | Value | Source |
|---|---|---|
| Old name of the GUI client | Bitcoin-Qt (first shipped as "Bitcoin-Qt version 0.5.0", 21 Nov 2011) | bitcoin.org release notes[^9] |
| Rename proposed | GitHub issue #3203, "Rebrand client to 'Bitcoin Core'," opened by Wladimir van der Laan, 5 Nov 2013 | GitHub[^4] |
| Decision | Gavin Andresen: "I'm tired of painting sheds. This is how it is gonna be," 12 Dec 2013 | GitHub[^5] |
| Rename merged | Pull request #3408, "Rebrand to `Bitcoin Core`," merged 16 Dec 2013 | GitHub[^7] |
| Last release as Bitcoin-Qt | 0.8.6, 9 Dec 2013 | bitcoin.org release notes[^8] |
| Tag signed | v0.9.0, tagger Gavin Andresen, 2014-03-18 17:00:23 UTC | GitHub tag object[^3] |
| Announced | "Bitcoin Core version 0.9.0 released," 19 Mar 2014, 13:26 UTC | bitcoin-development list[^2] |
| Reason given | "To reduce confusion between Bitcoin-the-network and Bitcoin-the-software" | Release notes[^1] |
| Executables | Still bitcoind and bitcoin-qt, plus a new bitcoin-cli | Release notes[^1] |

![Timeline of the rename: 21 Nov 2011 Bitcoin-Qt 0.5.0; 5 Nov 2013 GitHub issue #3203 'Rebrand client to Bitcoin Core' opened; 12 Dec 2013 'I'm tired of painting sheds'; 16 Dec 2013 pull request #3408 merged; 26 Feb 2014 OP_RETURN relay limit cut to 40 bytes; 18 Mar 2014 v0.9.0 tag signed; 19 Mar 2014 release announced; 8 Apr 2014 0.9.1](/images/blog/bitcoin-core-name-v0-9-2014-timeline.svg)

## Before Bitcoin Core: "Bitcoin" and then "Bitcoin-Qt"

When Satoshi Nakamoto shipped the first version, the software and the network had the same name. His announcement email (dated 8 January 2009, 19:27:40 UTC in the Satoshi Nakamoto Institute's archive) opens: "Announcing the first release of Bitcoin, a new electronic cash system that uses a peer-to-peer network to prevent double-spending."[^10] (Our [Bitcoin v0.1 post](/blog/bitcoin-v0-1-release-2009) covers that release and why many histories date it to 9 January, and the [v0.2 post](/blog/bitcoin-v0-2-release-2009) covers the next one.)

The name Bitcoin-Qt came with a new interface. The bitcoin.org notes for 21 November 2011 begin "Bitcoin-Qt version 0.5.0 is now available for download," and say "The major change for this release is a completely new graphical [interface] that uses the Qt user interface toolkit."[^9] (The word "interface" is missing in the published notes; the bracket is ours.) By then Satoshi had already stepped back, as our post on [Satoshi's last message](/blog/satoshi-last-message-2011) explains.

The old name lasted to the end of 2013. The notes for 9 December 2013 still read "Bitcoin-Qt version 0.8.6 is now available."[^8] bitcoin.org now files those old pages under headings like "Bitcoin Core version 0.8.6 released," but the text underneath keeps the name the software had at the time.[^8][^9] A Wayback Machine capture of bitcoin.org's download page from 22 January 2014 shows the heading "Download Bitcoin-Qt," "Latest version : 0.8.6," and the line "Bitcoin-Qt is a community-driven free software project."[^11]

## Why rename it at all?

The problem was one word doing too many jobs. "Bitcoin" was the network, the currency and the program. Wladimir van der Laan's issue of 5 November 2013 put it this way: "To remove the confusion between the Bitcoin network and the reference client implementation that we maintain in this repository, both confusingly named 'bitcoin', we'd like to rebrand the client."[^4] He wrote that it had "been discussed a lot before" and that the proposal was Gavin Andresen's.[^4] The final release notes give the same reason in one line: to reduce confusion between "Bitcoin-the-network and Bitcoin-the-software."[^1]

The first proposal wasn't "bitcoin-core" anything. It renamed the programs as well:[^4]

- Bitcoin-Qt → btcore (full name "Bitcoin Core")
- bitcoind → btcored ("Bitcoin Core Daemon")
- bitcoin-cli → btcore-cli ("Bitcoin Core CLI Client")

## The "painting sheds" thread

What followed was a long argument about names, which developers call bikeshedding (the word comes from arguing over the colour of a bike shed while ignoring the harder questions). Some of it, from issue #3203:[^4]

- Luke Dashjr asked whether "bccore" would make more sense, since the system "has always been abbreviated as 'bc', not 'bt'."
- Van der Laan liked that "the first three letters are BTC," and later asked: "'Bitcoin Core' is cooler than 'Bitcoin Reference Client' right?"
- Gavin Andresen: "Perfect is the enemy of better… Now is a good time to change names, lets do it."
- Pieter Wuille offered "btccore," then noted that "btcore sounds to me like it's a BitTorrent client."
- Mike Hearn preferred explicit binary names like "bitcoin-core" so "it's immediately apparent what something is if you do a process listing," and added: "this is practically a Gaudi-inspired bike shed, so who cares :)"
- Jeff Garzik: "I officially have no opinion on this issue ;p"
- A contributor called super3 proposed letting the community vote with a Google Form. Luke Dashjr replied that the form "doesn't provide any real options" and listed alternatives including "Mercury," "BitcoinPeer," "CuteCoin," "Hikaru" and "Bitcoin Basic."

On 12 December 2013 at 01:00 UTC, Andresen ended it:[^5]

> I'm tired of painting sheds. This is how it is gonna be:
> Bitcoin Core Daemon : bitcoin-core-daemon
> Bitcoin Core GUI : bitcoin-core-gui
> &lt;none&gt; : bitcoin-core-cli
> Who wants to do it?

Not everyone was happy. One commenter replied the next day that "bitcoin-core-gui" would make phone support miserable, and pointed to BitTorrent as a protocol and a client that share a name "and nobody seems overly confused."[^4]

## The name changed. The program names mostly didn't.

Luke Dashjr opened a first branding pull request (#3400) the same day, citing Andresen's comment.[^6] Discussion there narrowed the plan. Mike Hearn argued "GUI is a technical term. It doesn't have any place in a product name," Garzik said it was "silly to change bitcoind's name," and van der Laan warned that renaming executables "is going to break lots of scripts" and that changing the application name would mean "all registry settings will be lost."[^6] He said he would make "a reworked version of this that changes only the branding, not executable names."[^6]

That became pull request #3408, "Rebrand to `Bitcoin Core`," opened by van der Laan on 13 December 2013 and merged on 16 December 2013 (merge commit af49377d).[^7] Its description reads: "Only messages and documentation changes for now, executable names and other file names can be changed later if necessary and safe."[^7] It touched 11 files, among them the Windows readme, where "Bitcoin-Qt is the original Bitcoin client" became "Bitcoin Core is the original Bitcoin client."[^7]

Peter Todd posted a NACK on the naming: "The term 'core' should be used with respect to the consensus-critical part, not all the extra wallet code, relay code, and so on." Van der Laan replied that "this discussion has been done a long time ago," and that "the point is that we don't want the client to be called 'Bitcoin' anymore to remove confusion between the software and the network." He added: "hey at least we didn't call it 'Coinbase' or 'Blockchain'..."[^7] Todd withdrew the objection ("Disregard my comment then") and said it was "not worth bike-shedding over."[^7]

So 0.9.0 shipped a new name on old program names. Its upgrade instructions still tell Mac users to copy over "/Applications/Bitcoin-Qt" and Linux users "bitcoind/bitcoin-qt."[^1] The source tree still has bitcoind.cpp and bitcoin-cli.cpp today.[^19] Issue #3203 itself was closed on 2 May 2014 without a merge.[^4]

## The release: tagged 18 March, announced 19 March 2014

Two dates sit side by side here, and both come from primary records:

- **18 March 2014.** Gavin Andresen signed the v0.9.0 tag in the bitcoin/bitcoin repository, with the message "Version 0.9.0." The tag object records 2014-03-18 17:00:23 UTC (13:00 in his own −0400 offset), points at commit 92d25e4e, and GitHub reports the PGP signature as valid.[^3]
- **19 March 2014.** Andresen's email "Bitcoin Core version 0.9.0 released" to the bitcoin-development list is dated Wed, 19 Mar 2014 09:26:15 −0400, and the list server logged it at 13:26:23 UTC.[^2] bitcoin.org dates its release notes 19 March 2014.[^1] CoinDesk's story went up at 14:45 UTC the same day, quoting Andresen's tweet: "Bitcoin Core version 0.9.0 is finished!"[^17]

The release date most people use is 19 March, the day it was announced and the binaries were published. The tag was signed the day before. A small sign of the rush: the release-notes file inside the tagged code still begins "Bitcoin Core version 0.9.0rc3 is now available,"[^20] and Andresen's announcement email still says "This is a release candidate for a new major version" in its second paragraph.[^2]

By our count, the release came 134 days after issue #3203 was opened, 93 days after the rename was merged and 100 days after 0.8.6 (our arithmetic).

## What else shipped in Bitcoin Core 0.9.0

The new name came in a big release. From the release notes:[^1]

- **bitcoin-cli.** "The RPC client functionality ('tell the running bitcoin daemon to do THIS') was split into a separate executable, 'bitcoin-cli'."
- **Autotools.** "For 0.9.0 we switched to an autotools-based build system instead of individual (q)makefiles," so the standard "./autogen.sh; ./configure; make" works.
- **Windows 64-bit.** "New in 0.9.0 is the Windows 64-bit version of the client." Macs now needed a 64-bit-capable CPU and Mac OS 10.6 or later.
- **Payment requests.** "Add payment request (BIP 0070) support" in the GUI, along with coin control, a network traffic graph and a reworked Receive tab.
- **Lower relay fee.** The default fee to relay transactions dropped "to 0.01mBTC per kilobyte."
- **Malleability fixes.** Tightened IsStandard() rules "to prevent relaying and mining of mutated transactions," plus -nospendzeroconfchange, -zapwallettxes and fixes to balance reporting.
- **regtest.** "Add -regtest mode, similar to testnet but private with instant block generation."

![Card listing what else shipped in 0.9.0: bitcoin-cli split out, autotools build, 40-byte OP_RETURN, payment requests (BIP 70), Windows 64-bit installer, lower relay fee, malleability fixes](/images/blog/bitcoin-core-name-v0-9-2014-what-else-shipped.svg)

CoinDesk tied the malleability fixes to February 2014's attacks on exchanges, writing that these problems were "named as a scapegoat for problems experienced by now-bankrupt exchange Mt. Gox," and quoted Mike Hearn: "It's not finished by any means."[^17] Our [Mt. Gox collapse post](/blog/mt-gox-collapse-2014) covers that story. The notes also list "Detect any sufficiently long fork and add a warning,"[^1] a year after the [March 2013 chain fork](/blog/bitcoin-chain-fork-march-2013). The notes don't link the two; that connection is ours.

The credits section names 88 contributors (our count of the list on bitcoin.org).[^1]

## OP_RETURN: 80 bytes proposed, 40 bytes shipped

0.9.0 is also the release that made OP_RETURN outputs standard, so nodes would relay a small piece of data attached to a transaction. The change was Jeff Garzik's pull request #2738, "Relay OP_RETURN data TxOut as standard transaction type," merged by Gavin Andresen on 22 October 2013. Its description calls the data output "provably prunable."[^16]

The size limit changed late. On 24 February 2014 Garzik wrote to the mailing list ("On OP_RETURN in upcoming 0.9 release") that the leading question was "Why 80 bytes of data?", answered "2x SHA256 or 1x SHA512, plus some tiny bit of metadata," and added that "a common IRC proposal seems to lean towards reducing that from 80."[^13] He also wrote that it was "a way to make data /less damaging/, not an endorsement of data storage in chain."[^13] About an hour later (16:03 UTC for the email, 17:09 UTC for the pull request, our conversion) he opened pull request #3737, "script: reduce OP_RETURN standard relay bytes to 40" ("Per mailing list discussion"), which Andresen merged on 26 February 2014.[^14] In the tagged 0.9.0 code the constant reads `MAX_OP_RETURN_RELAY = 40; // bytes`.[^15]

The release notes repeat Garzik's point: "This change is not an endorsement of storing data in the blockchain," and "Storing arbitrary data in the blockchain is still a bad idea."[^1] Arguments over data on Bitcoin came back nine years later with [Ordinals inscriptions](/blog/ordinals-inscriptions-2023).

## After the rename

Twenty days later, on 8 April 2014 (our arithmetic), came Bitcoin Core 0.9.1, a security update that upgraded OpenSSL to 1.0.1g for CVE-2014-0160, "heartbleed." Its notes say it was "especially important to upgrade if you currently have version 0.9.0 installed and are using the graphical interface."[^18] Today bitcoin.org marks both 0.9.0 and 0.9.1 as "not available for security reasons."[^1][^18]

The website caught up too. A Wayback Machine capture of bitcoin.org/en/download from 3 June 2014 shows "Download Bitcoin Core," "Latest version: 0.9.1," and "Bitcoin Core is a community-driven free software project."[^12] Compare that with the January capture that said Bitcoin-Qt in the same places.[^11]

The name stuck. The bitcoin/bitcoin repository's README today is titled "Bitcoin Core integration/staging tree," points to bitcoincore.org, and says "Bitcoin Core connects to the Bitcoin peer-to-peer network to download and fully validate blocks and transactions."[^19]

## What I'm not claiming

- **Who first suggested "Bitcoin Core."** Van der Laan wrote in 2013 that the idea "goes much further back" and that he couldn't find the original issue.[^7] I couldn't either, so I'm not naming an inventor. The proposal in issue #3203 is credited there to Andresen.[^4]
- **Whether the Google Form vote happened.** The thread links a form, but I found no result, so I don't report one.[^4]
- **The exact minute the binaries went up.** I have the tag time, the email time and CoinDesk's publication time. bitcoin.org's download folder for 0.9.0 is no longer available, so I haven't dated the files.

## What this has to do with a T-shirt

The software has changed names, but the chain it validates goes back to block 0, the one printed on our [Genesis T-shirt](/products/genesis-t-shirt). The [Whitepaper T-shirt](/products/whitepaper-t-shirt) carries the nine pages that every version of this software, Bitcoin, Bitcoin-Qt or Bitcoin Core, implements. And the [Pizza Day T-shirt](/products/pizza-t-shirt) remembers the first time the network bought something real. All three are in the [Bitcoin T-shirt collection](/bitcoin-t-shirts).

For more software history, there's the [first halving in 2012](/blog/first-bitcoin-halving-2012). Yesterday's post was about [Tesla's 2021 bitcoin disclosure](/blog/tesla-bitcoin-purchase-2021). And the [Bitcoin anniversaries calendar](/blog/bitcoin-anniversaries-calendar) has more dates like this one.

As of today, 6 December 2026, it's 4,645 days since the 0.9.0 release notes (our arithmetic).
