# Agentic Engineering & Vibe Coding Workshop: Omarchy: the Linux setup built for AI agents

**Date:** Wednesday 16 December 2026, 12:00 UTC  
**Where:** Code Orange Dev School Discord  
**Host:** [keypleb](https://x.com/keypleb), with guest [Otis](https://x.com/otis5d) ([otis5d.xyz](https://otis5d.xyz))  
**Read on the website:** https://codeorange.dev/session-notes/2026-12-16-agentic-engineering

[![Watch the recording: Omarchy: the Linux setup built for AI agents](img/2026-12-16-agentic-engineering.jpg)](https://www.youtube.com/watch?v=gafPm5CTXNY)

**Recording:** https://youtu.be/gafPm5CTXNY

> **TL;DR**
> - **Omarchy is not an AI.** It is a ready-made Linux setup (Arch Linux, the Hyprland desktop, developer tools and AI agents) that installs in one go. The agent works inside it.
> - Otis's case: **play the long game**. If the world goes bad, an open system gives you freedom. If it goes well, a computer you can talk to and change gives you a head start.
> - Be honest about the cost: his learning curve was 3 to 4 days, and he spends more time fixing things than before. Not ready for that? Run [try.omarchy.org](https://try.omarchy.org) like an app and wait.
> - The practical kit: **chezmoi** to carry your setup between machines, **Forgejo** for your own Git, **herdr** to run many agents, and for Bitcoiners a pruned node with BTCPay Server behind a Cloudflare Tunnel, plus a Nostr relay.

> **New here?** A chatbot talks with you. An AI agent does work on your computer: it reads files, runs commands and tests its own changes. An operating system runs your computer (Windows, macOS, Linux). [Omarchy](https://omarchy.org) is a ready-made Linux setup by [DHH](https://x.com/dhh), the creator of Ruby on Rails. It is not an AI. It is the computer setup the AI works in.

**By the numbers:** 99% of his computer time Otis now spends in Omarchy, on two machines · 3 to 4 days of learning curve after 20 to 25 years on a Mac · about 10 GB for the pruned Bitcoin node he suggests as a first project · 5 minutes for his agent to give him a Nostr relay.

## Highlights

- **Chatbot, agent, operating system, in six slides.** [keypleb](https://x.com/keypleb) opened with the question most beginners have: is Omarchy an AI? No. A chatbot is "just like a Google search": it talks, you copy and paste. An agent has the same brain but also has hands. It works in your files, runs commands and passes tests, and you approve. The operating system is the layer under all of it. One Omarchy install gives you [Arch Linux](https://archlinux.org), the [Hyprland](https://hypr.land) desktop, developer tools (terminal, [Neovim](https://neovim.io), Docker, Git) and agents ([OpenCode](https://opencode.ai), Claude Code, Codex, Gemini). keypleb runs it as a virtual machine on an [Umbrel Home](https://umbrel.com/umbrel-home) and pasted [try.omarchy.org](https://try.omarchy.org) in the chat as homework.

- **Why Otis switched: play the long game.** [Otis](https://x.com/otis5d) started with philosophy, not a demo. If the world goes bad and surveillance becomes the default, an open system that no company controls gives you freedom. If the world goes well, you have a computer that turns into whatever you ask for. Every reset in computing changed who leads: typing (IBM), clicking (Apple, Microsoft), tapping (Google, Apple), and now talking. You can use agents on Windows and macOS too, but there you are "effectively fighting the computer", because it tries to protect you.

- **AI removed the old reasons to stay away from Linux.** Otis does creative work and needed Adobe. What changed his mind was [ArtCraft](https://getartcraft.com), open source creative apps built with Claude that run natively on Linux. They are "only okay" today, he said, but they showed him that small groups can now build commercial-grade software. The usual Linux praise (light, fast, yours, runs on old machines) is "just the cherries on top".

- **Why Omarchy and not Ubuntu or Mint.** Most other Linux flavours treat AI as something to keep away from, while Omarchy is built around it. So people who build AI tools will ship for Omarchy first. His two examples: [herdr](https://github.com/herdrdev/herdr), which he uses every day to run many agents side by side, and [Hypr Computer](https://github.com/malik-na/hypr-computer), by the developer behind [Omarchy on the Mac](https://github.com/omacom/omarchy-mac), which gives each agent a screen of its own so it can test your website in the background.

- **The honest part.** Day to day, nothing looks like a revolution. Otis still uses Claude Code and Codex the same way. He has spent more time fixing and diagnosing things than before, always through an agent ("why did this thing crash? Why is this thing using too much memory?"). If you hate tinkering, this is not yet a daily driver. Wait six to nine months and you lose only a little of the head start.

- **Carry your setup with chezmoi.** A student asked: if I customise Omarchy, how do I bring that to another machine? Otis uses [chezmoi](https://github.com/twpayne/chezmoi), which keeps your dotfiles (small text files that hold your settings) in a Git repo. He made one agent skill for it: whenever he asks for a customisation, the agent also records it in chezmoi, pushes it to his own [Forgejo](https://forgejo.org) Git server, and applies it on machine two over SSH. Setup takes about an hour, getting used to it a week or two. Any private Git repo works. He flagged that letting an agent SSH into your other machine has security implications.

- **Self-hosting got easy.** Business apps run in Docker containers on Linux, a private [Tailscale](https://tailscale.com) network connects your machines, and the agent does the setup. "If it doesn't work, you say it's not working and it will fix it." On the machine he spoke from, Otis runs a [Nostr](https://nostr.com) relay, a [Blossom](https://github.com/hzrd149/blossom) media server and a [Buzz](https://github.com/block/buzz) relay.

- **For Bitcoiners.** Otis's opinionated list: start with a pruned node and [BTCPay Server](https://btcpayserver.org), never open a port, use a [Cloudflare Tunnel](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/) instead, and skip running your own Lightning node because of the liquidity work. For Lightning payments he pointed to BTCPay plugins such as [SamRock](https://github.com/rockstardev/SamRockProtocol) with the [Aqua](https://aqua.net) wallet. If he had to pick one thing to try first: a Nostr relay.

## In their words

Straight from the recording. Times come from the transcript and may be a few seconds off.

> "Playing the long game, you win however the world goes." (Otis, 6:09)

> "If the world goes horribly, this is a good thing to get involved with. If the world goes amazingly, this is a wonderful thing to get involved with." (Otis, 7:03)

> "There's nothing to buy. There's nothing to sell. There's nothing even to invest in, you know, other than maybe like a GPU and an old laptop or something." (Otis, 47:11)

> "And now this feeling of, like, dude, no, there's nobody. It's just us." (Otis, on leaving Apple after 20 to 25 years, 48:27)

> "And now you have in your control the customizations to take any generic computer and make it your own instantly." (Otis, on chezmoi, 1:03:37)

> "Opening a port on your computer in 2026 is super dangerous." (Otis, 1:10:50)

> "If you can just do those two things, you can effectively do everything." (Otis, on using an AI agent and installing Linux, 1:17:27)

> "It's like freedom tech, but also it's like bleeding edge tech for worlds that don't yet exist." (Otis, 1:25:49)

> "We always wrap up on time because time is more scarce than Bitcoin." (keypleb, 1:27:15)

## Questions from the call

- **Can I take part in Omarchy with my AI?** Yes, and this was the answer Otis cared about most. He began with small plugins (air quality, lights). On a new platform your agent can fix a bug and send the fix to the project, and suddenly you solved it for everyone.
- **How does this help me run a business?** At first, not much changes. The gain is being first when something new ships: you plug it in and ask the agent to make it work. Self-hosting your business apps is the quick win.
- **Should I buy a cheap ThinkPad?** "The answer to every question is yes." Dual boot your gaming PC or Mac, or buy an old laptop for $100 to $200. With cloud models, raw power matters less.
- **Do most apps run on Omarchy?** Not all, as a student noted in the chat. The gap closed a lot in recent months, and new apps written in Rust build for Linux as easily as for Mac and Windows.
- **Are you on it every day?** About 99% of the time, on both machines.
- **Do I need a static IP for the tunnel?** No. Otis hedged, but he was right: the tunnel connects outward from your machine, so visitors only ever reach Cloudflare.

## Fact check

Otis spoke from memory for 85 minutes. We checked what he said against public sources. Most of it holds. Here is what needs a note.

- **Foundation money.** Otis said the Omarchy foundation has about $25 million. Public reports put pledges and donations between about $15.5 and $23.5 million, most often $18.5 million. Jack Dorsey is listed as one of twelve founding patrons at $1 million each, as Otis said. The foundation sponsors [Hyprland](https://hypr.land), whose creator is known as Vaxry.
- **ArtCraft.** Otis counted 19 apps "reverse engineered" from Adobe. Press counts range from 7 to 13 apps, and its developer calls the work a clean-room rebuild, not reverse engineering. All agree it is early alpha.
- **Microsoft .NET.** He said .NET is "effectively not even something that exists anymore". It is still widely used and has itself been open source for years. MySpace did run on it and Facebook did grow on Linux and PHP; MySpace peaked at roughly 100 million users, not 500 million (he said he was not sure).
- **Agents and Bitcoin.** We could not find the post by Chris Burniske he mentioned. A Bitcoin Policy Institute study did find AI models pick bitcoin and stablecoins over fiat when asked, but the agent payment systems in use today mostly run on dollar stablecoins.
- **Hypr Computer.** The project is real: [malik-na/hypr-computer](https://github.com/malik-na/hypr-computer), by Naeem Malik, creator of Omarchy Mac. The "up to four agents" detail is not in its README, and Otis had not tried it yet.
- **Forgejo.** Its real home is [Codeberg](https://codeberg.org/forgejo/forgejo). The GitHub page pasted in the chat is only a pointer to it.

## Key takeaways

1. **Omarchy is the room, the agent is the worker.** Keep the three ideas apart: chatbot, agent, operating system.
2. **The value is agency.** Plugins and apps stop being things you download and become things you make. Otis's path: small plugins, then fixes sent to a big project, then bigger ambitions.
3. **Try before you switch.** [try.omarchy.org](https://try.omarchy.org) costs nothing. Dual boot when you are ready for a few days of learning.
4. **Your settings are a few kilobytes.** Keep them in Git with chezmoi and no machine is special any more.
5. **Never open a port.** Use a tunnel, and know it adds a third party.
6. **There is no shortcut to practice.** You can start for free: [OpenCode](https://opencode.ai) has free models. And as keypleb's slide said: agents make mistakes, so read every change before you say yes.

## Word bank

| Word | Meaning |
|---|---|
| agent | An AI model with hands: it reads files, runs commands and checks its work |
| harness | The app you run an agent in, such as OpenCode, Claude Code or Codex |
| dotfiles | Small text files that hold your settings. Their names start with a dot |
| dual boot | Two operating systems on one computer. You pick one at startup |
| pruned node | A Bitcoin node that checks everything but keeps only recent blocks |
| tunnel | A connection your machine opens outward, so visitors can reach it without an open port |
| SSH | A way to connect from one computer to another |
| self-hosting | Running a service on your own machine, not renting it from a company |

<details>
<summary>Chapters (times from the transcript, may be slightly off)</summary>

- [0:00](https://www.youtube.com/watch?v=gafPm5CTXNY&t=0s) Chatbot, AI agent, operating system: three different things
- [0:51](https://www.youtube.com/watch?v=gafPm5CTXNY&t=51s) The stack: hardware, operating system, apps
- [1:30](https://www.youtube.com/watch?v=gafPm5CTXNY&t=90s) The four layers of Omarchy
- [2:43](https://www.youtube.com/watch?v=gafPm5CTXNY&t=163s) Why learn this, and the homework: try.omarchy.org
- [3:28](https://www.youtube.com/watch?v=gafPm5CTXNY&t=208s) Omarchy running on an Umbrel Home
- [4:20](https://www.youtube.com/watch?v=gafPm5CTXNY&t=260s) Otis: why this is about the future
- [6:06](https://www.youtube.com/watch?v=gafPm5CTXNY&t=366s) Play the long game: you win however the world goes
- [7:27](https://www.youtube.com/watch?v=gafPm5CTXNY&t=447s) If the world goes bad: surveillance is the default
- [8:16](https://www.youtube.com/watch?v=gafPm5CTXNY&t=496s) If the world goes well: typing, clicking, tapping, talking
- [9:13](https://www.youtube.com/watch?v=gafPm5CTXNY&t=553s) Fighting the computer, or a computer with no rules
- [10:48](https://www.youtube.com/watch?v=gafPm5CTXNY&t=648s) AI is removing the downsides of Linux
- [12:36](https://www.youtube.com/watch?v=gafPm5CTXNY&t=756s) The usual Linux benefits are the cherries on top
- [15:00](https://www.youtube.com/watch?v=gafPm5CTXNY&t=900s) Day to day it is subtle: privacy and small annoyances
- [18:06](https://www.youtube.com/watch?v=gafPm5CTXNY&t=1086s) Open source outran Microsoft before: .NET, Apache and PHP
- [19:45](https://www.youtube.com/watch?v=gafPm5CTXNY&t=1185s) The Tesla that stepped aside
- [22:42](https://www.youtube.com/watch?v=gafPm5CTXNY&t=1362s) Why Omarchy and not Ubuntu or Mint
- [25:06](https://www.youtube.com/watch?v=gafPm5CTXNY&t=1506s) Q&A: how do I use this to run a business?
- [26:04](https://www.youtube.com/watch?v=gafPm5CTXNY&t=1564s) Q&A: can I take part in Omarchy with my AI?
- [28:49](https://www.youtube.com/watch?v=gafPm5CTXNY&t=1729s) Business answer: stay on the bleeding edge
- [33:52](https://www.youtube.com/watch?v=gafPm5CTXNY&t=2032s) MySpace and Facebook: who can fix their own stack
- [35:49](https://www.youtube.com/watch?v=gafPm5CTXNY&t=2149s) xQc builds a game live with Codex
- [37:52](https://www.youtube.com/watch?v=gafPm5CTXNY&t=2272s) Q&A: should I buy a cheap ThinkPad?
- [38:51](https://www.youtube.com/watch?v=gafPm5CTXNY&t=2331s) Ben Thompson's Raspberry Pi setup (Stratechery)
- [40:45](https://www.youtube.com/watch?v=gafPm5CTXNY&t=2445s) 3D printing: agents reach the physical world
- [42:30](https://www.youtube.com/watch?v=gafPm5CTXNY&t=2550s) Q&A: do most apps run on Omarchy? ArtCraft
- [45:00](https://www.youtube.com/watch?v=gafPm5CTXNY&t=2700s) Why the inflection point is now
- [46:26](https://www.youtube.com/watch?v=gafPm5CTXNY&t=2786s) Nothing to buy, nothing to sell
- [49:58](https://www.youtube.com/watch?v=gafPm5CTXNY&t=2998s) Q&A: are you on Omarchy every day?
- [51:54](https://www.youtube.com/watch?v=gafPm5CTXNY&t=3114s) The honest part: more time fixing things
- [54:10](https://www.youtube.com/watch?v=gafPm5CTXNY&t=3250s) try.omarchy.org: run it like an app first
- [56:04](https://www.youtube.com/watch?v=gafPm5CTXNY&t=3364s) A Nostr relay, Blossom and Buzz on one machine
- [57:12](https://www.youtube.com/watch?v=gafPm5CTXNY&t=3432s) Self-hosting business apps with Docker and Tailscale
- [58:35](https://www.youtube.com/watch?v=gafPm5CTXNY&t=3515s) Q&A: how do I move my customisations? chezmoi
- [60:53](https://www.youtube.com/watch?v=gafPm5CTXNY&t=3653s) A self-hosted Git forge with Forgejo
- [63:37](https://www.youtube.com/watch?v=gafPm5CTXNY&t=3817s) A few kilobytes that make any computer yours
- [65:36](https://www.youtube.com/watch?v=gafPm5CTXNY&t=3936s) No lock-in, Hyprland and the foundation
- [68:48](https://www.youtube.com/watch?v=gafPm5CTXNY&t=4128s) Q&A: Bitcoin node and Lightning on Omarchy?
- [70:50](https://www.youtube.com/watch?v=gafPm5CTXNY&t=4250s) Cloudflare Tunnel instead of an open port
- [73:26](https://www.youtube.com/watch?v=gafPm5CTXNY&t=4406s) Skip your own Lightning, start with a Nostr relay
- [78:13](https://www.youtube.com/watch?v=gafPm5CTXNY&t=4693s) herdr: many agents in one terminal
- [80:24](https://www.youtube.com/watch?v=gafPm5CTXNY&t=4824s) Hypr Computer: agents with a screen of their own
- [83:06](https://www.youtube.com/watch?v=gafPm5CTXNY&t=4986s) The agentic economy and Bitcoin
- [85:56](https://www.youtube.com/watch?v=gafPm5CTXNY&t=5156s) Paul Graham: live in the future
- [87:15](https://www.youtube.com/watch?v=gafPm5CTXNY&t=5235s) Wrap-up and homework
- [88:20](https://www.youtube.com/watch?v=gafPm5CTXNY&t=5300s) Bonus tip: OpenCode has free models

</details>

## Homework before 20 January

- [ ] Open [try.omarchy.org](https://try.omarchy.org) and play with Omarchy for 30 minutes. Nothing gets installed over your system.
- [ ] Start one coding agent in a terminal ([OpenCode](https://opencode.ai) has free models) and ask it: explain this project to me like I'm new.
- [ ] Ask your agent to set something up for you: a Nostr relay, or a small pruned Bitcoin node with [BTCPay Server](https://btcpayserver.org). Read every change before you say yes.
- [ ] If you change settings on Linux or Mac, put them in [chezmoi](https://github.com/twpayne/chezmoi) so the next machine takes minutes.

## Test yourself

1. **Is Omarchy an AI?**
   - a) Yes, it is a chatbot
   - b) No, it is a ready-made Linux setup that AI agents work in
   - c) It is a Bitcoin wallet
   <details><summary>Answer</summary>b) No, it is a ready-made Linux setup that AI agents work in. Omarchy is Arch Linux plus the Hyprland desktop, developer tools and agents, set up in one install.</details>

2. **What is the difference between a chatbot and an agent?**
   - a) An agent is a bigger model
   - b) A chatbot talks and you do the work. An agent acts and you approve
   - c) There is none
   <details><summary>Answer</summary>b) A chatbot talks and you do the work. An agent acts and you approve. Same brain. The agent also has hands: files, commands, tests.</details>

3. **What does Otis use to carry his customisations to a second machine?**
   - a) iCloud
   - b) chezmoi, with the files in his own Git repo
   - c) A USB stick
   <details><summary>Answer</summary>b) chezmoi, with the files in his own Git repo. Dotfiles are a few kilobytes of text. chezmoi keeps them in Git and applies them on the other machine.</details>

4. **How does Otis let the internet reach a service at home?**
   - a) He opens a port on his router
   - b) Through a Cloudflare Tunnel, with no open port
   - c) He does not, it is impossible
   <details><summary>Answer</summary>b) Through a Cloudflare Tunnel, with no open port. The tunnel connects outward from your machine, so you need no open port and no static IP. It does add a third party.</details>

5. **You are not sure you want to switch. What did Otis suggest?**
   - a) Wipe your laptop tonight
   - b) Run try.omarchy.org for 30 minutes, then wait
   - c) Buy a new gaming PC
   <details><summary>Answer</summary>b) Run try.omarchy.org for 30 minutes, then wait. If you dislike fixing things, wait six to nine months. Trying it costs nothing.</details>

6. **Which Lightning setup did Otis recommend running yourself?**
   - a) A big routing node
   - b) None. He would start with a Nostr relay instead
   - c) Three nodes for redundancy
   <details><summary>Answer</summary>b) None. He would start with a Nostr relay instead. His personal view: liquidity makes your own Lightning node hard work. Others on the call may disagree.</details>

## Resources shared

**Reading**
- [The Omarchy Manual](https://learn.omacom.io/2/the-omarchy-manual), Omacom: The official guide: install, hotkeys, themes and Mac support
- [AI Computers](https://stratechery.com/2026/ai-computers/), Ben Thompson, Stratechery (December 2026): The essay Otis pointed to: a workbench where a camera, a microphone and a Raspberry Pi feed an agent. Otis shared stratechery.com in the chat
- [How to Get Startup Ideas](https://paulgraham.com/startupideas.html), Paul Graham (2012): Source of "live in the future, then build what's missing", which Otis closed on

**Tools**
- [Omarchy](https://omarchy.org), DHH and Omacom: "Beautiful, fun & agentic Linux": Arch Linux and Hyprland set up in one install. The subject of the session
- [Try Omarchy](https://try.omarchy.org), Omacom: The homework: run Omarchy like an app on your Mac or Windows laptop before you install anything. Shared in the chat by keypleb
- [Omarchy source code](https://github.com/omacom/omarchy), Omacom: Everything is open. Otis's tip: let your agent fix a bug and send the fix upstream
- [Omarchy on Apple Silicon](https://github.com/omacom/omarchy-mac), Naeem Malik and Omacom: Omarchy for M-series Macs, now an official part of Omarchy. One of Otis's two machines runs it
- [Hyprland](https://hypr.land), Vaxry: The tiling window manager under Omarchy: windows you drive from the keyboard. Code at github.com/hyprwm/Hyprland. Named in the chat by Otis
- [Arch Linux](https://archlinux.org), Arch Linux: The operating system underneath Omarchy
- [chezmoi](https://github.com/twpayne/chezmoi), Tom Payne: Keeps your dotfiles (your customisations) in a Git repo so a second machine can pull them. Otis's answer to a student who asked how to sync two machines. Docs at chezmoi.io
- [Forgejo](https://forgejo.org), Forgejo: A self-hosted Git forge (your own GitHub). Otis keeps his chezmoi repo there. Code lives on Codeberg; the GitHub page shared in the chat is only a mirror
- [herdr](https://github.com/herdrdev/herdr), herdr: "The runtime your coding agents live on": run many agents side by side in one terminal. How Otis works every day. Site: herdr.dev
- [Hypr Computer](https://github.com/malik-na/hypr-computer), Naeem Malik: Gives each agent a screen of its own on Hyprland, so it can click and test in the background while you work. Otis had not tried it yet
- [OpenCode](https://opencode.ai), Anomaly: Open source coding agent. Otis's bonus tip: it has free models, so you can start without a subscription
- [ArtCraft](https://getartcraft.com), Brandon Thomas: Open source creative apps built with Claude that run natively on Linux. The reason Otis went all in. Still early alpha
- [BTCPay Server](https://btcpayserver.org), BTCPay Server: Otis's first Bitcoin project for an Omarchy box: a small pruned node with BTCPay
- [Cloudflare Tunnel](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/), Cloudflare: Lets people reach a service on your machine without opening a port. A third party, as Otis pointed out
- [Tailscale](https://tailscale.com), Tailscale: Private network between your own machines, for self-hosted apps in Docker
- [Blossom](https://github.com/hzrd149/blossom), hzrd149: Media storage for Nostr. Otis asked his agent how to post videos and ended up running a Blossom server
- [Buzz](https://github.com/block/buzz), Block: Nostr-based team chat for people and AI agents. Otis runs a Buzz relay on his Omarchy machine

**Wallets**
- [SamRock Protocol](https://github.com/rockstardev/SamRockProtocol), rockstardev: BTCPay plugin work Otis named for taking Lightning payments without running your own Lightning node
- [Aqua](https://aqua.net), JAN3: Wallet Otis named: pay over Lightning, receive on Liquid

**Code Orange**
- [Agentic Engineering workshop, November](https://codeorange.dev/session-notes/2026-11-18-agentic-engineering), Code Orange: The previous workshop: AI agents that pay in bitcoin
- [Agentic Engineering workshop, October](https://codeorange.dev/session-notes/2026-10-21-agentic-engineering), Code Orange: Where the series started: agentic engineering and vibe coding
- [Agent pay demo](https://codeorange.dev/agent-pay), Code Orange: Try an agent that pays per use in sats

**Also on the call:** a student noted that AI is getting good at CAD and PCB design, not only 3D modelling; xQc, a gaming streamer, building a game live with Codex without knowing what GitHub was; Balaji Srinivasan's old "machine to machine economy" idea, now called the agentic economy; and Otis's guess that one day an "Oma Sync" will do the whole chezmoi routine for you.

## Next

**Agentic Engineering workshop:** Wednesday 20 January 2027 on Discord. Before that: Decoding Bitcoin continues every Monday, 7pm UTC+8.

More from this series: [October](2026-10-21-agentic-engineering.md), [November](2026-11-18-agentic-engineering.md), and the [AI & vibe coding playlist](https://codeorange.dev/session-notes/ai-and-vibe-coding) on the website.

---
Notes by Code Orange Dev School. Join us on [Discord](https://codeorange.dev).
