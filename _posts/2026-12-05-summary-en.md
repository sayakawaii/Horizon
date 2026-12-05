---
layout: default
title: "Horizon Summary: 2026-12-05 (EN)"
date: 2026-12-05
lang: en
---

> From 178 items, 20 important content pieces were selected

---

<section class="cat cat-tech" markdown="1">

## 🔬 Tech & AI (20)

<a id="item-1"></a>
<details class="hz-item" data-score="9.0" markdown="1">
<summary><span class="hz-item-title">Rumors Swirl That ECC P-256 Is Broken, NSA Pushes Post-Quantum</span> <span class="hz-item-score">⭐️ 9.0/10</span></summary>

Cryptographer Bruce Schneier reported hearing from a reliable source that the ECC P-256 elliptic curve may be broken, and the NSA has issued guidance urging organizations to transition to post-quantum cryptography (CNSA 2.0). The NSA document, released December 1, 2026, calls for prioritizing PQC implementation and explicitly excludes P-256 and other curves not approved in CNSA 2.0. If P-256 is truly broken, it would undermine the security of a vast number of systems that rely on it for TLS, code signing, and other critical applications, potentially forcing a rapid global migration to post-quantum algorithms. The involvement of the NSA and the high-profile discussion signal that this could be a major cryptographic breakthrough with far-reaching implications for internet security. The NSA guidance explicitly excludes P-256, EdDSA, and other algorithms not approved in CNSA 2.0, but it does not single out RSA, leading some to speculate that the weakness is specific to elliptic curves. Community members hypothesize a potential n^(1/3) algorithm for the discrete logarithm problem on elliptic curves, which would reduce P-256's security from 128 bits to around 85 bits—still beyond the reach of ordinary attackers but within nation-state capabilities.

