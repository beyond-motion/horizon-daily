---
layout: default
title: "Horizon Summary: 2026-12-27 (EN)"
date: 2026-12-27
lang: en
---

> From 8 items, 2 important content pieces were selected

---

**Technology News**
1. [Nvidia AI chips estimated to use 6–9% of global EUV capacity](#item-tech-news-1) ⭐️ 7.0/10
2. [Asahi Linux 7.4 Report Details Apple Silicon Reverse-Engineering](#item-tech-news-2) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Nvidia AI chips estimated to use 6–9% of global EUV capacity](https://epoch.ai/data-insights/nvidia-euv-capacity-share) ⭐️ 7.0/10

Epoch AI estimates that Nvidia&\#x27;s AI chips now consume 6–9% of global EUV lithography capacity, up from about 1% in 2023. The estimate tracks a sharp increase in Nvidia&\#x27;s share of a specialized manufacturing resource tied to AI accelerator production. Because EUV lithography is used for advanced semiconductor manufacturing, the shift points to growing pressure on a constrained part of the chip supply chain. The figure is an estimate, and the analysis frames Nvidia&\#x27;s rising EUV use as relevant to understanding AI hardware supply constraints and lithography bottlenecks.

hackernews · acossta · Dec 27, 13:29 · [Discussion](https://news.ycombinator.com/item?id=51073598)

**「Background」** EUV \(extreme ultraviolet\) lithography is the patterning step used to manufacture the most advanced logic and memory chips, and its global capacity is constrained by the limited EUV exposure capacity available at foundries. Epoch AI&\#x27;s estimate compares the EUV exposures required for Nvidia&\#x27;s AI chips with total world EUV capacity; it reports that those exposures rose from about 700,000 in 2023 to 13 million in 2026, raising Nvidia&\#x27;s estimated share from about 1% to 6–9%.

**「Impact」** The estimate indicates that Nvidia&\#x27;s AI accelerator output represents a much larger claim on EUV capacity than in 2023, making lithography a more significant potential constraint on AI hardware supply.

**「Community Discussion」** Commenters expressed surprise at the estimate, with one saying it was much lower than expected, while another worried that concentration of EUV toolmaking in a single Dutch company makes the supply chain vulnerable. Others compared the shift to TSMC&\#x27;s earlier crypto-mining ASIC volumes and speculated about future constraints shifting toward energy and heat dissipation.

<details><summary>References</summary>
<ul>
<li><a href="https://epoch.ai/data-insights/nvidia-euv-capacity-share">Nvidia&#x27;s AI chips use 6–9% of world EUV capacity, up from 1% ...</a></li>
<li><a href="https://semimap.ai/en/site/semiconductor-news-db/2026-12-23-epoch-ai-nvidia-euv-4607/">Epoch AI estimates NVIDIA uses 6– 9% of global EUV ...</a></li>

</ul>
</details>

**Tags**: `#semiconductors`, `#AI hardware`, `#EUV lithography`, `#Nvidia`, `#supply chain`

---

<a id="item-tech-news-2"></a>
### [Asahi Linux 7.4 Report Details Apple Silicon Reverse-Engineering](https://asahilinux.org/2026/12/progress-report-7-4/) ⭐️ 7.0/10

Asahi Linux&\#x27;s 7.4 progress report documents deep reverse-engineering work and incremental hardware-support improvements for Apple Silicon. The report includes unusually detailed technical explanations, such as how timed vibrations from the Apple trackpad&\#x27;s Taptic Engine can create wavefronts that constructively interfere at a chosen point on the trackpad surface. The work represents continuing platform-support progress rather than a major architectural shift, aimed at improving Linux support for Apple Silicon systems. The report drew strong community praise for its technical transparency and depth.

hackernews · hjun1052 · Dec 27, 10:13 · [Discussion](https://news.ycombinator.com/item?id=51072336)

**「Background」** Asahi Linux is an open-source effort to bring Linux support to Apple Silicon Macs, and its periodic progress reports document the reverse engineering and incremental kernel work required for that hardware. Apple&\#x27;s trackpads, for example, are Force Touch devices with Taptic Engine haptics whose firmware runs on an STM32 microcontroller and whose haptic configuration can be sent as HID requests over the trackpad interface. The Linux 7.4 progress report is one such update covering this continuing platform-support work.

**「Community Discussion」** Commenters widely praised Asahi Linux&\#x27;s communication and the depth of its trackpad breakdown, with one arguing that this transparency matters even more than the code. Users also shared practical context: one prefers Asahi to Aurora Silicon for NixOS on an M1 Pro, another is holding off until Touch ID is supported, and others hope for a stable or LTS release.

<details><summary>References</summary>
<ul>
<li>Progress Report: Linux 7.4 - Asahi Linux</li>
<li>Asahi Linux&#x27;s Linux 7.4 report spans M3 VMs, MSR video offload, and trackpad fixes | LavX News</li>

</ul>
</details>

**Tags**: `#asahi-linux`, `#linux-kernel`, `#apple-silicon`, `#reverse-engineering`, `#open-source`

---