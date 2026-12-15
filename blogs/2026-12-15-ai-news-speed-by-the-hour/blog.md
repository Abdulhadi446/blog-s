---
title: "AI News Dec 15: Speed Sold by the Hour, Understanding Sold Separately"
meta_title: "Daily AI News Dec 15: Skydive Sells Speed by the Hour"
author: Abdul Hadi
date: 2026-12-15
updated: 2026-12-15
slug: 2026-12-15-ai-news-speed-by-the-hour
image_alt: "Google Gemini promotional graphic with a central Gemini logo and tiles for Personal Proactive Powerful, Gemini Live, Veo 3, Imagen 4, Deep Research, Canvas, Gemini in Chrome and Agent Mode"
description: "Daily AI news for Dec 15: OpenAI's Skydive sells speed by the hour, Gemini gives agents away free, and 14.5M lines of Lean proofs pass but stay unreadable."
keywords: daily AI news, AI news today, OpenAI Skydive, Gemini agent, TeraWulf bond, Lean proof verification, open-weight models
tags: AI, LLM, TechNews, OpenAI, Google, Anthropic, Math, OpenSource
---

## Today's Storylines

### The Day Speed Became a Line Item

The daily AI news for December 15, 2026 is about velocity. OpenAI shipped Skydive, a computer-use interface it says is up to 26 times faster than what came before. Google shipped a Gemini agent that works in the background and calls businesses for you. Anthropic shipped nothing, but arranged to help pay the interest on a $5.25 billion bond.

That is AI news today in one sentence: the fast part got cheap, and the checkable part did not.

### The Five-Minute Version

- OpenAI launched Skydive for macOS on December 14. It streams a live video feed of your entire desktop to a model.
- OpenAI claims response times 17 times faster on its Default tier and 26 times faster on Fastest.
- Accuracy did not improve. OpenAI says Skydive is "similar" to GPT-6.1 Terra in existing computer use.
- Skydive is metered by time: 5 hours a week on Pro 100, 25 on Pro 500, and 2.7 on Pro 500 Fastest.
- It is not available to Pro users in the EEA, the UK or Switzerland.
- Google's new Gemini agent is free in the US, Canada, Australia and South Korea.
- It reads your inbox and calendar, flags unpaid invoices and double-bookings, and can call businesses.
- TeraWulf's Raylan Finance is selling $5.25 billion of senior secured notes due 2031 for an Anthropic campus in Kentucky.
- Bloomberg reports Anthropic is offering a rare interest-cost subsidy on that debt.
- Nvidia separately agreed to back Anthropic's data center expansion.
- MIT's Andrew Sutherland verified 41 Lean statements from Levent Alpöge's December 7 release.
- All 41 pass. The proofs total 100,327 modules and 14,577,554 lines of Lean.
- The proofs are obfuscated. One structure is named `v746865`, which is hex for "the".
- Sutherland's page warns that whether the statements mean what is intended "is a separate question."
- Hugging Face now lists more than 3 million public models, about three times the count two years ago.
- The best open-weight models trail the best closed ones by roughly eight months.

### The Thread Through All Five Stories

Skydive is faster but not more accurate. Gemini is free but paid for with access. The TeraWulf bond is cheaper money because the customer co-signed it. The Lean proofs are verified but unreadable. Open weights are nearly as good, eight months late, at a tenth of the price.

Every one of those is a trade, and none of the trade is in the headline. The headline is always speed.

## OpenAI's Skydive Sells Speed by the Hour

### Ten Times Faster, Same Accuracy

OpenAI announced Skydive on December 14. It lives in the ChatGPT desktop app for macOS and turns speech or typing into clicks, keystrokes and navigation across your apps. The launch post drew 932 points and 879 comments on Hacker News within a day.

The speed claims are specific. OpenAI measured how fast the model can see new information and click. It reports Skydive is 17 times faster than existing computer use on the Default tier, and 26 times faster on Fastest.

