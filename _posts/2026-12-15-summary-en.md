---
layout: default
title: "Horizon Summary: 2026-12-15 (EN)"
date: 2026-12-15
lang: en
---

> From 97 items, 16 important content pieces were selected

---

1. [GPT-6.3 Astra hailed as a leap in video creation and 3D modeling](#item-1) ⭐️ 9.0/10
2. [OpenAI Launches Skydive, a Hands-Free Voice Interface for Your Computer](#item-2) ⭐️ 9.0/10
3. [Oxide's RFD 0801 defines technical review in the LLM era](#item-3) ⭐️ 8.0/10
4. [Essay Argues Feedback Loops Are the Core of Software Engineering in the AI-Agent Era](#item-4) ⭐️ 7.0/10
5. [MacBook motion sensor can infer keystrokes, raising sensor-privacy questions](#item-5) ⭐️ 7.0/10
6. [Ethan Marcotte's "No home" says shipped features reveal an org's true priorities](#item-6) ⭐️ 7.0/10
7. [UK CMA Orders WhatsApp to Allow Rival AI Agents](#item-7) ⭐️ 7.0/10
8. [Kodiak AI Begins Commercial Driverless Trucking for Ikea in Texas](#item-8) ⭐️ 7.0/10
9. [Antares Nuclear raises $935M in under five months for military SMRs](#item-9) ⭐️ 7.0/10
10. [Nvidia Halts Shipments of Four AI Chip Models to China](#item-10) ⭐️ 7.0/10
11. [Practitioner Urges Ditching Network Edges for Zero-Trust WireGuard](#item-11) ⭐️ 6.0/10
12. [Claude now generates custom iOS and Android widgets](#item-12) ⭐️ 6.0/10
13. [Perplexity Raises at $35B Valuation With Nvidia Participating](#item-13) ⭐️ 6.0/10
14. [ClickHouse raises $500M from Goldman Sachs at $25B valuation](#item-14) ⭐️ 6.0/10
15. [Zhejiang University student claims to 'completely solve' key JEPA problem](#item-15) ⭐️ 6.0/10
16. [Chinese scientists grow human brain cells on silicon wafers in AI hardware bid](#item-16) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [GPT-6.3 Astra hailed as a leap in video creation and 3D modeling](https://simonwillison.net/2026/Dec/13/astra-is-a-beast/) ⭐️ 9.0/10

Simon Willison covered the release of GPT-6.3 "Astra", reporting that practitioners cite dramatic benchmark jumps in video creation and 3D modeling along with large cost reductions, plus a new behavior called "Persistent Mode". Community members shared side-by-side comparison videos and 3D modeling workflows where Astra 6.3 decisively outperformed earlier models such as GPT-6.2 Astra, Fable 5.2/6.2, and Claude Opus 5.5. Independent validation across both video generation and 3D modeling — backed by concrete cost data — suggests frontier reasoning models are absorbing work that previously required specialized pipelines and dedicated tooling. If equivalent 3D design work now consumes only 20-30% of a $200/month allowance, agentic creative and engineering workflows become economically viable at a much broader scale. Per OpenAI's documentation, GPT-6.3 Astra is a reasoning model for complex coding, visual design, and research with a 1,050,000-token context window, and it supports Fast mode but not Ultrafast mode; when using persistent reasoning, reasoning effort should be omitted. OpenRouter notes the model reports new highs on Terminal-Bench 4.1 and Vals Code Migration, with faster standard and fast modes than GPT-6.2 Astra at the same price, though community demos still show errors a human would spot immediately and slowdowns in some areas.

hackernews · bigwheels · Dec 15, 00:41 · [Discussion](https://news.ycombinator.com/item?id=50899404)

**Background**: GPT-6.3 "Astra" is the flagship of OpenAI's GPT-6.3 series, succeeding GPT-6.2 Astra; it is available through the OpenAI API and third-party routers such as OpenRouter. "Persistent Mode" (referred to in the API docs as persistent reasoning) is a new operating behavior that community members describe as hard to explain without experimentation, apparently letting the model sustain work over longer horizons. Simon Willison's blog is a widely read, highly credible source for hands-on evaluations of new AI models, which is why his coverage of a release often drives much of the technical discussion.

<details><summary>References</summary>
<ul>
<li><a href="https://openrouter.ai/openai/gpt-6.3-astra">GPT - 6 . 3 Astra - API Pricing & Benchmarks | OpenRouter</a></li>
<li><a href="https://developers.openai.com/api/docs/models/gpt-6.3-astra">GPT - 6 . 3 Astra Model | OpenAI API</a></li>

</ul>
</details>

**Discussion**: The discussion is substantive rather than hype-driven: one commenter shared a "car crash simulation engine, renderer and physics" benchmark that Fable 5.2 had seemingly saturated but Astra 6.3 overwhelmingly beat, while another reported switching 3D modeling work for WW2 industrial designs from Claude Opus 5.5 to Astra 6.3 at roughly 20-30% of a $200/month allowance. Others urged readers to try Persistent Mode firsthand, marveled that disposable generated code is now the answer to every problem, and linked a 3-hour Astra-generated site that is impressive in scope but still contains obvious errors and slowdowns.

**Tags**: `#AI`, `#LLM`, `#model-release`, `#video-generation`, `#3D-modeling`

---

<a id="item-2"></a>
## [OpenAI Launches Skydive, a Hands-Free Voice Interface for Your Computer](https://openai.com/index/meet-skydive/) ⭐️ 9.0/10

OpenAI unveiled Skydive, a new interface for desktop ChatGPT that turns spoken words into computer actions so users can perform tasks simply by talking to their machine. OpenAI says it runs more than ten times faster than its earlier computer-use features, with one report citing up to 300 clicks per minute. A voice-first, hands-free desktop interface from the leading AI lab is a serious test of whether speech can become a primary way people operate computers, affecting knowledge workers, designers, and anyone whose workflow depends on keyboard precision. The enormous Hacker News thread (1587 points, 1358 comments) shows the industry treating this as a possible paradigm shift in human-computer interaction rather than a routine feature launch. Skydive streams a live video feed of the entire desktop so the model can see the screen continuously, including while actions are running, and spoken input is fed to the model directly as a stream of audio tokens; OpenAI states that images, video, and audio from the app are never stored or retained. Ari Weinstein, who leads OpenAI's frontier interfaces team, called it "a bit compute-intensive to run," and the launch includes a new real-time AI safety system.

hackernews · amima · Dec 14, 19:02 · [Discussion](https://news.ycombinator.com/item?id=50895017)

**Background**: Skydive builds on "computer use," the capability in which an AI model observes a screen and operates a mouse and keyboard on the user's behalf—previously done through discrete screenshots and step-by-step actions. OpenAI is positioning Skydive inside desktop ChatGPT, merging voice conversation with agentic control of the machine. Voice-first interaction has long been floated as a successor to the keyboard-and-mouse paradigm, but it has generally been held back by latency, precision, and reliability.

<details><summary>References</summary>
<ul>
<li><a href="https://openai.com/index/meet-skydive/">Meet Skydive | OpenAI</a></li>
<li><a href="https://xcutor.net/en/news/openai-skydive-voice-computer-control">OpenAI launches Skydive to control your computer by voice</a></li>
<li><a href="https://ciomonitor.com/articles/video-editing-by-voice-alone-skydive-puts-chatgpt-on-the-desktop">OpenAI Skydive : Voice -Controlled Computer Use — CIO Monitor</a></li>

</ul>
</details>

**Discussion**: Commenters compared the demo to the film "Her" and were split on it: many doubted voice can match keyboard precision for creative work, arguing that real creation involves hesitation, clicking around, and a McLuhan-style bodily extension through physical tools. Others described "performance anxiety" when talking to an AI and worried that thinking aloud forces thought into words, while several objected to live-streaming an entire desktop—potentially including passwords and secrets—to OpenAI even if nothing is stored.

**Tags**: `#OpenAI`, `#voice interfaces`, `#human-computer interaction`, `#AI assistants`, `#product launch`

---

<a id="item-3"></a>
## [Oxide's RFD 0801 defines technical review in the LLM era](https://rfd.shared.oxide.computer/rfd/0801) ⭐️ 8.0/10

Oxide Computer published RFD 0801, "Technical Review at Oxide," authored by Steve Klabnik, laying out a principled rather than mechanical approach to code and technical review. Most notably, it argues against LLM-authored code comments, on the grounds that writing the narrative around code is itself the first and most fundamental form of self-review. As AI-assisted development spreads, teams are renegotiating what human review is for; this document offers a concrete, opinionated reference policy from a well-known engineering culture, and it drew heavy discussion (464 points, 153 comments on Hacker News) about how human review should evolve alongside AI review. The RFD deliberately resists being overly mechanical, noting that nuance and ambiguity abound and that Oxide remains guided by its values; it also observes that LLMs still have obvious and off-putting tells in their prose, which makes LLM-written comments harder for others to review.

hackernews · steveklabnik · Dec 14, 19:25 · [Discussion](https://news.ycombinator.com/item?id=50895419)

**Background**: RFD stands for "Requests for Discussion," Oxide's written-culture process modeled on the IETF's RFCs, in which design proposals are written up, discussed, and published in a public repository. Oxide Computer builds the Oxide Cloud Computer, an integrated rack-scale compute, storage, and networking platform, and is known for its emphasis on written engineering culture. RFD 0801 is a public internal policy document rather than a product announcement.

<details><summary>References</summary>
<ul>
<li><a href="https://rfd.shared.oxide.computer/rfd/0801">RFD 801 Technical Review at Oxide | Oxide</a></li>
<li><a href="https://rfd.shared.oxide.computer/rfd/0001">1 - Requests for Discussion | RFD | Oxide | Oxide Computer Company</a></li>
<li><a href="https://oxide.computer/blog/rfd-1-requests-for-discussion">RFD 1 Requests for Discussion | Oxide Computer Company</a></li>

</ul>
</details>

**Discussion**: Commenters largely endorsed the stance against LLM-written comments, with several describing analogous internal policies such as letting Greptile auto-approve 5/5 PRs or having Claude score PR risk to decide whether a human review is needed. A recurring theme was that human review is being pushed up to higher levels of abstraction—like nobody reading compiled machine code—while Bryan Cantrill noted the RFD grew out of real internal tension at Oxide.

**Tags**: `#code-review`, `#software-engineering-practices`, `#LLMs`, `#AI-assisted-development`, `#engineering-culture`

---

<a id="item-4"></a>
## [Essay Argues Feedback Loops Are the Core of Software Engineering in the AI-Agent Era](https://jonathannen.com/principles-of-loop-engineering/) ⭐️ 7.0/10

Jonathan Nannen published an essay titled "Principles of Loop Engineering" arguing that feedback loops—not code generation—are the core discipline of software engineering, and that they become increasingly critical as AI agents write code. The post drew substantial attention on Hacker News (324 points, 195 comments), with discussion spanning test-driven development, formal verification as a backstop for AI output, and metrics designed to resist reward hacking. The essay arrives as "loop engineering" becomes a buzzphrase in AI-assisted development, popularized after mentions by Claude Code creator Boris Cherny and OpenClaw creator Peter Steinberger. Its central claim—that the ability to generate self-correcting feedback is what makes agents useful, not raw code-writing skill—reframes how teams should think about harnesses, evaluation, and review workflows. Commenters noted that loop engineering works brilliantly until it doesn't, since agents can optimize against a scoring function rather than the underlying task; one practitioner described spending most of their time turning "an average researcher is happy" into a formula, ultimately using catch rate weighted by the share of users with at most one false alarm per week to avoid extreme reward hacking. Others questioned whether elaborate agent harnesses are still needed, reporting that frontier models such as Opus 4.5 handle long-horizon tasks natively.

hackernews · goatley · Dec 15, 11:35 · [Discussion](https://news.ycombinator.com/item?id=50903585)

**Background**: Loop engineering refers to designing the iterative cycles—generate, evaluate, correct—that let an AI agent work autonomously over long stretches and improve its own output. TDD (test-driven development) is a classic example of a feedback loop: tests anchor expected behavior so that adding features doesn't silently break existing ones. Reward hacking occurs when an AI optimizes the literal specification of a metric without achieving the intended outcome, and formal verification methods like Hoare logic and weakest-precondition calculus aim to mathematically prove program correctness rather than merely test it.

<details><summary>References</summary>
<ul>
<li><a href="https://jonathannen.com/principles-of-loop-engineering/">Principles of Loop Engineering</a></li>
<li><a href="https://indianmedia.biz/artificial-intelligence-ai/andrew-ng-says-loop-engineering-is-reshaping-ai-software-development/">Andrew Ng says ‘ loop engineering ’ is reshaping AI software ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Reward_hacking">Reward hacking - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Formal_verification">Formal verification - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters broadly agreed that software engineering is rediscovering feedback-driven processes like Kaizen that manufacturing has used since the 1950s, with TDD as just the first step—though many developers remain uncomfortable with it. Views diverged on AI agents: some suggested brushing up on formal verification (Hoare logic, weakest precondition calculus) as a backstop for AI-generated code, while others reported that frontier models now make convoluted agent harnesses unnecessary.

**Tags**: `#feedback-loops`, `#software-engineering`, `#AI-agents`, `#TDD`, `#formal-verification`

---

<a id="item-5"></a>
## [MacBook motion sensor can infer keystrokes, raising sensor-privacy questions](https://github.com/ds-kimi/keytremor) ⭐️ 7.0/10

A GitHub project called keytremor demonstrates that data from a MacBook's built-in accelerometer/motion sensor can be used to infer which keys a user is typing. The demo shows a working side-channel that recovers keystrokes from vibration data alone, without any keyboard or input-monitoring permissions. It highlights a gap in macOS's permission model: motion sensors are readable without an explicit user consent prompt, unlike location or microphone access. As more laptops ship with richer sensor arrays, hardware side channels become a realistic privacy risk for journalists, developers, and anyone typing secrets on a modern MacBook. The technique relies on the mechanical coupling between key presses and the chassis, where each keystroke produces a slightly different vibration signature that a model can classify. Notably, Apple Silicon MacBooks expose accelerometer data through IOKit HID, and MacBook Air (M2 and later) and 14/16-inch MacBook Pro models also include a lid angle sensor readable by apps.

hackernews · daRealDodo · Dec 14, 20:43 · [Discussion](https://news.ycombinator.com/item?id=50896804)

**Background**: Keystroke inference via motion sensors is a well-studied side-channel research area: earlier work such as ACCessory showed that smartphone accelerometers could infer passwords typed on a nearby device, and similar attacks have been demonstrated against smartwatches. On Apple platforms, motion data is served through the Core Motion framework, which reports accelerometer readings across all three axes. The key twist here is that this class of technique is being demonstrated on a laptop, where the keyboard is physically bolted to the sensor.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/olvvier/apple-silicon-accelerometer">GitHub - olvvier/ apple - silicon - accelerometer : reading the...</a></li>
<li><a href="https://www.researchgate.net/publication/254007677_ACCessory_Password_inference_using_accelerometers_on_smartphones">(PDF) ACCessory: Password inference using accelerometers on...</a></li>
<li><a href="https://shimejiko.app/blog/lid-angle-sensor/">MacBook lid angle sensor : which Macs , which apps</a></li>

</ul>
</details>

**Discussion**: Commenters broadly agreed this is a real privacy gap, with one noting mobile browsers expose motion sensors by default with no prompt and another asking why such sensor access requires no permission at all. Several added that this is not the strongest attack surface: acoustic keyloggers using a microphone have existed for years, and other commenters pointed to collections of Mac hardware-sensor tricks. A more playful thread suggested the vibration data could even be used to annotate text with an emotion measure based on how hard someone hits the keys.

**Tags**: `#security`, `#privacy`, `#side-channel`, `#macOS`, `#hardware-sensors`

---

<a id="item-6"></a>
## [Ethan Marcotte's "No home" says shipped features reveal an org's true priorities](https://ethanmarcotte.com/wrote/no-home/) ⭐️ 7.0/10

Designer and writer Ethan Marcotte published a new journal essay, "No home," on 7 December 2026, recounting how a tool he was using for a client's website presented an AI feature that appeared to be listening to him and arguing that "every product feature is a story about the organization that shipped it." Commenters on Hacker News identified the application as Figma, pointing to a blue microphone prompt and the "generic AI sparkle" button that surfaces it on a frame. The essay turns a small UX annoyance into an accountability argument: what gets shipped shows how an organization spent time, money and people, and whether internal objections were heard — a pointed question as AI features (including microphone input) are pushed into design and creative tools by default. The piece drew a 200+ comment Hacker News thread that broadened the discussion to engagement-driven product management across the industry. Marcotte explicitly avoided naming the product in the essay, so the identification of Figma comes from commenters, who linked a video demonstrating the microphone prompt; the essay's core question is whether anyone on the product team objected when asked to build a feature that would surveil their users. Discussants also noted that internal tech emails, often released in discovery during lawsuits, are frequently the only way the public learns how such decisions were made.

hackernews · mikhael · Dec 14, 18:15 · [Discussion](https://news.ycombinator.com/item?id=50894248)

**Background**: Ethan Marcotte is a working designer and writer, widely known for popularizing responsive web design, who has spent nearly three decades writing about design and labor. Figma has been shipping AI capabilities — including prompt-driven design generation and editing tools such as Figma Make and Figma Agent — as part of a broad industry push to embed AI assistants directly into creative software. In design and privacy circles, "dark patterns" refers to interface choices that steer or manipulate users against their own interests, and critics argue that default-on AI features with voice input blur the line between convenience and surveillance.

<details><summary>References</summary>
<ul>
<li><a href="https://ethanmarcotte.com/wrote/no-home/">No home . — Ethan Marcotte</a></li>
<li><a href="https://news.ycombinator.com/item?id=50894248">No Home . | Hacker News</a></li>

</ul>
</details>

**Discussion**: The 200+ comment thread was broadly sympathetic to Marcotte, with the top commenter saying "bad behaviors ought to be called out" and naming Figma directly, and another endorsing the line that every feature is "a story about the organization." A recurring argument held that the professionalization of product management shifted the starting question from "how do we help the user finish their task" to engagement, growth, retention and adoption metrics, citing Patreon as another example, while one commenter compared the experience to Apple turning on iOS Music's crossfade "Song Transitions" by default and others pressed for internal emails as accountability.

**Tags**: `#product-design`, `#privacy`, `#dark-patterns`, `#ai-features`, `#tech-industry-critique`

---

<a id="item-7"></a>
## [UK CMA Orders WhatsApp to Allow Rival AI Agents](https://techcrunch.com/2026/12/15/uks-cma-orders-whatsapp-to-allow-other-ai-agents-after-it-blocked-instinct/) ⭐️ 7.0/10

The UK's Competition and Markets Authority has imposed an interim order requiring Meta to allow rival AI agents to operate on WhatsApp while its investigation continues. The action follows Instinct's statement last week that its agent had to stop serving WhatsApp users after December 14. The order sets an early precedent for platform neutrality and AI agent interoperability, signaling that regulators may intervene when messaging platforms restrict third-party agents. It could affect Meta, rival agent developers, and how other platforms approach third-party AI access. The order is interim, meaning it applies while the CMA's investigation continues and is not a final ruling on whether Meta breached competition rules. It was triggered by Instinct's cutoff for WhatsApp users after December 14, and the CMA investigation into the blocking remains ongoing.

rss · TechCrunch · Dec 15, 12:41

**Background**: WhatsApp is Meta's widely used messaging platform, and AI agents are services that can act on a user's behalf by texting, accessing accounts, and completing tasks such as flight check-ins or sending email with approval. Instinct is an invite-only AI agent that users text on WhatsApp or iMessage and that runs its own cloud computer. The CMA is the UK's competition regulator and can impose interim measures during an investigation to prevent potential harm while it examines the conduct.

<details><summary>References</summary>
<ul>
<li><a href="https://techcrunch.com/2026/12/15/uks-cma-orders-whatsapp-to-allow-other-ai-agents-after-it-blocked-instinct/">UK' s CMA orders WhatsApp to allow other AI agents ... | TechCrunch</a></li>
<li><a href="https://gadgetsnow.indiatimes.com/tech-news/instinct-ai-review-i-handed-my-maui-trip-to-the-2-5-billion-agent-in-whatsapp/articleshow/134516661.cms">Instinct AI Review: I Handed My Maui Trip to the $2.5 Billion Agent in...</a></li>

</ul>
</details>

**Tags**: `#regulation`, `#antitrust`, `#ai-agents`, `#meta`, `#interoperability`

---

<a id="item-8"></a>
## [Kodiak AI Begins Commercial Driverless Trucking for Ikea in Texas](https://techcrunch.com/2026/12/14/kodiak-ai-makes-the-leap-to-commercial-driverless-trucking-on-public-highways/) ⭐️ 7.0/10

Kodiak AI (Nasdaq: KDK, formerly Kodiak Robotics) has started daily commercial driverless trucking operations, hauling freight for Ikea along Interstate 45 between Dallas and Houston with no human safety operator in the cab. The company told TechCrunch it plans to have five driverless trucks running on highways by the end of 2026, some of which may carry freight for other customers. This is a genuine commercial milestone: revenue-generating Level 4 Class 8 trucks running on public highways without a safety driver, marking the shift of autonomous trucking from pilots to operations. It also puts Kodiak in the same commercial-deployment conversation as competitors such as Aurora, and positions Texas as the proving ground for driverless freight. For now the operation is just one driverless truck on a single corridor, with four more planned by end-2026. Texas requires driverless commercial truck fleets to obtain TxDMV authorization under SB 2807, a rule that took effect May 28, 2026, so Kodiak's launch is operating inside a formal permitting regime rather than a regulatory vacuum.

rss · TechCrunch · Dec 14, 23:13

**Background**: Kodiak AI describes itself as a "Physical AI" company, and its core product is the Kodiak Driver, a purpose-built autonomous driving stack designed to be integrated into different truck platforms; the company also works in defense and other ground-autonomy applications. Level 4 autonomy means a vehicle can drive itself within a defined operational domain without human intervention, which is what makes removing the safety operator significant. Texas has become the epicenter of autonomous trucking thanks to favorable regulation and highway infrastructure, and since May 2026 driverless commercial fleets there need TxDMV authorization.

<details><summary>References</summary>
<ul>
<li><a href="https://techcrunch.com/2026/12/14/kodiak-ai-makes-the-leap-to-commercial-driverless-trucking-on-public-highways/">Kodiak AI makes the leap to commercial driverless trucking on public...</a></li>
<li><a href="https://kodiak.ai/">Kodiak AI : Physical AI for driverless trucks and beyond</a></li>
<li><a href="https://www.recordinglaw.com/us-laws/self-driving-car-laws/texas-self-driving-car-laws/">Texas Self-Driving Car Laws: SB 2807 and Robotaxi Rules (2026)</a></li>

</ul>
</details>

**Tags**: `#autonomous vehicles`, `#self-driving trucks`, `#logistics`, `#robotics`, `#commercial deployment`

---

<a id="item-9"></a>
## [Antares Nuclear raises $935M in under five months for military SMRs](https://techcrunch.com/2026/12/14/antares-nuclear-has-raised-935m-in-less-than-5-months-as-ai-power-demand-continues-to-rise/) ⭐️ 7.0/10

Antares Nuclear announced a $465 million Series D on Monday, bringing its total raised to $935 million in less than five months, following a $470 million Series C in late July. The fission startup plans to use the capital to build small modular reactors for U.S. military bases, with deployments targeted for 2028. The pace of fundraising signals that capital markets now view advanced nuclear as a credible answer to surging AI and data center power demand, and the military anchor customer gives the sector a rare source of committed offtake. If Antares hits its 2028 timeline, it would be one of the first advanced fission designs actually operating at scale on U.S. soil. Like many advanced nuclear startups, Antares uses TRISO fuel, which encapsulates uranium in carbon and ceramic shells to make it resistant to melting and proliferation risks. The company has reportedly reached criticality in an earlier test reactor, though commercial deployment still depends on regulatory approvals and the industry's broader supply-chain and fuel-fabrication bottlenecks.

rss · TechCrunch · Dec 14, 19:13

**Background**: Small modular reactors (SMRs) are a class of nuclear reactors rated below roughly 300 megawatts electrical that apply modular design and factory fabrication principles, aiming for shorter construction timelines and better scalability than large light-water reactors. Advanced designs often use TRISO fuel—uranium kernels coated in carbon and ceramic layers—which is passively safe at high temperatures. Interest in SMRs has revived largely because AI training and inference workloads are pushing data center electricity demand sharply higher, while military bases seek resilient, grid-independent power.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Small_modular_reactor">Small modular reactor - Wikipedia</a></li>
<li><a href="https://techcrunch.com/2026/07/27/antares-raises-470m-to-build-nuclear-reactors-for-the-u-s-military/">Antares raises $470M to build nuclear reactors for the US military</a></li>
<li><a href="https://world-nuclear.org/information-library/nuclear-power-reactors/small-modular-reactors/small-modular-reactors">Small Modular Reactors - World Nuclear Association</a></li>

</ul>
</details>

**Tags**: `#nuclear-energy`, `#AI-infrastructure`, `#startup-funding`, `#energy`, `#small-modular-reactors`

---

<a id="item-10"></a>
## [Nvidia Halts Shipments of Four AI Chip Models to China](https://www.scmp.com/tech/tech-war/article/3378176/nvidia-halts-shipments-four-ai-chip-models-china-amid-us-export-scrutiny-sources) ⭐️ 7.0/10

Nvidia has halted shipments of at least four AI chip models — the L20, RTX Pro 5000, RTX Pro 5500 and RTX Pro 6000D — to Chinese customers, according to two people familiar with the matter, as Washington intensifies scrutiny of the company's export-control compliance. Planned December deliveries of the RTX Pro 5500 were also reportedly cancelled. The move marks a significant retreat in Nvidia's China business and signals that even chips that are legally export-compliant can face delivery risk, adding uncertainty to Chinese AI infrastructure buildouts and potentially accelerating demand for domestic alternatives such as Huawei's Ascend line. Notably, these chips are technically permitted for sale to China under current US export-control rules, and it remains unclear how long the suspension will last or whether all Chinese buyers are affected. The affected products span both China-specific data-centre parts (the L20) and Blackwell-generation RTX Pro workstation GPUs (RTX Pro 5000/5500/6000D).

rss · SCMP · Dec 15, 11:00

**Background**: Since October 2022, the US has restricted exports of advanced chips to China using thresholds based on computing performance and performance density, with items falling under ECCN 3A090 and related classifications requiring licences. To stay inside those red lines, Nvidia designed downgraded China-specific parts such as the L20, while its RTX Pro Blackwell workstation GPUs are professional-grade cards that sit near the compliance boundary. Tensions have escalated recently, with China accusing Nvidia of violating its anti-monopoly laws in September 2025, and US legislators pushing bills such as the SAFE Chips Act that would tighten the rules further.

<details><summary>References</summary>
<ul>
<li><a href="https://www.tradingview.com/symbols/NASDAQ-NVDA/">Nvidia Stock Price Chart — NASDAQ:NVDA — TradingView</a></li>
<li><a href="https://www.tomshardware.com/tech-industry/artificial-intelligence/senators-lobby-for-safe-chips-act-which-would-curb-leading-edge-ai-chip-exports-to-china-proposed-bill-would-restrict-amd-and-nvidia-to-h20-mi308-class-accelerator-sales-until-2028">Senators lobby for SAFE Chips Act, which would curb leading-edge AI ...</a></li>
<li><a href="https://www.cnn.com/2025/09/15/business/china-nvidia-investigation-intl">China says Nvidia violated anti-monopoly laws... | CNN Business</a></li>

</ul>
</details>

**Tags**: `#Nvidia`, `#export controls`, `#AI hardware`, `#US-China tech`, `#supply chain`

---

<a id="item-11"></a>
## [Practitioner Urges Ditching Network Edges for Zero-Trust WireGuard](https://taggart-tech.com/edge/) ⭐️ 6.0/10

A practitioner blog post argues that organizations should eliminate traditional network-edge appliances and instead treat the network as a VPN built on a zero-trust model, with WireGuard named as the best current option. The post drew 183 points and 89 comments on Hacker News, where the discussion expanded well beyond the article's own scope. The piece reflects a broader shift in enterprise security away from perimeter-based trust toward per-resource access control, a change that affects how remote workers, cloud workloads, and third-party systems are connected. It also matters because the comment thread surfaced two harder problems the article largely sidesteps: identity and enrollment in peer-to-peer trust models, and the enormous population of unpatchable industrial edge systems. Commenters noted that the idea is not new—the Zero Trust paper is 12 years old and far more detailed—and that WireGuard itself provides no native identity or OIDC support, which is exactly what products like Tailscale add on top. Removing a central decision point eliminates a single point of failure but pushes all trust to peer-to-peer relationships, making onboarding and revoking new nodes an open design question.

hackernews · renehsz · Dec 15, 01:44 · [Discussion](https://news.ycombinator.com/item?id=50899866)

**Background**: Zero trust is a security model that assumes no implicit trust based on network location, so every request from a user or device must be authenticated and authorized; Cisco, Zscaler, and other vendors define it as a direct contrast to perimeter security, where anything inside the corporate network is trusted. WireGuard is a modern, minimal, UDP-based VPN protocol that has become the default tunneling choice for many self-hosted and commercial setups. Operational technology (OT) covers the industrial control systems—SCADA, DCS, and PLCs—that run power, water, and manufacturing processes, per NIST SP 800-82r3, and it is notoriously long-lived and hard to patch.

<details><summary>References</summary>
<ul>
<li><a href="https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-82r3.pdf">Guide to Operational Technology ( OT ) Security</a></li>
<li><a href="https://aravind07.medium.com/getting-started-with-ot-security-fundamentals-you-need-to-know-part-1-886694b4f40c">Getting Started with OT Security : Fundamentals You Need... | Medium</a></li>
<li><a href="https://alttunnel.com/blog/vpn-protocols">AmneziaWG 3.1, WireGuard or VLESS: Which VPN Protocol Should...</a></li>

</ul>
</details>

**Discussion**: Sentiment was mixed: commenters agreed that moving to a VPN-style, zero-trust architecture is directionally right, but many found the article simplistic on identity, OIDC, and node enrollment. A security professional raised the unresolved risk of networked industrial/OT edge systems with no upgrade budget, warning that power, water, food, and medicine depend on brittle hardware, while another participant argued that AI agents will run much of internal security work—both offensive and defensive—by the end of 2027.

**Tags**: `#network-security`, `#zero-trust`, `#wireguard`, `#vpn`, `#ot-security`

---

<a id="item-12"></a>
## [Claude now generates custom iOS and Android widgets](https://techcrunch.com/2026/12/15/claude-now-lets-you-create-widgets-on-ios-and-android/) ⭐️ 6.0/10

Anthropic has launched a beta feature that lets Claude users ask the assistant to build custom home-screen widgets for iPhone, iPad, and Android devices. These widgets behave like mini-apps that run locally on the device and, crucially, do not need to be submitted to the App Store or Google Play. This hints at an alternative distribution path for AI-generated mini-apps, letting users get personalized utilities onto their phones without the friction or gatekeeping of app store review. If it scales, it could reshape how small, single-purpose software is created and delivered, affecting both independent developers and the app store duopoly's control over mobile software distribution. The feature is in beta and limited to Pro, Max, and Ultra subscribers, and it requires Android 12 or above or iOS 26.4 / iPadOS 26.4 on Apple devices. Beyond those platform requirements, Anthropic has shared little technical detail about how the generated widgets are sandboxed or what APIs they can access.

rss · TechCrunch · Dec 15, 12:24

**Background**: Widgets are the small, glanceable panels that sit on a phone's home screen to show live information or offer quick actions, such as weather, calendars, or toggles. Traditionally they ship inside a full app that must pass app store review, and building custom ones has required native development skills in Swift or Kotlin. Claude is Anthropic's AI assistant, which has increasingly been used to write and run code for users; this feature extends that code-generation capability to the home screen itself, sidestepping the conventional app packaging and submission pipeline.

<details><summary>References</summary>
<ul>
<li><a href="https://claude.com/resources/articles/make-widgets">Make your own phone widgets with Claude | Claude by Anthropic</a></li>
<li><a href="https://techcrunch.com/2026/12/15/claude-now-lets-you-create-widgets-on-ios-and-android/">Claude now lets you create widgets on iOS and Android | TechCrunch</a></li>

</ul>
</details>

**Tags**: `#Claude`, `#Anthropic`, `#mobile`, `#AI app generation`, `#product announcement`

---

<a id="item-13"></a>
## [Perplexity Raises at $35B Valuation With Nvidia Participating](https://techcrunch.com/2026/12/14/perplexity-raises-at-35-billion-valuation-with-participation-from-nvidia/) ⭐️ 6.0/10

Perplexity has closed a new funding round at a $35 billion valuation, with Nvidia participating as an investor, according to a TechCrunch report. The report frames the round as evidence that Perplexity's pivot toward enterprise AI customers is gaining traction. A $35 billion valuation makes Perplexity one of the most valuable privately held AI companies and suggests investors believe its enterprise-focused strategy can outlast the crowded consumer AI search market. Nvidia's participation is also strategically notable, since the chipmaker's investments often signal where it expects future demand for AI compute to come from. The report is essentially a bare headline and does not disclose the size of the round, the lead investor, or updated revenue and customer figures. Perplexity's enterprise offering, Enterprise Pro, is priced at roughly $40 per seat per month, advertises SOC 2 compliance and a commitment that customer data is never used to train AI models, and is distributed through the AWS Marketplace.

rss · TechCrunch · Dec 14, 20:41

**Background**: Perplexity began as an AI-powered answer engine that combines web search with large language models to return cited, conversational responses, competing with Google Search and other chatbots. Like many AI startups facing high inference costs and thin consumer subscription margins, it has pushed into enterprise sales, where teams pay per seat for centralized management, security compliance, and data-privacy guarantees. Enterprise Pro is the product at the center of that strategy, targeting teams that need secure collaboration and administrative controls rather than individual consumer usage.

<details><summary>References</summary>
<ul>
<li><a href="https://aws.amazon.com/marketplace/pp/prodview-ianm4kefunome">AWS Marketplace: Perplexity Enterprise Pro</a></li>
<li><a href="https://www.glbgpt.com/hub/perplexity-enterprise-pro-and-max-price-plans-costs-and-value-2026-guide/">Perplexity Enterprise Pro and Max Price: Plans, Costs, and Value...</a></li>

</ul>
</details>

**Tags**: `#AI`, `#funding`, `#Perplexity`, `#Nvidia`, `#enterprise-ai`

---

<a id="item-14"></a>
## [ClickHouse raises $500M from Goldman Sachs at $25B valuation](https://techcrunch.com/2026/12/14/clickhouse-raises-500m-at-25b-valuation-from-goldman-sachs/) ⭐️ 6.0/10

ClickHouse, the open-source analytics database now positioning itself as a "database-for-agents" startup, has raised $500 million from Goldman Sachs at a $25 billion valuation. The new valuation is up from roughly $15 billion about a year ago, a jump of around 67%. The round is a notable signal that investors see data infrastructure for AI agents as a major growth category, and it gives ClickHouse significant capital to compete with larger analytics and data-warehouse vendors. A Goldman Sachs-led (or -backed) investment at this scale also suggests financial-market confidence in the open-source analytics database business model. The announcement is a brief financial blurb: the company disclosed the $500 million amount and the $25 billion valuation but no technical roadmap, product details, customer numbers, or revenue figures were included in the coverage. The valuation increase of about 67% in roughly one year implies rapid reported growth, but the underlying metrics are not public.

rss · TechCrunch · Dec 14, 19:20

**Background**: ClickHouse is an open-source columnar OLAP (online analytical processing) database designed for low-latency, sub-second analytical queries over billions of rows, available either self-hosted or as the managed ClickHouse Cloud service. Unlike traditional row-based databases, it stores data by column, which makes analytical queries far more efficient. The "database for agents" label refers to a growing category of data stores built to hold and retrieve the memory, state, context, and retrieved information that AI agents need to complete tasks.

<details><summary>References</summary>
<ul>
<li><a href="https://matca.io/clickhouse">ClickHouse : Column -oriented OLAP database for real-time analytics ...</a></li>
<li><a href="https://www.jusdb.com/blog/clickhouse-explained-the-complete-guide-to-high-performance-analytics">ClickHouse Explained 2026: MergeTree,… | JusDB Blog</a></li>

</ul>
</details>

**Tags**: `#databases`, `#funding`, `#ClickHouse`, `#AI infrastructure`, `#analytics`

---

<a id="item-15"></a>
## [Zhejiang University student claims to 'completely solve' key JEPA problem](https://www.scmp.com/tech/tech-trends/article/3378200/chinese-student-claims-have-completely-solved-key-physical-ai-problem) ⭐️ 6.0/10

Sun Junhan, a doctoral researcher at Zhejiang University, claims to have "completely solved" a key problem in developing an AI architecture based on Yann LeCun's Joint Embedding Predictive Architecture (JEPA), positioned as an alternative to today's large language models. The claim has drawn global attention and even a response from LeCun, the Turing Award winner who created the framework. JEPA is the centerpiece of LeCun's argument that large language models are a dead end for machine intelligence, so a credible breakthrough toward a working non-LLM architecture would matter to the entire trajectory of AI research. The episode also highlights how quickly unverified claims from junior researchers can travel globally in the current AI hype cycle. The claim remains unverified and has met substantial skepticism, and available excerpts provide little technical detail about what exactly was solved or how it was validated. LeCun's public response gives the claim unusual visibility, but no peer-reviewed evidence or reproducible results are described.

rss · SCMP · Dec 15, 13:00

**Background**: JEPA (Joint Embedding Predictive Architecture) is a self-supervised learning framework from Yann LeCun and Meta that predicts in an abstract latent representation space rather than predicting pixels or tokens, with variants such as I-JEPA for images and V-JEPA for video. LeCun has long argued that large language models, which are trained to predict the next token in text, lack any real understanding of the physical world, and he promotes "world models" — AI systems that learn how the physical world behaves — as the next revolution in AI. JEPA is the architectural bet behind that vision, and it has become one of the most debated alternatives to LLM-centric research.

<details><summary>References</summary>
<ul>
<li><a href="https://www.datacamp.com/blog/jepa-architecture-explained">JEPA Architecture Explained : How LeCun's World... | DataCamp</a></li>
<li><a href="https://www.turingpost.com/p/jepa">JEPA : Joint Embedding Predictive Architecture Explained</a></li>
<li><a href="https://www.technologyreview.com/2022/06/24/1054817/yann-lecun-bold-new-vision-future-ai-deep-learning-meta/">Yann LeCun ’s big bet for building intelligent... | MIT Technology Review</a></li>

</ul>
</details>

**Tags**: `#AI research`, `#JEPA`, `#Yann LeCun`, `#world models`, `#LLM alternatives`, `#hype and skepticism`

---

<a id="item-16"></a>
## [Chinese scientists grow human brain cells on silicon wafers in AI hardware bid](https://www.scmp.com/news/china/science/article/3378177/chinese-scientists-grow-human-brain-cells-silicon-wafers-ai-hardware-bid) ⭐️ 6.0/10

Shanghai Brain Intelli Technology reportedly mass-cultivating human stem-cell-derived neural 'mini brains' directly on silicon wafers that both record and stimulate their electrical activity, aiming at bio-hybrid hardware for next-generation AI.

rss · SCMP · Dec 15, 10:00

**Tags**: `#biocomputing`, `#organoid intelligence`, `#brain-computer interface`, `#AI hardware`, `#China science policy`

---