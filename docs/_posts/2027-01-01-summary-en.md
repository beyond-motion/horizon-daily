---
layout: default
title: "Horizon Summary: 2027-01-01 (EN)"
date: 2027-01-01
lang: en
---

> From 5 items, 3 important content pieces were selected

---

**Technology News**
1. [Microsoft&\#x27;s TRELLIS.3 generative 3D model raises access and use questions](#item-tech-news-1) ⭐️ 7.0/10
2. [unkernel: Linux kernel compiled to WebAssembly](#item-tech-news-2) ⭐️ 7.0/10
3. [Grok 5 and River-1-Base released with training details](#item-tech-news-3) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Microsoft&\#x27;s TRELLIS.3 generative 3D model raises access and use questions](https://microsoft.github.io/TRELLIS.3/) ⭐️ 7.0/10

Microsoft has published a project page for TRELLIS.3, a new version of its generative 3D model, which is drawing attention from Hacker News readers interested in 3D-asset workflows. The supplied material provides no technical specifications, benchmark results, or release date, so the model&\#x27;s capabilities and improvements over earlier versions cannot be verified from it. The main open question is access: one commenter reports that the project page says release of pretrained model weights is subject to approval, leaving it uncertain whether the model will be broadly downloadable.

hackernews · lasajar · Jan 1, 17:06 · [Discussion](https://news.ycombinator.com/item?id=51148915)

**「Background」** TRELLIS is Microsoft&\#x27;s 3D generative modeling line built around a unified Structured Latent \(SLAT\) representation and Rectified Flow Transformers; its official repository describes pretrained models with up to 2 billion parameters trained on a 500K-object 3D asset dataset. TRELLIS.3 extends this work as a unified 3D generative model that can compose geometric operations at inference time—generating a whole shape, refining a surface, or updating a selected region while preserving the surrounding geometry.

**「Impact」** Developers and studios evaluating TRELLIS.3 should not assume they can deploy it in production asset pipelines, because the release of pretrained model weights is said to be subject to Microsoft approval.

**「Community discussion」** Commenters described working generative-3D workflows, including 20 custom 3D-printed Christmas napkin holders and a game-asset pipeline built on TRELLIS 2 that generates a T-posed character image, a rigged and textured model, and animations. They also reported that outputs tend to converge toward a similar style and are hard to steer away from, especially for animated characters, and questioned an apparent six-fingered hand shown in the video.

<details><summary>References</summary>
<ul>
<li><a href="https://microsoft.github.io/TRELLIS/">TRELLIS: Structured 3D Latents for Scalable and Versatile 3D ...</a></li>
<li><a href="https://github.com/microsoft/TRELLIS">GitHub - microsoft/TRELLIS: Official repo for paper ...</a></li>
<li><a href="https://github.com/microsoft/trellis.3">GitHub - microsoft/TRELLIS.3</a></li>

</ul>
</details>

**Tags**: `#generative 3D`, `#3D modeling`, `#Microsoft`, `#pretrained models`, `#game development`

---

<a id="item-tech-news-2"></a>
### [unkernel: Linux kernel compiled to WebAssembly](https://simonwillison.net/2026/Dec/31/unkernel/) ⭐️ 7.0/10

Pooya Parsa, creator of Nitro, H3 and UnJS, has released unkernel, a project that describes itself as a real Linux kernel compiled to WebAssembly. Unlike v86, which emulates an entire computer to run Linux in WebAssembly, unkernel handles syscalls directly in the kernel running as native WASM, which Simon Willison describes as a smaller and faster mechanism. The project launched in November and is already attracting a flurry of activity; it works well in a browser, while Willison highlights its potential as a robust sandbox for server-side code. The unkernel-rs package provides Rust and Python support for running Linux 7.x micro-VMs with Wasmtime, and Willison&\#x27;s uv one-liner returned output identifying Linux unkernel 7.3.4+ as an aarch64 system. Willison also came across the project through computerplease, Steve Faulkner&\#x27;s tool that uses unkernel to run inexpensive full Linux machines inside Cloudflare Durable Objects, although the source provides no deeper implementation details or benchmarks.

rss · Simon Willison · Dec 31, 23:47

**「Background」** WebAssembly traditionally runs compiled code in a constrained sandbox, while projects such as v86 run Linux by emulating an entire computer, including the CPU, so every guest instruction must be translated. unkernel instead compiles the Linux 7.x kernel itself into a single WebAssembly module with a real memory-management unit, scheduler, syscalls, ext4, and TCP/IP stack, allowing ARM64 binaries to run with Linux&\#x27;s actual behavior and fork\(\) semantics rather than emulation. This distinction is central to the project&\#x27;s claimed smaller footprint and faster syscall handling, and makes it relevant both to browser-based Linux and to server-side micro-VM sandboxing through engines such as Wasmtime.

**「Impact」** Developers can now trial lightweight Linux micro-VMs in browsers, via the unkernel-rs Rust and Python package using Wasmtime, or inside Cloudflare Durable Objects through computerplease, without full-system emulation. However, the project is new and no benchmarks are supplied, so its server-side sandboxing robustness and performance remain unproven.

<details><summary>References</summary>
<ul>
<li><a href="https://dev.to/jamilxt/linux-compiled-to-webassembly-how-unkernel-works-and-how-to-try-it-22ec">Linux Compiled to WebAssembly : How unkernel ... - DEV Community</a></li>
<li><a href="https://github.com/pithings/unkernel">pithings/ unkernel : A real Linux kernel , compiled to WebAssembly .</a></li>
<li><a href="https://starlog.is/articles/automation/pithings-unkernel">Unkernel : A Real Linux Kernel Compiled to WebAssembly | Starlog</a></li>
<li><a href="https://github.com/jauntsh/awesome-unkernel">GitHub - jauntsh/awesome- unkernel : Curated list of tools, SDKs...</a></li>
<li><a href="https://unkernel.dev/">A real Linux kernel , compiled to WebAssembly . It boots to a shell in...</a></li>

</ul>
</details>

**Tags**: `#WebAssembly`, `#Linux kernel`, `#sandboxing`, `#open source`, `#systems`

---

<a id="item-tech-news-3"></a>
### [Grok 5 and River-1-Base released with training details](https://simonwillison.net/2026/Dec/31/grok-5-river-1/) ⭐️ 7.0/10

SpaceX Super Intelligence \(renamed from SpaceXSI in its Terms of Service on October 12\) released Grok 5, a proprietary 1.8-trillion-parameter looped transformer trained on 100 trillion tokens using a new C++ stack across 220,000 NVIDIA GPUs in 11 days. Artificial Analysis scored Grok 5 at 60, equal to Gemini 4 Neon but behind OpenAI and Anthropic&\#x27;s best models, and 25 points above Grok 4.7, while SpaceXSI&\#x27;s internal benchmarks claim it exceeds all publicly available models on SpaceX and Tesla engineering tasks. SpaceXSI also disclosed that the median GB300 NVL72 rack ran at 86% of its 136 kW rated power during training, with its next model already at 91%. Separately, River released River-1-Base, a 2.66-trillion-parameter open-weight model with 52.8B active parameters and a 1M context, built by a team of four in about 60 days on NVIDIA GB300 GPUs and consuming roughly 1.38M GPU-hours, or about $7.5M at a $5.45/hr market rate \(~$6M at steady-state speed\). The 5.32 TB Hugging Face release uses an open weight license requiring downstream models to carry “River” in their names; Simon Willison, who tested the Grok 5 beta in Grok Build on a pelican-on-bicycle SVG task, had not yet tried River-1-Base and was waiting for an instruct-tuned variant on OpenRouter.

rss · Simon Willison · Dec 31, 23:33

**「Background」** Grok is the model family from xAI, which renamed itself SpaceX Super Intelligence this year \(having earlier used the name SpaceXSI\), and Grok 4.7 was its previous flagship. Artificial Analysis is an independent benchmarking outfit whose Intelligence Index composites knowledge work, coding, science, and general knowledge scores, which is the basis for Grok 5&\#x27;s score of 60 and 25-point gain over Grok 4.7. River-1-Base comes from River, a startup co-founded by Igor Babuschkin after his time at xAI, and its architecture separates total capacity \(2.66T parameters\) from per-token active compute \(52.8B\) while supporting a native 1,048,576-token context.

**「Impact」** Developers can obtain River-1-Base&\#x27;s 5.32 TB of open weights from Hugging Face, but the license requires any downstream model to include “River” in its name, whereas Grok 5 remains proprietary and was accessed through the Grok Build beta.

<details><summary>References</summary>
<ul>
<li><a href="https://artificialanalysis.ai/articles/grok-5">Grok 5 scores 60 on the Artificial Analysis Intelligence ...</a></li>
<li><a href="https://artificialanalysis.ai/models/grok-5">Grok 5: Intelligence, Performance &amp; Price Analysis</a></li>
<li><a href="https://river.ai/river-1-base">Introducing River - 1 - Base : Beyond Frontier Efficiency — River</a></li>
<li><a href="https://kie.ai/blog/what-is-river-1-base">What Is River - 1 - Base ? 2 . 66 T Params, 1M Context</a></li>

</ul>
</details>

**Tags**: `#AI models`, `#Grok 5`, `#model releases`, `#benchmarks`, `#AI industry`

---