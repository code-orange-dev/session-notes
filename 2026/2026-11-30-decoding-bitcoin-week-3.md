# Decoding Bitcoin Week 3: How a Transaction Lives

**Date:** Monday 30 November 2026, 11:00 UTC (7pm UTC+8)  
**Where:** Code Orange Dev School Discord  
**Hosts:** keypleb and Alex  
**Series:** Decoding Bitcoin, a free 10-week study cohort (every Monday until 18 January 2027)  
**Read on the website (with 4 mini-games and 6 badges):** https://codeorange.dev/session-notes/2026-11-30-decoding-bitcoin-week-3

[![Watch the recording: Decoding Bitcoin week 3](img/2026-11-30-decoding-bitcoin-week-3.jpg)](https://www.youtube.com/watch?v=uO9IdDEhZf8)

▶ **[Watch the full recording on YouTube](https://www.youtube.com/watch?v=uO9IdDEhZf8)** (about 90 min)

> **TL;DR**
> - A payment's life: your wallet builds and signs it, nodes check it and pass it on, it waits in the mempool, a miner puts it in a block. One block is one confirmation; big payments wait for more.
> - There is no single mempool. Every node keeps its own waiting room, and invalid transactions (bad signature, coins already spent) never get in.
> - There is no fee field. The fee is whatever is left: inputs minus outputs. Forget the change output and the miner keeps it.
> - Hands-on: a minimum-fee payment sent live, the Reorg Calculator, and a raw transaction taken apart in the Transaction Decoder. Next week goes down to the bytes.

## Before next Monday

- [ ] Check your dashboard for your week 3 discussion question and prepare to explain it in your own words. [Open my dashboard](https://codeorange.dev/decoding-bitcoin/me)
- [ ] Read the week 3 lessons on Decoding Bitcoin: [Compact Size](https://bitcoindevs.xyz/decoding/compact-size), [Transaction Structure](https://bitcoindevs.xyz/decoding/transaction-structure) (second read: every field), [Version](https://bitcoindevs.xyz/decoding/version) and [Marker and Flag](https://bitcoindevs.xyz/decoding/marker-flag).
- [ ] Paste a raw transaction into the [Transaction Decoder](https://bitcoindevs.xyz/decoding/transaction-decoder) and label every field. Get the hex from the mempool.space API: `/api/tx/<txid>/hex`.
- [ ] Take a txid, reverse its byte order, and check on [mempool.space](https://mempool.space) that it is the same transaction.
- [ ] Find one legacy and one segwit transaction. Compare their size and weight and explain the difference.
- [ ] Do the [weekly check](https://codeorange.dev/decoding-bitcoin/check): five questions, two minutes.

## Play it

The website version has four mini-games: set your change and watch where the fee goes (and what happens if you forget the change), be a node and decide which seven transactions get into your mempool, check how safe a payment is after 1, 3 and 6 confirmations with the whitepaper's reorg formula, and flip a txid byte by byte. Plus a homework checklist and a 4-question quiz. https://codeorange.dev/session-notes/2026-11-30-decoding-bitcoin-week-3

## Highlights

Round two of the discussion: everyone answered the six week 2 questions around the table, Socratic seminar style. Then Alex shared the screen and we did the week 3 exercises together.

### 1. The life of a payment

- **The wallet builds it.** Each coin you hold is a UTXO, like a banknote. To pay 0.5 BTC from a 1 BTC UTXO you spend the whole note: 0.5 to the receiver, a small fee to the miner, the rest back to you as change. Sign, broadcast.
- **The network checks it.** Nodes verify signatures and that the coins are unspent, keep it in their mempool and relay it. A miner's block gives it one confirmation; six is the old rule of thumb for "really final".
- **There is no fee field.** Fee = sum of inputs minus sum of outputs. Build a transaction by hand and forget the change output, and the miner keeps it. Modern wallets add change automatically and warn about big fees.

  ![The life of a payment](img/2026-11-30-payment-lifecycle.svg)

### 2. No single mempool

- **Every node keeps its own waiting room**, with its own size limit and minimum fee. Transactions reach nodes at different times, so mempools are similar but never identical.
- **What about failed transactions?** Invalid ones (bad signature, coins already spent, outputs bigger than inputs) are rejected on arrival and never relayed, so no explorer shows them. Two valid transactions spending the same coin can sit in different nodes' mempools; the next block settles which one counts.
- **A low fee doesn't make a transaction invalid.** It just waits. If mempools fill up, nodes may drop it, and the coins stay in your wallet. You can also bump it with a higher fee (replace-by-fee).
- **Live demo:** keypleb sent a payment with the lowest fee the wallet allowed and watched it sit at the back of the queue on mempool.space, paying about two cents. With a near-empty mempool it was still expected to confirm.

> "The mempool is temporary. It's not a confirmation." (from the discussion on double spends)

### 3. Reorgs, and why merchants wait

- **A reorg:** two miners find a block at almost the same time, the network briefly has two tips, and when the next block lands everyone switches to the chain with the most work. Shown live on Fork Observer.
- **You sold your car and the block got replaced. Is the money gone?** No. Your transaction goes back to the mempool and confirms again. The risk is a buyer who also signed a conflicting payment and gets that one mined instead.
- **The Reorg Calculator:** an attacker with 50% of the hashrate always wins eventually. At 10%, the chance of reversing a payment drops from about 20% after one block to about 0.02% after six.

  ![A short chain split](img/2026-11-30-reorg.svg)

### 4. Why change gets a new output

No accounts, nothing partly spent: you spend whole UTXOs and new ones are created, change included. Wallets send change to a fresh address for privacy. Sending it back to the same address is allowed; it still creates a new UTXO, it just makes you easier to track.

### 5. Inside a transaction

- **In order:** version (4 bytes), marker + flag (segwit only), input count, inputs (previous txid, output index, scriptSig, sequence), output count, outputs (amount, locking script), witness (segwit only), locktime (4 bytes).
- **An input points to an earlier output** by txid and index. Your spending is someone else's earlier income. Nodes check it exists, is unspent, and that your signature unlocks it.

### 6. The exercises, live

- **Decode a raw transaction:** one input, two outputs, version 2, locktime 0. Safety tip: anyone holding a signed transaction can broadcast it, so be careful which websites you paste unsent ones into. Air-gapped hardware wallets pass transactions by microSD or QR instead.
- **Flip the txid:** explorers show txids byte-reversed compared with the raw transaction (little-endian). Flip pairs of hex characters, not single characters.
- **Legacy vs segwit:** witness bytes count four times less toward block weight, so the same 1-in, 2-out payment is about 226 vbytes as legacy and about 141 as native segwit. Lower size, lower fee.

### 7. The deep end: the BOSS Challenge

The BOSS Challenge by Chaincode Labs runs from 11 January to 19 February 2027. Applications close on 31 December, and the first gate is Saving Satoshi. Code Orange is a partner and will help you through it. **[Apply for the BOSS Challenge](https://tally.so/r/X5589O?referrer=codeorange)**

## Key takeaways

- **Everyone checks everything.** Every node validates every transaction before it enters its own mempool. Invalid ones never get in.
- **The fee is what's left over.** Inputs minus outputs. Your wallet adds change so the miner doesn't keep it.
- **Confirmations are a sliding scale.** One block is good, more is safer, and how many you need depends on how much is at stake.

## Test yourself

1. Where is the fee in a Bitcoin transaction?
2. A transaction with a bad signature is broadcast. What happens?
3. Why is there no single mempool that everyone shares?
4. Your payment is in a block that gets replaced in a reorg. What usually happens?

<details>
<summary>Answers</summary>

1. Nowhere: it's the inputs minus the outputs. That's why a forgotten change output turns into a huge fee.
2. Nodes reject it straight away and don't pass it on. Invalid transactions never get into a mempool.
3. Every node keeps its own, and transactions reach nodes at different times. Each has its own size limit and minimum fee.
4. It goes back to the mempool and is mined in a later block. The danger is only a conflicting double spend that wins instead.

</details>

## Resources shared

### The course

- [Week 2 lesson: Transaction Lifecycle](https://bitcoindevs.xyz/decoding/transaction-lifecycle) (The Bitcoin Dev Project): from wallet to mempool to block
- [Transaction Structure](https://bitcoindevs.xyz/decoding/transaction-structure) (The Bitcoin Dev Project): every field in order, with the format of each
- [Tool: Transaction Decoder](https://bitcoindevs.xyz/decoding/transaction-decoder) (The Bitcoin Dev Project): paste raw hex and see every field
- [Tool: Reorg Calculator](https://bitcoindevs.xyz/decoding/reorg-calculator) (The Bitcoin Dev Project): odds an attacker rewrites a payment after N confirmations
- [Week 3 lesson: Compact Size](https://bitcoindevs.xyz/decoding/compact-size) (The Bitcoin Dev Project): homework for next Monday

### Reading

- [Bitcoin whitepaper, section 11: Calculations](https://bitcoin.org/bitcoin.pdf) (Satoshi Nakamoto, 2008): the maths behind the Reorg Calculator

### Tools

- [mempool.space](https://mempool.space): watch the mempool, fee rates and blocks live
- [mempool.space API: raw transaction hex](https://mempool.space/docs/api/rest#get-transaction-hex): `GET /api/tx/<txid>/hex`
- [Fork Observer](https://fork.observer) (0xB10C): watch stale blocks and short chain splits as they happen
- [Blockstream Explorer](https://blockstream.info): a second block explorer

### What comes next

- [BOSS Challenge: apply](https://tally.so/r/X5589O?referrer=codeorange) (Chaincode Labs): 11 January to 19 February 2027, apply by 31 December
- [Saving Satoshi](https://savingsatoshi.com) (Chaincode Labs): story-driven coding challenges, the first step into BOSS

### Code Orange

- [Weekly plan](https://codeorange.dev/decoding-bitcoin/curriculum): all 10 weeks: lessons, questions and exercises. Now with a light mode
- [Privacy Track](https://codeorange.dev/privacy-track): silent payments continue on Tuesday 1 December

## Next sessions

- **Privacy Track, silent payments:** Tuesday 1 December, 07:00 UTC on Discord. https://codeorange.dev/privacy-track
- **Decoding Bitcoin week 4, building a transaction and paying the fee:** Monday 7 December, 7pm UTC+8 on Discord. Bring your answer to your week 3 question.

## Join the cohort: it's not too late

Decoding Bitcoin is free, runs every Monday on Discord, and you can join at any time. Sign up in 30 seconds, catch up with the recaps and come to the next session.

**[Register free →](https://codeorange.dev/decoding-bitcoin#signup)**

---
Notes by Code Orange Dev School. Free to share and reuse (CC0). Join us on [Discord](https://codeorange.dev).
