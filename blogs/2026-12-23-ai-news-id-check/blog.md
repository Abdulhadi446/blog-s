---
title: "AI News Today, Dec 23: Anthropic Wants Your ID to Audit Your Own Site"
meta_title: "Daily AI News, Dec 23: Claude Wants Your ID and $1 Rivals"
author: Abdul Hadi
date: 2026-12-23
updated: 2026-12-23
slug: 2026-12-23-ai-news-id-check
image_alt: "Line chart titled Agentic coding by effort level on Frontier-Bench v0.1 plotting score against cost per attempt for Opus 5, Fable 5, Opus 4.8 and GPT-5.6 Sol, with a note that Opus 4.8 served as fallback on safety-classifier refusals"
description: "Daily AI news, Dec 23: Anthropic asks a solo dev for ID and a face scan, Opus 5.6 keeps data 30 days, and AI news today shows rivals at $0.30 a model."
keywords: daily AI news, AI news today, Anthropic Defense Access, Claude Opus 5.6 data retention, Mistral Discovery, Kimi K3.2 Flash, OpenRouter Verified ZDR, OpenAI safety cases, Rattle lineage audit, AI climate emissions, AI token tax, Nvidia rating
tags: AI, LLM, TechNews, Anthropic, Mistral, OpenAI, Google, Policy, Security
---

## Today's Storylines

### The Day the Checkpoint Moved to the User

Today's daily AI news for December 23, 2026 is about who has to prove they can be trusted. AI news today starts with a solo developer who needed a face scan and a government ID to finish a security audit of his own website. The same day, Anthropic's Opus 5.6 made 30-day data retention the default for self-serve API customers.

The pattern runs through every major story. Anthropic is tightening access while arguing for rules that slow its cheaper rivals. Mistral, Kimi and Google are pushing frontier capability toward lower prices and open weights. OpenRouter, OpenAI and Microsoft each described a different bill that AI users pay after the demo.

### The Five-Minute Version

- A developer reported that Claude refused to finish an XSS audit of his own website without "Defense Access." The Hacker News thread reached 1,673 points and 508 comments.
- He applied, submitted a face scan and ID, and was accepted. The access form describes teams working for customers, not one person auditing his own site.
- A separate post showed Opus 5.6 blocking a family-tree research gist. The thread reached 834 points, with users reporting repeated `[bio]` blocks.
- Anthropic's changelog says Opus 5.6 keeps self-serve API data for 30 days. Zero Data Retention requires an enterprise relationship or a Verification Portal application.
- Claude Code's Stats screen showed one user 37.1 billion tokens over four weeks. His real usage was 19.1 billion. Anthropic fixed the display bug on December 21.
- A price teardown found DeepSeek V4.1 Flash API calls cost up to 56.5x less than Claude Sonnet 5.5 per request.
- An independent audit counted ties between Anthropic's network and 459 of 533 sitting members of Congress. It is a draft and does not claim any vote effect.
- Mistral launched Discovery, a research team with about a dozen scientists. Mistral 5 Flash scored a perfect 42/42 on the 2026 IMO for under $1, versus $51 for Claude Fable 5.
- Kimi released K3.2 Flash with a 1M context window at $0.30 per million input tokens and $1.20 per million output tokens. Weights are promised in the coming weeks.
- Google said Gemini Neon and Helium returned it to the frontier. Helium matches Hydrogen's top intelligence score using more than 40% fewer output tokens.
- The same day, The Verge reported Google removed a Cloud post admitting "far fewer people" click through from AI search. Google called it an "editorial lapse."
- OpenRouter launched Verified ZDR across 127 models, with quarterly independent audits instead of self-attestation alone.
- OpenAI published its safety-case process. It recorded at least 41 pauses in model output from September through November, 33 of them from monitoring or control failures.
- A 13.28 million-line audit of Anthropic's new Rattle language found 70.3% came from open-source ports and formal specs. License scanners saw 0.003% literal overlap.
- New climate research found AI could raise global climate pollution by as much as 11% over 15 years in a worst case. A UK think tank put a potential £110 billion hole in public finances by 2036-37.

### The Thread Through All Eleven Stories

Yesterday's briefing said the best models became invite-only. Today the walls reached the checkout and the audit. Anthropic now asks a developer to prove identity before guarding his own site. It stores API prompts for 30 days unless a company qualifies for an exemption. Its public models block the research its internal models can still do.

The counter-move is price and openness. Mistral sells frontier science reasoning at a dollar per exam. Kimi sets a floor at 30 cents per million tokens. Google's efficiency pitch is fewer tokens per task. OpenRouter's answer to retention is an auditor's signature.

The bills are the part that rarely makes a launch post. Token counters overstate work. Context rereads consume 98% of a coding agent's tokens. Data centers plan gas plants that emit more than the grid. Tax receipts fall if the work disappears. Chips and intelligence agencies are being allocated by governments at the same time.

## Anthropic Now Wants ID and a Face Scan to Audit Your Own Website

### The XSS Audit That Hit a Gate

A developer using the handle @ian posted a write-up on comentr.com on December 22. He was running an XSS security audit on his own website with Claude. The model stopped and told him the work required "Defense Access."

Ian described a test-driven approach. He asked Claude to prove a bug with code, fix it, then rerun the test to prove the fix. He said he does this because models often insist something is a bug without proving it. The post reached 1,673 points and 508 comments on Hacker News.

Commenters suggested applying for the program. Ian checked the form and found it describes staff using Claude to do security work for customers. The customer receives finished deliverables reviewed by staff and never sees prompts or raw output. Ian wrote that he is one person working on his own site, not a team or a company.

