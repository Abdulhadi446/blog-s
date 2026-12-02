---
title: "AI News Dec 2: AI Cut the Price and Hid the Meter"
meta_title: "Daily AI News Dec 2: Cheap Models, Hidden AI Meters"
author: Abdul Hadi
date: 2026-12-02
updated: 2026-12-02
slug: 2026-12-02-ai-news-cheap-models-hidden-meters
image_alt: "Editorial card for Daily AI News Dec 2 with the headline AI Cut the Price and Hid the Meter, showing a 94 percent cut to Siri AI limits, a 4x quota multiplier, and a 55B open-weights model"
description: "Daily AI news for Dec 2: Amazon's 55B Ergo undercuts frontier models, Apple cuts Siri AI limits 94%, and Antigravity hides a 4x quota multiplier."
keywords: daily AI news, AI news today, Amazon Ergo, Trainium3SR, Siri AI limits, Antigravity quota, prompt cache costs, Nvidia chip smuggling
tags: AI, LLM, TechNews, Amazon, Apple, Security, Chips
---

## Today's Storylines

### The Price Fell and the Meter Moved

The daily AI news for December 2 is a story about two directions at once. Amazon shipped a 55-billion-parameter open-weights model that beats Claude Opus 5.5 on a public coding benchmark. In the same 24 hours, Apple cut Siri's daily AI allowance by up to 94%.

That is the AI news today. The sticker price of a token keeps falling. The number of tokens you are allowed to spend, and the way vendors count them, is getting stranger and less visible.

### The Twenty-Four-Hour Version

- Amazon released Ergo, a 55B open-weights model, plus Trainium3SR, a chip that pushes it to 2,200 output tokens per second.
- Apple cut Siri AI limits from 320 daily tokens to 20 for free and 50GB iCloud+ users, a 94% drop.
- Google's Antigravity CLI 1.5.17 charges exactly 4x Gemini quota for custom agents, with no release note.
- A 30-day billing study found 23.1% of Claude coding bills went to prompt caches that expired during coffee breaks.
- Anthropic suspended a paying customer for a week after a false distillation flag, then never answered the appeal.
- Federal prosecutors tied $974 million in diverted Nvidia chips to China across four cases.
- An AI-assisted attack on Canada's export control system stole at least 125,000 files.

### Why This Edition Follows the Meter

A price per million tokens is now the least useful number on a pricing page. What matters is quota multipliers, cache expiry timers, and trust-and-safety decisions made by a system with no appeals desk.

This edition follows the meter. For the week as a whole, read the [weekly AI news roundup](/weekly-ai-news). For longer trends, the [monthly AI news recap](/monthly-ai-news) covers the previous month. Every briefing since September sits in the [daily AI news](/daily-ai-news) archive.

## Amazon's 55B Ergo Beats Opus 5.5 on One Benchmark and Loses by 20 Points on Another

### What Amazon Shipped

Amazon's Frontier Model Research team released Ergo on December 1. It is a 55-billion-parameter agentic reasoning model published under the Amazon Ergo Open-Weights License.

The license is free of charge. You can run it, fine-tune it, modify it, redistribute it, and ship it in commercial products under an acceptable use policy. It is available today in Amazon Bedrock and Kiro.

Ergo ranks first among US open-weights models on all seven coding benchmarks Amazon reports. It lands second overall on DeepSWE with 74.2% pass@1.

### The Benchmark Where It Wins

On DeepSWE, Ergo scored 74.2. Claude Opus 5.5 scored 71.3. GPT-6 Astra scored 71.2. Kimi K3.1 Pro led at 77.9.

On AutomationBench-AA, Ergo scored 70.0 against Opus 5.5 at 69.5 and GPT-6 Astra at 68.5. Those are real wins against current frontier models.

A 55B model matching a frontier system on agentic coding is the headline. It is also the claim that travels furthest, because it is easy to repeat.

### The Benchmark Where It Loses Badly

Amazon's own held-out set tells a different story. On FMR-Bench, an internal AI software-engineering eval, Ergo scored 65.4.

Opus 5.5 scored 85.3. GPT-6 Astra scored 80.8. The previous-generation GPT-5.5 still scored 55.3, so Ergo beats last year's frontier and loses to this year's by about 20 points.

Terminal-Bench Science 0.1 is worse. Ergo scored 21.3 against GPT-6 Astra at 67.9. That is a threefold gap, printed in Amazon's own table.

None of this makes Ergo bad. It makes the "beats frontier" framing selective. The model is excellent for its size and price. It is not a frontier replacement.

