---
layout: default
title: "Horizon Summary: 2026-12-14 (EN)"
date: 2026-12-14
lang: en
---

> From 85 items, 9 important content pieces were selected

---

1. [Native macOS runs on OnePlus Pad 2 Pro Android tablet](#item-1) ⭐️ 8.0/10
2. [Gravity Linux Brings Vulkan 1.4 and M4 Mac Support to Apple Silicon](#item-2) ⭐️ 7.0/10
3. [Developer builds 144 km² hometown open world by talking to an old Echo Dot](#item-3) ⭐️ 7.0/10
4. [Dutch PM to lobby Trump over US curbs on ASML's China business](#item-4) ⭐️ 7.0/10
5. [China-led team clears key hurdle to commercializing perovskite solar panels](#item-5) ⭐️ 7.0/10
6. [New Server Setup Guide Sparks Debate on Timezones, Ansible, and WireGuard](#item-6) ⭐️ 6.0/10
7. [Google Fi Adds Verizon as Second 5G Network, Restoring Auto-Switching](#item-7) ⭐️ 6.0/10
8. [Lina Khan Discusses the Right Way to Regulate AI on Odd Lots](#item-8) ⭐️ 6.0/10
9. [Anthropic survey of 490,074 Claude users finds AI safety is top request](#item-9) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [Native macOS runs on OnePlus Pad 2 Pro Android tablet](https://github.com/yzddmr6/onepluspad-2pro-macos/blob/main/README.en.md) ⭐️ 8.0/10

Developer yzddmr6 published a GitHub project documenting a successful bring-up of native macOS on the OnePlus Pad 2 Pro, an ARM-based Android tablet powered by Qualcomm's Snapdragon 8 Gen 3. The README, available in both Chinese and English, walks through the porting process and was apparently produced with heavy AI-agent assistance, sparking a lively Hacker News thread. Getting Apple's closed-source macOS to boot on a non-Apple ARM tablet is a formidable reverse-engineering and firmware bring-up exercise, well beyond the classic x86 Hackintosh approach. It underscores how quickly AI-assisted engineering is lowering the barrier to low-level OS porting work that previously demanded months of specialist effort. The OnePlus Pad 2 Pro is a Snapdragon 8 Gen 3 device, meaning the port must deal with a non-Apple ARM64 platform whose device tree, UEFI/firmware and drivers all have to be coaxed into shape for macOS. Notably, the README's install instructions are framed as an agent prompt rather than a shell command, and community members note the tablet is hard to buy in the US, making reproduction non-trivial.

hackernews · subtlemuffins · Dec 13, 21:00 · [Discussion](https://news.ycombinator.com/item?id=50881180)

**Background**: Hackintosh projects traditionally install macOS on ordinary Intel or AMD PCs by patching the kernel, supplying custom bootloaders (OpenCore/Clover) and injecting kext drivers. ARM platforms are harder: the boot chain relies on UEFI firmware and a Device Tree Blob that describes the hardware to the kernel, so a port requires writing or adapting firmware and drivers for each component. An Android tablet adds further obstacles because its bootloader is locked down and its peripherals (touchscreen, modem, camera) have no macOS drivers at all.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/yusufklncc/Hackintosh-for-All-Computers">GitHub - yusufklncc/ Hackintosh -for-All-Computers: macOS Images...</a></li>
<li><a href="https://support.arm.com/documentation/110597/0100/Configuration/Device-Tree">Getting Started with Linux or Android on Arm</a></li>
<li><a href="https://www.amazon.in/OnePlus-Snapdragon-features-speakers-Cellular/dp/B0D7N23QKD">OnePlus Pad 2 12.1 Inch Tablet</a></li>

</ul>
</details>

**Discussion**: Commenters were impressed but reflective: one lamented that such projects once honed technical skills but now feel like something to merely observe, while another asked what the AI-agent harness for an OS bring-up actually looks like and how the agent can autonomously test on target hardware. Others questioned whether the OnePlus Pad 2 Pro is even purchasable in the US, remarked that a README install step is now an agent prompt rather than a shell command, and one noted a separate project (erhai-distro) that runs Linux on the same tablet.

**Tags**: `#macOS`, `#OS porting`, `#ARM`, `#OnePlus Pad`, `#hackintosh`

---

<a id="item-2"></a>
## [Gravity Linux Brings Vulkan 1.4 and M4 Mac Support to Apple Silicon](https://gravitylinux.org/blog/m4-release/) ⭐️ 7.0/10

Gravity Linux, a Fedora remix for Apple Silicon Macs, announced support for all M4-class devices (including the 2024 Mac mini and MacBook Neo) alongside Vulkan 1.4 with AAA gaming support, external monitors over USB-C, and multiple desktop environments. The release is built around a rewritten GPU kernel driver that the project says more than doubled graphics throughput over earlier experimental builds. It marks a step from hobbyist experiment toward a usable daily-driver Linux on the newest Apple hardware, which matters to anyone who wants Apple's build quality without macOS or an Apple account. The release also opened a substantive technical debate about how audio safety should be architected on Apple Silicon, and whether these efforts should be upstreamed so any distro can run on any Mac. Gravity's audio path uses beatdropd, an inline DSP that processes output samples and monitors speaker sense data, which one commenter argued is fundamentally safer than Asahi's out-of-band speakersafetyd monitor that only reacts after reading sense data. Caveats remain: proprietary blobs persist, macOS cannot be fully removed from these machines, and the project is still an early-alpha alternative distro rather than a mainstream option.

hackernews · ADevWithAnIdea · Dec 13, 19:39 · [Discussion](https://news.ycombinator.com/item?id=50880229)

**Background**: Apple Silicon Macs ship with no public documentation for most of their hardware, so running Linux on them requires community developers to reverse-engineer the GPU, audio, and peripheral controllers from scratch. Asahi Linux is the best-known such project and many of its drivers feed into upstream Linux. Vulkan is the cross-platform graphics API used by modern games and engines; because Apple only exposes its own Metal API, Linux needs a translation driver, and historically Vulkan support on these machines was limited to old versions with little hope of running games. DirectX titles are handled by translation layers such as DXVK and vkd3d-proton, which convert DirectX calls into Vulkan.

<details><summary>References</summary>
<ul>
<li><a href="https://gravitylinux.org/blog/m4-release/">Support for M4 Class Macs with Vulkan... — Gravity Linux</a></li>
<li><a href="https://www.phoronix.com/news/Gravity-Linux-M4-Mac-Mini-Alpha">Gravity Linux Aims To Provide A Nice Experience For... - Phoronix</a></li>
<li><a href="https://asahilinux.org/">Asahi Linux</a></li>

</ul>
</details>

**Discussion**: Sentiment on Hacker News was strongly enthusiastic, with commenters saying the release tempts them to buy a Mac purely for the hardware and that they would love to run arbitrary distros (NixOS was named) with full feature support. The most technical thread argued Gravity's inline DSP audio design is "dramatically superior" to Asahi's speakersafetyd approach, while others pushed for upstreaming all these Mac efforts and noted that macOS still cannot be fully removed — with one commenter hoping LLMs will help liberate closed hardware blobs.

**Tags**: `#linux`, `#apple-silicon`, `#vulkan`, `#open-source-hardware`, `#drivers`

---

<a id="item-3"></a>
## [Developer builds 144 km² hometown open world by talking to an old Echo Dot](https://quesma.com/blog/i-talked-my-hometown-into-a-3d-game-with-an-old-echo-dot/) ⭐️ 7.0/10

A developer published a blog post describing how they turned their hometown into a 144 km² explorable open-world 3D game, using an old Amazon Echo Dot as the spoken interface and LLM-driven generation to build the world's buildings and terrain. The project reportedly runs on roughly a $100/month model budget, far below what comparable hand-built or higher-tier-model approaches would cost. It shows that consumer-grade hardware plus an LLM generation pipeline can now produce map-scale 3D environments at hobbyist prices, which lowers the barrier for small studios, modders and researchers experimenting with AI-assisted world building. The discussion it triggered also makes it a useful data point on where AI generation actually lands in terms of playable quality versus cost. The scale of 144 km² is achieved for around $100/month, whereas commenters working on similar hometown projects report Sonnet producing decent buildings for about $0.50 each and Opus doing better work at up to roughly $10 per building, which would make full-city coverage slow and expensive. Opening the project to outside contributors would also push the author into content moderation and griefing control.

hackernews · kotrys_bartas · Dec 13, 14:14 · [Discussion](https://news.ycombinator.com/item?id=50876644)

**Background**: LLM-driven 3D generation is an active research area in which large language models are used to understand, reason about and generate 3D content, often by writing or orchestrating procedural-generation code rather than producing meshes directly. The Amazon Echo Dot is a cheap smart speaker whose microphone array and wake-word hardware have made it a popular target for community firmware and local voice-assistant projects that replace Alexa with self-hosted speech-to-text and text-to-speech. This project combines the two ideas: voice conversation as the authoring interface, and model-generated geometry as the world's content.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/ygelfand/echolocal">GitHub - ygelfand/echolocal: Turn an Amazon Echo Dot or Echo ...</a></li>
<li><a href="https://github.com/ActiveVisionLab/Awesome-LLM-3D">Awesome-LLM-3D - GitHub</a></li>
<li><a href="https://www.xda-developers.com/turned-amazon-echo-dot-into-home-assistant-voice-satellite-using-claude/">I turned my Amazon Echo Dot into a Home Assistant voice ...</a></li>

</ul>
</details>

**Discussion**: Commenters were broadly impressed, with several arguing that real neighbors enjoying the result matters more than polished visuals, while others said they have still not seen a genuinely good "vibe coded" game. A practical thread compared model costs per building and noted alternatives to both the Echo Dot and the Reachy Mini, such as Home Assistant Voice PE or self-hosted TTS/STT on an 8 GB Orin Nano, and one commenter argued that the real bottleneck is people's willingness to exploit LLM capabilities rather than the models' limits.

**Tags**: `#AI game generation`, `#LLMs`, `#procedural generation`, `#3D modeling`, `#Hacker News`

---

<a id="item-4"></a>
## [Dutch PM to lobby Trump over US curbs on ASML's China business](https://www.scmp.com/tech/tech-war/article/3377992/why-us-built-parts-put-dutch-chip-gear-giant-asml-washingtons-crosshairs-over-china) ⭐️ 7.0/10

Dutch Prime Minister Rob Jetten said he would press US President Donald Trump at this week's G20 summit in Miami to block or narrow proposed US restrictions on the sale and servicing of ASML's chipmaking machines in China. The Hague's specific worry is that Washington will use US-made components inside ASML's tools as the legal basis for extending American export controls to equipment built in the Netherlands. If Washington succeeds in applying its rules extraterritorially to Dutch-built tools, it would effectively give the US a veto over ASML's China revenue and tighten the chokehold on China's advanced chip manufacturing beyond the current EUV and advanced-DUV bans. Because ASML is the sole supplier of EUV lithography systems, any widening of controls ripples through global chip supply chains and the broader US-China tech rivalry. The proposed measures would reportedly cover not only new machine sales but also servicing and spare parts for equipment already installed in Chinese fabs — a channel that has kept older ASML tools running. US-origin content such as the lasers supplied by ASML's Cymer subsidiary in California is the hook Washington could use, mirroring the logic of the foreign direct product rule already applied to other chip tools.

rss · SCMP · Dec 14, 08:30

**Background**: ASML, based in Veldhoven in the Netherlands, is the world's only manufacturer of extreme ultraviolet (EUV) lithography scanners, the 13.5nm-light machines needed to print the most advanced chips. It also sells deep ultraviolet (DUV) immersion systems, which Chinese fabs have continued to buy in volume. ASML acquired San Diego-based Cymer in 2013 to accelerate EUV development; Cymer supplies the light sources that generate the laser plasma used in both DUV and EUV scanners, which is why some ASML machines contain significant US-origin technology subject to American export law.

<details><summary>References</summary>
<ul>
<li><a href="https://www.asml.com/en/company/about-asml/cymer">Cymer - Supplying the semiconductor industry - ASML</a></li>
<li><a href="https://en.wikipedia.org/wiki/EUV_lithography">EUV lithography - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#ASML`, `#export controls`, `#semiconductors`, `#US-China tech war`, `#chipmaking equipment`

---

<a id="item-5"></a>
## [China-led team clears key hurdle to commercializing perovskite solar panels](https://www.scmp.com/plus/tech/big-tech/article/3377953/china-powers-ahead-next-generation-solar-panels) ⭐️ 7.0/10

This summer, a China-led research team announced it had cleared what it described as the last major hurdle to commercializing the most promising alternative to conventional silicon solar panels, widely understood to be perovskite-based photovoltaics. The team framed the advance as removing the main obstacle that has kept this next-generation cell technology from mass production. Perovskite cells have already beaten single-junction silicon in the lab, with silicon-perovskite tandem designs reaching 34.85% efficiency versus silicon's roughly 29% theoretical ceiling, so a manufacturable version could sharply lower the cost of solar power. Because China already dominates global silicon PV manufacturing, a Chinese-led commercialization path would likely cement and extend its lead across the renewable energy supply chain. Silicon photovoltaic panels are capped by the Shockley–Queisser limit at about 29.4% theoretical efficiency, and while LONGi Green Energy has reached a record 28.29% in the lab, commercially sold modules typically deliver only around 22%. Perovskite's own well-known weaknesses — long-term stability, sensitivity to moisture, and the toxicity of lead used in the most efficient formulations — are the issues any commercialization claim must ultimately address.

rss · SCMP · Dec 14, 06:29

**Background**: Silicon has dominated photovoltaics for decades, but a single p–n junction of silicon can only convert so much sunlight: the Shockley–Queisser limit caps practical single-junction efficiency at roughly 29%, and commercial panels fall well below that. Perovskite solar cells use a hybrid organic–inorganic lead or tin halide crystal as the light-absorbing layer; they are cheap to produce and their lab efficiencies have climbed from 3.8% in 2009 to about 27% in 2025, the fastest advance of any solar technology. Stacking a perovskite layer on top of silicon in a "tandem" cell lets each material absorb different parts of the solar spectrum, pushing efficiencies above the silicon ceiling — which is why perovskite is seen as the most credible successor to today's panels.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Perovskite_solar_cell">Perovskite solar cell</a></li>
<li><a href="https://en.wikipedia.org/wiki/Shockley–Queisser_limit">Shockley–Queisser limit - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/LONGi_Green_Energy_Technology">LONGi Green Energy Technology</a></li>

</ul>
</details>

**Tags**: `#solar panels`, `#photovoltaics`, `#perovskite solar cells`, `#China`, `#renewable energy`

---

<a id="item-6"></a>
## [New Server Setup Guide Sparks Debate on Timezones, Ansible, and WireGuard](https://david.alvarezrosa.com/posts/first-steps-on-a-new-server/) ⭐️ 6.0/10

David Álvarez-Rosa published a practical walkthrough on his blog titled "First steps on a new server," covering the initial hardening and configuration steps a sysadmin should take on a freshly provisioned machine. The post drew heavy attention on Hacker News, accumulating roughly 537 points and 250 comments. Server bootstrapping is one of the most repeated tasks in operations work, so small disagreements about defaults — system timezone, whether to script the setup, and how to expose SSH — quickly become widely relevant. The thread effectively serves as a crowd-sourced review of common baseline practices for self-hosted and cloud servers. The most upvoted objection argues that system time should stay in UTC and that user-facing timezones belong in per-application configuration, since a local timezone with DST complicates log correlation and event timestamps. Other commenters recommend replacing ad-hoc command sheets with Ansible playbooks, fronting SSH and self-hosted services like Immich behind WireGuard or Tailscale, and swapping nginx plus certbot for Caddy.

hackernews · dalvrosa · Dec 13, 14:28 · [Discussion](https://news.ycombinator.com/item?id=50876802)

**Background**: A freshly installed Linux server typically ships with permissive defaults: password-based SSH login, an open firewall, and no automatic security updates, so guides like this one walk through creating a non-root user, installing SSH keys, and enabling a firewall. Ansible is an agentless configuration management tool that records those steps in reusable playbooks instead of manual commands. WireGuard is a modern VPN protocol that runs over UDP with a deliberately small codebase and modern cryptography (ChaCha20, Curve25519, BLAKE2s), which makes it a popular way to hide services such as SSH from the public internet entirely.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/WireGuard">WireGuard - Wikipedia</a></li>
<li><a href="https://www.wireguard.com/">WireGuard: fast, modern, secure VPN tunnel</a></li>
<li><a href="https://www.digitalocean.com/community/conceptual-articles/an-introduction-to-configuration-management-with-ansible">An Introduction to Configuration Management with Ansible</a></li>

</ul>
</details>

**Discussion**: Commenters largely agreed with the guide's direction but pushed back on details: harshreality argued that changing the system timezone is a mistake and UTC should remain the default, cube00 said Ansible playbooks beat a sheet of commands and pair well with cloud-init for fast rebuilds, and BoppreH recommended putting SSH itself behind WireGuard or Tailscale so untrusted machines cannot even attempt brute-force attacks. bastawhiz added a strong plug for Caddy over nginx plus certbot, saying it "just worked" on a sizable setup at the first try.

**Tags**: `#sysadmin`, `#server-setup`, `#devops`, `#security`, `#ansible`

---

<a id="item-7"></a>
## [Google Fi Adds Verizon as Second 5G Network, Restoring Auto-Switching](https://blog.google/products-and-platforms/products/google-fi-wireless/super-network/) ⭐️ 6.0/10

Google Fi has added support for a second 5G network, which the company declined to name but which users quickly identified as Verizon by comparing the updated coverage map against known footprints. The change restores automatic network switching for Fi subscribers, a capability that had effectively disappeared once T-Mobile absorbed Sprint and then U.S. Cellular. For Fi subscribers this means fewer dead zones: the service can now fall back to Verizon when T-Mobile coverage is weak, both in dense urban areas and in rural regions. It also signals that Google is willing to keep investing in its MVNO rather than letting it decay into a single-carrier reseller, a notable move given how consolidated the US wireless market has become. Fi implements the switching through Multiple Enabled Profiles (MEP) on a single SIM rather than the dual-SIM dual-standby (DSDS) approach used by rivals such as US Mobile, though at the radio level both effectively home on two networks and route data to the best one available. Google has not publicly named Verizon, and the feature depends on compatible devices — notably Pixel and other eSIM-capable phones.

hackernews · pcvetkovski · Dec 13, 18:56 · [Discussion](https://news.ycombinator.com/item?id=50879762)

**Background**: Google Fi (originally Project Fi) is a mobile virtual network operator, meaning it owns no spectrum or towers of its own and instead resells access purchased wholesale from real carriers. When it launched in 2015 it could hop between T-Mobile, Sprint and U.S. Cellular depending on which signal was strongest, which was one of its main selling points. T-Mobile's acquisition of Sprint, completed in 2020, collapsed two of those three networks into one, and Fi later dropped U.S. Cellular as well, leaving a single carrier and nothing to switch between. Adding a second network back pushes Fi closer to its original design.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Google_Fi_Wireless">Google Fi Wireless - Wikipedia</a></li>
<li><a href="https://coveragecritic.com/2020/07/08/google-fi-after-the-t-mobile-sprint-merger/">Google Fi After The T-Mobile & Sprint Merger - Coverage Critic</a></li>
<li><a href="https://www.androidpolice.com/google-fi-network-switching-in-2026/">Google Fi's network switching returns with a new carrier ...</a></li>

</ul>
</details>

**Discussion**: Commenters pieced together that the unnamed network is Verizon from the coverage map and welcomed the return of switching, with several noting T-Mobile still has dead spots even in populated areas. Others were less positive about Fi itself — one long-time user described repeated service outages and unhelpful support — and pointed to US Mobile's dual-SIM approach as a more mature alternative, while one commenter noted the MEP-versus-DSDS distinction is largely meaningless at the physical layer.

**Tags**: `#google-fi`, `#5g`, `#mobile-networks`, `#telecom`, `#consumer-tech`

---

<a id="item-8"></a>
## [Lina Khan Discusses the Right Way to Regulate AI on Odd Lots](https://www.bloomberg.com/news/audio/2026-12-14/odd-lots-lina-khan-on-the-right-way-to-regulate-ai-podcast) ⭐️ 6.0/10

Lina Khan, who chaired the Federal Trade Commission from 2021 to 2025, appeared on Bloomberg's Odd Lots podcast at City Winery in New York to lay out her thinking on how AI should be regulated and to reflect on what her FTC tenure accomplished. The conversation came roughly three years after her first Odd Lots appearance in 2023, and in her current role as chair of the New York City Economic Development Corporation, a position she took up in July 2026. Khan was among the most aggressive antitrust and consumer-protection enforcers in recent US history, so her argument that existing law is largely sufficient for AI carries real weight as Washington debates whether AI needs bespoke legislation. Her pivot into local economic development also illustrates how AI policy fights are increasingly playing out at the city and state level rather than only in federal agencies. Khan's stated position favors using existing consumer-protection, product-liability and antitrust tools rather than granting AI companies special exemptions — an approach often framed as rejecting "AI exceptionalism." Critics of that stance argue that even well-crafted rules are ineffective without adequate enforcement mechanisms and resources behind them.

rss · Bloomberg Markets · Dec 14, 09:00

**Background**: Lina Khan became widely known for her 2017 Yale Law Journal article "Amazon's Antitrust Paradox," which argued that the consumer-welfare standard had failed to capture the harms of concentrated platform power. She chaired the FTC from 2021 to 2025, a tenure marked by ambitious antitrust litigation and rulemaking. In July 2026, New York City Mayor Zohran Mamdani named her chair of the NYCEDC, a public-benefit corporation that promotes economic growth across the five boroughs and manages city-owned real estate and incentive programs. Odd Lots is Bloomberg's podcast covering markets, economics and policy.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Lina_Khan">Lina Khan - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/New_York_City_Economic_Development_Corporation">New York City Economic Development Corporation</a></li>
<li><a href="https://thebigturbo.com/post/2026/lina-khan-on-doomer-panic-and-ending-ai-exceptionalism/">Lina Khan on AI Regulation - TheBigTurbo</a></li>

</ul>
</details>

**Tags**: `#AI regulation`, `#tech policy`, `#antitrust`, `#Lina Khan`, `#podcast`

---

<a id="item-9"></a>
## [Anthropic survey of 490,074 Claude users finds AI safety is top request](https://techcrunch.com/2026/12/13/claude-users-biggest-request-is-ai-safety/) ⭐️ 6.0/10

Anthropic surveyed 490,074 users of Claude and Claude Code about how AI has affected their lives and what they want from the company, and the single biggest request that emerged was AI safety. The company published the results in a report covered by TechCrunch on December 13, 2026. The result is notable because it comes from a very large sample of actual, self-selected product users rather than the general public, suggesting safety is not just a concern of regulators and researchers but a mainstream demand from people who use AI tools daily. It gives Anthropic a user-driven argument for positioning safety work as a product priority amid intense competition among frontier model labs. The survey covers both the Claude consumer app and Claude Code, Anthropic's agentic coding tool that reads codebases, edits files and runs commands in the terminal, IDE, desktop app and browser. The published details are sparse: the excerpt does not describe how the respondents were sampled, what other requests ranked below safety, or how the results were weighted.

rss · TechCrunch · Dec 13, 19:33

**Background**: AI safety is an interdisciplinary field focused on preventing accidents, misuse, or other harmful consequences from AI systems, covering problems such as unreliable behavior, malicious use like fraud and cyberattacks, and loss of human control over powerful models. Anthropic has built its public identity around this area, branding itself as a safety-focused lab while shipping increasingly capable models. Large-scale user surveys of this kind are one way AI companies try to show that their safety priorities reflect what customers actually want, not only internal policy.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/AI_safety">AI safety - Wikipedia</a></li>
<li><a href="https://hai.stanford.edu/ai-definitions/what-is-ai-safety">What is AI Safety? - Stanford HAI</a></li>
<li><a href="https://code.claude.com/docs/en/overview">Overview - Claude Code Docs</a></li>

</ul>
</details>

**Tags**: `#AI safety`, `#Anthropic`, `#Claude`, `#user survey`, `#AI policy`

---