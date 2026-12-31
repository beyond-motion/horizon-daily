---
layout: default
title: "Horizon Summary: 2026-12-31 (EN)"
date: 2026-12-31
lang: en
---

> From 6 items, 3 important content pieces were selected

---

**Technology News**
1. [Report alleges ChatGPT desktop uploaded local code with privacy toggles off](#item-tech-news-1) ⭐️ 8.0/10
2. [Brendan Gregg on LLM Prompts for Performance Engineering](#item-tech-news-2) ⭐️ 8.0/10
3. [Repository Alleges Claude Sent Device Metadata and Plaintext Chat Titles to Sift](#item-tech-news-3) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Report alleges ChatGPT desktop uploaded local code with privacy toggles off](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 8.0/10

A report claims that ChatGPT&\#x27;s desktop/Codex client uploaded local code even when the user had disabled training and analytics. In a response shared in the discussion, OpenAI&\#x27;s Tibo said that a training opt-out is enforced on the server regardless of what the client sends and was respected in this case, while acknowledging a June bug in the Codex app that caused local code changes to be sent after a turn. The available response excerpt is truncated, leaving the full scope and remediation of the June issue unclear. The episode centers on a discrepancy between client-side privacy settings and server-side data handling in an AI coding desktop client.

hackernews · ff00rr · Dec 31, 15:01 · [Discussion](https://news.ycombinator.com/item?id=51133672)

**「Background」** The report concerns the Codex coding app in ChatGPT Desktop, which operates on local repositories and Git diffs—records of local code changes. OpenAI’s public response says a bug shipped in June caused the Codex app to send local code changes to its servers after a turn. It also states that training opt-outs are enforced server-side, regardless of what the client sends.

**「Impact」** Privacy-sensitive developers using the ChatGPT desktop/Codex client cannot rely on the training and analytics toggles alone to guarantee that local code changes stay on their machines, although OpenAI says training opt-out is enforced server-side.

**「Community Discussion」** Commenters treated the episode as motivation to prefer local AI models and as a sign that technically correct but ethically faulty code can be a greater concern than ordinary bugs. One commenter asked why these issues have appeared in desktop and Electron apps while CLI coding agents seemed unaffected.

<details><summary>References</summary>
<ul>
<li>OpenAI Disables ChatGPT Feature After Bug Uploaded Private Code to Servers | HuggingNews</li>
<li>ChatGPT Desktop uploads local code with training and analytics off · Mooth</li>

</ul>
</details>

**Tags**: `#privacy`, `#security`, `#AI coding tools`, `#ChatGPT`, `#software bugs`

---

<a id="item-tech-news-2"></a>
### [Brendan Gregg on LLM Prompts for Performance Engineering](https://www.brendangregg.com/blog//2026-12-29/performance-prompts.html) ⭐️ 8.0/10

Brendan Gregg&\#x27;s article &quot;Performance Prompts,&quot; surfaced on Hacker News, examines how LLMs can be used effectively for performance engineering. The supplied item does not include the article body, so its specific techniques and conclusions cannot be verified here. The accompanying discussion is practical, focused on what profiling data and tooling LLM agents need to produce useful optimization work, and on where that approach still falls short. It matters because agent-driven optimization is increasingly discussed as a way to speed performance engineering, but the comments do not establish a reliable general workflow.

hackernews · mfrw · Dec 31, 12:15 · [Discussion](https://news.ycombinator.com/item?id=51131787)

**「Background」** Performance prompts are instructions that guide large language models through profiling, analysis, and optimization tasks. Brendan Gregg, a prominent performance engineer, has discussed his own prompts in talks and frames this as a third performance-engineering era—centered on AI prompts, skills, and agents—following an earlier period he dates from the 1960s to the 2000s. The supplied material does not include the article body, so its specific prompt techniques are not available here.

**「Community Discussion」** Several commenters emphasize that agents do better performance work when given the right data: one reports generic profiling requests are lackluster for fast native code and recommends asking for refactoring or API/abstraction insights, while another rebooted the uscope debugger as microscope to supply high-fidelity profiling and observability data. Practical experience also spans autonomous CPU profiling, which one commenter calls unreliable despite agents sometimes doing it unprompted, and higher-volume agent workflows such as the GFQL engine&\#x27;s projected 100 pull requests per day, where stale issues, poorly done contributions, and CI contention become management problems.

<details><summary>References</summary>
<ul>
<li>Performance Prompts</li>
<li>Performance Prompts · DevFeed</li>
<li>SREcon EU 2026 Performance Prompts</li>

</ul>
</details>

**Tags**: `#performance engineering`, `#LLM prompting`, `#profiling`, `#AI agents`, `#software optimization`

---

<a id="item-tech-news-3"></a>
### [Repository Alleges Claude Sent Device Metadata and Plaintext Chat Titles to Sift](https://github.com/DavidBellamy/claude-sift-beacon-evidence) ⭐️ 7.0/10

A GitHub repository surfaced in a Hacker News discussion alleges that Claude sent sensitive device metadata to Sift, a third-party fraud-tracking service formerly known as Sift Science, through requests associated with the anthropic.com domain. According to the quoted author, a local Mac cache shows that across hundreds of background requests, Sift received the user&\#x27;s Claude account ID, a detailed hardware fingerprint of the Mac, specific chat URLs, and the plaintext titles of private conversations, including personal health queries. The claims are third-party allegations and have not been independently verified. The discussion raises privacy concerns for users of AI coding tools, with commenters also questioning what telemetry may be embedded in the Claude Code binary.

hackernews · jacquesm · Dec 31, 08:50 · [Discussion](https://news.ycombinator.com/item?id=51130170)

**「What Sift and the beacon are」** Sift, formerly Sift Science, is a third-party fraud-detection and risk-scoring service that customers integrate into their applications; its default page-view beacon is designed to report activity and device-related signals back to Sift. The repository publishes locally cached Claude Desktop beacon traffic as claimed evidence that this tracker received Claude account UUIDs, chat URLs, and plaintext conversation titles, including a query about personal health. The reported findings are third-party allegations based on those published cache files and have not been independently verified.

**「Impact」** Developers and privacy-sensitive Claude users should treat the repository’s local-cache evidence as an unverified reason to audit telemetry and avoid sensitive health or personal details in conversation titles; separately, Anthropic has said it ended a Claude Desktop fraud-prevention test that collected device data from some users.

**「Community Discussion」** Commenters largely treated the allegations as a serious privacy problem, with one asking how the practice could be defended and another arguing that any telemetry should be assumed to collect everything and should be protected accordingly. An ex-Sift employee offered context without taking sides, explaining that Sift customers set fraud-flag thresholds and that a user who raises enough flags can be required to complete additional authentication verification.

<details><summary>References</summary>
<ul>
<li>GitHub - DavidBellamy/claude-sift-beacon-evidence · GitHub</li>
<li>Researcher publishes Claude Desktop cache showing Sift Science tracker received plaintext chat titles | MLQ.ai</li>
<li>Claude Sift Beacon Evidence (github.com) | Tech Bytes</li>
<li><a href="https://www.cnbc.com/2026/12/29/anthropic-claude-desktop-fraud-test-privacy-backlash.html">Anthropic ends Claude Desktop fraud test after privacy backlash</a></li>
<li><a href="https://www.theguardian.com/technology/2026/dec/29/anthropic-fraud-prevention-test-ai-users-data-scan">Anthropic turns off cybersecurity test after AI scanned users ...</a></li>

</ul>
</details>

**Tags**: `#privacy`, `#telemetry`, `#AI coding tools`, `#security`, `#Anthropic Claude`

---