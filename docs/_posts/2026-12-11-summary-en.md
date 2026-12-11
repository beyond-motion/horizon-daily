---
layout: default
title: "Horizon Summary: 2026-12-11 (EN)"
date: 2026-12-11
lang: en
---

> From 7 items, 3 important content pieces were selected

---

**Technology News**
1. [Unpatched critical orjson vulnerabilities prompt removal and fork advice](#item-tech-news-1) ⭐️ 8.0/10
2. [Report Alleges UK Police Used Phone-Extraction Tech on Activists](#item-tech-news-2) ⭐️ 7.0/10
3. [Cryptography Researchers&\#x27; AI Access Statement Draws Hacker News Debate](#item-tech-news-3) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Unpatched critical orjson vulnerabilities prompt removal and fork advice](https://simonwillison.net/2026/Dec/11/unpatched-critical-vulnerabilities-in-orjson/) ⭐️ 8.0/10

Trail of Bits reported critical vulnerabilities in the orjson Python/C JSON parsing library and said it was unable to get the maintainer to release a patched version. Simon Willison advises anyone using orjson to handle JSON from untrusted sources to act now, either by removing it entirely or switching to Trail of Bits&\#x27; new meteorjson fork. Users should also check whether the software and libraries they rely on depend on orjson, which gitranks lists as the 155th most popular package on PyPI with 227 million monthly downloads. Dependents include vLLM, AutoGPT, Streamlit, DSPy, and many others.

rss · Simon Willison · Dec 11, 08:30

**「Background」** orjson is a high-performance Python JSON library built around a native \(C/Rust\) core, which makes it a popular drop-in replacement for the standard library&\#x27;s json module; by the source&\#x27;s figures it ranks 155th on PyPI with roughly 227 million monthly downloads and is pulled in by projects such as vLLM, AutoGPT, Streamlit and DSPy. Because JSON parsers sit directly on trust boundaries, accepting input from untrusted sources, memory-safety defects in a native parser can escalate into arbitrary code execution or authentication bypass rather than a simple parsing error. Trail of Bits and OpenAI researchers disclosed the issues on December 10, 2026, demonstrating code execution and the forging of administrator-level JSON Web Tokens, and no patched release has been made available.

**「Impact」** Applications and libraries that depend on orjson, including vLLM, AutoGPT, Streamlit, and DSPy, need to determine whether untrusted JSON can reach it, because no patched release was available at the time of the report.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.trailofbits.com/2026/12/10/unpatched-critical-vulnerabilities-in-orjson/">Unpatched critical vulnerabilities in orjson - The Trail of ...</a></li>
<li><a href="https://cybersecuritynews.com/python-json-library-orjson-flaws/">Critical Python JSON Library orjson Flaws Let Hackers Execute ...</a></li>
<li><a href="https://www.csoonline.com/article/4259694/unpatched-orjson-flaws-expose-python-apps-to-code-execution-and-forged-tokens.html">Unpatched orjson flaws expose Python apps to code execution ...</a></li>

</ul>
</details>

**Tags**: `#security`, `#vulnerabilities`, `#python`, `#json`, `#open-source`

---

<a id="item-tech-news-2"></a>
### [Report Alleges UK Police Used Phone-Extraction Tech on Activists](https://zeteo.uk/p/revealed-how-uk-police-use-phone) ⭐️ 7.0/10

An investigative report from Zeteo alleges that UK police have used phone-extraction technology against activists, with discussion citing a 2025 Greater Manchester Police raid and questioning of a person referred to as Lena over alleged Palestine activism. The item treats the allegations as a digital-rights, surveillance, and encryption issue, but it provides no technical detail on the extraction tools, the legal process used, or the case’s outcome. Commenters place the practice in the context of the UK’s Regulation of Investigatory Powers Act 2000, especially Section 49 notices requiring disclosure of encryption keys or passwords and Section 53 penalties of up to two years, or five years for national-security and child-indecency cases, for non-compliance. They also debate whether the raid was a misallocation of resources or a terrorism investigation involving a proscribed group, while one commenter disputes the UK’s digital-freedom standing.

hackernews · latein · Dec 11, 17:16 · [Discussion](https://news.ycombinator.com/item?id=50856029)

**「Background」** Phone-extraction tools such as Cellebrite&\#x27;s forensic software are used by police to copy data from mobile devices; Greater Manchester Police reportedly has a two-year Cellebrite UK contract worth £3.4 million. UK law includes compelled-disclosure powers—Section 49 of RIPA 2000—that can require a person to provide an encryption key or password for lawfully obtained protected information, with non-compliance an offence, and reports say such PIN requests should be made in writing. Palestine Action was proscribed under the Terrorism Act on 5 July 2025, and counterterrorism police have since made arrests under terrorism legislation, providing the context in which device examinations can occur.

**「Impact」** For UK activists and others whose devices are seized in investigations, the alleged use of phone-extraction technology underscores that sensitive handset data can become accessible to police, making stronger device locking, end-to-end encryption, and data minimization practical safeguards.

**「Community Discussion」** Commenters split between viewing the raid as misallocated policing and viewing phone extraction as a foreseeable step in a terrorism investigation tied to a proscribed group. Concerns in the thread centered on RIPA compelled-disclosure powers, the UK’s comparative digital-freedom ranking, and whether duress or alternate-account passwords could affect access.

<details><summary>References</summary>
<ul>
<li><a href="https://zeteo.uk/p/revealed-how-uk-police-use-phone">Revealed: UK Police Are Using Phone-Extraction Technology ...</a></li>
<li><a href="https://www.middleeasteye.net/news/this-is-not-britain-grew-up-activists-raided-police-palestine-action">&#x27;This isn&#x27;t the Britain I grew up in&#x27;: The activists raided ...</a></li>
<li><a href="https://www.counterterrorism.police.uk/news/statement-on-palestine-action/">Statement on Palestine Action | Counter Terrorism Policing</a></li>
<li>UK Police Use of Phone Forensics Against Activists Sparks Controversy - KongchangAI</li>
<li>Mobile phone data extraction by police forces in England and Wales</li>

</ul>
</details>

**Tags**: `#digital rights`, `#surveillance`, `#mobile forensics`, `#encryption`, `#UK policing`

---

<a id="item-tech-news-3"></a>
### [Cryptography Researchers&\#x27; AI Access Statement Draws Hacker News Debate](https://cryptography-letter.ai/) ⭐️ 7.0/10

Cryptography researchers have published a statement, posted at cryptography-letter.ai and discussed on Hacker News, that raises questions about how AI systems should be made available for cryptography research amid national-security restrictions and debates over open-weight models. The supplied material does not include the letter&\#x27;s full text and does not establish any technical breakthrough; it frames the issue as a policy and research-ethics question. Hacker News commenters connect the statement to the 1990s Crypto Wars, citing a Cryptome-hosted NSA history, and debate whether researchers should build their own models rather than seek access. Commenters also say U.S. government and NSA pressure is moving in the opposite direction, including talk of clearance requirements for AI use in cryptography research, and argue for protecting open-weight models as a check on closed, controlled AI.

hackernews · johnwards · Dec 11, 13:13 · [Discussion](https://news.ycombinator.com/item?id=50852427)

**「Background」** The statement, dated December 11, 2026, was signed by 42 cryptography researchers, including Turing Award laureate Martin Hellman and Stanford&\#x27;s Dan Boneh, and asks Anthropic and OpenAI to provide the cryptography community with access to state-of-the-art models under narrow safeguards against misuse. It sits within a policy debate over access to advanced AI for security-sensitive research: cryptography work depends on probing systems for weaknesses, while AI developers and governments must weigh misuse and national-security risks. The researchers argue that collaboration and guarded access are needed so the community can find and address weaknesses.

**「Who is affected」** Cryptography researchers—and the developers who depend on the standards they audit—are the group directly affected: the statement argues that current access restrictions hinder the vulnerability-finding work essential to designing secure cryptography and protecting systems that rely on it, even as OpenAI and Anthropic separately report that unreleased models found weaknesses in some of the cryptography protecting the internet. The signatories also concede a competing public interest in preventing attackers from using frontier models against critical systems, so the practical consequence remains contested rather than settled.

**「Community discussion」** Commenters are split: some see the letter as pleading for access and argue researchers can pool resources to build their own models, while others warn that U.S. national-security pressure is pushing toward clearance-gated AI and closed models, making open weights more important. The thread repeatedly invokes the 1990s Crypto Wars and cryptography&\#x27;s political dimension.

<details><summary>References</summary>
<ul>
<li><a href="https://cryptography-letter.ai/">A Statement from Cryptography Researchers</a></li>
<li>A Statement from Cryptography Researchers — wpnews</li>
<li><a href="https://cryptography-letter.ai/">A Statement from Cryptography Researchers</a></li>
<li><a href="https://openai.com/index/joint-statement-recent-advances-cryptography/">Joint statement from OpenAI and Anthropic on recent advances ...</a></li>
<li><a href="https://www.anthropic.com/news/joint-statement-cryptography">Joint statement from Anthropic and OpenAI on recent advances ...</a></li>

</ul>
</details>

**Tags**: `#cryptography`, `#AI policy`, `#open-weight models`, `#national security`, `#research ethics`

---