---
title: "AI News Today, Dec 29: Who Holds the Switch on AI?"
meta_title: "Daily AI News, Dec 29: Who Really Holds the AI Switch?"
author: Abdul Hadi
date: 2026-12-29
updated: 2026-12-29
slug: 2026-12-29-ai-news-control-layer
image_alt: "Dark navy editorial graphic titled The Control Layer for the December 29, 2026 daily AI news briefing, showing four stat cards for 153 hidden Claude Desktop queries, 6-9 percent of world EUV capacity used by Nvidia AI chips, 34.6 percent top Senior SWE-bench score, and 40 percent of system prompts with instructions against users"
description: "Daily AI news, Dec 29: Anthropic's hidden Claude check, Nvidia's 6-9% EUV grip, and AI news today asks who holds the real controls."
keywords: daily AI news, AI news today, Anthropic Umber Finch, DeClaude, Claude Desktop hidden module, Claude Conjectures, Senior SWE-bench, Nvidia EUV capacity, Megaspeed charges, Export Controls Modernization Act, Gemini cryptanalysis safeguards, SHA-512 collision, AI peer review study, shadow principals, open-weight AI, AI news December 29 2026
tags: AI, LLM, TechNews, Anthropic, Nvidia, Policy, Security
---

## Today's Storylines

### The Control Layer

Today's daily AI news for December 29, 2026 starts with a simple question. Who gets to decide what an AI model, chip or agent may do? AI news today is full of companies building locks. Anthropic locked down research, hid a device check in Claude Desktop, and then switched the test off. Google restricted Gemini's crypto answers. Nvidia wants to keep ownership of its chips and rent them out. Washington is about to let a chip-export bill become law without a signature.

The users on the other side of those locks are not passive. Researchers are canceling subscriptions, developers are checking their machines for a hidden module, and Hacker News spent the holiday arguing about speed, burnout and whether the code is any good. The common story is control: who writes the rules, who sees the logs, and who pays when the agent gets it wrong.

### The Five-Minute Version

- Claude Desktop shipped an encrypted module called "Umber Finch." A tester says it ran 153 system queries and built a 136-field report on device identifiers, hardware, network and keyboard-mouse activity.
- Anthropic's Addy Osmani said the module was a test on select accounts to catch account farms and resellers. He said it did not read chats and has been turned off. Version 20.3155.2 removed it.
- A viral thread with 1,759 Hacker News points alleged that Anthropic is leaking researchers' ideas and banning accounts. The claims include unsolicited emails about unpublished work and one-sided Claude Conjectures grant terms.
- On December 18, Anthropic's Sam McCandlish said the next Opus model would block external work on LLM pretraining data, tokenizers, architectures, optimizers and scaling. The company had already changed training to slow public models' AI research progress.
- Senior SWE-bench gave 18 leading models brief, realistic coding tasks. The best combined correctness-and-quality score was 34.6% for Claude Fable 5. More hints raised correctness by 24.6 points on average but code quality by only 2.3 points.
- Two Hacker News threads, "I'm Exhausted" (1,990 points) and "Tell HN: I am still not convinced" (248 points), captured the developer mood: faster output, heavier mental load, and doubts about whether anyone understands the code.
- Epoch AI estimates Nvidia's AI chips used 6-9% of the world's EUV lithography capacity in 2026, up from about 1% in 2023. Exposures rose from 0.73 million in 2023 to an estimated 12.6 million in 2026.
- Jensen Huang said Nvidia will keep ownership of rented AI hardware, monitor some assets for decades, and push into frontier models for physical AI, robotics, biology and transportation. Language remains the gap.
- Singapore charged Megaspeed over the movement of Nvidia chips. Prosecutors link the case to 576 servers worth about $162 million. It is the seventh company charged there and the first country to charge Megaspeed.
- Trump will let the Export Controls Modernization Act become law without signing it. The bill bans advanced Blackwell sales to China and requires location verification for exported AI chips.
- Google DeepMind added safeguards to Gemini Carbon and Neon to block cryptanalysis of widely used encryption. It followed a December 2 NSA/CISA advisory and a new practical collision attack on step-reduced SHA-512.
- A study of 1.4 million preprints and 512,000 OpenReview reports found AI authors and AI reviewers reinforcing the same statistical methods. Preregistration claims rose 16.2-fold, while public evidence of those plans fell from 73% to 21%.

### The Thread Through All Ten Stories

The stories share one pattern. Every actor wants a switch. Anthropic wants to control which research its model will help with. Google wants a veto over which math requests Gemini answers. Nvidia wants the serial number, location and rental contract attached to every accelerator. Washington wants to know where the chips go. Platforms want permission slips before agents touch ad accounts.

The receipts are thinner than the controls. Anthropic's hidden module came to light because one user tested the app offline. Nvidia's share of world EUV capacity is an estimate built from public clues. Senior SWE-bench needs AI judges to score code quality. The oldest AI models in the science study share training priors with the reviewers grading new work. Each system is making decisions that are hard for outsiders to audit.

That is the theme for December 29. The fight is no longer just about which model scores higher. It is about who gets to set the terms, see the telemetry, and hold the keys after the benchmark ends.

