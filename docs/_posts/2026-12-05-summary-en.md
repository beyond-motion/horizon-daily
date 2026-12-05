---
layout: default
title: "Horizon Summary: 2026-12-05 (EN)"
date: 2026-12-05
lang: en
---

> From 7 items, 3 important content pieces were selected

---

**Technology News**
1. [OpenAI and Anthropic Urge Faster Post-Quantum Migration](#item-tech-news-1) ⭐️ 8.0/10
2. [OpenSSH switches default generated key type to ECDSA P-384](#item-tech-news-2) ⭐️ 7.0/10
3. [Google Play Integrity reportedly blocks alternative Android operating systems](#item-tech-news-3) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [OpenAI and Anthropic Urge Faster Post-Quantum Migration](https://simonwillison.net/2026/Dec/5/joint-statement-from-openai-and-anthropic/) ⭐️ 8.0/10

OpenAI and Anthropic issued a joint statement saying researchers at both labs separately found weaknesses in some of the cryptography that protects the internet while testing unreleased models. The companies said the flaws are in the underlying mathematics and have always existed, do not affect NIST&\#x27;s post-quantum standards, and are not an immediate threat to the public. They strongly backed the government&\#x27;s call to accelerate migration to post-quantum cryptography, whose standards rely on different mathematical principles that do not share those weaknesses. The statement also said the weaknesses are unrelated to Anthropic&\#x27;s recent papers on lattice cryptography.

rss · Simon Willison · Dec 5, 18:13

**「Background」** Post-quantum cryptography refers to encryption standards designed to resist decoding by future quantum computers, and NIST has published standards built on mathematical principles different from those underlying much current internet cryptography. The joint statement follows a government call, referenced by the companies, to accelerate migration to those standards. Major technology firms including OpenAI, Anthropic, Google, and Microsoft have publicly backed faster adoption of post-quantum cryptography.

**「Impact」** Organizations and developers running the affected legacy cryptography now have a concrete incentive to accelerate deprecation and migration to NIST&\#x27;s post-quantum standards, which the labs say are unaffected. The statement notes the findings are not an immediate threat to the public, so the pressure is to speed up an already-planned transition rather than respond to an active attack.

<details><summary>References</summary>
<ul>
<li><a href="https://openai.com/index/joint-statement-recent-advances-cryptography/">Joint statement from OpenAI and Anthropic on recent advances in...</a></li>
<li><a href="https://www.theguardian.com/technology/2026/dec/03/microsoft-google-apple-anthropic-open-ai-joint-statement-urge-to-switch-to-advanced-encryption">‘No longer a drill’: OpenAI , Anthropic and Microsoft call for urgent...</a></li>
<li><a href="https://www.cbsnews.com/news/bitcoin-cryptography-ai-nsa-warning/">Bitcoin is tanking amid rising quantum computing risks. - CBS News</a></li>
<li><a href="https://openai.com/index/joint-statement-recent-advances-cryptography/">Joint statement from OpenAI and Anthropic on recent advances ...</a></li>
<li><a href="https://www.anthropic.com/news/joint-statement-cryptography">Joint statement from Anthropic and OpenAI on recent advances ...</a></li>

</ul>
</details>

**Tags**: `#AI security`, `#cryptography`, `#post-quantum cryptography`, `#OpenAI`, `#Anthropic`

---

<a id="item-tech-news-2"></a>
### [OpenSSH switches default generated key type to ECDSA P-384](https://github.com/openssh/openssh-portable/commit/5b63da24d393ec5f08ec4371e09b692fc86587a8) ⭐️ 7.0/10

OpenSSH has switched the default key type it generates to ECDSA NIST P-384, according to a commit in the openssh-portable repository. The change alters the default credential produced by key generation, making the choice relevant to the security posture and compatibility of new SSH deployments. Because OpenSSH underpins remote administration and automation across many systems, administrators may need to test the new default against older clients and servers before relying on it. Discussion of the commit also points to a subsequent change adding composite ML-DSA-87/ECDSA P-384 support, linking the default-key shift to broader post-quantum migration work.

hackernews · throw0101d · Dec 5, 12:51 · [Discussion](https://news.ycombinator.com/item?id=50772977)

**「Background」** OpenSSH&\#x27;s ssh-keygen uses a compiled-in default key type when no algorithm is specified, and that default had long been Ed25519; the December 3, 2026 commit reverses that choice to ECDSA P-384, while an explicit -t ed25519 still selects Ed25519. ECDSA P-384 is a NIST elliptic-curve signature scheme, so the change shifts new default keys from Ed25519&\#x27;s design to a larger NIST curve. Separately, IETF drafts define post-quantum/traditional composite SSH signatures that combine ML-DSA with ECDSA, Ed25519, or Ed448, providing context for the attention to default algorithm choices.

**「Impact」** Users who accept the ssh-keygen default will now produce ECDSA NISTP384 keys, so administrators are advised to back up existing keys, test the new key manually against the oldest servers of each distribution flavor, and append it to authorized\_keys before removing the old entry. The adjacent composite ML-DSA-87/ECDSA P-384 commit suggests a later post-quantum migration path, but it does not change what this default switch requires today.

**「Community discussion」** Commenters focused on migration caution: one advised backing up existing keys, manually testing the new key against the oldest servers for each distribution, and keeping the old authorized\_keys entry until the new key is verified; another noted that public-key trust should ideally be managed by configuration management that tracks key ownership. The thread also highlighted the next commit&\#x27;s composite ML-DSA-87/ECDSA P-384 support and an IETF composite-signature draft, while one commenter questioned why Curve448 is not preferred, citing its 224-bit security margin versus P-384&\#x27;s 192-bit margin and its limited support.

<details><summary>References</summary>
<ul>
<li><a href="https://zeli.app/story/50772977">OpenSSH drops Ed25519 as its default key · Hacker News | Zeli</a></li>
<li><a href="https://techaiwire.com/articles/openssh-ssh-keygen-default-ecdsa-p384-ed25519/">OpenSSH ssh-keygen default key: Ed25519 to ECDSA P-384</a></li>
<li><a href="https://datatracker.ietf.org/doc/draft-sun-ssh-composite-sigs/">draft-sun-ssh-composite-sigs-03 - Composite ML-DSA Signatures ...</a></li>
<li><a href="https://news.ycombinator.com/item?id=50772977">OpenSSH : &quot;switch default key type generated to ECDSA NISTP 384 &quot;</a></li>

</ul>
</details>

**Tags**: `#OpenSSH`, `#cryptography`, `#SSH keys`, `#security defaults`, `#ECDSA`

---

<a id="item-tech-news-3"></a>
### [Google Play Integrity reportedly blocks alternative Android operating systems](https://consumerrights.wiki/w/Google_Play_Integrity_locks_out_alternative_operating_systems) ⭐️ 7.0/10

Google Play Integrity is reportedly locking out alternative Android operating systems, according to a Consumer Rights Wiki entry surfaced on Hacker News. The report frames the issue around platform access, open-source mobile operating systems, security tradeoffs, hardware attestation, and consumer choice. The supplied item does not provide technical specifics, version numbers, affected devices, or a formal Google response, so the scope and timing remain unconfirmed.

hackernews · DeepLogin · Dec 5, 06:44 · [Discussion](https://news.ycombinator.com/item?id=50770970)

**「Background」** Google Play Integrity API is Google&\#x27;s Android attestation service that apps can use to check whether a device and app environment meet their integrity requirements. Google announced in 2022 that Play Integrity would replace the SafetyNet Attestation API, and SafetyNet was fully turned down in January 2025. GrapheneOS is a security- and privacy-focused Android-compatible operating system that does not include Google Play services, and its developers have argued that apps should verify GrapheneOS through hardware attestation rather than relying solely on Play Integrity.

**「Impact」** For users and developers relying on alternative Android distributions, the reported lockout could make banking, government, and other attestation-dependent apps impractical unless those services offer independent hardware-backed verification.

**「Community Discussion」** Commenters debated the security rationale, citing system-level credential-stealing malware in customized ROMs such as Triada, Keenadu, and BADBOX, while others described GrapheneOS as practical only because a government digital signature uses hardware attestation independent of Play Integrity. Some questioned the legality of a de facto Android and Apple duopoly, and others argued for using desktops for sensitive tasks or for requiring Google to support third-party operating systems.

<details><summary>References</summary>
<ul>
<li><a href="https://consumerrights.wiki/w/Google_Play_Integrity_locks_out_alternative_operating_systems">Google Play Integrity locks out alternative operating systems</a></li>
<li><a href="https://grapheneos.org/">GrapheneOS : the private and secure mobile OS</a></li>
<li><a href="https://www.extremetech.com/index.php/mobile/grapheneos-claims-google-apple-are-blocking-alternative-phone-operating">GrapheneOS Claims Google , Apple Are Blocking Alternative Phone...</a></li>

</ul>
</details>

**Tags**: `#Google Play Integrity`, `#Android`, `#GrapheneOS`, `#platform lock-in`, `#mobile security`

---