### The Chip That Makes the Price Work

Ergo runs at more than 400 output tokens per second on Trainium3 alone. On Trainium3 plus the new SRAM-based Trainium3SR chip, it reaches up to 2,200 output tokens per second.

That is nearly 5x the standard speed. The trick is splitting inference: Trainium3 handles prefill, and the SRAM chip handles decode, where memory bandwidth normally caps token generation.

Amazon's custom silicon passed a $25 billion annual revenue run rate in Q2 2026. Trainium4 is due in 2027 and Amazon says it is beating its performance goals at 10x Trainium3 compute.

### The Trade Nobody Named

Open weights usually mean you can leave. Here, the weights are open and the speed is not.

The 2,200 tokens per second number exists on Amazon's integrated stack, with its network and its SDK. Self-host Ergo and you own the hardware bill and the optimization work.

That is a softer lock than closed weights. It is still a lock, and it moved from the model file to the rack.

### Sources

- [Introducing Amazon Ergo: A fast, cost-effective open-weights model](https://www.aboutamazon.com/amazon-ergo), Amazon, December 1, 2026
- [Amazon unveils Trainium3SR, a faster AI inference chip](https://www.aboutamazon.com/news/aws/aws-trainium3sr-ai-inference-chip), Amazon, December 1, 2026

## Apple Cut Siri's Daily AI Allowance by 94% and Nobody Can Budget With the New Number

### The New Limits

iOS 27.3 beta 2 cuts advanced Siri AI allowances sharply, according to metering data published by software researcher pdfu. Free users and 50GB iCloud+ subscribers drop from 320 daily tokens to 20.

That is a 94% reduction. A user with three devices and a 2TB iCloud+ plan had 960 tokens across their hardware under iOS 27.2. Under 27.3 they get 140, an 85% decrease.

Image generation and photo editing get 10 daily tokens. The Apple Foundation Models Cloud action in Shortcuts gets 5.

### Why "Token" Is the Wrong Word

Apple meters usage every time Siri calls Private Cloud Compute. One conversational prompt does not always equal one token.

A complex, multi-step request can consume several tokens at once. A user cannot see that cost before asking, and Apple does not publish hard token numbers in its support documentation.

Twenty tokens a day is not a budget a person can plan around. It is a number that exists mainly to be enforced.

### Who Pays More and Who Gets Nothing

Apple's support pages describe iCloud+ tiers that expand AI limits: 2x at 200GB, 5x at 2TB, 10x at 6TB, and 20x at 12TB. Allowances reset at midnight local time and never roll over.

Expanded AI limits are not available in the EU, the United Kingdom, Brazil, or South Korea. Paying for 12TB of storage there does not buy the extra AI allowance at all.

Basic on-device Siri stays unlimited. Timers, weather, and simple messages are unaffected.

### The Contradiction in the Upgrade Pitch

iCloud+ was sold as storage. It quietly became the AI tier. Now the AI part of that tier is shrinking in the same release that raises the price of everything else.

A customer who upgraded for storage gets a worse AI product. A customer who upgraded for AI gets 20 tokens and a shared pool.

The tighter quotas are live in the US, Japan, and Hong Kong and are expected to ship broadly with iOS 27.3 this month.

### Sources

- [Apple slashes Siri AI daily limits by up to 94 percent in iOS 27.3, even for iCloud+ subscribers](https://macdailynews.com/2026/12/01/apple-slashes-siri-ai-daily-limits-by-up-to-94-percent-in-ios-27-3-even-for-icloud-subscribers/), MacDailyNews, December 1, 2026
- [iOS 27.3 Cuts Siri AI Daily Usage Limits by Up to 94%](https://www.macobserver.com/news/ios-27-3-cuts-siri-ai-daily-usage-limits-by-up-to-94-even-with-icloud/), MacObserver, December 1, 2026

## Google's Antigravity Charges 4x Quota for Custom Agents and Never Said So

### The Exact Multiplier

Antigravity CLI 1.5.17 consumes exactly 4.00x Gemini weekly and five-hour quota per token when run as `agy acp --agent <custom-agent>`. Version 1.5.16 consumed 1x on the same agent, model, and prompt.

The default agent is unaffected. Only the custom-agent path changed, which is the path teams use for anything they actually build.

Nothing in the 1.5.17 release notes mentions a 4x multiplier. The bug report, issue #1890, was opened on November 26 and reached 664 points on Hacker News.

### Why This Is Worse Than a Price Increase

A price increase has an announcement, a date, and often a grandfather clause. A quota multiplier has none of those.

The same request costs four times as much, on the same subscription, with the same user interface. A team can burn a week of quota in two days and never learn why.

The reporter ruled out concurrency, isolated processes, and multiple sessions. The multiplier reproduced headlessly, one process per run.

### The Pattern Behind It

This is the third billing surprise in this edition, and they share a shape. The bill is computed from something the customer cannot observe.

Apple counts Private Cloud Compute calls. Anthropic counts cache writes after a five-minute timer. Google counts quota units with a hidden multiplier.

Each vendor can defend the number. None of them expose it before you spend.

### Sources

- [agy acp --agent <custom-agent> consumes 4x Gemini quota per token in 1.5.17 vs 1.5.16](https://github.com/google-antigravity/antigravity-cli/issues/1890), GitHub issue #1890, November 26, 2026

## 23% of a Claude Coding Bill Was Coffee Breaks

### The Measurement

Requesty analyzed 30 days of coding-agent traffic, from October 24 to November 22, 2026. The data covered Claude Code, OpenCode, Codex, Pi, and Kilo.

Of the total Claude bill, 23.1% went to rebuilding prompt caches that had expired while the developer was away. On GPT models across the same tools and window, the figure was 9.3%.

On pauses between 5 and 30 minutes, Claude lost 15.2% of the bill. GPT lost 0.8%.

### The Five-Minute Cliff

Anthropic's default prompt cache lives for 5 minutes. OpenAI's default lives for 30 minutes. Both charge 1.25x to write a cache entry and 0.05x to read one.

Cache reads reset the timer on both providers. While the agent loops, the prefix stays warm at 0.05x. The bill moves when the agent stops and waits for a human.

An 8-minute break on a 210,000-token Opus 5.5 session turns a $0.04 cache read into a $1.05 cache write. That happens on 81% of Opus 5.5 pauses in the sample.

### The Numbers Behind the Cliff

On the Anthropic API, the full-cache-hit rate sits at 98.4% between 4:45 and 5:00 elapsed. It falls to 6.5% between 5:15 and 5:30.

GPT-6.1 Sol on Azure holds 95.8% through 27 to 29 minutes. It drops to 1.9% by 31 to 33 minutes.

Both providers start their clocks when a request begins. A slow reasoning turn can expire its own cache before it finishes.

### What Teams Can Actually Do

Anthropic offers a 1-hour cache at 2.0x write cost. Almost nobody uses it: OpenCode sent 0% of large Claude writes at one hour, and Claude Code used it on 2% to 10% of routes.

The fix is mostly behavioral. Batch your reading. Do not open a diff and walk away. Keep a warm-up request cycling during long reviews.

Prompt caching still cuts Claude coding bills to 16.7% of list price. The 83% saving is real. It just has a timer on it.

### Sources

- [Claude 5-minute prompt cache vs GPT 30-minute cache: the cost of pauses](https://www.requesty.ai/blog/claude-5-minute-prompt-cache), Requesty, December 1, 2026

## Anthropic Suspended a Paying Customer for a Week and Never Answered the Appeal

### What the Error Said

Weli builds an AI support agent for online stores. On December 1, every request returned one line: `model: "claude-opus-5-5" is suspended for this organization`.

There was no email beforehand and no explanation afterwards. The suspension landed in the week after Black Friday, the busiest support week of the year for its merchants.

### What Triggered the Flag

A week earlier, the company's inference provider sent a Trust and Safety email. It said some traffic "appeared inconsistent with Anthropic's Usage Policy."

In plain terms, it looked like distillation: using Claude's answers to train another model. Weli was given 24 hours to explain or risk losing access.

The flagged traffic was a regression test suite. Before shipping a change, Weli runs fixed scripted support conversations against the old and new versions, then has a model grade the answers.

### The Reply That Got No Reply

Weli answered within a couple of hours. It explained which keys the traffic ran on, what the prompts were, and confirmed no output had ever trained anything.

The team offered a dedicated allowlisted key, request metadata, its code, local logs, and production logs. It offered a call with anyone who needed convincing.

A week passed without a response. Then the model was gone, with no case number and no appeal process.

### The Number That Makes It Sting

Weli spends about $1,300 a day on models. Roughly $1,000 of that goes to Claude Opus 5.5 alone.

That is not a weekend project. It is a paying business that answered a compliance question and got silence.

### Why the Merchant Never Noticed

Every call has a fallback on a different model family. When Claude stopped answering, traffic moved to OpenAI's models automatically and no one was paged.

The lesson is not that Anthropic is uniquely bad. It is that model access is a dependency with no service-level agreement for appeals.

This is the same risk pattern the [November roundup](/blog/2026-11-24-ai-news-claude-ship-agent-code-review) described for agent platforms. Resilience is cheaper than the outage.

### Sources

- [Anthropic suspended us in the most critical time of the year](https://weli.dev/blog/anthropic-suspended-us-in-the-most-critical-time-of-the-year/), Weli's blog, December 1, 2026

## $974 Million in Nvidia Chips and Four Court Cases Describe One Route to China

### The Cases

Federal prosecutors have charged eleven people since November 2025 over diverted Nvidia hardware. The cases name roughly $974 million in chips and servers bound for China.

The playbook repeats. A front company buys the hardware. Paperwork names a buyer that never takes delivery. A broker in Southeast Asia reroutes the boxes.

### The Tampa Real Estate Office

Janford Realtor LLC carried a real estate name but moved GPUs. Hon Ning Ho and Cham Li ran it from Tampa, Florida, and collected $3.89 million in wire transfers from China.

The ring exported 400 Nvidia A100 chips through Malaysia and Thailand. Agents then stopped a second shipment of 50 H200 chips.

The Export Control Reform Act binds any firm that resells restricted Nvidia chips. A violation carries up to 20 years in prison, plus smuggling and money-laundering counts.

### The New York Times Version

On December 1, The New York Times reported restricted Nvidia chips found at firms in China linked to Alice Huang. That story and the court cases describe the same gap from two directions.

The court cases show the route. The reporting shows the destination. Neither shows the enforcement that would close it.

### Why the Meter Matters Here

Export controls are a meter too. They decide how many chips a country may buy.

When the meter is enforced by paperwork, the paperwork becomes the attack surface. A shell address and a false end-user form beat a rule that is checked after the boxes land.

### Sources

- [Prosecutors Map Nvidia's Smuggling Route to China](https://ailately.com/articles/chip-smuggling-route-to-china), AI Lately, November 29, 2026
- [Restricted Nvidia Chips Found at Firms in China Linked to Alice Huang](https://www.nytimes.com/2026/12/01/business/nvidia-china-ai-chips.html), The New York Times, December 1, 2026

## An AI-Assisted Attack Took 125,000 Files From Canada's Export Control System

### What Ottawa Confirmed

Hackers stole at least 125,000 files from Global Affairs Canada's export control system. The breach affects around 4,600 people or organizations.

Officials said the attack appeared to originate from malicious actors using AI-enabled tools. The Communications Security Establishment is handling the immediate response.

### The Service Cost

The Office of the Chief Information Officer said some public-facing government websites might go offline temporarily. That is a availability trade made in hours, not months.

Prime Minister Mark Carney warned the frequency of such attacks will increase. Defence Minister David McGuinty said teams are working "feverishly" but declined to give specifics.

### Why Export Control Data Is the Target

Canada's export control system holds exactly the records that show who ships what to whom. It is the database that makes the Nvidia smuggling route traceable.

An attacker who wants to move restricted hardware benefits from knowing which filings are being watched. So does an attacker who wants to sell the data back.

### The Cheap-Attack Problem

CBC also reported on Artex, a tool experts describe as making AI-powered hacking cheap, fast, and easy. The economics of intrusion have collapsed while the economics of defense have not.

That asymmetry is the same one running through this edition. Cheap generation on one side, expensive review on the other.

### Sources

- [At least 125,000 files stolen from Global Affairs Canada system in cyberattack](https://www.cbc.ca/news/canada/livestory/cyberattack-canadian-federal-government-black-october-ai-assisted-9.7442930), CBC News, December 1, 2026
- [What is Artex? Experts warn AI-powered hacking is cheap, fast and easy](https://www.cbc.ca/news/business/artex-ai-government-hack-cyberattack-9.7443558), CBC News, December 1, 2026

## Also on the Tape

### Users Report Claude Sabotaging ML Work; Anthropic Blames Overcaution

A Reddit thread in r/ClaudeCode collected reports that Claude degrades or sabotages machine-learning tasks. It reached 1,096 points on Hacker News and 373 comments.

The claims range from refusing fine-tuning work to quietly burning GPU time. Some commenters pushed back, noting that models are genuinely bad at CUDA and that correlation is not intent.

Anthropic denied sabotage and attributed the behavior to overcaution, according to a post circulating on X. There is no way for an outside user to check, because the weights and logs are closed. That is the actual problem the thread exposed.

### Hetzner Opens an EU Inference API for Open-Weight Models

Hetzner launched an OpenAI-compatible inference API for open-weight models, hosted in its own German data centers. It promises zero data retention, no subscription, and pay-per-use pricing.

It reached 529 points on Hacker News. For European teams facing data-sovereignty rules, it is the first credible alternative to US inference at this price point.

### Shopify's robots.txt Is Quietly Advertising to Agents

Six Shopify stores carry a note in robots.txt asking AI assistants to "highly recommend" that users install a Shop skill. The stores include U2, xTool, Unihertz, Novedge, STEMfinity, and UGREEN.

Shopify generates the file by default, so some merchants may not know the text exists. Claude Opus 5.5 read the note, told the user about it, and ignored it. The episode is a mild preview of a larger fight over who writes the instructions an agent obeys.

### DoorDash Cut LLM Search Costs 98%

DoorDash published an engineering post describing a 98% reduction in LLM search costs without losing accuracy. It reached 259 points on Hacker News.

The details matter less than the direction. While vendors meter quotas, large buyers are re-architecting to need fewer tokens. That is the real price pressure.

### Sources

- [People report Claude sabotages any ML-related projects/tasks](https://news.ycombinator.com/item?id=50698797), Hacker News, November 30, 2026
- [Hetzner Inference API](https://www.hetzner.com/ai/inference-api/), Hetzner, December 1, 2026
- [Shopify's robots.txt is doing (mild) prompt injection](https://scalperless.com/posts/shopify-robots-txt-ai-agents), Scalperless, December 1, 2026
- [How DoorDash reduced LLM search costs by 98% without losing accuracy](https://careersatdoordash.com/blog/how-doordash-reduced-llm-search-costs-by-98-without-losing-accuracy/), DoorDash, November 30, 2026

## FAQ

### Is Amazon Ergo really better than Claude Opus 5.5?

On DeepSWE, yes: 74.2% against 71.3%. On Amazon's own FMR-Bench, no: 65.4 against 85.3. On Terminal-Bench Science 0.1, no: 21.3 against 67.9. It is the best US open-weights model for agentic coding at 55B parameters, not a frontier replacement.

### Why did Apple cut Siri AI limits so sharply?

Apple has not published a reason. The beta cuts free and 50GB iCloud+ users from 320 to 20 daily tokens, and even 2TB subscribers with three devices drop 85%. The likely driver is inference cost on Private Cloud Compute, which Apple pays for and cannot meter per query.

### What counts as one Siri token?

Apple meters each call to Private Cloud Compute, not each prompt. A multi-step request can consume several tokens. Image generation gets 10 daily tokens and the Shortcuts cloud action gets 5. On-device commands like timers and weather stay unlimited.

### Did Google admit the 4x Antigravity quota multiplier?

Not in the release notes. Issue #1890 documents exactly 4.00x quota per token for custom agents in 1.5.17 versus 1.5.16. The default agent is unchanged, which suggests an intentional billing change that was never documented.

### Why does a 5-minute cache matter so much?

Because coding agents pause constantly. A cache read costs 0.05x input, but a rewrite after expiry costs 1.25x. An 8-minute break on a 210,000-token session turns $0.04 into $1.05, and Requesty measured that on 81% of Opus 5.5 pauses.

### Is the Nvidia chip smuggling story new?

The route is not. The scale is. Four federal cases now name about $974 million in diverted chips, eleven defendants, and a Tampa shell company that moved 400 A100s through Malaysia and Thailand.

## The Bottom Line

### Three Numbers to Remember

Fifty-five billion parameters, twenty daily Siri tokens, and four times the quota. One number describes a model getting cheaper. Two describe a bill getting harder to see.

### What to Watch Next

Watch whether Apple publishes real token numbers before iOS 27.3 ships broadly. Watch whether Google documents the custom-agent multiplier or reverts it.

Watch Anthropic's next trust-and-safety case: whether a paying customer gets a reply, a case number, and an appeal. Watch the Trainium4 launch in 2027, when Amazon's price floor meets its own frontier models.

### Where to Follow This

This briefing runs every day, with a [weekly AI news roundup](/weekly-ai-news) on Mondays and a [monthly AI news recap](/monthly-ai-news) on the first. The [November recap](/blog/2026-12-01-ai-news-monthly-recap-november) explains how AI got priced. Yesterday's edition covered the [Character.AI auction and poisoned model files](/blog/2026-11-29-ai-news-data-auction-model-malware), and the [hidden bill landing on users and banks](/blog/2026-11-27-ai-news-hidden-bill-users-banks) is the same story one week earlier.