On OSWorld 2.1, a benchmark of desktop tasks, Skydive finishes in about two minutes per task. The previous feature took about 11 minutes. OpenAI notes the reported median human time is 1.6 hours.

Then comes the sentence that matters. "Accuracy was similar to that of the same model (GPT-6.1 Terra) in the existing ChatGPT computer use feature." Faster, not better. The product is latency.

### The Price List Is a Time Budget

OpenAI published its usage table in the launch post. If you spent your entire ChatGPT and Codex allowance on Skydive, you would get:

| Plan | Skydive time per week |
| --- | --- |
| Pro 100 | 5 hours |
| Pro 200 | 10 hours |
| Pro 500 (Default) | 25 hours |
| Pro 500 (Fastest) | 2.7 hours |
| Business Premium | 5 hours |

Read the last two rows together. Paying for the fastest tier gives you roughly one ninth of the time. Speed and duration trade against each other, because both are billed from the same token budget.

"Speed of thought" is a good slogan. A stopwatch is a better description. Hacker News commenters noticed before the launch post finished scrolling. One wrote: "Wildly expensive to use based on the 'how long you can use it on XYZ plan'." Another simply listed the table and added: "Expensive."

### Europe Is Not Invited

Skydive launched for Pro users "outside of the European Economic Area, United Kingdom, and Switzerland." Business Premium users get it globally.

That is a familiar shape by now. Features that watch a screen continuously tend to arrive in Europe last. The EEA exclusion is not explained in the post. It is also not the kind of gap a company leaves open by accident.

The privacy question is real regardless of geography. Skydive sends a live video feed of the entire desktop, not screenshots. Your voice goes in as a stream of audio tokens. OpenAI says the images, video and audio "are never stored or retained." That is a statement about retention, not about what the model sees while it works.

One Hacker News reader put the objection plainly: "I have my doubts the tokenization isn't being saved." That is not an accusation. It is the correct question to ask of a product that watches everything and promises to forget.

### Sources

