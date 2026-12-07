---
title: "Daily AI News Dec 6: The Fine Print Arrived After the Warning"
meta_title: "Daily AI News Dec 6: The Fine Print After the Warning"
author: Abdul Hadi
date: 2026-12-06
updated: 2026-12-06
slug: 2026-12-06-ai-news-fine-print-crypto
image_alt: "Editorial card for Daily AI News Dec 6 showing a sealed document, a padlock key being replaced, and the headline The Fine Print Arrived After the Warning"
description: "Daily AI news for Dec 6. AI news today: Anthropic and OpenAI hide the crypto details, Nvidia admits chip smuggling, and Brazil bills Google $350K."
keywords: daily AI news, AI news today, Anthropic OpenAI cryptography, Nvidia chip smuggling, Brazil Google AI doctors, OpenAI funding round, AI job cuts, Lean formalization
tags: AI, LLM, TechNews, Security, Policy, Chips
---

## Today's Storylines

### The Follow-Through

The daily AI news for December 6 is about what arrived after the warnings. The AI news today is quieter than Thursday's headlines: a joint statement, a court ruling, a code review log and a revised fundraising target.

Each story is a follow-through on something announced earlier. Anthropic and OpenAI confirmed the cryptography findings, then declined to explain them. Google rebuilt part of Chrome before the public warning. A São Paulo court put a price on fake AI doctors.

### The Five-Minute Version

- Anthropic and OpenAI confirmed on December 5 that they found weaknesses in widely used cryptography. They will not publish their methods or timelines.
- Google shipped a one-way post-quantum migration for Chrome's configuration signing key on November 21, eleven days before the NSA advisory.
- Bitcoin closed Friday at $48,256 after falling below $50,000. Glassnode called Thursday its largest capitulation day ever, with $4 billion in realized losses.
- A São Paulo judge ordered Google to pay 2 million reais, about $350,000, and shut 14 YouTube channels of fake AI doctors.
- Jensen Huang told the Senate on December 3 that computers with Nvidia chips are being smuggled. Nvidia's market value has fallen from $5 trillion to $3.6 trillion.
- OpenAI cut its funding target from $30 billion to $20 billion. It lost $13.5 billion last quarter.
- Goldman Sachs attributes 208,000 layoffs to AI since May 2023. The OECD says only 11% of AI-adopting employers cut staff.
- Google DeepMind published Lean formalizations of 27,940 papers with no blog post and no paper.

### Why This Edition Reads the Fine Print

The loud story is a warning about encryption. The durable story is the difference between what insiders were told and what the public received.

That gap repeats across today's stories. A lab discloses a discovery but not the method. A platform demonetizes a channel but does not remove it. A CEO denies diversion, then concedes it under oath. A company cuts revenue guidance by $20 billion in a month.

