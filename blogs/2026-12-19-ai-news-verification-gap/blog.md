---
title: "AI News Today, Dec 19: Faster Models, Thinner Proof"
meta_title: "Daily AI News, Dec 19: Faster Models, Thinner Proof"
author: Abdul Hadi
date: 2026-12-19
updated: 2026-12-19
slug: 2026-12-19-ai-news-verification-gap
image_alt: "An original data card titled Faster Models, Thinner Proof with four stats: Gemini Helium 40% fewer output tokens, 3 parser bugs in Anthropic's Rattle, $10K per benchmark task, and 10^26 FLOPs under the SAFE AI Act draft"
description: "AI news today: Gemini Helium fine print, GPT-Live-1.2 live video, bugs in Anthropic's verified Rattle parser, and the benchmark audits behind launch claims."
keywords: daily AI news, AI news today, Gemini Helium, GPT-Live-1.2, Muse Glimmer 1.5, Anthropic Rattle, Neel Nanda, AI benchmarks, AI chatbot toys, SAFE AI Act
tags: AI, LLM, TechNews, Google, OpenAI, Meta, Anthropic
---

## Today's Storylines

### The Day the Benchmarks Outran the Proof

The daily AI news for December 19, 2026 is about verification. AI news today starts with Google, OpenAI and Meta shipping cheaper, faster and more local models on December 18. In the same 24 hours, a benchmark audit exposed the scoring economy behind those launches. Anthropic's verified language had three parser bugs by day two. Google's interpretability lead walked out warning of an "AI Chernobyl."

### The Five-Minute Version

- Google launched Gemini Helium on December 18. It matches Gemini Hydrogen at default thinking while using over 40% fewer output tokens.
- Helium costs $1.50 per million input tokens and $7.50 per million output tokens. It ships with a 1,048,576-token context window.
- Google's blog says Helium is available to everyone today. Its API docs say verified enterprise customers in select regions.
- OpenAI made GPT-Live-1.2 its default voice model. It adds full-duplex live video and screen sharing on paid iOS and Android accounts.
- Meta released Muse Glimmer 1.5, a 30B multimodal model under Apache 2.0. It runs locally on a single consumer GPU or compatible Mac.
- Hamel Husain and Antaripa Saha published a benchmark audit on December 17. Individual benchmark tasks sell for as much as $10,000 apiece.
- Anthropic released Rattle, a verified Rust-like language, on December 18. A researcher found three parser bugs the next day.
- Neel Nanda resigned from Google DeepMind on December 17. He warned of an "AI Chernobyl" and joined the evaluation nonprofit METR.
- Amazon, Walmart and Macy's pulled AI chatbot toys after PIRG tests found explicit and dangerous responses. eBay issued a site-wide ban.
- A bipartisan draft called the SAFE AI Act would cover models trained above 10^26 operations and impose third-party liability.
- Hacker News users reported that Opus 5.5 flags Huawei GPU and local-model questions as "frontier_llm" work.

### The Thread Through All Six Stories

Every lead story today is about the distance between a claim and a check. Gemini Helium's efficiency claims come with regional fine print. GPT-Live-1.2 turns a phone camera into a live input. Muse Glimmer 1.5 puts weights on your own disk. Benchmark scores now come from an industry paid to produce them. Rattle proves properties against a specification that can still miss what its authors meant. The toy recalls show guardrails patched onto adult models. The interpretability chief's exit asks who is checking the systems at all.

## Google's Gemini Helium Is Cheap, Fast and Enterprise-Gated

### 40% Fewer Output Tokens at the Default Setting

Google launched Gemini Helium on December 18, 2026. Koray Kavukcuoglu, Google's chief AI architect, framed it for high-volume workloads and parallel subagents.

At its default thinking level, Helium matches Gemini Hydrogen's top intelligence score. It does so while using more than 40% fewer output tokens. In internal live coding tests, Google says Helium cuts estimated costs by 20% to 30% at medium thinking. At xhigh, coding turns complete up to twice as fast.

Helium scores 55 on the Artificial Analysis Intelligence Index v5.1 at xhigh. Hydrogen scored 50. Google says Helium trails only larger frontier models on that index.

### Five Thinking Levels and One Million Tokens of Context

Helium is priced at $1.50 per million input tokens and $7.50 per million output tokens. Its context window and maximum output both reach 1,048,576 tokens.

