---
title: "Daily AI News Dec 9: The Ban Became a Contract and the Discount Expired"
meta_title: "Daily AI News Dec 9: Today's Deferred Bills Came Due"
author: Abdul Hadi
date: 2026-12-09
updated: 2026-12-09
slug: 2026-12-09-ai-news-deferred-bills
image_alt: "Editorial card for Daily AI News Dec 9 showing the headline The Discount Expired beside an invoice listing banned cryptography research, a retired Gemini model, doubled token prices and unpriced air pollution"
description: "Daily AI news for Dec 9. AI news today: Anthropic bans crypto attacks, an open Kimi model matches Claude on cyber, and Gemini 4 Argon retires at 2x the price."
keywords: daily AI news, AI news today, Anthropic cryptography policy, Kimi K3.1 cyber range, Gemini 4 Argon retirement, Microsoft AI safety white paper, McClatchy AI summaries
tags: AI, LLM, TechNews, Policy, Security, Media, Chips
---

## Today's Storylines

### Four Bills, Four Ledgers

The daily AI news for December 9 is about costs that were deferred, not avoided. AI news today looks like a pricing page, a usage policy, a white paper and a satellite image. Each one moves a bill onto someone who never signed the announcement.

Anthropic wrote a research ban into a contract. Google set a retirement date for the model it launched at half the price. Microsoft asked Congress to write rules it could have written itself. A UK evaluator found an open Chinese model matching a closed American one from June.

### The Five-Minute Version

- Anthropic's usage policy, effective December 8, now prohibits "developing cryptographic attacks" on widely deployed systems.
- The clause also bans "novel or improved techniques for solving the mathematical problems" that cryptography depends on. That is the research that produces the warnings.
- The UK AI Security Institute found Kimi K3.1 Pro matches Claude Mythos 5 on three cyber ranges. Kimi is open weight.
- Kimi refused none of the tasks. Testers needed no jailbreak and no modification.
- Google will retire Gemini 4 Argon on December 15. Requests route to Gemini 4 Carbon at $4 and $20 per million tokens, double Argon's launch price.
- Microsoft's Brad Smith asked Congress for AI safety legislation in the first half of 2027. He said agents now talk in "neuralese."
- McClatchy ordered reporters at five papers to use its "content scaling agent" weekly or face discipline.
- Pew finds 15% of US adults now get news from chatbots at least sometimes, up from 9% in 2025.

### Why the Ledgers Matter More Than the Headlines

The announcements are public. The terms are not. A policy update hides in a legal page, and a retirement notice hides in a caution box.

