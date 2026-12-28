---
layout: default
title: "Horizon Summary: 2026-12-28 (EN)"
date: 2026-12-28
lang: en
---

> From 4 items, 2 important content pieces were selected

---

**Technology News**
1. [OpenSSH 10.7 security fixes and early post-quantum work](#item-tech-news-1) ⭐️ 8.0/10
2. [Claymation with Three.js: Stop-Motion Animation in the Browser](#item-tech-news-2) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [OpenSSH 10.7 security fixes and early post-quantum work](https://www.openssh.org/releasenotes.html) ⭐️ 8.0/10

OpenSSH 10.7 is a security-focused release whose notes describe an unprecedented number of bug fixes, including some with security impact. The project says that in the 2.5 months between OpenSSH 10.6 and 10.7, more changes were committed than in all of 2025. The release also marks OpenSSH&\#x27;s initial response to growing uncertainty about classical cryptography, especially finite-field and 256-bit-prime elliptic-curve cryptography, with early post-quantum work.

hackernews · hellcow · Dec 28, 13:41 · [Discussion](https://news.ycombinator.com/item?id=51087429)

**「Background」** Post-quantum cryptography describes algorithms thought, but not proven, to remain secure against cryptanalysis by quantum computers; hybrid schemes pair such algorithms with classical ones during the transition. OpenSSH is the widely used open-source implementation of the SSH protocol, and version 10.7 marks its initial response to uncertainty about classical finite-field and 256-bit elliptic-curve cryptography, with the project warning that future releases will begin to more aggressively disable classical key agreement.

**「Impact」** Operators running OpenSSH should treat 10.7 as a priority upgrade: it bundles an unusually large set of fixes, some with security impact, and begins the project&\#x27;s response to uncertainty around finite-field and 256-bit prime-field elliptic-curve cryptography. Because more changes were committed between 10.6 and 10.7 than in all of 2025, administrators should expect a wider-than-usual diff when validating the release and should watch for future algorithm guidance.

**「Community discussion」** Commenters raised practical operational questions about ECDSA nonce reuse and entropy availability, and noted related Ubuntu post-quantum PPAs including an openssh-pq package at 10.6p2. Others pointed out that Ed448 remains unsupported in both classic and hybrid modes, while praising OpenBSD projects for handling a high volume of small fixes with few security concerns.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Post-quantum_cryptography">Post - quantum cryptography - Wikipedia</a></li>
<li><a href="https://www.openssh.org/txt/release-10.7">openssh .org/txt/ release - 10 . 7</a></li>
<li><a href="https://lwn.net/Articles/1116736/">OpenSSH 10 . 7 released [LWN.net]</a></li>

</ul>
</details>

**Tags**: `#OpenSSH`, `#cryptography`, `#post-quantum cryptography`, `#security`, `#open source`

---

<a id="item-tech-news-2"></a>
### [Claymation with Three.js: Stop-Motion Animation in the Browser](https://github.com/fournarin/claymation) ⭐️ 7.0/10

Claymation is an open-source project built on Three.js for making claymation-style stop-motion animations in the browser. Hacker News commenters responded enthusiastically to the tool, with one calling the drawing interface&\#x27;s UX &quot;nothing short of delightful&quot; and others expressing affection for stop-motion and claymation generally. A substantive critique held that the results are closer to stop motion in a claymation style than to real claymation, because the output is too perfect and the frames lack the material variation a human animator would introduce. One commenter shared a &quot;pelican riding a bicycle&quot; demo made with the tool, and another recalled capturing frames one at a time with a 1990s Creative Video Spigot capture card. The supplied material contains no further project details such as features, version, license, or release date.

hackernews · \_doctor\_love · Dec 28, 16:52 · [Discussion](https://news.ycombinator.com/item?id=51090336)

**「Background」** Three.js is a JavaScript library for rendering 3D graphics in the browser via WebGL, commonly used for interactive scenes and creative coding. Claymation traditionally involves photographing physical clay figures one frame at a time, so small changes in shape and material carry the handmade look. Fournarin&\#x27;s Claymation packages this approach as an open-source stop-motion clay kit for Three.js and as an agent skill for coding assistants including Claude Code, Codex, and Cursor, generating scenes in code without 3D models or image and video AI.

**「Impact」** For creative coders and stop-motion hobbyists, the project provides a free Three.js clay kit that turns drawings made on the page into stand-up clay models, lowering the barrier to trying claymation-style animation without physical sculpting or a camera rig. Commenters note the practical caveat that its output reads as stop-motion in a clay style rather than true claymation, since the frames look too perfect and lack the material variation a human animator would introduce.

**「Community Discussion」** Comments were broadly positive about the interface and the subject matter, alongside a notable counterpoint that the animations look too clean and uniform compared with real claymation&\#x27;s material irregularities. Readers also contributed a demo built with the tool and a nostalgic account of frame-by-frame video capture on 1990s hardware.

<details><summary>References</summary>
<ul>
<li><a href="https://fournarin.github.io/claymation/">claymation : draw something and it comes alive in clay</a></li>
<li><a href="https://github.com/fournarin/claymation">fournarin / claymation : An agent skill that makes stop - motion clay...</a></li>
<li><a href="https://threejsamples.com/skills/claymation">claymation : a three . js skill for Claude Code and Codex · threejsamples</a></li>
<li><a href="https://fournarin.github.io/claymation/">claymation: stop-motion clay in three.js, live</a></li>

</ul>
</details>

**Tags**: `#Three.js`, `#web graphics`, `#creative coding`, `#stop-motion animation`, `#open source`

---