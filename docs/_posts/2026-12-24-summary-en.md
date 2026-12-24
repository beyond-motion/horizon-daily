---
layout: default
title: "Horizon Summary: 2026-12-24 (EN)"
date: 2026-12-24
lang: en
---

> From 3 items, 3 important content pieces were selected

---

**Technology News**
1. [Arm Hackintosh with a Custom Metal Driver for AMD RDNA3 GPUs](#item-tech-news-1) ⭐️ 8.0/10
2. [Dutch court orders Meta to halt smart glasses sales](#item-tech-news-2) ⭐️ 7.0/10
3. [Datasette Edit brings browser-local SQLite editing with optional AI](#item-tech-news-3) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Arm Hackintosh with a Custom Metal Driver for AMD RDNA3 GPUs](https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/) ⭐️ 8.0/10

Jeff Geerling has documented an Arm-based Hackintosh project that includes a custom Metal driver for AMD RDNA3 GPUs. The supplied item contains no article text or further technical specifics, so implementation status, supported configurations, and performance cannot be verified here. The work is relevant to GPU driver and systems engineers building or testing Metal on non-Apple hardware.

hackernews · trollied · Dec 24, 15:42 · [Discussion](https://news.ycombinator.com/item?id=51039008)

**「Background」** A Hackintosh traditionally refers to running macOS on non-Apple hardware, which Apple does not officially support; extending the approach to Arm systems involves booting macOS on machines such as the System76 Thelio Astra, which uses Ampere Altra or Altra Max Armv8 CPUs with configurations of up to 128 cores. Metal is Apple&\#x27;s low-level GPU API, and AMD&\#x27;s RDNA3 GPUs, such as the RX 6700 XT, lack native macOS support, so running their GPU workloads requires a custom Metal driver; community efforts such as Project Malum provide the underlying macOS-on-Arm support.

**「Impact」** For GPU driver and systems engineers, the project offers a documented example of running a custom Metal driver on Arm-based Hackintosh hardware, though the supplied material does not establish supported configurations or performance.

**「Community Discussion」** A commenter pointed the author to an extensive Metal conformance suite in metal2vulkan, noting that Metal lacks public specifications for GPU driver authors. Others questioned the premise of running macOS on non-Apple Arm hardware, while some compared the effort to retro-computing projects and highlighted M-series CPU and GPU performance.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/geerlingguy/macos-on-ampere">GitHub - geerlingguy/macos-on-ampere: macOS on Ampere Arm ...</a></li>
<li><a href="https://tldr.tech/story/83d2e3af-6922-44c4-a731-9175986872bf">Jeff Geerling runs macOS 27 on Arm hardware via native Metal ...</a></li>
<li><a href="https://www.phoronix.com/review/system76-thelio-astra">System 76 Thelio Astra Reviewed: High-End ARM 64... - Phoronix</a></li>

</ul>
</details>

**Tags**: `#Hackintosh`, `#Metal`, `#AMD RDNA3`, `#Arm`, `#GPU drivers`

---

<a id="item-tech-news-2"></a>
### [Dutch court orders Meta to halt smart glasses sales](https://www.reuters.com/world/dutch-court-orders-meta-halt-sales-smart-glasses-netherlands-2026-12-24/) ⭐️ 7.0/10

A Dutch court has ordered Meta to halt sales of smart glasses in the Netherlands, according to a report linked in the discussion. The decision raises broader questions about privacy, bystander filming, and regulation of wearable cameras; a quoted excerpt from the ruling warns that bystanders may have to determine whether normal-looking glasses are actually Meta glasses and whether an LED indicator is visible. Commenters compared the order to existing rules on public filming and shop security cameras, and one noted that Luxottica, a major eyewear company, was also sued alongside Meta. The available material is limited to the headline and comments, so the order&\#x27;s precise legal basis, scope, and duration are not established.

hackernews · jacquesm · Dec 24, 11:23 · [Discussion](https://news.ycombinator.com/item?id=51036098)

**「Background」** Meta sells camera-equipped smart glasses under the Ray-Ban Meta and Oakley Meta brands, making them wearable recording devices relevant to bystander privacy. In the Netherlands, the independent online safety group Offlimits and the tech watchdog The Firewall, joined by the Dutch Consumers’ Association, brought a preliminary injunction in Amsterdam District Court against Meta and eyewear maker EssilorLuxottica. The court ruled that the glasses were banned in the Netherlands effective immediately, while a separate privacy case involving Ray-Ban’s manufacturer was also pending in Germany.

**「Impact」** The court order directly bars Meta from selling its smart glasses in the Netherlands, cutting off Dutch consumers&\#x27; access to Ray-Ban Meta and Oakley Meta models and forcing Meta to adjust its local sales operations.

**「Community discussion」** Reaction was mixed: one commenter praised the judge&\#x27;s concern that bystanders must check whether normal-looking glasses are Meta glasses and spot an LED, while another argued phone cameras and shop security cameras already film people constantly. Others noted that Dutch criminal law already covers concealed public recording and that Luxottica, a major eyewear company, was also sued alongside Meta.

<details><summary>References</summary>
<ul>
<li><a href="https://edition.cnn.com/2026/12/24/europe/dutch-court-meta-smart-glasses-intl">Dutch court orders Meta to stop selling smart glasses over privacy...</a></li>
<li><a href="https://www.thefirewall.eu/en/articles/offlimits-en-the-firewall-winnen-kort-geding-rechter-verbiedt-meta-bril-per-direct">Offlimits and The Firewall Win: Judge Bans Meta Glasses Effective...</a></li>
<li><a href="https://openclassactions.com/news/meta-smart-glasses-dutch-german-privacy-cases.php">Meta Smart Glasses Face Dutch Ban Bid and German Suit</a></li>
<li><a href="https://www.theguardian.com/technology/2026/dec/24/netherlands-dutch-court-bans-meta-smart-glasses-sales-privacy-concerns">Dutch court bans sale of Meta smart glasses over personal privacy ...</a></li>
<li><a href="https://edition.cnn.com/2026/12/24/europe/dutch-court-meta-smart-glasses-intl">Dutch court orders Meta to stop selling smart glasses over privacy ...</a></li>

</ul>
</details>

**Tags**: `#smart glasses`, `#privacy`, `#tech regulation`, `#Meta`, `#Netherlands`

---

<a id="item-tech-news-3"></a>
### [Datasette Edit brings browser-local SQLite editing with optional AI](https://simonwillison.net/2026/Dec/23/datasette-edit/) ⭐️ 7.0/10

Simon Willison introduced Datasette Edit at edit.datasette.io as a Datasette Advent Day 23 project for creating, modifying, and cleaning SQLite database files. It evolved from Datasette Lite, which runs Datasette in the browser using WebAssembly and Pyodide, but now focuses on private file manipulation through editing tools that execute entirely in the browser. The tool can optionally provide AI-powered exploration and cleaning operations through a Datasette Agent backend connected to the user&\#x27;s existing OpenRouter account.

rss · Simon Willison · Dec 23, 23:55

**「Background」** Datasette is an open source multi-tool for exploring and publishing data held in SQLite databases. Datasette Lite runs the full server-side Datasette Python web application entirely in the browser using Pyodide&\#x27;s WebAssembly build of Python, installing Datasette and loading database files without a Python web server. Datasette Agent is an AI assistant for Datasette that can analyze and explore data in a SQLite database.

<details><summary>References</summary>
<ul>
<li><a href="https://datasette.io/">Datasette: An open source multi-tool for exploring and ...</a></li>
<li><a href="https://github.com/simonw/datasette-lite">GitHub - simonw/datasette-lite: Datasette running in your ...</a></li>
<li><a href="https://syncai.news/article/datasette-agent-an-ai-assistant-for-analyzing-data-in-sqlite-datasette-advent-da-3472e9">Datasette Agent - an AI assistant for analyzing data in SQLite ...</a></li>
<li><a href="https://capylaunch.com/news/datasette-agent-an-ai-assistant-for-analysing-sqlite-data">Datasette Agent : an AI assistant for analysing SQLite data</a></li>

</ul>
</details>

**Tags**: `#Datasette`, `#SQLite`, `#WebAssembly`, `#Pyodide`, `#AI agents`

---