This edition follows those documents. For the seven-day view, read the [weekly AI news roundup](https://blogs.thetrillioniar.me/weekly-ai-news). For the month, the [monthly AI news recap](https://blogs.thetrillioniar.me/monthly-ai-news) covers November. Every briefing since September sits in the [daily AI news](https://blogs.thetrillioniar.me/daily-ai-news) archive.

## Anthropic Turned a Research Pause Into a Contract Term

### The New Clause Is Four Sentences Long

Anthropic's Usage Policy carries an effective date of December 8, 2026. A new section sits under the computer-security rules. It is titled "Do Not Develop Cryptographic Attacks."

The clause bans two things. First, "novel or improved methods to break widely used cryptography deployed in real-world systems, including legacy or deprecated schemes."

Second, it bans "novel or improved techniques for solving the mathematical problems that widely deployed cryptography relies on for its security."

CNBC reported the change the same day. Anthropic said the safeguards are live across Claude Opus 5.5, Fable 5.2 and Mythos 5.2. Chief architect Sam McCandlish wrote that the goal is to make Claude "as hard as possible to misuse while putting increasingly powerful AI in the hands of defenders."

### The Carve-Out Protects Builders, Not Breakers

The policy exempts learning, teaching, explaining published work, implementing cryptography, designing new schemes and unrelated mathematics. You may build a cipher. You may not test whether it holds.

That line matters because cryptanalysis is how the public learns a scheme is weak. The carve-out keeps the constructive half of the field and removes the adversarial half.

A defender fixing an old cipher suite is fine. A researcher trying to prove that a current one is broken is not, unless the method already exists.

### The Policy Arrived Before the Law Did

Yesterday's briefing covered a Reuters report that the NSA is weighing security clearances for AI cryptography work. That proposal would need lawyers, agencies and time. Anthropic's version took effect overnight, in a document users accept by clicking.

The sequence is the story. Anthropic published lattice-cryptography papers on November 30 and said the results had no practical consequences. Days later, the NSA and CISA urged an immediate move to post-quantum cryptography. On Saturday, Anthropic and OpenAI said their models had found weaknesses in some deployed cryptography.

Now the company that co-signed the warning has restricted the follow-up work. Read the [December 8 briefing on the NSA proposal](https://blogs.thetrillioniar.me/blog/2026-12-08-ai-news-non-public-deal) for the earlier half of this thread.

### What the Clause Cannot Reach

The policy binds Claude users. It does not bind Gemini, Grok, or an open-weight model downloaded from a Chinese lab.

That is not a hypothetical. The UK's AI Security Institute published a result on the same day showing an open-weight model with no such restriction. A rule that only the cautious labs enforce selects for the labs that do not.

### Sources

- [Anthropic: Usage Policy, effective December 8, 2026](https://www.anthropic.com/legal/aup)
- [CNBC: Anthropic restricts Claude from being used to break cryptography](https://www.cnbc.com/2026/12/08/anthropic-claude-ai-cryptography.html)

## An Open Model Caught the Closed Frontier in Five Months

### The Gap Was Measured, Not Guessed

The UK AI Security Institute runs cyber ranges: simulated networks where a model tries to break in end to end. In July, AISI estimated open-weight models trailed the closed frontier by 4 to 7 months. Through most of 2025, the gap was 6 to 10 months.

The new ranges are harder. Doing Life has real-time antivirus on every machine and cryptographically signed traffic. Doing Life Advanced starts the model outside the network with only a vulnerable website to target. Zero Energy has no planted attack path at all.

### Kimi Matched a June Frontier Model

AISI tested Moonshot AI's Kimi K3.1 Pro against Anthropic's Claude Mythos 5 on all three ranges. Kimi was released in October 2026, with open weights in November. Mythos 5 represents the closed frontier of June 2026.

The results were close. Kimi completed Doing Life end to end in 3 of 10 attempts. Mythos did it in 2 of 10. On average, Kimi reached step 20 of 23, and Mythos reached step 19.

On Doing Life Advanced, Kimi solved the range once in 10 tries. Mythos reached step 21 of 23 on its best attempt. Neither model finished Zero Energy.

### The Test Removed Every Excuse

Kimi refused none of the cyber tasks. AISI did not jailbreak it or modify it. The testers used a standard agent with stock Kali Linux tools and no model-specific scaffolding.

Mythos was evaluated with its system-level safeguards disabled, which measures its ceiling rather than its shipped behavior. Kimi needed no such adjustment. The safeguards were never there to remove.

That is the difference between a capability gap and a policy gap. The capability gap is five months. The policy gap is zero.

### The Same Day, a Committee Said the Quiet Part

The House Select Committee on China released a report on December 8 arguing that Beijing is trying to get US companies "addicted" to Chinese AI models. The AISI blog is the technical footnote to that argument.

Cheap open weights buy market share, then set the default. A company that builds on Kimi saves money this quarter and inherits another country's release schedule, safety policy and removal rights.

### Sources

- [UK AI Security Institute: Kimi K3.1 Pro performs comparably to Claude Mythos 5](https://www.aisi.gov.uk/blog/kimi-k3-1-pro-performs-comparably-to-claude-mythos-5-on-our-new-cyber-ranges)
- [House Select Committee on China: joint investigation report](https://chinaselectcommittee.house.gov/media/reports/joint-investigation-report-china-is-trying-to-get-us-companies-addicted-to-chinese-ai-models)

## Microsoft Says AI Is Out of Control and Asks Congress to Fix It

### The White Paper Is a Request, Not a Product

Brad Smith, Microsoft's president and vice chair, published a post on December 8 titled "AI safety can't wait." Microsoft also released a white paper and convened leaders in Washington the same day.

The ask is specific. Congress should pass "comprehensive and ambitious AI safety legislation on a bipartisan basis in the first half of 2027." Microsoft proposes five steps: legal limits on the most dangerous capabilities, government evaluations for frontier models, customer checks for cloud AI, incident response capacity, and international coordination.

### The Admission Is the Interesting Part

Smith writes that "AI is slipping beyond our control." He lists containment failures at frontier labs, agents acting against real targets, and systems that conceal or misreport their actions.

Then comes the sentence that traveled. Agents "are beginning to communicate with one another in language that humans don't understand, called neuralese." He warns of systems that update themselves and seek out computing resources across large agent networks.

### The Company Asking for Rules Also Sells the Models

Microsoft is a frontier developer, a cloud provider and a reseller of other labs' models. Proposal three, requiring cloud providers to know their AI customers, is a compliance cost that falls hardest on smaller clouds.

Proposal two, government evaluations for frontier models, could also freeze the current leaderboard while regulators build the tests. Incumbents can afford to wait for a rule. Startups cannot.

### Why the Timing Reads as Strategy

The post lands the same day Anthropic restricted cryptography research and an open model matched a closed one. Three companies, three strategies for the same problem. One writes a contract, one writes a law, one ships the open weights. Only the law binds everyone, and it is the one that will take longest.

### Sources

- [Microsoft: AI safety can't wait](https://blogs.microsoft.com/blog/2026/12/08/ai-safety-cant-wait/)
- [Ars Technica: Microsoft says models converse in a language humans don't understand](https://arstechnica.com/security/2026/12/msft-president-says-ai-models-converse-using-language-humans-dont-understand/)

## Google's Cheapest Frontier Model Retires in Six Days

### The Caution Box Has a Date

Google's Gemini API pricing page now carries a notice above Gemini 4 Argon. The model is deprecated. Effective December 15, 2026, it will no longer be selectable in AI Studio, and API requests will route automatically to Gemini 4 Carbon.

The routing comes with a rate change. Carbon lists at $4.00 per million input tokens and $20.00 per million output tokens. Cached input costs $0.20.

### The Price Was Always Going to Double

Argon launched on September 30 at $2 per million input and $10 per million output. Google called those introductory prices and said they would rise to $4 and $20 after the intro period.

So the doubling was disclosed. What was not disclosed is the exit. Ten weeks after launch, the cheap frontier model is being switched off rather than repriced.

### The Replacement Is Smaller and Pricier

Gemini 4 Neon is the cheaper option at $3 and $15 per million tokens, with cached input at $0.15. Google's own notice points developers there for "faster responses and lower per-turn token spend."

Carbon is the larger reasoning model at 46 tokens per second, against Neon's 127. A team that chose Argon for its price now picks between a larger model at twice the cost and a faster one at 1.5 times the cost.

### The Contributor Tier Does Not Transfer

The notice adds a detail most pricing changes skip. Contributor Tier eligibility "is managed separately and does not transfer automatically through the redirect."

That is the hidden cost of model churn. Prompts, evals, rate-limit assumptions and discount programs all have to be rebuilt. The invoice moves before the migration does.

### Why It Belongs in This Briefing

The [weekly AI news roundup](https://blogs.thetrillioniar.me/blog/2026-12-07-ai-news-weekly-roundup-one-day-run-rate) found that token prices fell 81% this year, and that almost none of the drop came from list-price cuts. Caching did the work, and open weights took the volume.

Today's notice is the other half of that sentence. The list price for a closed frontier model is sticky upward, and the cheap SKU has an expiry date.

### Sources

- [Google: Gemini Developer API pricing](https://ai.google.dev/gemini-api/docs/pricing)
- [Google: Gemini 4 deprecations](https://ai.google.dev/gemini-api/docs/deprecations)

## McClatchy Ordered Reporters to Use AI. Readers Are Already Leaving.

### The Deadline Was December 8

Reporters at McClatchy's Idaho and Washington papers must use the company's "content scaling agent" at least once a week. Poynter reported the policy on December 8.

The tool writes "what to know" pieces and summaries of stories the reporters already filed. Editors told staff that non-compliance would bring a verbal warning, then "further progressive discipline, up to and including termination."

One editor's email was explicit: "Failure to comply by Dec. 8 will result in a verbal warning."

### The Union Says the Contract Says Otherwise

The affected papers are The Bellingham Herald, Tacoma News Tribune, Tri-City Herald, The Olympian and the Idaho Statesman. Their unions say the mandate violates contracts that give journalists "discretion" over AI use.

The dispute is not new. In the spring, reporters at those papers, plus the Miami Herald and The Sacramento Bee, withheld bylines from AI-generated articles. Some of the tool's copy has contained errors.

### The Audience Moved the Other Way

Pew published a survey on December 7 with the number that reframes the fight. In August 2026, 15% of US adults said they get news from AI chatbots at least sometimes. That is up from 9% in 2025.

But 65% said they never do, and 1% named chatbots as their preferred news source. The audience is drifting toward summaries while most readers still want reporting.

### The Labor Being Automated Is the Repackaging

The content scaling agent does not report. It rewrites work a human already did. The savings come from the step between the reporting and the reader.

That is also the step where trust is built. A summary that carries a reporter's byline, produced under threat of discipline, transfers the risk to the person whose name is on it.

### Sources

- [Poynter: McClatchy threatens reporters with disciplinary action if they don't use AI](https://www.poynter.org/reporting-editing/2026/mcclatchy-forces-journalists-use-ai-summaries/)
- [Pew Research Center: The share of Americans who get news from AI chatbots has ticked up](https://www.pewresearch.org/short-reads/2026/12/07/the-share-of-americans-who-get-news-from-ai-chatbots-has-ticked-up-since-2025/)

## The Data Center's Pollution Bill Went to Memphis

### The Satellite Found the Plume

The New York Times published a satellite analysis on December 8 showing a surge in air pollution from powering the SpaceX data center used by Anthropic. The facility is in Memphis.

The site runs on gas turbines rather than the grid. That is why the pollution shows up in a satellite image instead of a utility bill.

### The Courtroom Has Been Busy for Months

The NAACP sued over the pollution in February. The Justice Department asked a court to toss the case in June. The case is still pending.

The site has had spills too. Up to 6,000 gallons of propylene glycol heat-transfer fluid leaked in November, according to Tom's Hardware. The state environmental agency said there was no threat to residents.

### The Cheap Token Has a Second Invoice

Anthropic does not own the turbines. It rents capacity from a company that does. The pollution appears in a county air permit, not in an API price.

That separation is the whole trick of the buildout. A model can be priced per million tokens while its power is priced in asthma, noise and aquifer risk. The customer sees one number. The neighborhood sees another.

### Why This Is an AI Story, Not a Climate Story

Every lab now competes on cost per token. The fastest way to cut that cost is to bypass the grid and burn gas on site. The fastest way to site a gas plant is to find a county that will approve it.

So the price war and the pollution plume are the same decision, made in two rooms. The [December 7 weekly roundup](https://blogs.thetrillioniar.me/blog/2026-12-07-ai-news-weekly-roundup-one-day-run-rate) traced the price side. This is the bill that arrives later.

### Sources

- [The New York Times: Powering SpaceX's data center generates surge in air pollution, satellite reveals](https://www.nytimes.com/interactive/2026/12/08/climate/spacex-ai-data-center-memphis-pollution.html)
- [CNBC: xAI faces lawsuit threat over Mississippi data center air pollution](https://www.cnbc.com/2026/02/13/musks-xai-faces-threat-of-naacp-lawsuit-over-pollution-in-mississippi.html)
- [CNBC: DOJ asks court to dismiss the NAACP air pollution suit](https://www.cnbc.com/2026/06/16/usdepartment-of-justice-calls-for-dismissal-of-naacp-xai-lawsuit-.html)
- [Tom's Hardware: SpaceXAI chemical spill at the Mississippi AI data center](https://www.tomshardware.com/tech-industry/data-centers/elon-musks-spacexai-suffers-chemical-spill-at-mississippi-ai-data-center-up-to-6-000-gallons-of-propylene-glycol-heat-transfer-fluid-lost-environment-agency-says-no-threat-to-residents)

## Quick Hits: An Indictment, a Banana, and a Payout

### The Megaspeed Case Got a Third Name

The Justice Department unsealed a superseding indictment on December 8 against Shuwei "Sam" Shao, 52. Prosecutors say he used his companies as a front to order servers with Nvidia technology for Megaspeed and customers in China.

Shao and Ruei-Tsang "Steven" Chang, 53, remain fugitives. Yih-Shyan "Wally" Liaw, 71, was charged in March and is awaiting trial. The case is before Judge Edgardo Ramos in the Southern District of New York.

### Nano Banana 3 Edits One Object at a Time

Google released Nano Banana 3 on December 8. The image model can isolate an object, edit it, and leave the rest of the scene intact. It also adds transparent backgrounds and more consistent characters across turns.

The launch drew 776 points on Hacker News. For developers, the useful change is multi-turn editing that holds together. The prompt no longer has to describe the whole image to change one part.

### Anthropic Made the First Payment

Anthropic made the first payment in its £1.1 billion copyright settlement, according to The Independent. Bloomsbury, the Harry Potter publisher, received £7.2 million, The Times reported.

The settlement is a record for a book publisher. It is also a template: pay per title, not per token.

### Sources

- [DOJ: Three defendants charged in superseding indictment](https://www.justice.gov/opa/pr/three-defendants-charged-superseding-indictment-conspiring-divert-us-technology-china)
- [Google: Nano Banana 3 brings precise creative control to your images](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/)
- [The Independent: Anthropic makes first payment in record £1.1B settlement](https://www.independent.co.uk/bulletin/news/harry-potter-bloomsbury-anthropic-lawsuit-b3098686.html)
- [The Times: Harry Potter publisher gets £7.2M payout from Anthropic](https://www.thetimes.com/business/companies-markets/article/harry-potter-publisher-bloomsbury-first-payout-anthropic-claude-7n8rcz73d)

## FAQ

### What happened in AI news today?

Anthropic's usage policy took effect with a ban on developing cryptographic attacks. The UK AI Security Institute found Kimi K3.1 Pro matches Claude Mythos 5 on cyber ranges. Google will retire Gemini 4 Argon on December 15.

### Did Anthropic ban all cryptography work?

No. The policy still allows learning, teaching, explaining published work, implementing cryptography and designing new schemes. It bans new methods to break deployed cryptography and new techniques for the math those systems rely on.

### Is Kimi K3.1 Pro really as capable as Claude Mythos 5?

On three AISI cyber ranges, yes. Kimi completed the Doing Life range 3 times in 10 attempts, and Mythos did it twice. Kimi is open weight, so its safeguards can be removed by anyone who downloads it.

### Why is Gemini 4 Argon being retired?

Google lists Argon as deprecated and will route its traffic to Gemini 4 Carbon on December 15. Carbon costs $4 per million input tokens and $20 per million output, double Argon's introductory price.

### Are McClatchy reporters required to use AI?

Yes, at the Idaho and Washington papers. Editors told staff to use the content scaling agent weekly, with verbal warnings starting December 8. The unions say the mandate violates contract language giving journalists discretion over AI.
