---
layout: default
title: "Horizon Summary: 2026-12-22 (ZH)"
date: 2026-12-22
lang: zh
---

> 从 9 条内容中筛选出 5 条重要资讯。

---

**科技新闻**
1. [Anthropic 发布 Claude 5.6，同时限制预训练研究](#item-tech-news-1) ⭐️ 8.0/10
2. [Mistral 推出面向科学家的 Discovery 计划](#item-tech-news-2) ⭐️ 7.0/10
3. [Claude 要求“Defense Access”才审计站点 XSS](#item-tech-news-3) ⭐️ 7.0/10
4. [Claude Opus 5.6 默认数据留存条款引争议](#item-tech-news-4) ⭐️ 7.0/10
5. [Aurora Silicon 发布 Apple Silicon M1–M6 Linux 测试版](#item-tech-news-5) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Anthropic 发布 Claude 5.6，同时限制预训练研究](https://simonwillison.net/2026/Dec/21/claude-5-6/) ⭐️ 8.0/10

Anthropic 发布 Claude Sonnet 5.6 和 Claude Opus 5.6，定价与前代相同，自称能力大幅提升，并为 Anthropic 订阅用户在假日期间提供 2 倍用量上限和一次免费重置。此次发布被另一项政策盖过：Anthropic 宣布从下一代 Opus 模型开始禁止将其模型用于 LLM 预训练研究，联合创始人 Sam McCandlish 称此举是为了防止可让开发者以同等算力构建更强模型的“计算乘数”算法在缺乏防护的情况下扩散，同时公司内部研究模型不受此限。该限制引发反弹，一个名为 MITNC-1.0、对所有人开放但唯独排除 Anthropic 的 source-available（非开源）许可证开始流传，据称已出现在 11000 个代码仓库中。虽然 Anthropic 自报基准优于 GPT-6.3 Astra 和 Gemini 4 Neon，实际使用体验仍受关注。Simon Willison 在发布当天用 Opus 5.6 测试了将 SFO 机场变成巨型机甲、AI 垃圾视频生成和鹈鹕骑自行车 SVG 等任务，发现 Claude 缺少图像生成和音频输入能力，但会主动把声音渲染成图像，再用视觉输入检查响度。

rss · Simon Willison · 12月21日 23:47

**「背景」** Claude Sonnet 5.6 与 Opus 5.6 是 Anthropic 继 5.5 等前代模型之后推出的新一代模型，API 定价与前代持平，Opus 5.6 为每百万输入 token 4 美元、每百万输出 token 20 美元。此前在 2026 年 12 月，Anthropic 扩大了针对 AI 研究的防护措施，由其负责任扩展官 Sam McCandlish 说明，将阻止下一代 Opus 模型被用于大语言模型预训练研究，理由是担心能力更强且更易获取的模型可能被滥用来发动网络攻击或开发生物武器。相关讨论中的“计算倍增器”指能在同等算力下训练出更强模型的算法，Anthropic 也提到当前模型正在帮助自家研究者发现这类算法，这构成围绕递归自我改进（RSI）的担忧背景。

**「开发者反应」** 这一限制已促使开发者推出并开始采用 MITNC-1.0 等“MIT 但不许 Claude 使用”的许可证，在保留 MIT 式开放条款的同时明确排除 Anthropic 对代码的使用、训练或蒸馏权限，改变了开源项目对模型厂商的授权边界。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/news/expanding-safeguards-ai-research">Expanding our safeguards on AI research \ Anthropic</a></li>
<li><a href="https://www.reuters.com/business/anthropic-expands-claude-safeguards-block-pretraining-research-2026-12-19/">Anthropic expands Claude safeguards on AI research | Reuters</a></li>
<li>Introducing Claude Opus 5.6 and Claude Sonnet 5.6 \ Anthropic</li>
<li>Claude Opus 5.6 and Sonnet 5.6: Benchmarks and Price | CellCog</li>
<li><a href="https://explainx.ai/blog/mit-no-claude-license-mitnc-anthropic-excluded-github-hacker-news-december-2026">MIT + NO CLAUDE License (MITNC-1.0) Explained | explainx.ai Blog</a></li>
<li><a href="https://www.xda-developers.com/developers-strike-back-at-anthropic-with-mit-no-claude-a-license-banning-it-from-using-their-code/">Developers strike back at Anthropic with MIT + NO CLAUDE, a ...</a></li>
<li><a href="https://github.com/the-shop/mitnc">GitHub - the-shop/mitnc: MIT + NO CLAUDE License (MITNC-1.0 ...</a></li>

</ul>
</details>

**标签**: `#Anthropic`, `#Claude`, `#AI models`, `#AI policy`, `#LLM research`

---

<a id="item-tech-news-2"></a>
### [Mistral 推出面向科学家的 Discovery 计划](https://mistral.ai/news/mistral-discovery/) ⭐️ 7.0/10

Mistral 宣布推出 Discovery 计划，通过法国国家科学研究中心（CNRS）、INRIA、CERN、ASML 和三星等机构的合作，把前沿 AI 提供给科学研究人员。按公告的描述，这些合作意在为科学与产业领域搭建新的研究工具，同时让合作伙伴最难的问题反哺 Mistral 自身的研究。社区评论还提到，Mistral 同时发布了一个新的 nano 模型；但现有材料没有给出该模型的技术细节、参数规模或基准测试数据，因此相关信息仍待补充。

hackernews · notfried · 12月22日 15:58 · [社区讨论](https://news.ycombinator.com/item?id=51008586)

**「背景」** “AI for science”指将前沿 AI 模型用于物理、数学等科学研究，并让研究机构在实际科研问题中使用和检验这些模型。Mistral 此次计划与 CERN、ASML、CNRS、INRIA、Samsung 等机构合作，同时涉及开放权重模型 Mistral 5 Flash 和 Mistral 5 Nano。OpenAI 的 Voyager 计划被评论者视为类似尝试，二者都通过机构合作把前沿模型引入科研工作流程，因此外界会关注其实际成效与信任基础。

**「影响」** 对 CNRS、INRIA、CERN、ASML 和三星等合作机构的科研人员而言，该计划意味着可借助前沿 AI 工具推进研究，而 Mistral 则把最难的科学与产业问题回流至自身研发；与 OpenAI 仅向少数合作伙伴开放未发布模型的 Voyager 计划类似，其实际成效仍取决于交付与信任。

**「社区讨论」** 评论者普遍对 Mistral 持好感，认为它同时不同于美国和中国两大阵营，提供接近开源的权重选择，具有独特价值；有人称新的 nano 模型在极小体量下表现超出预期，也有人把它作为 Qwen 3.8 Flash Next 的替代方案进行测试。另有评论指出，Discovery 计划与 OpenAI 的 Voyager 计划在形式上相似，主要差别似乎在于公众认知与信任，最终成效仍有待观察。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openai.com/index/voyager/">Introducing OpenAI Voyager | OpenAI</a></li>
<li><a href="https://www.techradar.com/pro/openai-voyager-will-get-its-latest-ai-tools-to-businesses-and-researchers-to-help-solve-the-worlds-biggest-problems">OpenAI Voyager will get its latest AI tools to businesses... | TechRadar</a></li>

</ul>
</details>

**标签**: `#Mistral AI`, `#AI for science`, `#research partnerships`, `#open-weight models`, `#AI model releases`

---

<a id="item-tech-news-3"></a>
### [Claude 要求“Defense Access”才审计站点 XSS](https://www.comentr.com/aiml/01MAE52ZVHW781P059B8JC3B27) ⭐️ 7.0/10

Hacker News 帖子标题称，Claude 在未获得“Defense Access”时拒绝为用户自己的网站完成 XSS 审计。帖子未提供原始正文，讨论主要围绕 AI 安全护栏是否过度阻碍合法的防御性安全与系统开发工作展开。一位同时参与 Anthropic CVP 和 OpenAI Daybreak 的评论者称，在 Xbox 360 内核与虚拟机监控器重编译项目中，Opus 5.5 的部分子代理被护栏拦截，而 Daybreak 运行代码库后发现了新漏洞；另一位评论者表示，gpt-6-sol 和 Opus 都将自定义硬件驱动编写与验证工作视为需要安全访问。还有开发者称，为 OpenWrt 修复 802.11r 漫游时 GTK 重初始化导致断连的补丁因涉及认证流程而受阻，并称中国模型是其唯一希望；另有人报告，自己代码中一个由查询参数解析错误引起的 SQL 注入问题未获修复。这些案例均属社区自述，尚无平台方面说明或独立验证。

hackernews · hoodied · 12月22日 06:05 · [社区讨论](https://news.ycombinator.com/item?id=51002442)

**「背景：Anthropic 的网络安全访问限制」** Anthropic 的 Usage Policy 将网络安全列为需要重点管理的领域，并针对具备更强网络安全能力的模型采取受限开放策略；例如 Claude Mythos Preview 与 Claude Mythos 5 先通过 Project Glasswing 向少量合作伙伴提供访问。其帮助中心还提供 Cyber Verification Program（CVP），符合条件的付费 Claude 计划及 Claude Console 等用户可申请核验并开启相应访问。这些机制旨在降低网络安全能力被滥用的风险，但也使防御性安全审计、驱动开发和系统集成等具有双重用途的任务可能触发访问限制。

**「影响」** 对开发者与安全研究者而言，这类默认拒绝的护栏可能将设备驱动验证、路由器修复、自有代码审计等合法防御性工作误判为需“安全访问”，迫使其通过 Anthropic 的 Cyber Use Case 表单申请白名单；Anthropic 也承认相关调整可能阻断密码学与数学研究等非违规工作。

**「社区讨论」** 评论整体对安全护栏误拦防御性工作表达不满，并指出驱动开发、硬件验证和认证流程修复常会涉及固件、漏洞代码或敏感代码路径，难以与攻击行为清晰区分。也有评论从攻防双用途角度解释 Anthropic 的做法，即默认拒绝所有网络任务、再逐案放行防御者，但认为在 AI 能快速生成大量含漏洞代码的背景下，这种策略会造成明显的开发摩擦。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://claude.com/solutions/cybersecurity">Claude for Cybersecurity | Claude by Anthropic</a></li>
<li><a href="https://support.claude.com/en/articles/14604842-cyber-verification-program">Cyber Verification Program | Claude Help Center</a></li>
<li><a href="https://www.anthropic.com/news/building-safeguards-for-claude">Building safeguards for Claude \ Anthropic</a></li>
<li><a href="https://www.scientificamerican.com/article/scientists-call-out-anthropic-openai-saying-preventing-ai-from-codebreaking-is-riskier-in-the-long-term/">Scientists call out Anthropic, OpenAI, saying preventing AI ...</a></li>
<li><a href="https://dev.to/gentic_news/claude-codes-new-cybersecurity-guardrails-how-to-keep-your-security-research-flowing-1emc">Claude Code&#x27;s New Cybersecurity Guardrails: How to Keep Your ...</a></li>

</ul>
</details>

**标签**: `#AI safety`, `#security`, `#guardrails`, `#Anthropic`, `#developer experience`

---

<a id="item-tech-news-4"></a>
### [Claude Opus 5.6 默认数据留存条款引争议](https://claude.com/changelog/claude-opus-5-6-data-retention) ⭐️ 7.0/10

一条指向 Claude 更新日志的 Hacker News 条目称，Claude Opus 5.6 默认要求数据留存，但现有信息未提供变更日志正文。该标题的措辞存在歧义：它既可被理解为无法关闭的强制留存，也可被理解为默认开启但允许关闭。由于缺少模型范围、适用用户、留存期限、退出机制及合规条件等细节，实际政策影响尚无法核实。相关分析指出，这一变化可能对隐私、法律用途和被迫升级等问题产生影响。

hackernews · borisjabes · 12月22日 17:21 · [社区讨论](https://news.ycombinator.com/item?id=51009951)

**「背景：零数据保留与覆盖模型」** Claude Opus 5.6 的数据保留政策涉及“零数据保留”（ZDR）安排：Anthropic 的更新说明称该模型默认要求启用数据保留，并提醒已使用 ZDR 的客户在切换前确认自己是否仍有资格。Anthropic 帮助中心进一步说明，符合条件的企业若仅将模型用于自身内部用途，或用于用户无法直接向 Claude 发起提示的产品，仍可继续使用 Legacy ZDR 而不开启保留；在 Amazon Bedrock 和 Google Cloud 上，这一安排还取决于账户或项目是否已为 Claude Opus 5.6 启用零数据保留。相关报道指该变更见于 2026 年 12 月 19 日的更新日志，适用于直接使用 Anthropic 或通过云服务商使用的场景。

**「影响」** 对依赖零数据保留（ZDR）的企业用户而言，切换到 Claude Opus 5.6 前需先确认自身是否符合保留 ZDR 的资格：按 Anthropic 说明，仅用于自有内部用途、以及用户无法直接向 Claude 输入提示的产品，才可继续使用 Legacy ZDR 而不开启保留；在 Amazon Bedrock 和 Google Cloud 上，这一安排还须等账户或项目的 Opus 5.6 零数据保留生效后才适用。需要处理客户保密信息的从业者（如评论中的律师）则反映，此类保留要求使其难以在受保密义务约束的工作中使用 Claude。

**「社区讨论」** 评论者首先质疑“默认要求留存”的措辞本身难以理解，并担心隐私与合规风险；一位律师兼开发者表示，自己因这类问题一直无法将 Claude 用于法律工作。另有用户因该政策考虑取消订阅，有人称此次发布负面反响异常集中，还有用户报告会话已自动从 5.5 升级到 5.6。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://claude.com/changelog/claude-opus-5-6-data-retention">Claude Opus 5.6 requires data retention by default</a></li>
<li><a href="https://support.claude.com/en/articles/15425996-data-retention-practices-for-covered-models">Data retention practices for Covered Models | Claude Help Center</a></li>
<li><a href="https://letsdatascience.com/news/anthropic-makes-data-retention-the-default-for-claude-opus-5-98fc07a3">Anthropic makes data retention the default for Claude Opus 5.6</a></li>
<li><a href="https://support.claude.com/en/articles/15425996-data-retention-practices-for-covered-models">Data retention practices for Covered Models | Claude Help Center</a></li>
<li><a href="https://www.cnbc.com/2026/09/01/anthropic-data-retention.html">Anthropic changes data retention policy after pushback from ...</a></li>

</ul>
</details>

**标签**: `#Anthropic`, `#Claude Opus`, `#data retention`, `#AI privacy`, `#AI policy`

---

<a id="item-tech-news-5"></a>
### [Aurora Silicon 发布 Apple Silicon M1–M6 Linux 测试版](https://aurorasilicon.org/) ⭐️ 7.0/10

Aurora Silicon 发布了面向 Apple Silicon M1–M6 Mac 的 Linux 发行版测试版，并将 Omarchy 定位为旗舰发行版，目标是在这些 Mac 上提供完整的 Linux 体验。该项目延续了社区此前为 Apple Silicon 适配 Linux 的工作，重点在于硬件支持、性能和日常可用性。早期测试者报告称，Alpha 版本在 M1 Air、M4 Air 和 M5 Max MacBook Pro 上运行流畅，电池续航和深度睡眠正常，目前可作为日常主力系统使用，但 M3 机型的游戏性能仍需优化。测试版消息同时引发了关于发行版选择、Docker 与家庭服务器场景，以及与其他 Apple Silicon Linux 项目路线差异的讨论。

hackernews · jgoyvaerts · 12月22日 13:38 · [社区讨论](https://news.ycombinator.com/item?id=51006486)

**「背景」** Aurora Silicon 于 2026 年 12 月 22 日开放公测，面向搭载 M1、M2、M3、M4、M5 或 M6 芯片的 Apple Silicon Mac，以及 MacBook Neo。该项目提供基于 Omarchy、Fedora、Arch Linux、Debian、NixOS 和 Ubuntu 的六种 Linux 发行版选项，并适配内核与驱动，使 Mac 的显示屏、扬声器和 Wi-Fi 可用，安装程序要求 macOS 27.2 或更高版本。

**「影响」** 对于希望将 Apple Silicon Mac 用作 Linux 日常主力机的用户，这一测试版提供了新的可选发行版，但 M3 机型的游戏表现等仍有待优化。

**「社区讨论」** 早期用户普遍反馈 Alpha 版本已具备日常可用性，性能、续航和深度睡眠表现良好，但有人因 Omarchy 为旗舰发行版而表示犹豫，也有人关注 Docker、家庭服务器和双系统等使用场景。另有评论认为 Omarchy 提高了硬件支持水平，并对 Asahi Linux 不接受 LLM 代码的立场及其后续发展提出担忧。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.phoronix.com/news/Aurora-Silicon-Beta">Aurora Silicon Beta Brings Linux To Apple M1 To M6 SoCs</a></li>
<li><a href="https://shattered.io/aurora-silicon-beta-linux-apple-m1-to-m6-macs-six-distros-dec-22/">Aurora Silicon Beta: Linux on M1 to M6 Macs - shattered.io</a></li>
<li><a href="https://aurorasilicon.org/">Aurora Silicon | Linux and Windows on Apple Silicon</a></li>

</ul>
</details>

**标签**: `#Linux`, `#Apple Silicon`, `#ARM`, `#hardware support`, `#operating systems`

---