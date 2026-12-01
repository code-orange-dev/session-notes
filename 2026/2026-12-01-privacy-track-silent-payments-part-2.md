# Privacy Track: Silent Payments Part 2, How Your Wallet Finds Its Bitcoin

**Date:** Tuesday 1 December 2026, 07:00 UTC
**Where:** Code Orange Dev School Discord
**Hosts:** Razor (deep dive and quiz) and keypleb, with a live demo of TxProbe by Muchai
**Read on the website (with 4 mini-games, a Q&A and 6 badges):** https://codeorange.dev/session-notes/2026-12-01-privacy-track-silent-payments-part-2

[![Watch the recording: Silent Payments part 2](img/2026-12-01-privacy-track-silent-payments-part-2.jpg)](https://www.youtube.com/watch?v=2b5FRV0B2kQ)

▶ **[Watch the full recording on YouTube](https://www.youtube.com/watch?v=2b5FRV0B2kQ)** (about 82 min)

> **New here?** A normal address is a public inbox: anyone can look up every payment it got. A silent payment address (`sp1...`) can be posted anywhere, and every payment lands on a brand new address. The catch: nobody tells your wallet where to look, so it has to search the blockchain. That search, *scanning*, is what this session is about.

> **TL;DR**
> - Sending a silent payment is easy. Receiving is the hard part: nobody tells you that you were paid, so your wallet has to check every Taproot-era transaction to find yours.
> - A silent payment address holds two keys. The **scan key** can only find payments, the **spend key** can move them. Hand a server your scan key and you lose privacy, never your coins.
> - Most of the heavy maths is the same for everyone, so an **indexer** can precompute it (the "tweak data"). Then you choose who does the rest: your phone, your home server, or a public server.
> - Silent payments stop address reuse, not every leak. Our live payment of exactly 6,000 sats was spotted as the payment in one look, because round amounts and the smaller output give you away.

<details>
<summary>Chapters (times taken from the transcript, may be slightly off)</summary>

- [00:00](https://www.youtube.com/watch?v=2b5FRV0B2kQ&t=0s) Welcome and the plan: three live silent payments
- [02:51](https://www.youtube.com/watch?v=2b5FRV0B2kQ&t=171s) Why Bitcoin needs privacy
- [06:16](https://www.youtube.com/watch?v=2b5FRV0B2kQ&t=376s) Which wallets support silent payments?
- [08:32](https://www.youtube.com/watch?v=2b5FRV0B2kQ&t=512s) BOSS Challenge: Razor's story
- [10:37](https://www.youtube.com/watch?v=2b5FRV0B2kQ&t=637s) Live demo: sending silent payments from Cake Wallet
- [13:02](https://www.youtube.com/watch?v=2b5FRV0B2kQ&t=782s) Inputs, outputs and change on mempool.space
- [16:06](https://www.youtube.com/watch?v=2b5FRV0B2kQ&t=966s) "Where is my payment?" The receiver's side
- [22:01](https://www.youtube.com/watch?v=2b5FRV0B2kQ&t=1321s) Muchai's TxProbe: a transaction through a chain analyst's eyes
- [26:11](https://www.youtube.com/watch?v=2b5FRV0B2kQ&t=1571s) Spotting change: round amounts and the bigger output
- [29:50](https://www.youtube.com/watch?v=2b5FRV0B2kQ&t=1790s) Fiat matching, and why you should add random sats
- [31:48](https://www.youtube.com/watch?v=2b5FRV0B2kQ&t=1908s) Razor's deep dive: recap of part 1
- [39:04](https://www.youtube.com/watch?v=2b5FRV0B2kQ&t=2344s) Indexers and scanners: why scanning is slow
- [40:13](https://www.youtube.com/watch?v=2b5FRV0B2kQ&t=2413s) Scan key vs spend key
- [41:57](https://www.youtube.com/watch?v=2b5FRV0B2kQ&t=2517s) What a first scan costs: 250,000 blocks, 15 GB
- [44:58](https://www.youtube.com/watch?v=2b5FRV0B2kQ&t=2698s) Q&A: does a second wallet have to scan again?
- [47:37](https://www.youtube.com/watch?v=2b5FRV0B2kQ&t=2857s) Tweak data: what an indexer precomputes
- [52:26](https://www.youtube.com/watch?v=2b5FRV0B2kQ&t=3146s) Four ways to scan, and their trade-offs
- [56:02](https://www.youtube.com/watch?v=2b5FRV0B2kQ&t=3362s) BlindBit Oracle, Frigate and GPU scanning
- [1:02:21](https://www.youtube.com/watch?v=2b5FRV0B2kQ&t=3741s) Can you trust the indexer?
- [1:03:01](https://www.youtube.com/watch?v=2b5FRV0B2kQ&t=3781s) The project map: where to contribute
- [1:04:15](https://www.youtube.com/watch?v=2b5FRV0B2kQ&t=3855s) Quiz
- [1:17:52](https://www.youtube.com/watch?v=2b5FRV0B2kQ&t=4672s) Where to start: Shroud indexer, BDK-SP
- [1:19:35](https://www.youtube.com/watch?v=2b5FRV0B2kQ&t=4775s) Wrap-up and what's next

</details>

## By the numbers

| 3 | ~250,000 | ~15 GB | 4 |
|---|---|---|---|
| silent payments sent live from Cake Wallet | blocks a new wallet scans, back to Taproot (Nov 2021) | of tweak data for that first scan on a phone | pull requests already sent by people on this track |

## Try it before next time

- [ ] Paste one of your own past transaction IDs into [mempool.space](https://mempool.space). Could a stranger tell which output was the payment and which was your change?
- [ ] Next time you pay someone, add a few random sats so the amount is not round.
- [ ] Get a silent payment address (Cake Wallet or Sparrow), turn on scanning, and set a start date so the first scan is short.
- [ ] Skim the light client post on [Delving Bitcoin](https://delvingbitcoin.org/t/silent-payments-light-client-protocol/891), then pick one project from the map below and build it.

## Play it

The website version has four mini-games: spot the payment in our real transaction and then hide it, the scan clock (how long until your wallet finds your coins?), pick a scanning setup for three different people, and outsmart a lying indexer. Plus a 6-question quiz. https://codeorange.dev/session-notes/2026-12-01-privacy-track-silent-payments-part-2

## Highlights

- **Why bother with privacy.** Everything on Bitcoin is public by default. Buy from a KYC exchange and anyone can follow what you pay for; show how much you hold and you invite a five dollar wrench attack. keypleb shared the bigger idea from Jack Dorsey and Jeff Booth: without private payments, Bitcoin fails as money. Not every wallet can pay a silent payment address yet (BlueWallet can send but not receive), and that gap is the job for builders.
- **Three live payments, one chain analyst.** keypleb sent three silent payments from Cake Wallet. The one to Alex spent two coins (11,655 and 4,251 sats) into 6,000 sats for Alex and 9,466 sats of change. Muchai pasted it into [TxProbe](https://github.com/muchai254/TxProbe), his own chain analysis tool, and it picked the payment at once: round numbers look human-typed, and change is usually the bigger output. Fix: add a few random sats. Silent payments hide *where* money went, not *which* output was the payment.
- **Receiving is the hard part.** Alex's wallet showed nothing until he turned on scanning, and some scanners only read blocks, not the mempool. For every eligible transaction the wallet must do an elliptic curve multiplication, even if nobody paid you. A new wallet scans back to Taproot activation: about 250,000 blocks, roughly a second per block on a phone and about 15 GB of data. Set a wallet birthday to skip most of it.
- **Two keys.** The scan key only finds payments (leaking it is like leaking an xpub: privacy lost, coins safe). The spend key moves coins and never goes to a scanner.
- **Tweak data and indexers.** Most of the maths (sum of input keys times the input hash) is the same for every receiver, so an indexer can precompute it for everyone without any keys. That also answers Andy's question: a second wallet needs its own scan, but the shared half can be reused.

![Indexer, scanner, wallet](img/2026-12-01-indexer-scanner-wallet.svg)

**Four ways to scan**

| Setup | Who holds your scan key | Effort | Privacy | Example |
|---|---|---|---|---|
| Phone + indexer | Only your phone | High | Best | BlindBit Oracle |
| Home server | Your own computer | Set up once | Very good | BlindBit Scan |
| Public server | Someone else | None | Weak: sees all your payments | Public Frigate (Sparrow's default) |
| Self-hosted scanner | Your own server | High | Very good | Your own Frigate, BlindBit Scan |

- **Can you trust the indexer?** Your wallet can check that transactions are valid, not that it got all of them. An indexer that leaves one out hides that payment from you. Cross-check a second indexer, or run your own. [Bitcoin Core PR #28241](https://github.com/bitcoin/bitcoin/pull/28241) adds a silent payment index you could check against.

## Key takeaways

1. **Silent payments move the work to the receiver.** Faster scanning is the open problem.
2. **Scan key finds, spend key spends.** Every setup is a choice about who holds your scan key. None should ever get your spend key.
3. **Set a wallet birthday.** It turns days of scanning into seconds.
4. **Mind your amounts.** Round numbers and a smaller payment output give the game away, silent payment or not.

## Questions from the call, answered

<details><summary>Can I pay a silent payment address from any wallet?</summary>No. The sender's wallet must support BIP 352. Cake Wallet and Sparrow send and receive; BlueWallet can send but not receive. Full list: <a href="https://silentpayments.xyz">silentpayments.xyz</a>.</details>
<details><summary>How do I know I received a silent payment?</summary>Your wallet scans for it. In Cake Wallet, turn on silent payment scanning in the Bitcoin settings and pick a start height close to when you created the address.</details>
<details><summary>Why didn't the payment show while it was in the mempool?</summary>Some scanners watch the mempool, others only read blocks. Alex's payment took about 40 minutes to confirm.</details>
<details><summary>If I make a second wallet, does it scan everything again?</summary>Yes, it has a new scan key. But the tweak data is shared, so it can be computed once and reused.</details>
<details><summary>Is giving a server my scan key like sharing my xpub?</summary>Yes. It sees every payment you receive but can't spend anything.</details>

## Fact check

- **Which inputs count?** P2PK came up live. BIP 352 uses keys from P2TR, P2WPKH, P2SH-P2WPKH and P2PKH inputs.
- **Blocks since Taproot:** about 250,000 (activation at block 709,632, November 2021), not 300,000.
- **A remote scanner needs your scan *private* key**, as Razor corrected during the quiz.
- **Labels** come from your scan key plus a small number. Back up which ones you used, or let the wallet search a range.

## Test yourself

<details><summary>1. What is the tweak data an indexer precomputes for a transaction?</summary>A value derived from the transaction's input public keys. The indexer adds up the input public keys and multiplies by the input hash. That part is the same for every receiver, so it needs no keys at all.</details>
<details><summary>2. A public Frigate server scans for you using your scan key. Which is true?</summary>It can see your incoming payments. The scan key finds payments. Only the spend key moves them, and the server never gets it. Like showing someone your xpub.</details>
<details><summary>3. An indexer leaves one transaction out of the tweak data it serves. What does a wallet that relies only on that indexer see?</summary>The payment just doesn't show up. You can't see what you were never shown. Cross-check another indexer, rescan, or run your own.</details>
<details><summary>4. Why does a new silent payments wallet only need to scan from Taproot activation?</summary>Silent payment outputs are always Taproot. BIP 352 outputs are always Taproot, so nothing before block 709,632 (November 2021) can be a silent payment.</details>
<details><summary>5. How does the receiver's scanning cost grow?</summary>With the number of eligible transactions on chain. You pay the cost even if you received nothing, because you can't know that until you've checked.</details>
<details><summary>6. What does a remote scanner need to find your payments?</summary>Your scan private key. The scan private key. Razor picked the public key first in the live quiz and corrected himself: anyone can know your public keys.</details>

## Where to contribute (Razor's map)

- **Indexing:** [BlindBit Oracle](https://github.com/setavenger/blindbit-oracle), [Shroud indexer](https://github.com/CypherCommons/shroud-indexer) (Razor's tip to start), [sp-tweak-indexer](https://github.com/macgyver13/sp-tweak-indexer)
- **Scanning:** [Frigate](https://github.com/sparrowwallet/frigate), [BlindBit Scan](https://github.com/setavenger/blindbit-scan)
- **Wallets and libraries:** [BDK-SP](https://github.com/bitcoindevkit/bdk-sp) (someone from this track already sent a testing PR), Cake Wallet, Sparrow

## Resources shared

**Reading**
- [Silent Payments: Light Client Protocol](https://delvingbitcoin.org/t/silent-payments-light-client-protocol/891), Delving Bitcoin: Razor's pick for developers: the trade-offs of building a light client that receives silent payments
- [BIP 352: Silent Payments](https://github.com/bitcoin/bips/blob/master/bip-0352.mediawiki), Josie Baker and Ruben Somsen: the spec. Covers which inputs count, the counter for several outputs, and labels
- [silentpayments.xyz](https://silentpayments.xyz): the map of every wallet, indexer and library, with how far along each one is
- [Silent payment index (Bitcoin Core PR #28241)](https://github.com/bitcoin/bitcoin/pull/28241), Sjors Provoost: adds a tweak index to Bitcoin Core, for light wallets and as a way to check an indexer did not leave anything out. Still open

**Tools**
- [BlindBit Oracle](https://github.com/setavenger/blindbit-oracle): an indexing server: downloads blocks and serves the tweak data. Never sees your keys
- [BlindBit Scan](https://github.com/setavenger/blindbit-scan): a scanner you run yourself, for example on a home server. It gets your scan key but never your spend key
- [Frigate](https://github.com/sparrowwallet/frigate), Craig Raw: the scanning server Sparrow uses by default. Easy, but a public one learns your scan key. Looking for contributors
- [Shroud indexer](https://github.com/CypherCommons/shroud-indexer): Razor's shout-out for where to start contributing
- [sp-tweak-indexer](https://github.com/macgyver13/sp-tweak-indexer): another tweak indexer from Razor's project map, written in Rust
- [BDK-SP](https://github.com/bitcoindevkit/bdk-sp): silent payments for the Bitcoin Dev Kit. Experimental, and a contributor from our community already sent a testing PR
- [TxProbe](https://github.com/muchai254/TxProbe), Muchai: paste a transaction ID and see what a chain analyst sees: common inputs, change detection, address reuse, and a privacy score
- [mempool.space](https://mempool.space): where we read the three live payments

**Wallets**
- [Cake Wallet](https://cakewallet.com): sent all three demo payments. Receiving needs silent payment scanning turned on in the Bitcoin settings
- [Sparrow Wallet](https://sparrowwallet.com): desktop wallet that sends and receives silent payments, scanning through a Frigate server

**Code Orange**
- [Silent Payments part 1 recap](https://codeorange.dev/session-notes/2026-11-17-privacy-track-silent-payments): the sending side, built from scratch, with 4 more mini-games
- [Privacy Track](https://codeorange.dev/privacy-track): every 1st and 3rd Tuesday. Next up: ecash and Fedimint
- [BOSS Challenge](https://bosschallenge.xyz): the deep end after Code Orange. Razor completed it; the waitlist for the next one is open

Also on the call: meeting Dan Gould of PayJoin at the Bitcoin Thailand conference, and Razor's Privacy Track leaderboard, where quiz points and real pull requests both count.

**Next:** Privacy Track on ecash and Fedimint, Tuesday 15 December, 07:00 UTC. Before that: Decoding Bitcoin week 4 (Monday 7 December) and the Sovereign Bitcoiner Workshop with Razor (Wednesday 9 December).

Previous Privacy Track: [Silent Payments part 1](2026-11-17-privacy-track-silent-payments.md)

---
Notes by Code Orange Dev School. Join us on [Discord](https://codeorange.dev).
