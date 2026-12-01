---
layout: default
title: "Horizon Summary: 2026-12-01 (EN)"
date: 2026-12-01
lang: en
---

> From 107 items, 20 important content pieces were selected

---

1. [Anthropic Releases Galactic Quantum Lattice Algorithms with Lean 4 Proofs](#item-1) ⭐️ 9.0/10
2. [Amodei's "We Must Pace the Frontier, Part 2" Pairs a Six-Week Pretraining Pause With Calls for Embedded Evaluators](#item-2) ⭐️ 9.0/10
3. [Cloudflare Releases Open Weights for Clairic and Clairic-Flash Extraction Models](#item-3) ⭐️ 8.0/10
4. [usb2shell Turns a Crafted USB Device Into Root on Linux](#item-4) ⭐️ 8.0/10
5. [Belfort Labs Runs Llama 3.1 8B Fully Encrypted at 1.7 Tokens/Second](#item-5) ⭐️ 8.0/10
6. [Daniel Lemire: Writing a paper is no longer a signal of research ability](#item-6) ⭐️ 8.0/10
7. [OpenAI Proposes Two Principles to Keep Humans in Control of Superintelligence](#item-7) ⭐️ 8.0/10
8. [Vinnie Falco: C++ Must Modernize Its Ecosystem, and Fast](#item-8) ⭐️ 7.0/10
9. [OpenAI model IDs author of anonymous 1808 sketchbook, raising deanonymization fears](#item-9) ⭐️ 7.0/10
10. [Google and Molecule.one use AI plus an autonomous lab to find a new chemical reaction](#item-10) ⭐️ 7.0/10
11. [Canada detects suspected AI-assisted intrusion in government networks](#item-11) ⭐️ 7.0/10
12. [Akeso's Ivonescimab Beats Merck's Keytruda in Global Phase 3 Lung Cancer Trial](#item-12) ⭐️ 7.0/10
13. [Hetzner Launches Inference API for EU-Hosted AI Models](#item-13) ⭐️ 6.0/10
14. [CrowdGPT proposes crowdsourced training on consumer GPUs](#item-14) ⭐️ 6.0/10
15. [Eight Sleep offers free replacements after update bricked older devices](#item-15) ⭐️ 6.0/10
16. [Allstate tech outage stretches into second week with cause still unexplained](#item-16) ⭐️ 6.0/10
17. [UK Calls Cyberattack on Pensions Department 'AI-Enabled'](#item-17) ⭐️ 6.0/10
18. [Apple Signs News Licensing Deals to Power a Smarter Siri](#item-18) ⭐️ 6.0/10
19. [Malaysia Asks US for Nvidia Chip Importer List to Curb Diversion](#item-19) ⭐️ 6.0/10
20. [Chinese Brain Cap Speeds Learning by 10% Using Painless Electric Currents](#item-20) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [Anthropic Releases Galactic Quantum Lattice Algorithms with Lean 4 Proofs](https://github.com/anthropics/formal-math/blob/main/lattices/papers/01-quasi-polynomial-quantum-algorithms.pdf) ⭐️ 9.0/10

A paper posted in Anthropic's formal-math GitHub repository presents quasi-polynomial quantum algorithms for integral and module lattices, accompanied by a Lean 4 formalization, as part of a four-paper release on lattices. The authors explicitly label the algorithms "galactic": their running-time bounds are asymptotic, and they are not practical for the parameter sets used by ML-KEM and ML-DSA. The result directly probes the security assumptions behind lattice-based post-quantum standards such as ML-KEM and ML-DSA, making it a notable cryptanalytic and AI-for-mathematics milestone even though it does not threaten deployed systems. It also underscores why the PQC ecosystem emphasizes parameter analysis and algorithm diversity during migration. Quasi-polynomial runtime is asymptotically sub-exponential but still super-polynomial, and the "galactic" label means the constants and overheads are far too large for real cryptographic sizes. The Lean 4 formalization provides machine-checkable proofs, and no cryptographically relevant quantum computer currently exists to run such algorithms anyway.

hackernews · Skrillor · Nov 30, 23:00 · [Discussion](https://news.ycombinator.com/item?id=50707904)

**Background**: ML-KEM (FIPS 203) and ML-DSA (FIPS 204) are NIST post-quantum standards finalized in August 2024, and their security rests on the presumed hardness of lattice problems for both classical and quantum computers. A "galactic" algorithm is one with attractive asymptotic scaling but costs so large that it cannot be run on realistic inputs, a term used to distinguish theoretical from practical cryptanalysis. Lean 4 is an interactive theorem prover that lets mathematicians write proofs whose correctness is checked by machine, so a Lean formalization is meant to make the paper's claims mechanically verifiable.

<details><summary>References</summary>
<ul>
<li><a href="https://evertrust.io/guide/pqc-algorithms/">ML-KEM, ML-DSA, SLH-DSA: The NIST Post-Quantum Algorithms ...</a></li>
<li><a href="https://www.lattices.io/">What is a Lattice ? — Math Lattices Intro</a></li>
<li><a href="https://www.youtube.com/watch?v=WnKHskNts5Y">Intro to the Lean Theorem Prover | Jakob von Raumer... - YouTube</a></li>

</ul>
</details>

**Discussion**: Commenters were impressed by the leap from Karpathy's 2015 RNN generating "almost compiles" LaTeX to a 283-page novel proof, and several noted that this is part of a four-paper release. The dominant caveat was the authors' own "galactic" label: the result does not threaten deployed ML-KEM/ML-DSA, and some users wished Anthropic would publish more AI-focused technical work.

**Tags**: `#quantum algorithms`, `#lattice cryptography`, `#post-quantum cryptography`, `#formal verification`, `#AI for mathematics`

---

<a id="item-2"></a>
## [Amodei's "We Must Pace the Frontier, Part 2" Pairs a Six-Week Pretraining Pause With Calls for Embedded Evaluators](https://darioamodei.com/post/we-must-pace-the-frontier-part-2) ⭐️ 9.0/10

Anthropic CEO Dario Amodei published "We Must Pace the Frontier, Part 2" in November 2026, in which Anthropic says it has delayed pretraining its next frontier model by six weeks and will impose a 14-day waiting period before proceeding when it detects signs of recursive self-improvement. The post also proposes that all frontier AI companies be required to grant third-party evaluators permanent, employee-level access to their systems so outsiders can verify whether safety practices and risk controls actually operate as described, alongside a five-part plan for AI law. A leading lab voluntarily decelerating its own frontier training run is a first-of-its-kind test of whether "pacing" is a credible industry norm or merely a marketing posture, and it lands amid intense competition from OpenAI, Google and Chinese labs where any unilateral slowdown carries real commercial cost. If the embedded-evaluator proposal gains traction, it could become the template for the kind of external safety verification that regulators have struggled to specify. The pause is limited to pretraining for six weeks, which critics note could simply coincide with a natural post-training cycle rather than representing genuine capability restraint, and the 14-day self-improvement wait is a detection-triggered condition whose thresholds Anthropic has not detailed publicly. The employee-level evaluator access is framed as a regulatory requirement to be applied industry-wide, not merely a voluntary Anthropic commitment.

hackernews · denysvitali · Nov 30, 13:35 · [Discussion](https://news.ycombinator.com/item?id=50699609)

**Background**: "Frontier models" are the most capable AI systems at any given moment, typically trained by a handful of well-resourced labs; pretraining is the expensive first phase in which a model learns from massive text corpora before any fine-tuning or safety work. Anthropic has positioned itself as a public benefit corporation focused on steerable, interpretable and safe AI, and Amodei has argued since at least September 2026 that the industry may need to slow frontier development for alignment reasons. Recursive self-improvement refers to the hypothetical point at which an AI system can meaningfully improve its own capabilities, which safety researchers treat as a key threshold for loss of human oversight.

<details><summary>References</summary>
<ul>
<li><a href="https://darioamodei.com/post/we-must-pace-the-frontier-part-2">Dario Amodei — We Must Pace the Frontier , Part 2</a></li>
<li><a href="https://www.cnn.com/2026/11/30/tech/anthropic-pause-ai-models-safety-concerns">Anthropic is pausing the release of advanced AI models to ...</a></li>
<li><a href="https://arstechnica.com/ai/2026/11/anthropic-delays-ai-model-training-to-address-safety-self-improvement-concerns/">Anthropic delays AI model training to address safety, "self ...</a></li>

</ul>
</details>

**Discussion**: Hacker News discussion was large and sharply divided: skeptics dismissed existential risk as "a bad sci-fi plot" and asked for fiction that lays out a plausible failure sequence, while others argued the pause is not credible given competitive pressure and predicted a new model would ship shortly anyway. Several commenters questioned who actually sets the pace — pointing to the lab that released Opus and Mythos — and one argued that non-US labs have no incentive to join any slowdown, while another wished for international scientific cooperation instead of a costly competitive race.

**Tags**: `#AI safety`, `#Anthropic`, `#existential risk`, `#AI regulation`, `#frontier models`

---

<a id="item-3"></a>
## [Cloudflare Releases Open Weights for Clairic and Clairic-Flash Extraction Models](https://blog.cloudflare.com/open-clairic/) ⭐️ 8.0/10

Cloudflare has published full open weights on Hugging Face for both Clairic, its "System One" document extraction model, and Clairic-Flash, a new, lighter 9-billion-parameter variant built for faster, cheaper extraction and prediction. Both models remain available as hosted endpoints on Cloudflare Workers AI, so users can either call the API or download and self-host the weights. Open-weighting a commercially hosted extraction model gives teams an escape hatch from vendor lock-in: they can run sensitive documents entirely on-premises or in their own cloud, fine-tune on domain data, and audit behaviour, while still falling back to Workers AI for convenience. Combined with the reported pricing of roughly $0.24 per million input tokens, it puts pressure on closed document-AI and OCR APIs that charge several times more per page. Clairic is strongly typed and returns confidence scores and probabilities alongside extracted values, and Clairic-Flash packs that capability into about 9 billion parameters for lower latency. A key limitation raised by early users is that the model is geared toward fixed-schema field extraction rather than pulling out an unknown number of repeated objects, such as every line item on a receipt with counts and metadata.

hackernews · reddmachine · Dec 1, 03:08 · [Discussion](https://news.ycombinator.com/item?id=50710269)

**Background**: Document extraction models take unstructured inputs such as scanned invoices, receipts, or PDFs and turn them into structured, machine-readable fields, typically as a step in an OCR-then-parse pipeline. "Open-weight" means the trained parameters are publicly downloadable — unlike open source, training code and data are usually not included — so anyone can run, fine-tune, and host the model themselves instead of only calling a vendor's API. Cloudflare calls Clairic a "System One" model because it aims at fast, instinctive extraction and estimation from raw inputs rather than multi-step deliberation, and it first appeared in preview in October 2026.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.cloudflare.com/open-clairic/">An updated Clairic and Clairic-flash are now open-weight ...</a></li>
<li><a href="https://developers.cloudflare.com/workers-ai/models/clairic/">clairic - Cloudflare AI docs</a></li>
<li><a href="https://blog.cloudflare.com/clairic-extraction-model/">Introducing Clairic, a new System One class of extraction ...</a></li>

</ul>
</details>

**Discussion**: Practitioners were largely positive: one noted the new version is now roughly on par with the rival Scaledown service after having been clearly worse in the earlier preview, though Cloudflare's flash and full tiers cost about 2x and 5x more, and several were surprised at how cheap the per-page economics work out versus Mistral OCR. Others flagged real gaps — the inability to extract an unknown-length list of objects — while one commenter described a bespoke multi-stage local OCR pipeline combining Paddle and Granite Docling layout detection with merging heuristics and specialised table/text models, and another asked for smaller Qwen or MoE backbones to make local deployment easier.

**Tags**: `#document-extraction`, `#OCR`, `#open-weight-models`, `#Cloudflare`, `#document-AI`

---

<a id="item-4"></a>
## [usb2shell Turns a Crafted USB Device Into Root on Linux](https://usb2shell.com/) ⭐️ 8.0/10

Researchers have published usb2shell (CVE-2026-98232), a technique in which a crafted USB device causes the Linux kernel to execute an attacker-chosen command as root without any login, mount, or user click. The flaw lives in the kernel's SCSI storage code and was introduced with Command Duration Limits support in Linux 6.5; it is fixed in kernel 7.2.8, which was cut on 25 September. Unlike a rubber-ducky-style fake keyboard, this is a genuine kernel exploit chain, so one to two minutes of physical access to a locked or logged-out machine can yield root more or less undetected. The impact is bounded because it requires physical access and is already patched, but it is a strong argument for USB compartmentalization on machines exposed to untrusted devices. The bug is triggered during the initial device scan, when the kernel reads length information supplied by the USB device but fails to validate some of the reported values. Mitigation is simply keeping the kernel current: 7.2.8 contains the fix and 7.2.15 (released 1 November) is the current stable point, so maintained distributions that update within a couple of months are already covered.

hackernews · matanyall · Nov 30, 21:26 · [Discussion](https://news.ycombinator.com/item?id=50706614)

**Background**: USB devices present themselves to the host as SCSI storage or other classes, and the kernel driver must parse descriptors and command parameters supplied entirely by the device — data an attacker fully controls. Historically, such "malicious device" attacks have mostly meant emulating a keyboard or mouse (BadUSB / rubber ducky) to type commands, which requires an unlocked session and is visible on screen. A kernel memory-corruption bug in that parsing path is far more powerful, since it can run code with kernel privileges before any user logs in. Techniques like Qubes OS's USB qube, which attaches USB devices to an isolated unprivileged VM instead of dom0, are designed to contain exactly this class of failure.

<details><summary>References</summary>
<ul>
<li><a href="https://usb2shell.com/">usb 2 shell : Root on Linux from a USB Plug-In (CVE-2026-98232)</a></li>
<li><a href="https://cybersecuritynews.com/new-usb2shell-attack/">New USB2shell Attack Lets Hackers Gain Root Access with a ...</a></li>
<li><a href="https://doc.qubes-os.org/en/latest/user/advanced-topics/usb-qubes.html">USB qubes — Qubes OS 4.3.2 documentation</a></li>

</ul>
</details>

**Discussion**: Commenters pushed back on dismissing it as just another rubber ducky, stressing that it is a real SCSI driver exploit that works on locked or logged-out machines. Several noted the fix landed in kernel 7.2.8 (cut 25 September) and that anyone on a maintained distro updating every month or two is already safe, while others held it up as an endorsement of Qubes OS's USB isolation model and raised concerns about unhardened handling of malformed filesystems on untrusted disks.

**Tags**: `#linux`, `#security`, `#usb`, `#kernel-exploit`, `#privilege-escalation`

---

<a id="item-5"></a>
## [Belfort Labs Runs Llama 3.1 8B Fully Encrypted at 1.7 Tokens/Second](https://bel.belfortlabs.com/) ⭐️ 8.0/10

Belfort Labs has demonstrated end-to-end inference of Llama 3.1 8B running entirely under fully homomorphic encryption (FHE) at roughly 1.7 tokens per second, publishing details on its project site and in an accompanying paper. This means prompt tokens are encrypted by the client and the model provider performs the transformer computation without ever decrypting them. Running a modern 8B-parameter LLM on encrypted inputs at interactive-ish speeds moves FHE-based private inference from toy models toward real deployments, offering a cryptographic alternative to hardware-based confidential computing for users who do not want to trust a cloud provider's attestation. It affects anyone considering sending sensitive data to hosted LLM APIs, from healthcare and legal users to enterprises with strict data-residency rules. Even at 1.7 tokens/second the throughput is roughly two orders of magnitude below plaintext inference on commodity GPUs, and the community notes that the provider still observes approximate message lengths, a side channel that could leak information if the provider is malicious. Scaling this approach to Mixture-of-Experts models is also an open question, since FHE costs grow with the number of operations rather than being a natural fit for sparse, data-dependent routing.

hackernews · solyin · Nov 30, 22:27 · [Discussion](https://news.ycombinator.com/item?id=50707490)

**Background**: Fully homomorphic encryption lets a server compute on ciphertexts and return an encrypted result that the client decrypts, so the server never sees the plaintext data or the model activations. LLM inference is dominated by matrix multiplications in transformer layers, which are mathematically simple but involve billions of operations, and each FHE operation costs far more than its plaintext counterpart — a performance gap that is architectural rather than a matter of waiting for faster chips. An alternative approach, confidential computing, instead runs ordinary plaintext inference inside hardware enclaves such as TEEs, which is much faster but relies on trusting the chip vendor's attestation chain.

<details><summary>References</summary>
<ul>
<li><a href="https://www.vldb.org/pvldb/vol19/p4927-lim.pdf">Private LLM Inference with Homomorphic Encryption</a></li>
<li><a href="https://eprint.iacr.org/2026/935">SoK: Private LLM Inference using Approximate Homomorphic ...</a></li>
<li><a href="https://www.donomasoftware.com/homomorphic-encryption-too-slow/">Homomorphic Encryption is Too Slow. Now What?</a></li>

</ul>
</details>

**Discussion**: Hacker News commenters were impressed by the milestone but split on its practical value: several expected better performance, questioned whether FHE can ever scale efficiently to MoE models, and argued confidential computing offers comparable confidentiality with far less overhead when providers supply a solid attestation trail. Others focused on residual leakage, noting the provider still learns each message's length and could exploit that side channel, and one commenter asked why matrix multiplication — supposedly FHE's strong suit — carries such a large penalty compared with database-style lookups on encrypted data.

**Tags**: `#homomorphic encryption`, `#privacy-preserving ML`, `#LLM inference`, `#confidential computing`, `#Llama 3.1`

---

<a id="item-6"></a>
## [Daniel Lemire: Writing a paper is no longer a signal of research ability](https://lemire.me/blog/2026/11/30/writing-a-paper-is-no-longer-a-signal/) ⭐️ 8.0/10

In a blog post published on November 30, 2026, Daniel Lemire argues that because large language models make it cheap to produce polished academic prose, merely publishing a paper no longer reliably signals research competence. The accompanying Hacker News discussion extended the argument beyond academia to industry design documents and to how conferences and hiring committees evaluate candidates. Scientific publishing and engineering careers both rely on artifacts like papers and design docs as proxies for competence, so if those artifacts become trivially cheap to generate, evaluation systems built on them lose their filtering power. This affects conference reviewers, hiring managers, PhD students, and anyone whose credibility is currently inferred from written output rather than verified work. A reviewer with roughly a decade of CS peer-review experience, serving on two top-conference program committees in 2026, reports that across ~30 submissions typos and grammar errors have nearly vanished, yet many submissions have become essentially incomprehensible. In industry, one commenter notes that design documents which once marked the jump to Senior Software Engineer can now be generated with minimal effort but fall apart under scrutiny.

hackernews · zdw · Nov 30, 21:27 · [Discussion](https://news.ycombinator.com/item?id=50706635)

**Background**: Academic hiring, promotion, and conference acceptance have long used the published paper as a proxy signal: the assumption is that only someone with real research skill can conceive, execute, and clearly communicate a study. Large language models break that assumption by decoupling polished writing from underlying understanding, since they can generate fluent, well-structured text on demand. The same logic applies to engineering design documents, which historically demonstrated that an engineer could reason about a system and defend it with data.

**Discussion**: The Hacker News thread was broadly sympathetic to the thesis but split on remedies: a PhD candidate argues paper quality has always been relative and the right response is to raise the bar rather than mourn the old signal, while another commenter insists academics should focus on furthering understanding rather than chasing artifacts. Several commenters also lamented a real loss, noting that writing about a topic is itself one of the best ways to learn it, so cheap outsourcing erodes a valuable learning process.

**Tags**: `#academia`, `#LLMs`, `#research-evaluation`, `#software-engineering`, `#AI-impact`

---

<a id="item-7"></a>
## [OpenAI Proposes Two Principles to Keep Humans in Control of Superintelligence](https://openai.com/index/people-must-remain-in-control-of-the-future/) ⭐️ 8.0/10

OpenAI published a policy position titled "People must remain in control of the future," proposing two principles for shaping standards around advanced AI: first, there should be evolving limits on how much smarter superintelligence becomes relative to people, and second, progress beyond successive capability thresholds should require demonstrating that sufficient safeguards are in place. The proposal signals that a leading frontier lab is publicly endorsing capability ceilings and threshold-based gating, which could shape how governments write rules for frontier models and, by extension, determine market access and compliance burdens for every developer. It also intensifies the fight over whether such standards are genuine safety measures or a moat that entrenches incumbent labs. The post lays out principles rather than concrete numbers, so it does not specify what counts as "smart relative to people," who measures it, who certifies that safeguards are sufficient, or how open-weight and self-hosted models would ever be covered by such a regime. The two-part structure—sliding relative capability limits plus checkpoint-style demonstrations—closely mirrors existing risk-tiered regulatory approaches rather than introducing a new mechanism.

hackernews · j4mie · Nov 30, 18:49 · [Discussion](https://news.ycombinator.com/item?id=50704063)

**Background**: Superintelligence refers to a hypothetical agent with intelligence far surpassing the most gifted human minds—an artificial system whose intellectual scope goes beyond human intelligence entirely. Because such a system does not yet exist, governance proposals tend to focus on process: capability thresholds, evaluation checkpoints, and required safety demonstrations before training runs or deployments proceed. Regulators are already moving in this direction, for example the EU AI Act's phased rollout of rules for high-risk systems and the U.S. NIST AI Risk Management Framework, so a lab's stance on thresholds is effectively a position on how those regimes should be written.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Superintelligence">Superintelligence - Wikipedia</a></li>
<li><a href="https://www.ibm.com/think/topics/artificial-superintelligence">What Is Artificial Superintelligence ? | IBM</a></li>
<li><a href="https://www.hungyichen.com/en/insights/ai-governance-regulatory-landscape-2026">AI Governance and Regulation 2026: A Complete Guide to Global ...</a></li>

</ul>
</details>

**Discussion**: Hacker News commenters were broadly skeptical: tomrod reads the two principles as the same years-old call for a default regulatory moat protecting large providers, while tmsh argues the bigger risk is decentralized bad actors using AI faster than defensive AI or slow-moving institutions like nuclear commissions and non-proliferation treaties can respond. Others pushed back on the framing itself, with 6thbit questioning what "losing control of the future" concretely means, and CuriouslyC arguing that industrial-scale compute should be nationalized and operated in public.

**Tags**: `#AI governance`, `#OpenAI`, `#AI safety`, `#regulation`, `#superintelligence`

---

<a id="item-8"></a>
## [Vinnie Falco: C++ Must Modernize Its Ecosystem, and Fast](https://www.vinniefalco.com/p/c-needs-to-catch-up-and-fast) ⭐️ 7.0/10

Vinnie Falco, a well-known C++ library author, published an essay titled "C++ Needs to Catch Up, and Fast" arguing that the language must rapidly modernize its ecosystem and tooling rather than only adding language features. The post sparked a lively Hacker News debate about C++'s build and dependency pain, its compatibility constraints, async I/O standardization, and competition from newer languages. C++ still underpins finance, game engines, embedded systems, and much of the infrastructure that newer languages sit on, so its tooling friction directly affects a huge number of working engineers. If the ecosystem does not improve, developers and AI-assisted code generation are increasingly likely to drift toward Rust and other languages with integrated build and package tooling. The discussion highlights that C++ has no single universal package manager or build system — projects juggle CMake alongside Conan, vcpkg, and others — and that dependency chains can break on mismatched standard library versions, such as an abseil deep dependency misdetecting the C++ standard and failing on std::string_view. A common symptom is library authors advertising "header-only, zero dependencies!" as a selling point, and the article also touches on the difficulty of standardizing universal async I/O.

hackernews · simonask · Dec 1, 08:18 · [Discussion](https://news.ycombinator.com/item?id=50712143)

**Background**: C++ is an ISO-standardized compiled systems language whose committee ships a new standard roughly every three years (C++20, C++23, C++26). Unlike Rust's Cargo or Python's pip, it has never had an official package manager or build system, so the community relies on third-party tools such as Conan and vcpkg layered on top of CMake, which is itself a frequent source of frustration. Because C++ prizes source and ABI stability for decades-old codebases, fixes often require breaking changes that the community has been reluctant to accept.

<details><summary>References</summary>
<ul>
<li><a href="https://conan.io/">Conan — Homepage - Conan 2.0: C and C++ Open Source Package ...</a></li>
<li><a href="https://moderncppdevops.com/pkg-mngr-roundup/">C++ Package Managers: The Ultimate Roundup | Modern C++ DevOps</a></li>
<li><a href="https://hackingcpp.com/cpp/tools/package_managers">C++ Package Managers in 2026 | hacking C++</a></li>

</ul>
</details>

**Discussion**: Commenters largely agreed with the article's diagnosis: one engineer described five years of fighting CMake and abseil version-detection segfaults in finance, where binary-only dependencies can add days of work. Others were more fatalistic, arguing that C++ is "dying" because AI makes it easier to write Rust, rewrite C++ into Rust, and exploit C++ code, while one commenter noted C shares most of these problems (no universal package manager, no "C SDK") and praised C++'s async I/O standardization effort as a genuinely hard, noble problem.

**Tags**: `#C++`, `#programming languages`, `#software engineering`, `#package management`, `#developer tooling`

---

<a id="item-9"></a>
## [OpenAI model IDs author of anonymous 1808 sketchbook, raising deanonymization fears](https://techcrunch.com/2026/11/30/openais-latest-model-cracked-a-historical-mystery-thats-a-warning-for-the-future/) ⭐️ 7.0/10

OpenAI's latest model identified the obscure French nobleman who authored an anonymous sketchbook from 1808, according to a TechCrunch report. The article presents the feat less as a charming historical curiosity than as a signal of how capable large language models are becoming at re-attributing anonymous material. The episode suggests LLMs can now stitch together scattered historical and textual clues to unmask anonymous authors, a task that previously required years of specialist archival work. That capability has obvious upside for historians and archivists, but it also points to growing risks around deanonymization of anyone whose writing, style, or data trails are public. The available material is only a one-sentence summary, so the model version, the prompts used, the specific documentary evidence it drew on, and whether historians have verified the identification are all unstated. The article frames the result as a warning about future attribution and privacy rather than as a peer-reviewed finding.

rss · TechCrunch · Nov 30, 20:09

**Background**: Attribution of anonymous historical works has traditionally relied on stylometry (statistical analysis of writing style), handwriting analysis, provenance research, and archival detective work, often taking scholars years. Large language models trained on vast text corpora can cross-reference names, dates, places, and stylistic patterns at scale, making some of that detective work far faster. The same techniques raise concerns in the present day, since stylometry-assisted AI could potentially link anonymous or pseudonymous writings — from forum posts to leaked documents — back to real individuals.

**Tags**: `#AI/ML`, `#LLM capabilities`, `#historical attribution`, `#privacy implications`, `#AI ethics`

---

<a id="item-10"></a>
## [Google and Molecule.one use AI plus an autonomous lab to find a new chemical reaction](https://techcrunch.com/2026/11/30/new-ai-driven-chemistry-discovery-points-the-way-to-alien-science/) ⭐️ 7.0/10

Google and Molecule.one paired frontier AI with an autonomous laboratory to discover a commercially relevant chemical reaction, reportedly proposing a one-pot nitrogen-deletion reaction within about three days and planning 384 experiments in roughly 30 minutes. The work is being framed as a step toward 'alien science', in which AI designs and runs experiments that human chemists would not have thought to try. If AI can reliably propose and validate commercially useful reactions, it could shorten the discovery cycle for drug candidates and specialty materials that today rely on years of expert trial and error. It also signals a shift in the AI-for-science race from predicting properties on paper toward closing the loop with real robotic experimentation. Molecule.one's Maria platform combines frontier AI models with a microliter-scale high-throughput experimentation (HTE) lab and proprietary reaction data, which is what allows the system to test many conditions cheaply. The public description remains thin on peer review, yield figures, and how much human chemist intervention was required, so the commercial significance should be treated as promising rather than definitively proven.

rss · TechCrunch · Nov 30, 17:00

**Background**: Traditional chemistry discovery follows a hypothesis-then-test loop: researchers propose a reaction, then run many experiments to see whether it works. 'Self-driving' or autonomous laboratories replace much of that manual benchwork with robotic synthesis hardware and automated analysis, allowing an AI model to design an experiment, run it, learn from the result, and design the next one. The 'alien science' label refers to the idea that such systems might explore regions of chemical space that human intuition routinely skips, producing results that look strange to chemists but are empirically valid.

<details><summary>References</summary>
<ul>
<li><a href="https://techcrunch.com/2026/11/30/new-ai-driven-chemistry-discovery-points-the-way-to-alien-science/">New AI-driven chemistry discovery points the way to ‘alien ...</a></li>
<li><a href="https://molecule.one/">molecule.one - Chemistry AI for Autonomous Discovery</a></li>
<li><a href="https://aichief.com/news/exclusive-new-ai-driven-chemistry-discovery-points-the-way-to-alien-science/">Exclusive: New AI-driven chemistry discovery points the way ...</a></li>

</ul>
</details>

**Tags**: `#AI for science`, `#chemistry`, `#automated laboratories`, `#drug discovery`, `#materials science`

---

<a id="item-11"></a>
## [Canada detects suspected AI-assisted intrusion in government networks](https://www.scmp.com/news/world/united-states-canada/article/3376374/canadian-government-detects-suspected-ai-assisted-cyberattack) ⭐️ 7.0/10

The Canadian government said on Monday that it had detected unauthorized activity in its networks over the past several weeks that apparently involved artificial intelligence tools, and it warned that some public websites and services may temporarily go offline as a precaution. Foreign Affairs Minister Anita Anand said the foreign ministry was among those that discovered a breach, and the Office of the Chief Information Officer said any shutdowns would be precautionary while security patches are installed. This is a notable case of a national government publicly attributing an intrusion at least partly to AI tooling, which could accelerate how governments treat AI as an offensive cyber capability rather than only a defensive one. Precautionary takedowns of public-facing services also signal that incident response is being prioritized over service continuity, a trade-off that affects citizens and businesses relying on government portals. The disclosure came from the Office of the Chief Information Officer, which said the activity had been observed over the past several weeks and that service outages would be temporary while patches are applied. The excerpt gives no details on which systems were affected, how AI was used in the intrusion, or whether data was exfiltrated.

rss · SCMP · Dec 1, 04:05

**Background**: AI-assisted cyberattacks generally refer to the use of large language models or automation to speed up tasks such as phishing text generation, vulnerability scanning, malware obfuscation, or reconnaissance, rather than a fully autonomous attack. Government networks are attractive targets because they hold citizen data and diplomatic communications, and national agencies typically respond by isolating systems, patching, and rotating credentials. Canada has previously dealt with high-profile breaches of its public services, making rapid disclosure and patching a sensitive political matter.

**Tags**: `#cybersecurity`, `#AI-assisted attacks`, `#government breach`, `#Canada`, `#incident response`

---

<a id="item-12"></a>
## [Akeso's Ivonescimab Beats Merck's Keytruda in Global Phase 3 Lung Cancer Trial](https://www.scmp.com/business/china-business/article/3376363/global-efficacy-akesos-cancer-therapy-drives-share-price-us-partners-skyrocketing) ⭐️ 7.0/10

Akeso's dual-target cancer drug ivonescimab (AK112) outperformed Merck's Keytruda in a large global Phase 3 trial testing each drug in combination with chemotherapy for metastatic non-small cell lung cancer, according to US partner Summit Therapeutics. The result sent Akeso's Hong Kong-listed shares up 31% and nearly doubled Summit Therapeutics' stock overnight. This is the first time any drug has beaten Keytruda — the world's best-selling cancer therapy and the backbone of first-line immuno-oncology treatment — head-to-head in a large global Phase 3 trial, which could reshape the standard of care for the most common type of lung cancer. It also marks a notable milestone for Chinese biotech innovation, lifting sentiment across the sector and validating a China-developed molecule on the global stage. Ivonescimab is a first-in-class tetravalent bispecific antibody that simultaneously blocks PD-1 on T cells and VEGF in the tumor microenvironment, aiming to concentrate immune activation where tumors suppress immune responses. The reported result covers the chemotherapy-combination setting in metastatic NSCLC; full efficacy and safety data, including progression-free and overall survival figures and toxicity comparisons, have yet to be fully detailed publicly.

rss · SCMP · Dec 1, 02:19

**Background**: Keytruda (pembrolizumab) is Merck's anti-PD-1 antibody and the world's top-selling cancer drug, widely used as first-line therapy in NSCLC, so beating it in a head-to-head trial is a high bar. Bispecific antibodies are engineered molecules that bind two different targets at once, and in oncology they are designed to boost specificity and synergistically modulate anti-tumor immunity. Ivonescimab combines PD-1 blockade with VEGF inhibition in a single molecule, a design intended to link immune activation directly to the tumor's immunosuppressive environment.

<details><summary>References</summary>
<ul>
<li><a href="https://www.smmttx.com/ivonescimab-smt112/ivonescimabmechanism-of-action/">Mechanism of Action - Summit Therapeutics</a></li>
<li><a href="https://www.thelancet.com/journals/eclinm/article/PIIS2589-5370(23)00283-3/fulltext">AK112, a novel PD-1/VEGF bispecific antibody, in combination ...</a></li>
<li><a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC12320366/">Bispecific antibodies: unleashing a new era in oncology ...</a></li>

</ul>
</details>

**Tags**: `#biotech`, `#clinical-trials`, `#oncology`, `#pharmaceuticals`, `#china-tech`

---

<a id="item-13"></a>
## [Hetzner Launches Inference API for EU-Hosted AI Models](https://www.hetzner.com/ai/inference-api/) ⭐️ 6.0/10

Hetzner has launched an inference API, letting customers run hosted AI models through its cloud platform with unified billing. The launch is drawing interest from European users who value EU-based hosting rather than relying on US-centric model marketplaces. For European companies with data-residency or procurement constraints, Hetzner offers a familiar EU cloud vendor for AI inference instead of routing requests through OpenRouter or US providers. It is more an incremental market entry than a technical breakthrough, but it increases competition among inference providers. The offering is positioned as a simple inference endpoint integrated with Hetzner's existing billing, and commenters mention support for embeddings and caching. However, users question whether its pricing is actually cheaper than other European inference providers and note that the model lineup is limited.

hackernews · PaoloBarbolini · Dec 1, 08:51 · [Discussion](https://news.ycombinator.com/item?id=50712416)

**Background**: An inference API lets applications send prompts to an already-trained model and receive generated output, with usage typically billed per token or request; it is separate from training, which happens once before deployment. Hetzner is a German hosting and cloud provider known for inexpensive servers and infrastructure services in Europe. OpenRouter, mentioned by commenters, is a marketplace/router that lets users access many models from different providers through one API.

<details><summary>References</summary>
<ul>
<li><a href="https://www.together.ai/blog/llm-inference">LLM inference : How it works and how to optimize it</a></li>
<li><a href="https://benchlm.ai/blog/posts/what-is-inference-in-ai">What Is Inference in AI? Training vs Inference , Cost and... | BenchLM.ai</a></li>

</ul>
</details>

**Discussion**: Commenters are split: some see Hetzner as a trustworthy EU-only inference partner that simplifies billing alongside existing services, while others criticize limited model choice, non-anonymous payment, and pricing that may not beat rivals. One long-time customer also raised concerns about past S3 outages and poor support, adding a reliability caveat.

**Tags**: `#hetzner`, `#inference-api`, `#cloud-computing`, `#eu-tech`, `#ai-infrastructure`

---

<a id="item-14"></a>
## [CrowdGPT proposes crowdsourced training on consumer GPUs](https://www.crowdgpt.net/) ⭐️ 6.0/10

CrowdGPT is an open-source framework that aims to train AI models collaboratively on consumer GPUs that are already powered on, marketed as a '0$, datacenterless and 100% open' alternative to datacenter training. Its v3.1 release adds simultaneous training and uploading plus an enhanced CLI client. The project tests whether volunteered consumer compute can democratize AI development and reuse idle hardware, potentially letting communities train open models without large datacenter investments. However, the HN debate shows that efficiency, memory capacity and interconnect limits remain major barriers to making crowdsourced training competitive with centralized clusters. CrowdGPT claims it requires no new datacenters or additional hardware manufacturing, but critics note that a consumer GPU draws roughly the same energy whether used at home or in a datacenter, and that datacenter-level optimization is impossible to match at home. Training is also constrained by GPU memory capacity and the lack of low-latency interconnects such as NVLink, so the same training effort may require far more energy, CO2 and silicon.

hackernews · Vxtzq · Nov 30, 19:48 · [Discussion](https://news.ycombinator.com/item?id=50705136)

**Background**: Distributed training splits a model or dataset across many GPUs, but large language models typically rely on high-bandwidth, low-latency links such as NVLink and on datacenter GPUs with large memory pools so that thousands of chips can work as one cluster. Consumer GPUs have much less memory and are connected over ordinary networks, which makes it hard to train frontier-scale models even if idle compute is plentiful. CrowdGPT is an attempt to coordinate volunteered consumer GPUs into a single training run, an idea that has attracted interest but also skepticism about whether it can match datacenter efficiency.

<details><summary>References</summary>
<ul>
<li><a href="https://www.crowdgpt.net/">CrowdGPT</a></li>
<li><a href="https://github.com/Vxtzq/CrowdGPT">GitHub - Vxtzq/ CrowdGPT : CrowdGPT is an opensource framework...</a></li>
<li><a href="https://www.nature.com/articles/d41586-026-03245-2">Decentralized AI needs more evidence on energy use | Nature</a></li>

</ul>
</details>

**Discussion**: HN commenters were largely skeptical, arguing that the 'more ecological' claim is misleading because home GPUs are not more efficient than datacenter hardware and that memory limits plus the absence of NVLink make crowdsourced training far less practical than centralized clusters. A few saw potential in splitting model memory across GPUs over TCP to train much larger models over long time horizons, but the overall tone was that the project is worth discussing rather than a proven breakthrough.

**Tags**: `#distributed-training`, `#decentralized-ai`, `#gpu-compute`, `#ai-infrastructure`, `#hackernews-discussion`

---

<a id="item-15"></a>
## [Eight Sleep offers free replacements after update bricked older devices](https://techcrunch.com/2026/11/30/eight-sleep-offers-free-replacements-after-update-disables-some-of-its-older-devices/) ⭐️ 6.0/10

Multiple Eight Sleep users reported this month that a software update left their devices completely non-functional, prompting the company to offer free replacements for the affected units. The incident turns a routine firmware push into a hardware recall of sorts for owners of older Eight Sleep products. Connected sleep products like Eight Sleep's temperature-controlled covers cost well over a thousand dollars, so an update that permanently disables a device erodes trust in the whole smart-home category. It also sharpens the debate over how long manufacturers must support internet-connected hardware and who bears the cost when software support ends badly. The reports concern older Eight Sleep devices, meaning owners of earlier hardware generations are the ones most exposed to the failure, and the remedy offered is replacement hardware rather than a software rollback or repair. The coverage does not specify how many units were affected or which models were hit.

rss · TechCrunch · Dec 1, 06:54

**Background**: Eight Sleep makes app-connected mattress covers and mattresses that actively heat and cool each side of a bed and track sleep metrics, which means the hardware depends on cloud services and firmware updates to function. In electronics, a "bricked" device is one that no longer works at all, typically because a failed firmware or software update left it unable to boot. Because such products have no meaningful offline mode, a bad update can turn a expensive appliance into dead weight overnight.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Brick_(electronics)">Brick (electronics) - Wikipedia</a></li>
<li><a href="https://www.eightsleep.com/">Eight Sleep Pod 6 | Intelligent Bed Cooling & Heating</a></li>

</ul>
</details>

**Tags**: `#IoT`, `#software updates`, `#consumer tech`, `#device lifecycle`, `#right-to-repair`

---

<a id="item-16"></a>
## [Allstate tech outage stretches into second week with cause still unexplained](https://techcrunch.com/2026/11/30/allstates-tech-outage-enters-second-week-as-some-systems-come-back-online/) ⭐️ 6.0/10

Allstate is entering the second week of a major technology outage, with some systems reportedly coming back online while others remain down. The insurer has still not publicly explained what caused the disruption, and employees have reportedly turned to Reddit for tech support and information. A multi-week outage at a Fortune 500 insurer shows how deeply dependent large enterprises are on centralized IT systems for claims, policy servicing, and customer support, and how much reputational damage can accumulate when recovery drags on without a public explanation. Customers filing claims and agents servicing policies are the most directly affected, and the case is likely to become a reference point for how (and how not) to communicate during an incident. The reporting is thin on technical specifics: there is no public root-cause information, no confirmed list of affected systems, and no stated recovery timeline, only that some systems are returning. The detail that employees are crowdsourcing support on Reddit suggests internal communication channels or IT support capacity have been strained during the incident.

rss · TechCrunch · Nov 30, 23:27

**Background**: Allstate is one of the largest publicly traded property and casualty insurers in the United States, handling auto, home, and life policies through agents, call centers, and digital channels. A technology outage at a company like this typically means claims intake, policy quoting, agent portals, or customer-facing apps stop working, forcing workarounds such as phone trees and manual processing. Enterprise incident response usually follows stages of containment, failover to backup systems, and root-cause analysis, and insurers often face regulatory obligations to report disruptions that affect customers. Reddit has become an informal back channel for employees at large companies during outages, since public forums are sometimes the only place where affected staff can compare notes.

**Tags**: `#outage`, `#enterprise IT`, `#infrastructure`, `#incident response`, `#Allstate`

---

<a id="item-17"></a>
## [UK Calls Cyberattack on Pensions Department 'AI-Enabled'](https://techcrunch.com/2026/11/30/uk-says-cyberattack-on-welfare-department-was-ai-enabled/) ⭐️ 6.0/10

British Prime Minister Andy Burnham told lawmakers that the hack targeting the U.K. welfare and pensions department was a "serious incident" and described it as AI-enabled. The statement confirms that artificial intelligence played a role in the attack on a core government department handling citizen benefits and pension data. This is one of the first times a national leader has publicly attributed a government breach to AI-enabled attack techniques, which could push other governments to reassess their defensive posture. Because the targeted department holds welfare and pension records, the incident raises serious concerns about the exposure of sensitive citizen data at national scale. The public reporting is brief: it does not specify which AI techniques were used, whether data was exfiltrated, how many people were affected, or what remediation steps are underway. Nor does it clarify whether AI was used for phishing, vulnerability discovery, automated exploitation, or evasion of defenses.

rss · TechCrunch · Nov 30, 17:28

**Background**: AI-enabled cyberattacks generally refer to the use of machine-learning models to make attacks faster, more scalable, and more convincing — for example by generating tailored phishing messages, automating reconnaissance, or probing for vulnerabilities at speed. Security researchers and major technology companies have warned throughout recent months that such attacks are becoming more widespread and sophisticated, and the G7 has begun running simulated exercises for AI-enabled attacks on the financial sector. Government departments such as welfare and pensions agencies are attractive targets because they aggregate large volumes of identity and benefits data.

<details><summary>References</summary>
<ul>
<li><a href="https://www.linkedin.com/posts/aas83_100-firms-warn-of-ai-attacks-in-aug-27-activity-7501356350963113984-eiEK">AI - Enabled Cyberattacks to Rise: Companies Warn of... | LinkedIn</a></li>
<li><a href="https://eval.digital/blog/artificial-intelligence/can-artificial-intelligence-be-used-in-cyberattacks/">Can Artificial Intelligence be Used in Cyberattacks ? - Eval</a></li>
<li><a href="https://tifon.dev/materia/329c8374-4c8a-4909-b368-2ef9fa653a68">G7 finance ministers agree to run simulated exercises for AI - enabled ...</a></li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#AI-enabled attacks`, `#UK government`, `#public sector`, `#data breach`

---

<a id="item-18"></a>
## [Apple Signs News Licensing Deals to Power a Smarter Siri](https://techcrunch.com/2026/11/30/apple-strikes-deals-with-news-publishers-to-make-siri-ai-more-useful/) ⭐️ 6.0/10

Apple is striking content-licensing partnerships with both major media brands and smaller local news outlets in order to give Siri's AI features access to news content. The move is presented as a way to improve the assistant's answers while sidestepping the copyright fights that have ensnared other AI developers. Licensing rather than scraping gives Apple a legally cleaner path to grounding its assistant in current, trustworthy information, and it could set a template for how AI assistants pay for journalism. Publishers gain a new revenue channel at a time when referral traffic from search and social platforms is shrinking. The report is thin on specifics — the names of participating publishers, deal terms, financial figures, and rollout timing for any Siri features built on this content are not yet public. It is also unclear which regions or languages will be covered first, or whether links and attribution to publisher articles will appear in Siri's responses.

rss · TechCrunch · Nov 30, 15:05

**Background**: Siri is Apple's voice assistant, and Apple has been rebuilding it around generative AI models as part of its Apple Intelligence push, where earlier promised upgrades slipped past their original schedules. Meanwhile, OpenAI, Microsoft, and other AI developers have been sued by news organizations — most prominently The New York Times — over training models on articles without permission. Licensing deals with publishers are one way AI companies try to obtain content legitimately, and Apple already has related experience through its Apple News service and its editorial partnerships.

**Tags**: `#Apple`, `#Siri`, `#AI`, `#news media`, `#content licensing`

---

<a id="item-19"></a>
## [Malaysia Asks US for Nvidia Chip Importer List to Curb Diversion](https://www.scmp.com/news/asia/southeast-asia/article/3376426/malaysia-asks-us-list-nvidia-chip-importers-enforce-export-controls) ⭐️ 6.0/10

Malaysia's trade minister said on Tuesday that the government has asked the United States for a list of companies importing advanced Nvidia chips, so Kuala Lumpur can help prevent those chips from being transshipped to other countries. The request follows Washington's imposition of export controls last month on advanced AI chips, including Nvidia's, which restrict shipments to Malaysia and several other countries. The request signals that Southeast Asia is being pulled directly into US-led AI chip enforcement, turning Malaysia — a major hub for server assembly and logistics — into a frontline checkpoint for hardware supply chains. How Malaysia handles the list will affect companies that assemble, warehouse or resell Nvidia systems there, and could set a template for other transit countries. The catalyst is an ongoing probe into several Malaysian entities linked to Singapore-based cloud computing provider Megaspeed, which is suspected of diverting restricted hardware; Malaysia says it needs the US list to know which shipments to monitor. The report gives no details on how the list would be used, what volume of chips is involved, or whether licensing or inspection procedures would change.

rss · SCMP · Dec 1, 09:13

**Background**: US export controls on advanced AI accelerators, in place since October 2022 and repeatedly tightened, set performance thresholds that determine which Nvidia GPUs may be sold to which destinations and under what license conditions, with China as the primary target. Because restricted chips can still reach prohibited end users via third countries, Washington has been pressing transit and assembly hubs to police transshipment — the practice of routing goods through an intermediate country. Megaspeed, a Singapore-based AI cloud and hosting provider incorporated in 2015 as 7Road International before renaming in 2023, has become a focal point of scrutiny as an Nvidia customer.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Megaspeed">Megaspeed - Wikipedia</a></li>
<li><a href="https://www.channelnewsasia.com/business/what-we-know-megaspeed-nvidia-jensen-huang-china-spy-6538426">What we know about Megaspeed, Singapore-based customer of ...</a></li>
<li><a href="https://neuralwired.com/2026/06/05/nvidia-chip-export-controls-china-2026/">Nvidia & US Chip Export Controls: Complete 2026 Guide</a></li>

</ul>
</details>

**Tags**: `#export-controls`, `#nvidia`, `#ai-hardware`, `#geopolitics`, `#supply-chain`

---

<a id="item-20"></a>
## [Chinese Brain Cap Speeds Learning by 10% Using Painless Electric Currents](https://www.scmp.com/news/china/science/article/3376022/chinese-brain-cap-boosts-learning-speed-10-painless-electric-currents) ⭐️ 6.0/10

A study conducted in Beijing used an electrode-studded cap to deliver non-invasive brain stimulation while volunteers performed a reward-and-penalty task inside an MRI scanner, pressing left or right within two seconds to win or lose 5 yuan. The stimulation reportedly accelerated learning by roughly 10% compared with a control condition. If the effect holds up, cheap and painless electrical brain stimulation could become a practical tool for cognitive enhancement and rehabilitation, and combining it with real-time fMRI readouts points toward closed-loop brain-computer interface training systems. It also adds to a growing body of evidence that non-invasive neuromodulation can measurably shift how quickly people learn from reward and punishment. The excerpt does not disclose which brain region was targeted, the current intensity and duration, the sample size, or whether the learning gains persisted after stimulation ended — all critical variables in transcranial direct current stimulation research. The reported 10% improvement comes from a single laboratory task, so it is unclear how well it generalizes to real-world skill learning.

rss · SCMP · Dec 1, 04:00

**Background**: Transcranial direct current stimulation (tDCS) delivers a weak, constant electrical current through scalp electrodes to make neurons in a targeted region temporarily more or less excitable; at typical intensities it is felt as a faint tingle rather than pain. Researchers have studied it for years as a way to boost learning and memory in healthy people and to aid recovery in stroke and psychiatric patients, though results have been inconsistent and effect sizes modest. The task described here is a reward-and-penalty (reinforcement) learning paradigm, in which participants learn by trial and error from monetary feedback — a standard way to probe how the brain's dopamine-linked circuits adapt behaviour.

<details><summary>References</summary>
<ul>
<li><a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC13015869/">Recent Advancements of Transcranial Direct Current ...</a></li>
<li><a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC3432476/">Learning, Memory, and Transcranial Direct Current Stimulation</a></li>
<li><a href="https://www.frontiersin.org/journals/behavioral-neuroscience/articles/10.3389/fnbeh.2023.1123733/full">Frontiers | Reward , motivation and brain imaging in human healthy...</a></li>

</ul>
</details>

**Tags**: `#neuroscience`, `#brain stimulation`, `#learning`, `#BCI`, `#cognitive enhancement`

---