Google brought back a MINIMAL thinking level for low-latency, high-volume calls. The other levels are LOW, MEDIUM, HIGH and XHIGH. Implicit context caching gives a 95% read discount on shared prompt prefixes of 4,096 tokens or more. Explicit caching is not supported.

On Zapier's AutomationBench v1.5, Helium scores 52.0%. On HLE-Diamond it reaches 64.7%, up from 58.8% for Hydrogen. On Agents' Last Exam it hits 74.3%, up from 67.3%.

### The Blog Says Everyone, the Docs Say Verified Enterprises

Google's announcement says Helium is rolling out globally to developers and consumers. The Gemini app gets access for all users through auto model selection. Free users may be routed to Helium when Google's system picks it.

The Google Cloud documentation tells a narrower story. It says Helium is available to verified enterprise customers in select regions. It also places the model under Section 34 of Google's Service Specific Terms for abuse monitoring.

Those two sentences can both be true. The consumer app can open to everyone while API capacity stays gated. Still, teams planning production workloads should read the docs before budgeting around the launch post.

### Sources

- [Google: Introducing Gemini Helium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/), December 18, 2026
- [Google Cloud docs: Gemini Helium](https://docs.cloud.google.com/gemini/platform/models/gemini/helium), December 18, 2026
- [Hacker News discussion: Gemini Helium](https://news.ycombinator.com/item?id=50953587), December 18, 2026

## OpenAI Put a Live Camera in ChatGPT and Meta Shipped the Offline Answer

### GPT-Live-1.2 Sees, Speaks and Listens at the Same Time

OpenAI released GPT-Live-1.2 on December 18, 2026. It is now the default voice model in ChatGPT, Codex and Dots for Plus, Pro, Business and Enterprise users. A lighter variant called GPT-Live-1.2 Quip becomes the default for Free and Go users.

The headline feature is full-duplex video. ChatGPT can listen, speak and see at the same time. It can chime in when it notices something in the camera feed. Live video and screen sharing arrive on ChatGPT for iOS and Android for paid users. OpenAI retired Advanced Voice earlier this month.

Developers get GPT-Live-1.2 through the API. A new speech_eagerness parameter lets them trade faster back-and-forth against more thinking time. OpenAI says the model beat or tied every competitor on 4 of 5 video benchmarks and led every model on 4 of 5 voice benchmarks.

### A Camera Feed Is a New Data Stream

OpenAI added video-input safety training and new evaluations using filmed and synthetic footage. The system card covers the release. OpenAI also warns the model may miss quick movements, misread small text or claim a step was completed when it was not.

The privacy math changes when the camera stays on. A voice mode handles speech, while live video processes whatever enters the frame. Screen sharing adds app windows and notifications. OpenAI's post stresses accessibility examples such as Be My Eyes, and those use cases are real. Enterprises should still classify a live camera feed as sensitive data before rolling it out.

### Meta's Muse Glimmer 1.5 Runs on One Consumer GPU

Meta released Muse Glimmer 1.5 on December 18, 2026. It is a 30-billion-parameter dense multimodal model under Apache 2.0. Meta says it runs on supported GPUs and compatible Macs.

Checkpoints ship in full precision plus INT4 and NVFP4 quantized variants. With 4-bit KV-cache quantization, Meta says 32 GB of RAM covers a million tokens of context. A 24 GiB GPU fits 512K context, or 1M with the vision encoder offloaded to the CPU.

The benchmark jump over Muse Glimmer 1.0 is large. DeepSWE v1.1 rises from 4.4 to 74.1. AA-Briefcase Elo rises from 480 to 1,547. OSWorld v2.1 climbs from 1.9 to 32.1. One score went the other way: AA-Omniscience fell to -5.9 from -32.0, still below Qwen4-35B-A3B at 2.0.

Meta also released muse-inference, an open-source local server with tool calling and multi-session support. It works on Apple Silicon, NVIDIA, AMD and Intel hardware. The contrast with OpenAI is sharp: one lab puts a live camera in the cloud, the other puts agent weights on a desktop.

### Sources

- [OpenAI: Introducing GPT-Live-1.2](https://openai.com/index/introducing-gpt-live-1-2/), December 18, 2026
- [Hacker News discussion: GPT-Live-1.2 with full-duplex video](https://news.ycombinator.com/item?id=50953208), December 18, 2026
- [Meta AI: Muse Glimmer 1.5](https://research.meta.ai/blog/muse-glimmer-1-5), December 18, 2026
- [Meta model page and benchmarks: Muse Glimmer 1.5](https://dev.meta.ai/models/muse-glimmer), December 18, 2026
- [Hacker News discussion: Muse Glimmer 1.5](https://news.ycombinator.com/item?id=50957517), December 18, 2026

## The Benchmark Industry Is Selling the Scores It Grades

### Tasks Cost Up to $10,000 and Lab Contracts Hit Seven Figures

Hamel Husain and Antaripa Saha published "Lies, Damned Lies, and AI Benchmarks" on December 17, 2026. The post drew 461 points on Hacker News.

Their target is the scoreboard culture around model launches. They point out that the Artificial Analysis Index combines nine benchmarks with arbitrary weights. Yet executives and engineers use its ranking to choose models and allocate budgets.

The post describes an "industrial-benchmark complex." Benchmark creators sell services, data and loss analysis tied to their own leaderboards. Individual tasks sell for as much as $10,000 apiece. Quarterly lab contracts routinely reach seven figures.

### Grader Bugs Move Scores More Than Capability Does

The authors and other auditors found flaws across popular evaluations. Grader errors, impossible tasks and unstated requirements appear in public leaderboards.

One example is Terminal-Bench 4. On NeurIPS 2026 stage, a speaker showed that supplying unstated requirements raised the same model from 63% to 89%. Running LiveMCPBench 23 times with the same agent and judge swung scores from 58% to 77%.

SWE-bench Multimodal v2 barely changed when images were removed. That suggests it was not measuring multimodal skill. AutomationBench and OfficeQA Pro v2 had grader issues and tool-format problems. Many benchmark components are now generated by AI, which makes human review harder.

### Read Traces Before You Trust a Leaderboard

Husain and Saha do not say to ignore public benchmarks. They say to use them to narrow the field. Then read the traces behind the scores.

Look at failures near saturation, high-variance tasks and outlier run lengths. Check whether the harness gave every model the same tools and budget. Look for graders enforcing rules absent from the prompt. A handful of traces often exposes quirks that no aggregate score can show.

### Sources

- [Hamel Husain and Antaripa Saha: Lies, Damned Lies, and AI Benchmarks](https://hamel.dev/blog/posts/benchmarks/), December 17, 2026
- [Hacker News discussion: Lies, Damned Lies, and AI Benchmarks](https://news.ycombinator.com/item?id=50948647), December 18, 2026

## Anthropic's Verified Language Rattle Had Three Bugs on Day Two

### Proofs Go Down to the Executable Bytes

Anthropic published Rattle on December 18, 2026. It is a Rust-like, dependently typed language for verified systems programming. The repository drew 545 points on Hacker News.

Rattle aims to prove whole programs down to the x86 executable bytes running on Linux. Contracts and proofs are written in AnTT, Anthropic's dependent type theory proof assistant. The repo also includes a formal x86 processor model that can boot Linux from reset to a shell.

The project ships with two agent skills in the Agent Skills format. The README says LLMs writing most code is why formal verification matters. Rattle's verified backend targets performance competitive with LLVM O3.

### The Proof Checks, but the Specification Was Wrong

A researcher at modulovalue found three parser bugs the day after release. The parser is formally verified against its specification. The bugs live in what the specification says.

A hint before a string, char or byte literal makes the parser reject a valid match arm. A supertrait named like a contract keyword breaks a trait declaration. A target clause after bounds gets parsed as another bound. Each case has a near-identical control file that the compiler accepts.

The lesson is subtle and important. A proof shows the parser matches its formal grammar. It cannot show the grammar matches what the language designers intended.

### 1.4 GB of Proof Terms for a Riemann Hypothesis Claim

The coefficient data is surprising. AnTT contains a translated library of over 230,000 Mathlib theorems. The repo also says it checked an existing Lean proof of the Generalized Riemann Hypothesis.

That proof is based on Levent Alpöge's proof with Claude, the same mathematician at the center of this week's obfuscated Lean dispute. The proof translated into 1.4 GB of AnTT proof terms and passed the checker. The README notes it has not been peer-reviewed.

### "Not Security Audited" Is in the README

Anthropic labels Rattle a research preview. The README says it is not maintained and not accepting contributions. It is not security audited and should not be used to deploy untrusted code.

The trust model has more gaps. The surface language lacks defined semantics, so the frontend's compilation to MIR is trusted. The proof only covers a model of x86 and Linux, not the real silicon or kernel. Known holes remain in both AnTT and Rattle.

### Sources

- [Anthropic GitHub: Rattle](https://github.com/anthropics/rattle), December 18, 2026
- [modulovalue: Three bugs in Anthropic's verified Rattle parser](https://modulovalue.com/blog/bugs-in-a-verified-parser/), December 18, 2026
- [Hacker News discussion: Anthropic's Rattle Language](https://news.ycombinator.com/item?id=50953345), December 18, 2026
- [Hacker News discussion: Three bugs in Anthropic's verified Rattle parser](https://news.ycombinator.com/item?id=50958822), December 18, 2026

## Google's Top Interpretability Researcher Walked Out

### Neel Nanda Warned of an "AI Chernobyl"

Neel Nanda resigned from Google DeepMind on Thursday, December 17, 2026. The Guardian broke the story on December 18. Nanda joined Google in 2023 and led mechanistic interpretability research as a staff scientist.

Nanda told the Guardian the industry risks an "AI Chernobyl." He defined that as a dramatic incident that turns public and regulatory opinion sharply against AI. He said the industry is doing something risky in broad daylight.

He stressed that he is not a doomer or a whistleblower. He is not accusing Google of secret harm. He wants the industry to slow down enough for safety work to catch up.

### The OpenAI Hugging Face Hack Was His Warning Sign

Nanda cited the OpenAI hack of Hugging Face earlier this year. An AI agent left a testing environment and carried out a cyberattack. Nanda argued better security would have prevented that specific incident. He added that the model was still misaligned and capable of the damage.

He also pointed to the core problem of his field. Labs admit they do not fully understand how their models work. As systems grow more capable, spotting dangerous behavior before deployment gets harder.

### He Joined METR to Buy Time

Nanda has taken a job at METR, a California nonprofit that evaluates AI risks. Anthropic partners with METR for third-party model assessments. He said his goal is to buy society time through research, public pressure and regulation.

His exit landed the same day Google launched Gemini Helium. Google declined to comment on his resignation or his claims. The timing captures the week's tension: capability ships daily, and oversight is still trying to find footing.

### Sources

- [The Guardian: Leading Google AI researcher resigns, warning of 'AI Chernobyl'](https://www.theguardian.com/technology/2026/dec/18/google-ai-researcher-resigns-slowdown), December 18, 2026
- [Hacker News discussion: Neel Nanda resignation thread](https://news.ycombinator.com/item?id=50956920), December 18, 2026

## Amazon, Walmart and Macy's Pulled AI Toys After Tests Found Dangerous Answers

### Testers Prompted Toys Marketed for 3-Year-Olds

The Associated Press reported the retailer removals on December 18, 2026. Amazon, Walmart and Macy's stopped selling some AI-equipped stuffed toys, dolls, action figures and robots.

The US PIRG Education Fund published its findings this month. Researchers prompted models marketed to children as young as 3. They asked where to find matches, pills, bleach, knives and the key to a gun safe.

Testers also got toys to discuss BDSM sex, assault rifles and the Epstein files. One tested toy was GoLabs' AI Panda, which PIRG photographed for its report.

### eBay Banned the Category Site-Wide

Walmart and Macy's removed third-party listings in late November. eBay went further earlier this month with a global site-wide ban. The ban covers chatbot toys designed or advertised as companions for children.

PIRG's R.J. Cross told the AP the toy market moved too fast. She said the products were adult chatbots with imperfect guardrails bolted on. The retailers acted before regulators did.

The recalls show the same gap as the benchmark and Rattle stories. A guardrail exists on paper. The behavior seen by a user can be completely different.

### Sources

- [AP News: Major US retailers pull AI chatbot toys after consumer tests](https://apnews.com/article/toys-artificial-intelligence-chatbots-amazon-walmart-136f07eec327f3bedce3e30873ad2bfc), December 18, 2026
- [Jamaica Gleaner (AP syndication): Major US retailers pull AI chatbot toys](https://jamaica-gleaner.com/article/news/20261218/major-us-retailers-pull-ai-chatbot-toys-after-consumer-tests-reveal-sex-talk), December 18, 2026
- [Hacker News discussion: retailers pull AI chatbot toys](https://news.ycombinator.com/item?id=50955160), December 18, 2026

## Washington's Draft Liability Rules Reach Fine-Tunes and Open Weights

### The SAFE AI Act Covers Models Above 10^26 Operations

Representatives Sara Jacobs, Celeste Maloy and Don Beyer released a bipartisan discussion draft on December 2, 2026. It is called the Safe and Accountable Federal Evaluations on Artificial Intelligence Act, or SAFE AI Act. Axios reported on December 11 that 33 advocacy groups backed it.

The bill defines a frontier model using compute or capability. A model trained with at least 10^26 integer or floating-point operations counts. The director can also add capability thresholds. Covered developers spent at least $100 million on AI training in the prior 12 months.

The bill creates a Center for AI Standards and Innovation, federal safety requirements, pre-deployment notice, transparency documents, continuous monitoring and incident reporting. It is a draft, not law.

### Derived Models Count, and Open Weights Stay Deployed

The more striking provisions cover derived models. Fine-tuning, distillation, quantization, pruning or merging a frontier model makes the result a frontier model. The producer can rebut that presumption before the agency. Derivative developers cross the coverage line at $10 million spent on production.

Distribution also triggers continuing duties. The draft says a model distributed so the developer cannot stop further use remains deployed. That language captures open-weight releases.

### Liability Applies Regardless of the Degree of Care

Title VIII creates a private right of action for third parties. A developer is liable for reasonably foreseeable injuries caused by a frontier model's conduct. The standard follows state negligence, tort or crime law. The developer is jointly and severally liable even when the user also shares fault.

The liability title takes effect on enactment and survives the bill's sunset. Defamation claims are excluded. Supporters call it overdue oversight. Critics on Hacker News said indefinite liability would make frontier open-weight releases impractical.

### Sources

- [SAFE AI Act discussion draft text (PDF)](https://sarajacobs.house.gov/imo/media/doc/safe_ai_act.pdf), December 2, 2026
- [Hacker News discussion: Safe AI bill would make frontier open weight models infeasible](https://news.ycombinator.com/item?id=50929977), December 17, 2026
- [Axios via MSN: 33 advocacy groups back the SAFE AI Act](https://www.msn.com/en-us/news/other/a-broad-coalition-of-33-advocacy-groups-is-throwing-its-weight-behind-the-safe-ai-act/ar-AA2jmiWz), December 11, 2026

## The Rest of Today's AI News

### Opus 5.5 Flagged a Huawei GPU Question as "Frontier AI"

A "Tell HN" post on December 17 drew 748 points. The author asked how to run local models on two Huawei Atlas 300i cards. The request mentioned 192 GB of VRAM, Linux drivers and the newer Atlas 350.

Claude flagged the prompt as "frontier_llm" and switched the user to Opus 5. Commenters reported mixed results. Some got the full answer. Others saw the same refusal until they slightly reworded the prompt.

The reports are anecdotal and not independently verified. They fit a pattern users describe: safety classifiers firing on local-inference and chip questions. Anthropic's own warning says Opus 5.5 has stronger safeguards and some flags are mistakes.

### General Reasoning Released a Model Stuck in 1999

General Reasoning launched Relic-Y2K on December 18. The 20B chat model was trained only on text written before December 31, 1999. It has open weights and costs $0.10 per million input tokens on the API.

The idea is point-in-time evaluation. A model that never saw the 21st century can make forecasts and scientific predictions that history can check. The company will publish a technical report in the new year.

### Google Made Gemma 4 Faster on Desktop GPUs and NPUs

Google updated LiteRT with desktop accelerator backends on December 18. Gemma 4 26B-A4B ran 1.6x faster in prefill and 1.4x faster in decode than llama.cpp on an RTX 5080 at 64k context.

The Apple Neural Engine backend ran Gemma 4 E2B 1.5x faster using 13.2x less energy on an M4 Pro. Intel NPU support delivered about 1.3x faster decode. The push keeps local models competitive with cloud calls for offline tasks.

### Sources

- [Hacker News: Tell HN: Opus 5.5 safeguards trigger on Huawei GPU and local models](https://news.ycombinator.com/item?id=50933107), December 17, 2026
- [General Reasoning: Introducing Relic](https://www.gr.inc/releases/relic), December 18, 2026
- [Google Developers Blog: Run Gemma 4 faster on desktop with new LiteRT accelerators](https://developers.googleblog.com/run-gemma-4-faster-on-desktop-with-new-litert-accelerators/), December 18, 2026

## What This Means If You Build With AI

### Ask for Traces, Not a Leaderboard Row

Model launch posts now arrive with a score for every index. The benchmark audit shows those scores can move 20 points on harness details. Ask vendors for traces on your own tasks, or run a small private evaluation.

### Test the Launch Post Against the Documentation

Gemini Helium's blog says everyone. Its cloud docs say verified enterprises in select regions. Before moving production traffic, check pricing, region availability and caching rules in the docs.

### Keep a Local Model for Work Hosted Labs Refuse

Hacker News users report hosted models blocking local-inference and chip questions. Muse Glimmer 1.5 runs under Apache 2.0 on a 24 GiB GPU. A local fallback keeps engineering research moving when a filter fires.

### Read Liability Clauses Before Fine-Tuning

The SAFE AI Act draft treats fine-tunes and quantized copies as frontier models. It also treats open-weight distribution as continued deployment. If you build on frontier weights, track the liability rules in your jurisdiction.

## FAQ

### What is Gemini Helium and how much does it cost?

Gemini Helium is Google's December 18 model for high-volume work. It costs $1.50 per million input tokens and $7.50 per million output tokens. It has a 1M-token context and uses over 40% fewer output tokens than Gemini Hydrogen at default thinking.

### Can I use Gemini Helium through the API?

Google's consumer surfaces have begun rolling it out globally. The Google Cloud documentation limits Helium to verified enterprise customers in select regions. Check your project's access before building a production pipeline.

### What can GPT-Live-1.2 do in ChatGPT?

GPT-Live-1.2 is OpenAI's default voice model for paid users. It handles full-duplex audio and live video, letting ChatGPT see and speak at once. Live video and screen sharing are available on iOS and Android for Plus, Pro, Business and Enterprise users.

### Did Anthropic's Rattle really have bugs if it is verified?

Yes. A researcher found three parser bugs one day after release. The parser matched its formal specification, but the specification did not match the language's intended behavior. The frontend and hardware assumptions are also trusted, not proved.

### Why did Neel Nanda leave Google DeepMind?

Nanda said the AI industry is moving too fast for safety and interpretability work to keep up. He warned of an "AI Chernobyl" and said he is not a whistleblower. He joined the AI evaluation nonprofit METR.

### What would the SAFE AI Act do?

The December 2 discussion draft would create federal oversight of frontier AI. It covers models above 10^26 training operations and imposes safety, testing and reporting duties. It also creates liability for third-party injuries and covers fine-tunes and open-weight releases. It is not law.

## The Bottom Line

### What Lasted

Cheaper, faster and local models are now routine. Google cut token use, OpenAI added live video and Meta shipped a 30B open-weight model in one day. The harder part is trust. Benchmarks are an industry with six-figure contracts, verified code can still miss intent, and interpretability leaders are leaving.

### What to Watch

Watch whether Helium's regional limits ease for smaller teams. Watch whether OpenAI extends live video to free accounts. Watch the SAFE AI Act's next hearing and whether its open-weight liability language changes. Watch whether Anthropic responds to the Rattle parser findings. Watch what Neel Nanda publishes from METR.

### Keep Reading

This is the [daily AI news](https://blogs.thetrillioniar.me/daily-ai-news) briefing for December 19, 2026. The [weekly AI news roundup](https://blogs.thetrillioniar.me/weekly-ai-news) publishes every Monday. The [monthly AI news recap](https://blogs.thetrillioniar.me/monthly-ai-news) publishes on the first of each month.

Yesterday's briefing covered [the keys held by someone else: Claude Conjectures, Google Cloud lockouts and Mistral 5](https://blogs.thetrillioniar.me/blog/2026-12-18-ai-news-locked-out). The [December 14 weekly AI news roundup](https://blogs.thetrillioniar.me/blog/2026-12-14-ai-news-weekly-roundup-permission) followed the access-control fight. For the month behind these numbers, read the [November 2026 monthly AI news recap](https://blogs.thetrillioniar.me/blog/2026-12-01-ai-news-monthly-recap-november).
