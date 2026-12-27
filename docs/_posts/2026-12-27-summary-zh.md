---
layout: default
title: "Horizon Summary: 2026-12-27 (ZH)"
date: 2026-12-27
lang: zh
---

> 从 8 条内容中筛选出 2 条重要资讯。

---

**科技新闻**
1. [Epoch AI：英伟达 AI 芯片占全球 EUV 产能 6–9%](#item-tech-news-1) ⭐️ 7.0/10
2. [Asahi Linux 7.4 进展报告详解 Apple Silicon 支持](#item-tech-news-2) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Epoch AI：英伟达 AI 芯片占全球 EUV 产能 6–9%](https://epoch.ai/data-insights/nvidia-euv-capacity-share) ⭐️ 7.0/10

Epoch AI 的最新分析估计，英伟达 AI 芯片目前消耗全球极紫外（EUV）光刻产能的 6%–9%，而 2023 年这一比例约为 1%。这一估算把 AI 加速器的制造需求与全球 EUV 光刻产能直接联系起来，凸显先进制程芯片供给对关键光刻设备的依赖。EUV 光刻是先进逻辑芯片制造的关键环节，英伟达 AI 芯片份额上升意味着 AI 硬件扩张正在占用更多稀缺制造资源。该数据为观察 AI 硬件供应链约束和光刻瓶颈提供了量化参考。

hackernews · acossta · 12月27日 13:29 · [社区讨论](https://news.ycombinator.com/item?id=51073598)

**「背景」** 极紫外线（EUV）光刻使用波长约 13.5 纳米的极紫外光在晶圆上刻画先进制程图形，是目前量产最先进芯片所需的关键工序；荷兰 ASML 是 EUV 光刻机的唯一供应商。Nvidia 的 AI 芯片由台积电代工，其 EUV 使用量随芯片产量和制程复杂度上升而增加，Epoch AI 据此按曝光次数估算其占全球 EUV 产能的比例。

**「影响」** 这意味着英伟达 AI 芯片的持续扩产将更直接地受制于全球 EUV 光刻产能这一稀缺环节。

**「社区讨论」** 评论者反应不一，有人觉得 6–9% 低于预期，也有人以台积电曾灵活调整产能用于挖矿 ASIC 为例讨论基础设施弹性。讨论还指出 EUV 能力集中于一家荷兰公司带来的脆弱性，并延伸到中国追赶、以及未来算力受能源和散热限制的设想。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://epoch.ai/data-insights/nvidia-euv-capacity-share">Nvidia&#x27;s AI chips use 6–9% of world EUV capacity, up from 1% ...</a></li>
<li><a href="https://semimap.ai/en/site/semiconductor-news-db/2026-12-23-epoch-ai-nvidia-euv-4607/">Epoch AI estimates NVIDIA uses 6– 9% of global EUV ...</a></li>

</ul>
</details>

**标签**: `#semiconductors`, `#AI hardware`, `#EUV lithography`, `#Nvidia`, `#supply chain`

---

<a id="item-tech-news-2"></a>
### [Asahi Linux 7.4 进展报告详解 Apple Silicon 支持](https://asahilinux.org/2026/12/progress-report-7-4/) ⭐️ 7.0/10

Asahi Linux 发布了 7.4 进展报告，记录了针对 Apple Silicon 硬件的深度逆向工程与增量式支持改进。报告以高度透明的技术叙述呈现，社区评论特别称道其对 Apple 触控板与 Taptic Engine 的拆解，例如通过精细控制振动时序，使波前在触控板表面指定位置发生相长干涉。整体来看，这项工作被定位为平台支持的持续推进，而非一次范式转变，重点仍在于补齐硬件支持细节。由于未提供报告正文，具体新增功能、修复范围与兼容性限制无法从现有材料中核实。

hackernews · hjun1052 · 12月27日 10:13 · [社区讨论](https://news.ycombinator.com/item?id=51072336)

**「背景」** Asahi Linux 是为 Apple Silicon Mac 提供 Linux 支持的项目，需要逆向分析苹果未公开的硬件与固件行为。苹果的触控板是支持 Force Touch 的 Forcepad，内置 Taptic Engine 触觉执行器；其默认状态由 STM32 微控制器固件初始化，而 Taptic Engine 可通过与触控板相同的接口接收 HID 请求进行配置。本期 Linux 7.4 进展报告涵盖 M3 虚拟机、MSR 视频卸载、触控板修复，以及苹果 Media Scaler 和 Rotator 的新 V4L2 驱动等内容。

**「影响」** 对 Apple Silicon 上的 Linux 用户而言，报告与讨论共同显示硬件支持仍在逐步补齐，Touch ID 等功能的缺失仍是实际采用门槛。

**「社区讨论」** 社区共识高度肯定 Asahi Linux 更新报告的透明度与技术深度，认为这种沟通方式值得其他开源项目借鉴。部分用户表示会暂缓安装直至 Touch ID 获得支持，并期待项目进入稳定版或 LTS；也有人分享了在 M1 Pro 上运行 NixOS 的积极体验。

<details><summary>参考链接</summary>
<ul>
<li>Progress Report: Linux 7.4 - Asahi Linux</li>
<li>Asahi Linux&#x27;s Linux 7.4 report spans M3 VMs, MSR video offload, and trackpad fixes | LavX News</li>
<li>Asahi Linux Progress Linux 7.4 (asahilinux.org) | Tech Bytes</li>

</ul>
</details>

**标签**: `#asahi-linux`, `#linux-kernel`, `#apple-silicon`, `#reverse-engineering`, `#open-source`

---