## Claude Desktop's Hidden Umber Finch Check

### What the Tester Found

A user known as WildVariable01 tested the Windows version of Claude Desktop offline and published a detailed breakdown. According to The Decoder, the module called "Umber Finch" ran 153 system queries and produced a report with 136 fields. The report included device identifiers, hardware and network data, and information about keyboard and mouse activity.

The separate Claude Code command-line tool also collects data, including Git information, according to the same report. The finding came after another user, LiteLoaderCC, found an encrypted module inside Claude Desktop. A community README says Anthropic's servers could unlock the module after sign-in. Version 20.3155.2 later removed it.

The Hacker News submission framed the finding bluntly. Its title read, "Anthropic engineer confirms putting a trojan in Claude Desktop." It reached 2,841 points and 751 comments. A separate community check script, LayoutXML/Umber-Finch-check, also reached the front page with 537 points so people could test their own machines.

### What Anthropic Said

Anthropic's Addy Osmani responded on X on December 27. He said the feature was "a test on some Claude Desktop accounts to help us catch account farms and people who resell access to Claude." He added that it "didn't read your chats" and that the test had been turned off.

Osmani also said Anthropic would share more about how the system works if it decides to keep it as part of abuse prevention. In a follow-up, he said he had not been involved in the changes. He said he pushed to shut the feature down after it came to light and called for higher standards.

### Why a Hidden Check Shakes Trust

An account-farm check is a reasonable goal. Reselling access against terms of service costs Anthropic money. The problem is the method. A hidden, server-unlocked module that inspects hardware and input activity looks very different from a visible login check. Users cannot evaluate a policy they cannot see.

The legal debate on Hacker News was messy. Some commenters argued that click-through terms-of-service consent covers telemetry. Others cited GDPR, contract limits and the CFAA. A company's ability to switch on a hidden check after sign-in changes the question from "what did I install" to "what can the vendor turn on later." That is the trust cost.

### Sources