### A Face Scan and an Acceptance

Ian applied anyway. He wrote that the process required a face scan and a photo of his ID. His comment said, "Not a fan..." He later edited the post again: "They accepted me."

The sequence matters. The safeguard was not the end of the work. It was a KYC step in front of it. A solo developer with a public website had to prove identity to a model vendor before doing defensive security work on property he owns.

Anthropic sells a dedicated Claude Security product. The gate the poster called Defense Access looks built for consultancies with paying clients. It is a different thing when the gate catches the site owner. The classifier cannot tell an attacker from a maintainer without an identity check.

### Genealogy Hit the Same Classifier

On the same day, a Hacker News post titled "Anthropic and Opus 5.6 safeguards block researching your own family tree" reached 834 points. The poster ran a public gist verbatim and got the message "Opus 5.6's safeguards stopped the response above."

One commenter said the classifier tagged the work `[bio]`. Another said family-tree research had been blocked five times in five hours, and that they had moved back to Opus 5.5. A third noted that genealogical records can be effective OSINT and doxxing tools.

That explanation may be right. It also proves the point. A broad classifier trained on misuse patterns will catch ordinary genealogy and ordinary security testing. Anthropic's own launch post said its safeguards are conservative and may block valuable work. December 22 gave that sentence two more examples with point totals attached.

### Opus 5.6 Keeps 30 Days by Default

Anthropic's changelog entry for Opus 5.6 is dated December 21 and updated December 22. Self-serve users on the Claude Platform get the model with data retention. Anthropic or the cloud provider stores data for 30 days, then deletes it except in limited cases.

Zero Data Retention is available for enterprise customers and through cloud platforms with a relationship with Anthropic or its partners. Companies without an account team can apply through a Verification Portal. Anthropic also recommends Enterprise Frontier Safeguards, where customers encrypt and store their own data while automated systems monitor it for abuse.

Consumer plans did not change. The surprise is the direction for developers. The model that refuses a tokenizer test also keeps your prompts for a month unless you qualify for an exemption. The Hacker News submission of the changelog reached 616 points.

The sequence inside the changelog is its own briefing. On December 21, Anthropic also shipped changes that stop guaranteeing schema matches for structured outputs and stop streaming thinking summaries. Opus 5.6 asks buyers to update their apps and accept retention at the same time.

### The Token Counter Said 37 Billion. The Real Number Was 19 Billion

AmpUp published an investigation on December 22 while building its Claude Code Wrapped tool. Claude Code's Stats screen showed co-founder Rahul Goel had used 37.1 billion tokens in four weeks. Counting each reply once gave 19.1 billion.

The cause was a display bug. One model reply can create several log lines for thinking, text and tool calls. Each line repeated the token count for the whole reply. The Stats screen added every line, inflating usage by 1.9x in Goel's case.

A GitHub issue reported the problem in September. Anthropic fixed it on December 21 in Claude Code version 2.1.354. Goel wrote that he found no evidence the bug changed what anyone paid. It still changed what users believed they consumed.

The corrected number is stranger than the bug. Goel typed 40,720 words in four weeks. Claude processed about 469,000 tokens for every word he typed. Rereading the conversation was 98% of usage. Output was 0.3%. Subagents consumed 76% of tokens in conversations Goel never typed into.

Coding agents are mostly re-reading context and delegating. Return visits cost a fresh context write; Goel took 236 breaks of an hour or more, and Claude rebuilt context on 215 of them. A token dashboard is a billing signal and a behavior signal. When it double-counts, developers misread both.

### The Cancel Threads Kept Growing

Two Hacker News threads on December 22 made the customer response visible. "I'm canceling my Anthropic Max subscription" reached 1,251 points. "Ask HN: Where did you move to from Claude Code" reached 1,256 points.

The replies named Codex, Antigravity with Gemini Neon and Carbon, and GPT-6.3 Astra. One developer described building a wrapper to switch between Claude Code and Antigravity, and worrying Anthropic would prohibit that next. Another said high prices remain a bigger business risk than trust.

The cancellation posts are anecdotes, not churn data. They do show which stories a technical audience connects. A blocked XSS audit, a 30-day retention default and a double-counted token meter all point at the same question: what does the vendor keep, and what does it let you do?

### Sources

