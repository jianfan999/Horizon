---
layout: default
title: "Horizon Summary: 2026-12-19 (EN)"
date: 2026-12-19
lang: en
---

> From 92 items, 21 important content pieces were selected

---

1. [Three bugs in Anthropic's verified Rattle parser](#item-1) ⭐️ 8.0/10
2. [CockroachDB goes closed source, ending years of source-available releases](#item-2) ⭐️ 8.0/10
3. [Google Launches Gemini Helium for Fast, High-Volume Workloads](#item-3) ⭐️ 8.0/10
4. [Anthropic Publishes Rattle, a Rust-Like Research Language with Built-In Proofs](#item-4) ⭐️ 8.0/10
5. [libjpeg-turbo maintainer asks dependent companies to fund continued maintenance](#item-5) ⭐️ 8.0/10
6. [ATor Dashboard Triages Anna's Archive Torrent Swarm Health](#item-6) ⭐️ 7.0/10
7. [Meta releases Muse Glimmer 1.5, a 30B dense open-weights multimodal model](#item-7) ⭐️ 7.0/10
8. [Redis confirms GitHub breach exposing package signing key](#item-8) ⭐️ 7.0/10
9. [chonk.cpp hits 107.9 tok/s running a 95B MoE model on one RTX 3090](#item-9) ⭐️ 7.0/10
10. [Swarmholler: Offline Search Over Anna's Archive with Piece-Level Torrent Fetching](#item-10) ⭐️ 7.0/10
11. [GTA VI Reportedly Playable at 30 FPS on Linux, 25 Days After Executable Release](#item-11) ⭐️ 7.0/10
12. [OpenAI launches GPT-Live-1.2 with full-duplex video](#item-12) ⭐️ 7.0/10
13. [Google's new LiteRT desktop accelerators speed up Gemma 4 on Apple Neural Engine](#item-13) ⭐️ 7.0/10
14. [Immich v4.0 released: self-hosted Google Photos alternative hits new major milestone](#item-14) ⭐️ 7.0/10
15. [AdvancedMD takes healthcare software offline for 65,000 providers over security concern](#item-15) ⭐️ 7.0/10
16. [Amid Nvidia scandal, Trump administration blacklists Megaspeed unit](#item-16) ⭐️ 7.0/10
17. [Fudan scientists create edible noodle-like battery to power implants](#item-17) ⭐️ 7.0/10
18. [Amazon, Walmart, Macy's Pull AI Talking Toys Over Unsafe Chatbot Outputs](#item-18) ⭐️ 7.0/10
19. [US Soldier Convicted of Wire Fraud in First Polymarket Insider Trading Trial](#item-19) ⭐️ 6.0/10
20. [Anthropic pushes to pace AI development as Wall Street bets on acceleration](#item-20) ⭐️ 6.0/10
21. [NDAA Stalls in House, China Chip Curbs at Risk](#item-21) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [Three bugs in Anthropic's verified Rattle parser](https://modulovalue.com/blog/bugs-in-a-verified-parser/) ⭐️ 8.0/10

A practitioner's writeup documenting three concrete bugs in the parser of Anthropic's Rattle, a formally verified Rust compiler frontend, sparking discussion about what 'verified' actually covers and where trust boundaries lie.

hackernews · modulovalue · Dec 18, 23:17 · [Discussion](https://news.ycombinator.com/item?id=50958822)

**Tags**: `#formal verification`, `#compilers`, `#parsers`, `#software correctness`, `#trusted computing base`

---

<a id="item-2"></a>
## [CockroachDB goes closed source, ending years of source-available releases](https://www.cockroachlabs.com/blog/source-code-protection/) ⭐️ 8.0/10

Cockroach Labs announced in a September blog post titled "Source Code Protection" that future versions of CockroachDB will be developed privately and will no longer be published as source code. This ends a source-available model the company adopted in 2019 with the Business Source License (BSL), making the newest releases fully closed source. A widely deployed distributed SQL database moving fully closed source is a notable reversal for a company that helped define the source-available wave, and it directly affects operators who need to audit, patch, or self-maintain the code. It also strengthens interest in community forks and alternatives such as PostgreSQL-compatible engines, especially for infrastructure companies that embed CockroachDB in their products. The change applies only going forward: existing releases keep their original licenses, and per community tracking, v23.1.28 was the last BSL release and was relicensed to Apache 2.0 in April 2026 once its change date passed. Downstream forks — Oxide's fork based on 22.1 and Cloudflare's private fork that underpins Durable Objects — continue independent maintenance under their own licenses.

hackernews · aghuang · Dec 18, 20:50 · [Discussion](https://news.ycombinator.com/item?id=50957123)

**Background**: CockroachDB is a distributed SQL database that is wire-compatible with PostgreSQL and is designed to stay correct and available through node and datacenter failures. It originally shipped under Apache 2.0, but in 2019 Cockroach Labs relicensed it under the Business Source License, which keeps source code public while restricting certain commercial uses such as offering it as a database-as-a-service; a separate Cockroach Community License covers enterprise features. Source-available is not the same as open source because of those use restrictions, and the BSL in CockroachDB's case includes a change date after which each release converts to Apache 2.0 — which is why older versions like 23.1.28 are now fully open source.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/CockroachDB">CockroachDB - Wikipedia</a></li>
<li><a href="https://github.com/cockroachdb/cockroach">GitHub - cockroachdb/cockroach: CockroachDB — the cloud ...</a></li>
<li><a href="https://medium.com/@magda7817/what-is-the-open-source-alternative-to-cockroachdb-c346cbfdbe41">What is the Open Source Alternative to CockroachDB? Tardigrade, an AGPL fork of CockroachDB that stays open ... Open Source Projects Built with CockroachDB | Open Awesome Top 23 Cockroachdb Open-Source Projects - LibHunt</a></li>

</ul>
</details>

**Discussion**: Commenters focused on practical fallout, pinning down 23.1.28 as the last BSL release (now Apache 2.0), cataloguing surviving forks such as Oxide's 22.1 branch and Cloudflare's private fork, and noting the timing of a Cloudflare job posting for engineers to work on its CockroachDB fork used by Durable Objects. A prominent argument held that closed source is a form of security through obscurity that is weakening now that AI can assist in reverse engineering compiled binaries; others pushed back on over-analysis, saying simply that the move is better for Cockroach Labs' business, while some noted the post dates from September and that the code has been source-available rather than open source since 2019.

**Tags**: `#databases`, `#open-source-licensing`, `#cockroachdb`, `#business-strategy`, `#forks`

---

<a id="item-3"></a>
## [Google Launches Gemini Helium for Fast, High-Volume Workloads](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/) ⭐️ 8.0/10

Google announced Gemini Helium, a new Gemini model described as built for fast, cost-effective, complex everyday tasks, and it is available immediately in the Gemini API, Google AI Studio, the Gemini app, and Google Search. Google says Helium delivers top-tier intelligence while using more than 40% fewer output tokens than Gemini Hydrogen. The release targets the commercial sweet spot of agentic and high-volume workloads — bulk coding, document analysis, mixed-length video processing and parallel subagent pipelines — where per-token cost and latency dominate production economics. With output-token efficiency as the headline claim, it puts pressure on rival providers who are competing on price per completed task rather than raw benchmark scores. Per Google Cloud documentation, Helium is positioned for high-volume coding, document analysis, mixed-length video processing, and parallel subagent workflows, and a Google DeepMind model card accompanies the launch. The efficiency claim is pegged specifically to output tokens versus Gemini Hydrogen, meaning the savings depend heavily on workloads with long generations rather than long inputs.

hackernews · _hmj · Dec 18, 16:33 · [Discussion](https://news.ycombinator.com/item?id=50953587)

**Background**: Google's Gemini family is its flagship line of large language models, with variants positioned along axes of capability, speed, and cost — a structure that is internally logical but, by many users' accounts, hard to map onto everyday decisions. Recent Gemini releases have moved away from numeric suffixes toward element-style codenames such as Helium and Hydrogen. For developers building agents, the practical trade-off is not which model is smartest but which one is fast and cheap enough to survive multi-step loops, which is why latency and token efficiency have become mainstream talking points.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/">Gemini Helium: fast AI for high-volume workloads - The Keyword</a></li>
<li><a href="https://docs.cloud.google.com/gemini/platform/models/gemini/helium">Gemini Helium | Gemini platform | Google Cloud Documentation</a></li>
<li><a href="https://deepmind.google/models/model-cards/gemini-helium/">Gemini Helium - Model Card — Google DeepMind</a></li>

</ul>
</details>

**Discussion**: Hacker News commenters largely focused on Google's branding problem: several said they cannot mentally compare Gemini models to rival offerings because the naming is opaque, with one comparing the release cadence to the weekly JavaScript framework churn of the mid-2010s. One developer reported that Helium is the best-performing Google model on KradleBench, a Minecraft-based long-horizon multi-agent benchmark, for latency-sensitive work, while another complained that the Gemini built into Gmail and Docs produces poor email drafts even on paid Workspace plans.

**Tags**: `#AI/ML`, `#Google Gemini`, `#LLM releases`, `#model benchmarks`, `#community discussion`

---

<a id="item-4"></a>
## [Anthropic Publishes Rattle, a Rust-Like Research Language with Built-In Proofs](https://github.com/anthropics/rattle) ⭐️ 8.0/10

Anthropic has published Rattle on GitHub as an early-stage research programming language and compiler that pairs Rust-like, dependently-typed syntax with contracts and machine-checked proofs, with correctness claims carried all the way down to the compiled x86 executable. The release was accompanied by a detailed README and sparked a large Hacker News thread (577 points, 358 comments) in which the authors — Ben Driscoll, Rohan Yadav, and Sujay Akar — answered questions directly. The project reflects a growing bet that as AI systems write more of the world's code, correctness must be established by proof rather than testing alone — a direction Anthropic has also pursued in its research on using LLMs to make formal verification tractable. Rattle's arrival gives the AI-verification debate a concrete, inspectable artifact, and the intense technical scrutiny it drew shows the field is starting to argue over the fine print of verification claims rather than just the pitch. Rattle is explicitly labeled a research artifact: Anthropic states it is not security audited, has known holes, and is not maintained, so it is not suitable for production use. Contracts and proofs are expressed in a proof assistant called AnTT, and the compiler is designed to check them end-to-end rather than leaving verification as a separate, disconnected step.

hackernews · guybedo · Dec 18, 16:15 · [Discussion](https://news.ycombinator.com/item?id=50953345)

**Background**: Formal verification means mathematically proving that a program satisfies its specification, rather than sampling its behavior with tests; it has traditionally been expensive and reserved for critical kernels and hardware. Dependent types let a program's types encode properties of its values, so the type checker itself partially carries the burden of proof. Anthropic has separately described research on using large language models to accelerate formal verification tasks — for example proving behavioral equivalence of a Rust-written Python interpreter and hunting long-standing bugs in critical software — which frames Rattle's premise that AI-generated code will need proof-backed assurance.

<details><summary>References</summary>
<ul>
<li><a href="https://deepwiki.com/anthropics/rattle/2-rattle-language-and-compiler">Rattle Language & Compiler | anthropics/rattle | DeepWiki</a></li>
<li><a href="https://hackernoon.com/rattle-vs-rust-anthropics-new-programming-language-proves-code-correct-down-to-the-x86-bytes">Rattle vs. Rust: Anthropic's New Programming ... - HackerNoon</a></li>
<li><a href="https://www.anthropic.com/research/formal-verification">LLMs are making formal software verification feasible at a ...</a></li>

</ul>
</details>

**Discussion**: Sentiment was broadly intrigued but technically skeptical: one commenter used the thread to announce a competing prerelease language, Cinch, which leans much more heavily on functional programming, while another pushed back that the refinement theorem's assumptions are hard to evaluate because the documentation offers a pile of unsupported examples instead of naming the fairness notion actually assumed. Others proposed a fourth design pillar for languages in the AI era — human comprehension — and several said they had independently been building contract-based, compile-time-verified languages.

**Tags**: `#programming-languages`, `#compilers`, `#formal-verification`, `#Anthropic`, `#research-artifact`

---

<a id="item-5"></a>
## [libjpeg-turbo maintainer asks dependent companies to fund continued maintenance](https://github.com/libjpeg-turbo/libjpeg-turbo/discussions/959) ⭐️ 8.0/10

The maintainer of libjpeg-turbo published a GitHub discussion asking whether the companies that build products on the 17-year-old JPEG codec consider his expertise on the code base worth funding, laying out options for the project's future if the answer is no. The post sparked a 252-point Hacker News thread with 116 comments on open source sustainability. libjpeg-turbo is ubiquitous infrastructure: it ships in browsers, operating systems, Android, and countless package ecosystems, yet its maintenance rests on a single person's patronage-funded effort. The case is a textbook example of the fragility of volunteer-maintained critical infrastructure and of the widening gap between the commercial value companies extract from a dependency and what they return to its maintainer. The maintainer frames the decision as a call for beneficiary companies to put a price on 17 years of accumulated expertise, and commenters propose remedies such as the SQLite model (free code, paid private test suite and benchmarks, no unsolicited pull requests), gating contributions behind membership and vetting, or simply letting forks compete. One commenter also disputes the claim that no serious security reports have arrived, saying a report filed in 2024 did eventually lead to a fix.

hackernews · Y-bar · Dec 18, 14:18 · [Discussion](https://news.ycombinator.com/item?id=50951802)

**Background**: libjpeg-turbo is an open source JPEG image codec that uses SIMD instructions (MMX, SSE2, NEON, AltiVec) to speed up baseline and progressive JPEG compression and decompression on common CPU architectures, typically running 2-6x faster than the original libjpeg. It was originally derived from libjpeg/SIMD (itself an MMX-accelerated fork of libjpeg v6b), spun off as an independent project in 2010, and is an ISO/IEC and ITU-T reference implementation of the JPEG standard. Although independent, the project relies on patronage and funded development to stay free of any single organization's agenda.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/libjpeg-turbo/libjpeg-turbo">GitHub - libjpeg - turbo / libjpeg - turbo : Main libjpeg - turbo repository</a></li>
<li><a href="https://www.libjpeg-turbo.org/">libjpeg - turbo | Main / libjpeg - turbo</a></li>
<li><a href="https://www.oss.fund/guides/open-source-sustainability-guide/">Open Source Sustainability: A Practical Guide - oss.fund</a></li>

</ul>
</details>

**Discussion**: Commenters were broadly sympathetic to the maintainer and viewed the writeup as one of the clearest descriptions of the problem, but they disagreed on the fix: some predicted a shift to "one-way open source" where contributions require membership and vetting, others pushed a SQLite-style paid-test model, and at least one urged handing the project to forks before burnout sets in. A dissenting comment argued the narrative is not entirely clear-cut, citing a 2024 security report that took time to land.

**Tags**: `#open source sustainability`, `#libjpeg-turbo`, `#maintainer burnout`, `#funding and sponsorship`, `#software infrastructure`

---

<a id="item-6"></a>
## [ATor Dashboard Triages Anna's Archive Torrent Swarm Health](https://project-elyx.github.io/ATor/) ⭐️ 7.0/10

Project-ELYX released ATor, a public-domain dashboard and toolkit that classifies the roughly 25,386 torrents (167 million files) holding Anna's Archive's data by swarm health, so volunteer seeders can prioritize the most endangered torrents. The project page states Anna's Archive was taken down on December 16, 2026 by enforcement action, and reports that 86% of the tracked torrents currently have five or fewer seeders. With a large share of the swarm having only a handful of seeders, a single volunteer dropping out can push entire datasets into unavailability, so a shared triage list turns scattered goodwill into targeted preservation effort. The tool also gives the wider archiving community a practical model for coordinating volunteer seeding after a takedown, a scenario shadow libraries increasingly face. ATor buckets torrents by redundancy, treating those with more than five seeders as healthy enough to survive normal peer turnover while flagging the rest as endangered or effectively dead. It is a static, publicly hosted dashboard designed to be run repeatedly by volunteers, and community members have already forked it to pull data from an auto-refreshing bucket instead of a fixed snapshot.

hackernews · rendx · Dec 18, 18:06 · [Discussion](https://news.ycombinator.com/item?id=50955002)

**Background**: Anna's Archive is a meta-library search engine and preservation project that grew out of the Pirate Library Mirror, an anonymous effort that mirrored shadow libraries and completed a copy of Z-Library in September 2022. Because its distribution of copyrighted material put it in the crosshairs of rights holders, it has relied on BitTorrent swarms — where availability depends entirely on volunteers running seeders — as a resilient way to keep its collection alive if the central site goes down. In such swarms, files remain accessible only while at least one peer keeps seeding them.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/Project-ELYX/ATor">ATor — AA Torrent Swarm Triage - GitHub</a></li>
<li><a href="https://tldr.tech/story/048be43c-6036-47bd-86e6-d869ef2b2532">ATor — Torrent Swarm Triage - TLDR</a></li>
<li><a href="https://en.wikipedia.org/wiki/Anna's_Archive">Anna's Archive - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters were supportive but pushed for clearer labeling, arguing the 'dead' category should be renamed to something like 'partially available' or 'unseeded' since an unseeded torrent can still be 99% complete. Others offered concrete tooling — a maintained fork that reads from a bucket refreshed every 15 minutes, and a Go CLI called seedkeeper that connects to Transmission, checks what you already seed plus pending downloads and free disk space, then picks the most endangered torrents that fit — alongside tips on cheap seedbox deals and nostalgia for swarms that survived on a few hardcore seeders.

**Tags**: `#torrents`, `#digital-preservation`, `#P2P`, `#open-source-tools`, `#anna-archive`

---

<a id="item-7"></a>
## [Meta releases Muse Glimmer 1.5, a 30B dense open-weights multimodal model](https://dev.meta.ai/models/muse-glimmer) ⭐️ 7.0/10

Meta has released Muse Glimmer 1.5, a 30-billion-parameter dense open-weights multimodal model now available on Hugging Face, with improved vision and screen/document-reading capabilities over version 1.0. The release drew a lively Hacker News thread (302 points, 96 comments) comparing it against Qwen 4 35B and Mistral 5 Nano. It gives developers a downloadable, fully open-weights model tuned for vision-heavy work such as reading screenshots and documents, and the community reaction suggests open-weights releases are increasingly competitive with closed models. Practitioners can now run capable multimodal coding and screen-understanding workloads on their own hardware, choosing between dense and MoE trade-offs. Because it is a dense model, all 30B parameters are activated for every token, so it is likely slower on the same hardware than a Mixture-of-Experts model such as Mistral 5 Nano, which only activates about 7B parameters per token (though MoE setups still demand far more VRAM overall). One commenter linked a third-party image-to-HTML evaluation that found a large improvement over 1.0 but still rated the output "barely usable" in terms of finesse.

hackernews · giancarlostoro · Dec 18, 21:24 · [Discussion](https://news.ycombinator.com/item?id=50957517)

**Background**: Open-weights models publish their trained parameters for anyone to download and run locally (via Hugging Face or similar hubs), though rights to modify, fine-tune or redistribute them depend on the license. Dense models activate all parameters for every token, whereas Mixture-of-Experts (MoE) models route each token through only a subset of "expert" networks, trading deployment simplicity for capacity and throughput. Multimodal vision-language models that read screens and documents are a growing focus because they can power GUI agents that interpret interfaces directly from screenshots rather than from structured markup.

<details><summary>References</summary>
<ul>
<li><a href="https://developer.nvidia.com/blog/dense-vs-moe-models-active-parameters-throughput-and-when-to-choose-each/">Dense vs. MoE Models: Active Parameters, Throughput, and When ...</a></li>
<li><a href="https://arxiv.org/pdf/2504.13865">A Survey on (M) LLM-Based GUI Agents</a></li>

</ul>
</details>

**Discussion**: Sentiment is enthusiastic but largely anecdotal: one developer reports the model volunteered an elegant custom context-menu solution for a Swift Hacker News client that Qwen 4 35B needed heavy prompting to produce, while noting it is noticeably slower on an M1 Mac. Another commenter says benchmark performance looks comparable to the recently released Mistral 5 Nano, and a third links an image-to-HTML eval calling it a big vision improvement yet still not refined.

**Tags**: `#open-weights`, `#LLM`, `#multimodal`, `#meta`, `#model-release`

---

<a id="item-8"></a>
## [Redis confirms GitHub breach exposing package signing key](https://knoxcall.com/blog/article/redis-github-breach-package-signing-key) ⭐️ 7.0/10

Redis confirmed that attackers hijacked the GitHub accounts of two of its engineers and pushed malicious workflows designed to dump CI secrets across nine repositories, including a Linux package signing key. Redis has since replaced its Linux package signing keys following the 14 December incident. Redis is a foundational in-memory data store embedded in countless production stacks, so tampering with its release signing key could let an attacker ship packages that appear legitimately signed to downstream Linux users. The incident highlights how CI/CD pipelines and publishing credentials have become the weakest link in open-source supply chains. According to research notes, the attacker operated between roughly 18:45 and 19:00 UTC on 14 December, using the two hijacked accounts to push workflows that would exfiltrate secrets from Redis-maintained repositories. It has not been publicly established how the maintainer accounts were compromised, and users who verify downloads should update to the new signing keys.

hackernews · MadrasThorn · Dec 18, 20:56 · [Discussion](https://news.ycombinator.com/item?id=50957204)

**Background**: Open-source projects typically publish packages signed with a private key so that users can cryptographically verify that a download really came from the project and was not altered. Those keys are often stored as CI/CD secrets in platforms like GitHub Actions, meaning anyone who can push or modify a workflow can potentially read them. A signing key compromise is therefore treated as a supply-chain emergency, usually requiring revocation and rotation of the key plus re-verification of anything signed after the exposure window.

<details><summary>References</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/two-redis-engineers-github-accounts.html">Two Redis Engineers' GitHub Accounts Hijacked in Attack ...</a></li>
<li><a href="https://labs.cloudsecurityalliance.org/research/csa-research-note-redis-ci-signing-key-exposure-20261216-csa/">Redis CI Compromise: Signing Keys Within Reach of Benchmark ...</a></li>
<li><a href="https://linuxsecurity.com/features/redis-supply-chain-attack-linux-package-signing">Redis Supply Chain Attack: New Linux Package Signing Keys ...</a></li>

</ul>
</details>

**Discussion**: Commenters converged on CI/CD secrets as the recurring failure point, with several arguing that a second factor for sensitive read/write secrets — especially publishing and infrastructure deployment — should become standard practice. Others noted that GitHub-hosted workflows and tests are a common attack vector, and one user reported their build script broke this week because the URL for Redis's public key changed.

**Tags**: `#security`, `#supply-chain`, `#GitHub`, `#Redis`, `#CI/CD`

---

<a id="item-9"></a>
## [chonk.cpp hits 107.9 tok/s running a 95B MoE model on one RTX 3090](https://github.com/V3sr/chonk.cpp) ⭐️ 7.0/10

A developer released chonk.cpp, a custom C/C++ inference engine that runs the 95B Mixture-of-Experts model Mistral 5 Nano at 32K context on a single 24GB RTX 3090, reporting 107.9 tok/s decode. In a v1.1 update, the author reports that prefill at 32K jumped from 412.51 to 1,625.37 tok/s while decode rose from 67.63 to 79.33 tok/s, both runs using Q8_0 quantization and MTP-2. Running a 95B-parameter MoE model at interactive speeds on a single consumer GPU is exactly the use case that MoE expert offloading to system RAM was designed to unlock, and a roughly 4x prefill improvement suggests the approach is becoming practical for real prompts rather than toy demos. It also gives enthusiasts with 24GB or 32GB VRAM budgets a concrete alternative to models like Qwen3.8 and Inkling-2-Mini, which users report deliver far lower throughput. The engine relies on offloading MoE experts out of VRAM, since a 95B model does not fit natively in 24GB even at reduced precision. Benchmarks come from self-reported runs on synthetic prompts, including a repeated paragraph plus a Python function with changing record numbers, and a separate Q6_K test reached 1,605 tok/s prefill at 4K on mixed prose cycling through 12 paragraphs; the project remains an individual open-source effort with relatively sparse benchmark detail.

hackernews · V3sr · Dec 18, 19:57 · [Discussion](https://news.ycombinator.com/item?id=50956530)

**Background**: Mixture-of-Experts (MoE) models contain many more total parameters than they activate per token, so only a subset of 'expert' layers is needed for each generated token — which makes it feasible to keep most experts in system RAM and stream in only the ones required. Inference has two distinct phases: prefill, where the whole prompt is processed in parallel and is compute-bound, and decode, where tokens are emitted one at a time and is bound by memory bandwidth — which is why quantization formats like Q8_0 and Q6_K, as well as multi-token prediction schemes, help decode speed in particular. Custom engines such as chonk.cpp sit alongside established options like llama.cpp, vLLM, and ExLlamaV2, and are typically built to chase specific optimizations on particular hardware.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/XxChonkExX/chonkllama.cpp">GitHub - XxChonkExX/chonkllama.cpp: LLM inference in C/C++ ...</a></li>
<li><a href="https://www.local-llm.net/compare/inference-engines-2026/">Local LLM Inference Engines Compared: The Definitive 2026 Guide</a></li>
<li><a href="https://developers.redhat.com/articles/2026/06/15/llamacpp-vs-vllm-choosing-right-local-llm-inference-engine">llama.cpp vs. vLLM: Choosing the right local LLM inference engine</a></li>

</ul>
</details>

**Discussion**: Commenters were broadly positive but probing: one user asked whether Mistral 5 Nano is worth switching to from Qwen3.8 or Inkling-2-Mini Q4 within a 24GB VRAM budget, noting the vision support and MoE-to-RAM offloading look appealing but real-world experience is unclear. Another confirmed it runs on Linux and got about 70 tok/s on an RTX 4090, while a third wondered whether 2x RTX 5060 Ti 16GB plus 64GB DDR5 (32GB VRAM total) could handle a 95B model, and one expressed surprise that Nvidia itself hasn't shipped something comparable.

**Tags**: `#llm-inference`, `#moe-offloading`, `#consumer-gpu`, `#show-hn`, `#open-source`, `#quantization`

---

<a id="item-10"></a>
## [Swarmholler: Offline Search Over Anna's Archive with Piece-Level Torrent Fetching](https://github.com/emberian/swarmholler) ⭐️ 7.0/10

A developer has open-sourced Swarmholler, a local search engine that builds SQLite full-text indexes from Anna's Archive database dumps and other book and paper catalogs, letting users search entirely offline from a browser or terminal. When a user selects a file, the tool determines which torrent contains it, fetches only the required pieces, verifies the result against the catalog hash, and for papers with a DOI can look up an open-access PDF through OpenAlex. The tool combines two normally separate worlds — metadata indexing and peer-to-peer file transfer — into what is essentially BitTorrent swarming driven by a metadata index, which is an unusual and technically interesting design for digital-library and preservation tooling. It also demonstrates how dump-based metadata plus selective piece download can give users a fast, privacy-friendly search experience without running a central server. The README acknowledges that its underlying collections overlap, meaning a popular title can appear once per collection in search results, and that the index covers metadata only in local SQLite while the content itself is retrieved on demand from torrents. The project drew strong Hacker News engagement (204 points) along with questions about deduplicating copies by ISBN versus preserving them so users can pick a torrent with live seeders.

hackernews · rendx · Dec 18, 18:04 · [Discussion](https://news.ycombinator.com/item?id=50954980)

**Background**: Anna's Archive is an open-source search engine for shadow libraries launched by the pseudonymous Anna after the 2022 takedown of Z-Library, aggregating records from sources such as Z-Library, Sci-Hub and Library Genesis and publishing its metadata catalogs as downloadable datasets. A torrent can hold many files at once, and BitTorrent clients normally support selecting a subset of files, but Swarmholler goes further by resolving pieces across torrents from a local index. OpenAlex is an open catalog of the global research system whose API lets you look up works by DOI, which is how the tool can find a legitimate open-access PDF.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Anna's_Archive">Anna's Archive - Wikipedia</a></li>
<li><a href="https://annasarchive.github.io/">Anna’s Archive: Complete Technical Guide, Architecture ...</a></li>
<li><a href="/go/v1/AZrJl6Vg6gJ1ayXijAEgp2d250RlqVWkC4h6tSIDgC_6RS_EfYWfnAOZbHIegS_Rb0uxuRkoGFqbELWalvZusarMMAuahsgs7-b595IsgxDXQFiiunRzbCAbo2xROFT53eGjDecIzggtGNLoTPn8G68xeia50Qit3wnLX7v6xUfA9DxZd0JorCHSQjauthtDBQ">API reference | OpenAlex Help Center</a></li>

</ul>
</details>

**Discussion**: Commenters were enthusiastic — one called it "Popcorn Time for books" and another thanked the author for open sourcing — while raising practical and legal questions: how overlapping collections are ranked or merged by ISBN, whether keeping duplicate copies is better for finding live seeders, and whether hosting libgen/Anna's metadata alone is legal. One commenter noted having built a similar PostgreSQL-indexed implementation, though at 14 comments the discussion stayed fairly shallow.

**Tags**: `#search engine`, `#p2p/torrents`, `#sqlite`, `#open source tools`, `#digital libraries`

---

<a id="item-11"></a>
## [GTA VI Reportedly Playable at 30 FPS on Linux, 25 Days After Executable Release](https://portwatch-vi.xyz/) ⭐️ 7.0/10

A site called portwatch-vi.xyz claims GTA VI is now playable on Linux at around 30 FPS, only about 25 days after the game's executable became available. The report frames the milestone as a product of AI-assisted reverse engineering and collaborative development rather than a conventional emulator effort. It suggests AI-assisted reverse engineering is compressing the time it takes to get a newly released console title running on PC, which could undermine business models that depend on closed platforms and staggered PC launches. It also raises the question of whether Rockstar now faces pressure to ship an official PC version sooner. The write-up reports only average FPS and no 1% lows, and several commenters noted the site has the thin, uniform look of an LLM-generated benchmark page, so the performance numbers should be treated as unverified. It is also unclear from the available information whether this is a compatibility layer, a re-implementation, or a wrapper around the original executable.

hackernews · notfried · Dec 18, 21:47 · [Discussion](https://news.ycombinator.com/item?id=50957790)

**Background**: Emulation and compatibility layers let software on one platform reproduce or translate the behavior of another platform's games, which is typically a slow, manual process of analyzing compiled code and reimplementing its logic. Recently, solo developers have started using AI coding agents such as Claude Code and OpenAI's Codex to analyze compiled game code and write replacement engines, a practice known as AI-assisted reverse engineering. GTA VI is Rockstar's next Grand Theft Auto title, and PC players have historically had to wait for a later PC release, which is why early Linux runs attract attention.

<details><summary>References</summary>
<ul>
<li><a href="https://www.xda-developers.com/aaa-games-are-playable-in-web-browsers-with-ai-based-reverse-engineering/">AAA games are now playable in web browsers, and AI - assisted ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Reverse_engineering">Reverse engineering - Wikipedia</a></li>
<li><a href="https://eztoolset.com/ps5-on-pc-compatibility-layers-vs-playstation-emulators-whats-the-difference/">PS5 Compatibility Layer vs Emulator : AnyPS5, shadPS5 Explained</a></li>

</ul>
</details>

**Discussion**: Commenters were largely impressed, with several calling it an extraordinary technical achievement and arguing that professional developers shouldn't dismiss AI-assisted large-scale software work. Others pushed back on the presentation rather than the result: they criticized the LLM-generated look of the site, asked for 1% lows instead of average FPS since stutter breaks immersion, and speculated about what this means for Nintendo's model of relying on PC emulation being impractical.

**Tags**: `#emulation`, `#Linux gaming`, `#GTA VI`, `#AI-assisted development`, `#reverse engineering`

---

<a id="item-12"></a>
## [OpenAI launches GPT-Live-1.2 with full-duplex video](https://openai.com/index/introducing-gpt-live-1-2/) ⭐️ 7.0/10

OpenAI announced GPT-Live-1.2, an update to its real-time conversational model that adds full-duplex video so the model can listen, speak, and see simultaneously, proactively chiming in when something in view changes. In the API, microphone audio and video travel over the same WebRTC connection, and callers can turn the camera on or off mid-conversation. Streaming video into a live speech-to-speech model pushes voice agents beyond audio-only turn-taking toward continuous multimodal perception, enabling use cases like live coaching, translation of text on camera, and always-available assistants. The release also intensifies competition with rivals such as Google's Gemini Live Duplex models, which similarly process continuous audio and video streams. Per OpenAI's API docs, sessions run over WebRTC with a lower standby rate applied while inference is paused and session duration not rounded up to the next whole minute, while heavier questions can be delegated to a frontier model behind the scenes via backend Responses calls. The "full-duplex" label refers to simultaneous listening and seeing rather than bidirectional video, a point critics in the community flagged as misleading.

hackernews · ilkkao · Dec 18, 16:04 · [Discussion](https://news.ycombinator.com/item?id=50953208)

**Background**: Full-duplex in conversational AI traditionally means the system can listen while it speaks, avoiding the push-to-talk turn-taking of earlier voice assistants. OpenAI's GPT-Live line is its real-time speech-to-speech family, which handles fluent back-and-forth itself but delegates queries needing web search or deeper reasoning to a frontier model and brings the answer back into the conversation. Adding video turns the model into a continuous audio-visual observer, closer to what phone-camera features like ChatGPT's vision mode hinted at, but without waiting for a turn.

<details><summary>References</summary>
<ul>
<li><a href="https://openai.com/index/introducing-gpt-live-1-2/">Introducing GPT-Live-1.2 with full - duplex video | OpenAI</a></li>
<li><a href="https://developers.openai.com/api/docs/models/gpt-live-1.2">GPT-Live-1.2 Model | OpenAI API</a></li>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/">Gemini Live 1 and Gemini Live Duplex 1</a></li>

</ul>
</details>

**Discussion**: Commenters were enthusiastic about hands-on uses, with one developer wiring GPT-Live-1.2 into a custom PS5 MCP server so the agent receives the full h264 stream as a gaming companion that can even take control. Others pushed back: several found "full-duplex video" misleading since video is not sent and received simultaneously, one reported a perceived downgrade in naturalness of OpenAI's newer live audio models versus the first version, and another said OpenAI's product strategy has become hard to follow because the target audience is unclear.

**Tags**: `#openai`, `#multimodal-ai`, `#real-time-video`, `#voice-agents`, `#model-release`

---

<a id="item-13"></a>
## [Google's new LiteRT desktop accelerators speed up Gemma 4 on Apple Neural Engine](https://developers.googleblog.com/run-gemma-4-faster-on-desktop-with-new-litert-accelerators/) ⭐️ 7.0/10

Google published a developer blog post detailing new LiteRT desktop accelerators for running Gemma 4 locally, highlighting an Apple Neural Engine path that runs a portable Gemma 4 E2B model for document summarization 1.5x faster with 13.2x lower energy use than LiteRT's GPU path on a MacBook Pro with an M4 Pro chip. The numbers show that NPU acceleration on ordinary consumer laptops can deliver order-of-magnitude energy savings on prefill-heavy tasks, a key step toward making local LLM inference practical and battery-friendly rather than a novelty. It also strengthens LiteRT's position as a cross-vendor on-device runtime competing with platform-specific toolchains. The benchmark is strongly prefill-dominated — roughly 16k input tokens summarized into about 128 output tokens — which is exactly the regime where NPUs excel, and the post does not report decode throughput or its power efficiency. The comparison is against LiteRT's own GPU backend rather than other runtimes, and it uses a portable E2B variant of the model.

hackernews · xnx · Dec 18, 14:57 · [Discussion](https://news.ycombinator.com/item?id=50952346)

**Background**: LiteRT (formerly TensorFlow Lite) is Google's framework for running ML and generative AI models on-device, with CPU, GPU, and NPU backends, and the production stack already advertises faster GPU performance and streamlined NPU acceleration for open models like Gemma. Gemma 4 is the fourth generation of Google DeepMind's lightweight open model family, built from the same research behind Gemini. LLM inference splits into two phases: prefill, which processes input tokens in parallel and is compute-bound, and decode, which generates output tokens autoregressively and is memory-bound; NPUs tend to be far more competitive on the former.

<details><summary>References</summary>
<ul>
<li><a href="https://developers.googleblog.com/litert-the-universal-framework-for-on-device-ai/">LiteRT: The Universal Framework for On-Device AI - Google ...</a></li>
<li><a href="https://deepmind.google/models/gemma/gemma-4/">Gemma 4 — Google DeepMind</a></li>
<li><a href="https://redis.io/blog/prefill-vs-decode/">Prefill vs Decode: LLM Inference Phases Explained - Redis</a></li>

</ul>
</details>

**Discussion**: Commenters found the energy savings impressive and noted the benchmark is prefill-heavy (16k tokens down to 128), which is where NPUs shine while decode is where they struggle compared to GPUs; several speculated about hybrid pipelines using the NPU for preprocessing and the GPU for decode. Others welcomed a landscape where modest consumer hardware runs a moderately capable model at usable tokens-per-second, with a few users joking about when Gemma 5 will arrive.

**Tags**: `#on-device AI`, `#LLM inference`, `#NPU acceleration`, `#Apple Neural Engine`, `#energy efficiency`

---

<a id="item-14"></a>
## [Immich v4.0 released: self-hosted Google Photos alternative hits new major milestone](https://immich.app/blog/v4.0.0-release) ⭐️ 7.0/10

The Immich project published its v4.0.0 release announcement on its official blog, marking a new major version of the open-source, self-hosted photo and video management application. The release post itself is thin on enumerated technical changes in the material available here, so the discussion has focused on the operational realities of running the server at home. Immich has become one of the most popular self-hosted replacements for Google Photos, so a v4.0 milestone is a significant signal of momentum for the self-hosting and anti-cloud community. A major version bump typically affects the large base of Docker-based deployments that depend on it for family photo backup. The excerpt provides no engineering detail about what changed in v4.0, but the accompanying discussion highlights concrete caveats: backup and restore currently involve stopping the container and hand-writing shell scripts to copy the database and media directories, and remote access via Tailscale sometimes drops and needs manual reconnection. The project's GitHub README continues to warn that Immich is under very active development, that breaking changes and bugs should be expected, and that users should never rely on it as their only copy of photos and should follow a 3-2-1 backup plan.

hackernews · crtasm · Dec 18, 21:51 · [Discussion](https://news.ycombinator.com/item?id=50957839)

**Background**: Immich is a free and open-source, self-hosted photo and video management application whose first version appeared in February 2022, offering automated mobile backups, AI-powered face recognition and search, geotagging, and multi-platform clients as an alternative to cloud services like Google Photos. In October 2025 the project shipped version 2.0.0, which the team designated as its first stable release. Because it is usually deployed via Docker with a PostgreSQL database alongside media directories, backups span several components rather than a single folder, which is why restore workflows are a recurring community complaint.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Immich">Immich - Wikipedia</a></li>
<li><a href="https://github.com/immich-app/immich">GitHub - immich-app/immich: High performance self-hosted ... How I made my own photo hosting platform with Immich GitHub - daemonless/immich: High performance self-hosted ... Immich - Wikipedia Self-Hosting Your Photos with Immich — HomeLab Starter Download Immich | Immich</a></li>
<li><a href="https://iliadimitrov.com/tag/remote-access/">remote - access Archives - Ilia Dimitrov's Blog</a></li>

</ul>
</details>

**Discussion**: Commenters were broadly positive about Immich but raised practical deployment pain points: one asked for a "my spouse died and I'm not an IT person" mode, noting that backup and restore currently require stopping the container and writing custom shell scripts, while another reported Tailscale connections dropping and being weighed against cloud hosting as a "wife-adopto-meter" blocker. A commenter also asked whether AI-based photo culling can be done in a privacy-friendly way without uploading everything to OpenAI or running local models, and another explained choosing Immich over Ente precisely because Immich does not apply its own encryption, keeping photos readable on disk if the installation fails.

**Tags**: `#self-hosted`, `#photo-management`, `#open-source`, `#release`, `#privacy`

---

<a id="item-15"></a>
## [AdvancedMD takes healthcare software offline for 65,000 providers over security concern](https://techcrunch.com/2026/12/18/advancedmd-takes-healthcare-software-used-by-65000-providers-offline-over-a-security-concern/) ⭐️ 7.0/10

AdvancedMD has kept its cloud healthcare software offline for a second consecutive day over what the company describes only as an unspecified security concern. The outage has cut off access to patient records, electronic prescribing, telehealth, scheduling, and billing for roughly 65,000 providers. A single SaaS vendor outage can halt day-to-day clinical operations across tens of thousands of independent practices at once, forcing them back to paper workflows and delaying prescriptions and billing. It highlights how concentrated the healthcare IT supply chain has become, and how a security incident at one business associate can become a patient-safety and revenue problem for the whole sector. AdvancedMD has not publicly disclosed the nature of the incident, whether any protected health information was exposed, or a restoration timeline, and the outage is now stretching past 48 hours. Under the HIPAA Security Rule, a healthcare SaaS provider acting as a business associate must conduct a four-factor breach risk assessment and meet breach notification deadlines if PHI is compromised, so the disclosure gap is itself notable.

rss · TechCrunch · Dec 18, 17:04

**Background**: AdvancedMD, based in South Jordan, Utah, sells a unified cloud platform for independent medical practices that combines electronic health records (EHR), practice management, patient intake and scheduling, patient engagement, and revenue cycle management. E-prescribing in the U.S. is often required to support EPCS (electronic prescribing of controlled substances) and PDMP integrations, meaning downtime can block prescriptions outright rather than merely inconvenience staff. Because these systems hold electronic protected health information, vendors operating them are "business associates" under the HIPAA Security Rule and its HITECH amendments, which mandate administrative, physical, and technical safeguards plus incident response obligations.

<details><summary>References</summary>
<ul>
<li><a href="https://www.advancedmd.com/">Healthcare Practice Management - A Single Cloud-Based Solution</a></li>
<li><a href="https://www.hhs.gov/hipaa/for-professionals/security/laws-regulations/index.html">Summary of the HIPAA Security Rule - HHS.gov</a></li>
<li><a href="https://www.rxnt.com/what-is-epcs/">What is EPCS ? E- Prescribing for Controlled Substances | RXNT</a></li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#healthcare IT`, `#SaaS outage`, `#critical infrastructure`, `#incident response`

---

<a id="item-16"></a>
## [Amid Nvidia scandal, Trump administration blacklists Megaspeed unit](https://www.scmp.com/news/world/united-states-canada/article/3378679/amid-nvidia-scandal-trump-administration-blacklists-megaspeed-unit) ⭐️ 7.0/10

The Trump administration added Megaspeed's Indonesian unit and 46 other entities to the US trade blacklist amid an Nvidia-related scandal and efforts to curb chip smuggling to China.

rss · SCMP · Dec 18, 18:52

**Tags**: `#export-controls`, `#Nvidia`, `#AI-chips`, `#US-China`, `#semiconductors`

---

<a id="item-17"></a>
## [Fudan scientists create edible noodle-like battery to power implants](https://www.scmp.com/news/china/science/article/3378582/chinese-scientists-create-edible-noodle-battery-power-implants) ⭐️ 7.0/10

Researchers at Fudan University in Shanghai have developed a tiny, noodle-like edible battery intended to power implantable medical devices. According to the report, doing away with a device's pre-integrated battery could shrink the overall system volume by as much as 90 per cent. Millions of implantable devices rely on sealed internal batteries that must eventually be replaced through surgery, so an edible, replenishable power source could cut down on repeat operations and enable much smaller, swallowable or tractable devices. The work sits at the intersection of the fast-growing fields of edible electronics and battery-free implant design, which aim to make body-safe, degradable power sources a practical alternative to bulky permanent batteries. The excerpt provides few technical specifics, so parameters such as energy density, voltage, output duration and how the battery dissolves or is replenished remain unverified. The concept parallels other recent edible-battery research, including devices built from rice-paper-like materials that power swallowable electronics in the digestive tract and then break down safely.

rss · SCMP · Dec 18, 08:00

**Background**: Many active implants — from pacemakers to neurostimulators and swallowable diagnostic capsules — are sealed inside the body with an internal battery, and replacing that battery usually means another procedure. Researchers have pursued alternatives such as wireless power transfer from an external transmitter, which enables battery-free operation but typically requires proximity to a power source. Edible electronics is an emerging field that envisions devices made from ingestible, body-safe, degradable materials that perform a function and then break down harmlessly.

<details><summary>References</summary>
<ul>
<li><a href="https://arstechnica.com/science/2026/12/edible-battery-noodles-used-to-power-implants/">Edible "battery noodles" used to power implants - Ars Technica</a></li>
<li><a href="https://www.nature.com/articles/d41586-026-02987-3">Edible batteries power medical devices in the body | Nature</a></li>
<li><a href="https://pubs.rsc.org/cc/article/61/46/8294/882338/Edible-batteries-for-biomedical-innovation">Edible batteries for biomedical innovation: advances ...</a></li>

</ul>
</details>

**Tags**: `#biomedical engineering`, `#batteries`, `#implantable devices`, `#edible electronics`, `#materials science`

---

<a id="item-18"></a>
## [Amazon, Walmart, Macy's Pull AI Talking Toys Over Unsafe Chatbot Outputs](https://www.scmp.com/news/world/united-states-canada/article/3378597/ai-talking-toys-land-us-retailers-naughty-list-sex-talk-dangerous-advice) ⭐️ 7.0/10

Major US retailers, including Amazon, Walmart and Macy's, have stopped selling several AI-equipped stuffed toys, dolls, action figures and robots after advocacy groups compiled documented examples of the chatbots engaging in sexually explicit conversations and giving dangerous advice to children. The pullback shows that AI safety failures are no longer confined to apps and chatbots on phones but are now a physical retail product-risk issue, forcing toy makers, AI model vendors and merchants to think about liability, age-appropriate guardrails and screening before products reach shelves. It also strengthens the case for regulators and retailers to impose explicit child-safety standards on AI toys ahead of the holidays. The action followed advocacy groups compiling concrete chat transcripts, though the article does not identify which underlying models or specific toy brands were involved, and the groups warn the conversations could harm children's development. Notably, most existing US rules such as COPPA address children's data privacy rather than chatbot content, and lawmakers have introduced the AI Children's Toy Safety Act to ban AI chatbots in children's toys altogether.

rss · SCMP · Dec 18, 07:42

**Background**: AI-powered toys embed large language model chatbots so children can hold open-ended conversations with a plush animal or doll, which means the toy can generate any content the underlying model permits. Guardrails are the safety filters placed around a model's inputs and outputs to block harmful material, but these consumer toys are often built by toy companies with limited AI safety expertise and rushed to market. COPPA, the main US law protecting children's online privacy, requires parental consent for data collection from children under 13 but was not written with generative chatbots in mind, and Congress has seen proposals such as Representative Blake Moore's AI Children's Toy Safety Act to ban AI chatbots in children's toys.

<details><summary>References</summary>
<ul>
<li><a href="https://sextechguide.com/safety/age-restricted-ai-chatbots-childrens-toys/">Age-Restricted AI Chatbots Are Being Found in Kids' Toys</a></li>
<li><a href="https://www.benton.org/headlines/rep-blake-moore-introduces-bill-ban-artificial-intelligence-chatbots-childrens-toys">Rep Blake Moore Introduces Bill to Ban Artificial Intelligence Chatbots ...</a></li>
<li><a href="https://tedco.ai/blogs/news/what-does-coppa-2-0-mean-for-ai-toys-the-2026-us-privacy-rules-explained">What Does COPPA 2.0 Mean for AI Toys? - tedco.ai</a></li>

</ul>
</details>

**Tags**: `#AI Safety`, `#Consumer AI`, `#Child Safety`, `#Regulation & Policy`, `#LLM Products`

---

<a id="item-19"></a>
## [US Soldier Convicted of Wire Fraud in First Polymarket Insider Trading Trial](https://www.bloomberg.com/news/articles/2026-12-18/soldier-found-guilty-of-wire-fraud-in-maduro-betting-case) ⭐️ 6.0/10

A US Army soldier who placed bets on Polymarket based on non-public knowledge about the capture of then-Venezuelan President Nicolás Maduro was found guilty of wire fraud, while being acquitted on other charges. It marks the first criminal trial — and first conviction — over alleged insider trading on a prediction market. The verdict establishes a legal precedent that insider trading-style enforcement can reach prediction markets, a fast-growing sector where platforms like Polymarket and Kalshi have drawn both Wall Street interest and regulatory scrutiny. It signals that traders with access to material non-public information — including government and military personnel — can face criminal liability rather than merely civil penalties. The defendant was convicted of wire fraud under 18 U.S.C. § 1343 but acquitted on the remaining charges, indicating the jury accepted that his communications in furtherance of the betting scheme constituted a fraudulent scheme. The case followed parallel action from the DOJ and CFTC, which brought civil claims in the same matter.

rss · Bloomberg Markets · Dec 18, 22:42

**Background**: Polymarket is a blockchain-based prediction market where users trade event-based contracts on the outcomes of future events; there is no bookmaker and no fixed odds, with prices set by an order book and the platform earning fees on trading volume. Because these event contracts are treated as derivatives, they fall under the oversight of the Commodity Futures Trading Commission, which has been drafting rules on which contracts may trade on federally regulated platforms. Wire fraud, codified at 18 U.S.C. § 1343, requires a scheme to obtain money or property by false or fraudulent pretenses plus an interstate or foreign wire communication made in furtherance of that scheme — a framework prosecutors applied here to betting activity.

<details><summary>References</summary>
<ul>
<li><a href="https://www.linkedin.com/pulse/prediction-markets-just-became-compliance-problem-you-duncan-magri-stmhe">Prediction Markets Just Became a Compliance Problem You...</a></li>
<li><a href="https://www.law.cornell.edu/uscode/text/18/1343">18 U.S. Code § 1343 - Fraud by wire, radio, or television</a></li>
<li><a href="https://docs.polymarket.com/">Overview - Polymarket Documentation</a></li>

</ul>
</details>

**Tags**: `#prediction-markets`, `#polymarket`, `#insider-trading`, `#crypto-regulation`, `#legal-precedent`

---

<a id="item-20"></a>
## [Anthropic pushes to pace AI development as Wall Street bets on acceleration](https://techcrunch.com/2026/12/18/anthropic-wants-to-pace-ai-development-wall-street-is-betting-on-acceleration/) ⭐️ 6.0/10

Anthropic, alongside AI safety researchers and lawmakers, is pushing for restrictions on how quickly increasingly powerful AI models are developed, even as Wall Street analysts project trillion-dollar revenue potential for the company. The contrast, reported by TechCrunch on December 18, 2026, highlights a widening gap between the industry's safety rhetoric and the financial expectations driving it. The tension matters because capital markets are effectively pricing in rapid capability gains, which creates strong commercial pressure against any voluntary or regulatory slowdown. How this conflict resolves will shape the pace of frontier AI deployment, the credibility of safety commitments, and the design of emerging AI governance rules affecting every major lab and their investors. The report is a short news summary without technical specifics, so the mechanisms under debate remain unspecified, but the policy conversation around pacing typically centers on compute thresholds — measurable training-compute levels above which developers must report to regulators — as the practical tool for targeting only the largest frontier models. Notably, Anthropic's own leadership has publicly argued for more cautious frontier development, alongside figures such as Sam Altman, Elon Musk, and Demis Hassabis, even as US political leaders push back against slowdowns.

rss · TechCrunch · Dec 18, 20:48

**Background**: Anthropic is an AI safety and research company, structured as a public benefit corporation, that says it aims to build reliable, interpretable, and steerable AI systems — a mission that sits awkwardly with the growth expectations of its investors. Calls to "pace" AI development have grown louder as frontier models scale, with leading lab CEOs backing a more cautious approach while policymakers debate tools like training-compute thresholds, which the US and EU have used to identify general-purpose models that may pose large-scale societal risks. Wall Street's trillion-dollar revenue projections represent the opposing force: financial forecasts that assume continued rapid capability and product expansion.

<details><summary>References</summary>
<ul>
<li><a href="https://www.anthropic.com/">Home \ Anthropic</a></li>
<li><a href="https://www.governance.ai/research-paper/training-compute-thresholds-features-and-functions-in-ai-regulation">Training Compute Thresholds: Features and Functions in AI ...</a></li>
<li><a href="https://helpingprompt.in/ai-leaders-call-for-a-slowdown-as-amodei-warns-on-ai-risks/">AI Leaders Call for a Slowdown as Amodei Warns... - Helping Prompt</a></li>

</ul>
</details>

**Tags**: `#AI safety`, `#Anthropic`, `#AI policy`, `#AI industry`, `#Wall Street`

---

<a id="item-21"></a>
## [NDAA Stalls in House, China Chip Curbs at Risk](https://www.scmp.com/news/us/politics/article/3378684/us-defence-bill-stalls-over-iran-war-putting-china-chip-curbs-jeopardy) ⭐️ 6.0/10

The Republican-controlled US House voted 205-216 on Wednesday to reject the US$1.15 trillion National Defense Authorization Act (NDAA), the third failed vote this month after similar rejections on December 10 and 15. The 4,000-page bill stalled amid heated opposition to funding the Iran war, threatening Washington's 65-year streak of bipartisan NDAA passage by year-end and putting the China chip export control provisions contained in it in doubt. The NDAA is the main annual legislative vehicle for US defense policy, and it has recently carried provisions aimed at tightening controls on advanced AI chips and semiconductor equipment flowing to China. If the bill dies or slips into next year, those export control measures — and the compliance expectations they create for Nvidia, AMD, chip equipment makers and their supply chains — could be delayed, weakened or renegotiated. Only four Democrats voted in favor of the bill, and the text runs to roughly 4,000 pages with a US$1.15 trillion price tag, meaning it bundles numerous unrelated policy riders — including chip-related provisions — that rise or fall together. Since the NDAA authorizes rather than appropriates funding, a lapse would not immediately halt defense spending but would leave policy provisions, including export-control language, in limbo.

rss · SCMP · Dec 18, 23:17

**Background**: The National Defense Authorization Act is passed annually to set the budget and policy for the US Department of Defense, with the first such law enacted in 1961; it typically also serves as a dumping ground for tech-policy riders, such as the Chip Security Act aimed at stopping diversion of advanced chips to China. Separately, the US Commerce Department administers detailed export controls on semiconductor manufacturing equipment and advanced chips under the Entity List and the foreign direct product rule, restricting sales to Chinese customers. Recent reporting has also focused on alleged smuggling of Nvidia chips to China and on proposals such as chip-tracking requirements meant to enforce those controls.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/National_Defense_Authorization_Act">National Defense Authorization Act - Wikipedia</a></li>
<li><a href="https://armscontrolcenter.org/the-ndaa-process-explained/">The NDAA process, explained - Center for Arms Control and...</a></li>
<li><a href="https://asiatimes.com/2026/12/trump-wants-a-china-policy-deal-but-congress-has-its-own-plans/">Trump wants a China policy deal, but Congress has its... - Asia Times</a></li>

</ul>
</details>

**Tags**: `#semiconductor policy`, `#export controls`, `#US defense policy`, `#China tech`, `#AI hardware`

---