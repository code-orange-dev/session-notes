# Sovereign Bitcoiner Workshop: Can Quantum Break Bitcoin?

**Date:** Wednesday 9 December 2026
**Where:** Code Orange Dev School Discord
**Host:** Razor
**Series:** Sovereign Bitcoiner Workshop
**Read on the website (with 3 mini-games):** https://codeorange.dev/session-notes/2026-12-09-sovereign-bitcoiner-workshop

[![Watch the recording: Can quantum break Bitcoin?](img/2026-12-09-sovereign-bitcoiner-workshop.jpg)](https://www.youtube.com/watch?v=tIxJzQ1w8FM)

▶ **[Watch the full recording on YouTube](https://www.youtube.com/watch?v=tIxJzQ1w8FM)** (about 86 min)

<details>
<summary>Chapters (timings from the transcript, may be slightly off)</summary>

- [00:00](https://www.youtube.com/watch?v=tIxJzQ1w8FM&t=0s) Opening poll: what do you think about quantum?
- [04:00](https://www.youtube.com/watch?v=tIxJzQ1w8FM&t=240s) The rumours: lattice attack and the NSA advisory
- [10:00](https://www.youtube.com/watch?v=tIxJzQ1w8FM&t=600s) The plan for the session
- [11:00](https://www.youtube.com/watch?v=tIxJzQ1w8FM&t=660s) What post-quantum means, and why the date is unknown
- [14:00](https://www.youtube.com/watch?v=tIxJzQ1w8FM&t=840s) How can you defend against a machine that doesn't exist yet?
- [19:00](https://www.youtube.com/watch?v=tIxJzQ1w8FM&t=1140s) Is this Y2K all over again?
- [22:00](https://www.youtube.com/watch?v=tIxJzQ1w8FM&t=1320s) The advisory does two things: post-quantum and curves
- [24:00](https://www.youtube.com/watch?v=tIxJzQ1w8FM&t=1440s) Does the NSA say Bitcoin's curve is unsafe?
- [30:00](https://www.youtube.com/watch?v=tIxJzQ1w8FM&t=1800s) The NIST post-quantum signatures
- [32:00](https://www.youtube.com/watch?v=tIxJzQ1w8FM&t=1920s) Battle-tested vs new, and hybrid signatures
- [37:00](https://www.youtube.com/watch?v=tIxJzQ1w8FM&t=2220s) Soft fork or hard fork?
- [40:00](https://www.youtube.com/watch?v=tIxJzQ1w8FM&t=2400s) What you can do today
- [42:00](https://www.youtube.com/watch?v=tIxJzQ1w8FM&t=2520s) xpubs, watch-only wallets and public servers
- [48:00](https://www.youtube.com/watch?v=tIxJzQ1w8FM&t=2880s) Other deadlines: UK NCSC 2035
- [49:00](https://www.youtube.com/watch?v=tIxJzQ1w8FM&t=2940s) What a broken curve means for websites and banks
- [54:00](https://www.youtube.com/watch?v=tIxJzQ1w8FM&t=3240s) Can AI help or hurt?
- [57:00](https://www.youtube.com/watch?v=tIxJzQ1w8FM&t=3420s) Single-sig, multisig and Taproot wallets
- [58:00](https://www.youtube.com/watch?v=tIxJzQ1w8FM&t=3480s) Checking if your public key is exposed
- [1:01:00](https://www.youtube.com/watch?v=tIxJzQ1w8FM&t=3660s) BIP 361: a readable intro
- [1:02:00](https://www.youtube.com/watch?v=tIxJzQ1w8FM&t=3720s) The new proposal on Delving Bitcoin
- [1:07:00](https://www.youtube.com/watch?v=tIxJzQ1w8FM&t=4020s) Pay-to-Merkle-Root explained
- [1:09:00](https://www.youtube.com/watch?v=tIxJzQ1w8FM&t=4140s) The tripwire
- [1:12:00](https://www.youtube.com/watch?v=tIxJzQ1w8FM&t=4320s) Advice for plebs
- [1:14:00](https://www.youtube.com/watch?v=tIxJzQ1w8FM&t=4440s) Numbers, and experiments like Espresso
- [1:17:00](https://www.youtube.com/watch?v=tIxJzQ1w8FM&t=4620s) BOSS Challenge, and Satoshi's coins
- [1:21:00](https://www.youtube.com/watch?v=tIxJzQ1w8FM&t=4860s) Hourglass: rate-limiting old coins
- [1:24:00](https://www.youtube.com/watch?v=tIxJzQ1w8FM&t=5040s) Wrap-up and what's next

</details>

> **TL;DR**
> - Nobody has shown a working attack on Bitcoin's keys. What changed is that the NSA (2 Dec 2026) told everyone to move to post-quantum cryptography as fast as possible, and its curve list leaves out Bitcoin's curve.
> - A quantum computer needs your public key. Most coins only show it when spent, so the exposed ones are P2PK, Taproot (P2TR) outputs, reused addresses and leaked xpubs.
> - What to do now: don't reuse addresses, avoid P2PK, prefer native SegWit (bc1q) over Taproot for long-term storage, keep your xpub private.
> - The fix is being designed in the open: a new output type where every coin has a hash-based backup path (SHRINCS) and a tripwire that switches off the elliptic curve path if it ever breaks.

## Play it

The website version has three mini-games: replay Razor's opening poll, decide which coins show their public key, and pull the tripwire on a post-quantum output. Plus a checklist and a quiz: https://codeorange.dev/session-notes/2026-12-09-sovereign-bitcoiner-workshop

## Highlights

- **The opening poll.** Nobody wanted a coin freeze. Everyone agreed that rushing the move to post-quantum raises the chance of mistakes. Whether Bitcoin needs a post-quantum alternative, or other signature types, split the room.

- **Why now.** A late-November rumour that RSA was broken turned out to be a lattice result that lowered an estimate, still far beyond any real machine. Then on 2 December the NSA said: move to post-quantum as quickly as possible, and if you keep elliptic curves, use only P-384 or P-521. secp256k1, P-256 and Ed25519 are all left out. Which curve, if any, is weak, it doesn't say.

- **Post-quantum in five minutes.** The theory of quantum computers is settled; the machine is not. Nobody knows if it comes in 10 years or 100. NIST picked a few post-quantum signatures:

  | Signature | Based on | Size | For Bitcoin |
  |---|---|---|---|
  | Schnorr / ECDSA on secp256k1 | elliptic curves | 64 bytes | today, not quantum-safe |
  | ML-DSA | lattices | a few KB | new maths, less proven |
  | SLH-DSA (SPHINCS+) | hash functions only | 8 to 50 KB | too big as is |
  | SHRINCS | SHA-256 only | about 0.5 to 6 KB | in the new proposal |

  Hybrids combine an old signature with a new one: break one and the other still holds.

- **Which coins are at risk.** P2PK (about 8% of all bitcoin, including most of Satoshi's), unspent Taproot outputs (including Taproot multisig like MuSig2 or FROST if the key path is on), reused addresses, and xpubs given to websites or public servers.

- **The upgrade.** A soft fork with a new SegWit version, built on BIP 360 (Pay-to-Merkle-Root: Taproot with no key path). The design posted on Delving Bitcoin days ago gives each output two worlds of leaves. The PQC world: SHRINCS, SHRINCS + P-521, SHRINCS + P-521 + secp256k1. The ECC world: small elliptic curve leaves around P-521. If curves break, a tripwire soft fork switches off the ECC world and you spend with SHRINCS. Nothing frozen, but signatures get about ten times bigger.

- **Satoshi's coins.** Freezing them was the least popular idea. Someone on the call noted they sit in about 22,000 addresses, each cracked separately. Hourglass would let old P2PK coins move only about 1 BTC per block instead. Razor's twist: a smart thief would skip Satoshi's coins and quietly take coins nobody watches.

## Key takeaways

1. **No public break, real pressure.** Nothing shows secp256k1 is broken, but governments want everyone off elliptic curves by around 2031 to 2035.
2. **Your public key is the target.** Fresh address every time, no P2PK, no leaked xpub, native SegWit for long-term coins.
3. **The fix is a new output type** with a hash-based backup in every coin and a tripwire for emergencies. Still a draft, changing daily.
4. **Rushing has its own risk.** A hurried migration can bring bugs. The proposal tries to be conservative.

## Fact check

- The proposal's author is Antoine Poinsot (with co-authors). Coverage on 8 December described a version without secp256k1; Razor showed a newer edit with a secp256k1 hybrid leaf. Check the thread for the latest.
- Reports tie the 31 Dec 2031 deadline to NIST's final transition plan and US federal rules, not to the 2 Dec NSA statement itself.
- NIST's curve guidance (SP 800-186, final 2023) allows secp256k1 for blockchain use.
- Taproot is SegWit v1, so a new output type would be v2 or later.
- "Espresso", a no-soft-fork scheme mentioned on the call, could not be found. Similar ideas are expensive and experimental.

## Test yourself

1. What does a quantum computer need to steal coins from an address?
2. Which output type shows its public key before it is spent: native SegWit or Taproot?
3. You spent once from a bc1q address and a second coin sits on it. Is it exposed?
4. Why do people like hash-based signatures?
5. What does the tripwire do?

<details>
<summary>Answers</summary>

1. The public key.
2. Taproot. Its output is a public key.
3. Yes. The first spend revealed the key.
4. They are only as weak as SHA-256, which Bitcoin already relies on.
5. It switches off the elliptic curve leaves of the new output type, so you spend with SHRINCS. Nothing is frozen.

</details>

## Resources shared

### Reading
- [Design for a Bitcoin cryptography upgrade](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338), Antoine Poinsot and others, Delving Bitcoin, Dec 2026: the proposal Razor walked through
- [BIP 361: Post Quantum Migration and Legacy Signature Sunset](https://github.com/bitcoin/bips/blob/master/bip-0361.mediawiki), Jameson Lopp and others: Razor's readable starting point (its freeze plan is controversial)
- [BIP 360: Pay-to-Merkle-Root](https://github.com/bitcoin/bips/blob/master/bip-0360.mediawiki): Taproot without the key path
- [Is elliptic curve crypto broken?](https://neilmadden.blog/2026/12/04/is-elliptic-curve-crypto-broken/), Neil Madden, 4 Dec 2026: a cryptographer reads the NSA advisory
- [FIPS 204: ML-DSA](https://csrc.nist.gov/pubs/fips/204/final) and [FIPS 205: SLH-DSA](https://csrc.nist.gov/pubs/fips/205/final), NIST 2024: the post-quantum signature standards
- [Timelines for migration to post-quantum cryptography](https://www.ncsc.gov.uk/guidance/pqc-migration-timelines), UK NCSC: the 2035 target
- [Hourglass V2 Update](https://groups.google.com/g/bitcoindev/c/0E1UyyQIUA0), bitcoin-dev: rate-limit old P2PK coins instead of freezing them

### Code Orange
- [BOSS Challenge 2027](https://tally.so/r/X5589O?referrer=codeorange), Chaincode Labs: registration open, starts soon

## Next

Code Review Club: Floresta, Thursday 10 December, 3pm WITA (07:00 UTC) on Discord. The next Sovereign Bitcoiner Workshop with Razor is on the second Wednesday of January.
