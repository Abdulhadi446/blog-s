---
title: "AI News Today, Dec 17: The Best Cyber Model Is Invite-Only"
meta_title: "Daily AI News Dec 17: Google's Cyber Model Is Invite-Only"
author: Abdul Hadi
date: 2026-12-17
updated: 2026-12-17
slug: 2026-12-17-ai-news-cyber-defense-invite-only
image_alt: "AI robot in a headset working at a laptop beside red padlock and system alert graphics for a network intrusion"
description: "AI news today: Google restricts its best cyber model, Allstate admits AI attacks, radiology AI fails 81% of CT reports, and DeepSeek ties the top at $0.13."
keywords: daily AI news, AI news today, Gemini Titanium, ARTEX attack tools, Allstate cyberattack, RadAIBench, DeepSeek V4.1 Flash 1214, Anthropic Economic Index, Google FTC settlement
tags: AI, LLM, TechNews, Google, Cybersecurity, DeepSeek, Anthropic, Healthcare
---

## Today's Storylines

### The Day Defense Became Invite-Only

The daily AI news for December 17, 2026 is about who gets the good tools. AI news today starts with Google's new Gemini Titanium cyber model, which finds bugs faster than anything the company has shipped. Google will not sell it to just anyone.

### The Five-Minute Version

- Google announced Gemini Titanium on December 16 for vetted cyber defenders only.
- The model found 140 previously unknown Chrome vulnerabilities and helped testers report 100+ zero-days in 48 hours.
- Access runs through Fairwind Beacon, a new tier with stricter vetting. Price is $6 per million input tokens and $30 per million output tokens.
- KrebsOnSecurity reported on December 15 that open AI attack tools are hammering companies and governments.
- Researchers used ARTEX to plant web shells on 81 U.S. government servers in under 13 hours.
- Allstate confirmed on December 16 that AI tools have attacked it almost continuously.
- Google agreed to pay $1 billion and give schools an AI-free search option in an FTC settlement.
- The FTC said Google enabled Gemini for children under 13 without parental consent.
- An independent radiology benchmark found major errors in 81.4% to 95.7% of full AI-written CT reports.
- DeepSeek's V4.1 Flash 1214 solved 87.6% of a real coding benchmark for 13 cents per solved task.
- Anthropic's Economic Index estimated AI added 0.3 to 1 percentage point to U.S. productivity growth since 2025.

### The Thread Through All Six Stories

Google's best cyber model is rationed. The attack tool is forked on GitHub. The school AI product arrived before the consent form. The radiology model scored well on checklists and failed on reports. The cheap coding model matched premium rivals at one-tenth the cost. Productivity gains showed up in output before pay.

Each story is a gap between what the demo measures and what the buyer gets. Today the gap was permission.

## Google Built a Cyber Model and Locked It Behind a Vetting Form

### Titanium Finds Bugs Faster Than Any Model Google Has Shipped

Google DeepMind announced Gemini Titanium on December 16. Raluca Ada Popa, a Distinguished Research Scientist at Google DeepMind, wrote the launch post. Google calls it a frontier cybersecurity model with state-of-the-art performance for cyber defense.

The benchmarks are unusually blunt. Titanium scored 92.2% on SEC-bench Pro for finding complex vulnerabilities. It also reached 63.5% successful Chrome arbitrary code executions on ExploitBench PLUS and a perfect 100% on ExploitBench V8.

In Google's Chrome tests, Titanium found five times more verified vulnerabilities than competing models in its class. It surfaced 140 previously unknown vulnerabilities. Its patches beat other leading models in over 97% of cases.

### 100 Zero-Days in 48 Hours

Google gave five outside security researchers and groups 48 hours of early access. They reported more than 100 zero-days on critical systems across the internet. All findings went through responsible disclosure.

