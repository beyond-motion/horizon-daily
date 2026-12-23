---
layout: default
title: "Horizon Summary: 2026-12-23 (ZH)"
date: 2026-12-23
lang: zh
---

> 从 9 条内容中筛选出 2 条重要资讯。

---

**科技新闻**
1. [Shellvetica：字体渲染驱动的响应式 Shell](#item-tech-news-1) ⭐️ 7.0/10
2. [Anthropic 据称调整 Claude 5.6 的 JSON 输出与计费](#item-tech-news-2) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Shellvetica：字体渲染驱动的响应式 Shell](https://eieio.games/shellvetica/) ⭐️ 7.0/10

Shellvetica 是一个浏览器端项目，尝试利用字体渲染机制呈现可响应式更新的类 Shell 环境。社区用户给出的示例显示，输入 \`$ ls \\echo foo &gt; bla.txt \\ls \\cat bla.txt\` 会在最后一行输出“foo”；若回头把 \`echo foo\` 改为 \`foooo\`，或修改重定向文件名，相关输出会立即随之更新，呈现类似函数式、响应式数据模型的行为。但该浏览器演示对换行有限制：有用户报告，按普通多行方式执行 \`echo hi &gt; example.txt\` 后再执行 \`cat example.txt\` 会得到“No such file or directory”，改用单行 \`$ echo hi &gt; art/example.txt; cd art; cat example.txt\` 则能正常工作。现有材料未说明其具体实现方式或完整功能范围。

hackernews · samwho · 12月23日 17:13 · [社区讨论](https://news.ycombinator.com/item?id=51025885)

**「背景」** Shellvetica 是一个把类似 Unix 的操作系统整体打包进 TrueType（.ttf）字体文件的项目，因此它无需常规软件安装即可作为字体被浏览器加载。其原理涉及字体渲染路径：在浏览器中以文字排版的方式呈现字体文件里的内容，用户对文本的修改会触发重新渲染，从而形成类似响应式 shell 的效果。据该项目说明，部分现代浏览器可以运行该演示，但苹果较新的 Safari 浏览器可能难以支持。

**「社区反应」** 可见评论以赞赏和好奇为主：有人称它是“疯狂的”项目并直呼喜欢，也有人对单行交互演示表示印象深刻。讨论的疑问主要集中在机制上——有用户不解 TrueType 字体如何支持脚本，还有人起初误以为这会是 Web 字体引发的远程代码执行（RCE）。

<details><summary>参考链接</summary>
<ul>
<li>The Shellvetica Font Operating System</li>
<li>Shellvetica: The Unix-like OS That Runs Entirely Inside a Font File — TechNewsReel</li>
<li>Shellvetica packs a Unix-like OS into a TrueType font file - GoKawiil</li>

</ul>
</details>

**标签**: `#creative coding`, `#fonts`, `#shell`, `#browser demo`, `#web typography`

---

<a id="item-tech-news-2"></a>
### [Anthropic 据称调整 Claude 5.6 的 JSON 输出与计费](https://www.notebookcheck.net/Anthropic-announces-Claude-5-6-kills-guaranteed-JSON-outputs-and-bills-you-when-it-fails.1485918.0.html) ⭐️ 7.0/10

Notebookcheck 报道称，Anthropic 在 Claude 5.6 的 API 变更中取消了“保证 JSON 输出”的承诺，并据称会在输出失败时向用户收费。该报道将结构化输出的可靠性列为核心争议，但现有材料只有标题和社区评论，没有官方文档、失败判定标准或具体计费细则。评论者提到，过去通常依赖约束解码来提升工具调用和结构化输出的成功率；如今对于合理设计的 schema，模型通常已能正确生成语法，但 LLM 仍无法做到 100% 确定。因此，这项调整被部分开发者视为破坏了核心 API 接口约定，也被另一些人视为对现实可靠性的承认。

hackernews · cromka · 12月23日 13:19 · [社区讨论](https://news.ycombinator.com/item?id=51022703)

**「背景」** 结构化输出是 LLM API 的常见能力，调用方可提供 JSON schema，要求模型返回符合该 schema 的 JSON，以便程序可靠解析。Anthropic 在 Claude 5.5 之后推出 Claude 5.6；据 Notebookcheck 报道，Claude 5.6 不再保证结构化 JSON 输出，并将对失败回复和隐藏文本计费，同时带来新的速率限制与更不平稳的流式响应，以换取更高的工具调用上限。

**「影响」** 原本依赖 Claude API 保证输出严格符合 JSON Schema 的开发者，将无法再把 schema 合规性视为由接口保证的事项，而需要自行校验失败情况并重试，同时承担失败请求带来的计费风险。不过 OpenRouter 上 Claude Opus 5.6 的页面仍列有通过 \`response\_format\` 传入 JSON schema 的结构化输出能力，因此这一变动是否等同于“取消 JSON 输出”，仍有待 Anthropic 官方文档确认。

**「社区讨论」** 评论区的分歧集中在结构化输出是否应作为 API 的硬性保证：批评者认为取消保证属于不良工程实践，支持者则认为这只是承认 LLM 无法保证每次成功。实际经验方面，有开发者称 Claude API 多次未能按输入 schema 生成 JSON，并对比称 OpenAI 能稳定做到、Gemini 也表现可靠。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.notebookcheck.net/Anthropic-announces-Claude-5-6-kills-guaranteed-JSON-outputs-and-bills-you-when-it-fails.1485918.0.html">Anthropic announces Claude 5 . 6 kills guaranteed JSON outputs and...</a></li>
<li><a href="https://openrouter.ai/anthropic/claude-opus-5.6">Claude Opus 5 . 6 - API Pricing &amp; Benchmarks | OpenRouter</a></li>
<li><a href="https://openrouter.ai/anthropic/claude-opus-5.6">Claude Opus 5 . 6 - API Pricing &amp; Benchmarks | OpenRouter</a></li>

</ul>
</details>

**标签**: `#Anthropic`, `#Claude API`, `#structured outputs`, `#JSON schema`, `#API changes`

---