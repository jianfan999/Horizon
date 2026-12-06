---
layout: default
title: "Horizon Summary: 2026-12-06 (EN)"
date: 2026-12-06
lang: en
---

> From 81 items, 10 important content pieces were selected

---

1. [Anthropic and OpenAI Jointly Disclose Cryptography Break, Withhold Methods](#item-1) ⭐️ 9.0/10
2. [Your Attention Costs $100k: How Marketing Buys Community Perception](#item-2) ⭐️ 8.0/10
3. [OpenSSH switches default generated key type to ECDSA NIST P-384](#item-3) ⭐️ 8.0/10
4. [China's Tianwen-2 probe collects first samples from asteroid 2016 HO3](#item-4) ⭐️ 8.0/10
5. [Blog Post Applies Sutton's 'Bitter Lesson' to LLM Agent Memory](#item-5) ⭐️ 7.0/10
6. [Mistral launches Vibe, a coding agent built for large codebases](#item-6) ⭐️ 7.0/10
7. [DKIM standardized in 2007 landed inside the Debian weak-key window](#item-7) ⭐️ 7.0/10
8. [Opinion piece reignites debate on why a third mobile OS can't succeed](#item-8) ⭐️ 6.0/10
9. [Hacker News Reaffirms RSS Still Works, With Homegrown Readers](#item-9) ⭐️ 6.0/10
10. [YouTube Excludes Fully AI-Generated Tracks From Subscription Payouts](#item-10) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [Anthropic and OpenAI Jointly Disclose Cryptography Break, Withhold Methods](https://www.anthropic.com/news/joint-statement-cryptography) ⭐️ 9.0/10

Anthropic and OpenAI published a joint statement announcing what appears to be a significant cryptanalytic advance affecting widely deployed public-key cryptography such as RSA and ECC, but stated that they have restricted access to the findings, tightened security around their most capable models, and will not publish their methods or exact discovery timelines. The statement leans on a Turing Award-winning cryptographer's argument that slowing legitimate research will not stop adversaries from making similar discoveries, while the labs themselves decline to release the research. RSA and ECC underpin TLS, code signing, messaging encryption and much of the financial system, so a credible attack that reduces security margins would force a broad migration of key sizes, protocols and hardware that has been decades in the making. The fact that two leading AI labs are involved also signals that frontier AI models may now be materially useful for cryptanalysis, raising uncomfortable questions about how such dual-use discoveries should be handled. Community analysis suggests the result may reduce the effective security of an N-bit elliptic curve key from roughly N/2 bits to N/3 bits, while other primitives appear unchanged, and cryptographer Daniel J. Bernstein (djb) has noted that many ECC breaks can be publicly certified — for instance by demonstrating a break of a NIST curve — without revealing the attack itself. The labs describe the work as restricted rather than published, meaning there is no peer-reviewed evidence, no reproducible artifact and no clear timeline for broader disclosure.

hackernews · aghuang · Dec 5, 17:22 · [Discussion](https://news.ycombinator.com/item?id=50775641)

**Background**: RSA and elliptic-curve cryptography (ECC) are public-key algorithms whose security rests on hard mathematical problems: factoring large integers and computing discrete logarithms over finite fields or elliptic curves. Because ECC offers equivalent security with much smaller keys, a 256-bit curve is roughly comparable to a 3072-bit RSA key, it is the default in modern protocols and devices. The field's normal norm is responsible or coordinated disclosure, where a vulnerability is shared privately with affected vendors and published after a fix window, so a claim of a break without methods, evidence or a timeline sits awkwardly against both that norm and defenders' need to assess risk.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Elliptic-curve_cryptography">Elliptic-curve cryptography - Wikipedia</a></li>
<li><a href="https://www.business-standard.com/technology/tech-news/explained-could-ai-break-rsa-2048-an-encryption-protecting-modern-banking-126113000795_1.html">Explained: Could AI break RSA -2048, an... - Business Standard</a></li>
<li><a href="https://arxiv.org/pdf/2603.06969">Securing Cryptography in the Age of Quantum Computing and AI ...</a></li>

</ul>
</details>

**Discussion**: Commenters largely pushed back on the secrecy: one top-voted argument held that since both companies found the result independently, peers with similar resources likely could too, and that defenders need details to make sound risk-management choices. Others highlighted the internal contradiction of citing a cryptographer's warning against slowing research while simultaneously withholding the research, and djb's remark that an ECC break can be certified publicly without revealing the attack was widely cited as a middle path; several also wondered whether frontier model releases would now be delayed.

**Tags**: `#cryptography`, `#AI safety`, `#responsible disclosure`, `#security`, `#RSA/ECC`

---

<a id="item-2"></a>
## [Your Attention Costs $100k: How Marketing Buys Community Perception](https://tornikeo.com/your-attention-costs-100k/) ⭐️ 8.0/10

A blog post titled "Your Attention Costs $100k" argues that roughly $100,000 (now closer to $200,000, per some commenters) is the going rate for a marketing campaign that buys attention and shapes community perception, including on developer forums like Hacker News. The piece hit the front page of HN, drawing 1,072 upvotes and 454 comments debating marketing agencies, AI-generated projects, and whether HN itself is vulnerable to orchestrated hype. The discussion matters because a startup's perceived legitimacy in developer communities is increasingly something that can be purchased, blurring the line between organic enthusiasm and paid orchestration. If readers can no longer tell a genuine launch from a bought one, the signalling value of community traction — for hiring, investing, and technical adoption — erodes for everyone. Commenters put concrete numbers on the practice: one self-described CEO of a small AI startup, posting from a throwaway account, said about 80% of the company's cash burn goes to advertising and that paid signup campaigns were its second most effective marketing channel behind a sponsored creator video. Others noted the harder-to-verify side: many small, individually innocuous signals (branding, comment seeding, timing) can add up to manufactured momentum without any single element looking fake.

hackernews · tornikeo · Dec 5, 10:41 · [Discussion](https://news.ycombinator.com/item?id=50772169)

**Background**: The "attention economy" describes a market in which human attention is the scarce resource that advertisers compete for, so firms pay to capture mindshare rather than merely to place ads. Hacker News is a natural target for such campaigns because its front page is determined by a ranking formula that weighs upvotes against the age of a submission, so a modest burst of coordinated votes early in a post's life can push it to a large audience. The comment thread's "proof of stake" framing borrows a term from blockchain consensus, where validators put capital at risk to signal honest behaviour; here it is repurposed as an analogy for spending real money to signal genuine commitment to an idea.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Proof_of_stake">Proof of stake - Wikipedia</a></li>
<li><a href="https://github.com/sangaline/reverse-engineering-the-hacker-news-ranking-algorithm/blob/master/Reverse+Engineering+the+Hacker+News+Ranking+Algorithm.ipynb">reverse-engineering-the- hacker - news - ranking - algorithm /Reverse...</a></li>
<li><a href="https://emotiva.it/en/attention-economy-in-marketing/">Why the Attention Economy Matters in Marketing - Emotiva</a></li>

</ul>
</details>

**Discussion**: Sentiment is a mix of resignation and unease. One commenter plays devil's advocate, arguing that a $100k–$200k spend could act as a useful filter against the flood of fully AI-generated GitHub repos that nobody maintains, while a throwaway startup CEO confirms the services genuinely work. Several readers say the Jev launch's explosive reception gave them an uncomfortable feeling of manufactured momentum, and others ask whether HN's existing anti-manipulation measures already protect it.

**Tags**: `#attention economy`, `#marketing manipulation`, `#Hacker News`, `#AI startups`, `#community discussion`

---

<a id="item-3"></a>
## [OpenSSH switches default generated key type to ECDSA NIST P-384](https://github.com/openssh/openssh-portable/commit/5b63da24d393ec5f08ec4371e09b692fc86587a8) ⭐️ 8.0/10

OpenSSH merged a commit changing the key type that ssh-keygen generates by default to ECDSA on the NIST P-384 curve, replacing the previous default. The very next commit adds support for composite ML-DSA-87/ECDSA P-384 signatures, signaling work toward post-quantum SSH keys. This directly affects every user who relies on ssh-keygen defaults and shifts OpenSSH's baseline further toward elliptic-curve keys. The adjacent composite ML-DSA/ECDSA work also prepares the ecosystem for post-quantum migration, which will eventually affect administrators, automation, and key-management workflows. P-384 provides roughly a 192-bit security level and is included in the NSA's CNSA suite, but many SSH guides still favor Ed25519 for general use. The nearby composite ML-DSA-87/ECDSA P-384 support matters because post-quantum signatures are larger and not universally supported, so fallback behavior and compatibility testing remain important.

hackernews · throw0101d · Dec 5, 12:51 · [Discussion](https://news.ycombinator.com/item?id=50772977)

**Background**: OpenSSH is the dominant implementation of the SSH protocol, widely used for remote login, file transfer, and automation, so ssh-keygen's default algorithm affects many users who never explicitly choose a key type. ECDSA P-384 is an elliptic-curve signature algorithm based on the NIST P-384 curve, one of the curves recognized in the NSA's CNSA suite, while Ed25519 is another modern SSH key type. ML-DSA is a NIST-standardized post-quantum signature scheme, and composite ML-DSA/ECDSA signatures combine classical and post-quantum algorithms so security holds if either one is broken.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/P-384">P-384 - Wikipedia</a></li>
<li><a href="https://www.ssh.com/blog/ssh-in-the-world-of-post-quantum-cryptography">SSH in the World of Post-Quantum Cryptography (PQC)</a></li>
<li><a href="https://goteleport.com/blog/comparing-ssh-keys/">SSH Keys Compared: RSA, ECDSA, Ed25519 - goteleport.com OpenSSH: Post-Quantum Cryptography Comparing SSH Keys: RSA, DSA, ECDSA or EdDSA Best SSH key type in 2026 (Ed25519 vs ECDSA vs RSA) | Keystash OpenSSH default/preferred ciphers, hash, etc for SSH2</a></li>

</ul>
</details>

**Discussion**: Commenters highlighted the follow-up composite ML-DSA-87/ECDSA P-384 commit and framed the change as part of a broader post-quantum transition. Some questioned why OpenSSH did not choose Curve448, citing its larger security margin and no-NSA affiliation, while others advised backing up keys and testing new keys against older servers before removing old authorized_keys entries.

**Tags**: `#OpenSSH`, `#cryptography`, `#ECDSA`, `#post-quantum`, `#security`

---

<a id="item-4"></a>
## [China's Tianwen-2 probe collects first samples from asteroid 2016 HO3](https://www.scmp.com/news/china/science/article/3376984/chinas-tianwen-2-probe-collects-first-samples-near-earth-asteroid-2016-ho3) ⭐️ 8.0/10

China's Tianwen-2 probe briefly touched down on the surface of near-Earth asteroid 2016 HO3 (also known as Kamoʻoalewa) on Saturday and collected its first samples, according to the China National Space Administration, which confirmed the feat to state news agency Xinhua. It is the first time China has gathered material from an asteroid, a step toward returning those samples to Earth. The touchdown makes China only the third country, after the United States and Japan, to collect material from an asteroid, putting Beijing into the small club of nations pursuing sample-return science. Pristine asteroid material is prized because it preserves chemistry from the early solar system, so the returned samples could sharpen understanding of how planets and organic compounds formed. 2016 HO3 is a tiny Apollo-type near-Earth asteroid roughly 27.4 metres across that rotates once every 28 minutes, and Tianwen-2 is expected to study it from orbit for months before the samples are delivered to Earth, with the mission then planned to move on to the main-belt comet 311P. The asteroid's Earth-like orbit and reddish spectrum have led some researchers to suggest it may be ejecta blasted off the Moon, though an S-type or L-type origin has not been ruled out.

rss · SCMP · Dec 5, 13:21

**Background**: A quasi-satellite is an object that orbits the Sun in roughly the same period as a planet, so it appears to hover near that planet without actually being gravitationally bound to it; 2016 HO3 is Earth's most stable known quasi-satellite. It was discovered in April 2016 by the Pan-STARRS survey at Haleakalā Observatory in Hawaii and also carries the Hawaiian name Kamoʻoalewa. Sample return matters because laboratories on Earth can analyse returned material with instruments far more sensitive than any spacecraft can carry.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Quasi-satellite">Quasi - satellite - Wikipedia</a></li>
<li><a href="https://www.ecns.cn/news/sci-tech/2025-06-06/detail-ihesawyz5555840.shtml">Tianwen 2 mission in good condition, 3m km from Earth</a></li>

</ul>
</details>

**Tags**: `#space exploration`, `#asteroid sample return`, `#Tianwen-2`, `#CNSA`, `#planetary science`

---

<a id="item-5"></a>
## [Blog Post Applies Sutton's 'Bitter Lesson' to LLM Agent Memory](https://hatchery.build/blog/the-bitter-lesson-for-agent-memory) ⭐️ 7.0/10

A blog post on hatchery.build titled "The Bitter Lesson for Agent Memory" argues that hand-engineered memory architectures for LLM agents should eventually be displaced by more general approaches that simply scale with compute. The piece sparked a substantive Hacker News thread (154 points, 46 comments) in which practitioners described their own memory-system designs and pushed back on parts of the argument. Memory is emerging as one of the main bottlenecks separating useful long-running agents from stateless chat wrappers, so whether teams should invest in bespoke memory pipelines or wait for general model-side solutions is a live architectural decision for anyone building LLM agents. The debate echoes earlier fights over feature engineering versus scaling in vision, speech, and game playing, and it directly shapes how engineering effort gets allocated today. The argument borrows Richard Sutton's 2019 framing that general methods leveraging computation beat domain-specific hand-crafted knowledge in the long run, and extends it to memory retrieval, summarization, and consolidation heuristics. Commenters noted the key caveat: retrieval augmentation of a fixed model is not the same as learning, since the model itself does not improve — one commenter observed that Claude accumulating examples in a database still does not self-improve on tasks the way humans distill episodic memory into intuition.

hackernews · tosh · Dec 6, 00:06 · [Discussion](https://news.ycombinator.com/item?id=50779419)

**Background**: The "bitter lesson" is an observation named in a 2019 essay by Richard Sutton, who argued that across 70 years of AI research, general methods that scale with available computation have ultimately outperformed approaches built on domain-specific human understanding, largely because of the continued exponential fall in the cost of compute. In LLM agents, "memory" refers to systems that persist information across sessions — vector databases, transcript stores, summaries, or structured notes — so the agent can recall past work and user preferences. RAG (retrieval-augmented generation) is the common technique of fetching relevant stored text and inserting it into the model's context window at inference time.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Bitter_lesson">Bitter lesson - Wikipedia</a></li>
<li><a href="http://www.incompleteideas.net/IncIdeas/BitterLesson.html">The Bitter Lesson - incompleteideas.net</a></li>
<li><a href="https://arxiv.org/html/2603.07670">Memory for Autonomous LLM Agents:Mechanisms, Evaluation, and ...</a></li>

</ul>
</details>

**Discussion**: Commenters largely agreed that naive memory systems fail but split on the fix: one described a deliberately structure-free store of dated slug directories kept off the hot path, another argued real learning needs a claim-classification pipeline with an ontology and human-in-the-loop review to resolve conflicts, and a third had just moved Claude transcripts into SQL because grepping had grown slow. Several were harsh on built-in memory, with one user disabling it entirely after finding Claude injected roughly 50KB of low-value memories per session, and the thread repeatedly returned to the point that storing more context is not the same as the model genuinely improving.

**Tags**: `#agent-memory`, `#LLM-agents`, `#bitter-lesson`, `#RAG`, `#AI-engineering`

---

<a id="item-6"></a>
## [Mistral launches Vibe, a coding agent built for large codebases](https://mistral.ai/products/vibe/) ⭐️ 7.0/10

Mistral has launched Vibe, rebranding its Le Chat assistant into a combined AI chat and coding agent positioned as "the coding agent for chonky codebases." The release adds a dedicated Mistral Vibe extension for VS Code and a new Code Mode that can launch remote coding agents from a web surface, aimed at long-horizon tasks across an entire project. This marks a major European AI lab moving directly into the agentic coding market long dominated by Anthropic's Claude Code and tools like Cursor, giving developers an EU-hosted alternative at a time when data residency and vendor independence matter more than ever. It also signals that Mistral sees coding agents, not just chat, as the main battleground for enterprise AI adoption. On the Artificial Analysis Coding Agent Index, Mistral Vibe paired with Mistral Large 4 (High) scores 41, just above the median of 40 — competitive but not clearly ahead of frontier rivals. The rebrand is total: Mistral's FAQ states that Le Chat is now Vibe and that all existing conversations, settings and plans carry over, which left some readers confused about what was actually new.

hackernews · doener · Dec 5, 15:38 · [Discussion](https://news.ycombinator.com/item?id=50774578)

**Background**: A coding agent is an AI system that can autonomously plan, edit files, run commands and iterate on a software project rather than just autocompleting lines of code. Large ("chonky") codebases are hard for such agents because they exceed what a model can hold in context, so vendors compete on codebase search, retrieval and long-horizon task handling. Mistral is a French AI lab known for open-weight models, and Le Chat was its consumer chat product before being folded into Vibe; Vibe can also run third-party models such as GLM and DeepSeek on Mistral's European servers.

<details><summary>References</summary>
<ul>
<li><a href="https://mistral.ai/products/vibe/">Mistral Vibe (formerly Le Chat) - AI chat and coding agent</a></li>
<li><a href="https://mistral.ai/news/vibe-agent/">Vibe gets to work. | Mistral AI</a></li>
<li><a href="https://artificialanalysis.ai/agents/coding-agents/mistral-vibe">Mistral Vibe : Coding Agent Index Score... | Artificial Analysis</a></li>

</ul>
</details>

**Discussion**: Hacker News commenters who tried Vibe generally found it "good enough" — roughly on par with Claude for chat, faster but less thorough on deep research, and competitive on coding tasks — while several said they use Mistral mainly to avoid dependence on US labs. The sharpest criticism was aimed at positioning: one commenter said they genuinely could not tell what the landing page was about and suspected it was a "harness rebrand." Others noted that heavy API usage can end up costing more than a flat Claude Max subscription.

**Tags**: `#Mistral`, `#coding agents`, `#AI/ML`, `#developer tools`, `#Hacker News`

---

<a id="item-7"></a>
## [DKIM standardized in 2007 landed inside the Debian weak-key window](https://dreamstation.systems/personal/dkimdebian.html) ⭐️ 7.0/10

A hobbyist write-up on dreamstation.systems argues that DKIM was published as RFC 4871 in 2007 — squarely inside the September 2006 to May 2008 window when Debian's OpenSSL package produced predictable keys under CVE-2008-0166 — so DKIM keys generated on Debian/Ubuntu hosts at that time were drawn from a tiny, brute-forcible keyspace. The post notes that some of these keys, and reportedly 18 matching private keys, are still published in DNS nearly two decades later. Because a DKIM public key is published in DNS by design, anyone who can regenerate the matching private key can forge signatures that appear to come from that domain, quietly defeating DKIM's tamper-evident guarantee for the affected domains. Mail infrastructure is extremely long-lived, so a two-year packaging mistake from 2006–2008 can still undermine authentication trust today. The Debian patch reduced OpenSSL's PRNG seeding to essentially the process ID, about 15 bits of entropy, meaning a vulnerable build could only ever produce 294,912 possible RSA keys of a given size — so a public key seen in DNS can be matched offline against a precomputed key set. The write-up is qualitative rather than a measurement study, and its significance depends on how many of those legacy keys are still actively signing mail.

hackernews · robinpie · Dec 5, 19:12 · [Discussion](https://news.ycombinator.com/item?id=50776787)

**Background**: DKIM (DomainKeys Identified Mail) is one of the three main email authentication layers alongside SPF and DMARC; it attaches a cryptographic signature to outgoing mail and publishes the corresponding public key as a TXT record in DNS, so receivers can verify the message wasn't altered in transit and was authorized by the domain. CVE-2008-0166 was caused when Debian removed a line from OpenSSL's md_rand.c to silence Valgrind/Purify warnings about uninitialized data, which crippled the seeding of the PRNG. Debian and Ubuntu published blacklists of affected keys, but the flaw only ever affected Debian-derived systems — or anyone reusing keys generated on them.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/g0tmi1k/debian-ssh">GitHub - g0tmi1k/debian-ssh: Debian OpenSSL Predictable PRNG ... Debian Weak Keys (CVE-2008-0166) — Collapsed-Entropy Key ... GitHub - CVE-2008-0166/key_generator: Debian weak key ... CVE-2008-0166 - Vulnerability Details - OpenCVE Debian OpenSSL bug (CVE-2008-0166) - badkeys</a></li>
<li><a href="https://cryptographytube.org/debian-weak-keys/">Debian Weak Keys (CVE-2008-0166) — Collapsed-Entropy Key ...</a></li>
<li><a href="https://github.com/CVE-2008-0166/key_generator">GitHub - CVE-2008-0166/key_generator: Debian weak key ...</a></li>

</ul>
</details>

**Discussion**: Hanno Böck, author of the badkeys scanning tool, confirmed in the thread that a significant number of affected hosts remain even after his 2024 disclosures, and linked his earlier write-up and a DebConf talk on breaking DKIM. A practitioner described choosing 1024-bit DKIM keys in 2019 because some DNS providers couldn't handle TXT values over 255 characters, only moving to 2048-bit keys this year, while another commenter proposed simply amending the spec so verifiers ignore DKIM signatures made with known-bad keys.

**Tags**: `#email-security`, `#DKIM`, `#CVE-2008-0166`, `#Debian OpenSSL`, `#cryptography`

---

<a id="item-8"></a>
## [Opinion piece reignites debate on why a third mobile OS can't succeed](https://blog.ovalerio.net/archives/3359) ⭐️ 6.0/10

A blog post on blog.ovalerio.net argues that the mobile market needs at least a third operating system option beyond iOS and Android, and the piece reached the front page of Hacker News where it drew 151 points and 108 comments. The discussion that followed largely pushed back on the idea, with commenters focusing on the structural barriers rather than disputing the desirability of more choice. The thread crystallizes a long-running argument about platform concentration: mobile computing is effectively a two-vendor duopoly, and any challenger must simultaneously solve hardware, driver support, and app distribution. Understanding these barriers matters for regulators, open-source advocates, and anyone betting on alternatives such as Linux-based phones or EU-driven interoperability rules. Commenters stressed that a viable third OS needs roughly 80% of the apps people actually want, an ecosystem developers will not build without existing users, and that Linux-based mobile systems already exist but remain hack jobs on hardware they were never designed for. Others noted that alternatives such as Jolla's Sailfish OS and Huawei's HarmonyOS already exist, so the obstacle is regulatory capture and market power rather than a lack of runtime technology.

hackernews · brazukadev · Dec 5, 19:30 · [Discussion](https://news.ycombinator.com/item?id=50776982)

**Background**: Modern mobile operating systems are tightly coupled to the hardware they ship on: Apple designs both iOS and the iPhone, and Google controls Android while partnering closely with device makers. Because apps are distributed through platform-owned stores and written against platform-specific APIs, a new entrant faces a chicken-and-egg problem — no users means no developers, and no developers means no users. Projects like Sailfish OS (a Linux-based European alternative on the market since 2013) and GrapheneOS (a privacy- and security-focused Android-compatible OS) illustrate both the persistence and the limits of third-party efforts.

<details><summary>References</summary>
<ul>
<li><a href="https://sailfishos.org/">Sailfish OS - European alternative for Mobile operating systems</a></li>
<li><a href="https://grapheneos.org/">GrapheneOS: the private and secure mobile OS</a></li>
<li><a href="https://www.notboring.co/p/vertical-integrators">Vertical Integrators - Not Boring by Packy McCormick</a></li>

</ul>
</details>

**Discussion**: The dominant view was skepticism: one commenter argued you cannot parasitically graft an OS onto another company's hardware and must instead be a vertical computer company designing OS and hardware as one, while others blamed manufacturers for refusing to support Linux drivers and called the app-ecosystem gap insurmountable for a "niche nerd OS." A dissenting thread framed the problem as regulatory capture rather than technology, pointing to existing alternatives like Sailfish OS and HarmonyOS.

**Tags**: `#mobile-os`, `#linux`, `#platform-ecosystems`, `#open-source`, `#hardware-integration`

---

<a id="item-9"></a>
## [Hacker News Reaffirms RSS Still Works, With Homegrown Readers](https://toolbox.rss.here.now/) ⭐️ 6.0/10

A Hacker News thread (roughly 270 points and 92 comments) built around a small page titled "RSS Still Works" turned into a showcase of practitioners describing why they still rely on feeds and the custom readers they built for themselves. Several commenters reported writing their own clients — one using Go, Preact and Postgres with RSS/Atom/JSON support, linkding archiving, and Piper-based text-to-speech podcast episodes — rather than using commercial aggregators. The discussion is a reminder that a decades-old, unglamorous open standard still underpins how many technical users read the web, and that dissatisfaction with algorithmic and engagement-driven feeds keeps pushing people back to chronological, user-controlled consumption. It also shows the ecosystem's weak spot: as major platforms stop exposing usable feeds, the open web's reach shrinks and users increasingly have to build or self-host their own infrastructure. Commenters highlighted two concrete limits: rich-media posts degrade in readers — one blogger noted that his site offers 100-megapixel originals plus downsampled 7680/3840/2400/1200px versions with EXIF data, none of which feed readers can express — and many sources (Reddit, YouTube, sites behind account walls) either never had or have dropped usable feeds. Tooling mentioned ranges from terminal-based newsboat to JSON Feed support and Claude Haiku used cheaply to re-rank items.

hackernews · DeepLogin · Dec 5, 21:37 · [Discussion](https://news.ycombinator.com/item?id=50778105)

**Background**: RSS (Really Simple Syndication) is a web feed format that publishes a site's updates as a standardized, machine-readable XML document, which any feed reader can poll and display; Atom is a later, more rigorously specified alternative, and JSON Feed is a newer JSON-based variant. Because the reader pulls items directly from the publisher, there is no central algorithm deciding what you see — items simply arrive in chronological order. Google Reader's shutdown in 2013 was widely seen as a blow to the format, yet self-hosted and small commercial readers (Feedly, Inoreader, NewsBlur, Tiny Tiny RSS, newsboat) have kept it alive.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/RSS">RSS - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Web_feed">Web feed - Wikipedia</a></li>
<li><a href="https://validator.w3.org/feed/docs/rss2.html">RSS 2.0 specification</a></li>

</ul>
</details>

**Discussion**: Sentiment is broadly enthusiastic: commenters praise chronological ordering, faster awareness of new posts, and escaping engagement-bait aggregators, with one saying RSS is "a more relaxing, better experience than reddit, Google Discovery feed, or YT." The counterpoints are practical rather than ideological — frustration that RSS cannot carry interactive rich media, and that many important sources have never offered or have withdrawn usable feeds.

**Tags**: `#RSS`, `#feed readers`, `#open web`, `#web technology`, `#decentralization`

---

<a id="item-10"></a>
## [YouTube Excludes Fully AI-Generated Tracks From Subscription Payouts](https://techcrunch.com/2026/12/05/youtube-says-its-cutting-off-fully-ai-tracks-from-subscription-payouts/) ⭐️ 6.0/10

YouTube confirmed it will remove fully AI-generated tracks from its subscription royalty pool, meaning creators of those songs will earn nothing when paying YouTube Premium or YouTube Music subscribers stream them. Notably, the platform stopped short of taking the tracks down or fully demonetizing them, so other revenue streams such as advertising are reportedly left untouched. This is one of the first explicit carve-outs by a major streaming platform separating AI-generated music from the pool of money that gets split among human rights holders, and it sets a precedent that other platforms are likely to follow. It directly affects AI music creators, distributors and labels whose catalogs increasingly blend synthetic and human-made material. The policy targets tracks with no meaningful human performance, composition or arrangement component, which in practice requires reliable AI detection — a hard problem, given research suggesting most listeners (and many tools) struggle to identify AI music. Because the change is scoped to the subscription royalty pool rather than to availability or all monetization, the enforcement boundary between subscription and ad-supported revenue will be the key detail for creators.

rss · TechCrunch · Dec 5, 18:51

**Background**: On YouTube, subscription revenue from Premium and YouTube Music is not paid out per stream directly to each uploader; it is pooled and then allocated according to each rightsholder's share of total viewing or listening time. Much of that accounting runs through Content ID, Google's digital fingerprinting system that compares uploaded videos against audio and video assets registered by rights holders and routes payments accordingly. As generative music tools have made it trivial to produce release-ready tracks, platforms have begun writing explicit rules distinguishing human-authored works from fully synthetic ones.

<details><summary>References</summary>
<ul>
<li><a href="https://variety.com/2026/music/news/youtube-demonetize-ai-music-1236966009/">YouTube Plans to Demonetize AI Music Across Platform</a></li>
<li><a href="https://en.wikipedia.org/wiki/Content_ID">Content ID - Wikipedia</a></li>
<li><a href="https://www.chartlex.com/blog/streaming/youtube-music-payouts-royalties-2026">YouTube Music Payouts and Royalties 2026: What Indie Artists ...</a></li>

</ul>
</details>

**Tags**: `#AI-generated content`, `#YouTube`, `#monetization policy`, `#music industry`, `#platform governance`

---