🔗 [Source](https://www.schneier.com/blog/archives/2026/12/nsa-urging-transition-to-post-quantum-cryptography.html)

hackernews · arto · Dec 4, 21:25 · [Discussion](https://news.ycombinator.com/item?id=50767100)

**Background**: Elliptic-curve cryptography (ECC) is a public-key approach based on the algebraic structure of elliptic curves over finite fields, offering strong security with smaller keys than RSA. P-256 (also known as secp256r1) is a widely used NIST-standard curve providing roughly 128 bits of security, commonly employed in TLS, digital signatures, and mobile devices. Post-quantum cryptography (PQC) refers to algorithms designed to resist attacks from both classical and quantum computers, and the NSA's CNSA 2.0 suite specifies approved algorithms for national security systems. The transition to PQC is a multi-year effort, and the NSA's latest guidance aims to accelerate adoption in response to emerging threats.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Elliptic-curve_cryptography">Elliptic-curve cryptography - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Curve25519">Curve25519 - Wikipedia</a></li>
<li><a href="https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF">Immediate Actions to Push Toward Post-Quantum</a></li>

</ul>
</details>

**Discussion**: Commenters expressed concern about the vague rumors and called for more transparency, with some noting that the NSA's guidance may simply reiterate existing CNSA 1.0 requirements rather than indicate a new break. Others speculated about a potential n^(1/3) algorithm for elliptic-curve discrete logs, which would weaken P-256 and Curve25519 to around 85 bits of security, and debated whether this is a nation-state-level capability.

**Tags**: `#cryptography`, `#elliptic-curves`, `#post-quantum`, `#security`, `#NSA`

</details>


<a id="item-2"></a>
<details class="hz-item" data-score="8.0" markdown="1">
<summary><span class="hz-item-title">AI May Have Rediscovered NSA-Known Elliptic Curve Attack</span> <span class="hz-item-score">⭐️ 8.0/10</span></summary>

A blog post analyzes whether an AI system independently rediscovered a cryptographic attack on elliptic curves that the NSA may have known about since 2015, when it recommended transitioning to quantum-resistant algorithms. The post cites expert commentary, including from Alfred Menezes, and has sparked debate about curve security and the NSA's capabilities. If AI can independently rediscover advanced cryptanalytic techniques, it could significantly accelerate vulnerability research and change how we assess the security of widely used elliptic curves like P-256 and Ed25519. This has major implications for TLS, code signing, passkeys, and hardware security modules that rely on these curves. The core claim remains speculative and is based on an AI-generated analysis; experts like Menezes suggest the NSA might have an algorithm that breaks elliptic curves with effort proportional to (2^N)^(1/3), which would leave 256-bit curves vulnerable to rich nations but keep 384-bit curves safe. The NSA's 2015 advisory singled out elliptic curves for higher security requirements (192 bits) compared to RSA and DH (128 bits), which some interpret as a hint of advanced knowledge.

🔗 [Source](https://an.dywa.ng/ecc.html)

hackernews · cbeuw · Dec 4, 16:00 · [Discussion](https://news.ycombinator.com/item?id=50762585)

**Background**: Elliptic curve cryptography (ECC) is a public-key encryption technique based on the algebraic structure of elliptic curves over finite fields, widely used for key exchange and digital signatures because it offers strong security with smaller keys than RSA. In 2013, revelations about the NSA's Dual_EC_DRBG backdoor raised suspicions about the agency's influence on cryptographic standards. The NSA's 2015 announcement to transition to quantum-resistant algorithms further fueled speculation about its cryptanalytic capabilities.

<details><summary>References</summary>
<ul>
<li><a href="https://an.dywa.ng/ecc.html">Did AI rediscover a cryptographic attack NSA had known since 2015?</a></li>
<li><a href="https://en.wikipedia.org/wiki/Elliptic-curve_cryptography">Elliptic-curve cryptography - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Dual_EC_DRBG">Dual_EC_DRBG - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters are largely skeptical of the claim, with some arguing that the NSA's higher security requirements for elliptic curves are a natural precaution rather than evidence of a secret attack. Others cite expert opinions like Menezes' (2^N)^(1/3) hypothesis as plausible, while some question the broader assertion that LLMs can produce all known mathematical results.

**Tags**: `#cryptography`, `#AI`, `#elliptic-curves`, `#NSA`, `#security`

</details>


<a id="item-3"></a>
<details class="hz-item" data-score="8.0" markdown="1">
<summary><span class="hz-item-title">Anthropic proposes capability metrics to pace frontier AI development</span> <span class="hz-item-score">⭐️ 8.0/10</span></summary>

Anthropic published a research post proposing methods for measuring model capabilities in order to pace the frontier of AI development, responding to OpenAI's earlier proposal to use pretraining loss (perplexity) as a measure of general intelligence and a limiter on model capabilities. The post shares internal data and signals willingness to use perplexity as a shared standard or 'speed limit' among leading labs. This is a significant contribution to AI safety and governance, as it could lead to a shared industry standard for measuring and limiting model capabilities, affecting how labs like OpenAI, Microsoft AI, and others compete and are regulated. The engagement and cross-lab context indicate high relevance for the future of frontier AI development. The proposal uses pretraining loss (perplexity) as a metric, but community members note that data contamination and AI-generated training data could artificially lower perplexity, and there is debate over whether algorithmic progress or increased reinforcement learning drives capability gains. The post is a full response to OpenAI's earlier proposal, and now two leading labs plus Microsoft AI have published perplexity figures.

🔗 [Source](https://www.anthropic.com/research/measuring-capabilities-pacing-frontier)

hackernews · georgehill · Dec 4, 19:32 · [Discussion](https://news.ycombinator.com/item?id=50765700)

**Background**: Pretraining loss, or perplexity, measures how well a language model predicts text and is often used as a proxy for model capability. Data contamination occurs when evaluation data leaks into training data, inflating scores, while algorithmic progress refers to efficiency improvements in architectures and training methods that boost capabilities beyond raw compute scaling. Anthropic's post is part of an ongoing debate among AI labs about how to measure and govern frontier model capabilities.

<details><summary>References</summary>
<ul>
<li><a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC12519028/">Data Contamination in AI Evaluation - PMC</a></li>
<li><a href="https://arxiv.org/abs/2502.14425">[2502.14425] A Survey on Data Contamination for Large ... Data contamination risk for AI - IBM A Survey on Data Contamination for Large Language Models AI-Generated Data Contamination - emergentmind.com An Open-Source Data Contamination Report for Large Language ... Data contamination - AI Wiki</a></li>
<li><a href="https://arxiv.org/html/2511.21622">On the Origin of Algorithmic Progress in AI - arXiv.org</a></li>

</ul>
</details>

**Discussion**: Commenters highlighted that the post responds to OpenAI's perplexity proposal and noted that two leading labs plus Microsoft AI have signaled willingness to use it as a shared standard, putting pressure on Google, Meta, and others. Some welcomed the data sharing and called for regulation to make it mandatory, while others questioned whether algorithmic progress or RL drives capability gains, and raised concerns about AI-generated data contaminating perplexity measurements.

**Tags**: `#AI safety`, `#model evaluation`, `#AI governance`, `#algorithmic progress`, `#frontier AI`

</details>


<a id="item-4"></a>
<details class="hz-item" data-score="8.0" markdown="1">
<summary><span class="hz-item-title">Essay Warns of 'Intellectual Debt' from Generative AI Reliance</span> <span class="hz-item-score">⭐️ 8.0/10</span></summary>

A Noema Magazine essay introduces the concept of 'intellectual debt' incurred by relying on generative AI, drawing parallels to technical debt and discussing implications for expertise, maintenance, and human-AI collaboration. This matters because as AI systems become more capable, users may lose the ability to understand or maintain the outputs they produce, leading to a degradation of expertise and a reliance on opaque systems that could have long-term consequences for innovation and accountability. The essay draws on the software engineering concept of technical debt, where quick fixes create future maintenance burdens, and extends it to 'intellectual debt'—the inability to explain or understand a system—which compounds as AI generates more code and content that humans must maintain.

🔗 [Source](https://www.noemamag.com/intellectual-debt-after-generative-ai/)

hackernews · theanonymousone · Dec 4, 07:24 · [Discussion](https://news.ycombinator.com/item?id=50757517)

**Background**: Technical debt, a term coined by Ward Cunningham, refers to the future cost of rework caused by choosing an easy solution now instead of a better approach. Intellectual debt, as defined by Neil Lawrence, is the inability to explain your software system, which becomes critical as machine learning systems grow more complex. Generative AI, powered by large language models, can produce code and text with little human effort, raising concerns about the loss of deep understanding.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Technical_debt">Technical debt - Wikipedia</a></li>
<li><a href="https://www.ibm.com/think/topics/technical-debt">What is technical debt? - IBM</a></li>

</ul>
</details>

**Discussion**: Commenters largely praised the essay as insightful, with some drawing parallels to physical strength becoming less valuable over time. A notable counterpoint argued that AI agents, not humans, might repay the technical debt, while others shared personal experiences of their expertise and taste degrading through reliance on LLMs.

**Tags**: `#generative-ai`, `#intellectual-debt`, `#philosophy`, `#expertise`, `#ai-ethics`

</details>


<a id="item-5"></a>
<details class="hz-item" data-score="8.0" markdown="1">
<summary><span class="hz-item-title">Cloudflare CEO Urges Urgent Post-Quantum Migration After Industry Joint Statement</span> <span class="hz-item-score">⭐️ 8.0/10</span></summary>

A joint statement from Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI, and Oracle calls for an urgent transition to post-quantum cryptography. Cloudflare CEO Matthew Prince amplified it, saying the companies were 'briefed on something' that is 'a big deal' but cannot yet be disclosed, and that moving encrypted systems to post-quantum (or 'post-AI') standards is urgent. The coordinated statement from eight major tech companies signals that post-quantum migration is shifting from a long-term research topic to a time-sensitive industry priority. Prince's cryptic warning suggests an undisclosed development—possibly an AI-accelerated cryptanalytic advance—has raised the perceived urgency, which could force organizations worldwide to accelerate upgrades of TLS, VPNs, and other encrypted systems. Prince framed the shift as 'post-quantum (maybe more appropriately called post-AI) standards,' hinting that AI capabilities rather than quantum computers may be the near-term driver. No technical details, timelines, or the nature of the briefing were disclosed, leaving the specific threat model unclear.

🔗 [Source](https://simonwillison.net/2026/Dec/3/matthew-prince/)

rss · Simon Willison · Dec 3, 05:06

**Background**: Post-quantum cryptography refers to algorithms designed to resist attacks from both quantum computers and classical computers; NIST has been standardizing such algorithms and published guidance on transitioning away from quantum-vulnerable schemes. A key concern is 'harvest now, decrypt later' (HNDL), in which adversaries collect encrypted data today in hopes of decrypting it once quantum or other advanced computing becomes available. Cloudflare already deploys post-quantum encryption by default for TLS 1.3 traffic and has said it aims to be fully post-quantum in 2027.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Harvest_now,_decrypt_later">Harvest now, decrypt later - Wikipedia</a></li>
<li><a href="https://www.cloudflare.com/pqc/">Post-quantum cryptography solutions | PQC compliance | Cloudflare</a></li>
<li><a href="https://developers.cloudflare.com/ssl/post-quantum-cryptography/">Post-quantum cryptography (PQC) · Cloudflare SSL/TLS docs</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#encryption`, `#industry announcement`, `#security`, `#Cloudflare`

</details>


<a id="item-6"></a>
<details class="hz-item" data-score="8.0" markdown="1">
<summary><span class="hz-item-title">Qwen 4 Launches with On-Device Intelligence Focus</span> <span class="hz-item-score">⭐️ 8.0/10</span></summary>

Hugging Face announced Qwen 4, the next generation of Alibaba Cloud's Qwen large language model family, featuring cutting-edge intelligence optimized for on-device deployment. The release includes models such as Qwen4-35B-A3B, an open vision-language model for coding and long-horizon agentic tasks with adjustable reasoning and a native 1M-token context. As a major new version of the widely-used Qwen family, Qwen 4's on-device capabilities could significantly impact edge AI deployment by enabling powerful AI on local devices without cloud dependency. This matters for AI/ML practitioners and developers building privacy-sensitive, low-latency applications. The Qwen4-35B-A3B model is an open vision-language model with adjustable reasoning, tool use, and a native 1M-token context window, designed for coding and long-horizon agentic tasks. The blog format may lack deep technical detail, so practitioners should consult model cards and benchmarks for specifics.

🔗 [Source](https://huggingface.co/blog/qwen4)

rss · Hugging Face Blog · Dec 4, 00:00

**Background**: Qwen is a family of large language models built by Alibaba Cloud, widely used in the open-source AI community. On-device AI refers to running models locally on devices like phones or laptops, which reduces latency, improves privacy, and cuts connectivity costs compared to cloud-based inference. Edge computing for LLMs faces challenges such as limited computational power, energy efficiency, and network reliability on resource-constrained devices.

<details><summary>References</summary>
<ul>
<li><a href="https://picovoice.ai/">On - device AI for real-time Voice, Language, and Vision Understanding</a></li>
<li><a href="https://anythingllm.com/">AnythingLLM — On - device AI for productivity | Local & Private</a></li>

</ul>
</details>

**Tags**: `#Qwen`, `#on-device AI`, `#large language models`, `#model release`, `#edge computing`

</details>


<a id="item-7"></a>
<details class="hz-item" data-score="8.0" markdown="1">
<summary><span class="hz-item-title">Ai2 Releases Molmo 3: Open Vision-Language Model with 3D Grounding</span> <span class="hz-item-score">⭐️ 8.0/10</span></summary>

Ai2 has released Molmo 3, an open vision-language model family that combines 3D perception, visual grounding, and spatial and embodied reasoning with general image and video understanding. The release includes 4B and 8B parameter weights, training data, and code, all fully open. This is significant because it brings native 3D understanding to openly available models, enabling researchers and developers to build applications that require spatial reasoning, such as robotics and embodied AI, without relying on proprietary systems. The full openness of weights, data, and code lowers barriers for academic and startup innovation in multimodal AI. Molmo 3 comes in 4B and 8B parameter sizes and is built on Molmo 2, with training data and code released alongside the weights. It supports 3D grounding, allowing the model to predict 3D bounding boxes and reason about spatial relationships from RGB images.

🔗 [Source](https://huggingface.co/blog/allenai/molmo3)

rss · Hugging Face Blog · Dec 3, 15:55

**Background**: Vision-language models (VLMs) typically process 2D images and text, but lack intrinsic 3D perception, which limits their ability to understand depth and spatial relationships in real-world scenes. Visual grounding refers to the task of localizing objects in an image based on text descriptions. Molmo 3 addresses these limitations by integrating 3D perception and grounding directly into an open VLM, advancing capabilities for embodied AI and robotics.

<details><summary>References</summary>
<ul>
<li><a href="https://allenai.org/blog/molmo3">Molmo 3: Bringing 3D understanding and grounding to an open ...</a></li>
<li><a href="https://arxiv.org/abs/2512.16561">[2512.16561] N3D-VLM: Native 3D Grounding Enables Accurate ... N3D-VLM: Native 3D Grounding Enables Accurate Spatial ... N3D-VLM: Project Page Molmo 3: Bringing 3D understanding and grounding to an open ... GitHub - W-Ted/N3D-VLM: Official code for paper: N3D-VLM ... Molmo 3: Bringing 3D understanding and grounding to an open ... N3D-VLM: Native 3D Grounding Enables Accurate Spatial ...</a></li>

</ul>
</details>

**Tags**: `#vision-language model`, `#3D understanding`, `#open-source AI`, `#multimodal learning`, `#grounding`

</details>


<a id="item-8"></a>
<details class="hz-item" data-score="7.0" markdown="1">
<summary><span class="hz-item-title">Claude still vulnerable to old jailbreak exploits, IEEE Spectrum reports</span> <span class="hz-item-score">⭐️ 7.0/10</span></summary>

An IEEE Spectrum article reports that Anthropic's Claude model remains susceptible to previously known jailbreak techniques, reigniting debate about the effectiveness of refusal training. The story, tied to Anthropic's IPO context, highlights that old exploits still work despite ongoing safety efforts. This matters because it suggests that current alignment methods like refusal training may not reliably prevent harmful outputs, affecting how companies deploy LLMs and how users trust AI safety claims. It also fuels the debate on whether jailbreaks are fundamentally unpreventable, with implications for regulation and security-by-design approaches. The article notes that despite Anthropic's emphasis on safety, Claude can still be manipulated with older jailbreak prompts, and community members point out that open-weight uncensored models already provide similar harmful information, making prevention difficult. The discussion also touches on the trade-off between over-refusal and under-refusal in safety tuning.

🔗 [Source](https://spectrum.ieee.org/anthropic-ipo-security)

hackernews · speckx · Dec 4, 18:03 · [Discussion](https://news.ycombinator.com/item?id=50764475)

**Background**: Jailbreaking refers to crafting prompts that bypass an LLM's safety filters to produce restricted content, such as instructions for illegal activities. Refusal training is a common alignment technique where models are fine-tuned to decline harmful requests, but it can be brittle and may cause false refusals for benign queries. AI alignment aims to ensure models act in accordance with human values, but achieving robust security remains an open challenge.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/Quincunx33/Ai-jailbreak">GitHub - Quincunx33/Ai-jailbreak: A collection of jailbreak ...</a></li>
<li><a href="https://jailbreakdb.com/">JailbreakDB — LLM Jailbreak Technique Reference</a></li>
<li><a href="https://www.nightfall.ai/ai-security-101/ai-alignment">AI Alignment : The Essential Guide | Nightfall AI Security 101</a></li>

</ul>
</details>

**Discussion**: Commenters largely agree that jailbreaks are not fully preventable, with some arguing that refusal training is fundamentally flawed and that security should be built around the model (e.g., tiered filtering, approvals). Others note that Claude sometimes over-refuses benign requests, highlighting the difficulty of balancing safety and usefulness.

**Tags**: `#LLM security`, `#jailbreak`, `#AI alignment`, `#Anthropic`, `#content moderation`

</details>


<a id="item-9"></a>
<details class="hz-item" data-score="7.0" markdown="1">
<summary><span class="hz-item-title">Thunderbird becomes Thunderbird Technologies Corporation</span> <span class="hz-item-score">⭐️ 7.0/10</span></summary>

MZLA Technologies Corporation has been renamed Thunderbird Technologies Corporation, as announced on the Thunderbird blog. This corporate restructuring marks a new chapter for the open-source email client, though specific operational changes were not detailed in the provided content. The rebranding signals a strategic shift for Thunderbird, which has long been a popular open-source alternative to proprietary email clients. It could affect the project's relationship with Mozilla and influence its product direction, potentially impacting millions of users who rely on Thunderbird for daily email. The announcement does not specify whether Thunderbird remains under the Mozilla Foundation or becomes a fully independent entity, a question raised by community members. Additionally, the Android version of Thunderbird is described as a soft fork of K-9 Mail, not a completely new product.

🔗 [Source](https://blog.thunderbird.net/2026/12/our-next-chapter-thunderbird-technologies-corporation/)

hackernews · abraham · Dec 4, 18:12 · [Discussion](https://news.ycombinator.com/item?id=50764602)

**Background**: Thunderbird is a free, open-source email client that was originally developed by Mozilla. In 2017, the Mozilla Foundation agreed to serve as its legal and fiscal home, and later MZLA Technologies Corporation was created to support its development. The project has since expanded to Android via a fork of K-9 Mail, and the recent corporate name change reflects its evolving organizational structure.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.thunderbird.net/2026/12/our-next-chapter-thunderbird-technologies-corporation/">Our next chapter: Thunderbird Technologies Corporation</a></li>
<li><a href="https://blog.thunderbird.net/2017/05/thunderbirds-future-home/">Thunderbird ’s Future Home - The Thunderbird Blog</a></li>
<li><a href="https://wiki.mozilla.org/Thunderbird:Future_of_Thunderbird">Thunderbird :Future of Thunderbird - MozillaWiki</a></li>

</ul>
</details>

**Discussion**: Community comments reveal concerns about potential bloatware and unwanted email service sign-ups, with some users questioning whether Thunderbird will remain simple and fast. Others ask about its relationship with Mozilla and note that the Android version is a fork of K-9 Mail, while some express well-wishes for the project's focus on privacy and openness.

**Tags**: `#thunderbird`, `#open-source`, `#email`, `#mozilla`, `#software-governance`

</details>


<a id="item-10"></a>
<details class="hz-item" data-score="7.0" markdown="1">
<summary><span class="hz-item-title">Open Source Volumetric Capture Project Gains Attention on Hacker News</span> <span class="hz-item-score">⭐️ 7.0/10</span></summary>

An open-source volumetric capture project, hosted at ritmps.github.io/chumps/, was shared on Hacker News and received 122 points, sparking discussion about featuring more academic work on the platform. This project demonstrates the growing accessibility of volumetric capture technology, which is typically expensive and complex, and highlights the role of open-source and academic contributions in advancing computer vision and 3D content creation. Volumetric capture records dynamic 3D scenes and performances, producing data like point clouds that can be viewed in real-time engines and VR headsets; the project's open-source nature allows developers to experiment with free-viewpoint video and holographic content.

🔗 [Source](https://ritmps.github.io/chumps/)

hackernews · bongoherbert · Dec 4, 18:01 · [Discussion](https://news.ycombinator.com/item?id=50764457)

**Background**: Volumetric capture is a computer vision technique that records three-dimensional spaces or performances, enabling viewers to explore the content from any angle using 2D projections, 3D displays, or VR headsets. It relies on motion capture, photogrammetry, and computer graphics, and is used in entertainment, gaming, and virtual production. Open-source projects like this lower the barrier to entry for researchers and developers.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Volumetric_capture">Volumetric capture - Wikipedia</a></li>
<li><a href="https://grokipedia.com/page/Volumetric_capture">Volumetric capture — Grokipedia</a></li>

</ul>
</details>

**Discussion**: The single comment on Hacker News asks whether HN has an academic category and suggests highlighting more academic work, indicating a desire for greater visibility of research-oriented projects on the platform.

**Tags**: `#volumetric capture`, `#open source`, `#computer vision`, `#academic research`, `#Hacker News`

</details>


<a id="item-11"></a>
<details class="hz-item" data-score="7.0" markdown="1">
<summary><span class="hz-item-title">Article maps the spectrum between traditional coding and vibe coding</span> <span class="hz-item-score">⭐️ 7.0/10</span></summary>

A blog post by Dmitry Frank titled 'The spectrum between coding and vibe coding' examines the range of AI-assisted development practices, from full manual coding to delegating code generation to LLM agents without close review. The article sparked a substantive Hacker News discussion with 145 points and 94 comments from practitioners sharing their workflows. As AI coding agents become mainstream, developers and organizations must decide how much to rely on generated code versus human review, balancing speed against maintainability and accountability. The discussion highlights that this is not a binary choice but a spectrum, with practical tradeoffs that affect code quality, security, and team dynamics. Commenters describe intermediate practices such as 'vibe search' (using agentic search without direct code generation), 'vibejunior' (making design decisions but not reading most code), and 'agenting coding' (constraining the inference engine with detailed technical specifications). Several note that comprehensive automated tests run on every commit help mitigate risks when code is not closely reviewed.

🔗 [Source](https://dmitryfrank.com/articles/ai_for_coding_in_2026)

hackernews · dimonomid · Dec 4, 16:33 · [Discussion](https://news.ycombinator.com/item?id=50763084)

**Background**: Vibe coding is a term coined by Andrej Karpathy in February 2025 to describe software development where a developer describes a task in natural language to a large language model (LLM), which generates code automatically, often without thorough review. It has since become a widely discussed trend, with advocates praising rapid prototyping and critics warning about security and maintainability risks. AI coding agents like Cursor and OpenHands are tools that can autonomously write, test, and modify code based on high-level instructions.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Vibe_coding">Vibe coding</a></li>
<li><a href="https://cursor.com/">AI Coding Agent for Building Ambitious Software | Cursor</a></li>
<li><a href="https://github.com/OpenHands/OpenHands">OpenHands/OpenHands: OpenHands: AI-Driven Development ...</a></li>

</ul>
</details>

**Discussion**: Commenters generally agree that AI-assisted coding exists on a spectrum and share diverse personal practices, from close review to minimal oversight. A recurring concern is organizational pressure to deliver quickly, which incentivizes 'vibefull' coding even when developers want to understand the code. Many emphasize that comprehensive tests and clear specifications are key to managing the tradeoffs.

**Tags**: `#ai-coding`, `#vibe-coding`, `#software-engineering`, `#llm-agents`, `#developer-workflow`

</details>


<a id="item-12"></a>
<details class="hz-item" data-score="7.0" markdown="1">
<summary><span class="hz-item-title">Blog Explores Building an OS Without Threads Using the Actor Model</span> <span class="hz-item-score">⭐️ 7.0/10</span></summary>

A blog post by TimDbg examines the design of an operating system that replaces traditional threads with the Actor Model, where concurrent tasks are represented as isolated actors that communicate via messages. The post sparked a substantive Hacker News discussion with 141 comments on concurrency tradeoffs and historical context. This matters because threads are a fundamental but error-prone abstraction in modern operating systems, and exploring actor-based OS design could lead to safer, more scalable concurrency models. The discussion also highlights how ideas from the 1970s are being revisited for contemporary systems research. The post argues that actor systems can avoid classical blocking issues, but commenters note that simple actor systems only support one-way messages and often reintroduce remote procedure calls, which can block. Linear-type message passing is suggested as a way to transfer ownership without copying memory, preserving isolation and hot-swappability.

🔗 [Source](https://www.timdbg.com/posts/dbgos-actor-model/)

hackernews · ingve · Dec 4, 09:34 · [Discussion](https://news.ycombinator.com/item?id=50758542)

**Background**: The Actor Model, first published by Carl Hewitt and colleagues in 1973, is a mathematical model of concurrent computation in which actors are the universal primitives of computation. Each actor has its own state and behavior, communicates only through asynchronous messages, and can create new actors. The model is often associated with Erlang, though Erlang's designers arrived at similar ideas independently rather than directly implementing Hewitt's paper.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Actor_model">Actor model - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/History_of_the_Actor_model">History of the Actor model - Wikipedia</a></li>
<li><a href="https://www.timdbg.com/posts/dbgos-actor-model/">An OS with no threads - The Actor Model // TimDbg</a></li>

</ul>
</details>

**Discussion**: Commenters offered historical context, noting that 1970s COBOL programs using queues already implemented early actor-like patterns with DAG data flow and back-pressure scaling. Others expressed skepticism about non-blocking claims, arguing that actor systems trade blocking for other complexities like RPC. A commenter recommended foundational talks by Tony Hoare, Joe Armstrong, and Carl Hewitt, and another suggested linear-type message passing to avoid memory copying.

**Tags**: `#actor-model`, `#operating-systems`, `#concurrency`, `#systems-design`, `#hacker-news`

</details>


<a id="item-13"></a>
<details class="hz-item" data-score="7.0" markdown="1">
<summary><span class="hz-item-title">Got PQC? Site Checks Post-Quantum Crypto Support, Sparks IoT Migration Debate</span> <span class="hz-item-score">⭐️ 7.0/10</span></summary>

A new website, gotpqc.com, checks whether a given site supports post-quantum cryptography (PQC), and it reached the front page of Hacker News with 302 points and 157 comments. Commenters used the thread to debate how urgent PQC migration really is and how hard it will be for constrained devices. The discussion highlights a widening gap between easy web-server upgrades and the long tail of IoT and embedded hardware, where PQC algorithms may not fit in memory or CPU budgets. It also shows growing confusion about whether current pressure to adopt PQC is driven by real quantum progress or by narrower concerns such as elliptic-curve cryptography (ECC). Commenters noted that Let’s Encrypt is expected to be a major driver for web adoption, while IoT devices with tiny CPUs and hardware accelerators optimized for ECC may become obsolete. Others pointed to existing checks: Qualys SSL Labs reports PQC support, and Firefox’s Developer Tools Security tab shows whether a connection uses it.

🔗 [Source](https://www.gotpqc.com/)

hackernews · owenthejumper · Dec 4, 11:50 · [Discussion](https://news.ycombinator.com/item?id=50759568)

**Background**: Post-quantum cryptography refers to public-key algorithms designed to resist attacks from future quantum computers running Shor’s algorithm, which could break today’s widely used RSA and ECC schemes. NIST finalized its first three PQC standards in 2024, and migration is framed by Mosca’s theorem, which weighs how long data must stay secure against how long migration will take. TLS 1.3 already supports hybrid post-quantum key exchange, but embedded and IoT systems face tight limits on compute, memory, and energy.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Post-quantum_cryptography">Post-quantum cryptography</a></li>
<li><a href="https://www.nxp.com/docs/en/white-paper/POSTQUANCOMPWPA4.pdf">Post-Quantum Cryptography: Migration Challenges for Embedded ...</a></li>
<li><a href="https://csrc.nist.gov/projects/post-quantum-cryptography">Post-Quantum Cryptography | CSRC</a></li>

</ul>
</details>

**Discussion**: Commenters were split: some stressed that web operators have it easy while IoT devices with soon-to-be-worthless ECC accelerators pose a real rollout nightmare, suggesting more frequent ECC key rotation as a stopgap. Others worried the current framing muddies the purpose of PQC, arguing the real issue may be specific to ECC rather than an imminent quantum breakthrough.

**Tags**: `#post-quantum cryptography`, `#security`, `#TLS`, `#IoT`, `#web security`

</details>


<a id="item-14"></a>
<details class="hz-item" data-score="7.0" markdown="1">
<summary><span class="hz-item-title">LLM writes 3D first-person game in 6502 assembly for Commodore 64</span> <span class="hz-item-score">⭐️ 7.0/10</span></summary>

An LLM (Claude) generated a complete 3D first-person game called LEST for the Commodore 64, written entirely in 6502 assembly, and the source code was published on GitHub. The game runs at full 160×200 resolution and is playable in a browser or on real hardware. This demonstrates that LLMs can produce functional, low-level assembly code for highly constrained retro hardware, potentially accelerating development for legacy platforms and offering a new way to explore programming challenges. It also sparks discussion about the provenance of training data and the role of AI in creative coding. The game uses character-mode rendering, ray casting hinted from the previous frame, hardware sprites, and aggressive precalculation to achieve smooth performance, overcoming the sub-10 fps of earlier C64 3D efforts. It is MIT licensed and available for browser play.

🔗 [Source](https://github.com/needlestack/lest-c64)

hackernews · cyril-crutches · Dec 4, 19:33 · [Discussion](https://news.ycombinator.com/item?id=50765708)

**Background**: The Commodore 64, released in 1982, is an 8-bit home computer with a 1 MHz 6510 CPU (a 6502 variant) and limited graphics and sound capabilities. Writing 3D games for it requires deep knowledge of assembly language and clever tricks to work within tight memory and processing constraints. LLMs are increasingly used to generate code, but producing efficient assembly for such old hardware is a notable challenge.

<details><summary>References</summary>
<ul>
<li><a href="https://explainx.ai/blog/lest-c64-llm-assembly-3d-game-december-2026">lest-c64: Claude Code Built a C64 3D Game | explainx.ai Blog</a></li>
<li><a href="https://zeli.app/story/50765708">An LLM wrote a full first-person 3D game · Hacker News | Zeli</a></li>
<li><a href="https://github.com/petriw/Commodore64Programming">GitHub - petriw/Commodore64Programming: The source from my ... 6502 Assembly Guide | Neumont Game Dev Programming the 6502 : Free Download, Borrow, and Streaming ... C64 OS PROGRAMMER'S GUIDE Online 6502 Assembler & C64 Debugger | 64Ready</a></li>

</ul>
</details>

**Discussion**: Commenters expressed amusement and interest, with some noting the game's similarity to the classic 'Wayout' and others mentioning related AI-assisted C64 ports like SquareDoom. A few questioned the control scheme (ESDF) and shared their enjoyment of the game.

**Tags**: `#LLM`, `#retro-computing`, `#assembly`, `#C64`, `#game-development`

</details>


<a id="item-15"></a>
<details class="hz-item" data-score="7.0" markdown="1">
<summary><span class="hz-item-title">Tarides Introduces Wax: A More Readable Syntax for WebAssembly</span> <span class="hz-item-score">⭐️ 7.0/10</span></summary>

Tarides engineer Jérôme Vouillon presented Wax, a user-friendly alternative syntax for the WebAssembly text format (WAT), on November 26, 2026. Using Wax, nearly 27,000 lines of hand-written WebAssembly for the wasm_of_ocaml runtime were reduced to about 21,000 lines. Wax challenges the assumption that WebAssembly's S-expression syntax is the best choice for human interaction, potentially improving readability and maintainability for compiler developers and tools that generate or inspect WASM. The proposal has sparked substantive debate in the WebAssembly and compiler communities about IR design and tooling ergonomics. Wax is designed to be closer to high-level languages, and its most interesting engineering aspect is the ability to go backwards from WAT to a high-level language. However, it is not intended to replace WAT as the standard text format, and its parser is more complex than the simple S-expression parser.

🔗 [Source](https://tarides.com/blog/2026-11-26-wax/)

hackernews · theanonymousone · Dec 4, 15:12 · [Discussion](https://news.ycombinator.com/item?id=50761885)

**Background**: WebAssembly (WASM) is a binary instruction format for a stack-based virtual machine, widely used as a compilation target for languages like C, C++, Rust, and OCaml. It has a human-readable text format called WAT (WebAssembly Text Format), which uses S-expressions similar to Lisp. WAT is primarily intended as an intermediate representation (IR) for compilers and for debugging, not typically for hand-authoring. Tarides is a company known for its work on the OCaml language and its wasm_of_ocaml compiler.

<details><summary>References</summary>
<ul>
<li><a href="https://webassemblyman.com/wat_webassembly_text_format.html">WAT - WebAssembly Text Format .</a></li>
<li><a href="https://developer.mozilla.org/en-US/docs/WebAssembly/Guides/Understanding_the_text_format">Understanding WebAssembly text format - WebAssembly | MDN</a></li>
<li><a href="https://dzen.ru/a/axMjUXxTfV9KNE1u">Wax уместил среду выполнения wasm_of_ocaml примерно... | Дзен</a></li>

</ul>
</details>

**Discussion**: Commenters debated the merits of S-expressions versus more conventional syntax. Some, like davexunit, argued that S-expressions are user-friendly and enable powerful metaprogramming in tools like Hoot, while others (julesrms) welcomed Wax as a relief from parentheses. pcwalton noted similarities to GCC's GIMPLE, and gavinray questioned whether WAT is meant for human authorship at all, seeing Wax's reverse-translation capability as its most genuine use case.

**Tags**: `#WebAssembly`, `#compilers`, `#programming languages`, `#IR design`, `#developer tools`

</details>


<a id="item-16"></a>
<details class="hz-item" data-score="7.0" markdown="1">
<summary><span class="hz-item-title">Darling project advances Steam and WebKit support, eyes Mac OS 9</span> <span class="hz-item-score">⭐️ 7.0/10</span></summary>

The Darling project published a blog post detailing progress on running Steam and WebKit on Linux through its macOS compatibility layer, and outlining a long-term ambition to support Mac OS 9 applications. The post also reflects the project's new AI-assisted development policy after its previous maintainer stepped down over disagreements about AI use. Darling is one of the few open-source efforts trying to run macOS binaries natively on Linux without a virtual machine, so progress on major components like WebKit and Steam could broaden the practical software available to Linux users. The Mac OS 9 goal, if pursued, would extend the project beyond Mac OS X-era software into a much older and less documented platform. Darling implements a Darwin environment including Mach, dyld and launchd, and uses DPREFIX virtual chroot-like environments similar to Wine's WINEPREFIX, with overlayfs-based prefixes that cannot be placed on NFS or eCryptfs filesystems. The project notes that most GUI applications still do not run, and community members point out that Mac OS 9 is an entirely different OS from Mac OS X with many undocumented parts.

🔗 [Source](https://blog.darlinghq.org/2026/12/03/steam-webkit-and-the-road-to-mac-os-9/)

hackernews · LubosD · Dec 4, 18:28 · [Discussion](https://news.ycombinator.com/item?id=50764816)

**Background**: Darling is a free and open-source macOS compatibility layer for Linux, often described as Wine but for macOS instead of Windows; it duplicates macOS libraries and frameworks so macOS programs can call alternative implementations rather than running inside Apple's OS in a virtual machine. Mac OS 9 is Apple's classic pre-Unix operating system, while Mac OS X (now macOS) is a Unix-based system, which is why supporting both is a substantial technical challenge. The project has previously reported support for over 80% of Apple's Core Foundation and Foundation frameworks and the ability to run Xcode 12.4 command-line tools.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Darling_(software)">Darling (software) - Wikipedia</a></li>
<li><a href="https://www.darlinghq.org/">Darling | macOS translation layer for Linux</a></li>
<li><a href="https://github.com/darlinghq/darling">GitHub - darlinghq/darling: Darwin/macOS emulation layer for ... Darling Project - GitHub Darling: The Open-Source macOS Compatibility Layer That’s ... How Darling Enables Running macOS Software on Linux for ... Darling Turns to AI to Accelerate macOS Compatibility on Linux</a></li>

</ul>
</details>

**Discussion**: Commenters debated the project's AI policy, with one expressing relief that a sensible AI policy was adopted after the previous maintainer resigned over AI disagreements. Others questioned the practical value of running macOS Steam on Linux, noted that macOS going Apple Silicon-only closes an interoperability window for iOS development, and expressed skepticism that Mac OS 9 compatibility is feasible given how different and undocumented that OS is.

**Tags**: `#darling`, `#macos-on-linux`, `#compatibility-layer`, `#webkit`, `#open-source`

</details>


<a id="item-17"></a>
<details class="hz-item" data-score="7.0" markdown="1">
<summary><span class="hz-item-title">Datasette Lite runs full Datasette Python app in the browser via WebAssembly</span> <span class="hz-item-score">⭐️ 7.0/10</span></summary>

Simon Willison published a video introduction to Datasette Lite (lite.datasette.io) as part of the Datasette Advent series, demonstrating how the full server-side Datasette Python web application runs entirely in the browser using WebAssembly and Pyodide. The demo uses the 2019 NYC Squirrel Census dataset, loaded from a remote CSV and visualized on a map with the datasette-maplibre plugin. This shows that a mature server-side Python application can be shipped as a static site with no backend, lowering the barrier for sharing and exploring datasets and pointing toward a broader trend of browser-native data tooling. It also illustrates how WebAssembly and Pyodide can bring the Python data ecosystem to environments where installing Python is impractical. Datasette Lite downloads and executes a full Python interpreter in the browser, installs the datasette package via Pyodide's micropip, and supports loading CSV, SQLite, or raw SQL files through URL parameters, including installing additional plugins such as datasette-maplibre. Because everything runs client-side, performance and memory are bounded by the browser, and large datasets or heavy plugins may be slow to load.

🔗 [Source](https://simonwillison.net/2026/Dec/4/datasette-lite/)

rss · Simon Willison · Dec 4, 23:34

**Background**: Datasette is an open-source tool by Simon Willison for exploring and publishing data, typically run as a Python web server backed by SQLite. WebAssembly (Wasm) is a portable binary format that lets code compiled from languages like C, C++, Rust, and Python run at near-native speed in the browser. Pyodide is a port of CPython to WebAssembly that lets Python packages be installed and run client-side, and Datasette Lite combines these to run the full Datasette application without any server.

<details><summary>References</summary>
<ul>
<li><a href="https://lite.datasette.io/">Datasette Lite</a></li>
<li><a href="https://github.com/simonw/datasette-lite">GitHub - simonw/datasette-lite: Datasette running in your ...</a></li>
<li><a href="https://pyodide.org/">Pyodide — Version 314.0.8</a></li>

</ul>
</details>

**Tags**: `#WebAssembly`, `#Pyodide`, `#Datasette`, `#Python`, `#browser-based-apps`

</details>


<a id="item-18"></a>
<details class="hz-item" data-score="7.0" markdown="1">
<summary><span class="hz-item-title">OpenAI outlines three-pillar framework for measuring AI alignment</span> <span class="hz-item-score">⭐️ 7.0/10</span></summary>

OpenAI published a blog post explaining its three-pronged approach to measuring AI alignment: static evaluations, monitoring during training and deployment, and adversarial auditing. The post details what each method can reveal and acknowledges their limitations. As AI systems become more capable and autonomous, robust alignment measurement is critical for ensuring they behave as intended and for building public trust. OpenAI's framework provides a transparent look at how a leading lab operationalizes alignment evaluation, which could influence industry standards and regulatory approaches. Static evals target known failure modes such as restriction circumvention, deception, unauthorized actions, and agent coordination; monitoring flags misalignment during reinforcement learning training and in de-identified production traffic; and adversarial auditing uses compute-heavy auditor agents to stress-test models. Each approach has blind spots, and OpenAI notes that observations from training and deployment complement static evals by providing evidence across a wider range of tasks and environments.

🔗 [Source](https://openai.com/index/how-we-measure-alignment)

rss · OpenAI Blog · Dec 3, 12:00

**Background**: AI alignment refers to the challenge of ensuring AI systems pursue goals and behaviors that match human values and intentions. Static evaluations are predefined tests that check for specific undesirable behaviors, while monitoring involves observing model behavior in real-time during training and after deployment. Adversarial auditing uses automated agents to actively probe for weaknesses, similar to red-teaming in cybersecurity.

<details><summary>References</summary>
<ul>
<li><a href="https://openai.com/index/how-we-measure-alignment/">How we measure alignment | OpenAI</a></li>
<li><a href="https://aiweekly.co/alerts/openai-publishes-3-pillar-alignment-measurement-framework-static-evals">OpenAI Publishes 3-Pillar Alignment Measurement Framework ...</a></li>
<li><a href="https://blockchain.news/news/openai-measuring-ai-alignment">OpenAI Details Methods for Measuring AI Alignment ...</a></li>

</ul>
</details>

**Tags**: `#AI alignment`, `#evaluation`, `#monitoring`, `#adversarial testing`, `#OpenAI`

</details>


<a id="item-19"></a>
<details class="hz-item" data-score="7.0" markdown="1">
<summary><span class="hz-item-title">VisionPsy2: Sub-1B Vision-Language Models for On-Device AI</span> <span class="hz-item-score">⭐️ 7.0/10</span></summary>

Tether AI Research's QVAC team released VisionPsy2 on December 3, 2026, a family of sub-1B parameter vision-language models (VisionPsy2-850M and VisionPsy2-490M) designed for on-device deployment. The 850M model averages 69.30 across 26 multimodal benchmarks, reportedly the best among models under 4B parameters tested, and answers in under 4 seconds on a Galaxy S26+ smartphone. This pushes the frontier of compact multimodal AI, enabling vision-language capabilities directly on phones and edge devices without cloud inference, which improves privacy, reduces latency, and lowers bandwidth costs. It signals a growing trend toward efficient, locally-run AI models that can operate under tight memory and power constraints. The models are released as open weights with GGUF builds for llama.cpp and the QVAC SDK, facilitating local inference. The 490M variant offers an even smaller footprint, though detailed benchmarks and limitations should be verified in the original blog post.

🔗 [Source](https://huggingface.co/blog/qvac/visionpsy2-blog)

rss · Hugging Face Blog · Dec 3, 05:01

**Background**: Vision-language models (VLMs) combine visual and textual understanding to perform tasks like image captioning and visual question answering, but large models typically require cloud servers due to high memory and compute demands. On-device AI aims to run models locally on hardware like smartphones, requiring techniques such as model compression, quantization, and efficient architectures to fit within sub-1B parameter budgets. GGUF is a file format used by llama.cpp for efficient model loading and inference on consumer hardware.

<details><summary>References</summary>
<ul>
<li><a href="https://huggingface.co/collections/qvac/visionpsy2">VisionPsy2 - a qvac Collection - Hugging Face</a></li>
<li><a href="https://explainx.ai/blog/visionpsy2-tether-on-device-vlm-sub-1b-december-2026">VisionPsy2: 850M Vision Model Beats 2B Rivals on Phones ...</a></li>
<li><a href="https://www.souketech.com/en/articles/task/2639/">VisionPsy On-Device Visual Language Release: The 460M Nano ...</a></li>

</ul>
</details>

**Tags**: `#on-device AI`, `#vision-language models`, `#model compression`, `#edge computing`, `#Hugging Face`

</details>


<a id="item-20"></a>
<details class="hz-item" data-score="7.0" markdown="1">
<summary><span class="hz-item-title">Trump Joins TSMC Groundbreaking for $100B Arizona Chip Campus</span> <span class="hz-item-score">⭐️ 7.0/10</span></summary>

TSMC announced a $100 billion investment to expand its Arizona chip campus, and President Donald Trump attended the groundbreaking ceremony in Phoenix. The expansion is aimed at meeting surging AI-driven semiconductor demand and is expected to create 40,000 construction jobs. This is one of the largest foreign direct investments in U.S. manufacturing history and marks a major step in shifting advanced chip production onto American soil. It strengthens supply-chain resilience amid U.S.-China tensions and reinforces TSMC's central role in the global AI hardware ecosystem. TSMC Arizona already employs more than 3,500 people and is the first U.S. site producing its most advanced semiconductor technology; with this pledge, total planned investment in the complex reportedly reaches roughly $265 billion. The project remains exposed to construction timelines, workforce availability, and U.S. policy shifts such as tariffs and CHIPS Act funding.

🔗 [Source](https://www.aljazeera.com/economy/2026/12/4/trump-joins-tsmc-groundbreaking-for-arizona-chip-campus?traffic_source=rss)

rss · Al Jazeera · Dec 4, 21:02

**Background**: TSMC is the world's largest contract chipmaker and produces roughly 90% of the most advanced semiconductors, most of them in Taiwan. Because AI workloads require far more compute power than traditional applications, demand for advanced logic and memory chips has surged, prompting TSMC to expand capacity abroad. The U.S. has encouraged this through the CHIPS Act and tariffs, aiming to reduce reliance on a Taiwan-based supply chain that is vulnerable to geopolitical risk.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/TSMC_Arizona">TSMC Arizona - Wikipedia</a></li>
<li><a href="https://www.tsmc.com/static/abouttsmcaz/index.htm">TSMC Arizona - Taiwan Semiconductor Manufacturing Company Limited</a></li>
<li><a href="https://www.aljazeera.com/economy/2026/12/4/trump-joins-tsmc-groundbreaking-for-arizona-chip-campus">Trump joins TSMC groundbreaking for Arizona chip campus</a></li>

</ul>
</details>

**Tags**: `#semiconductors`, `#TSMC`, `#AI hardware`, `#supply chain`, `#geopolitics`

</details>


</section>