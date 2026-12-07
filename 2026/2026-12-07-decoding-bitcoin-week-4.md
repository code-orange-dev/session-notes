# Decoding Bitcoin Week 4: Inside a Transaction, Byte by Byte

**Date:** Monday 7 December 2026, 11:00 UTC (7pm UTC+8)  
**Where:** Code Orange Dev School Discord  
**Hosts:** keypleb, Alex and Razor  
**Series:** Decoding Bitcoin, a free 10-week study cohort (every Monday until 18 January 2027)  
**Read on the website (with 6 mini-games and 7 badges):** https://codeorange.dev/session-notes/2026-12-07-decoding-bitcoin-week-4

[![Watch the recording: Decoding Bitcoin week 4](img/2026-12-07-decoding-bitcoin-week-4.jpg)](https://www.youtube.com/watch?v=fTcYIM-K1O8)

▶ **[Watch the full recording on YouTube](https://www.youtube.com/watch?v=fTcYIM-K1O8)** (about 82 min)

> **TL;DR**
> - Bitcoin writes most numbers **little-endian**: smallest byte first. Explorers also show txids byte-reversed. Flip pairs of hex characters, not single characters.
> - **SegWit** moved signatures into a separate witness that the txid does not cover, so nobody can change a txid before it confirms. That is *malleability*, and it is not the same as forging a signature.
> - **nLockTime** says "not before this block or time". Pre-sign a locked payment to your family, keep moving the coins while you are alive, and you have a dead man's switch.
> - Fee = fee rate × vsize. Our real example: 139 vB at 0.94 sat/vB = 131 sats. In 2016 someone mixed up the boxes and paid **291 BTC** in fees. There is no fee field to save you.

<details>
<summary>Jump to a chapter (timings from the transcript, may be slightly off)</summary>

- [00:00](https://www.youtube.com/watch?v=fTcYIM-K1O8&t=0s) Welcome and the plan: six questions, three exercises
- [02:48](https://www.youtube.com/watch?v=fTcYIM-K1O8&t=168s) Fedimint and ecash: coming to the Privacy Track on 15 December
- [05:28](https://www.youtube.com/watch?v=fTcYIM-K1O8&t=328s) Why we are here: from study group to a Bitcoin job
- [07:50](https://www.youtube.com/watch?v=fTcYIM-K1O8&t=470s) Q1: what is little-endian?
- [10:24](https://www.youtube.com/watch?v=fTcYIM-K1O8&t=624s) Why should a developer care about byte order?
- [12:37](https://www.youtube.com/watch?v=fTcYIM-K1O8&t=757s) Why little-endian at all? Networks, chips and the even/odd trick
- [14:49](https://www.youtube.com/watch?v=fTcYIM-K1O8&t=889s) Razor: a txid is just bytes, not a number
- [15:35](https://www.youtube.com/watch?v=fTcYIM-K1O8&t=935s) Q2: CompactSize, the counter that grows
- [17:39](https://www.youtube.com/watch?v=fTcYIM-K1O8&t=1059s) Four bytes for a version number?
- [20:00](https://www.youtube.com/watch?v=fTcYIM-K1O8&t=1200s) Q3: what SegWit moved into the witness
- [23:17](https://www.youtube.com/watch?v=fTcYIM-K1O8&t=1397s) Other upgrades like SegWit: soft forks, quantum, covenants
- [28:54](https://www.youtube.com/watch?v=fTcYIM-K1O8&t=1734s) Razor: malleability vs forgeability
- [30:03](https://www.youtube.com/watch?v=fTcYIM-K1O8&t=1803s) Q4: nLockTime, CLTV and CSV
- [35:23](https://www.youtube.com/watch?v=fTcYIM-K1O8&t=2123s) A dead man's switch for inheritance
- [40:10](https://www.youtube.com/watch?v=fTcYIM-K1O8&t=2410s) Q5: the SegWit marker and flag bytes
- [43:05](https://www.youtube.com/watch?v=fTcYIM-K1O8&t=2585s) Razor's puzzle: how is this a soft fork?
- [52:49](https://www.youtube.com/watch?v=fTcYIM-K1O8&t=3169s) Q6: txid vs wtxid
- [55:44](https://www.youtube.com/watch?v=fTcYIM-K1O8&t=3344s) Exercise 1: fee and fee rate of a real transaction
- [1:00:38](https://www.youtube.com/watch?v=fTcYIM-K1O8&t=3638s) Exercise 2: vsize, and why wallets suggest high fees
- [1:03:06](https://www.youtube.com/watch?v=fTcYIM-K1O8&t=3786s) How to turn sat/vB into a fee
- [1:10:29](https://www.youtube.com/watch?v=fTcYIM-K1O8&t=4229s) Exercise 3: the fee market changes all day
- [1:12:14](https://www.youtube.com/watch?v=fTcYIM-K1O8&t=4334s) The 291 BTC fee mistake of 2016
- [1:16:47](https://www.youtube.com/watch?v=fTcYIM-K1O8&t=4607s) Next: quantum and Bitcoin on Wednesday
- [1:19:15](https://www.youtube.com/watch?v=fTcYIM-K1O8&t=4755s) Share one thing you learned: TIL

</details>

## New here?

A Bitcoin transaction is just a row of bytes with no field names: software knows what each byte means from its position. Hex writes each byte as two characters (`00` to `ff`). This week six students each explained one rule for reading those bytes, and Alex worked through the fee exercises on screen.

## Before next Monday

- [ ] Check your dashboard for your week 4 discussion question and prepare to explain it in your own words. [Open my dashboard](https://codeorange.dev/decoding-bitcoin/me)
- [ ] Read the week 4 lessons on Decoding Bitcoin: [Creating a Transaction](https://bitcoindevs.xyz/decoding/transaction-creation) and [Fee Calculation](https://bitcoindevs.xyz/decoding/fee-calculation).
- [ ] Do the three fee exercises yourself: fee and fee rate of a real transaction on [mempool.space](https://mempool.space), estimate the vsize of a 1-input, 2-output P2WPKH payment, and check the fee estimates twice in one day.
- [ ] Post one "TIL" (today I learned) from the new card on your [dashboard](https://codeorange.dev/decoding-bitcoin/me). Tag @CodeOrangeDevs.
- [ ] Do the [weekly check](https://codeorange.dev/decoding-bitcoin/check): five questions, two minutes.

## Play it

The website version has six mini-games: read three real fields backwards (version, amount, locktime), encode counts as CompactSize, decide whether an attack is malleable, forged or just broken, keep control of a dead man's switch for three years, be the parser that spots a SegWit transaction, and set the change so you don't repeat the 291 BTC mistake. Plus a 6-question quiz. https://codeorange.dev/session-notes/2026-12-07-decoding-bitcoin-week-4

## Highlights

### 1. Little-endian: Bitcoin writes numbers backwards

- Humans write the biggest part first (big-endian). Little-endian puts the **smallest byte first**. Version 2 is written `02 00 00 00`.
- **Where it trips you up:** the txid in an explorer is the raw hash byte-reversed. Swap *pairs* of hex characters, never single characters.
- **Why?** Networks (TCP/IP) send numbers big-endian; most chips, including the x86 ones Satoshi wrote for, store them little-endian. A chip can check if a little-endian number is even by reading just the first byte. Razor's point: a txid isn't even a number, so the real answer is "because Satoshi's code did".

### 2. CompactSize: a counter that grows

| Value | Written as | Total |
|---|---|---|
| 0 to 252 | the value itself (`05`) | 1 byte |
| 253 to 65,535 | `fd` + 2 bytes (`300` → `fd 2c 01`) | 3 bytes |
| up to ~4.3 billion | `fe` + 4 bytes (`70,000` → `fe 70 11 01 00`) | 5 bytes |
| bigger | `ff` + 8 bytes | 9 bytes |

No field names means every list needs a count first. Most transactions have a few inputs and outputs, so one byte covers almost all of them. The version, by contrast, is a fixed 4 bytes: room for 4.3 billion versions, of which we use 3. Protocol designers leave room for future upgrades.

### 3. SegWit: malleable is not forged

- Legacy transactions keep the signature in the input (scriptSig), and the txid hashes everything. A signature can be tweaked into another valid one, so anyone relaying it could change the txid before it confirms.
- SegWit (2017) moved signatures into the **witness**, which the txid doesn't cover. That made chains of unconfirmed transactions safe, which Lightning needed.
- **Razor's distinction:** forgeability (a valid signature without the key) would break Bitcoin. Malleability only changes bytes and txid; the money still goes to the same place.
- Upgrades that could come the same way, as soft forks: quantum-resistant signatures, covenants, SIGHASH_ANYPREVOUT, cross-input signature aggregation. Quantum gets its own session on Wednesday.

### 4. nLockTime and a dead man's switch

| | On the transaction | On the coin (script) |
|---|---|---|
| **Absolute** | nLockTime: not before block X or date Y | CLTV (OP_CHECKLOCKTIMEVERIFY) |
| **Relative** | nSequence: not until N blocks after the coin confirmed | CSV (OP_CHECKSEQUENCEVERIFY) |

nLockTime below 500,000,000 is a block height, above is Unix time. **The dead man's switch:** sign a transaction to your family locked two years ahead. While you are alive, move your coins before that date (which kills the old transaction) and sign a fresh one. Signing a newer one alone does *not* cancel the old one. The real-world version is [Liana](https://wizardsardine.com/liana/): a recovery key that only works after a period of no activity.

### 5. Marker, flag, and a soft fork puzzle

After the 4-byte version, a SegWit transaction has a **marker** `00` and a **flag** `01`. In a legacy transaction that spot is the input count, and zero inputs makes no sense, so a parser that sees `00` knows it's SegWit. Razor asked: if "zero inputs" used to be invalid, isn't this a hard fork? Answer: old nodes never see these bytes (BIP 144: upgraded nodes send them the transaction without marker, flag and witness), and to old nodes a SegWit output looks like "anyone can spend", so the stripped version is valid. Old and new nodes see the same chain in slightly different bytes, without contradiction.

### 6. txid and wtxid

Both are a double SHA-256 of the transaction. The **txid** skips marker, flag and witness; the **wtxid** includes them. For a legacy transaction they are the same.

### 7. The exercises: fees, and a 291 BTC mistake

- Alex decoded a fresh mempool transaction: 1 input, 2 outputs, **220 bytes but 139 vB**. Fee 131 sats at 0.94 sat/vB (139 × 0.94 ≈ 131). Counting all 220 bytes would be about 206 sats: the SegWit discount.
- **fee = fee rate × vsize.** At 2 sat/vB, a 139 vB payment costs 278 sats. Alex checks mempool.space's medium priority and types it in, because wallets often suggest more.
- Fee estimates changed during the call itself: the mempool is live traffic.
- **The record:** on 26 April 2016 someone paid **291.24 BTC** (about $137,000) to send a few dollars, probably by swapping the amount and fee boxes. The fee is just inputs minus outputs, so BitClub's pool got it all; it offered to return it, then gave half to the Bitcoin Foundation. No protocol upgrade can fix this. Only wallets can stop you.

### 8. Share one thing you learned

Alex asked everyone to post one thing they learned after each session. His: a UTXO is always spent whole, and the rest comes back as change. The student dashboard now has a **TIL card**: write one sentence and post it to X or copy it for Nostr in one tap.

## Key takeaways

- **Read bytes backwards.** Most numbers in a transaction, and every txid in an explorer, are byte-reversed. Flip pairs, not characters.
- **The txid ignores the witness.** That stopped malleability and made Lightning safe.
- **Timelocks say "not before".** A pre-signed locked transaction only stays harmless if you move the coins before its date.
- **Fee = rate × vsize, and you set it.** Double-check your change output. Nobody can undo a fee.

## Questions from the call, answered

- **When would a developer need little-endian?** Any time you parse or build raw transactions. Forget to reverse a txid and your code looks for a transaction that doesn't exist.
- **Does the version need 4 bytes?** No, it's spare room. Version 1 is the original, 2 enables relative timelocks (BIP 68), 3 marks TRUC transactions, relayed with stricter rules and designed with Lightning in mind.
- **Is nLockTime set automatically?** Usually: Bitcoin Core and many wallets set it to the current block height ("anti fee sniping"). Some wallets, like Sparrow, let you set it yourself.
- **How can I try a dead man's switch?** Create and sign a transaction with a future locktime (Sparrow or Bitcoin Core, on testnet or signet first) and keep it safe. Or use Liana.
- **Does my wallet keep the extra fee?** No, the whole fee goes to the miner. Exchanges may charge their own withdrawal fees on top.

## Fact check

- **"Little Indian"** in the auto-transcript is *little-endian* (the name comes from Gulliver's Travels and which end of an egg to crack).
- **"You can broadcast a time-locked transaction, it just won't confirm."** Nodes reject it as non-final before its locktime. You hold it and broadcast later. nLockTime is only enforced if at least one input's nSequence is below the maximum.
- **"The flag is the SegWit version."** No: the flag is always `01` today. SegWit versions (v0, v1 Taproot) are the first byte of each output's locking script.
- **"An old node rejects a block with SegWit transactions."** It accepts it; that's why SegWit is a soft fork. Old nodes see witness-stripped transactions and SegWit outputs as anyone-can-spend. Upgraded nodes and miners enforce the witness rules, and the witness is committed in the coinbase, so the block hash is the same for everyone.
- **"SegWit makes the same signature, so old nodes can check it."** No: SegWit signs a different message (BIP 143). Old nodes don't check SegWit signatures at all.
- **The 291 BTC fee.** Checked: 291.24 BTC, 26 April 2016, block 409,008, mined by BitClub. The record in bitcoin terms; in dollars, Paxos paid more by mistake in 2023 (about 19.8 BTC). Bitcoin Core's wallet now refuses fees above 0.1 BTC by default.
- **Fees below 1 sat/vB** are possible since Bitcoin Core 29.1 lowered the default minimum relay fee to 0.1 sat/vB. Not every node follows it yet.
- **"Feddy federation" / "eCache"** = Fedimint and ecash.

## Word bank

- **Little-endian:** smallest byte first.
- **CompactSize (varint):** a count that grows from 1 to 3, 5 or 9 bytes.
- **Witness:** where SegWit keeps signatures. Not covered by the txid.
- **Malleability:** changing a transaction's bytes (and txid) without changing what it does.
- **nLockTime:** "not valid before block X or time Y".
- **CLTV / CSV:** script locks: until a block or time, or for N blocks after confirming.
- **Marker and flag:** `00 01` after the version: "this is SegWit".
- **wtxid:** hash of the whole transaction, witness included.
- **vsize:** size as fees count it; witness bytes count a quarter.
- **Soft fork:** a rule change where old nodes still accept everything new nodes accept.

## Test yourself

1. A field holds `02 00 00 00`, little-endian. What number is it?
2. A transaction has 300 outputs. How is the output count written?
3. Someone swaps a legacy transaction's signature for another valid one before it confirms. What happens?
4. Why doesn't SegWit's witness change the txid?
5. Your transaction's nLockTime is 100 blocks away. What happens if you broadcast it now?
6. A transaction is 139 vB and you pay 2 sat/vB. What is the fee?

<details>
<summary>Answers</summary>

1. 2. Read it backwards: 00 00 00 02.
2. `fd 2c 01`: the fd prefix, then 300 (0x012c) as 2 little-endian bytes.
3. The txid changes, but the payment still goes to the same place. Malleability, not theft.
4. The txid is computed without marker, flag and witness.
5. Nodes reject it as not final yet. Keep it and broadcast it later.
6. 278 sats.

</details>

## Resources shared

### The course

- [Week 3 lesson: Compact Size](https://bitcoindevs.xyz/decoding/compact-size) (The Bitcoin Dev Project): one byte for small counts, fd/fe/ff for bigger ones
- [Week 3 lesson: Marker and Flag](https://bitcoindevs.xyz/decoding/marker-flag) (The Bitcoin Dev Project): how a parser spots SegWit
- [Week 3 lesson: Version](https://bitcoindevs.xyz/decoding/version) (The Bitcoin Dev Project): why 4 bytes, and what versions 1, 2 and 3 mean
- [Tool: Transaction Decoder](https://bitcoindevs.xyz/decoding/transaction-decoder) (The Bitcoin Dev Project): used for exercise 1
- [Week 4 lesson: Fee Calculation](https://bitcoindevs.xyz/decoding/fee-calculation) (The Bitcoin Dev Project): homework for next Monday
- [Week 4 lesson: Creating a Transaction](https://bitcoindevs.xyz/decoding/transaction-creation) (The Bitcoin Dev Project): homework for next Monday

### Reading

- [BIP 141: Segregated Witness](https://github.com/bitcoin/bips/blob/master/bip-0141.mediawiki): witness, weight, txid vs wtxid
- [BIP 144: SegWit peer services](https://github.com/bitcoin/bips/blob/master/bip-0144.mediawiki): marker and flag, and witness-stripped relay to old nodes
- [BIP 65: OP_CHECKLOCKTIMEVERIFY](https://github.com/bitcoin/bips/blob/master/bip-0065.mediawiki) (Peter Todd): absolute script timelocks
- [BIP 112: OP_CHECKSEQUENCEVERIFY](https://github.com/bitcoin/bips/blob/master/bip-0112.mediawiki): relative script timelocks (with BIP 68)
- [Lost $136,000 in bitcoin? This mining pool is looking for you](https://www.coindesk.com/markets/2016/04/27/lost-136000-in-bitcoin-this-mining-pool-is-looking-for-you) (CoinDesk, 2016): the 291 BTC fee
- [Bitcoin Core 29.1 release notes](https://bitcoincore.org/en/releases/29.1/): the 0.1 sat/vB minimum relay fee

### Tools and wallets

- [mempool.space](https://mempool.space): fee estimates, vsize and the live mempool
- [Liana](https://wizardsardine.com/liana/) (Wizardsardine): timelocked recovery, the practical dead man's switch
- [Sparrow Wallet](https://sparrowwallet.com): fee slider with live total

### What comes next

- [Fedimint](https://fedimint.org): the Privacy Track topic on 15 December
- [BOSS Challenge: apply](https://tally.so/r/X5589O?referrer=codeorange) (Chaincode Labs): 11 January to 19 February 2027, apply by 31 December

### Code Orange

- [Student dashboard](https://codeorange.dev/decoding-bitcoin/me): now with the TIL card
- [Weekly plan](https://codeorange.dev/decoding-bitcoin/curriculum): all 10 weeks
- [Privacy Track](https://codeorange.dev/privacy-track): Fedimint and ecash on 15 December

## Next sessions

- **Sovereign Bitcoiner Workshop: quantum and Bitcoin,** with Razor: Wednesday 9 December on Discord.
- **Decoding Bitcoin week 5, signing and the transaction exercises:** Monday 14 December, 7pm UTC+8 on Discord. Bring your answer to your week 4 question.
- **Privacy Track, Fedimint and ecash:** Tuesday 15 December, 07:00 UTC. https://codeorange.dev/privacy-track

## Join the cohort: it's not too late

Decoding Bitcoin is free, runs every Monday on Discord, and you can join at any time. Sign up in 30 seconds, catch up with the recaps and come to the next session.

**[Register free →](https://codeorange.dev/decoding-bitcoin#signup)**

---
Notes by Code Orange Dev School. Free to share and reuse (CC0). Join us on [Discord](https://codeorange.dev).
