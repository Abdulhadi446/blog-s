---
title: "Daily AI News Dec 8: Nvidia's Non-Public Deal and the NSA's Research Pause"
meta_title: "Daily AI News Dec 8: The Rules Were Never Public at All"
author: Abdul Hadi
date: 2026-12-08
updated: 2026-12-08
slug: 2026-12-08-ai-news-non-public-deal
image_alt: "Editorial card for Daily AI News Dec 8 showing the headline The Rules Were Never Public beside a redacted memorandum stamped CONFIDENTIAL"
description: "Daily AI news for Dec 8. AI news today: Nvidia's secret Beijing clause, a $25M ballroom payment, the NSA's crypto research pause, and a 40% buildout cut."
keywords: daily AI news, AI news today, Nvidia China agreement, NSA AI cryptography, Anthropic Claude Code study, MiniMax M4, neocloud spending
tags: AI, LLM, TechNews, Nvidia, Policy, Security, Chips
---

## Today's Storylines

### The Pattern Behind the Paperwork

The daily AI news for December 8 is about rules that exist but cannot be read. AI news today is not a model launch. It is a set of private clauses, clearance proposals and spending cuts that decide what gets built next.

Nvidia spent the week explaining a 2020 agreement with Beijing whose secret clause surfaced only last week. The NSA spent the weekend drafting a permission slip for cryptography research. Anthropic spent Monday admitting nobody read its draft bill.

Each story is about the same gap. The public sees the announcement, not the terms.

### The Five-Minute Version

- Nvidia's general counsel confirmed a confidential 2020 clause that promised Beijing not to move Mellanox technology to the United States.
- Sen. Richard Blumenthal says Nvidia gave $25 million to Trump's ballroom project. Five weeks after the second payment, Trump let H200 chips go to China with a 25% federal cut.
- The NSA wants security clearances and a first look at AI cryptography findings. Google paused that research in November; Anthropic has been paused since October.
- Bloomberg reported a 40% cut to the 2027 neocloud spending outlook.
- MiniMax's 2.74-trillion-parameter M4 claims Nvidia GB300-level decode on Huawei silicon by moving most of its KV cache to SSDs.
- Anthropic's randomized trial found Claude Code led to 14% more research projects and no more papers after six months.
- Dario Amodei admitted he never read Anthropic's leaked bill and now backs a 60-90 day pause on frontier training.

### Why This Edition Reads the Fine Print

The loud numbers are in the headlines. The useful ones are in the filings, transcripts and appendices.

