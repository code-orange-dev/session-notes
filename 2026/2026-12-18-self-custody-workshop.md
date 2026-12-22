# Self-Custody Workshop: Beat the $5 Wrench with a Time-Delay Vault

**Date:** Friday 18 December 2026, 11:00 UTC  
**Where:** Code Orange Dev School Discord  
**Host:** Andy ([@andywong311](https://x.com/andywong311))  
**Guests:** Marco Giorgetti ([@midimarcus](https://x.com/midimarcus)), advisor and CMO, and Riccardo Biffi ([@RiccardoBiffi91](https://x.com/RiccardoBiffi91)), lead developer, of [BitVault](https://www.bitvault.sv)  
**Series:** Self-Custody Workshops (every 2nd and 4th Friday of the month)  
**Read on the website:** https://codeorange.dev/session-notes/2026-12-18-self-custody-workshop  
**On GitHub:** https://github.com/code-orange-dev/session-notes/blob/main/2026/2026-12-18-self-custody-workshop.md

[![Watch the recording: Beat the $5 wrench, Self-Custody Workshop with BitVault](img/2026-12-18-self-custody-workshop.jpg)](https://www.youtube.com/watch?v=FWQj6k_cr8I)

▶ **[Watch the full recording on YouTube](https://www.youtube.com/watch?v=FWQj6k_cr8I)** (about 75 min)

> **TL;DR**
> - Wrench attacks are real and growing: [CertiK counted 75% more](https://www.certik.com/blog/skynet-wrench-attacks-report) in 2025 than in 2024. Under threat you will open any lock you can, so the fix is a lock **you** can't open quickly either.
> - Three Bitcoin building blocks do the job: **locks** (keys and quorums), **time** (absolute and relative timelocks) and **spending paths** (more than one way into the same safe).
> - BitVault is a 2-of-3 multisig on two hardware wallets plus a cosigner. Every spend waits through a delay you pick when you make the vault (from an hour up to about two weeks), and you can cancel it during the wait.
> - If BitVault goes away, a second path lets you move your coins with your own keys after one year. The delay is written into the wallet's descriptor, so Bitcoin nodes enforce it.

<details>
<summary>Chapters (times taken from the transcript, may be slightly off)</summary>

- [00:00](https://www.youtube.com/watch?v=FWQj6k_cr8I&t=0s) Welcome: Marco and Riccardo of BitVault
- [00:49](https://www.youtube.com/watch?v=FWQj6k_cr8I&t=49s) What self-custody means, and its three problems
- [04:55](https://www.youtube.com/watch?v=FWQj6k_cr8I&t=295s) Wrench attacks are real: from memes to the news
- [06:29](https://www.youtube.com/watch?v=FWQj6k_cr8I&t=389s) Physical attacks up 75% in 2025
- [08:58](https://www.youtube.com/watch?v=FWQj6k_cr8I&t=538s) Q&A: should famous bitcoiners say they use multisig?
- [10:40](https://www.youtube.com/watch?v=FWQj6k_cr8I&t=640s) Why keys alone fail under coercion: the bank robbery lesson
- [13:05](https://www.youtube.com/watch?v=FWQj6k_cr8I&t=785s) A delay that a thief can check for himself
- [16:30](https://www.youtube.com/watch?v=FWQj6k_cr8I&t=990s) Riccardo: Bitcoin's building blocks for self-custody
- [17:20](https://www.youtube.com/watch?v=FWQj6k_cr8I&t=1040s) Locks: keys and quorums
- [18:12](https://www.youtube.com/watch?v=FWQj6k_cr8I&t=1092s) Time: absolute and relative timelocks
- [19:03](https://www.youtube.com/watch?v=FWQj6k_cr8I&t=1143s) Spending paths: more than one door
- [20:42](https://www.youtube.com/watch?v=FWQj6k_cr8I&t=1242s) Burglars: from one key to two
- [21:33](https://www.youtube.com/watch?v=FWQj6k_cr8I&t=1293s) Robberies: add a timer to the safe
- [23:11](https://www.youtube.com/watch?v=FWQj6k_cr8I&t=1391s) Lost keys: a one-year recovery path
- [24:42](https://www.youtube.com/watch?v=FWQj6k_cr8I&t=1482s) People are the weakest link
- [25:33](https://www.youtube.com/watch?v=FWQj6k_cr8I&t=1533s) Bank timers and the sticker on the window
- [26:24](https://www.youtube.com/watch?v=FWQj6k_cr8I&t=1584s) A delay that can't be changed
- [27:13](https://www.youtube.com/watch?v=FWQj6k_cr8I&t=1633s) The BitVault app, live on iPhone since July
- [28:05](https://www.youtube.com/watch?v=FWQj6k_cr8I&t=1685s) Pick a delay for each vault
- [29:30](https://www.youtube.com/watch?v=FWQj6k_cr8I&t=1770s) 2-of-3: two hardware wallets plus a cosigner
- [30:30](https://www.youtube.com/watch?v=FWQj6k_cr8I&t=1830s) Jade Plus and Keystone 3 Pro
- [31:20](https://www.youtube.com/watch?v=FWQj6k_cr8I&t=1880s) Secret notifications on Telegram
- [33:47](https://www.youtube.com/watch?v=FWQj6k_cr8I&t=2027s) Q&A: what if BitVault's server goes down?
- [34:32](https://www.youtube.com/watch?v=FWQj6k_cr8I&t=2072s) The one-year fallback. Is a year too long?
- [38:38](https://www.youtube.com/watch?v=FWQj6k_cr8I&t=2318s) The vault simulator
- [40:16](https://www.youtube.com/watch?v=FWQj6k_cr8I&t=2416s) Creating a vault in the simulator
- [41:05](https://www.youtube.com/watch?v=FWQj6k_cr8I&t=2465s) Keys A, B and C
- [41:51](https://www.youtube.com/watch?v=FWQj6k_cr8I&t=2511s) Green, yellow, red, gray
- [43:26](https://www.youtube.com/watch?v=FWQj6k_cr8I&t=2606s) Spend, get notified, cancel
- [45:57](https://www.youtube.com/watch?v=FWQj6k_cr8I&t=2757s) Q&A: can BitVault cancel or block a spend?
- [49:06](https://www.youtube.com/watch?v=FWQj6k_cr8I&t=2946s) If BitVault is down or hacked
- [49:51](https://www.youtube.com/watch?v=FWQj6k_cr8I&t=2991s) Q&A: can we trust you with our data? Is it open source?
- [52:18](https://www.youtube.com/watch?v=FWQj6k_cr8I&t=3138s) Why the code is closed for now
- [54:02](https://www.youtube.com/watch?v=FWQj6k_cr8I&t=3242s) Q&A: why Jade Plus over the original Jade?
- [55:36](https://www.youtube.com/watch?v=FWQj6k_cr8I&t=3336s) Q&A: do I need to back up a wallet file?
- [57:16](https://www.youtube.com/watch?v=FWQj6k_cr8I&t=3436s) Keystone, miniscript and a backup standard
- [58:52](https://www.youtube.com/watch?v=FWQj6k_cr8I&t=3532s) Q&A: SeedSigner and Android?
- [1:00:28](https://www.youtube.com/watch?v=FWQj6k_cr8I&t=3628s) An old iPhone as a dedicated vault device
- [1:03:25](https://www.youtube.com/watch?v=FWQj6k_cr8I&t=3805s) Mainnet needs two hardware wallets
- [1:05:03](https://www.youtube.com/watch?v=FWQj6k_cr8I&t=3903s) Q&A: how is the delay enforced?
- [1:07:34](https://www.youtube.com/watch?v=FWQj6k_cr8I&t=4054s) How cancelling works
- [1:09:19](https://www.youtube.com/watch?v=FWQj6k_cr8I&t=4159s) Q&A: can I import it into Sparrow or Nunchuk?
- [1:11:00](https://www.youtube.com/watch?v=FWQj6k_cr8I&t=4260s) Wrap-up and what's next

</details>

## Highlights

### 1. Why keys are not enough

- **Self-custody is not invincible.** Marco Giorgetti, advisor and CMO of [BitVault](https://www.bitvault.sv), named three problems: **physical attacks** (decoy wallets and multisig don't stop a targeted attack), **hacks** (malware, phishing, bugs, exploits, network attacks) and **setups that are hard to use** (complex, little support, so few people use them).
- **The $5 wrench is no longer a meme.** Ledger co-founder David Balland was [kidnapped in France in January 2025](https://decrypt.co/302430/ledger-co-founder-kidnapped-crypto-ransom), and the slides showed home invasions in San Francisco and Brittany. [CertiK counted 75% more wrench attacks in 2025](https://www.certik.com/blog/skynet-wrench-attacks-report) than in 2024.
- **Why a vault beats a better lock.** Thirty or forty years ago Italian banks were robbed several times a week. They had vaults and keys, but under a gun people open them. What changed it was a timer on the vault, and a big sticker on the window telling robbers about it. If you *can* skip your own security under pressure, you will. The tool has to make that impossible, and robbers have to know it.
- **Q&A: should well-known bitcoiners say they use multisig?** (Andy) Being known as a holder can't be undone, so be vocal that your setup is high friction. Riccardo's catch: a thief has to take your word that your keys sit on three continents, but a time delay is in the coins' script and can be checked on chain. Privacy is still the first layer.

> "Thieves need to know that they will have more friction to rob you. That's the key point in my opinion."
> Marco Giorgetti, 12:56

### 2. Bitcoin's building blocks for self-custody

Riccardo Biffi, BitVault's lead developer, explained self-custody with a safe. The simplest safe is a single-signature wallet: one lock, no timer, one door.

| Block | What it is | Answers |
|---|---|---|
| **Locks** | Keys. A safe can need a quorum, say any 2 of 4 (multisig) | Who can open it |
| **Time** | Absolute timelock: a timer on the whole safe. Relative timelock: a timer per coin, from the moment it arrives | When it can be opened |
| **Spending paths** | More than one door into the same safe, each with its own locks and timer | Which way in |

His own path, each step a new risk:

```
One key at home  --burglars-->  Two keys in two places  --robbers-->  Add a timer (7 days)  --lost keys-->  A second door after 1 year
```

A theft happens while you're away. A robbery comes with coercion, so two keys in two places don't help when you are taken to both. A timer does: the robber has to stay with you until it runs out. For lost keys or death, a later second door lets you, or someone you trust, still get the coins out.

> "As Bitcoin purchasing power grows, [...] the weakest link in the system is not technology anymore, but is people."
> Riccardo Biffi, 24:42

### 3. The BitVault app and the simulator

- **A vault in your pocket.** The [iPhone app](https://apps.apple.com/app/bitvaultapp/id6748312756) launched in early July 2026 (Android and desktop are on the roadmap). Each vault is a **2-of-3 multisig**: your two keys on hardware wallets ([Jade Plus](https://blockstream.com/jade/), the original Jade, or a Bitcoin-only [Keystone 3 Pro](https://keyst.one/), signing by QR code), and BitVault's convenience service holds the third and co-signs. You pick a delay per vault, from an hour for small amounts up to about two weeks for savings. It can never be changed after.
- **Two doors.** *Normal spending:* key A or B plus BitVault's key C, after your delay. You sign, BitVault waits out the delay, then co-signs and broadcasts, and you can cancel during the wait. *Sovereign fallback:* after one year your own keys move the coins without BitVault.
- **Secret notifications.** A Telegram bot (more channels later) pings you, or anyone you choose, when a spend starts. With the delay running, that's your chance to cancel a hack.
- **The simulator** (a web app, not public yet). A vault with 50 test bitcoin, a 3-day delay and the one-year path. Each key can be secured, revealed (an attacker has a copy) or lost. The banner shows **green** (spend now), **yellow** (wait), **red** (an attacker can take your coins right away) or **gray** (frozen forever, for example both your keys lost), with suggestions to get back to green.
- **Q&A: can BitVault cancel or block a spend?** (Andy) Every path needs two signatures, so BitVault alone can never move funds. As the broadcaster, an offline or misbehaving BitVault can block normal spending, but the one-year path still works. A hacked service costs privacy, not coins. The cosigner key sits in a hardware security module at Amazon, out of the team's sight.

> "This is something enforced on chain. So it cannot be modified even by myself."
> Marco Giorgetti, 29:45

### 4. Questions from the call

- **Isn't one year too long?** For coffee money, yes. This is for savings you keep for years. Businesses using the technology can set their own fallback.
- **Can we trust you with our data?** You only give an email address. BitVault sees that and your balances, nothing about who you are. The app needs the internet to reach the cosigner.
- **Is it open source?** Built in the open for two years, made private after last summer's hacks. Partners and contributors can ask for access. They plan to open it again and to publish the cosigner so you can run your own.
- **Why Jade Plus, not the original Jade?** Usability, not security: its camera scans QR codes much faster.
- **Do I back up a wallet file?** The app makes an encrypted backup of the whole vault. Back up your seed phrases too.
- **SeedSigner? Android?** More signing devices are being tested. Android is on the backlog. An old iPhone works well as a dedicated vault device.
- **How is the delay enforced?** Days become blocks (about 144 a day) in the wallet's descriptor. Every node rejects an early spend, and the cosigner checks the delay too.
- **Import it into Sparrow or Nunchuk?** Not into Sparrow yet, as far as Riccardo knew: it doesn't handle the delays and the extra path. BitVault is working with others on a standard for portable multisig backups.
- **Trying it:** mainnet needs your two hardware wallets. With one key on the phone the app runs on testnet.

## In their words

Straight from the recording. Times come from the transcript and may be a few seconds off.

> "If you have a time delay on your safe, that can be verified on chain."
> Riccardo Biffi, 14:10

> "It's a convenient service. So it's kind of a stupid service. We just act as a cosign[er]."
> The guests, on what BitVault's server does, 48:13

> "It's open source on invitation in a way."
> The guests, on why the code is private for now, 52:40

> "The descriptor is like the DNA of the safe."
> Riccardo Biffi, 1:06:00

## Key takeaways

1. **Plan for coercion, not just theft.** Two keys in two places stop a burglar. Only time stops someone who can take you to both places.
2. **A delay you can't change is the point.** If you could shorten it, a robber could make you.
3. **Always keep a door that is only yours.** A cosigner makes daily use easy. A one-year path with your own keys means you never depend on it forever.
4. **A delay buys reaction time against hacks too.** Notifications plus a cancel button turn "my wallet is empty" into "I stopped it".
5. **Layers, not one trick.** Privacy first, then hardware wallets from different vendors, multisig, and a timer on top.

## Fact check

- **Can a thief check your delay on chain?** Only after the vault has spent. The timelock sits in the script, hidden behind the address until a coin from it is spent.
- **The numbers.** The 75% rise matches [CertiK's report](https://www.certik.com/blog/skynet-wrench-attacks-report) (72 verified attacks in 2025, more than $40 million lost). The 272% rise in robberies in France, the 220,000 burglaries a year in Europe and the £2 million spent on the landfill hard drive with 8,000 bitcoin are the guests' figures. We couldn't confirm them.
- **Delay range.** Marco said from an hour to about two weeks. The app screen offered 2, 4, 8, 12 and 24 hours or a custom value, and BitVault's site says 2 hours to 15 days.
- **Is a year possible?** Yes. A relative timelock ([BIP 68](https://github.com/bitcoin/bips/blob/master/bip-0068.mediawiki), [BIP 112](https://github.com/bitcoin/bips/blob/master/bip-0112.mediawiki)) counts up to 65,535 blocks, about 15 months. A year is about 52,560.

## Word bank

**Wrench attack:** forcing someone to hand over bitcoin with violence or threats. **Multisig:** a wallet that needs several keys to spend. **Relative timelock:** a coin can only move a set number of blocks after it arrived. **Spending path:** one of several ways to unlock the same coins. **Descriptor:** the text that fully describes a wallet's keys and rules. **Convenience service:** BitVault's cosigner, which waits out the delay, then signs and broadcasts.

## Try it before next time

- [ ] Write down where your keys sit today. Could someone who walked into your home open the safe, today, without you?
- [ ] Read [CertiK's wrench attacks report](https://www.certik.com/blog/skynet-wrench-attacks-report) and look at the cases near you.
- [ ] Try [BitVault](https://apps.apple.com/app/bitvaultapp/id6748312756) on an iPhone with one key on the phone: it then runs on testnet, so you can play with delays and cancelling for free.
- [ ] Paste a policy like `or(and(pk(A),and(pk(C),older(432))),and(pk(A),and(pk(B),older(52560))))` into the [miniscript](https://bitcoin.sipa.be/miniscript/) page and work out who can spend, and when (432 blocks is about 3 days, 52,560 about a year).

## Resources shared

**Reading**
- [Skynet Wrench Attacks Report](https://www.certik.com/blog/skynet-wrench-attacks-report), CertiK: 75% more verified wrench attacks in 2025 than in 2024, and more than $40 million in losses
- [Ledger co-founder freed after being kidnapped for crypto ransom](https://decrypt.co/302430/ledger-co-founder-kidnapped-crypto-ransom), Decrypt (January 2025): The case Marco opened with
- [Miniscript](https://bitcoin.sipa.be/miniscript/), Pieter Wuille, Andrew Poelstra, Sanket Kanjalkar: The policy language behind wallets that mix keys, timelocks and spending paths
- [BIP 68: relative lock-time](https://github.com/bitcoin/bips/blob/master/bip-0068.mediawiki), Mark Friedenbach, BtcDrak, Nicolas Dorier, kinoshitajona (2015): The rule that lets a coin wait a number of blocks after it lands in a vault
- [BIP 112: CHECKSEQUENCEVERIFY](https://github.com/bitcoin/bips/blob/master/bip-0112.mediawiki), BtcDrak, Mark Friedenbach, Eric Lombrozo (2015): The opcode that puts a relative delay into a script

**Wallets**
- [BitVault](https://www.bitvault.sv), BitVault: Time-delay multisig vault for iPhone: two hardware wallets plus a cosigner, cancel during the delay, one-year fallback
- [BitVault for iPhone](https://apps.apple.com/app/bitvaultapp/id6748312756), BitVault: With one key on the phone it runs on testnet, so you can try it for free. Android is on the backlog
- [Blockstream Jade Plus](https://blockstream.com/jade/), Blockstream: Supported by BitVault. Recommended over the original Jade for its better camera
- [Keystone 3 Pro](https://keyst.one/), Keystone: Supported by BitVault (Bitcoin-only firmware). Big touch screen, supports the miniscript the vault needs
- [SeedSigner](https://seedsigner.com), SeedSigner: Asked about on the call. BitVault is testing more signers
- [Sparrow Wallet](https://sparrowwallet.com), Craig Raw: Can't import a BitVault vault yet, as far as the guests knew: it doesn't handle the time delays and extra spending path

**Tools**
- [BitVault on GitHub](https://github.com/BitVaulty), BitVault: The code was built in the open for two years and is now private. Ask the team for access

**Code Orange**
- [Build a multi-vendor multisig](https://codeorange.dev/session-notes/2026-10-16-self-custody-workshop), Code Orange: The previous Self-Custody Workshop: a 2-of-3 in Sparrow with three vendors
- [Decoding Bitcoin](https://codeorange.dev/decoding-bitcoin), Code Orange: Our 10-week cohort, every Monday. Timelocks and scripts come up there too

Also on the call: why a published multisig spread over three continents can't be checked by a thief, while a time delay can be once a vault has spent; BitVault working with other wallet builders on a standard for portable multisig and miniscript backups; and the plan to publish the cosigner's code so you can run your own.

**Next:** Self-Custody Workshop on Friday 8 January 2027, 3 PM WITA (07:00 UTC) on Discord, then every 2nd and 4th Friday. Andy plans a hands-on multisig session with BitVault in the coming months. Before that: [Decoding Bitcoin](https://codeorange.dev/decoding-bitcoin) on Monday.

Previous Self-Custody Workshop: [Build a multi-vendor multisig](2026-10-16-self-custody-workshop.md)

---
Notes by Code Orange Dev School. Join us on [Discord](https://codeorange.dev).