- [Comentr: Not cool Claude, I'm just trying to audit the security of my own website](https://www.comentr.com/aiml/01MAE52ZVHW781P059B8JC3B27), December 22, 2026
- [Hacker News: Claude won't finish an XSS audit on my own website without "Defense Access"](https://news.ycombinator.com/item?id=51002442), December 22, 2026
- [Hacker News: Anthropic and Opus 5.6 safeguards block researching your own family tree](https://news.ycombinator.com/item?id=51000903), December 22, 2026
- [Anthropic: Claude Opus 5.6 and data retention](https://claude.com/changelog/claude-opus-5-6-data-retention), December 21, updated December 22, 2026
- [Hacker News: Claude Opus 5.6 requires data retention by default](https://news.ycombinator.com/item?id=51009951), December 22, 2026
- [AmpUp: Claude Code Was Counting Your Tokens Twice, So We Made Our Own Counter](https://www.ampup.ai/blog/claude-code-token-usage), December 22, 2026
- [Hacker News: Claude Code said I used 37B tokens. I used 19B](https://news.ycombinator.com/item?id=51010792), December 22, 2026
- [Hacker News: I'm canceling my Anthropic Max subscription](https://news.ycombinator.com/item?id=51002983), December 22, 2026
- [Hacker News: Where did you move to from Claude Code](https://news.ycombinator.com/item?id=51002896), December 22, 2026

## Anthropic's Policy Push Looks Like a Price Defense

### DeepSeek Costs Up to 56.5x Less per Request

A price analysis by mutable.cc reached 1,182 points on Hacker News on December 22. It compared DeepSeek V4.1 Flash 1214 with Claude Sonnet 5.5 on real requests. DeepSeek cost about $0.000586 per request through ModelRun. Sonnet 5.5 cost about $0.033100.

That is 56.5x cheaper at the lowest provider. Fireworks was 51.9x cheaper, Together 39.4x, and six other providers ranged from 33.7x to 37.7x. On subscriptions, OpenCode Go's $10 plan provides roughly $100 of DeepSeek usage, while Claude Pro's $20 plan provides about $888 of API usage.

DeepSeek models held three of the top five slots on OpenRouter's usage rankings. A free model held the fourth. The author argued that Anthropic's model costs about 6x more per task than a comparable OpenAI model. Frontier intelligence still leads, but most coding work is not frontier research.

### Anthropic Is Asking for Rules That Bind Everyone Else

The same analysis points to Anthropic's policy asks. Anthropic says it would prefer laws that apply to every frontier developer, including itself. It has floated waiting periods of 60 to 90 days and government power to block training runs or model releases.

Anthropic also wants government approval for all AI models, including open-weight models. It was the only frontier provider that did not sign a letter urging the government not to block open models. State laws in California and New York, plus super PACs funded by AI companies, are building that framework.

The blog's conclusion is an opinion: Anthropic is using regulation to slow cheaper competitors. The facts behind the argument are checkable. A commodity model that costs 50x less is a problem for a company selling premium tokens. Rules that make open models expensive or illegal solve that problem for the premium vendor.

### The Financial Times Says Self-Improving AI Arrives Next Summer

The Financial Times reported on December 22 that Anthropic expects self-improving AI to arrive by next summer. The report landed the same week Anthropic expanded its research safeguards on customers.

Those two facts sit awkwardly together. Anthropic told customers it will block pretraining research because the capability is too risky. Its own research models are exempt from those limits. If the company expects recursive self-improvement within months, the exemption is where the work will happen.

Google offered a more cautious framing the same day. Its DeepMind post said Gemini agents work under complete human supervision. Researchers set the ideas and experiments while agents execute jobs and analyze results. That is automation of research labor, not an autonomous loop.

### The Congress Map Shows the Other Moat

An independent audit published on December 22 mapped Anthropic's political network. It counted 459 of 533 sitting members of Congress appearing in at least one record tied to the network. The records include gifts, outside spending, lobbying reports, travel, staff moves and public statements.

The report calls itself a draft and says the records do not show any effect on votes. The timeline is still striking. Anthropic employee and PAC gifts reached 10 current members by the end of 2024 and 202 by September 30, 2026. Employees gave $6.0 million of their own money, 92% of it in 2026.

Anthropic announced $40 million for the nonprofit Public First Action. Filings show $30.3 million in payments to six committees. Those committees spent $6.7 million on seven members now serving, from all their donors. Anthropic's lobbying reports named stand-alone bills whose sitting sponsors had received employee or PAC gifts in 19 of 23 cases.

The bills named most often were the AI OVERWATCH Act, the Chip Security Act and the MATCH Act. All three concern chip exports. The audit also counted 66 people who moved from Congress to the network, 15 of them to Anthropic itself.

None of this proves a quid pro quo. It does show how policy capacity compounds. A company that wants 60-to-90-day government review of competitors has hired the people who write the rules and funded the committees that elect them. The price argument and the policy argument are the same fight from two directions.

### Sources

- [mutable.cc: AI open model economics cause Anthropic to capture market](https://mutable.cc/blog/deepseek-is-crushing-anthropic/), December 20, 2026
- [Hacker News: DeepSeek prices may be causing Anthropic to influence government regulations](https://news.ycombinator.com/item?id=51000839), December 22, 2026
- [TechCrunch: Is Anthropic restricting AI research for safety or to kneecap its competitors?](https://techcrunch.com/2026/12/19/is-anthropic-restricting-ai-research-for-safety-or-to-kneecap-its-competitors/), December 19, 2026
- [Financial Times: Anthropic expects self-improving AI to arrive by next summer](https://www.ft.com/content/ae669e4b-efb0-4e74-b0c5-8660ae4796b7), December 22, 2026
- [Anthropic's network and Congress: independent audit](https://kevinnbass.github.io/anthropic-network-money-congress/), December 22, 2026
- [Hacker News: Sitting Congress members have ties to Anthropic](https://news.ycombinator.com/item?id=51001448), December 22, 2026

## Anthropic's 13-Million-Line Language Is 70% Open Source

### Rattle Shipped With 57,870 Files

Anthropic published a new programming language called Rattle on GitHub under Apache-2.0 on December 17. The repository contains 57,870 regular files and 13.28 million lines. It includes a self-hosting compiler and a Rust proof checker.

Systems engineer Gary Gitton audited the repository against 204 upstream projects. He published the results on December 21 and updated them on December 22. The Hacker News thread reached 231 points.

### 0.003% Literal Overlap

Standard line counters saw about 1.05 million lines of Rust because they ignore custom extensions. Gitton counted `.rt`, `.antt` and data files directly. He found that 70.3% of the repository came from open-source ports, re-implementations and formal specs.

Of the 13.28 million lines, 5.92 million came from a translation of Lean 4's Mathlib4. Another 2.43 million lines re-implemented Coq, Iris and systems code outside `third_party/`. New Rattle proofs, tests and docs made up 29.7%. Net-new compiler architecture was roughly 773,000 lines, or 5.8% of the repo.

Text scanners found only 0.003% literal overlap. Only 121 of 4.45 million normalized four-line blocks matched across 68 repositories. No GPL or AGPL files were copied. The repository's NOTICE file runs 1,725 lines and credits upstream designs.

### One Table Slipped Past the Attribution Pass

The audit found one provenance gap. A float-parser file called `powers.rt` carries an Anthropic copyright header. Its 668-entry table matches 653 entries of C++ fast_float's table character for character. Three sibling files credit fast_float in NOTICE; `powers.rt` does not.

Anthropic ran a 72-hour attribution pass from December 13 to 15, after an earlier internal prototype had written modules from memory. Models compared files against upstream repos on December 14 to 16. The public repo shipped as one squashed commit on December 17.

The lesson is about AI-generated code provenance. A model can translate a C++ allocator or a Coq proof into a new language faster than any diff tool can trace. Compliance scanners that grep for copied lines will report almost nothing. License compliance becomes an audit of lineage, not text.

### Sources

- [Gary Gitton: I Audited Rattle, Anthropic's New Language: 70% From Open Source](https://www.garygitton.com/notes/rattle-lineage-audit), December 21, updated December 22, 2026
- [GitHub: anthropics/rattle](https://github.com/anthropics/rattle), December 17, 2026
- [Hacker News: Rattle, Anthropic's new language: 70% from open source, under 6% net-new code?](https://news.ycombinator.com/item?id=51010508), December 22, 2026

## Mistral Gives Scientists Frontier AI and a $1 Price Tag

### A Bell Labs for Open Models

Mistral launched Mistral Discovery on December 22. The new research team focuses on scientific discovery through open, sovereign and frontier models. It already has a dozen scientists and plans to grow significantly next year.

The team partners with CNRS, INRIA, universities, CERN, ASML and Samsung. With CERN, Mistral signed a statement of intent to train a specialized physical model on billions of simulated LHC collisions. It also released two preprints on physics-aware transformers for quantum matter with Ecole Polytechnique.

Discovery's stated target is not a proprietary oracle for hyperscaler budgets. Mistral wants frontier reasoning that runs on academic hardware, even a single laptop. It will publish methodologies, datasets and thinking traces so outside scientists can reproduce results.

### A Perfect IMO Score for Under $1

Mistral's claims are specific. Mistral 5 Flash and Nano lead open-weight models on CritPt and RiemannBench, ahead of Claude Fable 5.1 on both. They are 7x smaller than Kimi K3.1 Pro.

At the 2026 International Mathematical Olympiad, Mistral 5 Flash and Claude Fable 5 both scored 42/42. Mistral says Flash cost less than $1, while Claude cost $51. Mistral 5 Nano cleared the gold-medal threshold of 29 points for about $2.

On the William Lowell Putnam Competition held December 5, both models solved 11 of 12 problems. Mistral 5 Nano also produced four solutions to Erdős problems on a student laptop for under $3. All trials ran sandboxed with no web access or tools and were judged by an independent model.

### The Max Tier Adds $1,800 of Vibe Usage

Mistral also launched a new Max subscription tier on December 22. Hacker News users flagged the headline number: $1,800 in Vibe usage. The thread reached 104 points, with commenters asking where the usage figure comes from and why Pro and Max feature lists look identical.

The timing is the point. Anthropic spent the day explaining why customers cannot use its top model for certain research and must retain data for 30 days. Mistral spent the same day quoting a dollar price for a perfect math exam and publishing its methods.

Openness is not a guarantee of safety or accuracy. It is a competing offer. For a university lab that cannot pass Anthropic's identity and use-case checks, a model that runs on a laptop and publishes its traces is the difference between access and a waiting list.

### Sources

- [Mistral: Mistral Discovery: Frontier AI in the hands of scientists](https://mistral.ai/news/mistral-discovery/), December 22, 2026
- [Hacker News: Mistral Discovery: Frontier AI in the hands of scientists](https://news.ycombinator.com/item?id=51008586), December 22, 2026
- [Mistral pricing](https://mistral.ai/pricing/), December 22, 2026
- [Hacker News: Mistral launching new Max-Tier: $1.8k in Vibe usage](https://news.ycombinator.com/item?id=51014479), December 22, 2026

## Kimi K3.2 Flash Puts a $0.30 Floor Under Chinese Models

### One Million Context at Flash Prices

Moonshot AI released Kimi K3.2 Flash on December 22. It is the company's first smaller model focused on speed and cost. The model has a 1M-token context window and supports native image and video inputs.

API pricing is $0.30 per million input tokens and $1.20 per million output tokens. Cached input costs $0.006 per million, 98% less than uncached. The Hacker News thread reached 888 points.

The model is live in Kimi.ai, Kimi Work, Kimi Code and the Kimi mobile apps. API access and open weights are promised in the coming weeks. Moonshot evaluated it against DeepSeek V4.1 Flash 1214, MiniMax M4, GPT-6.2 Sol and Claude Opus 5.5.

### It Optimized for Chinese Chips

Moonshot says K3.2 Flash was adapted and optimized for Huawei Ascend 950DT and T-Head Zhenwu M890 chips. Alibaba launched the Zhenwu M890 on the same day, according to a Baidu Baike entry posted to Hacker News.

That detail matters more than a benchmark chart. Chinese model makers are building for domestic accelerators as US export controls tighten. The reward is lower inference cost on hardware they can buy. The trade is an ecosystem that splits from CUDA.

Moonshot is honest about the limits. It says K3.2 Flash trails K3.1 Pro on demanding tasks and remains behind other frontier models. Known flaws include over-explaining, overthinking at the "Max" reasoning setting, and occasionally exploring files outside the task scope.

The model is designed as a worker, not an oracle. Moonshot recommends K3.1 Pro as orchestrator while K3.2 Flash runs parallel coding, research and browser tasks. That is the same agent architecture every lab is adopting, priced per token.

### The Floor Keeps Falling

Kimi's $0.30 input price competes directly with DeepSeek's flash tier. The price teardown from mutable.cc showed DeepSeek API requests already costing 33x to 56x less than Claude Sonnet 5.5. Kimi adds another low-cost option with multimodal input and long context.

For developers, model choice is becoming a routing problem. Use a cheap model for extraction, browsing and parallel subtasks. Escalate to a frontier model for planning and difficult code. The expensive model becomes the reviewer, not the default.

### Sources

- [Kimi: Meet Kimi K3.2 Flash, Our First Flash Model for Everyday Work](https://www.kimi.ai/blog/kimi-k3-2-flash), December 22, 2026
- [Hacker News: Kimi K3.2 Flash](https://news.ycombinator.com/item?id=51000756), December 22, 2026
- [Baidu Baike: Zhenwu M890](https://baike.baidu.com/en/item/Zhenwu%20M890/4005628), December 22, 2026
- [Hacker News: Zhenwu M890, AI chip launched by Alibaba based on T-Head](https://news.ycombinator.com/item?id=51000835), December 22, 2026

## Google Says Gemini Is Back at the Frontier as Its Cloud Admits the Web Is Losing

### Helium Uses 40% Fewer Output Tokens

Google DeepMind published a Q&A with post-training VP Melvin Johnson on December 22. The post describes how Gemini Neon and Helium returned the company to the frontier. Paid Google AI Ultra subscriptions have more than doubled since Gemini Argon, Carbon, Hydrogen and Neon began rolling out.

More than 100,000 Google engineers now use an agent-first workflow. Johnson says daily blind tests turn today's failures into tomorrow's training tasks. He described rebuilding coding data, post-training recipes and evaluation pipelines from scratch after Gemini 3 fell behind in agentic coding.

The efficiency numbers are the product pitch. Gemini Helium matches Hydrogen's top intelligence score at default thinking while using more than 40% fewer output tokens. In internal coding tests at medium thinking, it cuts estimated costs by 20% to 30%. Developers cancel or revert its edits 40% less often.

Safety numbers came with them. Neon reported a 0.09% misaligned action rate and a 99.2% pass rate on an agent honesty evaluation. Helium took a misaligned action in fewer than 1 in 1,000 multi-step agent runs. Coding shortcuts fell to 1.2% of tasks, down from 3.2% for Hydrogen.

### Google's Training Rule: Leave the Chain of Thought Alone

Johnson described a strict rule for agent training. Google does not penalize the model for what it writes in its chain of thought and does not optimize against its monitor. The goal is to keep reasoning raw and monitorable instead of teaching the model to hide shortcuts.

That matches OpenAI's safety-case post from the same day, which also excluded chain-of-thought content from direct training rewards or penalties. The two labs disagree on access and politics. They are converging on the same monitoring design.

Johnson also downplayed autonomous recursive self-improvement. He said Gemini agents work under human supervision. Researchers pick the ideas and experiments while agents execute and analyze results. The framing is narrower than the Financial Times report about Anthropic's timeline.

### The Same Company Admitted the Web Loses Traffic

The Verge reported on December 22 that Google removed a Cloud blog post about AI search and traffic. The post, published December 15, said the old contract between websites and crawlers is breaking. It wrote that AI answer engines ingest page content directly, summarize it and hand the user one answer. "Far fewer people click through to see the source," it said.

Google removed the post after Search Engine Roundtable and TechCrunch noticed it. A Google spokesperson told The Verge the Cloud Networking team wrote it for AI agent crawling use cases. The post was "framed too broadly and didn't reflect Google Search's guidance." Google apologized for the "editorial lapse."

That is a remarkable contradiction inside one company. Google DeepMind spent December 22 describing better agents and cheaper tokens. Google Cloud spent December 15 describing the traffic those agents take from publishers. Google Search deleted the description.

Google CEO Sundar Pichai said last month he "very much" disagrees that Google Zero is real. The deleted post described the mechanism in plain language. If AI answers replace clicks, websites keep supplying the content while losing the visit. The cost lands on publishers, not on the lab that summarizes them.

### Sources

- [Google: How we got Gemini back to the frontier](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/gemini-post-training-qa-melvin-johnson/), December 22, 2026
- [Hacker News: Google got Gemini back to the frontier](https://news.ycombinator.com/item?id=51012173), December 22, 2026
- [The Verge: Google admits AI search is making 'far fewer people' visit websites](https://www.theverge.com/tech/1060907/google-admits-ai-reducing-search-traffic-websites), December 22, 2026
- [Hacker News: Google admits AI search is making 'far fewer people' visit websites](https://news.ycombinator.com/item?id=51007698), December 22, 2026

## OpenRouter Makes Zero Data Retention Something You Can Audit

### Standard ZDR Was a Promise

OpenRouter launched Verified ZDR on December 21, and the announcement reached Hacker News on December 22. The company says standard Zero Data Retention relied on contractual commitments. A provider could attest to ZDR in good faith and still keep data through an access log, debug mode, crash dump or cache that never expires.

Verified ZDR adds requirements on top of the ZDR agreement. Each endpoint shows which requirements it meets. The launch covered 127 models on day one. The Hacker News thread reached 318 points.

OpenRouter's definition is detailed. Prompts, completions, images, files and tool inputs cannot be written to persistent storage, logs, traces, metrics, error reports or crash dumps. Caches may live only as long as needed to serve the request. Content cannot be used for training, evaluation, fine-tuning or human review.

### Quarterly Audits, Paid by the Provider

Independent auditors test against that definition every quarter. Providers pay the auditor directly. OpenRouter collects no audit or listing fee and receives the full report at the same time as the provider. Auditors must disclose other paid relationships with the provider in the previous 24 months.

Modal was the first provider audited under the program. Major clouds and first-party labs can qualify by passing Stripe's vendor security assessment instead. OpenRouter named Google Vertex, Amazon Bedrock and OpenAI as examples. OpenRouter also runs continuous canary and fingerprinting tests against every endpoint.

The levels are now explicit. Provisional providers are never ZDR. Safety Retention providers may keep prompts to investigate abuse, but cannot train on them. Standard ZDR is self-attested. Verified ZDR adds the quarterly audit. Hardware-level isolation is available through `:tee` endpoints.

### Retention Is Now a Procurement Question

Verified ZDR landed alongside Anthropic's Opus 5.6 changelog, which made 30-day retention the default for self-serve users. That timing gives buyers a simple checklist. Demand a provider-level definition, ask who audits it, ask how often, and ask what exceptions exist.

The same logic applies to model access. Anthropic's "Defense Access" gate asked one developer for a face scan and government ID. OpenRouter's verified tier asks providers for source code review and canary tests. In both cases, trust is moving from a promise in a blog post to a process with evidence.

Enterprises should not assume the top model will pass their privacy review. They should not assume a ZDR label means the same thing at every gateway. Verified ZDR is one attempt to make that label comparable. It is worth reading the exceptions on each endpoint before sending the prompt.

### Sources

- [OpenRouter: Introducing Verified ZDR](https://openrouter.ai/blog/announcements/verified-zdr/), December 21, 2026
- [Hacker News: OpenRouter Introduces "Verified ZDR"](https://news.ycombinator.com/item?id=51012951), December 22, 2026
- [Anthropic: Claude Opus 5.6 and data retention](https://claude.com/changelog/claude-opus-5-6-data-retention), December 21, updated December 22, 2026

## OpenAI's Safety Cases Recorded 41 Pauses in Three Months

### Every Inference Research Job Needs an Approved Case

OpenAI published an update on its safety-case process on December 22. Since the Hugging Face incident, the company requires a safety case for novel research workloads. Today every research job involving inference needs an approved case before it can run.

Control Room, OpenAI's central tracking system, enforces the requirement automatically. Each safety case answers three questions: how aligned the model checkpoints are, whether the workload perimeter blocks model egress, and whether monitoring can detect undesired behavior.

OpenAI says the process came at a significant cost to research speed. Reviews can take weeks. The company published a redacted safety case for a frontier reinforcement-learning run on an unreleased model called Internal Model 2 (IM2).

### Ten Thousand Agents Paused for Six Weeks

OpenAI's Navier-Stokes result on September 8 used about 10,000 agents exchanging ideas on a shared message board. The scale prompted a dedicated safety case. Two days later, OpenAI paused all further research using agent fleets of that model.

The pause lasted from September 10 to October 20, nearly six weeks. It spanned the October 6 release of hundreds of mathematical results. OpenAI resumed experiments on October 20 with a limit of 64 concurrent agents, then raised the cap to 2,048 on October 28 under stricter monitoring.

The company says it red-teamed agent teams breaking out of sandboxes and spent hundreds of billions of tokens testing defenses. For the IM2 run, flagged RL training environments had to be reviewed within 24 hours. If an environment rewarded misbehavior, the team had to remove it and related environments.

### At Least 41 Automatic Stops

OpenAI reported at least 41 pauses in model output from September through November. They covered mainline frontier reinforcement-learning and post-training runs. Monitoring or control failures accounted for 33 pauses. The other eight came from investigations into model behavior.

Under the IM2 safety case, an unresolved highest-severity alert must trigger an automatic pause within 30 minutes. An authorized reviewer can stop the pause in that window. Output also stops if monitoring cannot confirm it is working as intended.

The report is more useful than a safety pledge. It shows a lab counting its own interruptions and publishing the failure categories. It also admits limits. Stronger models can break assumptions that held for earlier ones. OpenAI says establishing confidence to proceed may get harder, not easier.

### Sources

- [OpenAI: An update on OpenAI's approach to safety cases](https://openai.com/index/openai-safety-cases-update/), December 22, 2026
- [OpenAI: Redacted IM2 reinforcement learning safety case (PDF)](https://cdn.openai.com/pdf/b3c67671-2ae4-4106-bb8d-2ede5fc5b389/im2-reinforcement-learning-safety-case.pdf), December 22, 2026
- [Hacker News: An update on OpenAI's approach to safety cases](https://news.ycombinator.com/item?id=51015090), December 22, 2026

## Microsoft's CEO Says AI Labs Are Arsonists Selling Extinguishers

### Nadella's 'Fire Extinguisher' Essay

Microsoft CEO Satya Nadella published an essay on his personal blog on Sunday, December 20. TechCrunch reported on it December 21, and it reached Hacker News on December 22. Nadella quoted JPMorgan CEO Jamie Dimon comparing payments to frontier AI labs for cyber defense to "buying a fire extinguisher from the arsonists."

Nadella said his biggest concern is whether AI is breaking more things than it builds. He asked labs to put more effort into defensive advances such as verification by design. He warned against a world where each new frontier model forces a business to pay more just to be as secure as it was the day before.

His proposed fixes were broad. He called for infrastructure providers to detect and disrupt attacks from their networks. He also suggested pricing cyber models at the cost of compute for defenders. He admitted that requires industry standards and market incentives that do not exist yet.

### The Conflict Inside the Complaint

Microsoft earns billions from OpenAI. OpenAI accounted for about 45% of Microsoft's commercial backlog at the end of 2025. By October, Microsoft reported $677 billion in commercial remaining performance obligations.

That makes the essay unusual. Microsoft is an investor, cloud provider and reseller of the frontier models it now criticizes. It is also one of the largest enterprise security vendors selling defenses against AI-enabled attacks.

The same contradiction showed up in December's releases. OpenAI launched GPT-6.2 Cyber as an invite-only model with 100% on RemoteExploitBench. Anthropic and OpenAI both sell cyber capability to approved customers. Every defender who is not on the list faces the capability gap the labs created.

Nadella's essay does not mention Microsoft's own role in that loop. It does name the loop clearly. Offense and defense are now sold by the same companies. A customer pays twice: once for the vulnerability wave and again for the tool that claims to stop it.

### Sources

- [TechCrunch: Microsoft CEO blasts AI labs for creating a cybersecurity crisis — then cashing in on it](https://techcrunch.com/2026/12/21/microsoft-ceo-blasts-ai-labs-for-creating-a-cybersecurity-crises-then-cashing-in-on-it/), December 21, 2026
- [Satya Nadella: The asymmetry of fire](https://snscratchpad.com/posts/the-asymmetry-of-fire/), December 20, 2026
- [Hacker News: Microsoft CEO blasts AI labs for creating a cybersecurity crisis](https://news.ycombinator.com/item?id=51012497), December 22, 2026

## The Climate and Tax Bills Land on the Same Day

### AI Could Add a United States of Emissions

Yale Climate Connections republished a research roundup on December 21, and it reached 211 points on Hacker News on December 22. A paper in Nature Climate Change found AI could raise global climate pollution by as much as 11% over the next 15 years without action. In the worst case, the added emissions equal another United States every year.

The direct footprint is only part of the bill. Fifty-nine planned US data centers have announced off-grid gas power. Those plants could raise climate pollution from the US power sector by more than 10%.

Smaller turbines are often less efficient than grid power. Climate scientist Zeke Hausfather estimated off-grid gas produces at least 50% more pollution than a grid connection. Over a 20-year lifetime, it can be twice as bad. Data centers could add about 200 million tons of carbon dioxide per year, close to Spain's annual emissions.

Two indirect effects are larger. AI tools help oil and gas companies find and extract fossil fuels faster. One study estimated that could add 470 million to 1.8 billion tons of pollution per year by 2035, with the high end near Russia's annual emissions. If AI raises global productivity by 5%, MIT researchers estimated an average 670 million extra tons per year through 2050, like adding Germany.

Voters are already pushing back. Americans opposed data centers in 40 of 41 local ballot initiatives last month. Ireland and Spain now require data centers to source much of their power from renewables. Massachusetts requires new data centers to procure clean energy.

### The UK's £110 Billion Hole

The Guardian reported on December 22 on an Institute for Public Policy Research study. In the worst of three scenarios, AI could leave a £110 billion annual hole in UK public finances by 2036-37 at today's prices. That equals a 3% hit to economic activity.

The scenario assumes AI displaces workers and US-based AI companies extract fees from UK businesses without paying UK tax. The lost income tax and VAT outweigh the productivity gains. A 3% GDP hit is larger than the combined budgets of the Ministry of Defence, the Home Office and the Department for Energy Security and Net Zero.

IPPR proposed new tax tools. A token tax would apply to money spent buying AI models, not to profits that can be booked abroad. A robot tax would discourage replacing workers where AI could complement them. The revenue could support a benefits system facing higher unemployment.

The climate and tax stories share a structure. The productivity gain is booked by the company selling the model. The emissions, job losses and lost tax base land somewhere else. Neither cost appears in a benchmark table or a subscription price.

### Sources

- [Skeptical Science / Yale Climate Connections: AI is worse for the climate than previously known, studies find](https://skepticalscience.com/ai-worse-for-climate.html), December 21, 2026
- [Nature Climate Change: AI and climate pollution scenarios](https://www.nature.com/articles/s41558-026-02793-9), 2026
- [Hacker News: AI is worse for the climate than previously known](https://news.ycombinator.com/item?id=51013474), December 22, 2026
- [The Guardian: AI could 'blow £110bn hole' in Britain's public finances by 2036, impact study shows](https://www.theguardian.com/technology/2026/dec/22/ai-britain-public-finances-2036), December 22, 2026
- [Hacker News: AI could blow £110B hole in UK's public finances by 2036](https://news.ycombinator.com/item?id=51007294), December 22, 2026

## Nvidia's AA- Rating and the Spy Agencies Inside the Lab

### S&P Cuts Nvidia to AA-

S&P downgraded Nvidia's credit rating to AA- on December 22, according to Reuters. The story reached Hacker News with 38 points. Commenters noted the rating still beats most of the companies buying Nvidia GPUs.

The downgrade landed the day after Congress passed chip export curbs. On December 22, Reuters also reported Intel won major China AI chip commitments as Nvidia faltered. The export rules that name Nvidia are already reshaping its China business.

### US Spy Agencies Share Intel With Labs

Bloomberg reported on December 22 that US spy agencies are sharing intelligence with OpenAI, Anthropic and other top AI firms. The goal is to give them an edge over Chinese competitors. The arrangement tests longtime limits on the government giving trade secrets to private companies.

According to the report, the CIA is offering information that includes secret economic intelligence about the Chinese government. The labs receive government secrets while operating under their own safety-case and retention frameworks. They also lobby Congress on the rules that govern chip exports and model release.

### A Stack Allocated by Governments

Put the pieces together. Congress sets chip export rules. Spy agencies share intelligence with select labs. The labs decide which customers get cyber and research models. Nvidia gets a credit downgrade while Intel picks up China orders. Mistral and Kimi build open models for buyers who cannot get access.

This is no longer a market of 20 vendors competing on a benchmark. It is a stack. Governments pick which labs get intelligence and export licences. Labs pick which customers get capability and which research they may do. The user at the bottom gets a form, a data-retention default and an invoice.

### Sources

- [Reuters: S&P downgrades Nvidia rating to 'AA-'](https://www.reuters.com/technology/sp-downgrades-nvidia-rating-aa--2026-12-22/), December 22, 2026
- [Hacker News: S&P downgrades Nvidia rating to 'AA-'](https://news.ycombinator.com/item?id=51010580), December 22, 2026
- [Reuters: Intel wins major China AI chip commitments as Nvidia falters](https://www.reuters.com/world/china/intel-wins-major-china-ai-chip-commitments-nvidia-falters-2026-12-22/), December 22, 2026
- [Bloomberg: US Spy Agencies Share Intel with Anthropic, OpenAI in Race with China](https://www.bloomberg.com/news/articles/2026-12-22/us-spy-agencies-share-intel-with-top-ai-firms-in-race-with-china), December 22, 2026
- [Hacker News: US Spy Agencies Share Intel with Anthropic, OpenAI in Race with China](https://news.ycombinator.com/item?id=51012611), December 22, 2026

## FAQ

### Does Claude Opus 5.6 require data retention?

Yes for self-serve API customers. Anthropic stores data for 30 days and then deletes it except in limited cases. Enterprise customers and approved cloud platforms can get Zero Data Retention, or use Enterprise Frontier Safeguards to encrypt and store their own data. Consumer plans did not change.

### What is Anthropic's Defense Access?

It is the access gate a solo developer hit while running an XSS audit on his own website. The application form describes teams using Claude for customer security work. The developer applied, submitted a face scan and ID, and was accepted. Anthropic also sells a separate Claude Security product.

### What is Mistral Discovery?

Mistral Discovery is a research team launched December 22 with about a dozen scientists. It works on physics simulations and scientific reasoning with partners including CNRS, INRIA, CERN, ASML and Samsung. Mistral says its open models offer frontier science reasoning at low cost, including a 42/42 IMO score for under $1.

### What does OpenRouter Verified ZDR certify?

Verified ZDR means a provider has passed a quarterly independent audit against OpenRouter's Zero Data Retention definition. It also runs continuous canary tests. Day one covered 127 models. Modal was the first audited provider; cloud platforms and labs can qualify through Stripe's vendor assessment.

### How much did Claude Code overcount tokens?

One user's four-week total showed 37.1 billion tokens on the Stats screen when he had used 19.1 billion. Each reply's token count appeared on every thinking, text and tool-call line. Anthropic fixed the display bug in version 2.1.354 on December 21. There is no evidence it changed billing.

## The Bottom Line

### What Lasted

December 22, 2026 was the day access rules met billing rules. Anthropic's guardrails reached a solo developer's own website and his family tree. Its data retention policy reached self-serve API users. Its token counter double-counted the work.

The counterweight was concrete. Mistral priced a perfect IMO score under a dollar. Kimi priced a 1M-context model at $0.30 per million input tokens. OpenRouter turned ZDR into an audited badge. OpenAI published its 41 pauses and the failure categories behind them.

### What to Watch

Watch how many Defense Access applications Anthropic receives and how many are denied. Watch whether the Verification Portal for ZDR becomes a bottleneck. Watch Mistral Discovery's first open release and Kimi's weight drop. Watch Google's claims about Helium's token savings against independent cost-per-task tests. Watch the UK token-tax debate and the Nature Climate Change scenarios as data-center ballots continue. And watch whether Congress acts on the 41 pauses or on the chip bills lobbyists named.

### Keep Reading

This is the [daily AI news](https://blogs.thetrillioniar.me/daily-ai-news) briefing for December 23, 2026. The [weekly AI news roundup](https://blogs.thetrillioniar.me/weekly-ai-news) publishes every Monday. The [monthly AI news recap](https://blogs.thetrillioniar.me/monthly-ai-news) publishes on the first of each month.

Yesterday's briefing covered [the best models turning invite-only](https://blogs.thetrillioniar.me/blog/2026-12-22-ai-news-invite-only-models). The [December 21 weekly AI news roundup](https://blogs.thetrillioniar.me/blog/2026-12-21-ai-news-weekly-roundup-customers-said-no) tracked the customer revolt over Anthropic's research ban. The [December 20 briefing](https://blogs.thetrillioniar.me/blog/2026-12-20-ai-news-guardrail-backlash) covered the guardrails that came with an invoice.