For the shape of the week, read the [weekly AI news roundup](https://blogs.thetrillioniar.me/blog/2026-12-07-ai-news-weekly-roundup-one-day-run-rate) and the [weekly AI news](https://blogs.thetrillioniar.me/weekly-ai-news) archive. For the month behind these numbers, the [monthly AI news recap](/monthly-ai-news) explains how AI got repriced in November. Every briefing since September sits in the [daily AI news](/daily-ai-news) archive.

## The Crypto Warning Got a Sequel, and the Labs Chose Silence

### The Joint Statement Confirmed the Discovery and Withheld It

Anthropic published a joint statement with OpenAI on December 5. It says researchers at both labs "separately found weaknesses in some of the cryptography that protects the internet" while testing unreleased models.

The statement calls the weaknesses mathematical and long-standing. It says they do not affect NIST's post-quantum standards and are not an immediate threat to the public.

Then it closes the door. Both companies "are not publishing our methods or exact discovery timelines." They restricted access to the findings and tightened security around their most capable models.

That is a notable sentence. The public is told a discovery exists, that it matters, and that the details will stay private.

### Google Moved Eleven Days Before the Warning

Chrome changed how it verifies its remote configuration on Saturday, November 21. The code review opened the night before at 9:02 PM Pacific and merged at 6:14 AM.

The new scheme combines ML-DSA-44 with ECDSA P-256. Once a browser stores a hybrid-signed seed, it permanently distrusts the old P-256 key.

The timing is the story. The NSA, CISA and the Office of the National Cyber Director published their advisory on December 2, eleven days later.

XDA found the change reached ChromeOS LTS in three hours and 14 minutes. In the previous year, only one other fix moved that fast.

Google has not said why it rushed the change. The company did sign the industry statement supporting the warning.

### The Part Nobody Will Confirm

One detailed analysis argues the NSA may have known about a P-256 weakness since 2015. It points to Suite B dropping P-256 and the agency resisting hybrid schemes.

That is inference, not evidence. The author says so directly, and no lab has confirmed it.

Cloudflare CEO Matthew Prince was blunter. He said to "assume anything that uses RSA or Elliptic Curve" is affected and that this is "no longer a drill."

Cloudflare moved its full post-quantum target from 2029 to 2027. Anthropic and OpenAI moved their own migrations to the first half of 2027.

The gap is the point. The government got a private briefing months ago. The public got a paragraph and a price chart.

### Sources

- [Joint statement from Anthropic and OpenAI on recent advances in cryptography](https://www.anthropic.com/news/joint-statement-cryptography), Anthropic, December 5, 2026
- [NSA advises immediate transition to post-quantum cryptography](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/), NSA, December 2, 2026
- [Google rushed to replace its P-256 signing key in Chrome 11 days before the NSA's AI cryptography warning](https://www.xda-developers.com/google-rushed-replace-cryptographic-signing-key-chrome-before-nsa/), XDA Developers, December 3, 2026
- [Did AI rediscover a cryptographic attack NSA had known since 2015?](https://an.dywa.ng/ecc.html), an.dywa.ng, December 4, 2026
- [Bitcoin drops below $50,000 for the first time in 2 years on fears AI will crack its encryption](https://www.cnbc.com/2026/12/04/bitcoin-price-today-quantum-fears.html), CNBC, December 4, 2026

## Brazil Sent Google a $350,000 Bill for Fake AI Doctors

### A Small Ruling With a Large Audience

Judge Andrea de Abreu ordered Google to pay 2 million reais, about $350,000, in collective damages. The ruling was made public this week.

The court ordered 14 YouTube channels shut down. They featured invented physicians pitching cures for diabetes and dementia to older Brazilians.

Brazil's Health Ministry identified 97 profiles between January 1 and July 10. The nonprofit CTRL+Z counted 70 million views across 29 Portuguese-language channels.

One video drew nearly 300,000 views and carried an AI disclosure.

### What Google Said It Had Already Done

Google told the court it had removed 94 of 118 reported addresses. It said 10 belonged to other platforms.

That left 14 channels. Google had stripped their ad revenue but said it found no clear grounds to remove them.

The company argued that deleting whole channels would amount to censorship. The judge found an organized fraud instead.

Both claims can be true in isolation. The court's point was that demonetizing a channel does not stop it from selling a digital guide or a supplement.

### The Remedy the Court Left Out

The plaintiffs asked for alerts to people who had watched the videos. The court did not order them.

That omission matters more than the fine. A takedown removes the video; it does not reach the medicine cabinet.

Comments cited in the ruling describe viewers who said they stopped prescribed medication. Their outcomes are unknown.

Google can appeal. The 14 channels are the smallest part of the case.

### Sources

- [Brazil Sends Google the Bill for YouTube's Fake AI Doctors](https://latinamericanpost.com/business-and-finance/brazil-sends-google-the-bill-for-youtubes-fake-ai-doctors/), LatinAmerican Post, December 5, 2026

## Nvidia Admitted the Chips Are Being Smuggled

### The Sentence That Reversed a Denial

Jensen Huang appeared before the Senate Banking Committee on December 3. Asked about diversion, he said: "Regretfully, I do believe that computers are being smuggled with our chips in it."

That is a change from Nvidia's public position. The company had denied that its restricted chips were reaching China.

In his written testimony, Huang said Nvidia "has not sold restricted chips to any customer it believed was diverting" them. One senator told him, "You sold out your country."

### A Belief Standard, Not a Fact

Read the written sentence closely. It is a claim about what Nvidia believed at the time of sale, not about where the chips ended up.

Huang also said "no company alone can stop smuggling." That may be true. It also lowers the bar for what Nvidia promises to detect.

The supply chain he described is real. Nvidia sells chips to system builders, which sell servers to clouds and data centers.

US controls have also targeted remote access. A chip can sit in Malaysia while a customer in Shenzhen logs in.

### The Customers Already Leaving

Reuters reported that Tencent, Alibaba and ByteDance are shifting Nvidia budgets to domestic chips. That is the demand response export controls were meant to cause.

Huawei said its next-generation AI chip will arrive in the first quarter of 2027, three quarters earlier than planned. DeepSeek will reportedly train its next major model on Huawei hardware.

Nvidia's market value has fallen from $5 trillion to $3.6 trillion. The decline started before the hearing and accelerated after it.

### Sources

- [Are Nvidia's AI chips still reaching China? What Jensen Huang's admission shows](https://www.euronews.com/2026/12/04/are-nvidias-ai-chips-still-reaching-china-what-jensen-huangs-admission-shows), Euronews, December 4, 2026
- [Huang says Nvidia chips were diverted to China, reversing denials](https://www.bloomberg.com/news/articles/2026-12-02/jensen-huang-admits-nvidia-ai-chips-were-diverted-to-china), Bloomberg, December 2, 2026
- [Tencent, Alibaba, ByteDance shift Nvidia budget to domestic chips after US curbs](https://www.reuters.com/business/retail-consumer/tencent-alibaba-bytedance-shift-nvidia-budgets-domestic-chips-after-us-curbs-2026-12-02/), Reuters, December 4, 2026

## OpenAI's Funding Round Shrank by a Third

### Thirty Became Twenty

OpenAI set out to raise $30 billion in September at a valuation above $1.4 trillion. It cut the target to $20 billion after weak demand, the Financial Times reported.

Investors cited opacity in the company's financials and the pace of cash burn. One adviser said none of their clients wanted the round.

OpenAI lost $13.5 billion last quarter. The FT noted that is more than all of Anthropic's operating losses in its lifetime.

### The Guidance Cut Investors Remember

In August, OpenAI told investors annualized revenue would reach about $70 billion. In September, it revised that to $50 billion.

The company ended November near $50 billion, roughly flat for two months. The revision was almost $20 billion in one month.

That history explains the present caution better than any macro story. The round is not shrinking because AI is unpopular. It is shrinking because the numbers moved.

### What Anthropic's IPO Changed

Anthropic raised $81 billion in its IPO at a $1.5 trillion valuation. One investor told the FT that "the biggest loser from Anthropic's IPO is OpenAI."

Anthropic built its position in enterprise agents and coding tools. OpenAI's consumer lead has not translated into the same revenue per user.

Both facts are uncomfortable for the IPO story OpenAI has been telling. A public listing needs predictable revenue, not annualized adjectives.

### Sources

- [OpenAI Is Struggling to Raise Capital: "Air has come out of the bubble"](https://futurism.com/artificial-intelligence/openai-financial-trouble), Futurism, December 2, 2026
- [Fears over OpenAI missing revenue targets prompt tech sell-off](https://www.theguardian.com/technology/2026/dec/04/openai-missing-revenue-target), The Guardian, December 4, 2026
- [OpenAI's annualized revenue $20 billion less than previously signaled](https://finance.yahoo.com/technology/article/openais-annualized-revenue-20-billion-lower-than-prior-investor-estimates-174058048.html), Reuters, October 8, 2026

## Goldman Counted 208,000 AI Layoffs. The Quiet Part Is Age.

### The Industries Already Showing Damage

Goldman Sachs strategist Sarah Dong published the estimate on December 2. Her team attributes 208,000 corporate layoffs to AI since May 2023.

October alone accounted for 1,200. The weakness clusters in marketing, graphic design, customer service and parts of tech.

Young tech workers now have a higher unemployment rate than tech workers overall, Dong found. More than half of Russell 3000 IT companies mentioned AI and labor together on third-quarter earnings calls.

### The OECD Number That Cuts the Other Way

The OECD's latest employment survey found that only 11% of employers adopting AI cut headcount in the past year. AI-using employers were more than three times as likely to report adding staff.

That is a useful brake on the panic. It also does not settle the argument, because the aggregate hides who is being cut.

When AI did contribute to reductions, younger workers were hit hardest. Nearly half of those employers said so; 9% said the opposite.

### Why Entry-Level Jobs Matter Most

An economy can show a healthy payroll number while closing its front door. Entry-level roles are how people accumulate the experience that makes them senior.

Goldman's 208,000 is a cumulative estimate, not a monthly trend. It may include cuts that would have happened anyway.

The honest reading is narrower. AI is not replacing the workforce. It is changing who gets hired first, and that is harder to measure.

### Sources

- [Goldman Sachs is seeing the first signs of AI taking American jobs](https://finance.yahoo.com/markets/article/goldman-sachs-is-seeing-the-first-signs-of-ai-taking-american-jobs-191438734.html), Yahoo Finance, December 2, 2026
- [OECD Employment Outlook 2026](https://www.oecd.org/employment-outlook/), OECD, 2026

## DeepMind Formalized 28,000 Papers, Which Makes the Crypto Claim Less Crazy

### What the Release Contains

Google DeepMind published Formal Papers on December 5. It contains Lean 4 formalizations of roughly 27,940 math and computer science works.

The code sits in 42 repositories and a shared library called PaperLib with more than 85,000 Lean files. Each project compiles without "sorry," Lean's placeholder for an unproven step.

The 2026 repository alone holds nearly 5,500 works. More than 90% of the collection dates from 2021 or later.

There was no blog post and no paper. The code appeared on GitHub with a README that says "Expect Mistakes."

### Why It Connects to the Encryption Story

Lean checks that a proof follows from its stated assumptions. It cannot check that the assumptions match what the author meant.

DeepMind's notes flag thousands of missing hypotheses and ambiguous definitions. In some cases the system builds a counterexample and proves a corrected theorem.

That is the same skill the crypto story depends on. A model that can formalize and repair human mathematics can also find gaps in elliptic curve assumptions.

Nobody at Anthropic, OpenAI or DeepMind has connected the two publicly. The timing is suggestive, not proof.

### The Check That Is Still Missing

DeepMind uses "megatheorems" as axioms for results that would need large amounts of missing theory. A mistake in one would not be caught.

Several papers are formalized from their first arXiv version, not the latest. The notes can also reflect the AI's own translation errors.

So the release is not an audit of mathematics. It is a very large, very useful draft that mathematicians now have to check.

That is still a capability jump. And it is the kind of capability that makes a quiet cryptography warning more credible.

### Sources

- [Google DeepMind Releases AI-Generated Lean Formalizations Of Nearly 28,000 Math And Computer Science Papers](https://officechai.com/ai/google-deepmind-releases-ai-generated-lean-formalizations-of-nearly-28000-math-and-computer-science-papers/), OfficeChai, December 5, 2026
- [google-deepmind/formal-papers](https://github.com/google-deepmind/formal-papers), GitHub, December 5, 2026

## Also Today: A $76,000 Alert and a 0.74-Bit Model

### Google Cloud Billed a Developer for a Late Alert

A developer reported that a Vertex AI budget alert with a 20-minute threshold fired about 10 hours late. The bill reached $76,000.

The case is a Reddit post, not a court finding. It is still the clearest example this week of the gap between a console setting and a bill.

### Qwen4 Ran at 0.74 Bits and Still Lost Quality

A third-party build compressed Qwen4-35B-A3B to 0.74 bits per weight. It runs natively at that size but trails the full model on quality.

The result matters for local AI. Sub-1-bit weights could put larger models on smaller machines, but only if the loss stays acceptable.

### SK Hynix Walked Away From a $45 Billion Plant

Reuters reported that SK Hynix dropped a planned $45 billion NAND factory in New York. The project had been a marker of the US chip buildout.

Memory is the quiet constraint on AI compute. A canceled plant is a supply signal, not just a real estate story.

### Sources

- [Google sent me to collections: GCP's 20-min AI alert fired 10h late ($76K bill)](https://www.reddit.com/r/googlecloud/comments/1yazk1p/google_sent_me_to_collections_20min_vertex_ai/), Reddit, December 4, 2026
- [Sub-1-Bit Qwen4-35B-A3B: It Runs Natively at 0.74 Bits. It Isn't Good Enough Yet](https://blog.aitherium.com/blog/sub-1-bit-qwen4-35b-littlebit2-awzeal), Aitherium, December 5, 2026
- [SK Hynix drops plans for $45 billion NAND factory in New York](https://www.reuters.com/business/media-telecom/sk-hynix-drops-45-billion-nand-factory-plan-upstate-new-york-sources-2026-12-04/), Reuters, December 4, 2026

## The Bottom Line

### Four Numbers to Remember

Eleven days: the gap between Google's Chrome change and the public crypto warning. $350,000: the fine Google may pay for 14 fake-doctor channels.

208,000: the layoffs Goldman attributes to AI. 27,940: the papers DeepMind formalized in silence.

Each number is a disclosure that arrived late, partial or without context. That is the pattern worth watching.

### What to Watch Next

Watch whether Google explains the Chrome change. Watch whether the São Paulo ruling survives appeal. Watch whether OpenAI closes the $20 billion round at the lower valuation.

Watch the first quarter of 2027, when Anthropic, OpenAI and Cloudflare plan to finish their cryptography migrations.

### Where to Follow This

Yesterday's briefing covered [Nvidia's late filing and OpenAI's flat revenue](/blog/2026-12-05-ai-news-nvidia-auditor-openai-revenue). The [December 4 edition](/blog/2026-12-04-ai-news-encryption-hidden-ledger) covered the first encryption warning and the hidden ledger behind it.

The weekly roundup runs every Monday, and the monthly recap runs on the first. Both archives are linked at the top of this edition.

## FAQ

### Did Anthropic or OpenAI say which cryptography was broken?

No. The joint statement confirms weaknesses in widely used cryptography but withholds the methods and exact discovery timelines. It says the findings do not affect NIST's post-quantum standards.

### Was Bitcoin's drop a rational response to the warning?

Bitcoin fell below $50,000 and closed Friday at $48,256. Glassnode called Thursday its largest capitulation day ever, with $4 billion in realized losses. Analysts quoted by CNBC said the move was not entirely rational.

### Did Google break the law in Brazil?

A São Paulo judge found an organized fraud and ordered Google to pay about $350,000 in collective damages. Google can appeal. The company argued that removing entire channels would amount to censorship.

### Did Nvidia admit selling restricted chips to China?

Not exactly. Jensen Huang said computers containing Nvidia chips are being smuggled. In writing, he said Nvidia did not sell to customers it believed were diverting chips.

### What is Lean, and why does 27,940 papers matter?

Lean is a proof assistant that checks every logical step of a mathematical argument. DeepMind used it to formalize nearly 28,000 papers, creating the largest machine-checkable corpus of its kind.
