---
layout: default
title: "Horizon Summary: 2027-01-01 (ZH)"
date: 2027-01-01
lang: zh
---

> 从 5 条内容中筛选出 3 条重要资讯。

---

**科技新闻**
1. [微软发布生成式 3D 模型 TRELLIS.3，社区关注权重是否开放](#item-tech-news-1) ⭐️ 7.0/10
2. [unkernel：将真实 Linux 内核编译为 WebAssembly 的新项目](#item-tech-news-2) ⭐️ 7.0/10
3. [Grok 5 与开放权重 River-1-Base 同日发布](#item-tech-news-3) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [微软发布生成式 3D 模型 TRELLIS.3，社区关注权重是否开放](https://microsoft.github.io/TRELLIS.3/) ⭐️ 7.0/10

微软上线了新一代生成式 3D 模型 TRELLIS.3 的项目主页，在 Hacker News 上引发关于其实际可用性的讨论。由于所提供的材料没有任何正文内容，目前无法确认该版本的模型架构、参数规模、性能数据或与 TRELLIS 2 的具体差异。讨论中最受关注的一点是预训练权重的可得性：页面注明权重发布需经审批，有评论者据此表示要观望微软是否真正允许开放。在实际应用方面，一位开发者称自己已在 Trellis 2 上搭建了完整的游戏 3D 资产流水线，可从单条提示生成 T 姿势角色图、带 UV 贴图并完成绑定的模型以及动画；另一位用户则用 AI 生成了 20 个带姓名牌的餐巾架并打印出来。也有游戏开发者指出，对静态物体以外的内容，这类模型容易“收敛”到相似风格且难以引导，因此他放弃角色动画生成转而自行学习。

hackernews · lasajar · 1月1日 17:06 · [社区讨论](https://news.ycombinator.com/item?id=51148915)

**「背景」** TRELLIS 是微软的 3D 生成模型系列，其核心是统一的 Structured LATent（SLAT）三维表示与为此设计的 Rectified Flow Transformer 主干，可解码为多种输出格式，并在约 50 万个多样化三维对象的数据集上训练出最高达 20 亿参数的预训练模型。据微软相关仓库介绍，TRELLIS.3 进一步定位为统一的 3D 生成模型，允许创作者与智能体在推理阶段组合几何操作，例如生成完整形状、细化表面，或在保留周边几何的同时更新选定区域。

**「影响」** 对游戏开发者和独立工作室而言，TRELLIS.3 的直接意义在于能否将文本或图像提示接入现有的 3D 资产生成管线，从而把概念快速转化为可用模型；有评论者称已基于 TRELLIS 2 搭建从角色图生成带 UV 和绑定的模型、再到动画的完整流程。不过，预训练权重的发布仍需微软批准，且有开发者反映生成结果在非静态对象上容易风格趋同，因此其实际可用性取决于权重能否公开及可控性改进。

**「社区讨论」** 评论者普遍认可生成式 3D 在 3D 打印和游戏资产管线中的实用性，但分歧集中在可控性上：有人认为结果风格趋同、难以按意图调整，真实参考图仍是更可靠的路径。对微软的授权条件，社区持观望态度，质疑预训练权重最终是否会公开。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://microsoft.github.io/TRELLIS/">TRELLIS: Structured 3D Latents for Scalable and Versatile 3D ...</a></li>
<li><a href="https://github.com/microsoft/TRELLIS">GitHub - microsoft/TRELLIS: Official repo for paper ...</a></li>
<li><a href="https://github.com/microsoft/trellis.3">GitHub - microsoft/TRELLIS.3</a></li>
<li><a href="https://labs.ai.azure.com/innovations/trellis/">TRELLIS - Microsoft Foundry Labs</a></li>

</ul>
</details>

**标签**: `#generative 3D`, `#3D modeling`, `#Microsoft`, `#pretrained models`, `#game development`

---

<a id="item-tech-news-2"></a>
### [unkernel：将真实 Linux 内核编译为 WebAssembly 的新项目](https://simonwillison.net/2026/Dec/31/unkernel/) ⭐️ 7.0/10

Pooya Parsa（Nitro、H3 与 UnJS 的创建者/维护者）发布了 unkernel，其自我描述为“一个真实的 Linux 内核，编译到 WebAssembly”。与 v86 等模拟整台计算机的方案不同，unkernel 让以原生 WASM 运行的内核直接处理系统调用，作者称这使它比全系统模拟更小、更快。该项目于 11 月发布后已吸引大量关注；Simon Willison 在浏览器中试用效果良好，并对其作为服务端代码沙箱的潜力表示兴趣。配套的 unkernel-rs 提供 Rust 与 Python 包，借助 Wasmtime 运行 Linux 7.x 微型虚拟机；用 uv 运行一行示例即可得到类似 \`Linux unkernel 7.3.4+ \#603f80190af8 SMP Mon Nov 30 11:42:45 UTC 2026 aarch64 Linux\` 的输出。此外，Steve Faulkner 的 computerplease 项目已用 unkernel 在 Cloudflare Durable Objects 内运行成本极低的完整 Linux 机器。原始内容较简短，未给出实现细节或性能基准，因此“更小更快”的说法目前只是项目方的声称。

rss · Simon Willison · 12月31日 23:47

**「背景」** 传统方案如 v86 会在 WebAssembly 中模拟整台计算机，而 unkernel 走的是另一条路线：把 Linux 7.x 内核本身编译成单个 WebAssembly 模块，并带有真实的 MMU，系统调用、调度器、内存管理、ext4 和 TCP/IP 等都由编译后的内核代码直接处理，而不是被模拟。这样程序获得的是 Linux 自身的行为，而不是仿真层近似出的结果，因此机制更小、更快。围绕该内核还出现了 unkernel-rs 这类 Rust 与 Python 封装，使用 Wasmtime 作为 WebAssembly 引擎来运行 Linux 7.x 微型虚拟机。

**「影响」** 对需要轻量 Linux 隔离环境的开发者，unkernel 将真实 Linux 内核编译为 WebAssembly，使其可在浏览器、经 Wasmtime 运行的本地 Python/Rust 环境，以及 Cloudflare Durable Objects 中启动微虚拟机；项目站点称其不到一秒即可进入 shell，社区列表收录的 spore 更报告在 Durable Objects 中约 21 毫秒启动。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://dev.to/jamilxt/linux-compiled-to-webassembly-how-unkernel-works-and-how-to-try-it-22ec">Linux Compiled to WebAssembly : How unkernel ... - DEV Community</a></li>
<li><a href="https://github.com/pithings/unkernel">pithings/ unkernel : A real Linux kernel , compiled to WebAssembly .</a></li>
<li><a href="https://starlog.is/articles/automation/pithings-unkernel">Unkernel : A Real Linux Kernel Compiled to WebAssembly | Starlog</a></li>
<li><a href="https://github.com/jauntsh/awesome-unkernel">GitHub - jauntsh/awesome- unkernel : Curated list of tools, SDKs...</a></li>
<li><a href="https://unkernel.dev/">A real Linux kernel , compiled to WebAssembly . It boots to a shell in...</a></li>

</ul>
</details>

**标签**: `#WebAssembly`, `#Linux kernel`, `#sandboxing`, `#open source`, `#systems`

---

<a id="item-tech-news-3"></a>
### [Grok 5 与开放权重 River-1-Base 同日发布](https://simonwillison.net/2026/Dec/31/grok-5-river-1/) ⭐️ 7.0/10

2026 年最后一天，SpaceX Super Intelligence（今年由 SpaceXSI 更名，服务条款于 10 月 12 日更新）发布 Grok 5，而前 xAI 联合创始人 Igor Babuschkin 创办的新公司 River 同日发布 River-1-Base。第三方机构 Artificial Analysis 给 Grok 5 的评分为 60，与 Gemini 4 Neon 持平、落后于 OpenAI 和 Anthropic 的最强模型，但比 SpaceX 上一代最强的 Grok 4.7 高出 25 分；SpaceX 自己的内部基准则声称它在“真实世界的 SpaceX 和 Tesla 工程基准”上超过所有公开可用模型。SpaceXSI 公布的技术细节多于一般闭源前沿实验室：Grok 5 是 1.8 万亿参数的 looped transformer，用 100 万亿 token 训练，是首个使用其新 C++ 栈的模型，在 22 万张 NVIDIA GPU 上训练 11 天；训练期间中位数机架功率达到 GB300 NVL72 机架额定 136 千瓦的 86%，下一代模型已跑在 91%。River-1-Base 是 2.66 万亿参数（52.8B 激活、1M 上下文）的开放权重模型，由 4 人团队约 60 天在 NVIDIA GB300 GPU 上完成，全程消耗约 138 万 GB300 GPU 小时，按每小时 5.45 美元的示例市场价计算约 750 万美元（稳态速度下约 600 万），模型在 Hugging Face 上为 5.32 TB，其开放权重许可证要求任何下游模型的名称中必须带有“River”。Simon Willison 获得了 Grok Build 中 Grok-5 测试版的访问权限，并展示了他生成“骑自行车的鹈鹕”SVG 的记录，认为结果“非常好”；他尚未试用 River-1，正在等它上线 OpenRouter，最好是经过指令微调的版本。

rss · Simon Willison · 12月31日 23:33

**「背景」** Grok 系列由 xAI 开发；Simon Willison 的报道指出，该团队今年在服务条款中将名称由 SpaceXSI 改为 SpaceX Super Intelligence（简称“SI”），Grok 5 是这一更名后发布的新一代旗舰模型，其前代为 Grok 4.7。Artificial Analysis 的独立评测将 Grok 5 的智能指数定在 60 分，与 Gemini 4 Neon 相当，位于 Anthropic 和 OpenAI 最强模型之后，但比 Grok 4.7 高出 25 分。同日发布的 River-1-Base 来自新创公司 River，其联合创始人兼 CEO Igor Babuschkin 此前是 xAI 的联合创始人；该模型采用总参数 2.66 万亿、每 token 激活 52.8B 的设计，把模型容量与单 token 计算成本分开，并具备原生 100 万 token 上下文窗口。

**「影响」** 对开发者而言，River-1-Base 以 5.32 TB 开放权重发布意味着可自行下载部署，但衍生模型的名称必须保留“River”字样，而 Grok 5 目前只能通过 Grok Build 测试版试用，尚无公开权重或通用 API。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://artificialanalysis.ai/articles/grok-5">Grok 5 scores 60 on the Artificial Analysis Intelligence ...</a></li>
<li><a href="https://www.techverdict.io/articles/grok-5-vs-claude-opus-5-6-vs-gpt-6-3-astra-2027">Grok 5 vs Claude Opus 5.6, GPT-6.3 Astra &amp; Gemini 4 Neon ...</a></li>
<li><a href="https://kie.ai/blog/what-is-river-1-base">What Is River - 1 - Base ? 2 . 66 T Params, 1M Context</a></li>

</ul>
</details>

**标签**: `#AI models`, `#Grok 5`, `#model releases`, `#benchmarks`, `#AI industry`

---