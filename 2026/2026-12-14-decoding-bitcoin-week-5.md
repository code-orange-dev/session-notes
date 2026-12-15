# Decoding Bitcoin Week 5: Fees, Coin Selection, RBF and a Regtest Lab

**Date:** Monday 14 December 2026, 11:00 UTC (7pm UTC+8)  
**Where:** Code Orange Dev School Discord  
**Hosts:** keypleb and Alex  
**Series:** Decoding Bitcoin, a free 10-week study cohort (every Monday until 18 January 2027)  
**Read on the website:** https://codeorange.dev/session-notes/2026-12-14-decoding-bitcoin-week-5

[![Watch the recording: Decoding Bitcoin week 5](img/2026-12-14-decoding-bitcoin-week-5.jpg)](https://www.youtube.com/watch?v=bwoP5_TqHLY)

▶ **[Watch the full recording on YouTube](https://www.youtube.com/watch?v=bwoP5_TqHLY)** (about 79 min)

> **TL;DR**
> - A transaction has **no fee field**. The fee is inputs minus outputs, so a missing change output becomes the miner's tip.
> - Fees are paid per **virtual byte**: normal bytes weigh 4, witness bytes weigh 1, and vbytes = weight / 4. That is the SegWit discount.
> - Your wallet picks which coins (UTXOs) to spend. Pick badly and you overpay, or you link coins you wanted to keep apart. **Label your coins and use coin control.**
> - Stuck payment? The **sender** can replace it with a higher fee (RBF). The **receiver** can spend it with a high-fee child (CPFP). We did an RBF live in Sparrow and watched mempool.space mark the old one as replaced.

<details>
<summary>Jump to a chapter (timings from the transcript, may be slightly off)</summary>

- [00:00](https://www.youtube.com/watch?v=bwoP5_TqHLY&t=0s) Q1: where is the fee? Inputs minus outputs
- [01:53](https://www.youtube.com/watch?v=bwoP5_TqHLY&t=113s) The 291 BTC fee, and do miners ever give one back?
- [05:45](https://www.youtube.com/watch?v=bwoP5_TqHLY&t=345s) Q2: weight units and virtual bytes
- [07:51](https://www.youtube.com/watch?v=bwoP5_TqHLY&t=471s) Why witness bytes get a discount
- [09:01](https://www.youtube.com/watch?v=bwoP5_TqHLY&t=541s) Can a node delete old witness data?
- [12:17](https://www.youtube.com/watch?v=bwoP5_TqHLY&t=737s) SegWit as a soft fork: more room per block
- [14:15](https://www.youtube.com/watch?v=bwoP5_TqHLY&t=855s) The plan for today
- [16:08](https://www.youtube.com/watch?v=bwoP5_TqHLY&t=968s) Q3: how a wallet picks UTXOs
- [18:32](https://www.youtube.com/watch?v=bwoP5_TqHLY&t=1112s) Sparrow demo: choosing your own coins
- [19:50](https://www.youtube.com/watch?v=bwoP5_TqHLY&t=1190s) What goes wrong: many small coins, high fees
- [20:59](https://www.youtube.com/watch?v=bwoP5_TqHLY&t=1259s) Dust attacks: a few sats that link your coins
- [22:33](https://www.youtube.com/watch?v=bwoP5_TqHLY&t=1353s) Address poisoning: the test payment trap
- [26:00](https://www.youtube.com/watch?v=bwoP5_TqHLY&t=1560s) One wallet, many addresses, many UTXOs
- [32:15](https://www.youtube.com/watch?v=bwoP5_TqHLY&t=1935s) Labels: keep KYC and non-KYC coins apart
- [33:48](https://www.youtube.com/watch?v=bwoP5_TqHLY&t=2028s) Andy: a second account in Sparrow
- [36:13](https://www.youtube.com/watch?v=bwoP5_TqHLY&t=2173s) Is an account real? Derivation paths
- [38:52](https://www.youtube.com/watch?v=bwoP5_TqHLY&t=2332s) Self Custody Academy
- [40:37](https://www.youtube.com/watch?v=bwoP5_TqHLY&t=2437s) Sparrow flags a possible dust attack
- [42:50](https://www.youtube.com/watch?v=bwoP5_TqHLY&t=2570s) Q4: what is dust, and why nodes don't relay it
- [45:40](https://www.youtube.com/watch?v=bwoP5_TqHLY&t=2740s) Q5: RBF and CPFP
- [49:01](https://www.youtube.com/watch?v=bwoP5_TqHLY&t=2941s) Who can bump the fee: sender or receiver?
- [52:52](https://www.youtube.com/watch?v=bwoP5_TqHLY&t=3172s) Live: bumping a fee with RBF in Sparrow
- [55:35](https://www.youtube.com/watch?v=bwoP5_TqHLY&t=3335s) How does the mempool know it is a replacement?
- [58:35](https://www.youtube.com/watch?v=bwoP5_TqHLY&t=3515s) Q6: what drives the fee market
- [59:49](https://www.youtube.com/watch?v=bwoP5_TqHLY&t=3589s) Alex: RBF is mempool policy, not consensus
- [1:01:41](https://www.youtube.com/watch?v=bwoP5_TqHLY&t=3701s) Exercises: bitcoin-cli on regtest
- [1:05:04](https://www.youtube.com/watch?v=bwoP5_TqHLY&t=3904s) Why 101 blocks? Coinbase maturity
- [1:08:02](https://www.youtube.com/watch?v=bwoP5_TqHLY&t=4082s) Why the balance is 50
- [1:09:16](https://www.youtube.com/watch?v=bwoP5_TqHLY&t=4156s) Sending 1 BTC to Alice and mining a block
- [1:12:30](https://www.youtube.com/watch?v=bwoP5_TqHLY&t=4350s) Next: Fedimint with Obi and Eric, Agentic Engineering
- [1:16:15](https://www.youtube.com/watch?v=bwoP5_TqHLY&t=4575s) Wrap-up

</details>

## New here?

Every bitcoin you own is a UTXO, like a banknote: you spend it whole and get change back. This week the group discussed six questions about building a payment and paying for it, keypleb tried each idea live in Sparrow Wallet, and Alex ran the first commands of the regtest lab.

## Before next Monday

- [ ] Check your dashboard for your week 5 discussion question (signing) and prepare to explain it in your own words. [Open my dashboard](https://codeorange.dev/decoding-bitcoin/me)
- [ ] Read the week 5 lesson on Decoding Bitcoin: [Signing Transactions](https://bitcoindevs.xyz/decoding/transaction-signing).
- [ ] Run the regtest lab from the call: start bitcoind in regtest, create the miner, Alice and Bob wallets, mine 101 blocks, send 1 BTC. [Week 5 exercises](https://github.com/code-orange-dev/curriculum/tree/main/decoding-bitcoin/week-05/exercises)
- [ ] In Sparrow (testnet or a tiny amount): send with a low fee, then bump it with RBF and watch it on [mempool.space](https://mempool.space).
- [ ] Post one "TIL" from your [dashboard](https://codeorange.dev/decoding-bitcoin/me) and do the [weekly check](https://codeorange.dev/decoding-bitcoin/check).

## Highlights

### 1. The fee is what is left over

- You state what you send and what comes back as change. Whatever the outputs do not claim goes to the miner. Forget the change and all of it is fee.
- The famous case came up again: in 2016 someone paid 291 BTC in fees. keypleb looked up a newer one on screen: about 83 BTC paid to AntPool in 2023.
- Wallets now estimate the fee for you and warn about silly ones, but the rule in the protocol has not changed.

### 2. Weight units and virtual bytes

| Part of the transaction | Weight per byte |
|---|---|
| Version, inputs, outputs, locktime | 4 weight units |
| Witness (signatures, public keys) | 1 weight unit |

- **vbytes = weight / 4.** A block holds up to 4,000,000 weight units, which is 1,000,000 vbytes.
- **Why the discount?** Signatures are checked once and are not needed to know who owns what. Outputs stay in every node's UTXO set until spent. The discount makes spending coins cheaper compared with creating new ones, lets blocks carry more data, and lowers fees for SegWit users.
- SegWit did this as a soft fork: old nodes still see blocks under 1 MB, upgraded nodes see the witness as well.

### 3. Coin selection: which UTXOs does the wallet spend?

- Hot wallets choose for you (oldest first, biggest first, smallest first). Sparrow, Coldcard and Trezor let you choose yourself: **coin control**. In Sparrow: UTXOs tab, select, "Send Selected".
- **Too many small coins:** every input adds bytes. Ten coins of 1,000 sats cost far more to spend than one coin of 10,000. Consolidate when fees are low.
- **Dust attack:** someone sends a few sats to one of your addresses and hopes your wallet later spends them together with a bigger coin. Spending two coins in one transaction tells the world they have the same owner. Sparrow flagged keypleb's 5,000 sat test payment as a possible dust attack and offered to freeze it.
- **Address poisoning:** one participant's friend sent a small test payment and got a tiny payment back within seconds from a look-alike address. The trap: you copy the "last address" from your history for the real payment, and it is the attacker's.
- **Labels:** keep KYC coins (from an exchange) apart from non-KYC coins. Spend them together and the non-KYC coin is now tied to your identity.
- **Andy's tip:** in Sparrow, Settings then "Add Account" gives you a second account under the same seed, with its own addresses and its own UTXOs. Name one "KYC" and one "non-KYC". Sparrow does not spend from two accounts in one transaction.

### 4. Dust

Dust is an output so small that spending it costs about as much as it is worth. Nodes refuse to relay transactions that create such outputs, because nobody would ever spend them and they would sit in the UTXO set forever. The limit is a few hundred sats, so 5,000 sats is not dust by that rule.

### 5. RBF and CPFP: two ways to speed up a stuck payment

| | RBF (replace by fee) | CPFP (child pays for parent) |
|---|---|---|
| What you do | Sign a new version of the same payment with a higher fee | Spend an unconfirmed output with a new high-fee transaction |
| Who can do it | Only the sender (they hold the keys to the inputs) | Anyone who owns an output: the receiver, or the sender through the change |
| What miners see | The old one is dropped, the new one takes its place | Parent and child are mined together because the pair pays well |

- **Live demo:** keypleb sent a payment with a fee far down the queue (about an hour away), clicked the fee-bump icon in Sparrow, raised the fee and broadcast. mempool.space showed "this transaction has been replaced by" with a link to the new one. Since it is a new transaction, you can change the amount too.
- **How does the mempool know?** A participant asked whether the new transaction points to the old one. It does not. Both spend the same input, so they conflict, and a node keeps the one that pays more. Alex: this is mempool policy, not a consensus rule.

### 6. The fee market

Supply and demand for block space. Space is fixed, so when many people want in (the inscription rush of 2023 and 2024), fees rise. Today blocks are less full and fees are low. That is a good time to consolidate small coins.

### 7. The lab: bitcoin-cli on regtest

Regtest is a private chain on your own computer where you mine blocks on demand. Alex ran the first steps:

```
bitcoind -regtest -daemon
bitcoin-cli -regtest createwallet miner
bitcoin-cli -regtest createwallet alice
bitcoin-cli -regtest createwallet bob
bitcoin-cli -regtest -rpcwallet=miner -generate 101
bitcoin-cli -regtest -rpcwallet=miner getbalance        # 50
bitcoin-cli -regtest -rpcwallet=miner -named sendtoaddress address=<alice> amount=1 fee_rate=2
bitcoin-cli -regtest -rpcwallet=miner -generate 1
```

- **Why 101 blocks?** A block reward cannot be spent until it has 100 confirmations, in case the block is reorganised away. After 101 blocks only the first reward is spendable.
- **Why 50?** The first blocks pay 50 BTC each, as on mainnet in 2009.
- `jq` turns the JSON answers into single values (txid, vout) for the next command.

## Key takeaways

- **Check your change.** The fee is inputs minus outputs. Nobody can undo it.
- **Choose your coins on purpose.** Label them, keep KYC and non-KYC apart, and never spend a coin you did not expect together with your savings.
- **A low fee is not final.** The sender can RBF, the receiver can CPFP.

## Fact check

- **"Full nodes may delete old witness data, archive nodes keep it."** Bitcoin Core has no setting that deletes only witnesses. A normal full node keeps every block in full. A *pruned* node deletes old blocks whole (witness included) after checking them, and keeps the UTXO set. "Archive node" is not a Bitcoin Core term.
- **"Blocks are close to 4 megabytes now."** The limit is 4 million weight units. A block only gets near 4 MB if it is almost all witness data. Typical blocks are 1.5 to 2 MB.
- **"The new transaction must say it is an RBF."** Historically the *original* had to signal replaceability (BIP 125, a sequence number below the maximum). Since Bitcoin Core 28 (2024), nodes accept replacements whether the original signalled or not (full RBF). There is no pointer from new to old.
- **"A Sparrow account is just a label."** It is more than that: each account is its own branch of the derivation path (the third number, as in m/84'/0'/1'). Another wallet restores it only if it also scans that account number. Andy's description was right.
- **"The sender can also CPFP."** Yes, but only through their own change output. With no change, only the receiver can.
- **The 83 BTC fee.** Paid in November 2023 and mined by AntPool. As read out on the call, AntPool said it would return it to the owner. We did not verify how it ended.
- **Not verified:** the story about a Liquid exploit where white-hat hackers kept part of the funds, and a mention of Taproot addresses being hacked on Ledger. Treat both as unconfirmed.
- **"Satoshi's coins cannot be moved."** Only the 50 BTC of the genesis block are unspendable by design. Other early coins could move if someone had the keys.
- **Auto-transcript mix-ups:** "React test" is regtest, "RPF" is RBF, "GQ" is jq.

## Word bank

- **Change:** the output that sends the rest of a spent coin back to you.
- **Weight unit / vbyte:** how size is counted for fees. Witness bytes count a quarter.
- **Coin selection / coin control:** which UTXOs get spent, chosen by the wallet or by you.
- **Dust:** an output too small to be worth spending.
- **Dust attack:** tiny unsolicited coins meant to link your addresses.
- **Address poisoning:** a look-alike address planted in your history.
- **RBF:** replace an unconfirmed payment with a higher-fee version.
- **CPFP:** spend an unconfirmed output with a high fee so both confirm.
- **Regtest:** a private test chain where you mine blocks yourself.
- **Coinbase maturity:** a block reward needs 100 confirmations before it can be spent.

## Test yourself

1. You spend a 1 BTC coin, pay 0.4 BTC and add no change output. What is the fee?
2. A transaction has 400 weight units of normal data and 200 weight units of witness. What is its vsize?
3. Someone sends 600 sats to one of your addresses. What is the safest thing to do?
4. A friend sent you a payment with a 1 sat/vB fee and it is stuck. What can you do?
5. On regtest you mine 101 blocks. Why can you spend only 50 BTC?

<details>
<summary>Answers</summary>

1. 0.6 BTC. Everything the outputs do not claim goes to the miner.
2. 150 vbytes: (400 + 200) / 4.
3. Freeze it (do not spend it). Spending it together with other coins links them.
4. CPFP: spend that unconfirmed output to yourself with a high fee. Only the sender can RBF.
5. Each reward needs 100 confirmations. Only the first block's 50 BTC has them.

</details>

## Resources shared

### The course

- [Week 4 lesson: Creating a Transaction](https://bitcoindevs.xyz/decoding/transaction-creation) (The Bitcoin Dev Project): inputs, outputs and change, the background for this week's questions
- [Week 4 lesson: Fee Calculation](https://bitcoindevs.xyz/decoding/fee-calculation) (The Bitcoin Dev Project): weight, vbytes and fee rates
- [Week 5 lesson: Signing Transactions](https://bitcoindevs.xyz/decoding/transaction-signing) (The Bitcoin Dev Project): homework for next Monday
- [Week 5 exercises: bitcoin-cli on regtest](https://github.com/code-orange-dev/curriculum/tree/main/decoding-bitcoin/week-05/exercises) (Code Orange): the lab Alex started on the call

### Reading

- [BIP 141: Segregated Witness](https://github.com/bitcoin/bips/blob/master/bip-0141.mediawiki) (Eric Lombrozo, Johnson Lau and Pieter Wuille): weight units and the witness discount
- [BIP 125: Opt-in Full Replace-by-Fee Signaling](https://github.com/bitcoin/bips/blob/master/bip-0125.mediawiki) (David A. Harding and Peter Todd): the original RBF rules
- [BIP 44: accounts in the derivation path](https://github.com/bitcoin/bips/blob/master/bip-0044.mediawiki) (Marek Palatinus and Pavol Rusnak): why a second account has its own addresses

### Tools

- [mempool.space](https://mempool.space): fee estimates, the queue, and the "replaced by" view after an RBF
- [Bitcoin Core](https://bitcoincore.org): bitcoind and bitcoin-cli, used for the regtest lab
- [jq](https://jqlang.org): pulls single values out of bitcoin-cli's JSON answers
- [Omarchy](https://omarchy.org): a Linux setup suggested as a demo for the Agentic Engineering workshop
- [MIT Digital Currency Initiative](https://dci.mit.edu): mentioned at the end for its open call to present

### Wallets

- [Sparrow Wallet](https://sparrowwallet.com) (Craig Raw): coin control, labels, accounts, dust attack warning and fee bumping, all used live
- [Coldcard](https://coldcard.com) and [Trezor](https://trezor.io): hardware wallets with coin control
- [Ledger](https://www.ledger.com): Ledger Live shows each account separately

### Code Orange

- Self Custody Academy: Andy's learning site with a new lesson and a self-custody game that needs no mainnet coins (link shared in the Discord chat)
- [Student dashboard](https://codeorange.dev/decoding-bitcoin/me): your question for next week and the TIL card
- [Weekly plan](https://codeorange.dev/decoding-bitcoin/curriculum): all 10 weeks
- [Privacy Track](https://codeorange.dev/privacy-track): Fedimint and ecash on 15 December

## Next sessions

- **Privacy Track: Fedimint,** with guests Obi and Eric from Fedi: Tuesday 15 December, 07:00 UTC. https://codeorange.dev/privacy-track
- **Agentic Engineering and Vibe Coding Workshop:** Wednesday 16 December, 12:00 UTC on Discord. Bring something you built with AI.
- **Self Custody Workshop,** with Andy: Friday 18 December, 07:00 UTC on Discord.
- **Decoding Bitcoin week 6:** Monday 21 December, 7pm UTC+8 on Discord. Bring your answer to your week 5 question on signing.

## Join the cohort: it's not too late

Decoding Bitcoin is free, runs every Monday on Discord, and you can join at any time. Sign up in 30 seconds, catch up with the recaps and come to the next session.

**[Register free →](https://codeorange.dev/decoding-bitcoin#signup)**

---
Notes by Code Orange Dev School. Free to share and reuse (CC0). Join us on [Discord](https://codeorange.dev).
