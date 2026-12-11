---
layout: default
title: "Horizon Summary: 2026-12-11 (ZH)"
date: 2026-12-11
lang: zh
---

> 从 7 条内容中筛选出 3 条重要资讯。

---

**科技新闻**
1. [orjson 曝未修复严重漏洞，建议移除或改用分支](#item-tech-news-1) ⭐️ 8.0/10
2. [英国警方被指对活动人士手机取证](#item-tech-news-2) ⭐️ 7.0/10
3. [密码学研究者就 AI 访问权限发表声明](#item-tech-news-3) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [orjson 曝未修复严重漏洞，建议移除或改用分支](https://simonwillison.net/2026/Dec/11/unpatched-critical-vulnerabilities-in-orjson/) ⭐️ 8.0/10

Trail of Bits 在 2026 年 12 月 10 日发布报告称，在 Python/C 编写的 JSON 解析库 orjson 中发现严重漏洞，且未能推动维护者发布修复版本。Simon Willison 于 12 月 11 日转述该报告，建议凡是使用 orjson 处理来自不可信来源的 JSON（该库非常常见的用途）的用户立即采取行动。可选处置方式包括彻底移除 orjson，或改用 Trail of Bits 新推出的分支 meteorjson。他还提醒检查所依赖的软件或库是否间接依赖 orjson：据 gitranks 统计，orjson 是 PyPI 上第 155 受欢迎的包，月下载量约 2.27 亿次，依赖方包括 vLLM、AutoGPT、Streamlit、DSPy 等。

rss · Simon Willison · 12月11日 08:30

**「背景」** orjson 是一个被广泛使用的 Python JSON 解析与序列化库，在 PyPI 上排名第 155 位，月下载量约 2.27 亿次，vLLM、AutoGPT、Streamlit、DSPy 等项目都依赖它。JSON 库通常要直接处理来自不可信来源的数据，因此解析器中的缺陷可能被用来执行任意代码或绕过访问控制。2026 年 12 月 10 日，Trail of Bits 与 OpenAI 的研究人员披露了相关漏洞，双方均独立演示了代码执行。

**「影响」** 由于尚无官方修复版本，解析不可信 JSON 的 orjson 用户以及 vLLM、Streamlit 等下游依赖方将持续暴露在风险中，只能通过移除该库、切换到 meteorjson 分支或审计依赖链来缓解。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.trailofbits.com/2026/12/10/unpatched-critical-vulnerabilities-in-orjson/">Unpatched critical vulnerabilities in orjson - The Trail of ...</a></li>
<li><a href="https://cybersecuritynews.com/python-json-library-orjson-flaws/">Critical Python JSON Library orjson Flaws Let Hackers Execute ...</a></li>
<li><a href="https://www.csoonline.com/article/4259694/unpatched-orjson-flaws-expose-python-apps-to-code-execution-and-forged-tokens.html">Unpatched orjson flaws expose Python apps to code execution ...</a></li>

</ul>
</details>

**标签**: `#security`, `#vulnerabilities`, `#python`, `#json`, `#open-source`

---

<a id="item-tech-news-2"></a>
### [英国警方被指对活动人士手机取证](https://zeteo.uk/p/revealed-how-uk-police-use-phone) ⭐️ 7.0/10

Zeteo 的一项调查报道称，英国警方对活动人士使用了手机数据提取技术，并在 Hacker News 上引发关于监控、加密和数字权利的讨论。现有材料没有给出具体的取证工具、设备型号、提取范围或案件数量，报道本身也缺少可供技术核实的细节。评论者提到，大曼彻斯特警察于 2025 年突袭并逮捕了化名 Lena 的活动人士，问讯涉及其巴勒斯坦相关活动；另有评论称，涉及被禁组织的案件中，被捕者手机会被下载，但这些说法均来自评论，尚不能由报道正文确认。评论还把警方取证与英国《2000 年调查权力规例》第 49 条和第 53 条联系起来：前者可要求披露加密密钥或密码，后者对无合理理由不遵守规定者追究刑事责任，最高 2 年，涉国家安全或儿童猥亵最高 5 年。争议核心在于反恐执法权限、强制解密与加密通信保护之间的边界，以及这类取证对活动人士和数字权利的实际影响。

hackernews · latein · 12月11日 17:16 · [社区讨论](https://news.ycombinator.com/item?id=50856029)

**「背景」** 手机取证或数据提取技术，通常指执法机构借助专用软硬件，从锁定或加密的移动设备中获取通讯录、消息、位置等数据。英国《2000 年调查权力监管法》（RIPA）第 49 条允许警方要求相关人员披露加密密钥或密码，以便读取合法获取的信息；拒绝遵守可能构成第 53 条规定的刑事犯罪。此次报道涉及的巴勒斯坦行动组织已于 2025 年 7 月 5 日被列为非法组织，英国警方此后依据《恐怖主义法》展开逮捕行动，而大曼彻斯特警察局与 Cellebrite UK 签有为期两年、价值 340 万英镑的合同。

**「影响」** 对英国受调查的活动人士而言，若报道属实，警方使用手机数据提取技术会直接提高其设备内容被检查的风险，并使其更依赖设备锁定、端到端加密和数据最小化等防护措施。

**「社区讨论」** 评论者普遍关注警方取证的法律门槛与资源优先级：有人质疑以反恐名义调查巴勒斯坦相关活动是否浪费警力，也有人强调一旦涉及被禁组织，逮捕和手机下载在现行法律下并不意外。讨论还援引 RIPA 第 49/53 条说明强制披露密码的风险，并出现用双密码或无害备用账户规避取证的设想；这些均为评论者观点，未经报道或外部材料验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://zeteo.uk/p/revealed-how-uk-police-use-phone">Revealed: UK Police Are Using Phone-Extraction Technology ...</a></li>
<li><a href="https://www.middleeasteye.net/news/this-is-not-britain-grew-up-activists-raided-police-palestine-action">&#x27;This isn&#x27;t the Britain I grew up in&#x27;: The activists raided ...</a></li>
<li><a href="https://www.counterterrorism.police.uk/news/statement-on-palestine-action/">Statement on Palestine Action | Counter Terrorism Policing</a></li>
<li>UK Police Use of Phone Forensics Against Activists Sparks Controversy - KongchangAI</li>

</ul>
</details>

**标签**: `#digital rights`, `#surveillance`, `#mobile forensics`, `#encryption`, `#UK policing`

---

<a id="item-tech-news-3"></a>
### [密码学研究者就 AI 访问权限发表声明](https://cryptography-letter.ai/) ⭐️ 7.0/10

密码学研究者发布了一份公开声明（cryptography-letter.ai），该声明在 Hacker News 上引发讨论，焦点是密码学研究是否应获得先进 AI 模型的使用权限，以及国家安全限制与开放权重模型之争。由于提供的材料没有包含声明全文，声明的具体诉求、签署者范围和发布背景都无法独立核实。讨论将其与 1990 年代的“密码战争”相联系，并提及美国政府、尤其是 NSA，可能在朝反方向施压：限制这类研究用途，甚至讨论要求研究人员取得安全许可。此事的意义在于，AI 辅助密码分析正把模型访问权变成研究自由、国家安全与开放权重政策交汇的政策问题，而不是某项技术突破。

hackernews · johnwards · 12月11日 13:13 · [社区讨论](https://news.ycombinator.com/item?id=50852427)

**「背景」** 密码学研究长期存在开放学术交流与国家安全管制之间的张力：研究者需要公开发现和检验算法弱点，而政府可能担心相关能力被滥用，1990 年代的“加密战争”即为这一张力的典型背景。此次声明由 42 名密码学研究者署名，包括图灵奖得主 Martin Hellman 和斯坦福大学的 Dan Boneh，呼吁 Anthropic 和 OpenAI 在防止滥用的窄范围保障下向密码学界开放最先进模型。相关讨论还把它与 AI 辅助密码分析以及开放权重模型是否应受控制的争论联系起来。

**「影响」** 该声明认为，当前对 AI 访问的限制会妨碍必要的漏洞研究，可能使依赖加密技术的公众和组织在攻击者先发现弱点时处于更不利地位。

**「社区讨论」** 评论区意见分歧：有人把声明与 90 年代 Crypto Wars 相提并论，认为 NSA 曾试图减缓学术界对这些技术的理解；也有人认为研究者应自行协作、利用现有开放资源构建模型来推进研究，没必要以请求方式获得访问权限。另有评论称，美国政府尤其是 NSA 正向相反方向施压，限制内部使用，并讨论使用 AI 模型开展密码学研究需取得安全许可，因此更应保护开放权重模型；还有评论引用 Rogaway 关于密码学具有政治与道德维度的论述。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cryptography-letter.ai/">A Statement from Cryptography Researchers</a></li>
<li>A Statement from Cryptography Researchers</li>
<li>A Statement from Cryptography Researchers — wpnews</li>
<li><a href="https://cryptography-letter.ai/">A Statement from Cryptography Researchers</a></li>

</ul>
</details>

**标签**: `#cryptography`, `#AI policy`, `#open-weight models`, `#national security`, `#research ethics`

---