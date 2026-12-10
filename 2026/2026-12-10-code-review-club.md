# Code Review Club: A Full Node on Your Phone with Floresta

**Date:** Thursday 10 December 2026
**Where:** Code Orange Dev School Discord
**Presenter:** stonepillar (Floresta), with hosts Razor and Alex
**Series:** Code Review Club (every 2nd Thursday of the month)
**Read on the website (with 3 animated explainers):** https://codeorange.dev/session-notes/2026-12-10-code-review-club

[![Watch the recording: Code Review Club, a full node on your phone with Floresta](img/2026-12-10-code-review-club.jpg)](https://www.youtube.com/watch?v=QBfNrqBVHGQ)

▶ **[Watch the full recording on YouTube](https://www.youtube.com/watch?v=QBfNrqBVHGQ)** (about 77 min)

> **TL;DR**
> - A full node carries two heavy things: the **blockchain** (~780 GB, can be pruned) and the **UTXO set** (~12 GB of unspent coins, cannot be pruned).
> - Most wallets skip this and ask someone else: SPV wallets trust headers plus a server, Electrum servers see every address you own.
> - **Utreexo** hashes the coin list into a forest and keeps only the roots, **under 1 KB**. To spend a coin you bring a proof: its sibling hashes, checked on your own device.
> - Floresta runs on that idea today, on Android via **Mandacaru**. iOS is open for a builder, and the Product Review Club starts next month.

<details>
<summary>Chapters (times taken from the transcript, may be slightly off)</summary>

- [00:00](https://www.youtube.com/watch?v=QBfNrqBVHGQ&t=0s) Why run your own node?
- [02:31](https://www.youtube.com/watch?v=QBfNrqBVHGQ&t=151s) Why full nodes are heavy
- [05:36](https://www.youtube.com/watch?v=QBfNrqBVHGQ&t=336s) The two heavy parts: blockchain and UTXO set
- [06:32](https://www.youtube.com/watch?v=QBfNrqBVHGQ&t=392s) Pruned nodes
- [08:02](https://www.youtube.com/watch?v=QBfNrqBVHGQ&t=482s) How most wallets work: SPV and Electrum servers
- [11:05](https://www.youtube.com/watch?v=QBfNrqBVHGQ&t=665s) Q&A: what does an SPV wallet download?
- [13:35](https://www.youtube.com/watch?v=QBfNrqBVHGQ&t=815s) Compact block filters
- [15:00](https://www.youtube.com/watch?v=QBfNrqBVHGQ&t=900s) Full node vs SPV vs Electrum
- [16:32](https://www.youtube.com/watch?v=QBfNrqBVHGQ&t=992s) What if your node didn't store the UTXO set?
- [18:05](https://www.youtube.com/watch?v=QBfNrqBVHGQ&t=1085s) Q&A: when can I run Floresta on my phone?
- [20:05](https://www.youtube.com/watch?v=QBfNrqBVHGQ&t=1205s) Floresta as a Fedimint guardian backend
- [23:53](https://www.youtube.com/watch?v=QBfNrqBVHGQ&t=1433s) Hashes as fingerprints
- [25:30](https://www.youtube.com/watch?v=QBfNrqBVHGQ&t=1530s) Utreexo: building a forest of roots
- [28:05](https://www.youtube.com/watch?v=QBfNrqBVHGQ&t=1685s) 12 GB down to under 1 KB
- [32:05](https://www.youtube.com/watch?v=QBfNrqBVHGQ&t=1925s) Interactive demo: how Utreexo works
- [33:30](https://www.youtube.com/watch?v=QBfNrqBVHGQ&t=2010s) Spending a coin with an inclusion proof
- [35:31](https://www.youtube.com/watch?v=QBfNrqBVHGQ&t=2131s) What if someone lies?
- [36:03](https://www.youtube.com/watch?v=QBfNrqBVHGQ&t=2163s) Bridge nodes
- [38:31](https://www.youtube.com/watch?v=QBfNrqBVHGQ&t=2311s) Q&A: is a bridge node just Electrum? Privacy
- [40:00](https://www.youtube.com/watch?v=QBfNrqBVHGQ&t=2400s) Q&A: how do I find my own coins?
- [45:03](https://www.youtube.com/watch?v=QBfNrqBVHGQ&t=2703s) How to get involved with Floresta
- [46:07](https://www.youtube.com/watch?v=QBfNrqBVHGQ&t=2767s) Floresta on iOS?
- [48:01](https://www.youtube.com/watch?v=QBfNrqBVHGQ&t=2881s) Where the Utreexo code lives: floresta-chain
- [50:06](https://www.youtube.com/watch?v=QBfNrqBVHGQ&t=3006s) A Product Review Club is born
- [53:31](https://www.youtube.com/watch?v=QBfNrqBVHGQ&t=3211s) Wallets to review: Coconut, Zeus, Nunchuk and more
- [57:31](https://www.youtube.com/watch?v=QBfNrqBVHGQ&t=3451s) How a product review session would work
- [1:00:05](https://www.youtube.com/watch?v=QBfNrqBVHGQ&t=3605s) Favorite apps: Aqua, Phoenix, Cashu.me
- [1:04:14](https://www.youtube.com/watch?v=QBfNrqBVHGQ&t=3854s) Mandacaru: Floresta on Android
- [1:06:41](https://www.youtube.com/watch?v=QBfNrqBVHGQ&t=4001s) Ark wallets: Arkade and Bark
- [1:07:33](https://www.youtube.com/watch?v=QBfNrqBVHGQ&t=4053s) PR walkthrough: failing stale user requests on timeout
- [1:11:07](https://www.youtube.com/watch?v=QBfNrqBVHGQ&t=4267s) What's next at Code Orange
- [1:12:39](https://www.youtube.com/watch?v=QBfNrqBVHGQ&t=4359s) Discord alternatives: Armada and SimpleX
- [1:16:07](https://www.youtube.com/watch?v=QBfNrqBVHGQ&t=4567s) Wrap-up

</details>

## Watch the explainers

Three short silent animations made for this recap. Click a picture to play it.

| What a full node carries | Keep the fingerprint, not the list | Prove C is in the tree |
|---|---|---|
| [![What a full node carries](img/2026-12-10-floresta-weight.jpg)](https://codeorange.dev/assets/session-notes/floresta/floresta-weight.mp4) | [![Building the Utreexo forest](img/2026-12-10-floresta-forest.jpg)](https://codeorange.dev/assets/session-notes/floresta/floresta-forest.mp4) | [![Proving a coin with its siblings](img/2026-12-10-floresta-proof.jpg)](https://codeorange.dev/assets/session-notes/floresta/floresta-proof.mp4) |

## Highlights

### 1. Why your own node, and why it is heavy

**Verify, don't trust.** stonepillar opened with the reasons to run a node: you check every rule yourself (signatures, no double spends, 21 million cap), you keep your privacy, and no server can cut you off or lie to you. The catch is weight: every block since 2009 (~780 GB, can be pruned) and the list of every unspent coin, the UTXO set (~12 GB, cannot be pruned).

So most wallets ask someone else. An SPV wallet downloads only the 80-byte block headers (about 78 MB for all of them) and asks a server for its transactions. A wallet on an Electrum server asks a server sitting on someone else's node, which sees all your addresses and your IP, and can go offline, block you or hide a payment.

| | Checks the rules | Private | Light |
|---|---|---|---|
| Full node | Yes | Yes | No, ~800 GB |
| SPV wallet | Headers only | Partly | Yes |
| Electrum server wallet | No | No | Yes |
| **Floresta (Utreexo)** | **Yes** | **Yes** | **Yes, fits a phone** |

### 2. Utreexo: keep the fingerprint, not the list

**12 GB down to under 1 KB.** A hash is a short fingerprint of data: same input, same output, and you can't work backwards. Utreexo treats every unspent coin as a leaf, hashes pairs together level by level, and keeps only the roots. A few dozen roots at most, under one kilobyte for the whole coin list.

**Spending a coin means bringing a proof.** The node no longer has coin C, so C must be proven. The proof is just C's siblings on the way up: D, AB and EFGH. Your node hashes its way up and checks it lands on the root it already trusts. If any sibling is wrong, every hash above it changes, the root does not match, and you drop that peer.

The siblings come from a **bridge node**: a full node running the Utreexo software that keeps the whole forest and can serve many phones. Isn't that just Electrum again? No: an Electrum server tells you the answer, a bridge node only hands you hashes and blocks, and your own node does the math against roots it built itself.

### 3. The PR: no more hanging requests

When you ask your node for a block or a transaction and the peer goes silent, the request used to sit in the queue forever. The old timeout check only cleaned up the node's own internal requests. [PR #1548](https://github.com/getfloresta/Floresta/pull/1548) adds a list of in-flight user requests and fails them on timeout, with tests in `floresta-wire`. The Utreexo math itself lives in `floresta-chain`.

## Key takeaways

- **The coin list is the real weight.** Old blocks can be pruned. The UTXO set cannot, and that is what Utreexo replaces with a few roots.
- **Proofs move the trust back to you.** Bridge nodes provide data, your node does the checking.
- **A node on every phone opens doors.** If Fedimint guardians could run on Floresta, many more people could run a mint without a Start9 or Umbrel box. stonepillar is working on it.
- **Product Review Club is born.** From next month the club also reviews wallets and tools live: Floresta on a phone first, then ideas like Coconut, Zeus, Nunchuk, Aqua, Cashu.me and Ark wallets.

> "Your keys, someone else's view of the blockchain."  
> stonepillar's slide, on how most wallets work

**Want to build?** Floresta has no iOS app yet. If you know Swift or Rust, it is a great first contribution.

## Resources

### Reading

- [Utreexo: A dynamic hash-based accumulator optimized for the Bitcoin UTXO set](https://eprint.iacr.org/2019/611) (Tadge Dryja, 2019): the paper behind the forest of roots, proofs and bridge nodes
- [BIP 157: Client Side Block Filtering](https://github.com/bitcoin/bips/blob/master/bip-0157.mediawiki) (Olaoluwa Osuntokun, Alex Akselrod, Jim Posen): compact block filters, which came up for the “how does a light wallet find its coins?” question. Floresta added support recently

### Code

- [floresta-wire: fail user requests on timeout (PR #1548)](https://github.com/getfloresta/Floresta/pull/1548) (Floresta contributor): the PR we read at the end: requests you make to your node no longer hang forever when a peer goes silent

### Tools

- [Floresta](https://github.com/getfloresta/Floresta) (getfloresta): a lightweight, embeddable Bitcoin full node in Rust, built on Utreexo. The project stonepillar works on
- [Mandacaru](https://github.com/jvsena42/mandacaru) (jvsena42): Floresta as an Android app: your mobile Bitcoin node. No iOS version yet
- [Fedimint](https://fedimint.org) (Fedimint): community-run ecash mints. Floresta as a guardian backend would let guardians skip the expensive full node
- [Armada](https://soapbox.pub/blog/armada-open-source-encrypted-discord-alternative) (Soapbox): an encrypted Discord alternative on Nostr. Worth checking in on now and then
- [SimpleX Chat](https://simplex.chat) (SimpleX): messenger with no user IDs at all

### Wallets

- [Coconut Wallet and Coconut Vault](https://apps.apple.com/us/app/coconut-wallet-bitcoin-wallet/id6745778545) (Coconut): watch-only wallet plus an iPhone app that turns an old phone into an offline signer. A Product Review Club candidate
- [Zeus](https://zeusln.com) (Zeus): self-custodial Lightning wallet, seen at Bitcoin Thailand
- [Nunchuk](https://nunchuk.io) (Nunchuk): multisig wallet that works with hardware wallets
- [Aqua](https://aqua.net) (JAN3): Bitcoin, Lightning and Liquid wallet with swaps
- [Phoenix](https://phoenix.acinq.co) (ACINQ): simple self-custodial Lightning wallet
- [Cashu.me](https://cashu.me) (Cashu): an ecash and Lightning wallet that is just a web page you install as an app (PWA)
- [Arkade](https://github.com/arkade-os) (Ark Labs): Ark protocol wallet, also a PWA
- [Bark](https://second.tech) (Second): another Ark implementation

## Also on the call

Left open on the call: if a Floresta wallet keeps only roots, how does it find your coins from just a seed? We said we would look it up. Our short answer: Floresta keeps a watch-only wallet for the addresses or descriptors you give it and picks out matching transactions while it checks blocks, and for older history it can rescan with compact block filters. Also mentioned: Floresta’s mempool work, Floresta as a backend for Lightning nodes, and periodically trying privacy tools like Armada and SimpleX even when the network effect keeps us on Discord.

**Next:** Privacy Track: Fedimint, with guests from Fedi. Tuesday 15 December on Discord, hosted by Razor. Decoding Bitcoin with Alex is on Monday 14 December, 7pm WITA.

---

*Notes by Code Orange Dev School. Hosts credited only. CC0, free to share and reuse.*
