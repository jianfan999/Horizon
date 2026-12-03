---
layout: default
title: "Horizon Summary: 2026-12-03 (EN)"
date: 2026-12-03
lang: en
---

> From 104 items, 19 important content pieces were selected

---

1. [OpenEuroLLM releases Prelude 9B, a fully open Apache 2.0 European base model](#item-1) ⭐️ 8.0/10
2. [Raschka Analyzes How Far Open-Weight LLMs Lag Behind Closed Frontier Models](#item-2) ⭐️ 8.0/10
3. [Cloudflare commits to being fully post-quantum by 2027](#item-3) ⭐️ 8.0/10
4. [MiniMax-M4: Open-Weight Multimodal MoE Claims 3x Serving Efficiency on Huawei Chips](#item-4) ⭐️ 8.0/10
5. [NixOS 26.11 "Zokor" Released With Thousands of Package Changes](#item-5) ⭐️ 7.0/10
6. [Rex, Superlogical's terminal for AI agent sessions, opens to everyone](#item-6) ⭐️ 7.0/10
7. [Tailscale v1.106 ships post-quantum key exchange](#item-7) ⭐️ 7.0/10
8. [The Economist Asks Whether AI Really Caused the Graduate Recession](#item-8) ⭐️ 7.0/10
9. [Cognition hits $78B valuation three months after its $48B round](#item-9) ⭐️ 7.0/10
10. [TerraWave Bets Laser Drilling Can Cut Geothermal Costs 95%](#item-10) ⭐️ 7.0/10
11. [Satellite Internet Is No Shield Against State Shutdowns](#item-11) ⭐️ 7.0/10
12. [2007 "All Software Sucks" Essay Resurfaces in Hacker News Debate](#item-12) ⭐️ 6.0/10
13. [Nvidia's Jensen Huang Blames Supply Chain 'Leakages' for Chip Smuggling](#item-13) ⭐️ 6.0/10
14. [Ford makes hands-free driving hardware standard on its $28,350 Fathom EV truck](#item-14) ⭐️ 6.0/10
15. [Inertia Enterprises plans 100M laser diodes for a fusion plant](#item-15) ⭐️ 6.0/10
16. [EU accuses Meta of failing to shield users from scam ads](#item-16) ⭐️ 6.0/10
17. [China's AZSPACE launches uncrewed lab aimed at first private space station](#item-17) ⭐️ 6.0/10
18. [Nomura: US export curbs may shift US$20 billion of China AI chip spend to local suppliers](#item-18) ⭐️ 6.0/10
19. [US Tightens AI Chip Export Rules, but Southeast Asia's Data Centre Boom Continues](#item-19) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [OpenEuroLLM releases Prelude 9B, a fully open Apache 2.0 European base model](https://openeurollm.eu/blog/prelude-announcement) ⭐️ 8.0/10

The OpenEuroLLM consortium released Prelude 9B, its first official model: a dense, text-only, 9-billion-parameter multilingual base model trained on roughly 10 trillion tokens across 35 languages on the Leonardo supercomputer. The release ships the base model, pre-anneal and post-anneal checkpoints, intermediate checkpoints, training data, training configuration and code, Weights & Biases training logs, and evaluation results, all under Apache 2.0. Releasing data, code, intermediate checkpoints and training logs alongside the weights makes the run genuinely reproducible and auditable, which is still rare even among so-called open LLMs. It also signals Europe's push for "technological sovereignty" in AI, with publicly funded HPC infrastructure being used to build models whose entire training process outsiders can inspect. Prelude is explicitly a base model: it is not instruction-tuned and not safety-filtered, so it is not meant for direct chat use, though an instruct variant is listed as pending. A 32B successor is reportedly next, and the consortium is publishing a public progress tracker on Hugging Face so anyone can watch its training live.

hackernews · magru · Dec 3, 17:32 · [Discussion](https://news.ycombinator.com/item?id=50749376)

**Background**: OpenEuroLLM is a European consortium building open multilingual language models, backed by the European High-Performance Computing Joint Undertaking (EuroHPC JU), the EU funding body behind supercomputers such as Leonardo in Italy and LUMI in Finland. "Base" models are trained only to predict the next token on raw text and must be further post-trained (instruction tuning, alignment) before they behave as assistants. In LLM training, a checkpoint is a saved snapshot of model weights plus optimizer and scheduler state, and publishing intermediate checkpoints lets researchers study how capabilities emerge over the course of a run rather than only at the end.

<details><summary>References</summary>
<ul>
<li><a href="https://openeurollm.eu/blog/prelude-announcement">Prelude 9B: the first open model from OpenEuroLLM</a></li>
<li><a href="https://www.openeurollm.eu/prelude">Prelude 9B - OpenEuroLLM</a></li>
<li><a href="https://letsdatascience.com/news/openeurollm-releases-fully-open-prelude-9b-base-model-85366133">OpenEuroLLM Releases Fully Open Prelude 9B Base Model</a></li>

</ul>
</details>

**Discussion**: Commenters welcomed another genuinely open release, with one noting that full open-source training and data-prep code plus public observability into training runs is what makes this notable, and pointing out that Leonardo and LUMI are EuroHPC JU–funded. Sentiment was mixed on impact: some saw the symbolic signal of Europe "catching up" as more important than the results themselves and hoped vision models would follow, while others doubted such initiatives have much real impact and suspected the underlying motive is access to European funding.

**Tags**: `#open-source LLM`, `#European AI`, `#model release`, `#training transparency`, `#reproducibility`

---

<a id="item-2"></a>
## [Raschka Analyzes How Far Open-Weight LLMs Lag Behind Closed Frontier Models](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html) ⭐️ 8.0/10

Sebastian Raschka published a deep-dive analysis examining the performance gap between open-weight LLMs and closed frontier models, arguing over how much time separates the two tiers. The post sparked a large Hacker News discussion (393 points, 321 comments) in which commenters proposed a smaller gap of roughly 6–7 months rather than the article's estimate. The open-versus-closed gap is a central question for anyone choosing a model stack, from startups to enterprises, since it determines whether self-hosted open models are viable substitutes for costly proprietary APIs. The size of the gap also shapes investment, regulation, and the competitive dynamics of the entire AI ecosystem. Benchmark comparisons are the main tool for measuring the gap, but they carry caveats: open models may benefit from distillation of closed-model outputs, and benchmark contamination can inflate scores on widely used evaluation sets. The article is an analytical synthesis rather than a new model release, so its conclusions depend heavily on which benchmarks, models, and time windows are selected.

hackernews · ModelForge · Dec 3, 16:22 · [Discussion](https://news.ycombinator.com/item?id=50748168)

**Background**: Open-weight models are LLMs whose trained parameters are publicly downloadable, so anyone can run or fine-tune them locally, in contrast to closed models such as those served only through an API. Because both tiers are trained on similar data and evaluated on the same public benchmarks, comparisons of their scores are often read as a proxy for how many months open models trail the frontier. Model distillation — training a smaller model to imitate a stronger model's outputs — is one commonly cited reason open models can catch up quickly, and benchmark contamination is a corresponding reason those scores may overstate real capability.

<details><summary>References</summary>
<ul>
<li><a href="https://www.geeksforgeeks.org/artificial-intelligence/large-language-model-llm/">Introduction to Large Language Model ( LLM ) - GeeksforGeeks</a></li>
<li><a href="https://arxiv.org/abs/2406.04244">[2406.04244] Benchmark Data Contamination of Large Language ...</a></li>
<li><a href="https://openreview.net/forum?id=zyp9QT5Gf1">Learning with Interaction: Agentic Distillation for Large Language ...</a></li>

</ul>
</details>

**Discussion**: Commenters pushed back on the 'race' framing, arguing that two-year-old models are already adequate for many tasks with the right guardrails and that practical utility is distinct from tracking progress toward AGI. Several challenged the article's lag estimate, with one placing the gap at 6–7 months, and others noted that closed labs have themselves benefited from open innovations such as the GRPO method from the DeepSeek R1 work. A practical thread noted that cheap open models plus prompt caching can make heavy usage cost only a few dollars a month, with one developer saying they had not paid for a frontier model in over six months.

**Tags**: `#open-weight models`, `#LLM benchmarks`, `#AI research`, `#model distillation`, `#open source AI`

---

<a id="item-3"></a>
## [Cloudflare commits to being fully post-quantum by 2027](https://blog.cloudflare.com/project-quantum-leap/) ⭐️ 8.0/10

Cloudflare announced through its Project Quantum Leap that it intends to be fully post-quantum across its network by 2027, meaning its TLS and other cryptographic protocols would rely on quantum-resistant algorithms rather than only classical ones. The announcement sets a concrete deadline for a major CDN and edge infrastructure provider to complete a post-quantum migration. Cloudflare sits in front of a large share of the web's traffic, so its default cryptographic choices effectively become the baseline for millions of sites that never configure TLS themselves. A firm 2027 target pressures other CDNs, cloud providers, browsers, and enterprise vendors to align their own post-quantum roadmaps, accelerating ecosystem-wide migration. Post-quantum migration in practice is typically rolled out as hybrid key exchange, combining a newer post-quantum algorithm such as ML-KEM with a proven classical one like X25519 so that traffic stays safe if either scheme falls. The 2027 commitment covers Cloudflare's own edge, but customers still have to enable and validate post-quantum support in their own origins, clients, and legacy devices, where compatibility and handshake-size overhead remain practical obstacles.

hackernews · jupenur · Dec 3, 12:26 · [Discussion](https://news.ycombinator.com/item?id=50744609)

**Background**: Post-quantum cryptography refers to algorithms designed to resist attacks from both classical computers and future quantum computers, which could run Shor's algorithm to break RSA and elliptic-curve cryptography. NIST ran a multi-year international standardization process and published its first principal PQC standards in 2024, giving industry concrete algorithms to deploy. Because an adversary can record encrypted traffic today and decrypt it later once a quantum computer exists ("harvest now, decrypt later"), organizations are beginning migration well before quantum hardware is practical.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Post-quantum_cryptography">Post - quantum cryptography - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/NIST_Post-Quantum_Cryptography_Standardization">NIST Post-Quantum Cryptography Standardization - Wikipedia</a></li>
<li><a href="https://www.openssh.org/pq.html">OpenSSH: Post - Quantum Cryptography</a></li>

</ul>
</details>

**Discussion**: Hacker News commenters were broadly supportive but skeptical: one recommended djb's critique asking whether standardization bodies like the IETF and NSA can effectively be influenced to weaken cryptography, while others warned that Cloudflare's move should not become a marketing point or an excuse for complacency among those who avoid centralized providers. Several questioned the framing itself, asking how post-quantum algorithms help if the real threat is AI-driven cryptanalysis rather than quantum computers, and one proposed stacking many algorithms, including home-grown ones, so that security survives as long as a single layer holds.

**Tags**: `#post-quantum cryptography`, `#Cloudflare`, `#security infrastructure`, `#cryptography standardization`, `#hybrid encryption`

---

<a id="item-4"></a>
## [MiniMax-M4: Open-Weight Multimodal MoE Claims 3x Serving Efficiency on Huawei Chips](https://github.com/MiniMax-AI/MiniMax-M4) ⭐️ 8.0/10

MiniMax released MiniMax-M4, an open-weight, natively multimodal Mixture-of-Experts model that ships with a detailed technical report covering training and reinforcement-learning methodology. In its blog post, MiniMax claims that at 100 tokens-per-second output speed, M4 served on Huawei's 950DT chip delivers 3x the throughput of Kimi K3.1 running on NVIDIA's GB300, despite the 950DT having only 50% of the GB300's HBM capacity and about 13% of its compute. The release also cites deployment on T-Head's Zhenwu M890 SuperNode as part of its use of domestic Chinese silicon. The performance-per-chip claim is a strong signal that Chinese labs are optimizing model architecture around domestically produced accelerators rather than Nvidia GPUs, which matters given ongoing export controls. If the efficiency numbers hold up in independent testing, it would weaken the assumption that cutting-edge inference economics require top-tier Nvidia hardware, and it gives enterprises a credible open-weight multimodal option to self-host. The headline comparison is specifically at a 100 TPS output rate against Kimi K3.1 on GB300, so it reflects a serving configuration rather than raw model quality, and the numbers come from MiniMax's own blog rather than third-party measurement. The technical report is unusually broad for an open model and devotes substantial space to reinforcement learning, and a commenter notes the model was tested via OpenRouter, which appears to default to the Max reasoning level when no level is specified.

hackernews · cmrdporcupine · Dec 3, 15:52 · [Discussion](https://news.ycombinator.com/item?id=50747624)

**Background**: Mixture-of-Experts (MoE) is an architecture in which only a subset of a model's parameters — the 'experts' selected by a router — are activated for each token, letting a model hold far more total parameters while keeping per-token compute low. 'Natively multimodal' means the model learns joint representations of text, images and other modalities during pretraining, rather than bolting on a separate vision encoder afterward. Chinese labs have been shifting toward domestic accelerators such as Huawei's Ascend line as U.S. export controls restrict access to advanced Nvidia chips, and the domestic AI chip market share is projected to reach roughly 50% in 2026.

<details><summary>References</summary>
<ul>
<li><a href="https://arxiv.org/html/2507.11181v1">Mixture of Experts in Large Language Models †: Corresponding...</a></li>
<li><a href="https://webiano.digital/knowledge-base/artificial-intelligence/multimodal-ai/native-multimodality/">Native multimodality – Artificial intelligence</a></li>
<li><a href="https://abhs.in/blog/chinese-open-weights-models-4-in-12-days-glm-minimax-kimi-deepseek-cost-war-2026">4 Chinese Open-Weights Models in 12 Days: The AI Inference Cost...</a></li>

</ul>
</details>

**Discussion**: Reaction is split between enthusiasm and skepticism. Several commenters were impressed by the claimed cost efficiency on Huawei silicon, with one calling it 'insane' and suggesting Nvidia's fears about losing the Chinese market were warranted, while others warned that MiniMax's M2 and M3 were heavily overfit to benchmarks and did not hold up in real-world coding compared with Kimi K2.7 and K3/3.1. Commenters also praised the technical report's breadth and depth on reinforcement learning relative to DeepSeek's v4.1 report, and Simon Willison shared a hands-on pelican SVG test across reasoning levels, finding all levels 'pretty good.'

**Tags**: `#LLM`, `#open-weight models`, `#Mixture-of-Experts`, `#multimodal`, `#AI hardware`

---

<a id="item-5"></a>
## [NixOS 26.11 "Zokor" Released With Thousands of Package Changes](https://nixos.org/blog/announcements/2026/nixos-2611/) ⭐️ 7.0/10

NixOS 26.11, codenamed "Zokor", has been released along with the matching Nixpkgs 26.11 package set, announced by release managers @Scrumplex and @yayayayaka. The release adds roughly 8,000 packages, updates about 25,000, and removes around 3,000. NixOS is one of the few distributions built around fully reproducible, declarative system configuration, so each release is a checkpoint for infrastructure and DevOps teams that manage fleets of machines. The scale of package churn in this release also puts a spotlight on how the project balances rapid ecosystem growth against package quality and stability. NixOS releases follow a predictable six-month cadence with date-based version numbers, and the 26.11 name indicates it is the November 2026 release (following 26.05 "Yarara"). The headline numbers — roughly 8,000 additions, 25,000 updates, and 3,000 removals — reflect the scale of Nixpkgs, a repository of well over 100,000 packages that is also consumed independently of NixOS itself.

hackernews · lostmsu · Dec 3, 19:24 · [Discussion](https://news.ycombinator.com/item?id=50751083)

**Background**: NixOS is a Linux distribution built on the Nix package manager, which describes every package and system configuration as a deterministic derivation with explicit references to all of its dependencies. Builds run inside a sandbox, which makes reproducible builds practical: the same inputs should yield bit-identical outputs that anyone can verify against the original source. Because the entire system state is declared in configuration files, upgrades are atomic and every change creates a new "generation" that can be rolled back at boot, unlike traditional distros where package installation mutates a shared filesystem in place.

<details><summary>References</summary>
<ul>
<li><a href="https://discourse.nixos.org/t/nixos-26-11-released/81616">NixOS 26 . 11 released - NixOS Releases - NixOS Discourse</a></li>
<li><a href="https://reproducible.nixos.org/">NixOS Reproducible Builds</a></li>
<li><a href="https://nixos.org/">Nix & NixOS | Reproducible builds and deployments</a></li>

</ul>
</details>

**Discussion**: Commenters were largely enthusiastic: one called NixOS the most "AI-ready" operating system because built-in rollbacks remove the fear of an AI agent rendering a machine unbootable, while long-term users reported 9 years of continuous use and several said working with Nix in the AI era has been a pleasure. A newer project, kix.run, was announced in the thread as a Nix-inspired rethink of interacting with Kubernetes. The main counterpoint was concern over package churn — one homelab user wondered about the quality and stability of 8,000 additions and 3,000 removals, suspecting they personally rely only on well-worn, standard packages.

**Tags**: `#NixOS`, `#Linux`, `#reproducible builds`, `#DevOps`, `#open source`

---

<a id="item-6"></a>
## [Rex, Superlogical's terminal for AI agent sessions, opens to everyone](https://www.superlogical.com/updates/rex-available-to-everyone) ⭐️ 7.0/10

Superlogical announced that Rex, its tool for accessing and managing agent sessions, is now available to everyone, following a launch discussion on Hacker News that drew 456 points and 185 comments. Rex lets developers reach running AI coding agent sessions from other devices, and ships an agent skill that installs into Claude Code, Codex, OpenCode and Pi so agents can open tabs, split panes, read terminal screens and type into them. AI coding agents such as Claude Code and Codex increasingly run as long-lived terminal sessions that developers want to check on or steer while away from their desks, and Rex targets exactly that gap between the terminal and the phone. The launch also signals that "agent session management" is becoming a distinct developer-tool category, with a well-known founder putting weight behind it. Running the Rex skill setup drops an agent skill into Claude Code, Codex, OpenCode and Pi along with session hooks, and Rex also exposes an OSC 7501 status protocol so tooling can observe session state. Clients exist for iOS and Android plus the desktop, but the Windows and Linux clients are noted as more limited, and remote access still depends on the machine being network-reachable rather than going through a relay server.

hackernews · kylebarron · Dec 3, 17:20 · [Discussion](https://news.ycombinator.com/item?id=50749139)

**Background**: Rex comes from Superlogical, co-founded by Mitchell Hashimoto, the creator of Vagrant, Terraform and the Ghostty terminal. AI coding agents typically run as interactive command-line processes inside a terminal, so a "session" is one long-running agent conversation with its own state and output buffer. Rex is roughly a tmux-style multiplexer combined with remote and mobile access, plus an API layer that lets the agents themselves manipulate terminals rather than only being typed at.

<details><summary>References</summary>
<ul>
<li><a href="https://news.sulat.com/2026/11/18/rex-superlogical-deep-dive/">Rex deep dive: how Superlogical ’s terminal... - Sulat AI & Tech News</a></li>
<li><a href="https://goremy.ai/blog/articles/rex-terminal-superlogical-mitchell-hashimoto">What Is Rex ? Ghostty Creator's Terminal for AI Agents Explained</a></li>
<li><a href="https://www.superlogical.com/rex/docs/automate/agent-skill">Agents · Rex Docs</a></li>

</ul>
</details>

**Discussion**: Reaction was a mix of enthusiasm and confusion: several commenters asked what Rex actually solves that ghostty, ssh and tmux do not, with one summarizing it as "tmux with a mobile app." Others raised trust concerns about running a closed-source terminal that sees everything they type, and one user asked for a relay server so Rex could reach agent sessions on locked-down cloud Windows VMs without SSH or Tailscale; co-founder mitchellh replied with a roundup of FAQs and platform details.

**Tags**: `#AI agents`, `#developer tools`, `#remote development`, `#terminal`, `#Hacker News launch`

---

<a id="item-7"></a>
## [Tailscale v1.106 ships post-quantum key exchange](https://tailscale.com/blog/pqc-key-exchange) ⭐️ 7.0/10

Tailscale v1.106 adds a post-quantum key exchange layer to its WireGuard-based mesh VPN, so that tunnel traffic is protected against future quantum computers that could decrypt recorded traffic. The rollout generated a substantive Hacker News discussion about exactly which security properties get quantum resistance and which do not. Tailscale is one of the most widely used overlay networking tools, so shipping post-quantum key exchange by default in a mainstream product moves PQC from standards bodies and experiments into everyday infrastructure. It matters most for the "harvest now, decrypt later" threat, where adversaries record encrypted traffic today to break it once a cryptographically relevant quantum computer exists. The quantum resistance covers only the ephemeral key exchange; authentication still relies on classical elliptic-curve cryptography, so the handshake remains theoretically vulnerable to a man-in-the-middle attack. As commenters noted, that is an acceptable trade-off because MITM requires an active adversary today, whereas HNDL attacks require no interaction at all.

hackernews · tatersolid · Dec 3, 18:29 · [Discussion](https://news.ycombinator.com/item?id=50750276)

**Background**: WireGuard is a lean, high-performance VPN protocol whose Noise-based handshake uses Curve25519 for both key exchange and authentication. A quantum computer running Shor's algorithm could break Curve25519, which is why projects are layering post-quantum key encapsulation mechanisms (KEMs) such as ML-KEM/Kyber on top of existing handshakes rather than replacing them wholesale. Signal's PQXDH does the same thing, combining X25519 with a PQ-KEM, and OpenSSH has enabled post-quantum key agreement by default since version 9.0 in 2022. Tailscale builds a mesh VPN on top of WireGuard, adding its own coordination and NAT-traversal layers.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Post-quantum_cryptography">Post-quantum cryptography - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Post-Quantum_Extended_Diffie–Hellman">Post-Quantum Extended Diffie–Hellman - Wikipedia</a></li>
<li><a href="https://www.wireguard.com/protocol/">Protocol & Cryptography - WireGuard</a></li>

</ul>
</details>

**Discussion**: Security researcher Thomas Ptacek summarized the design accurately: users get a quantum-resistant ephemeral key exchange, not quantum resistance across all of WireGuard's Noise security properties, and the MITM gap falls outside the HNDL threat model. Others noted that authentication without curves is still an open problem — even Signal's PQXDH relies on X25519 for auth — while some readers praised Tailscale's usability and others were skeptical, calling the transition "Y2K"-like and complaining that the industry postponed it until the last moment.

**Tags**: `#post-quantum cryptography`, `#Tailscale`, `#WireGuard`, `#key exchange`, `#network security`

---

<a id="item-8"></a>
## [The Economist Asks Whether AI Really Caused the Graduate Recession](https://www.economist.com/finance-and-economics/2026/12/03/is-ai-to-blame-for-the-graduate-recession) ⭐️ 7.0/10

The Economist published an analysis questioning the now-common claim that AI is responsible for the weak job market facing new graduates, arguing that the trouble may have begun earlier — with the remote-work, Zoom-centered era rather than with ChatGPT. The piece is framed around the contrarian line that the timeline of the downturn does not line up neatly with the arrival of generative AI. The AI-versus-jobs debate has largely treated ChatGPT as the obvious culprit for shrinking entry-level hiring, so a mainstream outlet pushing an alternative explanation could shift how universities, employers and policymakers diagnose the problem. If remote work and weakened early-career training are the real drivers, then fixes aimed at AI regulation or reskilling would miss the mark. The available excerpt is only a single line — "Trouble may have started with Zoom, not ChatGPT" — so the full data and causal argument are not visible, and the piece should be read as commentary rather than a definitive study. Its implicit test is one of timing: whether graduate hiring weakness predates the late-2022 release of ChatGPT.

rss · The Economist · Dec 3, 12:15

**Background**: The term "graduate recession" describes a stretch in which newly minted degree holders struggle far more than experienced workers to find jobs, with entry-level postings drying up and unemployment among young graduates rising. ChatGPT's public launch in late 2022 prompted a wave of speculation that generative AI would absorb exactly the kind of junior white-collar tasks — drafting, summarizing, basic coding, research — that graduates traditionally cut their teeth on. The Economist piece complicates that story by pointing to the pandemic-era shift to remote work and video meetings, which disrupted the on-the-job mentoring and apprenticeship that entry-level roles depend on.

**Tags**: `#AI`, `#labor market`, `#graduate employment`, `#remote work`, `#economics`

---

<a id="item-9"></a>
## [Cognition hits $78B valuation three months after its $48B round](https://techcrunch.com/2026/12/03/cognition-reaches-78b-valuation-just-3-months-after-hitting-48b/) ⭐️ 7.0/10

Cognition, the startup behind the autonomous AI coding agent Devin, has raised another mega-round at a $78 billion valuation, just three months after it was valued at $48 billion. The company says its annualized revenue run rate is now pacing at $1.4 billion. The jump shows investors are still willing to pay steep premiums for fast-growing AI coding companies, compressing what used to be years of valuation growth into a single quarter. It also raises the stakes in the crowded AI coding-agent market, where Cognition competes with well-funded rivals and in-house tools from major model providers. The report is brief and does not disclose the size of the round or its investors, and the $1.4 billion figure is an annualized run rate—a forward-looking extrapolation from recent revenue rather than booked annual revenue. Run-rate metrics can inflate quickly and may not track the underlying business once growth slows or contracts churn.

rss · TechCrunch · Dec 3, 21:43

**Background**: Cognition is the company behind Devin, an AI coding agent that runs in the cloud or on a developer's machine, tests code in its own browser and works autonomously until a pull request is ready to merge—a category often described as an 'autonomous software engineer.' In startup finance, a 'mega-round' refers to a nine-figure or larger financing, and the annualized revenue run rate (ARR) is a common shorthand that converts a recent month or quarter of revenue into a full-year equivalent for comparison purposes, not a statement of revenue actually earned.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Devin_(AI)">Devin ( AI ) - Wikipedia</a></li>
<li><a href="https://stripe.com/resources/more/what-is-annualized-run-rate-arr-how-to-calculate-arr-and-use-it-strategically">What Is Annualized Run Rate (ARR)? | Stripe</a></li>
<li><a href="https://corporatefinanceinstitute.com/resources/accounting/revenue-run-rate/">Revenue Run Rate - Definition, Calculation, Examples</a></li>

</ul>
</details>

**Tags**: `#AI`, `#Cognition`, `#startup funding`, `#valuation`, `#AI coding`

---

<a id="item-10"></a>
## [TerraWave Bets Laser Drilling Can Cut Geothermal Costs 95%](https://techcrunch.com/2026/12/03/this-geothermal-startup-is-betting-lasers-can-slash-drilling-costs-95/) ⭐️ 7.0/10

TerraWave Energy, a new startup, claims its laser-powered drill rig can more than double drilling speed and reach deep superhot rock, potentially cutting geothermal well costs by as much as 95% — a roughly 20x reduction. The company is basing the claim on a recent lab demonstration that has not yet been validated in the field. Drilling costs dominate geothermal economics, so a genuine 20x reduction would make superhot rock geothermal cost-competitive with fossil fuels and turn it into a firm, weather-independent power source for energy-hungry data centers. That would affect not just geothermal developers but utilities, hyperscalers, and grid planners weighing around-the-clock clean power. The pitch hinges on laser-assisted rock weakening that speeds penetration through hard crystalline rock, and TerraWave is also targeting deeper, hotter reservoirs than conventional geothermal plants, which typically operate below about 572°F. Caveats remain significant: the numbers come from a lab demo, no field-validated results or peer review exist yet, and the economics of scaling lasers downhole at high temperature and pressure are unproven.

rss · TechCrunch · Dec 3, 11:00

**Background**: Superhot rock geothermal targets rock hot enough — commonly described as above roughly 400°C — that it stores far more energy per unit of rock than conventional geothermal resources, which require naturally hot, permeable formations relatively close to the surface. Enhanced geothermal systems (EGS) try to engineer permeability where nature did not provide it, but reaching those depths requires drilling through hard crystalline basement rock, which is slow and wears out bits quickly. Because a single deep well can cost tens of millions of dollars, drilling performance is the main lever on geothermal's levelized cost, and techniques like thermal spallation and laser-assisted rock destruction have long been studied as ways to speed hard-rock penetration.

<details><summary>References</summary>
<ul>
<li><a href="https://techcrunch.com/2026/12/03/this-geothermal-startup-is-betting-lasers-can-slash-drilling-costs-95/">This geothermal startup is betting lasers can slash drilling ...</a></li>
<li><a href="https://www.catf.us/superhot-rock/">Superhot Rock Geothermal – Clean Air Task Force</a></li>
<li><a href="https://www.terrawave.energy/">TerraWave Energy | Laser Drilling for Deep Geothermal</a></li>

</ul>
</details>

**Tags**: `#geothermal`, `#energy`, `#drilling technology`, `#data center power`, `#startups`

---

<a id="item-11"></a>
## [Satellite Internet Is No Shield Against State Shutdowns](https://restofworld.org/2026/satellite-internet-starlink-shutdown/?utm_source=rss&utm_medium=rss&utm_campaign=feeds) ⭐️ 7.0/10

A Rest of World analysis argues that satellite internet services such as Starlink do not reliably bypass government internet shutdowns, because states can still exert control through regulatory chokepoints, licensing and spectrum rules, physical pressure on ground infrastructure, and the operating company's own business decisions. The piece pushes back on the widely repeated claim that satellite connectivity offers a shutdown-proof alternative to terrestrial networks. Policymakers, journalists, and activists have increasingly treated satellite constellations as a last-resort communications lifeline during blackouts, so this analysis matters because it warns that such assumptions can leave users and planners unprepared when a government decides to cut connectivity. It also highlights how internet freedom depends not just on technology but on regulatory and corporate power structures. The analysis stresses that satellite systems still depend on ground stations, local licensing, and spectrum allocations inside the country, giving governments multiple points of leverage, and that operators like Starlink ultimately answer to commercial and political pressures rather than a commitment to unconditional access. It notes that satellite internet is growing but remains a niche option compared with terrestrial networks, so its practical role in a shutdown is limited.

rss · Rest of World · Dec 3, 11:00

**Background**: Satellite internet delivers connectivity through low-Earth-orbit constellations such as SpaceX's Starlink, which route traffic via user terminals, satellites, and ground stations linked to the wider internet. Because Starlink can operate where fiber and mobile networks are damaged or switched off, it has gained a reputation as a censorship-resistant tool, especially after being used in conflict zones and during national blackouts. Governments, however, retain authority over who may offer service, which frequencies they use, and what equipment can be imported.

**Tags**: `#internet-shutdowns`, `#satellite-internet`, `#censorship`, `#internet-policy`, `#infrastructure`

---

<a id="item-12"></a>
## [2007 "All Software Sucks" Essay Resurfaces in Hacker News Debate](https://harmful.cat-v.org/software/) ⭐️ 6.0/10

A 2007 essay hosted on cat-v.org, titled "All Software Sucks," resurfaced on Hacker News and drew roughly 190 comments. The piece argues that complexity is the bane of all software and that simplicity is the most important quality, a stance rooted in the suckless and Plan 9 traditions. The discussion is a useful snapshot of a long-running rift in software culture: minimalists who equate simplicity with quality versus practitioners who argue that real-world software must serve shifting requirements. For developers, it is a prompt to reconsider how much complexity is justified in their own tools and products. Critics note that the essay and similar suckless lists tend to conflate simplicity with reliability or quality and lean on nostalgia, pointing out that few users would trade vim, emacs, or even nano for ed. Commenters also observed that the list never touches consumer software, where sluggish smart TVs and crashing airport kiosks show the problem at its worst.

hackernews · archargelod · Dec 3, 13:16 · [Discussion](https://news.ycombinator.com/item?id=50745164)

**Background**: cat-v.org is a long-running site that hosts idiosyncratic, contrarian writings on software design and other topics, and the essay's author, Uriel, is associated with the Plan 9 operating system community. The suckless.org project, known for tools like dwm and dmenu, promotes minimalism, clarity, and frugality in code. These communities favor small, composable Unix-style programs and often criticize modern software stacks for layering abstraction upon abstraction.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Suckless.org">suckless .org - Wikipedia</a></li>
<li><a href="https://suckless.org/">software that sucks less | suckless .org software that sucks less</a></li>
<li><a href="https://cat-v.org/about">Cat-v.ORG</a></li>

</ul>
</details>

**Discussion**: Sentiment was mixed: several commenters agreed that complexity is the core problem, citing unusable smart TVs and crashing airport kiosks, while others argued the essay conflates simplicity with reliability and idealized nostalgia. A recurring counterpoint was that most software exists to satisfy shifting real-world requirements rather than to be elegant, and some defended keeping Python and SQL databases despite agreeing with the simplicity ideal.

**Tags**: `#software-quality`, `#simplicity`, `#suckless`, `#complexity`, `#hacker-news`

---

<a id="item-13"></a>
## [Nvidia's Jensen Huang Blames Supply Chain 'Leakages' for Chip Smuggling](https://techcrunch.com/2026/12/03/nvidia-ceo-jensen-huang-blamed-supply-chain-leakages-for-chip-smuggling/) ⭐️ 6.0/10

Nvidia CEO Jensen Huang told a Senate hearing on Thursday that the company cannot reliably track its chips once customers resell them, describing the problem as supply chain "leakages." In the same testimony he confirmed that Nvidia stopped supplying Malaysian data center operator Megaspeed in June 2025 after the company resisted Nvidia's efforts to inspect its equipment amid concerns about smuggling to China. The testimony pushes chipmakers into the center of the US export-control enforcement debate, raising the question of how far Nvidia is responsible for where its hardware ends up after the first sale. It could shape future rules requiring greater downstream tracking and due diligence from AI hardware vendors, affecting Nvidia's customers and resellers across Southeast Asia. Huang framed the limitation as structural: Nvidia sells to data center operators and OEMs, so once hardware is resold the company has no reliable way to follow it, and the Megaspeed case shows the main lever available is cutting off supply rather than tracking individual units. Megaspeed had purchased billions of dollars of Nvidia products for data centers across Southeast Asia before US authorities began investigating suspected unauthorized diversion to China, with Singapore and Malaysia opening their own probes.

rss · TechCrunch · Dec 3, 19:52

**Background**: The US government restricts exports of advanced AI accelerators such as Nvidia's data center GPUs to China, so chips are sometimes routed through third countries like Malaysia and Singapore to circumvent those controls. This practice, often called diversion or smuggling, has led to scrutiny of intermediaries that buy large volumes of Nvidia hardware without an obvious domestic use. Nvidia has argued it lacks legal and practical tools to police what customers do with chips after delivery, while lawmakers want vendors to take more responsibility for the end use of their products.

<details><summary>References</summary>
<ul>
<li><a href="https://techcrunch.com/2026/12/03/huang-explains-why-nvidia-banned-megaspeed-in-june-2025/">Huang explains why Nvidia banned Megaspeed in June 2025</a></li>
<li><a href="https://en.wikipedia.org/wiki/Megaspeed">Megaspeed - Wikipedia</a></li>
<li><a href="https://www.investopedia.com/semiconductors-supply-chain-7367716">Understanding the Semiconductor Supply Chain and Its Importance</a></li>

</ul>
</details>

**Tags**: `#Nvidia`, `#semiconductor supply chain`, `#chip smuggling`, `#export controls`, `#AI hardware`

---

<a id="item-14"></a>
## [Ford makes hands-free driving hardware standard on its $28,350 Fathom EV truck](https://techcrunch.com/2026/12/03/ford-rethinks-hands-free-driving-from-the-chip-up-starting-with-its-fathom-electric-truck/) ⭐️ 6.0/10

Ford said Wednesday that its redesigned hands-free advanced driver-assist system is inexpensive enough to be fitted as standard hardware on every Fathom vehicle, which is expected to go on sale in 2027 with a planned starting price of $28,350. Ford describes the redesign as starting "from the chip up," meaning the compute and electronics were re-architected rather than adapted from an existing premium system. Putting hands-free driving hardware on a sub-$30,000 electric truck moves driver-assist technology from an expensive premium option to a mass-market default, which raises the competitive bar for other affordable EVs. It also matters for Ford specifically, since its Model e EV division is still losing money and is targeting breakeven around 2029, making cost reduction on the new Universal EV Platform central to the truck's viability. The "chip-up" framing points to consolidating dozens of distributed electronic control units into fewer, more integrated compute modules — the zonal-architecture shift many automakers are pursuing to cut cost, weight and wiring. Caveats: this is still a hands-free Level 2 system that requires an attentive driver ready to take over, and the $28,350 figure excludes destination charges (Edmunds lists roughly $29,945 including destination).

rss · TechCrunch · Dec 3, 14:09

**Background**: Hands-free highway driving systems are advanced driver-assistance systems (ADAS) at SAE Level 2: the car can handle steering, acceleration and braking on certain roads, but the human remains responsible for the driving task and must be monitored for attention. Only a handful of production vehicles offer true hands-off operation, and until now it has mostly been a premium feature. The cost barrier has traditionally come from the electronics themselves — separate ECUs for each function, plus redundant sensors and driver-monitoring cameras — which is why Ford's claim of a chip-level redesign matters for hitting a sub-$30,000 price. Ford's Fathom is a midsize electric pickup, the first vehicle on the company's new Universal EV Platform, with preorders expected in early 2027 and deliveries later that year.

<details><summary>References</summary>
<ul>
<li><a href="https://www.kpit.com/insights/the-future-of-automotive-electronics-why-zonal-architecture-is-the-next-big-shift/">The Future of Automotive Electronics: Why Zonal Architecture ...</a></li>
<li><a href="https://www.slashgear.com/hands-on-hands-off-fords-new-driver-assist-tech-is-in-rare-company-18625442/">Hands -On, Hands -Off: Ford's New Driver Assist Tech Is In Rare...</a></li>
<li><a href="https://digitalmarketreports.com/news/88853/ford-names-its-sub-30000-electric-truck-fathom/">Ford Names Its Sub-$30,000 Electric Truck Fathom</a></li>

</ul>
</details>

**Tags**: `#autonomous driving`, `#ADAS`, `#Ford`, `#electric vehicles`, `#automotive hardware`

---

<a id="item-15"></a>
## [Inertia Enterprises plans 100M laser diodes for a fusion plant](https://techcrunch.com/2026/12/03/inertia-enterprises-needs-100m-laser-diodes-for-a-single-fusion-power-plant-heres-how-it-will-build-one/) ⭐️ 6.0/10

Inertia Enterprises plans to build a fusion power plant using 1,000 lasers, which would require roughly 100 million laser diodes, and the company is starting by developing its own diode production capability. The plan underscores that commercial inertial fusion may hinge as much on mass-manufacturing millions of semiconductor laser diodes as on achieving ignition, making the diode supply chain a critical bottleneck for cost and scalability. The 100 million figure works out to roughly 100,000 diodes per laser, and in inertial fusion architectures such diodes are typically used to pump larger solid-state lasers rather than directly ignite the fuel; the teaser offers no timeline, cost, or technical specifications.

rss · TechCrunch · Dec 3, 13:00

**Background**: Inertial confinement fusion (ICF) compresses and heats small deuterium-tritium fuel pellets using powerful lasers or X-rays, and it is one of two major fusion research paths alongside magnetic confinement. In December 2022, Lawrence Livermore National Laboratory's National Ignition Facility produced 3.15 megajoules from 2.05 MJ of laser energy, the first fusion experiment to exceed target gain of one. Commercial ICF plants would need far higher repetition rates and efficiency, which is why diode-pumped solid-state lasers—solid-state lasers energized by semiconductor laser diodes—are attracting attention.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Inertial_confinement_fusion">Inertial confinement fusion</a></li>
<li><a href="https://www.leonardo.us/blog/are-high-power-laser-diodes-ready-to-power-inertial-fusion-energy">Are High-Power Laser Diodes Ready to Power Inertial Fusion ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Diode-pumped_solid-state_laser">Diode-pumped solid-state laser</a></li>

</ul>
</details>

**Tags**: `#fusion energy`, `#laser diodes`, `#hardware manufacturing`, `#energy startups`, `#inertial fusion`

---

<a id="item-16"></a>
## [EU accuses Meta of failing to shield users from scam ads](https://www.scmp.com/news/world/europe/article/3376774/eu-accuses-meta-failing-protect-social-media-users-scam-ads) ⭐️ 6.0/10

The European Commission announced on Thursday that its investigation found "millions of these deceptive advertisements" on Facebook and Instagram, and formally accused Meta of failing to protect users from them, exposing people to "a risk of severe financial losses". The preliminary finding places Meta at risk of a large fine under the EU's Digital Services Act. This is the latest front in the EU's widening enforcement campaign against major US platforms, and it signals that Brussels now treats ad-driven fraud as a core platform-safety obligation rather than an incidental nuisance. A formal finding against Meta could translate into a penalty of up to 6% of its global annual turnover, setting a precedent for how social networks must police paid content across the whole industry. The accusation is a preliminary finding, meaning Meta can now examine the Commission's investigation file and mount a defence before any decision is finalised. Under the Digital Services Act, fines for confirmed breaches can reach 6% of a company's global annual turnover; Meta reported revenue of about $201bn for 2025.

rss · SCMP · Dec 3, 14:41

**Background**: The Digital Services Act (Regulation (EU) 2022/2065) is the EU's rulebook for online intermediaries such as social networks, marketplaces and app stores, requiring them to assess and mitigate systemic risks, including the spread of fraudulent advertising. Very large platforms like Facebook and Instagram face the strictest tier of obligations and direct supervision by the European Commission. The scam-ads case is one of several parallel DSA investigations into Meta, alongside probes into child safety and addictive "doomscrolling" design, all of which could result in fines of up to 6% of global turnover.

<details><summary>References</summary>
<ul>
<li><a href="https://digital-strategy.ec.europa.eu/en/policies/digital-services-act">The Digital Services Act | Shaping Europe ’s digital future</a></li>
<li><a href="https://www.theguardian.com/technology/2026/apr/29/meta-found-in-breach-of-eu-law-for-failing-to-keep-children-off-platforms">Meta found in breach of EU law for failing to keep children off platforms</a></li>
<li><a href="https://www.brusselstimes.com/2224160/brains-on-autopilot-meta-under-eu-fire-for-addictive-doomscrolling-design">'Brains on autopilot': Meta under EU fire for addictive doomscrolling....</a></li>

</ul>
</details>

**Tags**: `#EU regulation`, `#Meta`, `#platform safety`, `#scam ads`, `#tech policy`

---

<a id="item-17"></a>
## [China's AZSPACE launches uncrewed lab aimed at first private space station](https://www.scmp.com/news/china/science/article/3376699/chinese-firm-launches-commercial-space-station-test-manufacturing-orbit) ⭐️ 6.0/10

Beijing-based start-up AZSPACE launched a pair of linked, uncrewed spacecraft on Wednesday that it hopes will grow into China's first privately built space station, a cheaper and faster alternative to the state-run Tiangong for testing new computer chip materials, medicines and crop seeds in orbit. If the lab reaches operational status, it would give China a commercial platform for microgravity research and mark a step toward an in-space manufacturing market that many companies have proposed but none have yet realized in orbit. Although many commercial space stations have been proposed or planned worldwide, none has yet reached orbit and some projects have been scrapped over technical or financial difficulties, so AZSPACE's path from an uncrewed test lab to a full station remains unproven.

rss · SCMP · Dec 3, 13:00

**Background**: In-space manufacturing exploits microgravity, where crystals can form more uniformly and without the convection and settling that occur on Earth, which researchers believe could yield better semiconductor materials, more effective protein-based drugs and higher-quality optical fibers. AZSPACE, also known as Beijing Ziwei Yutong Technology, previously flew the DEAR-1 (Di'er-1) recoverable capsule in December 2023 and has published plans through 2026 that include reusable suborbital vehicles, a commercial space station and larger orbital spacecraft. China's state-run Tiangong station currently serves as the country's only crewed orbital outpost, and the government has been encouraging private firms to complement it.

<details><summary>References</summary>
<ul>
<li><a href="https://www.factoriesinspace.com/azspace">AZSpace (Ziwei Technology, Ziwei Yutong Keji YG) - Factories in Space</a></li>
<li><a href="https://www.polarisintelligence.co/organizations/beijing-ziwei-yutong-technology-co-ltd-azspace">Beijing Ziwei Yutong Technology Co., Ltd. ( AZSpace ) | Space ...</a></li>
<li><a href="https://www.orbitalintel.org/technology/in-space-manufacturing-explained/">In-Space Manufacturing Explained: Missions and Hardware</a></li>

</ul>
</details>

**Tags**: `#commercial space`, `#orbital manufacturing`, `#China space industry`, `#AZSPACE`, `#space stations`

---

<a id="item-18"></a>
## [Nomura: US export curbs may shift US$20 billion of China AI chip spend to local suppliers](https://www.scmp.com/tech/tech-war/article/3376733/us-export-curbs-could-push-us20-billion-china-ai-chip-spending-local-firms-nomura) ⭐️ 6.0/10

Nomura analysts led by Donnie estimate that tighter US export controls could redirect as much as US$20 billion a year of Chinese chip purchasing away from Nvidia and overseas foundries toward domestic suppliers. The figure is derived from an estimated US$80 billion that Chinese tech companies spent on Nvidia's advanced processors and overseas foundry services over the four years through 2026, including projected outlays for this year. The projection suggests that export controls, rather than simply blocking Chinese AI development, could act as a large-scale subsidy for the domestic chip supply chain by forcing captive demand toward local vendors. If realized, a shift of this size would reshape revenue flows for Nvidia and overseas foundries while giving Chinese AI chip designers and foundries a much larger domestic base to scale on. The US$20 billion annual figure is an analyst projection rather than a reported contract or spending commitment, and it is calculated from a four-year, US$80 billion baseline of Chinese spending on Nvidia processors plus overseas foundry services through 2026. Because it bundles chip purchases and fabrication services together, the actual split between the two — and how much can realistically be absorbed by domestic alternatives — remains uncertain.

rss · SCMP · Dec 3, 12:00

**Background**: US export controls restrict the sale of advanced AI processors, notably Nvidia's top-end data-centre GPUs, to Chinese customers, and also limit Chinese firms' access to advanced overseas chip fabrication. As a result, Chinese internet and AI companies have had to look for domestic chip designers and domestic foundries as substitutes. Nomura's analysis quantifies how much of that spending could plausibly migrate to local suppliers under tighter rules.

**Tags**: `#AI chips`, `#export controls`, `#China semiconductors`, `#Nvidia`, `#supply chain`

---

<a id="item-19"></a>
## [US Tightens AI Chip Export Rules, but Southeast Asia's Data Centre Boom Continues](https://www.scmp.com/opinion/asia-opinion/article/3376672/china-risk-wont-halt-southeast-asias-data-centre-boom) ⭐️ 6.0/10

On November 16, the US Commerce Department announced an interim rule that requires companies to obtain licences to export, re-export or transfer advanced AI chips and servers to data centres anywhere in the world if Chinese entities could gain remote access to that compute — closing a major loophole in the export control regime. An SCMP opinion piece argues that neither this crackdown nor the fallout from the Nvidia spying scandal will slow Southeast Asia's data centre buildout. Chinese hyperscalers and AI labs that are barred from buying Nvidia's most advanced GPUs have instead rented computing power from overseas data centres and cloud providers, so this rule pulls global data centre operators in Southeast Asia and elsewhere directly into the US licensing regime. That raises compliance costs and legal uncertainty for regional providers that want to serve both Chinese and American customers, and could reshape where AI compute capacity gets built. The measure is an interim rule built around a licensing requirement rather than an outright ban, and enforcement has historically focused on chip smuggling routes through Southeast Asia, notably Malaysia, where much of the activity was technically legal. The SCMP piece is commentary and offers little technical detail on how the licence process would work or which specific chip and memory thresholds apply.

rss · SCMP · Dec 3, 08:30

**Background**: US export controls restrict the sale of advanced AI accelerators such as Nvidia's top-end GPUs to China, but until now they did not clearly cover Chinese firms renting equivalent compute from data centres located outside China. Hyperscalers are large-scale cloud and internet companies that buy compute in bulk, and Southeast Asia — particularly Malaysia and Singapore — has become a fast-growing hub for data centre capacity serving both regional demand and foreign AI workloads. The new rule arrives amid the Nvidia spying scandal, after The New York Times reported in late October that CEO Jensen Huang had been the target of a spy plot linked to the Chinese government, intensifying congressional scrutiny of the company's export-control compliance.

<details><summary>References</summary>
<ul>
<li><a href="https://techcrunch.com/2026/11/16/us-tightens-ai-chip-export-controls-to-deter-chinese-companies-from-accessing-compute-remotely/">US tightens AI chip export controls to deter Chinese ...</a></li>
<li><a href="https://www.csis.org/analysis/new-export-controls-remote-access-implications-industry-and-competition-china">New Export Controls on Remote Access: The Implications for ...</a></li>
<li><a href="https://www.nytimes.com/2026/10/30/business/malaysia-data-center-china.html">How One Country Became the Unlikely Crossroads of the Global...</a></li>

</ul>
</details>

**Tags**: `#AI infrastructure`, `#export controls`, `#data centers`, `#Southeast Asia`, `#geopolitics`

---