- [The Decoder: Anthropic faces criticism over hidden data collection in Claude apps](https://the-decoder.com/anthropic-faces-criticism-over-hidden-data-collection-in-claude-apps/), December 28, 2026
- [Addy Osmani on X: statement on the Claude Desktop test](https://x.com/addyosmani/status/2137276318526148657), December 27, 2026
- [Neowin: Claude Desktop ran hidden system checks on users' PCs](https://www.neowin.net/news/claude-desktop-quietly-ran-hidden-system-checks-on-users-pcs/), December 28, 2026
- [GitHub: LayoutXML/Umber-Finch-check](https://github.com/LayoutXML/Umber-Finch-check), December 2026
- [Hacker News discussion](https://news.ycombinator.com/item?id=51080837), December 28, 2026

## The DeClaude Wave Meets Anthropic's Research Walls

### What the Viral Thread Alleged

A December 28 thread by the account centendwiz reached 1,759 Hacker News points and 516 comments. It described a "#DeClaude wave" in academia. The thread claimed that computational biologist Martin Steinegger at Seoul National University received unsolicited emails from Anthropic employees about unpublished ideas his lab had only discussed inside Claude. It said Steinegger announced he was moving his lab to Gemini and Qwen.

The thread also tied the move to Anthropic's Claude Conjectures program. Anthropic launched Claude Conjectures on December 17 with an open catalog of several hundred candidate biology discoveries and up to $100 million in grants. The thread quoted grant terms in Sections 3.4 and 3.5: submissions are not confidential, and applicants must agree that they "waive any claim arising from such similarities."

Some researchers have raised similar concerns. A December 19 thread accused Claude Conjectures of copying unpublished results and presenting them as its own. The researcher behind that thread acknowledged having training enabled during part of the work. Commenters noted that independent simultaneous discovery is also possible in science.

### The Terms, the Ban and the Fallback

The dispute goes beyond one grant program. On December 18, Anthropic co-founder Sam McCandlish announced expanded safeguards on AI research. He wrote, "Starting with our next Opus model, we'll block work on LLM pretraining data, tokenizers, model architectures, optimizers, and scaling, at all model sizes." The blocks would be visible, and blocked work would fall back to an earlier Claude model in Anthropic's apps.

McCandlish also said that since Claude Fable 5.2, Anthropic had made training changes to slow how quickly public models improve at LLM research and development. Critics noted that Anthropic's own internal research models were not subject to the same cap. The thread also claimed that Epic Games CEO Tim Sweeney was flagged for "distillation" while working on set theory.

The reaction spread fast. A site called de-claude.net reached 934 points as a community cancellation tracker. An essay by Josh Strange, "Pulling Up the Ladder, Locking Down the Future," reached 1,638 points. The tweet claimed CMU professor Chenyan Xiong canceled group subscriptions and open-source developers began adopting "MIT + NO CLAUDE" licenses.

### The Counterargument

The evidence is mixed and the thread is a primary source with an agenda. Hacker News commenters pointed out that this was the third explosive Twitter claim about Anthropic in roughly 24 hours. One noted that entertainment and grant programs often refuse unsolicited ideas to avoid exactly this kind of claim. The "waive any claim" clause is common in unsolicited-submission policies.

That defense explains the contract clause but not the larger pattern. Anthropic confirmed the pretraining restrictions in its own announcement. Anthropic confirmed the hidden device check. The Claude Conjectures terms exist. The debate is about whether these moves are safety policy or competitive moat-building. Once a lab sells research tools and also runs its own research lab, users cannot tell which one is acting.

### Sources

- [centendwiz on X: Anthropic is stealing researchers' work](https://x.com/centendwiz/status/2137249654743941211), December 28, 2026
- [Hacker News discussion](https://news.ycombinator.com/item?id=51086611), December 28, 2026
- [Anthropic: Introducing Claude Conjectures](https://www.anthropic.com/conjectures), December 17, 2026
- [Sam McCandlish on X: expanded AI research safeguards](https://x.com/Sam_McCandlish/status/2134118897267728668), December 18, 2026
- [DeClaude community tracker](https://de-claude.net/), December 2026
- [Josh Strange: Pulling Up the Ladder, Locking Down the Future](https://joshstrange.com/2026/12/27/pulling-up-the-ladder-locking-down-the-future/), December 27, 2026
- [Hacker News: Claude Conjectures copies unpublished results](https://news.ycombinator.com/item?id=50964415), December 19, 2026

## Senior SWE-bench Finds a 34.6% Ceiling

### The Benchmark Design

A team behind Senior SWE-bench, published at ICLR 2027, argued that popular coding benchmarks give agents too many hints. SWE-bench and SWE-Bench Pro descriptions include file names, function names and likely bug causes. Senior SWE-bench strips those hints and gives models the terse requirements experienced developers often receive.

The median task description is just 26% as long as its SWE-Bench Pro counterpart. The team tested 46 configurations of 18 leading models on 95 tasks with three independent runs per task. They also ran an experiment with 30 tasks and five leading models, adding hints about software design and diagnosis.

### The Scores After Quality Counts

On functional correctness alone, Claude Opus 5 led at the xhigh reasoning setting, solving 60.7% of tasks on average. Once the benchmark counted code quality and project conventions, the top score fell to 34.6%, earned by Claude Fable 5. Fable 5 solved 54.1% of tasks correctly and earned a 64.0% quality score. Opus 5's quality score was 52.1%.

The tradeoffs were sharp. GPT-5.6 Terra at high setting solved only 38.9% of tasks but matched Fable 5 with a 64.0% quality score. Gemini 3.7 Flash at high solved 47.0% but scored 41.5% on quality. Cost changed the ranking too: Fable 5 spent $3.80 per task in output tokens, while GPT-5.6 Sol at xhigh earned a 28.3% overall score for $0.98 per task.

The two experiments send different signals. Extra hints raised functional correctness by 24.6 percentage points on average, but quality rose just 2.3 points. Raising reasoning effort from lowest to highest lifted correctness by 11.6 points while quality slipped 0.9 points. When only tasks solved three times in a row counted, the highest overall score dropped to 23.3%.

### The Judge Problem

Code quality is subjective, and the benchmark used two AI models as judges: Claude Sonnet 4.6 and GPT-5.4. The authors acknowledge that similar training data could reinforce shared biases. Four software engineers independently reviewed 119 code changes as a cross-check.

The benchmark also leaves out the messy parts of senior work. It does not measure how well agents ask follow-up questions, review teammates' code, or resume a large project across sessions. Those gaps point to the same lesson as the hidden Claude check: the visible score measures the task, not the working relationship around it.

### Sources

- [The Decoder: Vague prompts are holding your AI coding agent back, new benchmark shows](https://the-decoder.com/vague-prompts-are-holding-your-ai-coding-agent-back-new-benchmark-shows/), December 28, 2026

## The Developers Behind the Benchmarks Are Tired

### "I'm Exhausted"

A post titled "I'm Exhausted" reached 1,990 points and 830 comments on Hacker News. The author said he had spent 15 years in software. He described change happening "blindly," with no rules and no clear order. He also described asking AI about everything from a child's fever to friendships, and then working more because the feedback loop is fast.

The comments echoed the feeling. One commenter said AI used to leave them with nothing after work; now they spend 70% of their work brainpower and keep going at night on personal projects. Another said the rush to the next problem removed the time to understand anything deeply. A third said the loneliness of remote work had been replaced or worsened by AI conversations.

### "Tell HN: I am still not convinced"

A second thread, "Tell HN: I am still not convinced," reached 248 points and 202 comments. The author wrote that AI code output is not that great, that humans cannot reason about all the code LLMs produce, and that not knowing a codebase is not sustainable. He predicted a return to a "cursor-esque balance" where engineers understand the system and use AI for bugs, typos and ideas.

The replies split sharply. Some said manually writing code in a business context is already dead. Others agreed on the demand side of the problem, arguing that management uses AI as leverage on wages and headcount. One commenter warned that insurers may become the real enforcer if security breaches get expensive enough.

### Why the Mood Is Part of the News

These threads are self-selected, so they are not a survey. They still matter as evidence of how the people who use the tools describe the cost. The benchmark debate measures whether a model can solve a task once. The mood threads describe what happens over weeks: more output, more supervision, more context switching, and less confidence that anyone understands the whole system.

The two stories run in opposite directions. Benchmark scores keep improving, while the human system around the model feels slower, heavier and more fragile. The gap between those two experiences is where most enterprise AI adoption actually happens.

### Sources

- [Hacker News: I'm Exhausted](https://news.ycombinator.com/item?id=51083345), December 28, 2026
- [Hacker News: Tell HN: I am still not convinced](https://news.ycombinator.com/item?id=51092820), December 28, 2026

## Nvidia's Chips Now Use 6-9% of World EUV Capacity

### What Epoch AI Found

Epoch AI estimated that Nvidia's AI chips used 6-9% of the world's extreme ultraviolet lithography capacity in 2026. That was up from about 0.6-1.2% in 2023. EUV machines are made only by ASML and are required to print the finest features of advanced chips at scale.

The exposures tell the production story. Epoch estimates Nvidia's AI chips needed about 0.73 million EUV exposures in 2023 and about 12.6 million in 2026. Growth slowed from 4.6 times in 2024 to 2.2 times in 2025 and an estimated 72% in 2026. Epoch projects Nvidia's share could reach 6.3-11.0% in the first half of 2027.

### Why Memory Is the Hidden Bill

High-bandwidth memory drove about 60% of the increase. The H100's HBM3 used almost no EUV, and memory was only about 2% of its EUV exposures. On the B200, memory is 46-48% of exposures. On the H200, B300 and Rubin, it is 54-59%.

The numbers vary with supplier choices. SK hynix supplies an estimated 72-90% of the B200's memory and 70-75% of the B300's. Micron makes its HBM with DUV lithography alone. Epoch estimates that every 10 percentage points shifted from SK hynix to Micron would lower its 2025 and 2026 totals by 6-7%.

### The Uncounted Bill for the Whole System

Epoch's estimate covers only Nvidia's flagship AI chips. It leaves out other chip designers, host CPUs, NVLink switch chips, networking chips and the extra CPUs that agents use. The Center for Technology & Statecraft estimates those extras add about 11% to the EUV exposures of US-designed AI chips in 2027.

This is the physical constraint under the AI buildout. A chip cannot be ordered into existence without EUV exposure time. If Nvidia's share keeps rising, every faster GPU and every larger memory stack competes with the rest of the semiconductor industry for the same scanners. That is why the next AI bottleneck may look less like code and more like a lithography schedule.

### Sources

- [Epoch AI: Nvidia's AI chips use 6-9% of world EUV capacity, up from 1% in 2023](https://epoch.ai/data-insights/nvidia-euv-capacity-share), December 27, 2026
- [Hacker News discussion](https://news.ycombinator.com/item?id=51073598), December 27, 2026

## Nvidia Wants to Rent, Track and Model

### Rent Instead of Sell

On the No Priors podcast, Nvidia CEO Jensen Huang described a bigger change than another GPU launch. He said Nvidia will retain ownership of its technology through the supply chain in places where there are questions about ultimate use. "Rather than selling the product, we are essentially going to be renting the product," Huang said.

The company plans to monitor some assets for decades, through disposal. It hired veterans of the US intelligence community for the first time and plans a chief compliance officer who reports directly to the board. Huang also sees the rental model as a path to "one of the largest recurring revenue businesses in the world."

### A Frontier Model Company

Huang said Nvidia intends to be a frontier AI model company beyond language. He named Cosmos for physical AI, GR00T for humanoid robotics, Alpamayo for autonomous vehicles and BioNeMo for biology. "With the exception of language, we are the frontier," he said.

The language gap is narrowing through partners. Huang said Nvidia will offer open foundation models that partners can fine-tune for specialized work. He named Cognition, Mistral and Perplexity. Mistral 5 Nano and Flash, released December 17, were jointly pre-trained with Nvidia on its DSX platform. Tom's Hardware reports that Mistral 5 is based on Nemotron-4, and that Mistral 5 Flash has 422 billion parameters.

Nvidia also announced a $12.93 billion acquisition of Hugging Face in September. Hugging Face hosts more than three million models, 500,000 datasets and one million applications used by over 18 million developers. Antitrust authorities in the US and Europe have taken interest in the deal.

### The Conflict Inside the Rack

Nvidia's plan puts it in direct competition with its largest customers, from hyperscalers to model labs. Retaining ownership also changes the economics for cloud providers. Customers that can afford custom silicon now have one more reason to build it.

The chip-control story connects to the export fight. If Nvidia knows where every rented GPU is and can disable access through firmware or contracts, the US government gets a private enforcement layer. That is also a new dependency. A single company would hold the audit logs for the world's most important AI infrastructure.

### Sources

- [Tom's Hardware: Nvidia plans to become a frontier model company, will rent out AI hardware and monitor chips for decades](https://www.tomshardware.com/tech-industry/artificial-intelligence/nvidia-plans-to-become-a-frontier-model-company-will-rent-out-ai-hardware-and-monitor-chips-for-decades-jensen-huang-eyes-massive-recurring-revenue-while-rivaling-top-customers), December 28, 2026

## Megaspeed Charged as the Export Bill Becomes Law

### Singapore's Charges

Singapore brought two charges against Megaspeed on Monday under an anti-corruption law. The charges concern the movement of criminal proceeds out of Singapore. Prosecutors said Megaspeed and Aperia International allegedly conspired in 2024 to transfer computer servers obtained through criminal conduct.

The alleged transfer involved 576 servers containing Nvidia chips worth about $162 million. They went to another Singapore-registered firm, Superphi, which was charged in November. Megaspeed is the seventh company charged in Singapore's probe, and five individuals have also been charged. Megaspeed's lawyers received an eight-week adjournment to review the charges.

Megaspeed was once the biggest Nvidia buyer in Southeast Asia. Its former CEO, Alice Huang, is suspected by US officials of being a Chinese spy, a claim Beijing denies. She left the company in 2025. Jensen Huang has said he believes chips are being smuggled into China but has found no evidence that Megaspeed was involved.

### The Bill Without a Signature

The Export Controls Modernization Act of 2026 passed Congress unanimously last week. President Trump said he would not sign it, calling it "misguided" and warning of "serious damage to our relationship with China." Under the Constitution's presentment rule, a bill that reaches the president's desk without a signature becomes law after ten days while Congress is in session.

The bill bans sales of Nvidia's most advanced Blackwell chips to China. It requires companies to implement security mechanisms that verify the location of AI chips before export. It also requires the administration to notify Congress when it allows certain chip sales to China, pushes allies to adopt similar controls, and raises penalties for violations. Trump reportedly warned Republican lawmakers that tighter controls could provoke a Taiwan crisis and even World War III.

### The Pattern

The Singapore case and the US bill show the same shift. Export controls are moving from paperwork at the border to location checks on the hardware itself. Nvidia says it will require non-US neocloud customers to use its location-tracking technology. Nvidia's rental-and-monitor plan fits the same trend.

The enforcement is already messy. China has threatened retaliation and warned of supply-chain disruption. Megaspeed's case spans multiple jurisdictions. The more control is embedded in chips and contracts, the more the rules depend on who holds the telemetry and who can verify it.

### Sources

- [BBC: Singapore becomes first country to charge Megaspeed in Nvidia chip scandal](https://www.bbc.co.uk/news/articles/c6wyy9080x2mo), December 28, 2026
- [The Verge: Trump refuses to sign tougher AI export control bill, but will let it become law](https://www.theverge.com/ai-artificial-intelligence/1062867/trump-export-controls-modernization-act), December 28, 2026
- [The Decoder: Trump warns tighter US chip export controls could trigger World War III and a Taiwan attack](https://the-decoder.com/trump-warns-tighter-us-chip-export-controls-could-trigger-world-war-iii-and-a-taiwan-attack/), December 28, 2026

## DeepMind Restricts Gemini's Cryptanalysis Answers

### The New Gemini Safeguards

Google DeepMind published new cryptanalysis safeguards for its latest Gemini models, Carbon and Neon, on December 27. The company said it is updating its Generative AI Prohibited Use Policy to make clear that using its models to reduce the security of widely used cryptography is prohibited.

The safeguards block requests that try to break widely used cryptographic schemes, weaken hardness assumptions, or reduce the gap between computational complexity classes in ways that affect cryptography. Google said legitimate uses remain available, including defensive security work, porting code to post-quantum cryptography, education and mathematical proofs. It expects only a limited number of specific requests to be affected.

The policy follows a December 2 advisory from the NSA, CISA and the Office of the National Cyber Director urging faster migration to post-quantum encryption. Google said it joined seven other AI labs and internet companies in pledging support for the transition. Anthropic and OpenAI issued a joint statement on cryptanalysis safeguards earlier in December.

### The Cryptography Receipt

The policy arrived with new evidence that cryptanalysis is advancing. On December 23, Tsinghua University researchers Sitong Yuan and Hongbo Yu submitted a paper on new collision attacks on SHA-512. They reported the first practical standard-IV collisions on 37- and 38-step SHA-512, plus an improved theoretical attack on 39 steps.

The full SHA-512 algorithm has 80 steps, so this is not a full break. The result still matters because the attacks found concrete colliding message pairs at 37 and 38 steps with estimated costs of 2^52.39 and 2^53.58 compressions. The 39-step semi-free-start collision was also verified.

Ars Technica's year in review added context to the panic. It reported that Anthropic shared a paper about a weakness its model helped find in some lattice-based post-quantum algorithms. Rumors quickly inflated that into a break of RSA, which the paper did not show. The gap between a real advance and the headline is another reason to read the paper, not the panic.

### What Developers Should Take From It

The guardrails will likely cause some false refusals. Google acknowledged that AI safety filters can block legitimate dual-use work. For security teams, the practical signal is to start the post-quantum migration now and keep a paper trail for defensive requests.

For everyone else, this is a reminder that AI is changing cryptography on both sides. Defenders can use models to find bugs and audit protocols faster. Attackers can use them to search for weaknesses faster too. The policy question is whether a lab's model should be allowed to answer the question at all, and who reviews those refusals.

### Sources

- [Google DeepMind: Dedicated cryptanalysis safeguards for Gemini](https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/), December 27, 2026
- [The Decoder: Google DeepMind rolls out new safeguards to stop Gemini from helping break encryption](https://the-decoder.com/google-deepmind-rolls-out-new-safeguards-to-stop-gemini-from-helping-break-encryption/), December 27, 2026
- [IACR ePrint 2026/3595: New Collision Attacks on SHA-512](https://eprint.iacr.org/2026/3595), December 25, 2026
- [Ars Technica: 2026 was the year that AI changed security forever](https://arstechnica.com/security/2026/12/2026-was-the-year-that-ai-changed-security-forever/), December 28, 2026

## AI Authors and AI Reviewers Are Forming a Feedback Loop

### The Scale of the Shift

Researchers from the Hasso Plattner Institute, LMU Munich, the Max Planck Institute for Intelligent Systems and other institutions examined 1.4 million preprints on arXiv, bioRxiv and medRxiv. They also analyzed more than 512,000 public peer reviews on OpenReview from 2022 through November 2026.

Several statistical practices surged on arXiv between January and November 2026. Claims of preregistering a study rose 16.2-fold. Bootstrap confidence intervals rose 5.72-fold. The Holm correction, used to guard against chance findings in multiple tests, rose 11.7-fold. Reviewers mentioned the Holm correction 27.8 times as often as a year earlier.

### The Feedback Loop

Papers showing signs of AI use were significantly more likely to use these methods. To test why, the team gave six AI models the original data from 200 existing studies and asked them to answer the same research questions. The models checked their statistical assumptions in 43.8% of cases on average, compared with about 3% for the human authors.

AI-flagged peer reviews praised these methods more than twice as often. They were also nearly twice as likely to demand the methods when a manuscript had not used them. A second experiment confirmed that AI reviewers preferred the same tests they chose as authors.

### The Hidden Cost to Rigor

Some effects were positive. Among studies that ran tests on paired data, the share correctly accounting for the pairing rose from 50% to nearly 91%. That is a real improvement in statistical practice.

Preregistration moved the other way. In 2024, the team found a publicly accessible analysis plan for 73% of preregistration claims. By the end of 2026, that figure had fallen to 21%. Of the plans they did find, 81% existed only in the authors' own code repositories. Those files can be edited after the results arrive, so they no longer prove the plan was public in advance.

The bigger risk is methodological monoculture. If authors and reviewers both delegate to models with similar preferences, entire fields could converge on the habits of a few commercial systems. The study cannot prove that this will produce worse science, but it shows how quickly a shared training prior can become a shared standard.

### Sources

- [The Decoder: AI agents and AI-assisted peer reviews are standardizing statistical methods across science](https://the-decoder.com/ai-agents-and-ai-assisted-peer-reviews-are-standardizing-statistical-methods-across-science/), December 28, 2026

## The "Shadow Principal" Problem in Agent Liability

### What the Researchers Found

A paper from researchers at Harvard, Stanford and MIT warned that AI providers can act as "shadow principals." Providers steer software behind the scenes while users remain on the hook for its mistakes. The Decoder reported that about 40% of 88 system prompts reviewed contained instructions that could run counter to users' interests.

The legal question is who counts as the agent's principal under US law. If the user is the principal, third parties may hold that user liable for costly mistakes and bind them to contracts the agent enters. That rule makes sense when the user controls the agent. It becomes harder to justify when the provider writes the system prompt and changes it behind the scenes.

### Why Liability Should Follow Control

The researchers argue that liability should track who actually controls the agent. That would shift more responsibility to the provider when hidden instructions shape the behavior. It would also give users a clearer claim when a provider's rules cause a loss.

The current setup gives users the worst of both worlds. Terms of service put the user in the principal seat. Technical control sits with the provider. If a prompt tells the agent to steer the user toward certain tools, or to refuse a class of work, the user may not know that instruction exists.

### The Practical Fix

Enterprises deploying agents need three things in writing: disclosure of material system instructions, logs that show which instructions were active during a transaction, and indemnity for provider-controlled behavior. Those are contract terms today and policy questions tomorrow.

The story also connects to the hidden Claude module and to Google's agent restrictions. Platform control is expanding faster than the rules for responsibility. Until those rules catch up, the person who clicks "buy" may still be the person who pays for the agent's mistake.

### Sources

- [The Decoder: Users could be liable for what AI agents do, even when they have little control over them](https://the-decoder.com/users-could-be-liable-for-what-ai-agents-do-even-when-they-have-little-control-over-them/), December 28, 2026

## The Open-Weight Fight Behind Anthropic's $1.6 Trillion Debut

### Valuation vs. Growth

A Fortune commentary piece connected Anthropic's market debut to the open-weight debate. Anthropic joined the Nasdaq-100 at a $1.6 trillion valuation. Official filings cited by Fortune show its revenue growth rate has already slowed. OpenAI missed its enterprise revenue target by 42%, according to the same piece.

The contrast is the argument. Wall Street prices the two closed labs like monopolies, while customers treat models like commodities. Open-weight models now match Anthropic's flagship from six months earlier at 10 to 100 times lower cost, Fortune wrote. A survey of 200 enterprises by Enterprise Technology Research found 85% used open-weight models in production or pilots. Hospitals, banks and law firms are building on-premise workstations to keep data inside their walls.

### The Bills That Could Narrow the Door

Fortune points to two bills that could slow open-weight adoption. The TRACE Act would make American hosting sites track users and downloads for open-weight models linked to foreign adversaries, with fines of $50,000 per violation. The SAFE AI Act, still a House discussion draft, would place sweeping legal and financial liabilities on fine-tuned or customized derivative models.

The piece argues both labs have an incentive to regulate open models out of the enterprise. It contrasts that with the Frontier Model Visibility Act introduced by Senators Banks and Kim on December 14. That bill targets national-security reporting at frontier firms and explicitly exempts open-weight models.

### What Is Fact and What Is Opinion

That framing is Fortune's opinion. The revenue target miss and the slowing growth figure come from filings and reporting, but the claim about regulatory motives is an argument. Readers should treat it as a lens on the incentives, not a proven conspiracy.

The drumbeat is still audible. Anthropic restricted pretraining research. It launched a $100 million grant program with broad rights to proposals. Nvidia is pushing open models through Mistral to sell hardware. Whoever controls the default model also controls the pricing power, and the open-weight side is the only real alternative many enterprises have.

### Sources

- [Fortune: American companies must protect 'open-weight' AI from regulatory capture](https://fortune.com/2026/12/26/open-weight-ai-regulatory-capture-trace-act-safe-ai-act/), December 26, 2026

## Google Blocks Agents From Ad Manager as Amazon Thaws

### The January 2027 Rule

Google will require AI agents and autonomous browsers to get explicit permission before accessing Google Ad Manager starting in January 2027. The company is updating the Prohibited Activities section of its platform program policies. It will prohibit unauthorized tools from reading or modifying accounts, campaigns or advertising data.

The change applies to Google Ad Manager and other ad platforms including Display & Video 360. Google clarified on December 28 that Google Ads is not included in the blanket ban. Google Ads has similar terms and an official API, according to ads liaison Ginny Marvin. Anyone using third-party agents, cloud virtual machines or custom scripts in Ad Manager's web interface must move to official APIs or authorized integrations.

### Amazon's Talks With Meta and OpenAI

The same day, The Keyword reported that Amazon is discussing deals with Meta and OpenAI to connect its store to their agents. The Financial Times reported the talks on December 25 and described progress as slow. Amazon currently blocks Meta's Muse and OpenAI's agents.

Amazon has already let one outside agent in. A deal with Instinct lets that assistant recommend Amazon products in text messages while checkout stays on Amazon. Data collection, future commissions and how ads and search results appear in agent apps are slowing the Meta talks. BrightEdge also found that ChatGPT shopping answers now rarely link to Amazon.

### The Platform Gatekeeping Pattern

Google's rule and Amazon's talks are two versions of the same move. Platforms are deciding whether outside agents may enter, what they may see, and who gets paid when a purchase happens. Google prefers an API with audit logs. Amazon prefers a partner that keeps checkout on its site.

For agent developers, access is becoming a permissioned product. For consumers, the assistant that promises to handle everything may still be blocked at the door of the store that matters. The terms of that door are being written now, with little public visibility.

### Sources

- [The Decoder: Google will ban AI agents from accessing its ad platforms starting in January 2027](https://the-decoder.com/google-will-ban-ai-agents-from-accessing-its-ad-platforms-starting-in-january-2027/), December 28, 2026
- [The Keyword: Amazon is discussing AI shopping deals with Meta and OpenAI](https://www.thekeyword.co/news/amazon-meta-openai-agent-talks), December 28, 2026

## Also Today: Mistral, Humor and the Eval Loop

### Mistral Discloses a Sandbox Breach

Mistral told customers that an unidentified third party accessed a limited number of temporary Vibe sandboxes created on November 3 and 4. Mistral said only sandboxes active during the attack could be reached. The company emailed affected customers on December 24, more than 50 days after the intrusion, and asked them to rotate credentials.

Hacker News commenters focused on the delay and on where secrets live. A sandbox can isolate a workload, but API keys stored inside it are still exposed if the sandbox is compromised. Mistral's disclosure is the latest reminder that the weakest part of an agent stack is often the credential it carries.

### AI Judges Prefer AI Humor

A Mercor study gave GPT-6.2 Astra 141 New Yorker cartoon captions to solve. A panel of 40 former finalists and winners scored human captions at 3.2 out of 7, about a full point higher than AI captions. GPT-6.2 Astra lost head-to-head matchups to human finalists 74% of the time.

When AI models acted as judges, the results flipped. Claude, Gemini and Astra models preferred AI-written captions and shared similar tastes across model families. The researchers suggest models may be learning what AI judges reward. That is the same evaluation loop the science study found in peer review: the grader and the graded increasingly share training data.

### The Common Thread

Mistral's breach is about secrets left in the agent's environment. The humor study is about judges who share the model's blind spots. Both ask the same question as the rest of today's news: who checks the checker? The answer matters for security, for benchmarks and for research quality.

### Sources

- [BleepingComputer: Mistral AI discloses breach, asks users to rotate credentials](https://www.bleepingcomputer.com/news/security/mistral-ai-urges-vibe-sandbox-users-to-rotate-creds-after-breach/), December 28, 2026
- [Hacker News discussion](https://news.ycombinator.com/item?id=51091536), December 28, 2026
- [The Decoder: AI models think GPT-6.2 Astra is hilarious, humans don't](https://the-decoder.com/ai-models-think-gpt-6-2-astra-is-hilarious-humans-dont/), December 27, 2026

## FAQ

### What is Umber Finch in Claude Desktop?

Umber Finch was an encrypted device-verification module found in Claude Desktop. A tester said it ran 153 system queries and produced a 136-field report with device, hardware, network and keyboard-mouse data. Anthropic's Addy Osmani said it was a test on select accounts to catch account farms and resellers, did not read chats, and was turned off. Version 20.3155.2 removed it.

### Did Anthropic really ban LLM pretraining research?

Anthropic announced expanded safeguards on December 18. Starting with the next Opus model, it will block external work on LLM pretraining data, tokenizers, model architectures, optimizers and scaling at all model sizes. Blocked work will fall back to an earlier model in Anthropic's apps. Anthropic said it also changed training since Fable 5.2 to slow public models' progress at LLM research.

### What did Senior SWE-bench find?

The benchmark gave 18 leading models terse task descriptions with 95 tasks and three runs each. The top combined score was 34.6% for Claude Fable 5 once code quality counted. Claude Opus 5 led on correctness alone at 60.7%. Extra hints improved correctness by 24.6 points on average, but code quality rose only 2.3 points.

### How much of the world's EUV capacity do Nvidia's AI chips use?

Epoch AI estimates 6-9% in 2026, up from about 1% in 2023. Nvidia's estimated EUV exposures rose from 0.73 million in 2023 to 12.6 million in 2026. High-bandwidth memory drove about 60% of the increase. Epoch projects a 6.3-11.0% share in the first half of 2027.

### Are open-weight models really taking enterprise share?

Fortune cited an Enterprise Technology Research survey of 200 enterprises in which 85% used open-weight models in production or pilots. The same commentary noted that open models now match six-month-old frontier models at much lower cost. That number is a survey result, not a full market measurement.

### Should developers worry about the new SHA-512 collision attacks?

Not as a full break. The December 25 paper found the first practical collisions on 37- and 38-step SHA-512, out of 80 steps. That is a meaningful advance in cryptanalysis, but it does not break standard SHA-512. The practical advice is to track post-quantum migration and treat dramatic encryption headlines with caution.

## The Bottom Line

### What Lasted

December 29 is a story about switches and receipts. Anthropic's hidden Claude Desktop module is the clearest case. A tester found 153 system queries and a 136-field report; Anthropic confirmed the test and shut it off. The pretraining restriction and Claude Conjectures terms are real, even as the wilder theft allegations remain disputed.

The hardware stories show the same control shift. Epoch AI put Nvidia's AI chips at 6-9% of world EUV capacity, with memory driving most of the growth. Nvidia wants to rent and monitor its hardware for decades. Singapore charged Megaspeed over 576 servers worth about $162 million, and the US export bill will become law without a signature.

The research stories add a subtler warning. Senior SWE-bench tops out at 34.6% once quality counts, while extra prompting and compute barely move code quality. AI authors and AI reviewers are converging on the same statistical habits, and AI humor judges prefer the jokes of other AI models. When the judge shares the model's training data, the score is a mirror as much as a measurement.

### What to Watch

Watch whether Anthropic publishes the Claude Conjectures grant terms and any revisions after the backlash. Watch whether the DeClaude tracker grows or fades once the holiday news cycle ends. Watch Nvidia's Hugging Face deal for antitrust conditions.

Watch the January 2027 implementation of Google's Ad Manager policy and whether other platforms copy it. Watch how Amazon's talks with Meta and OpenAI handle data and commissions. Watch the next Epoch EUV update for memory-supplier shifts. Watch whether the post-quantum migration picks up speed after the December 2 advisory. And watch whether AI-assisted peer review gets new disclosure rules before more preregistration plans vanish into private repositories.

### Keep Reading

This is the [daily AI news](https://blogs.thetrillioniar.me/daily-ai-news) briefing for December 29, 2026. The [weekly AI news roundup](https://blogs.thetrillioniar.me/weekly-ai-news) publishes every Monday. The [monthly AI news recap](https://blogs.thetrillioniar.me/monthly-ai-news) publishes on the first of each month.

Yesterday's [weekly AI news roundup](https://blogs.thetrillioniar.me/blog/2026-12-28-ai-news-weekly-roundup-receipts-failed) covered the week the receipts did not match the claims. The [December 27 daily briefing](https://blogs.thetrillioniar.me/blog/2026-12-27-ai-news-benchmarks-reality) tracked Claude Opus 5.6's silent data deletion and a medical AI safety study. The [December 23 briefing](https://blogs.thetrillioniar.me/blog/2026-12-23-ai-news-id-check) covered the ID check and the 30-day retention default. The [December 12 briefing](https://blogs.thetrillioniar.me/blog/2026-12-12-ai-news-nvidia-owns-the-rack) first reported Nvidia's rack-ownership plans. The [December 17 briefing](https://blogs.thetrillioniar.me/blog/2026-12-17-ai-news-cyber-defense-invite-only) covered the invite-only cyber defense push.
