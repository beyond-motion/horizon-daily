---
layout: default
title: "Horizon Summary: 2026-12-09 (EN)"
date: 2026-12-09
lang: en
---

> From 8 items, 4 important content pieces were selected

---

**Technology News**
1. [Google&\#x27;s Anneal alpha brings Rust verification into Lean 4](#item-tech-news-1) ⭐️ 8.0/10
2. [Theta: A Foundation Model Trained on Network Weights](#item-tech-news-2) ⭐️ 7.0/10
3. [dbshare.town publishes SQLite databases via AT Protocol and Bluesky](#item-tech-news-3) ⭐️ 7.0/10
4. [Earshot brings on-device speech-to-text to mobile browsers](#item-tech-news-4) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Google&\#x27;s Anneal alpha brings Rust verification into Lean 4](https://github.com/google/anneal) ⭐️ 8.0/10

Google has published Anneal as an alpha-stage open-source framework that formally verifies Rust programs by embedding them in Lean 4. An Anneal developer, commenting as joshlf\_, said the release arrived earlier than the team had planned for its &quot;grand reveal,&quot; indicating the code was not yet staged as a finished announcement. In the current alpha, specifications live out-of-line in Lean modules and depend on an untrusted Rust-syntax lowering tool located in tools/anneal-spec; first-class inline Rust specification syntax is listed as roadmap work rather than a shipped feature. Practitioner discussion compares the project with Aeneas, another Rust verification framework targeting Lean and other proof assistants, and raises questions about what programmers must actually write, such as entry and exit conditions, loop invariants, and struct invariants.

hackernews · droidjj · Dec 9, 03:30 · [Discussion](https://news.ycombinator.com/item?id=50818064)

**「Background」** Formal verification uses mathematical specifications and proofs to show that a program behaves as intended, and Lean 4 is a proof assistant that can host such proofs. Rust&\#x27;s ownership and borrowing rules make verification tooling nontrivial; Aeneas, for example, translates Rust&\#x27;s MIR through Charon&\#x27;s LLBC intermediate representation into a pure lambda calculus and targets Lean, F\*, Coq, and HOL4. Anneal is Google&\#x27;s alpha framework that instead embeds Rust programs in Lean 4 for verification.

**「Impact」** For Rust developers who want machine-checked proofs, Anneal today requires maintaining specifications in separate Lean modules and trusting an untrusted lowering tool, so the unresolved inline-specification design is the main gate before practical adoption. Its alpha status means the workflow and tooling should be expected to change.

**「Community discussion」** Commenters asked directly how Anneal compares with Aeneas, since both target Rust verification through Lean and other proof assistants, and one commenter described a Lean 4 SQLite verification proof-of-concept, belay, that could be combined with Anneal for fully verified stateful Rust applications. The sharpest concern was that the inline specification language is not yet defined, leaving open what the programmer must write and making it one of the key design questions for the project.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/google/anneal">GitHub - google/anneal: Formal verification for Rust programs ...</a></li>
<li><a href="https://github.com/AeneasVerif/aeneas">GitHub - AeneasVerif/aeneas: A verification toolchain for ...</a></li>
<li><a href="https://aeneasverif.github.io/">Aeneas, a Verification Framework for Rust</a></li>

</ul>
</details>

**Tags**: `#formal verification`, `#Rust`, `#Lean 4`, `#proof assistants`, `#open source`

---

<a id="item-tech-news-2"></a>
### [Theta: A Foundation Model Trained on Network Weights](https://weightspacelabs.ai/theta/) ⭐️ 7.0/10

Weight Space Labs presents Theta as a foundation model trained directly on neural-network weights. The project describes Theta as a variational autoencoder and claims that sampling functional networks from its latent space may make neural-network training practically obsolete. The supplied material provides no technical paper, benchmark, or scaling result to support that claim, leaving open whether Theta is genuinely a foundation model rather than a trained VAE for weights. Community commenters also question whether weight-space learning scales beyond modest models, citing related experiments where gains on 35B and larger quantized models were much smaller than on a 0.8B model.

hackernews · goatley · Dec 9, 14:59 · [Discussion](https://news.ycombinator.com/item?id=50823377)

**「Background」** Weight Space Learning is a research area that treats neural-network weights as a data modality rather than text, images, or code, with the goal of reading, writing, and programming weights directly. Theta applies this idea through a variational autoencoder that encodes network weights into a latent space and decodes them back into functional models; Weight Space Labs reports training on 170 billion weight tokens across 50,000 networks, with model sizes up to 3 billion parameters. Because foundation models are usually pretrained on broad text or multimodal corpora, applying the term to a weight-space model is a nonstandard framing rather than an established category.

**「Impact」** For developers, the practical consequence is that Theta should be treated as an experimental weight-space VAE rather than a validated foundation-model recipe, particularly above the 3B-parameter scale that commenters say remains untested. No supplied benchmark supports claims that it can replace conventional training.

**「Community Discussion」** Commenters questioned the “foundation model” framing, arguing that Theta sounds like a trained variational autoencoder for neural-network weights and that the claim about making training obsolete needs scrutiny. Scalability was the main practical concern: one commenter reported little benefit from weight-space programming on 35B and much larger quantized DeepSeek models compared with a 0.8B case, while others raised the provenance of the 50,000-model collection and speculated about inferring embeddings from weights or Hinton’s remarks on information bandwidth.

<details><summary>References</summary>
<ul>
<li><a href="https://weightspacelabs.ai/theta/">Introducing Theta.</a></li>
<li><a href="https://af.net/realtime/weight-space-labs-releases-theta-foundation-model-trained-on-neural-network-weights/">Weight Space Labs Releases Theta Foundation Model Trained on…</a></li>

</ul>
</details>

**Tags**: `#weight-space learning`, `#variational autoencoders`, `#foundation models`, `#model scaling`, `#neural network weights`

---

<a id="item-tech-news-3"></a>
### [dbshare.town publishes SQLite databases via AT Protocol and Bluesky](https://simonwillison.net/2026/Dec/9/dbshare-town/) ⭐️ 7.0/10

dbshare.town, a platform by Alex Garcia, lets users publish public SQLite databases to their own AT Protocol personal data server \(PDS\) and private databases through the Spaces mechanism, which entered public beta on December 1. Users sign in with their AT Protocol handle and grant OAuth scopes for the town.dbshare.database, town.dbshare.like, and town.dbshare.profile repository collections, application/x-sqlite3 and image/\* blobs, and the town.dbshare.vault space, where private databases live; public files are stored in the user&\#x27;s PDS rather than on dbshare.town. The public database file can be fetched through a stable com.atproto.sync.getBlob URL containing the user&\#x27;s DID and a content hash, and Bluesky&\#x27;s PDS returns open CORS headers, so client-side apps like Datasette Lite can open the database directly in the browser. Because hosting, moderation, and DMCA takedowns remain with the user&\#x27;s chosen PDS provider, dbshare.town can work as a tool and aggregator without hosting the files, lowering the barrier to building sharing apps.

rss · Simon Willison · Dec 9, 04:01

**「Background」** AT Protocol is the decentralized protocol behind Bluesky, and its Personal Data Server \(PDS\) model can store files beyond social posts, including blobs hosted under a user&\#x27;s own identity. dbshare.town, created by Alex Garcia, represents each shared database as a SQLite file plus metadata defined by its town.dbshare.database lexicon. It uses the Spaces mechanism, which entered public beta in December 2026, to create private namespaces within a PDS.

**「Impact」** dbshare.town&\#x27;s PDS-backed model lets people publish public SQLite databases under their own AT Protocol identity and lets developers build sharing apps without hosting the files or handling takedowns themselves, while private database sharing remains dependent on the Spaces public beta and the permissions users grant to the app.

<details><summary>References</summary>
<ul>
<li><a href="https://viqus.ai/news/dbshare-town-stores-sqlite-databases-on-bluesky-s-at-5af4c6">dbshare.town Stores SQLite Databases on Bluesky&#x27;s AT Protocol ...</a></li>
<li><a href="https://alexgarcia.xyz/blog/2026/introducing-dbshare-town/index.html">Introducing dbshare.town, an ATProto app for sharing SQLite ...</a></li>
<li><a href="https://www.dataqbs.com/blog/en/2026-12-09-dbshare-town-publishes-sqlite-databases-via-at-protocol-and-bluesky/">dbshare.town publishes SQLite databases via AT Protocol and ...</a></li>
<li><a href="https://daily.dev/posts/dbshare-town-publishes-sqlite-databases-via-at-protocol-and-bluesky-wtk0wwlta">dbshare.town publishes SQLite databases via AT Protocol...</a></li>

</ul>
</details>

**Tags**: `#SQLite`, `#AT Protocol`, `#Bluesky`, `#data sharing`, `#decentralized systems`

---

<a id="item-tech-news-4"></a>
### [Earshot brings on-device speech-to-text to mobile browsers](https://simonwillison.net/2026/Dec/8/earshot/) ⭐️ 7.0/10

Robert Wittams has ported Cohere&\#x27;s Transcript 2 Nano speech-to-text model to ONNX and quantized it to 4 bits, reducing it from 933 MB to about 290 MB. Wittams used Opus 5.5 to help with the port. The resulting Earshot demo on Hugging Face Spaces runs real-time transcription in a browser, and Simon Willison reports that it loaded and worked in Mobile Safari on his iPhone. The size reduction makes the model more practical for WebAssembly deployment, though the source provides no latency, accuracy, or energy benchmarks.

rss · Simon Willison · Dec 8, 22:38

**「Background」** ONNX is an open format for representing machine-learning models so they can run across different runtimes, while WebAssembly allows such models to execute inside a browser without sending audio to a server. Quantization compresses a model by storing its weights at lower precision; Robert Wittams&\#x27; 4-bit ONNX port reduces Cohere&\#x27;s Transcribe 2 Nano from 933 MB to about 290 MB, making browser loading practical. The underlying Transcribe 2 family is an open-weight speech-to-text model, and the Earshot demo applies it to real-time transcription on devices, including Mobile Safari.

**「Impact」** Browser and mobile developers now have a working example of local real-time speech-to-text in Mobile Safari, though the model is still about 290 MB.

<details><summary>References</summary>
<ul>
<li><a href="https://huggingface.co/rjwittams/cohere-transcribe-2-nano-onnx-q4">rjwittams/ cohere - transcribe - 2 - nano - onnx - q 4 · Hugging Face</a></li>
<li><a href="https://cohere.com/blog/transcribe-2">Cohere Transcribe 2 : Open-Weight Speech Recognition | Cohere</a></li>

</ul>
</details>

**Tags**: `#speech-to-text`, `#on-device AI`, `#ONNX`, `#model quantization`, `#WebAssembly`

---