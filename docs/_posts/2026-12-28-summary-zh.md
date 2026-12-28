---
layout: default
title: "Horizon Summary: 2026-12-28 (ZH)"
date: 2026-12-28
lang: zh
---

> 从 4 条内容中筛选出 2 条重要资讯。

---

**科技新闻**
1. [OpenSSH 10.7 发布：空前规模修复与后量子应对](#item-tech-news-1) ⭐️ 8.0/10
2. [Claymation：基于 Three.js 的浏览器黏土定格动画工具](#item-tech-news-2) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [OpenSSH 10.7 发布：空前规模修复与后量子应对](https://www.openssh.org/releasenotes.html) ⭐️ 8.0/10

OpenSSH 10.7 已发布，这一版本以安全修复为重点。发布说明称，该版本包含空前数量的缺陷修复，其中一些具有安全影响；在 10.6 与 10.7 之间的 2.5 个月中，提交的改动数量超过了整个 2025 年。该版本还构成 OpenSSH 项目对经典密码学日益增长的不确定性的初步回应，尤其针对有限域密码学以及 256 位素数域椭圆曲线密码学的担忧。

hackernews · hellcow · 12月28日 13:41 · [社区讨论](https://news.ycombinator.com/item?id=51087429)

**「背景」** OpenSSH 是 SSH 协议的常用实现，用于远程登录和安全文件传输，其密钥协商长期依赖有限域密码学以及 256 位素数域上的椭圆曲线密码学。随着量子计算带来的不确定性上升，后量子密码学致力于开发目前被认为、但尚未被证明能够抵御量子计算机密码分析攻击的算法。OpenSSH 10.7 是该项目对此的首轮回应，并表明未来版本将更积极地禁用经典（非后量子）密钥协商方案。

**「影响」** 对于依赖 OpenSSH 的主机运维人员和安全团队，10.7 应被视为优先安排的安全更新：它集中修复了具有安全影响的缺陷，并开始对有限域及 256 位素数域椭圆曲线密码学面临的不确定性作出初步回应。

**「社区讨论」** 评论者讨论了迁移中的实际问题，包括是否重回 ECDSA 以及 nonce 复用风险、虚拟机随机数源配置等运维指引，并提到 Ubuntu 已提供可安装 openssh-pq（当前为 10.6p2）的 PPA。也有人指出 10.7 仍不支持 Ed448（无论经典模式还是混合模式），同时认为 OpenBSD 系列项目在大量 LLM 缺陷报告涌现的时期处理得当，长期技术债清理带来了回报。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Post-quantum_cryptography">Post - quantum cryptography - Wikipedia</a></li>
<li><a href="https://www.openssh.org/txt/release-10.7">openssh .org/txt/ release - 10 . 7</a></li>
<li><a href="https://lwn.net/Articles/1116736/">OpenSSH 10 . 7 released [LWN.net]</a></li>
<li><a href="https://9to5linux.com/openssh-10-7-is-out-with-security-fixes-post-quantum-cryptography-enhancements">OpenSSH 10.7 It Out with Security Fixes, Post-Quantum ...</a></li>

</ul>
</details>

**标签**: `#OpenSSH`, `#cryptography`, `#post-quantum cryptography`, `#security`, `#open source`

---

<a id="item-tech-news-2"></a>
### [Claymation：基于 Three.js 的浏览器黏土定格动画工具](https://github.com/fournarin/claymation) ⭐️ 7.0/10

GitHub 上的开源项目 Claymation 使用 Three.js 在浏览器中制作黏土动画风格的定格动画。该项目在 Hacker News 引发热烈讨论，焦点集中在黏土绘制界面的交互体验，以及成品是否显得过于完美。评论者称赞其绘图 UX 令人愉悦，并有人分享了“鹈鹕骑自行车”的演示链接。也有人指出，这类动画更像“黏土风格的定格动画”而非通常的黏土动画观感，因为画面过于完美、不同帧之间缺少人类手工会带来的材质差异。

hackernews · \_doctor\_love · 12月28日 16:52 · [社区讨论](https://news.ycombinator.com/item?id=51090336)

**「背景」** Three.js 是用于在浏览器中构建 3D 画面的 JavaScript 图形库，而黏土定格动画（claymation）通过逐帧调整实体黏土模型并连续播放来产生运动感。fournarin/claymation 将这种形式实现为 Three.js 的定格黏土工具包，并作为可供 Claude Code、Codex、Cursor 等编程代理使用的技能，宣称无需 3D 模型或图像/视频 AI，即可用纯 Three.js 代码制作黏土场景、循环动画或小游戏。

**「实际影响」** 这款免费开源的 Three.js 黏土套件让在浏览器中制作黏土风格定格动画的用户可以直接在页面上绘制，再以三维黏土形式呈现，从而降低了这类动画的制作门槛。不过，社区讨论指出其画面过于“完美”，缺少真实黏土在材质和逐帧效果上的自然差异，因此在质感上仍逊于传统黏土定格风格，开发者若要用于正式创作仍需加强材质和逐帧变化。

**「社区讨论」** 评论者普遍对项目的界面和创意表示喜爱，bensyverson 称黏土绘制界面的用户体验“非常令人愉悦”，phren0logy 表示自己一向偏爱定格动画和黏土动画，MattCruikshank 还分享了鹈鹕骑自行车的演示。AntonyGarand 则提出保留意见，认为成品因过于完美且帧间材质变化不足而带有“诡异感”；MisterTea 回忆起 90 年代用 Creative Video Spigot 捕获单帧并回放定格动画的实践经历。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://fournarin.github.io/claymation/">claymation : draw something and it comes alive in clay</a></li>
<li><a href="https://github.com/fournarin/claymation">fournarin / claymation : An agent skill that makes stop - motion clay...</a></li>
<li><a href="https://threejsamples.com/skills/claymation">claymation : a three . js skill for Claude Code and Codex · threejsamples</a></li>
<li><a href="https://fournarin.github.io/claymation/">claymation: stop-motion clay in three.js, live</a></li>

</ul>
</details>

**标签**: `#Three.js`, `#web graphics`, `#creative coding`, `#stop-motion animation`, `#open source`

---