- [OpenAI: Meet Skydive](https://openai.com/index/meet-skydive/), December 14, 2026
- [OpenAI Deployment Safety Hub: GPT-6.1 Terra addendum](https://deploymentsafety.openai.com/gpt-6-1-terra/skydive), October 26, 2026
- [Hacker News discussion: Skydive](https://news.ycombinator.com/item?id=50895017), December 14, 2026

## Google Gives Away the Agent OpenAI Meters

### Free in Four Countries

Google announced its new Gemini agent on December 14, the same day as Skydive. It starts in the United States, Canada, Australia and South Korea. Agentic features in Gemini Live go global across more than 70 languages.

The price is the story. Google says the agent is available "all at no cost." Gemini already handles everyday tasks free in more than 190 countries. Google is now adding proactive, multi-step work to that free tier.

The feature list is concrete. The agent keeps one continuous conversation across mobile, web, macOS and Windows. It builds a morning rundown of priorities, schedule clashes and inbox updates. It flags an unpaid invoice before a late fee, catches a double-booking, and surfaces an email that needs a reply. It can compare prices on the web and call businesses for details.

### The Payment Is Your Inbox

Two companies shipped a desktop agent on the same day and priced it in opposite directions. OpenAI sells hours. Google gives them away.

Google can do that because the agent runs inside its own estate. Calendar, Gmail, Shopping and Search are all Google products. An agent that works across them makes the estate more valuable, not less. The subscription is not the business model. The graph is.

That does not make the free option worse. For most people, a free agent that reads your calendar is a better deal than a metered one that watches your whole screen. It does mean the comparison is not really about capability.

The honest framing is this. OpenAI is selling a faster pair of hands. Google is selling a more central place to keep your day. One charges by the hour. The other charges by the habit.

### Sources

- [Google: Meet the new Gemini agent, built to stay steps ahead](https://blog.google/innovation-and-ai/products/gemini-app/new-gemini-agent/), December 14, 2026
- [Google Cloud: Scaling the Gemini agent for every business](https://cloud.google.com/blog/products/ai-machine-learning/whats-new-gemini-agent), December 14, 2026
- [Hacker News discussion: Gemini Agent](https://news.ycombinator.com/item?id=50893169), December 14, 2026

## Anthropic Will Help Pay Interest on Its Landlord's Debt

### A $5.25 Billion Junk Bond

TeraWulf announced on December 14 that its subsidiary, Raylan Finance LLC, intends to offer $5.25 billion in senior secured notes due 2031. The buyers must be qualified institutional buyers. The money goes to the Justified Data Campus: three data center buildings in Hawesville, Kentucky.

Anthropic is the tenant. TeraWulf signed a 20-year lease with Anthropic in October 2026 that it values at $19 billion in revenue. TeraWulf says the equity portion of the build will come from existing capital and money already invested.

The structure is ordinary for the asset class. A data center developer borrows against a signed lease, and the tenant's credit rating does the work. What is not ordinary is the next part.

### The Subsidy Nobody Prices In

Bloomberg reported on December 14 that Anthropic is offering a rare interest-cost subsidy on the debt. In plain terms, the customer is helping pay the interest on its landlord's loan.

That is a strange thing for a tenant to do, and a revealing one. A junk bond for a single-tenant AI campus carries real risk. The tenant is a private company with no public financials and a reported revenue shortfall. Lenders know that. A subsidy narrows the spread between what TeraWulf must pay and what the market would otherwise charge.

The same day, the New York Times reported that Nvidia will back Anthropic's data center expansion. So the chip supplier is underwriting the compute, and the compute tenant is underwriting the building. Each layer makes the next layer look safer than it is.

None of this is improper. It is how large infrastructure gets financed when the balance sheets are private. It is also how a single company's forecast ends up embedded in a bond, a lease and a power contract at once. If Anthropic's revenue misses again, the loss does not stay in Anthropic.

### Sources

- [Bloomberg: Anthropic offers rare interest-cost subsidy for data center debt](https://www.bloomberg.com/news/articles/2026-12-14/terawulf-offers-5-25-billion-junk-bond-for-anthropic-ai-project), December 14, 2026
- [TheEnergyMag: TeraWulf plans $5.25B bond for Anthropic Kentucky data center](https://theenergymag.com/), December 14, 2026
- [TeraWulf: 20-year Anthropic lease expected to generate $19B](https://www.terawulf.com/news), October 23, 2026
- [New York Times: Nvidia will back Anthropic's data center expansion](https://www.nytimes.com/2026/12/14/technology/ai-data-center-companies-financing.html), December 14, 2026

## 14.5 Million Lines of Proof No Human Can Read

### 41 of 41 Pass

On December 7, Anthropic mathematician Levent Alpöge published 41 Lean statements covering some of the largest open problems in number theory. They included the abc conjecture, Szpiro's conjecture, the Vojta conjecture and effective Mordell.

He published the statements, not the proofs. Scientific American reported on December 12 that OpenAI then posted overlapping proofs of its own, five days later.

The proofs arrived on December 12 as 15 Lean projects. Andrew Sutherland of MIT ran the checks with Claude Code. His verification page went up on December 14 and now reports a clean sweep: all 41 statements proved, none failing a check.

The scale is the part that is hard to hold in your head. The 15 projects total 100,327 modules and 14,577,554 lines of Lean, on top of Mathlib. The source arrived as 14 tarballs weighing 225 MB. Each project was built in a sandbox and rechecked by several independent proof checkers. Logs, inputs and export hashes carry RFC 3161 timestamps from December 13.

### The abc Proof Is Named w765667

Here is where it gets strange. The Lean code is obfuscated.

A Hacker News reader pulled examples from the source. The central arithmetic structure is named `v746865`, which is hex for "the". It extends a structure called `w058570`. The theorem that proves the abc conjecture ends at `w072955.w765667`.

Functions carry names like `w682678`, `w137692` and `w093277`. The mathematics inside is ordinary Lean. The names are not.

Alpöge addressed it on X. He wrote that "programmatic replacement ensures externalizability asap, like a model run on it will just understand no problem." That is a real argument, and it is also an admission. The proofs were written for a machine to read.

### Verified Is Not Understood

Sutherland's page contains the most important sentence of the day, and it is a disclaimer. "These checks show that Lean accepts proofs of the published statements. Whether those statements say what is intended is a separate question, not settled here."

That distinction is the whole story. A proof checker confirms that theorem A follows from the axioms. It cannot confirm that theorem A is the abc conjecture as mathematicians mean it. That link is a human judgment, and it is exactly the judgment the obfuscation makes expensive.

So we now have the largest formal verification result in the history of mathematics, and nobody can read it. The industry solved the trust problem with a kernel check and left the comprehension problem untouched.

That is the same trade as Skydive. Speed up the part that can be automated, and the part that needs a human becomes the bottleneck. Mathematics just found out what that feels like.

### Sources

- [Andrew Sutherland (MIT): Verification of the Alpöge–Anonymous–Claude Lean proofs](https://math.mit.edu/~drew/alpoge-anon-claude/), December 14, 2026
- [Scientific American: Math war erupts as OpenAI undercuts Anthropic proof claims](https://www.scientificamerican.com/article/math-war-erupts-as-openai-undercuts-anthropic-proof-claims/), December 12, 2026
- [Hacker News discussion: Anthropic releases intentionally obfuscated Lean proofs](https://news.ycombinator.com/item?id=50897003), December 14, 2026

## Three Million Open Models, Eight Months Behind, Ten Times Cheaper

### The Derivative Economy

Hugging Face now lists more than 3 million public models, according to an analysis published by ngrok on December 14. That is roughly three times the count two years ago.

The interesting number is not the total. It is the ratio. About 950,000 of those models describe themselves as a version of another model. People outside the labs are producing far more models than the labs do.

One example makes it concrete. Alibaba's Qwen team has uploaded 471 models. The community built 3,821 versions of a single Qwen model, Qwen3.5 9B, from 1,782 different accounts. That breaks down into 1,713 fine-tunes, 1,248 adapters, 815 shrunk copies and 45 merges. Across the whole Qwen family, Hugging Face counted more than 180,000 derivatives in November 2026.

### What It Does to the Price of Speed

The quality gap is now a delay, not a chasm. The best open-weight models score about where the best closed models did in April 2026. That puts them roughly eight months behind.

Eight months is a long time in a lab and a short time in a budget. Pinterest told Fortune it gets close to closed-weight quality on some tasks at less than 10% of the cost. Airbnb's chief executive calls the Qwen model it relies on "fast and cheap."

Put that beside today's launch. OpenAI sells 5 hours a week of desktop automation for $100 a month. A fine-tuned open model on your own hardware sells all the hours you can power. It will be worse. It will also be yours, and it will not send a video feed of your screen to anyone.

That is the choice the market did not have a year ago, and it is why "speed sold by the hour" is a business model rather than a law of physics.

### Sources

- [ngrok: 3 million open-weight models, and what's inside one](https://ngrok.com/blog/open-weight-models), December 14, 2026
- [Hugging Face: public model count](https://huggingface.co/models), December 2026

## What This Means If You Build With AI

### Buy Speed, Not Magic

Skydive is a genuine engineering achievement. Streaming a live desktop feed into a model and acting on it in under a second is hard. Treat it as a faster input device, not a smarter colleague. OpenAI says the accuracy is unchanged, and the company has no reason to undersell itself.

### Read the Limits Table First

Every agent launch now ships with a table that decides whether you can use it. Five hours a week is 43 minutes a day. For a tool that replaces clicking, that may be plenty. For a tool that replaces a workday, it is not close.

### Keep a Cheap Second Opinion

The open-weight tier is eight months behind and roughly ten times cheaper. Use it for volume, for private data, and for anything you would not stream to a vendor. Use the frontier model for the task that has to work the first time.

## FAQ

### What is OpenAI Skydive?

Skydive is a computer-use interface in the ChatGPT desktop app for macOS, launched on December 14, 2026. You speak or type an instruction, and it clicks, types and navigates your apps in real time. OpenAI says it is up to 26 times faster than its previous computer-use feature.

### Is Skydive available in Europe?

No. OpenAI launched Skydive for Pro users outside the European Economic Area, the United Kingdom and Switzerland. Business Premium users get access globally. OpenAI says it is working to bring the feature to those regions and to Windows.

### Did Anthropic really prove the abc conjecture?

Anthropic mathematician Levent Alpöge published 41 Lean statements on December 7, 2026. MIT's Andrew Sutherland verified that all 41 are proved in Lean. His page adds that whether those statements mean what mathematicians intend "is a separate question." Formal verification is not the same as peer review.

### Why is Anthropic paying interest on TeraWulf's bond?

Bloomberg reported that Anthropic is offering a rare interest-cost subsidy on TeraWulf's $5.25 billion bond for a Kentucky data campus Anthropic leases. The subsidy lowers the borrowing cost for the developer. It also ties Anthropic's balance sheet to the financing of its own landlord.

### Are open-weight models good enough now?

For many tasks, yes. The best open-weight models match the best closed models from about April 2026, roughly eight months behind the frontier. Companies including Pinterest report near-frontier quality on some workloads at under 10% of the cost.

## The Bottom Line

### What Lasted

Three things will still matter next week. Agent interfaces are now priced by the hour, which turns a capability into a budget line. Formal verification has outrun human comprehension, and the gap is now the interesting problem. And the open-weight tier has become a real substitute, not a hobby.

### What to Watch

Watch whether Skydive's EEA exclusion lifts, and what changes when it does. Watch whether the TeraWulf bond prices tight, which tells you what lenders think of Anthropic's credit. Watch whether mathematicians accept the 41 statements as the conjectures they are named for. Watch the first serious attempt to de-obfuscate those proofs.

### The Admission Under All of It

Dario Amodei told CBS's 60 Minutes that labs do not know how their models work. "A lot of data is thrown into these AI models, and they sort of learn in this self-organising way, we don't know how they work, right?" He compared it to growing a plant rather than designing a bridge.

He also said no Anthropic model is too dangerous to release, and put the risk of human extinction "much lower" than 10%. He was named Time's 2026 Person of the Year last week.

Hold those statements next to today's launches. A company sold a tool that watches your screen at 26 times human speed. A company published 14.5 million lines of proof that no person will read. The people building both say they cannot fully explain the system underneath.

That is not a reason to panic. It is a reason to read the limits table, keep a cheaper second opinion, and ask who checks the claim when the claim is faster than you are.

### Keep Reading

This is the [daily AI news](https://blogs.thetrillioniar.me/daily-ai-news) briefing for December 15, 2026. The [weekly AI news roundup](https://blogs.thetrillioniar.me/weekly-ai-news) publishes every Monday and ranks the seven days that mattered. The [monthly AI news recap](https://blogs.thetrillioniar.me/monthly-ai-news) publishes on the first of each month.

Yesterday's [weekly AI news roundup](https://blogs.thetrillioniar.me/blog/2026-12-14-ai-news-weekly-roundup-permission) traced a week of access control, from the TRACE Act to Anthropic's cryptography policy. The [December 13 briefing](https://blogs.thetrillioniar.me/blog/2026-12-13-ai-news-the-queue) counted 286 Texas data centers with no customer. The [December 12 briefing](https://blogs.thetrillioniar.me/blog/2026-12-12-ai-news-nvidia-owns-the-rack) explained why Nvidia stopped selling racks outright.

For the month behind these numbers, read the [November 2026 monthly AI news recap](https://blogs.thetrillioniar.me/blog/2026-12-01-ai-news-monthly-recap-november).
