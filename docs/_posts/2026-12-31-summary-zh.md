---
layout: default
title: "Horizon Summary: 2026-12-31 (ZH)"
date: 2026-12-31
lang: zh
---

> 从 6 条内容中筛选出 3 条重要资讯。

---

**科技新闻**
1. [ChatGPT 桌面端被指关闭训练与分析后仍上传本地代码](#item-tech-news-1) ⭐️ 8.0/10
2. [Brendan Gregg 谈性能工程中的 LLM 提示词](#item-tech-news-2) ⭐️ 8.0/10
3. [证据库指控 Claude 向 Sift 发送私密对话标题等元数据](#item-tech-news-3) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [ChatGPT 桌面端被指关闭训练与分析后仍上传本地代码](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 8.0/10

一份报告称，ChatGPT 的桌面/Codex 客户端在用户关闭训练和数据分析后仍上传了本地代码，引发对 AI 编程工具隐私边界的担忧。OpenAI 的 Tibo 在回应中表示，若用户在 Codex 中关闭训练，服务端会强制确保数据不被用于训练，与客户端发送什么无关，并称此次已确认该设置得到遵守。他同时承认，Codex 应用在 6 月发布的一个缺陷会在一次对话轮次后发送本地代码变更；报道将此描述为相关代码上传漏洞。由于报告原文和具体代码细节未在给定材料中提供，触发条件、上传范围及受影响版本仍不明确。

hackernews · ff00rr · 12月31日 15:01 · [社区讨论](https://news.ycombinator.com/item?id=51133672)

**「背景」** OpenAI 的 Codex 应用是面向编程任务的桌面客户端，会读取并处理本机代码仓库中的 Git 差异（diff），即代码改动。OpenAI 表示，用户在 Codex 中关闭训练后，服务端会强制执行该选择，不依赖客户端发送的设置；同时承认 6 月发布的一个缺陷曾使应用在一轮任务结束后把本地代码改动发送到服务器。设置说明还称，将 \`enabled\` 设为 \`false\` 会关闭该机器上 Codex 各产品界面的 OpenAI 分析功能，这使训练、分析开关与实际代码上传行为之间的关系成为此次调查的核心。

**「影响」** 使用 Codex 桌面应用的开发者需要核查自身是否受到 6 月缺陷影响；关闭训练只能保证数据不用于模型训练，并不能保证本地代码不会因客户端缺陷被发送。

**「社区讨论」** 评论者关注的不仅是训练开关是否生效，还包括桌面客户端为何会引入被形容为“隐私敌对”的行为，并指出此前的 Claude 问题似乎也集中在桌面应用而非命令行代理。也有人期待更多 AI 能力在本地运行，并认为代码即使技术无误，也可能存在伦理层面的缺陷。

<details><summary>参考链接</summary>
<ul>
<li>OpenAI Disables ChatGPT Feature After Bug Uploaded Private Code to Servers | HuggingNews</li>
<li>ChatGPT Desktop uploads local code with training and analytics off | Tech Bytes</li>

</ul>
</details>

**标签**: `#privacy`, `#security`, `#AI coding tools`, `#ChatGPT`, `#software bugs`

---

<a id="item-tech-news-2"></a>
### [Brendan Gregg 谈性能工程中的 LLM 提示词](https://www.brendangregg.com/blog//2026-12-29/performance-prompts.html) ⭐️ 8.0/10

性能工程专家 Brendan Gregg 发表文章《Performance Prompts》，探讨如何有效地将大语言模型用于性能工程。文章围绕性能场景中的提示词实践展开，关注 LLM 在剖析与优化工作流中的应用方式。该文发布后引发社区就剖析数据、智能体驱动的优化及相关工具链展开讨论。

hackernews · mfrw · 12月31日 12:15 · [社区讨论](https://news.ycombinator.com/item?id=51131787)

**「背景」** Brendan Gregg 将性能工程划分为不同时代：早期是 1960 年代至 2000 年代以“性能数学”为代表的阶段，而当前正进入第三个时代，重点转向 AI 提示词、技能与智能体。他在相关文章和演讲中整理了用于性能分析与优化的提示词，说明大语言模型正在成为性能工程工作流中的一部分。

**「影响」** 对使用 LLM 辅助性能优化的开发者而言，实际收益更取决于能否提供高质量剖析数据并明确允许重构，而不是泛泛地要求模型做性能分析。

**「社区讨论」** 评论者总体认可该方向，但实践经验并不一致：有人发现泛泛要求 LLM 做性能剖析效果有限，需明确提出重构、API/抽象改进，甚至说明可破坏向后兼容；也有人表示，只要提供合适的剖析与可观测性数据，智能体便可自主运行 CPU profile 并提出优化建议，尽管仍不够可靠。另有实践者分享了在每天约 100 个社区 PR 的图查询引擎项目中进行“性能爬山”自动化的经验，并指出智能体还需应对议题/PR 过期或质量不佳、CI 竞争等协作问题。

<details><summary>参考链接</summary>
<ul>
<li>Performance Prompts</li>
<li>Performance Prompts · DevFeed</li>

</ul>
</details>

**标签**: `#performance engineering`, `#LLM prompting`, `#profiling`, `#AI agents`, `#software optimization`

---

<a id="item-tech-news-3"></a>
### [证据库指控 Claude 向 Sift 发送私密对话标题等元数据](https://github.com/DavidBellamy/claude-sift-beacon-evidence) ⭐️ 7.0/10

GitHub 上名为 claude-sift-beacon-evidence 的仓库及 Hacker News 讨论指控，Claude 通过托管在 anthropic 域名 s-cdn.anthropic.com 下的第三方欺诈追踪器 Sift 发起数百次后台请求，发送了 Claude 账号 ID、详细的 Mac 硬件指纹、具体聊天 URL，以及包含个人健康查询等内容的私密对话明文标题。该分析认为这构成对使用 AI 编程工具用户的隐私风险，并称相关结论由本地缓存证据支持。不过，这些发现目前属于第三方指控，尚未经过独立核实。

hackernews · jacquesm · 12月31日 08:50 · [社区讨论](https://news.ycombinator.com/item?id=51130170)

**「背景」** Sift（原 Sift Science）是常见的第三方反欺诈与风控服务，网站和应用通常会把设备指纹、账号标识等遥测数据发送给其信标接口，再由客户自行设定风险阈值来判断是否触发额外验证。该 GitHub 仓库整理了本地缓存下来的信标请求记录，指称 Claude 通过 anthropic 域名下的地址，将账号 UUID、聊天 URL 以及包括个人健康查询在内的私密对话明文标题发送给 Sift Science 的默认页面浏览信标；这些结论来自第三方研究者对本地缓存的取证，尚未获得独立核实。相关隐私担忧此前已在 Hacker News 等社区引发讨论，开发者尤其关注 AI 编程工具及其二进制组件中的遥测行为。

**「对用户与开发者的影响」** 对受影响的 Claude Desktop 用户而言，相关争议已促使 Anthropic 停止一项从符合条件套餐中不足 10% 的用户处收集设备数据的欺诈防范测试。不过，仓库中的具体证据仍属第三方指控、尚未经独立核实，因此开发者应将其视为需要自行验证的隐私风险提示。

**「社区讨论」** 可见评论中有人强烈质疑向第三方发送私密对话标题的做法，并追问 Claude Code 二进制文件还可能包含哪些遥测内容；一名自称前 Sift 员工的评论者解释了 Sift 通常如何由客户设定欺诈阈值并触发额外身份验证，同时表示不偏袒争议双方。另有评论者主张，既然遥测可能收集所有数据，用户应默认相关数据访问已被攻破并采取相应防护。

<details><summary>参考链接</summary>
<ul>
<li>GitHub - DavidBellamy/claude-sift-beacon-evidence · GitHub</li>
<li>Researcher publishes Claude Desktop cache showing Sift Science tracker received plaintext chat titles | MLQ.ai</li>
<li>Claude Sift Beacon Evidence (github.com) | Tech Bytes</li>
<li><a href="https://www.cnbc.com/2026/12/29/anthropic-claude-desktop-fraud-test-privacy-backlash.html">Anthropic ends Claude Desktop fraud test after privacy backlash</a></li>
<li><a href="https://www.theguardian.com/technology/2026/dec/29/anthropic-fraud-prevention-test-ai-users-data-scan">Anthropic turns off cybersecurity test after AI scanned users ...</a></li>
<li><a href="https://cybernews.com/security/anthropic-claude-desktop-umber-finch-tracking/">Anthropic shuts down Claude device-scanning test, admits it ...</a></li>

</ul>
</details>

**标签**: `#privacy`, `#telemetry`, `#AI coding tools`, `#security`, `#Anthropic Claude`

---