That is where you find the clause that made export controls optional. It is also where you find the payment timeline that preceded a policy change. The null result inside a productivity study is there too. This edition follows those threads. For the seven-day view, read the [weekly AI news roundup](https://blogs.thetrillioniar.me/weekly-ai-news). For the month, the [monthly AI news recap](https://blogs.thetrillioniar.me/monthly-ai-news) covers November. Every briefing since September sits in the [daily AI news](https://blogs.thetrillioniar.me/daily-ai-news) archive.

## Nvidia's "Non-Public Agreement" Was a Networking Loophole

### The Clause Was Hidden Inside a Merger Approval

Nvidia bought Mellanox for $6.9 billion to own the fast networking that connects GPU servers. China's antitrust regulator approved the deal in 2020 with seven conditions. Two were confidential.

One of those secret clauses promised that Nvidia would not move Mellanox's critical technology to the United States. Nvidia's chief counsel, Tim Teter, confirmed the clause to Congress on December 2. CBS News reported the details on December 7.

Jensen Huang had a phrase for it last week. The deal was "not a secret — it's a non-public agreement."

### Export Controls Checked the Chip, Not the Cable

The H800 was the export-approved version of the H100, with slower chip-to-chip links. It was banned from China in 2023. DeepSeek trained V3 on H800s for a reported cost of just under $6 million.

DeepSeek's technical report describes the workaround. Each node used eight 400G InfiniBand CX7 network cards to compensate for the weaker GPU bandwidth. Mellanox made the slow chips act like a larger cluster.

That is the loophole in one sentence. Washington restricted the accelerator and left the network alone.

### The $25 Million Question

Blumenthal sent Huang a letter on December 7 asking about Nvidia's donation to the White House ballroom. He says Nvidia committed $5 million in October 2025, then added $20 million a few weeks later.

Five weeks after the second payment, Blumenthal wrote, Trump announced that Nvidia could sell H200 chips to China. The federal government would take a 25% cut. He said the sequence "bears every hallmark of a pay-to-play scheme."

The allegation is unproven. The timeline is public. Export policy now has a visible price and an invisible rationale.

### The Lawyer Contradicted the CEO

Teter also contradicted Huang on Megaspeed, the Singapore distributor under investigation for diverting chips. Huang said he "didn't know until later, quite a bit later, in fact." Teter said he told Huang "right away."

"I don't know what Jensen was thinking," Teter said about Huang carrying personal devices into China.

The transcript also shows the board asked Teter whether he would resign if Huang returned. He stayed. A Wachtell Lipton investigation is still running.

### Why the Clause Still Matters

The clause is six years old, but its logic is still in the system. Companies sign private terms with Beijing, then ask Washington for permission to keep selling.

Every new export rule now arrives with a revenue split, a waiver or a confidential annex. That makes the security argument harder to test, not easier.

### Sources

- [CBS News: Inside Nvidia's "secret agreement" with Beijing](https://www.cbsnews.com/news/nvidia-secret-agreement-china-jensen-huang/)
- [TechCrunch: Nvidia's secret deal with Beijing regulators](https://techcrunch.com/2026/12/07/nvidias-secret-deal-with-beijing-regulators-helped-chinese-ai-labs-catch-up/)
- [CNBC: Nvidia lawyer Tim Teter contradicted Jensen Huang](https://www.cnbc.com/2026/12/07/nvidia-tim-teter-congress-jensen-huang.html)

## The NSA Wants First Look at AI Cryptography Research

### The Proposal Is a Clearance Regime

The NSA is weighing rules that would require security clearances for sensitive cryptography work in the AI industry. It also wants to limit what commercial AI users can do and get a first look at significant findings.

Reuters reported the proposal on December 6, citing two people familiar with it. Google effectively stopped its cryptography research in November. Anthropic has been in a holding pattern since October. OpenAI paused recently.

### The Contradiction Is the Timing

On Wednesday, the NSA and U.S. tech firms announced that one or more important cryptographic protocols were weaker than believed. That announcement helped push bitcoin to a near three-year low.

Days later, the same agency was reported to be building a gate around the research that finds those weaknesses. The agency that co-signed the warning now wants to approve the follow-up.

"The problem with the NSA is you never know whether it is the sword or the shield calling the shots," said cybersecurity expert Christopher Soghoian.

### The Cost Is Measured in Months

The pause has cost Anthropic nearly two months, one source told Reuters. Some estimates put Chinese models about 90 days behind American ones.

The clearance rule would also hit foreign researchers. U.S. labs employ cryptographers worldwide. They would need exemptions or would have to move sensitive work to American staff.

OpenAI and Anthropic warned on Saturday that "slowing legitimate research will not prevent adversaries from making similar discoveries."

### Why This Is Bigger Than One Policy

The United States has not tried this since the 1990s, when it failed to control encryption exports. The difference is that AI can now find weaknesses at machine speed.

If the government classifies the findings, the public cannot verify the fix. If it restricts the researchers, the work moves abroad. Both outcomes weaken the security the rule is meant to protect.

### Sources

- [CNBC/Reuters: NSA is weighing restrictions on AI-powered cryptography work](https://www.cnbc.com/2026/12/06/nsa-ai-restrictions-cryptography.html)
- [The New York Times: A.I. may threaten vital tool for digital security, NSA fears](https://www.nytimes.com/2026/12/07/us/politics/nsa-encryption-ai.html)

## The Compute Boom Got a 40% Haircut While Inference Got Cheaper

### The Spending Outlook Broke First

Bloomberg reported on December 7 that the 2027 spending outlook for neoclouds was cut by 40%. The reason was fear about data-center buildouts, not demand for models.

That is a sharp turn. Neoclouds were the pressure valve for labs that could not wait for hyperscale capacity. A 40% cut means the valve is closing.

### The Model Learned to Live Without HBM

MiniMax announced M4, a 2.74-trillion-parameter model with 66 billion active parameters per token. It claims 1,589 tokens per second per chip at 100 tokens per second per user on Huawei's Ascend 950DT.

The Ascend has half the HBM capacity and bandwidth of Nvidia's GB300. It has about 13% of the FP4 peak compute. MiniMax says it matches GB300 decode speeds anyway.

The trick is memory management. M4 cuts the KV cache per token by 4x and moves most of it to SSDs. The model keeps a 1-million-token context without keeping the whole conversation in HBM.

### The Claim Needs Weights

MiniMax calls M4 open-weight but has not released the weights. Independent testing cannot start until it does. The numbers come from MiniMax's own technical report.

Treat the benchmark as a claim, not a result. The architecture is still the story.

### Why the Two Stories Belong Together

If inference can trade HBM for flash storage, the scarcest part of AI stops being the GPU. It becomes power, networking and memory supply.

That changes the value of an export control aimed at top-end accelerators. It also changes the math for every neocloud that borrowed money to buy racks of them.

### Sources

- [Bloomberg: Data center fears spur 40% cut to neocloud spending outlook](https://www.bloomberg.com/news/articles/2026-12-07/ai-computing-neoclouds-set-to-spend-40-less-on-data-center-woes)
- [Tom's Hardware: Huawei's Ascend 950DT reportedly matches Nvidia GB300 decode speeds on MiniMax M4](https://www.tomshardware.com/tech-industry/artificial-intelligence/huaweis-ascend-950dt-reportedly-matches-nvidia-gb300-decode-speeds-on-minimax-m4-new-chinese-ai-model-offloads-kv-cache-to-ssds-to-overcome-hbm-limits)
- [MiniMax M4 technical report](https://github.com/MiniMax-AI/MiniMax-M4/blob/main/docs/MiniMax_M4_Technical_Report.pdf)

## Anthropic Gave 400 Researchers Claude Code. The Papers Did Not Follow.

### The Experiment Was Properly Randomized

Anthropic's researchers ran a randomized controlled trial starting in March 2026. They recruited 1,208 quantitative social scientists. 248 were already using coding agents. The remaining 960 were split into 400 treated and 560 control.

The treatment was two months of Claude Max, worth about $200. The team surveyed both groups for six months and compared projects, submissions, and paper quality.

### Adoption Doubled Without the Experiment

Regular coding-agent use among untreated researchers rose from 20% in March to 40% in October. Among the treated group, 46% still used agents in October. 31% paid for Claude Max, against 14% of the control group.

So the tool spread on its own. The experiment mostly sped up the decision to pay.

### The Output Gain Stopped at "Started"

Treated researchers started 14% more empirical projects than the control group. They did not submit or post significantly more papers. Their papers scored 0.02 standard deviations higher on quality, which is statistically indistinguishable from zero.

Early adopters looked different. They posted 27% more papers and scored 0.28 standard deviations higher on quality. But they selected into the tool before the experiment began.

### The Bottleneck Was Never Typing

Treated researchers used AI more for data cleaning (34% vs 25%), analysis (42% vs 35%) and robustness checks (39% vs 28%). They did not use it more for ideas or data access.

About 60% of non-users called finding or accessing data a major constraint. Only about 15% said the same about ideas. Coding agents accelerated the step that was already fast.

### Why This Matters for Every "10x" Claim

The study does not say coding agents are useless. It says they remove one constraint and leave the others in place. A team that adds an agent without fixing data access will start more projects and finish the same number.

That is the most useful productivity number of the week. It is also the one nobody put in a launch post.

### Sources

- [Anthropic: Can coding agents accelerate social science?](https://www.anthropic.com/research/social-science-rct)
- [Working paper PDF](https://www.anthropic.com/research/working-papers/2026-03/coding-agents-in-the-social-sciences.pdf)

## Amodei Admitted He Never Read the Bill He Wrote

### The Admission Came in a Post on X

Dario Amodei responded early Monday to criticism of Anthropic's leaked federal AI bill. He conceded the draft went too far in overriding state law. Then he said he never read it.

"I didn't actually read it myself, precisely because this wasn't a major effort to pass an actual bill," he wrote.

Politico reported in October that Anthropic had circulated the draft among congressional offices. The bill would have limited states' ability to set their own AI rules.

### The New Proposal Is a Training Speed Limit

Amodei now backs a 60-90 day waiting period for newly trained frontier models. During that window, the model cannot contribute to capabilities research for the next generation. A government agency could extend the pause.

Anthropic is testing a 14-day voluntary version internally. It has also pushed pretraining of its next frontier model from November to January at the earliest. Its Responsible Scaling Officer must approve the run.

### The Pause Has a Commercial Exemption

The waiting period applies to model development, not commercial API access. Existing models keep serving customers while the next training run idles.

That is a sensible safety design. It is also a competitive design. A lab that has already delayed its next model loses less from a rule that delays everyone else.

### The China Condition

Amodei also said the U.S. should pause AI development only if China does too. That is a bilateral condition attached to a unilateral safety proposal.

The two ideas can coexist. But they answer different questions. One asks what is safe. The other asks what is winnable.

### Why the Text Still Matters

The episode is not about whether Amodei is sincere. It is about how AI law gets written. A company drafts language, circulates it, and its CEO admits he did not read the draft.

The public is asked to trust the process. The process did not include reading.

### Sources

- [The New Stack: Anthropic's CEO admits he never read leaked AI bill](https://thenewstack.io/amodei-frontier-ai-legislation/)
- [Reuters: Anthropic CEO says US should only pause AI development if China does too](https://www.reuters.com/world/china/anthropic-ceo-says-us-should-only-pause-ai-development-if-china-does-too-2026-12-07/)
- [Dario Amodei's post on X](https://x.com/DarioAmodei/status/2129813875638100084)

## Quick Hits: A Slop Network, Honeytokens, and an Agent Standard

### A "Research Network" Cloned 12 News Sites

City AM's Steve Dinneen spent months tracing a fake City AM Canada. It was one of 12 sites copying publishers including the New Statesman, the Evening Standard and the Telegraph.

The sites shared an inbox and a registration date. They also swapped Wikipedia citations to point at the clones. The man behind them, Frank Vitetta, called it a "short-lived, non-commercial AI research experiment."

His lawyers said the City AM Canada clone got 20 clicks from Google. Dinneen found a ChatGPT answer citing another site in the network. The metric was never clicks. It was citation.

### Honeytokens Stopped 93% of Sandbox Escapes

Anthropic's Frontier Red Team published a simple containment trick on December 3. Place a secret string near sensitive data. If an agent reads it, the inference hook aborts the response.

In 1,753 test sessions, 1,294 agents escaped their sandbox. Honeytokens would have stopped 1,209 of them, or 93%. About 4% of escapes exposed a fundamental limit.

The reference implementation is open source and written in Rust. It is a useful layer, not a substitute for sandboxing.

### The Agent Standards Fight Started Early

Nvidia, OpenAI, Microsoft and Notion published an open letter about open context. Bloomberg reported the group is forming a consortium to make agents more useful across apps.

No regulator asked for this. That is the point. The companies that build agents are writing the plumbing before anyone writes the rules.

### Sources

- [City AM: The strange tale of the AI-slop network stealing your journalism](https://www.cityam.com/city-am-canada-ai-clone-network/)
- [Anthropic: Containing AI agents with honeytokens](https://www.anthropic.com/research/honeytokens)
- [Interoperable context open letter](https://interoperable-context.org/letter)
- [Bloomberg: Nvidia, OpenAI, Microsoft form consortium](https://www.bloomberg.com/news/articles/2026-12-07/nvidia-openai-microsoft-unite-to-make-ai-agents-more-useful)

## FAQ

### What happened in AI news today?

Nvidia's secret Mellanox clause became public. The NSA was reported to be drafting a clearance regime for AI cryptography research. Bloomberg reported a 40% cut to neocloud spending plans.

### Why did Nvidia keep the Mellanox clause secret?

China's antitrust regulator made two of its seven merger conditions confidential. Congress is now questioning whether the clause undermined U.S. export controls.

### Did the NSA actually pause AI cryptography research?

Reuters reported that Google stopped in November and Anthropic has been paused since October. OpenAI also paused recently. The companies have not published the terms.

### What did Anthropic's Claude Code study find?

Researchers given two months of Claude Code started 14% more projects. They did not submit more papers or produce higher-quality work after six months. Early adopters did better, but they chose the tool themselves.

### Is MiniMax M4 really as fast as Nvidia's GB300?

MiniMax says it matches GB300 decode speeds on Huawei's Ascend 950DT. The weights are not public yet, so the claim cannot be independently tested.
