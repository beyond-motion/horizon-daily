---
layout: default
title: "Horizon Summary: 2026-12-02 (EN)"
date: 2026-12-02
lang: en
---

> From 7 items, 5 important content pieces were selected

---

**Technology News**
1. [NSA urges immediate migration to post-quantum cryptography](#item-tech-news-1) ⭐️ 8.0/10
2. [Astral&\#x27;s ty 1.0 reaches production readiness with OpenAI adoption](#item-tech-news-2) ⭐️ 8.0/10
3. [AT Protocol launches Spaces public beta for private, group-scoped data](#item-tech-news-3) ⭐️ 8.0/10
4. [DeepMind’s CellGemma targets cellular perturbation prediction for cancer research](#item-tech-news-4) ⭐️ 7.0/10
5. [Datasette 1.0a46 adds streaming large CSV and TSV imports](#item-tech-news-5) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [NSA urges immediate migration to post-quantum cryptography](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) ⭐️ 8.0/10

The NSA has issued guidance urging organizations to begin migrating to post-quantum cryptography immediately, citing the risk that adversaries are already collecting encrypted information for later decryption. The announcement frames the need as a transition and prioritization effort rather than a declaration that RSA or ECDSA are currently broken. Commenters noted that the agency&\#x27;s language stops short of telling users to immediately stop using non-PQC algorithms, though the push could accelerate adoption timelines. They also highlighted that CNSA 2.0 permits only AES-256, SHA-384, and SHA-512 among traditional algorithms while deprecating older or weaker options.

hackernews · intunderflow · Dec 2, 15:52 · [Discussion](https://news.ycombinator.com/item?id=50730738)

**「Background」** Post-quantum cryptography refers to cryptographic algorithms designed to remain secure against attacks by future quantum computers, which are expected to threaten widely used public-key cryptography. The immediate concern is &quot;harvest now, decrypt later&quot;: adversaries can collect encrypted data today and decrypt it once quantum capabilities mature. The NSA guidance targets National Security Systems owners, operators, and vendors, and it aligns with U.S. requirements that new commercial NSS support quantum-resistant algorithms starting in 2027.

**「Impact」** Organizations maintaining cryptographic infrastructure face an accelerated migration planning cycle, with priority on inventorying encrypted assets and protecting high-risk data, even though the guidance does not declare RSA or ECDSA broken.

**「Community Discussion」** Commenters largely interpreted the announcement as a harvest-now-decrypt-later warning and an adoption-timeline signal, not confirmation of an RSA/ECDSA break. They also discussed CNSA 2.0 algorithm restrictions and questioned whether post-quantum cryptography should automatically be assumed stronger than existing algorithms.

<details><summary>References</summary>
<ul>
<li><a href="https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/">NSA Advises Immediate Transition to Post-Quantum Cryptography ...</a></li>
<li><a href="https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4615285/nsa-announces-post-quantum-cryptography-measures-to-safeguard-national-security/">NSA Announces Post-Quantum Cryptography Measures to Safeguard ...</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#cryptography policy`, `#NSA`, `#security migration`, `#harvest-now-decrypt-later`

---

<a id="item-tech-news-2"></a>
### [Astral&\#x27;s ty 1.0 reaches production readiness with OpenAI adoption](https://simonwillison.net/2026/Dec/1/ty/) ⭐️ 8.0/10

Astral has released ty 1.0, its fast Python type checker, and now recommends it for production use. OpenAI has made ty its default and most widely deployed type checker, covering many millions of lines of critical Python; OpenAI reports a median 24x speedup and a 73% reduction in peak memory usage after migrating internally. The release includes built-in Django support when the separate django-types package is installed. The source post is brief and does not provide further technical details on compatibility or rollout.

rss · Simon Willison · Dec 1, 21:53

**「Background」** Astral, the company behind the Python tools Ruff and uv, released ty as a Rust-based Python type checker. It uses a gradual and set-theoretic typing approach and officially supports type checking code that targets Python 3.10 and later.

**「Impact」** Python teams adopting ty can expect dramatically faster, lighter type-checking runs, with OpenAI&\#x27;s reported 24x median speedup backed by independent benchmarks, though Django users must also install the django-types package to get built-in Django support.

<details><summary>References</summary>
<ul>
<li><a href="https://astral.sh/blog/ty-1.0">ty 1 . 0 : an extremely fast Python type checker and language server</a></li>
<li><a href="https://github.com/astral-sh/ty">GitHub - astral -sh/ ty : An extremely fast Python type checker and...</a></li>
<li><a href="https://dev.to/toyama0919/ty-the-blazingly-fast-python-type-checker-from-astral-ruff-uv-creators-5bd">ty : The Blazingly Fast Python Type Checker from Astral (Ruff &amp; uv...)</a></li>
<li><a href="https://www.alekseialeinikov.com/en/blog/topics/programming/ty-vs-pyrefly-vs-zuban-vs-pyright-vs-mypy">ty 1 . 0 vs. Pyrefly vs. Zuban vs. Pyright vs. mypy Benchmark</a></li>

</ul>
</details>

**Tags**: `#python`, `#type-checking`, `#astral`, `#developer-tools`, `#performance`

---

<a id="item-tech-news-3"></a>
### [AT Protocol launches Spaces public beta for private, group-scoped data](https://simonwillison.net/2026/Dec/1/at-protocol-spaces/) ⭐️ 8.0/10

AT Protocol, the open protocol standard used by Bluesky, has launched a public beta of Spaces, as reported by Simon Willison. Until now, everything published on AT Protocol has been public and extensively mirrored across the public network; Spaces introduces a model for private and selectively shared data. User data continues to live on the user&\#x27;s own PDS \(Personal Data Server\) — most commonly the free Bluesky-hosted bsky.social — but private data can now be attached to a &quot;space,&quot; effectively a group other users can join to gain permission to read that data from the PDS. The announcement describes a space as potentially as personal as a journal or as large as a community of thousands or millions of people. Willison characterizes the release as more of a platform for building applications than an end-user feature, and the beta status plus the truncated source leave the depth of the implementation and its broader impact unclear.

rss · Simon Willison · Dec 1, 20:48

**「Background」** AT Protocol is the open protocol and network that Bluesky runs on, and it stores user records on Personal Data Servers \(PDSs\), with the free Bluesky-hosted bsky.social being the most widely used. Until now, records published on the network were public and widely mirrored, so there was no protocol-level way to share data with a limited audience. Atproto Spaces, originally called &quot;the permissioned data protocol,&quot; is an extension that enables non-public data, and it moved into an open alpha on August 20, 2026 before reaching public beta on December 1, 2026.

**「Impact」** Developers building on AT Protocol and Bluesky can now design apps where users keep private or group-scoped data on their own PDS and grant read access through space membership, shifting the network beyond its all-public model; as a public beta and platform layer, real-world impact depends on third-party apps adopting it.

<details><summary>References</summary>
<ul>
<li><a href="https://atproto.com/blog/the-spaces-public-beta-is-now-live">The Spaces Public Beta is Now Live - AT Protocol</a></li>
<li><a href="https://atproto.com/blog/atproto-spaces-alpha">The Atproto Spaces Alpha is Live - AT Protocol</a></li>
<li><a href="https://explainx.ai/blog/atproto-spaces-public-beta-permissioned-data-bluesky-december-2026">AT Protocol Spaces Public Beta: Private Shared Data on ...</a></li>

</ul>
</details>

**Tags**: `#AT Protocol`, `#Bluesky`, `#decentralized social`, `#privacy`, `#protocols`

---

<a id="item-tech-news-4"></a>
### [DeepMind’s CellGemma targets cellular perturbation prediction for cancer research](https://deepmind.google/models/gemma/cellgemma/) ⭐️ 7.0/10

DeepMind has introduced CellGemma, a Gemma-family model designed to predict cellular responses to perturbations in cancer research and help accelerate the discovery of new cancer therapies. The release drew substantial Hacker News attention, with 513 points and 107 comments. Much of the technical discussion focused on benchmarks: commenters said several compared models do not beat a mean-shift baseline, and that CellGemma is given mean expression under different contexts in its context window, potentially making comparisons with models that lack that input unfair. Other commenters questioned whether high-level modeling approaches are the right way to understand cellular behavior.

hackernews · estebandalelr · Dec 2, 08:41 · [Discussion](https://news.ycombinator.com/item?id=50726701)

**「Background」** Gemma is Google DeepMind&\#x27;s family of open models, and CellGemma is a specialized member built on the Gemma 4 E4B architecture and fine-tuned for predicting cellular responses to perturbations. The model is designed to take baseline gene expression together with perturbational information as input. Its stated purpose is to help researchers model how human cells react to medicines so they can screen drugs and gene targets virtually and prioritize promising cancer treatment strategies.

**「Impact」** Cancer and computational-biology researchers now have an openly available perturbation-prediction model, CellGemma, built on the Gemma 4 E4B architecture, which Google says is the only model in its study to beat the population-average baseline across all 32 benchmark evaluations of gene-activity change prediction. Its practical value for benchmarking is contested, however, since Hacker News commenters note that CellGemma receives mean expression for various contexts inside its context window, a baseline not provided to some comparison models.

**「Community discussion」** Commenters found practical value in using such models to check whether omics experiments reflect known biology or pathway activity, but some remained skeptical that high-level modeling can capture what is actually happening in cells.

<details><summary>References</summary>
<ul>
<li><a href="https://deepmind.google/models/gemma/cellgemma/">CellGemma — Google DeepMind</a></li>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/">CellGemma : Predicting cell responses to help accelerate cancer ...</a></li>
<li><a href="https://huggingface.co/google/cellgemma-e4b">google/ cellgemma -e4b · Hugging Face</a></li>
<li><a href="https://huggingface.co/google/cellgemma-e4b">google/ cellgemma -e4b · Hugging Face</a></li>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/">CellGemma : Predicting cell responses to help accelerate cancer...</a></li>

</ul>
</details>

**Tags**: `#AI for science`, `#computational biology`, `#DeepMind`, `#machine learning`, `#model release`

---

<a id="item-tech-news-5"></a>
### [Datasette 1.0a46 adds streaming large CSV and TSV imports](https://simonwillison.net/2026/Dec/1/large-csv-imports-in-datasette-datasette-advent-day-1/) ⭐️ 7.0/10

Simon Willison’s Day 1 entry in the Datasette Advent calendar demonstrates large CSV and TSV imports added in Datasette 1.0a46 on December 1, 2026. The browser upload tool streams and parses files of any size in the browser, then sends rows to the Datasette insert API in batches. In the video, Willison imports 26,000 rows of iNaturalist observation data in a few seconds, then uses faceting to analyze the data. He also shows a new interface for selecting and reordering table columns. The advent series is intended to explain Datasette and plugin-ecosystem features added during the year that he had not explained well.

rss · Simon Willison · Dec 1, 23:59

**「Background」** Datasette is Simon Willison’s open-source data tool, and version 1.0a46 is an alpha release dated December 1, 2026. The Datasette Advent series is a daily run of short videos through Christmas intended to showcase recently added capabilities.

**「Impact」** Datasette users can now import CSV or TSV files of any size through the browser upload tool, with parsing handled in the browser and inserts sent in batches through the API, though the capability is available in an alpha release.

**Tags**: `#Datasette`, `#CSV import`, `#open source`, `#data tooling`, `#browser streaming`

---