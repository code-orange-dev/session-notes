# Decoding Bitcoin Week 6: Sighash Flags, Nonce Reuse and Reading Script by Hand

**Date:** Monday 21 December 2026, 11:00 UTC (7pm UTC+8)  
**Where:** Code Orange Dev School Discord  
**Hosts:** keypleb and Alex  
**Series:** Decoding Bitcoin, a free 10-week study cohort (every Monday until 18 January 2027)  
**Read on the website:** https://codeorange.dev/session-notes/2026-12-21-decoding-bitcoin-week-6

[![Watch the recording: Decoding Bitcoin week 6](img/2026-12-21-decoding-bitcoin-week-6.jpg)](https://www.youtube.com/watch?v=YR4nLuDSUU4)

▶ **[Watch the full recording on YouTube](https://www.youtube.com/watch?v=YR4nLuDSUU4)** (about 82 min)

> **TL;DR**
> - A signature does not sign "the transaction". It signs a hash of chosen parts of it, and the **sighash flag** says which parts. Almost every payment uses SIGHASH_ALL (`01`).
> - **Never reuse a nonce.** Two ECDSA signatures made with the same secret number let anyone work out the private key. It happened to the PlayStation 3 in 2010 and to Android wallets in 2013.
> - SegWit signatures **commit to the amount** of the coin being spent, so a hacked computer cannot trick a hardware wallet into paying a huge fee. SegWit also moved signatures to the witness, which fixed transaction malleability.
> - A locking script is a tiny program. We decoded the output Satoshi paid to Hal Finney in block 170: `41`, a 65-byte public key, `ac`. That is all of P2PK.

<details>
<summary>Jump to a chapter (timings from YouTube captions, may be slightly off)</summary>

- [00:00](https://www.youtube.com/watch?v=YR4nLuDSUU4&t=0s) BOSS Challenge 2027 and Saving Satoshi
- [05:48](https://www.youtube.com/watch?v=YR4nLuDSUU4&t=348s) The plan for today
- [06:53](https://www.youtube.com/watch?v=YR4nLuDSUU4&t=413s) Q1: what is the sighash?
- [12:26](https://www.youtube.com/watch?v=YR4nLuDSUU4&t=746s) Q2: SIGHASH_ALL, NONE and SINGLE
- [19:38](https://www.youtube.com/watch?v=YR4nLuDSUU4&t=1178s) When would anyone use ANYONECANPAY?
- [24:49](https://www.youtube.com/watch?v=YR4nLuDSUU4&t=1489s) Q4: one nonce, two signatures
- [28:55](https://www.youtube.com/watch?v=YR4nLuDSUU4&t=1735s) The PlayStation 3 and Android cases
- [36:40](https://www.youtube.com/watch?v=YR4nLuDSUU4&t=2200s) Q3: why SegWit signs the amount
- [39:38](https://www.youtube.com/watch?v=YR4nLuDSUU4&t=2378s) The hardware wallet fee trick
- [44:22](https://www.youtube.com/watch?v=YR4nLuDSUU4&t=2662s) Q5: where the signature lives
- [46:43](https://www.youtube.com/watch?v=YR4nLuDSUU4&t=2803s) Q6: how a hardware wallet signs
- [48:54](https://www.youtube.com/watch?v=YR4nLuDSUU4&t=2934s) Exercise 1: the P2PK output in block 170
- [56:13](https://www.youtube.com/watch?v=YR4nLuDSUU4&t=3373s) Exercise 2: a P2PKH spend on the stack
- [1:01:34](https://www.youtube.com/watch?v=YR4nLuDSUU4&t=3694s) Exercise 3: decode two output scripts
- [1:08:07](https://www.youtube.com/watch?v=YR4nLuDSUU4&t=4087s) Next sessions and reference letters
- [1:12:16](https://www.youtube.com/watch?v=YR4nLuDSUU4&t=4336s) Bitcoin and Ethereum compared

</details>

## New here?

1. **To spend a coin you sign for it.** The signature proves you hold the key, without showing the key.
2. This week the group discussed six questions about how that signing works and how it can go wrong.
3. Then Alex walked through three exercises on Script, the tiny language that locks every coin.

## Before next Monday

- [ ] Check your [dashboard](https://codeorange.dev/decoding-bitcoin/me) for your week 6 discussion question (Script basics) and prepare to explain it in your own words.
- [ ] Do the three exercises from the call yourself: find the P2PK output in block 170, write out a P2PKH spend step by step, and decode the outputs of a recent transaction. They are on the [weekly plan](https://codeorange.dev/decoding-bitcoin/curriculum#week-6).
- [ ] Read the week 7 lessons on Decoding Bitcoin: [P2SH](https://bitcoindevs.xyz/decoding/p2sh) and [P2MS](https://bitcoindevs.xyz/decoding/p2ms).
- [ ] Thinking about the BOSS Challenge? Applications close on 31 December 2026: [bosschallenge.xyz](https://bosschallenge.xyz)
- [ ] Post one "TIL" from your dashboard and do the [weekly check](https://codeorange.dev/decoding-bitcoin/check).

## Highlights

The six questions on the table:

| | Question |
|---|---|
| Q1 | What is the sighash? Why not just sign the whole raw transaction? |
| Q2 | SIGHASH_ALL, NONE and SINGLE. When would anyone use ANYONECANPAY? |
| Q3 | Why does a SegWit signature commit to the amount, and what bug did that fix? |
| Q4 | What happens if the same nonce signs two different messages with the same key? |
| Q5 | Where does the signature live in a legacy input and in a SegWit input? |
| Q6 | How can a hardware wallet sign without showing the private key to your computer? |

### 1. What a signature really signs

**Alex took question 1.** You do not sign the raw transaction. Your wallet picks fields from it, builds a message from them (the pre-image), hashes it, and signs that hash. The hash is the **sighash**, short for signature hash. A one-byte flag at the end of the signature says which fields were picked.

Transaction → pick the fields (the flag decides) → hash (the sighash) → sign with the private key

**Why not sign everything, always?** Because several people sometimes build one transaction together. CoinJoin, PayJoin and crowdfunding all need a signature that stays valid while other people add their parts.

The hosts agreed this step is hard to picture. One idea from the call: make a short animation of it.

### 2. The sighash flags

**A student took question 2** and showed it on a real transaction: open a native SegWit payment on mempool.space, look at the witness, and the signature ends in `01`. That is SIGHASH_ALL.

| Flag | Byte | What the signature covers | What can still change |
|---|---|---|---|
| ALL | `01` | Every input and every output | Nothing. Used by almost every payment. |
| NONE | `02` | Every input, no outputs | Where the money goes. Rarely safe. |
| SINGLE | `03` | Every input, and the one output with the same position as this input | The other outputs |
| + ANYONECANPAY | `81` `82` `83` | Only this one input, plus the outputs as above | Other people can add inputs |

**When would you use ANYONECANPAY?** A second student gave the example of a shared payment: the output is fixed at 1 BTC to one person. One person signs in 0.4 BTC, another adds 0.6 BTC later, and the first signature is still valid. The transaction only works once the inputs add up. Crowdfunding works the same way.

### 3. Never reuse a nonce

**Every ECDSA signature needs a fresh secret number,** the nonce (number used once). If two signatures from the same key use the same nonce, anyone who sees both can work out the nonce with simple algebra, and from it the private key. A nonce that can be guessed is just as bad.

**It has happened.** Sony signed every PlayStation 3 game with the same nonce, and in 2010 hackers used that to recover the signing key. In 2013 a weak random number generator on Android let thieves empty bitcoin wallets.

Modern wallets do not roll dice for the nonce. They derive it from the private key and the message (RFC 6979), so the same message always gets the same nonce and two different messages never share one.

### 4. Why SegWit signs the amount

**Question 3.** An input points to an old output but does not say how much that output holds. Before SegWit the signature did not cover the amount either. A hardware wallet had to trust the computer about it, or be sent the whole previous transaction to check.

The trick this stops: a hacked computer says "this coin holds 1 BTC". The hardware wallet shows a normal fee and you approve. In reality the coin held 10 BTC, and the miner gets the other 9 as fee.

**With SegWit (BIP 143)** the amount is part of what you sign. If the computer lies about it, the signature does not match the real coin and every node rejects the transaction. A student summed it up: nobody receives more, the sender just loses coins to the fee.

### 5. Where the signature lives

| | Legacy input | SegWit input |
|---|---|---|
| Signature sits in | The scriptSig, inside the input | The witness, next to the transaction data |
| Counts toward the txid | Yes | No |
| Fee weight per byte | 4 | 1 |

**Why it matters:** a signature can be re-encoded without breaking it. In a legacy transaction that changed the txid, so a transaction that spent an unconfirmed one could be left pointing at nothing. This is transaction malleability. With the signature out of the txid the problem is gone, which is what Lightning needed.

### 6. How a hardware wallet signs

Computer builds the unsigned transaction → hardware wallet shows it, you approve, it signs → computer gets only the signature back → broadcast

Signing is a calculation that uses the key. Only the result leaves the device.

### 7. Exercise 1: decode the oldest kind of output

**Alex shared his screen for the exercises.** First, a P2PK output from an early block. He used the most famous one: the payment from Satoshi to Hal Finney in block 170.

```
41         # push the next 65 bytes
04ae1a...  # an uncompressed public key, 65 bytes
ac         # OP_CHECKSIG
```

**That is all of P2PK:** here is a public key, show a valid signature for it. The names are confusing at first, so write them down: the **scriptPubKey** is the locking script and sits in the output. The **scriptSig** is the unlocking script and sits in the input that spends it.

### 8. Exercise 2: run a P2PKH spend on the stack

**Script is a stack language:** last in, first out. The spender's two items go on first, then the locking script runs.

| Step | What runs | Stack afterwards (top on the right) |
|---|---|---|
| 1 | Push signature | sig |
| 2 | Push public key | sig, pubkey |
| 3 | OP_DUP | sig, pubkey, pubkey |
| 4 | OP_HASH160 | sig, pubkey, hash of pubkey |
| 5 | Push the hash from the output | sig, pubkey, hash, expected hash |
| 6 | OP_EQUALVERIFY | sig, pubkey (stops here if the hashes differ) |
| 7 | OP_CHECKSIG | true |

Steps 1 and 2 come from the spender. Steps 3 to 7 are the locking script that was waiting in the output. If the stack ends with true on top, the coin is spent.

### 9. Exercise 3: name the output type from its bytes

Alex took a recent transaction with two outputs and read each script.

```
00 14 <20 bytes>              # P2WPKH: witness version 0, push 20 bytes
76 a9 14 <20 bytes> 88 ac     # P2PKH
# 76 OP_DUP, a9 OP_HASH160, 14 push 20 bytes,
# 88 OP_EQUALVERIFY, ac OP_CHECKSIG
```

`14` is hexadecimal for 20, the length of a public key hash. P2WPKH is native SegWit, which the cohort reaches in a later week. Explorers show the same script as readable opcode names, so you do not need to memorise the bytes. It helps to have done it once by hand.

## Key takeaways

- **A signature covers what the sighash flag says it covers.** For a normal payment that is everything.
- **A nonce is used once.** Reuse it, or let someone guess it, and the private key is gone.
- **Script is small on purpose.** A handful of opcodes, one stack, and you can read any classic output by hand.

## Fact check

Small fixes to what was said live:

- **"A miner can change an output that is not signed."** Not only a miner. Anyone who sees the transaction before it confirms can change it, unless another input signs that output.
- **"On Android the nonces were not reused, only too easy to guess."** In the 2013 Android case the weak generator did produce repeats: the same value showed up in more than one signature, and that is how the keys were worked out. The figure of 51 BTC lost, mentioned on the call, was not verified.
- **"The Schnorr patent ran out years after Bitcoin started."** It expired in 2008, before Bitcoin launched. ECDSA was chosen because it was the standard with tested libraries. Schnorr signatures came to Bitcoin with Taproot in 2021 (BIP 340). They are simpler, but a reused nonce leaks the key there too.
- **The PlayStation hack.** Shown at a hacker conference in December 2010. Sony used one fixed nonce for every signature.
- **"In SegWit the signature is not part of the transaction."** It is part of the transaction and of the block. It is left out of the txid, and it gets the fee discount.
- **"Signing the amount fixed it."** Mostly. In 2020 hardware wallet makers found a way to play the fee trick across two transactions, so many devices again ask for the previous transactions as well.
- **"A compressed public key is about 34."** It is 33 bytes. An uncompressed one is 65.
- **"A scriptPubKey is an output, and so is a UTXO."** An output has two parts: an amount and a scriptPubKey. A UTXO is an output that has not been spent yet.
- **"The stack must end with exactly one item."** For old-style scripts the rule in the protocol is that the top item is true. "Exactly one item" is a stricter rule that nodes apply when relaying, and that SegWit scripts must follow.
- **"The BOSS Challenge is one month long."** The 2027 round is six weeks, 11 January to 19 February, and applications close on 31 December 2026.
- **Auto-transcript mix-ups:** "sick hash" is sighash, "nuns" and "nouns" are nonce, "segue" is SegWit, "script pop key" is scriptPubKey, "Czech signature" is OP_CHECKSIG.

## Word bank

| Word | Meaning |
|---|---|
| Sighash | The hash of the chosen parts of a transaction. It is what you actually sign. |
| Sighash flag | One byte at the end of a signature that says which parts were signed. |
| ANYONECANPAY | A flag that signs only your own input, so others can add theirs. |
| Nonce | A secret number used once per signature. |
| Witness | Where SegWit keeps signatures, outside the data that makes the txid. |
| Malleability | Changing a transaction's txid without changing what it does. |
| scriptPubKey | The locking script in an output. |
| scriptSig | The unlocking script in the input that spends it. |
| P2PK | Pay to public key: a public key and OP_CHECKSIG. |
| P2PKH | Pay to public key hash: the classic address starting with 1. |

## Test yourself

1. A normal payment's signature ends in 01. What does that byte mean?
2. You sign two different messages with the same key and the same nonce. What can someone who sees both signatures do?
3. Why does a SegWit signature commit to the amount of the coin being spent?
4. A locking script reads 41, then 65 bytes, then ac. What type of output is it?
5. In a P2PKH spend, which two items does the spender put on the stack?

<details>
<summary>Answers</summary>

1. SIGHASH_ALL: the signature covers every input and every output. The last byte of a signature is the sighash flag.
2. Work out your private key. Two signatures that share a nonce give away the nonce, and then the key.
3. So a hardware wallet cannot be lied to about how much it is spending. If the computer lies about the amount, the signature is invalid.
4. P2PK with an uncompressed public key. 41 pushes 65 bytes and ac is OP_CHECKSIG.
5. The signature and the public key. The locking script hashes the key, compares it and checks the signature.

</details>

## Resources shared

### The course

- [Week 5 lesson: Signing Transactions](https://bitcoindevs.xyz/decoding/transaction-signing) (The Bitcoin Dev Project): the sighash and its flags, the background for this week's six questions
- [Week 6 lesson: Scripts overview](https://bitcoindevs.xyz/decoding/overview): the stack, locking and unlocking scripts
- [Week 6 lesson: P2PK](https://bitcoindevs.xyz/decoding/p2pk): the oldest output type, decoded in exercise 1
- [Week 6 lesson: P2PKH](https://bitcoindevs.xyz/decoding/p2pkh): the script run step by step in exercise 2
- [Week 6 study guide and exercises](https://github.com/code-orange-dev/curriculum/tree/main/decoding-bitcoin/week-06) (Code Orange): the three exercises Alex walked through

### Reading

- [BIP 143](https://github.com/bitcoin/bips/blob/master/bip-0143.mediawiki) (Johnson Lau and Pieter Wuille): why a SegWit signature commits to the amount being spent
- [BIP 141: Segregated Witness](https://github.com/bitcoin/bips/blob/master/bip-0141.mediawiki) (Eric Lombrozo, Johnson Lau and Pieter Wuille): moves signatures to the witness and fixes transaction malleability
- [BIP 340: Schnorr signatures](https://github.com/bitcoin/bips/blob/master/bip-0340.mediawiki) (Pieter Wuille, Jonas Nick and Tim Ruffing): the signature scheme Taproot added next to ECDSA
- [RFC 6979](https://www.rfc-editor.org/rfc/rfc6979) (Thomas Pornin, 2013): derive the nonce from the key and the message, so a bad random number generator cannot repeat it
- [Android security vulnerability alert](https://bitcoin.org/en/alert/2013-08-11-android) (bitcoin.org, 2013): the weak random number generator that put Android wallets at risk

### Tools

- [The first Bitcoin payment, block 170](https://mempool.space/tx/f4184fc596403b9d638783cf57adfe4c75c605f6356fbc91338530e9831e9e16): Satoshi to Hal Finney, two P2PK outputs, used in exercise 1
- [mempool.space](https://mempool.space): open any transaction and read its scripts and witness
- [BOSS Challenge](https://bosschallenge.xyz) (Chaincode Labs): six weeks of bitcoin open-source challenges, 11 January to 19 February 2027; applications close 31 December 2026
- [Saving Satoshi](https://savingsatoshi.com): a free coding game about how bitcoin works; a past participant called it the first step before BOSS

### Code Orange

- [Student dashboard](https://codeorange.dev/decoding-bitcoin/me): your question for next week and the TIL card
- [Weekly plan](https://codeorange.dev/decoding-bitcoin/curriculum): all 10 weeks
- [Last week's notes](2026-12-14-decoding-bitcoin-week-5.md): fees, coin selection, RBF and a regtest lab

Also on the call: several students are applying to the 2027 BOSS Challenge and compared notes on Saving Satoshi. The closing chat compared Bitcoin with Ethereum: coins (UTXOs) and a small Script language on one side, accounts and a general-purpose virtual machine on the other. keypleb reminded everyone that community members can ask Code Orange for a reference letter when they apply for grants.

## Next sessions

- **Agentic Engineering, in person:** Tuesday 22 December, 5pm UTC+8 at Bitcoin House Bali.
- **Bitcoin Reading Club, the Bitcoin whitepaper:** Wednesday 23 December, 11:00 UTC on Discord.
- **Decoding Bitcoin week 7, P2SH and multisig:** Monday 28 December, 11:00 UTC (7pm UTC+8) on Discord. Bring your answer to your week 6 question on Script.

## Join the cohort: it's not too late

Decoding Bitcoin is free, runs every Monday on Discord, and you can join at any time. Sign up in 30 seconds, catch up with the recaps and come to the next session.

**[Register free →](https://codeorange.dev/decoding-bitcoin#signup)**

---
Notes by Code Orange Dev School. Free to share and reuse (CC0). Join us on [Discord](https://codeorange.dev).