Wiz tested Titanium inside its Red Agent penetration tester. The model found a buried route in a JavaScript file and reached unauthenticated cloud access in 15 minutes. More than 370 prior agent-hours on that target had found zero critical findings.

Mandiant ran Titanium on an isolated test network with nine computers and 37 vulnerabilities. The model reached every known privilege escalation path in under two hours. It also rebuilt a standalone program byte-for-byte at 99.05%, against under 1% for Google's prior cyber model.

### The Price and the Gate

Titanium is not a general release. It is available to approved partners through Fairwind Beacon, a new tier of Google's Fairwind Program. The tier is reserved for critical infrastructure operators, allied governments, and authorized red-team providers.

Google set the price at $6 per million input tokens and $30 per million output tokens. Access comes through the API and, in coming weeks, through Google's CodeMender patching agent.

One partner quote captures the problem. Chainguard said Titanium was the best model it had tried, then added the bad news. The world now has a lot more bugs to fix in everything scanned, including software already hammered by other frontier models.

That is the strangest trade in today's news. A tool built to find and exploit flaws is too sensitive for open sale. Meanwhile, the attack frameworks described below are freely forked and running in production.

If you remember the metered tiers from the [December 15 briefing](https://blogs.thetrillioniar.me/blog/2026-12-15-ai-news-speed-by-the-hour), this is the same pattern. Access to capability is now a product decision, not a given.

### Sources

- [Google: Advancing frontier cyber defense with Gemini Titanium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/), December 16, 2026
- [Google DeepMind: Fairwind Program](https://deepmind.google/fairwind-program/), 2026
- [Hacker News discussion: Gemini Titanium](https://news.ycombinator.com/item?id=50921547), December 16, 2026

## AI Attack Tools Are Making Margin Calls on Tech Debt

### ARTEX Forked Into Dozens of Copycats

KrebsOnSecurity published a detailed account on December 15. The subject is ARTEX, an AI-based autonomous penetration testing tool first released on GitHub in July 2026. Its developer pulled the code in October after reports linked it to cyber intrusions.

The code was already too late to contain. Attackers had copied it into dozens of open-source variants, including tools named CyberStrikeAI and Cairn. The FBI issued a public warning about automated attacks from ARTEX on December 5.

The tools require little skill. A user gives a natural-language goal, and the platform spawns agents that probe the target and its partners. They try exposed credentials, unpatched systems, password spraying and leaked API keys in public code commits.

### 81 Government Servers in 13 Hours

The results are fast. Security firm Infrawatch reported on December 11 that a Chinese-speaking actor used ARTEX on 81 U.S. government servers. The attacker planted working web shells in under 13 hours, using a Microsoft flaw patched just 24 hours earlier.

Censys counted nearly 1.5 million internet-facing Microsoft servers vulnerable to that flaw. Only a low single-digit percentage ran a patched build the day after Microsoft released the update.

Hunt Intelligence tracked about 12,000 unique internet addresses linked to active ARTEX platforms in the past 30 days. The firm estimates 5% to 10% of ARTEX targets get breached. Huntress saw one agent run more than 270 commands in under an hour, with 82 commands in a single 10-minute window.

### Allstate's Late Confession

Insurer Allstate published a service update on December 16 saying AI tools have attacked it almost continuously. Allstate said it reversed late fees and reinstated expired policies. It also promised to advocate for what it called appropriate regulation of artificial intelligence.

The wording matters. An earlier outage was described by the company as intentional and necessary. Many organizations now blame AI attacks. Yet their own unpatched systems did the work of letting the attacker in, as Chris Krebs put it in the report.

The White House issued a cyber directive on December 11. It tells agencies to inventory internet exposure and remove anything not operationally necessary. The directive is a quieter admission that the perimeter is gone.

Meanwhile, incident response firms are turning away new clients. Several cannot service customers who already hold paid retainers.

### Sources

- [KrebsOnSecurity: AI Attack Tools are Making Margin Calls on Tech Debt](https://krebsonsecurity.com/2026/12/ai-attack-tools-are-making-margin-calls-on-tech-debt/), December 15, 2026
- [Allstate: Service update](https://www.allstate.com/serviceupdate), December 16, 2026
- [Hacker News discussion: Allstate attacked almost continuously by AI tools](https://news.ycombinator.com/item?id=50921788), December 16, 2026
- [CBS News: 4 states sue AI companies to halt high-risk models](https://www.cbsnews.com/news/states-sue-ai-companies-high-risk-ai-openai-anthropic-google/), December 16, 2026

## Google Pays $1 Billion and Gives Schools an AI-Free Search

### A Record COPPA Settlement

Google agreed to pay $1 billion to settle Federal Trade Commission claims, the agency announced on December 16. The settlement sets a record under the Children's Online Privacy Protection Act.

The FTC complaint alleged that Google turned on its Gemini chatbot by default for children under 13. It also alleged the company did not obtain parental consent and illegally collected children's online data.

Google will let K-12 schools use a version of Search without AI Overviews, AI Mode or Lens. The AI-free version keeps Web, Images, Videos, News and Books. Parents can also restrict Gemini access from kids' accounts at home.

### The Policy Google Reversed

This is a direct reversal. Last month, Google said K-12 student accounts would lose Search if schools disabled its AI features. Google described AI as inseparable from search.

Google's education VP and general manager, Chris Phillips, wrote the new announcement. He said educators, parents and policymakers want more control over AI products for students.

Google is the largest education technology provider in the U.S. Roughly 150 million students and teachers use Google Classroom, according to company figures. Many of them use school-issued Chromebooks.

### What $1 Billion Buys Alphabet

The fine is large in COPPA terms and small in Alphabet terms. The settlement also costs Google a product concession it had explicitly refused a month earlier. That concession is the part schools can actually use.

Check the timeline. Google shipped Gemini into schools first. It argued the tie was inseparable. Only after a federal complaint did the opt-out appear, alongside a record fine.

### Sources

- [CBS News: Google agrees to record $1 billion FTC settlement and allows schools to opt out of AI search](https://www.cbsnews.com/news/google-ftc-settlement-1-billion-kids-privacy-schools-ai-search/), December 16, 2026
- [Reuters: Google to pay $1B, let schools opt out of AI mode in FTC settlement](https://www.reuters.com/business/google-pay-1-billion-let-schools-opt-out-ai-mode-ftc-settlement-2026-12-16/), December 16, 2026
- [Google: More control over AI products for students](https://blog.google/products-and-platforms/products/education/ai-products-controls/), December 16, 2026

## Radiology AI Fails 81% to 96% of Full CT Reports

### The Checklist Looks Great

Ten years after Geoffrey Hinton said the world should stop training radiologists, a radiologist built a benchmark to test the claim. Dr Mark Bekhit, FRANZCR, published RadAIBench with results updated December 15.

The benchmark covers eight frontier and medical AI models across 356 X-ray, CT and MRI scans. On narrow tasks, the models look impressive. Top models caught around 90% of fractures in the limb X-ray track. On a six-finding checklist, GPT-6.3 Astra scored an AUC of 0.86.

### The Full Report Falls Apart

Then the test got real. The team took 70 paired chest and abdominal CT cases. Each model saw 48 slices packed into contact sheets and was asked to write a full clinical report. An automated judge compared every draft against the original radiologist report.

GPT-6.3 Astra, the best model, returned only 13 clean reports out of 70. That is an 81.4% major error rate. Claude Fable 5.2 was clean on 8 of 70. Gemini 4 Neon managed 5 of 70. NVIDIA's specialist 3D model, NV-Reason-CT, managed 3 of 70.

Raising reasoning effort barely helped. GPT-6.3 Astra went from 11 clean reports to 13. The other frontier models showed no improvement. One basic finding, emphysema on chest CT, landed barely above a coin flip, with AUCs near 0.51 to 0.62.

An independent November 2026 audit in the American Journal of Roentgenology found similar trouble. Stanford's native 3D abdominal CT model, Merlin, had major actionable errors in 62% of reports. The audit covered 31 of 50 reports and included missed metastases and bowel perforation.

### Fluency Is Not Accuracy

The same gap showed up in dictation. Seven speech-to-text engines looked near-flawless on 120 clean synthetic reports. On 42 real clinician recordings, clinical errors jumped 10 to 20 times across every engine.

Bekhit lists real limitations. Contact sheets are not a full 3D PACS workup, and the automated judge is not infallible. But native 3D models also failed, and fabricated findings cannot be blamed on slice gaps.

The lesson is the same as in the cyber story. A model can ace the six-item checklist and still fail the job. Radiology reporting is not a checklist. It is a long, high-stakes document with omissions and false findings that are hard to spot at a glance.

### Sources

- [RadAIBench: Are Radiologists Out of a Job? I Tested 8 AI Models to Find Out](https://radaibench.org/articles/why-impressive-radiology-ai-scores-fall-apart-on-real-ct-reports/), December 15, 2026
- [American Journal of Roentgenology: Lo et al., PMID 43084268](https://pubmed.ncbi.nlm.nih.gov/43084268/), November 2026

## DeepSeek V4.1 Flash Ties the Top Models at 13 Cents a Task

### 113 of 129 Tasks

Requesty published a coding benchmark on December 16, the day after DeepSeek's new weights went up. The test uses 129 real Go backend tasks from Requesty's own router, billing and analytics code. Models are graded on hidden tests in the same agent harness.

DeepSeek V4.1 Flash 1214 solved 113 of the 129 tasks, or 87.6%. That ties it for fourth place out of 36 models with Claude Sonnet 5.5 and GPT-6 Astra. Only Claude Opus 5.5, Claude Fable 5.1 and Gemini 4 Argon scored higher.

The jump from the previous version is large. DeepSeek V4.1 Flash 1017 solved 72.9%. The new version gained 15 points overall, 37 points on extra-hard tasks and 28 points on extreme tasks.

### Cost per Solved Task, Not per Token

The full 129-task run cost $14.86, or $0.13 per solved task. The three models above it cost $1.01 to $3.90 per solved task. That is 7.7 times to 30 times more for each task they finish.

Prompt caching did much of the work. The same tokens without caching would have cost $76.10. Median output speed rose to 261 tokens per second from 162. The model also needed fewer turns to reach the same fix, 22 instead of 26.

The benchmark has caveats. Each model ran once. Requesty flagged four tasks where the agent may have seen the answer, compared with one for the previous version. Without those flagged tasks, 1214 still scored 84.5%.

This is the other side of today's invite-only story. A top-five coding model is downloadable and costs about a tenth as much as the leaders. The [December 15 briefing](https://blogs.thetrillioniar.me/blog/2026-12-15-ai-news-speed-by-the-hour) showed the open tier lagging by about eight months. Today the lag is cheaper than the price gap.

### Sources

- [Requesty: DeepSeek V4.1 Flash 1214 on our coding benchmark](https://www.requesty.ai/blog/deepseek-v4-1-flash-1214-coding-benchmark), December 16, 2026
- [Hugging Face: DeepSeek-V4.1-Flash-1214 weights](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214), December 14, 2026

## The Productivity Boom Is Real, and Only Owners Expect to Get Paid

### 20% Versus 3%

Anthropic published its Economic Index report, "Undercurrents," on December 15. It is one of the most careful looks yet at whether AI is changing the U.S. economy. The answer is not the one either side wants.

Workers in AI-exposed industries produce over 20% more per hour than before ChatGPT. Less-exposed industries gained just 3%. Since 2025, productivity in the most AI-exposed quarter of industries accelerated 6 percentage points more than in other industries.

Anthropic is cautious about the cause. Workers' reported time savings imply only about 0.4 percentage points per year in productivity gain. A simple extrapolation implies 4.4 points. The report settles on a range of 0.3 to 1 percentage point of added U.S. labor productivity growth since 2025.

### Tasks, Not Jobs, Are Moving

Unemployment sits at 4.0%, down slightly since January. Pay growth for AI-exposed and less-exposed workers has stayed nearly identical since 2012. Neither headline metric shows an AI effect yet.

The survey data shows movement underneath. Workers say AI could do 44% of their tasks entirely on its own, up from 36% in April. They expect that share to reach 51% by April 2027. In more exposed jobs, 84% now say AI raises their productivity a lot, up from 73% in April.

Career choices are shifting faster than jobs. Enrollment in computing majors at four-year U.S. colleges has fallen almost 20% since its 2024 peak. That follows a 54% rise from 2017 to 2024. Global call center employment also started shrinking for the first time in over a decade.

### 49% of Employees, 78% of Owners

The most revealing number is about expectations. Only 49% of employees expect AI to be good for their pay. Among business owners with employees, 78% expect AI to help their pay. Self-employed respondents sit at 69%.

The report is careful about what it cannot measure. It cannot track unemployment among first-time workers, where entry-level weakness may be hiding. It also notes that AI exposure overlaps with other trends.

Still, the pattern is clear. The gains are showing up in output per hour before they show up in wages. Whether that changes is the main economic question of 2027.

### Sources

- [Anthropic: Economic Index report — Undercurrents](https://www.anthropic.com/research/economic-index-december-2026-report), December 15, 2026
- [Anthropic: Economic Index data release](https://www.anthropic.com/research/economic-index-data-release-december-2026), December 2026

## Also on the Wire

### Four States Sue the Labs

Four state attorneys general sued AI companies on December 16 in Rhode Island federal court. The bipartisan group includes Kentucky, New Hampshire, New Mexico and Rhode Island. Defendants include Anthropic, Google, Meta, OpenAI, SpaceX, Alibaba, DeepSeek, Moonshot AI and Z.ai.

The suit asks a judge to halt what it calls "high-risk" models until independent monitors verify them as safe. The attorneys general quote the labs' own warnings. They say the labs "are playing Russian roulette with the lives of every resident in each of our states."

### Google's Quiet Model Day

Google shipped two more models on Tuesday and Wednesday. Gemini Decision 2 returned probability scores instead of generated text, scoring 79 on the Artificial Analysis Decision Index. It costs $0.10 per million input tokens and nothing per output token. Gemini Live Duplex 1 can listen, watch video and speak at the same time, and took the top spot on Artificial Analysis's Speech-to-Speech Index.

### Congress Gets an Open-Model Letter

The Open Intelligence Foundation published a public letter asking Congress to reject the TRACE Act, H.R. 11301. The bill would require platforms to collect identifying information from people who upload or download designated foreign-origin AI models and their derivatives. The letter argues the requirement raises First Amendment problems. It drew more than 1,100 points on Hacker News. The measure follows the access-control fight covered in the [December 14 weekly AI news roundup](https://blogs.thetrillioniar.me/blog/2026-12-14-ai-news-weekly-roundup-permission).

### Sources

- [CBS News: 4 states sue Anthropic, OpenAI and others, seeking to halt high-risk AI models](https://www.cbsnews.com/news/states-sue-ai-companies-high-risk-ai-openai-anthropic-google/), December 16, 2026
- [Google: Gemini Decision 2](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/), December 15, 2026
- [Google: Gemini Live 1 and Gemini Live Duplex 1](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/), December 16, 2026
- [Open Intelligence Foundation: Protect Open Models](https://openintelligence.foundation/protect-open-models/), December 2026
- [Hacker News discussion: Open letter to protect open-weight AI](https://news.ycombinator.com/item?id=50913048), December 16, 2026

## What This Means If You Build With AI

### Assume Attack Tools Are Available

The ARTEX copies are free and open. Google's defender model requires approval. Plan your security around the assumption that attackers already have capable agents. Patch internet-facing systems first, because 1.5 million servers were exposed to one flaw.

### Demand Full-Task Evals

A checklist AUC of 0.86 sounds better than a report error rate of 81%. Ask vendors for results on the full artifact you will ship. For radiology, that means full reports. For coding, it means hidden tests on your own repository.

### Watch Cost per Solved Task

DeepSeek's headline is not the token price. It is $0.13 per solved task against $1.01 at the top of the leaderboard. Track total spend divided by completed work when you compare models. A cheaper model that needs more turns is not cheaper.

### Treat Free Products as Distribution

Google's school settlement shows the cost of embedding AI before consent. If you sell to schools or minors, build the off switch first. If you use a free AI feature, ask what access it buys.

## FAQ

### What is Gemini Titanium?

Gemini Titanium is a cybersecurity model Google DeepMind announced on December 16, 2026. It discovers vulnerabilities, exploits them in authorized tests, writes patches and handles incident response. Access is limited to vetted organizations through the Fairwind Beacon tier at $6 per million input tokens and $30 per million output tokens.

### Why is Gemini Titanium restricted?

Google says Titanium goes beyond what general-purpose models can safely offer. Its offensive security and AI red-teaming skills are dual-use. Google gates it behind stricter eligibility rules for critical infrastructure, allied governments and approved security researchers.

### What did Google's $1 billion FTC settlement require?

Google will pay $1 billion and give K-12 schools a Search version without AI Overviews, AI Mode or Lens. Parents can also block Gemini on children's accounts. The FTC alleged Google enabled Gemini for users under 13 without parental consent and collected their data unlawfully.

### Did the radiology benchmark prove AI cannot read CT scans?

No. RadAIBench tested 70 CT cases and found major errors in 81.4% to 95.7% of full AI-written reports. The author notes that contact sheets are not a full 3D workstation and the automated judge is imperfect. A separate audit of a native 3D model still found major errors in 62% of reports.

### How good is DeepSeek V4.1 Flash 1214?

On Requesty's 129-task Go coding benchmark, it solved 87.6% of tasks for $0.13 per solved task. That tied it for fourth of 36 models with Claude Sonnet 5.5 and GPT-6 Astra. The runs included four tasks flagged for possible answer leaks.

## The Bottom Line

### What Lasted

Capability is now allocated by permission. Google's strongest cyber model is invite-only, while open attack frameworks spread through forks. The school settlement showed regulators can force a product switch, but only after the default was set. The productivity data showed gains in output before gains in pay.

### What to Watch

Watch whether Fairwind Beacon expands beyond approved partners. Watch whether the TRACE Act advances or stalls in Congress. Watch the states' lawsuit against the labs for an early test of what courts will accept. Watch whether Anthropic's productivity estimate holds up in revised BLS data.

### Keep Reading

This is the [daily AI news](https://blogs.thetrillioniar.me/daily-ai-news) briefing for December 17, 2026. The [weekly AI news roundup](https://blogs.thetrillioniar.me/weekly-ai-news) publishes every Monday. The [monthly AI news recap](https://blogs.thetrillioniar.me/monthly-ai-news) publishes on the first of each month.

Yesterday's briefing covered [OpenAI's Skydive and the 14.5 million lines of Lean proof](https://blogs.thetrillioniar.me/blog/2026-12-15-ai-news-speed-by-the-hour). The [December 13 briefing](https://blogs.thetrillioniar.me/blog/2026-12-13-ai-news-the-queue) counted 286 Texas data centers with no customer. For the month behind these numbers, read the [November 2026 monthly AI news recap](https://blogs.thetrillioniar.me/blog/2026-12-01-ai-news-monthly-recap-november).
