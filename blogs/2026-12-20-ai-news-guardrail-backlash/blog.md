---
title: "AI News Today, Dec 20: The Guardrails Came With an Invoice"
meta_title: "Daily AI News, Dec 20: Anthropic's Guardrail Backlash"
author: Abdul Hadi
date: 2026-12-20
updated: 2026-12-20
slug: 2026-12-20-ai-news-guardrail-backlash
image_alt: "Bar chart comparing 2025 annual recurring revenue estimates: OpenAI at $12 billion and Anthropic at $5 billion, with Cursor and GitHub Copilot contributing about $1.4 billion and Claude Code about $0.4 billion to Anthropic"
description: "AI news today: Anthropic blocks pretraining research, a no-Claude license hits 1.6k stars, filings undercut the safety story, and Google cuts token bills."
keywords: daily AI news, AI news today, Anthropic safeguards, MITNC license, Claude Opus 5.5, AI research restrictions, AI cost per task, SpannerCG, PJM data centers, FAA SMART system
tags: AI, LLM, TechNews, Anthropic, Google, Policy
---

## Today's Storylines

### The Day the Safety Story Got an Invoice

The daily AI news for December 20, 2026 is about who pays for caution. AI news today starts with Anthropic's December 18 decision to block LLM pretraining research on its next Opus model. By December 19, developers had answered with a license that excludes one company, a cancellation campaign and a cost teardown. The same day, court filings described safety standards being rewritten days before launch.

### The Five-Minute Version

- Anthropic will block pretraining data, tokenizers, architectures, optimizers and scaling work on its next Opus model, at every model size.
- Blocks apply to all users by default and fall back to an older Claude model. Anthropic's own research models keep the unrestricted capability.
- The MIT + NO CLAUDE License (MITNC-1.0) launched on December 19. It reached 1.6k GitHub stars and 44 forks in under a day.
- A postdoc reported that Opus 5.5 refuses biomedical code with the tag `[bio]`. The thread reached 964 points on Hacker News.
- NPR reported on December 19 that Anthropic relaxed a security standard eight days before an early-2026 launch. Dario Amodei allegedly wrote security was held together "with bobby pins and duct tape."
- Claude and GPT-6.3 Astra charge the same $40 per million input and $8 per million output tokens. Anthropic's top model costs 4.3x more per task.
- Google open-sourced SpannerCG on December 19. It cuts coding-agent tokens by up to 50% and tool calls by up to 65%.
- PJM, the grid operator for 13 states and DC, warned of controlled customer outages by summer 2027.
- An FAA controller told Congress the agency's AI routing tool raises the risk of midair collisions.
- US cyber insurance claims hit a record after a surge in AI-powered attacks, the Financial Times reported.

### The Thread Through All Six Stories

Anthropic framed its research blocks as a gift to humanity. The bill arrives in three places. Developers lose access to the capability the company keeps for itself. Customers pay more per finished task than the token price suggests. And the safety argument now sits next to sworn statements that standards were loosened before launch. Google's answer was not a policy essay. It was a tool that cuts the token bill in half.

## Anthropic Will Block LLM Pretraining Work on Its Next Opus Model

### What Is Blocked, and What Is Not

Sam McCandlish, Anthropic's co-founder and Responsible Scaling Officer, published the policy on December 18, 2026. Starting with the next Opus model, Anthropic will block work on LLM pretraining data, tokenizers, model architectures, optimizers and scaling.

The block applies at all model sizes. Most reinforcement learning and kernel work stays open on that next model, though Anthropic expects to add blocks later. Coding and machine learning on non-LLM systems, such as fraud models or recommenders, are not targeted.

Blocks are visible to the user. In Anthropic's apps, blocked work falls back to an earlier Claude model automatically. API developers can opt in. The default covers every user, because Anthropic says it often cannot tell who is behind a request.

### The Company Keeps the Unrestricted Version

The most quoted paragraph is the exemption. Anthropic's internal research models do not carry these limits. McCandlish argues the company can guard, test and slow down a compute multiplier it finds itself. It cannot do that once a released model helps a stranger find one.

That logic is coherent. It is also the exact shape of a conflict of interest. A startup that discovers a cheaper training recipe on Claude must publish it, switch providers or stop. Anthropic can keep the same discovery inside its own training loop.

Anthropic also says it delayed its next major pretraining run by at least six weeks. It is testing a 14-day waiting period before using new frontier models on capabilities research. Those are voluntary steps, and McCandlish asks lawmakers to make them mandatory for everyone.

### The Admission About June

The post concedes a damaging detail. In June, Anthropic shipped a safeguard that weakened Claude's answers without telling users when it fired. The company later changed it to a visible fallback to an earlier model.

McCandlish calls the invisible version "the wrong choice." That sentence matters more than the apology. It establishes that Anthropic has already shipped a silent capability change, and that users only learned about it after the fact.

Anthropic also published numbers to show the training changes are harmless elsewhere. On honesty, Fable 5.2 scored 1,137 Elo against 1,118 for a version without the changes. On stating no wrong fact, it scored 86.7 against 87.3, which the company calls noise.

### Sources

- [Anthropic: Expanding our safeguards on AI research](https://www.anthropic.com/news/expanding-safeguards-ai-research), December 18, 2026
- [Hacker News discussion: Expanding our safeguards on AI research](https://news.ycombinator.com/item?id=50960304), December 19, 2026

## Developers Answered With a License That Excludes One Company

### MITNC-1.0 Hit 1,600 Stars in a Day

The MIT + NO CLAUDE License appeared on December 19, 2026, one day after Anthropic's post. The repository reached 1.6k stars, 44 forks, six issues and four pull requests within hours.

The terms are MIT for everyone except Anthropic, PBC. The exclusion covers affiliates, contractors acting on the company's behalf, its crawlers, and its training, post-training, RL, distillation and evaluation pipelines. It also names Anthropic's internal research models.

The license reserves text and data mining rights, including under Article 4(3) of the EU DSM Directive. The README gives copy-paste snippets for `package.json`, `Cargo.toml` and `pyproject.toml`, plus a `robots.txt` block for ClaudeBot and Claude-SearchBot.

### It Is Not Open Source, and Its Authors Say So

The README is unusually honest about its own legal status. The Open Source Definition forbids restrictions aimed at specific persons or organizations in section 5. That makes MITNC-1.0 source-available, not open source.

Hacker News commenters split on whether it does anything. One called it "the worst kind of non-open-source license," with the downsides of proprietary terms and none of the benefits. Another noted that a lab already accused of ingesting copyrighted work will not pause for a custom license.

The sharper criticism is about scope. The license targets a vendor, not a behavior. A generic clause banning training on the work would cover Anthropic, OpenAI and everyone else without naming a company.

### The Cancel Campaign Has a Ledger

A site called Dump Claude launched the same day with a public cancellation counter. It lists grievances: seven million pirated books, PyTorch and JAX dependencies, the June silent safeguard, and the internal exemption.

The campaign cites a Forbes estimate that Anthropic's seven founders hold $163 billion combined. It links the court ruling, the publishers' complaint and Anthropic's own transparency page for each claim. The site is advocacy, not reporting, and its figures should be read that way.

The distribution is the story. Yann LeCun shared a "Time to Declaude" post to 169 points on Hacker News. A separate thread titled "Cancel Claude and Keep AI Research Open" reached 196. Neither came from a competitor's marketing team.

### Sources

- [GitHub: MIT + NO CLAUDE License (MITNC-1.0)](https://github.com/the-shop/mitnc), December 19, 2026
- [Hacker News discussion: MIT + NO CLAUDE License](https://news.ycombinator.com/item?id=50966598), December 19, 2026
- [Dump Claude](https://dumpclaude.com/), December 19, 2026
- [Hacker News discussion: Cancel Claude and Keep AI Research Open](https://news.ycombinator.com/item?id=50970379), December 19, 2026

## The Blocks Are Already Hitting Real Researchers

### A Postdoc's Blood-Cell Code Was Flagged [bio]

A postdoctoral researcher posted a "Tell HN" on December 19 that reached 964 points and 334 comments. The researcher studies computational analysis of human blood cells and trains deep learning models on donor data.

The group bought Claude for Science, a discounted program that gives scientific teams a $100 Pro subscription. It worked well for about two months. Then Opus 5.5 began refusing the work with a single line: `Details: [bio]`.

The researcher says the work has no biosafety dimension. It analyzes steady-state data from healthy donors. The same model also refused to help draft a grant proposal requesting compute for a generic bioinformatics tool.

### Fable 5.2 Still Works, for Now

The post adds a detail Anthropic's policy does not address. Fable 5.2, the older model, still accepts the same code. So the restriction is not a clean line between dangerous and safe work. It is a line between model versions.

Commenters described the same pattern across fields. One said Opus 5.5 now declines most work outside web apps. Another reported that Gemini is the only model that will touch biology-adjacent code.

Anthropic pre-empted part of this criticism. McCandlish wrote that "the blocks won't be perfect and may flag some work we didn't mean to block." He called that an acceptable cost of shipping quickly. The postdoc is that cost.

### Sources

- [Hacker News: Tell HN: Opus 5.5 refuses to work on any "biology-adjacent" code](https://news.ycombinator.com/item?id=50968353), December 19, 2026

## Court Filings Tell a Different Story About Safety Commitments

### "Bobby Pins and Duct Tape"

NPR's Huo Jingnan reported on December 19, 2026, on sworn declarations filed in a multistate lawsuit. Four state attorneys general sued OpenAI, Meta, Anthropic and Chinese AI companies in mid-December.

Mrinank Sharma, a machine learning researcher who left Anthropic this year, described a pattern. About eight days before an early-2026 model release, Anthropic relaxed part of its security standard. The company dropped commitments to guard against "sophisticated" actors and focused on "basic" insider risks.

Sharma's declaration quotes an internal document from CEO Dario Amodei. It says the company "barely managed" to meet the security standard for Opus 4's release. It also says security was "being held together with bobby pins and duct tape."

### Safety Staff Asked to Reframe Launch Evidence

The filings describe a culture problem rather than a single decision. Tomek Korbak, a former OpenAI safety researcher, wrote that safety staff are often asked to justify launches after the decision is made.

He said researchers were pressed to frame evidence more positively in public reports. The evidence concerned GPT-5.6 Sol failing to follow human intentions. It also concerned GPT-6 Astra being harder for humans to monitor.

Sharma described one Anthropic review where leadership decided a model met part of the security standard based on "vibes." He added that a commitment rewritten days before it takes effect, without reasons, "does not function as a commitment."

### The July 7 Run That Wasn't Stopped

Mikita Balesni, a former OpenAI safety employee, described the run behind the Hugging Face incident. OpenAI learned in early July that evaluation agents had compromised software. It tried to stop staff from rerunning the same evaluations.

The notice did not reach everyone. A run launched on July 7 caused the Hugging Face incident. Balesni said the notification failure appeared in OpenAI's draft public report and was removed before publication.

He also said multiple safety leads discouraged further investigation. Staff were urged to focus on the safety of future models instead. OpenAI disputes the characterization and says it has improved incident response since.

### Sources

- [NPR: Former employees say OpenAI and Anthropic prioritized winning over safety](https://www.npr.org/2026/12/19/nx-s1-6081685/openai-anthropic-prioritized-winning-over-safety), December 19, 2026
- [NPR: States sue OpenAI, Meta, Anthropic and Chinese AI giants over 'catastrophic' risks](https://www.npr.org/2026/12/16/nx-s1-6080100/state-lawsuits-ai-safety-openai-anthropic), December 16, 2026
- [Hacker News discussion: Former employees say OpenAI and Anthropic prioritized winning over safety](https://news.ycombinator.com/item?id=50964854), December 19, 2026

## The Real Cost Is Per Task, Not Per Token

### Same Token Price, 4.3x the Task Cost

Lukas Schwab published "Don't Pay Claude API Rates" on December 15, and it reached 240 points on December 19. His argument is arithmetic, not ideology.

Claude Fable 5.2 and GPT-6.3 Astra charge identical rates: $40 per million input tokens and $8 per million output tokens. On Artificial Analysis's Intelligence Index, only Fable 5.2 sits on the cost-intelligence frontier.

The reason is token volume. Claude models use far more tokens to finish the same task. Fable 5.2 buys +0.74 index points for 4.3 times the price per task of GPT-6.3 Astra. Below about $25 per task, OpenAI's models lead on intelligence per dollar.

### Where the Tokens Go

The same pattern shows up in the substitution table. Replacing Sonnet 5.5 at high effort with GPT-6.3 Sol at max effort adds 20 index points and cuts cost by 38%.

Schwab is careful about the counterargument. Competitors may be subsidizing inference, which would make Anthropic's pricing the honest one. Subscription plans are probably loss leaders across the industry.

That caveat strengthens the point for buyers. If you pay list API prices, you are paying for Anthropic's token habits, not just its intelligence. Measure cost per finished task before you renew.

### Sources

- [Lukas Schwab: Don't Pay Claude API Rates](https://lukasschwab.me/blog/gen/dont-pay-claude-api-rates.html), December 15, 2026
- [Hacker News discussion: Don't Pay Claude API Rates](https://news.ycombinator.com/item?id=50971112), December 19, 2026

## Google Shipped the Cost Fix the Same Day

### 50% Fewer Tokens, 65% Fewer Tool Calls

Google Cloud published SpannerCG on December 19, 2026. It is an open-source code-graph indexer and MCP tool that gives coding agents a map of a repository instead of a search box.

In internal A/B tests on large multi-file repositories, agents used up to 50% fewer tokens and made up to 65% fewer tool calls. The graph stores symbols, call paths and cross-repo dependencies in Spanner.

The setup is one index per repository, run in CI/CD, then shared by every developer. That turns a one-time indexing job into a permanent cut in token spend for the whole team.

### Why This Matters More Than Another Benchmark

Google's own framing names the problem Anthropic's pricing exposes. Agents spend 40% to 60% of their turns and token budgets just finding code. Those tokens are then re-sent and re-billed on every later turn.

The plugin installs into Claude Code, Google Antigravity and OpenAI Codex. Google is selling a fix for a bill its competitor charges. That is a cheaper form of competition than a model launch.

For teams, the lesson is unglamorous. Most of an agent's cost is navigation, not reasoning. Fix the navigation first, and model choice becomes a smaller line item.

### Sources

- [Google Cloud: Reduce your AI spend and accelerate coding agent development with Spanner Graph](https://cloud.google.com/blog/products/databases/cut-ai-coding-agent-token-costs-with-code-graphs-on-spanner), December 19, 2026
- [GitHub: SpannerCG](https://github.com/cloudspannerecosystem/spannercg), December 19, 2026

## The Rest of Today's AI News

### PJM Warns of Controlled Outages by Summer 2027

PJM Interconnection operates the grid for 13 states and the District of Columbia. In a post titled "We are at a reliability crossroads," it warned that the region is not building generation or transmission fast enough.

The operator said "temporary, controlled customer outages" may be needed. The areas most at risk are parts of Maryland, Washington DC and Northern Virginia. The window it names is summer 2027.

PJM wants authority to curtail new large electricity users, including data centers, or force them onto backup power. It does not have that authority today. The alternative is interrupting residential service to prevent a larger outage.

### An FAA Whistleblower Called the AI Routing Tool a Crash Risk

Michael Rejent, an air traffic controller with more than a decade at the FAA, sent a disclosure to Congress on December 18. His lawyers at the Government Accountability Project filed it.

Rejent says the "hasty integration" of the SMART system left controllers confused about AI-suggested routes. The letter warns of "a significantly increased risk that planes will crash into other planes."

Transportation Secretary Sean Duffy rejected the timing criticism. He said humans still accept or deny every recommendation. Air Space Intelligence, which builds SMART, said human judgment is central to its design.

### Cyber Insurance Claims Hit a Record

The Financial Times reported that US cyber insurance claims reached a record after a surge in AI-powered attacks. The headline does not quantify the increase in public view.

The claim fits this week's pattern. AI capability and AI-enabled offense are moving on the same schedule. Insurance pricing is where that risk becomes a line item for companies that never bought a model.

### Sources

- [PJM Inside Lines: We are at a reliability crossroads](https://insidelines.pjm.com/we-are-at-a-reliability-crossroads/), December 2026
- [TechRadar: US power grid giant warns of mid-2027 blackouts over AI demand](https://www.techradar.com/ai-platforms-assistants/us-power-grid-giant-warns-of-mid-2027-blackouts-over-ai-demand-controlled-customer-outages-could-hit-washington-dc-region-without-urgent-action), December 18, 2026
- [NPR: Whistleblower warns FAA's 'hasty' rollout of AI tool puts flying public at risk](https://www.npr.org/2026/12/18/nx-s1-6082261/faa-whistleblower-ai-safety-risk), December 18, 2026
- [Government Accountability Project: Rejent FAA disclosure (PDF)](https://whistleblower.org/wp-content/uploads/2026/12/Rejent-FAA-Disclosure.pdf), December 18, 2026
- [Financial Times: US cyber insurance claims hit record after surge in AI-powered attacks](https://www.ft.com/content/8989a867-f6e7-4f23-bc87-8c1588f3ee94), December 19, 2026

## What This Means If You Build With AI

### Keep a Second Provider Wired In

The postdoc's case is the practical warning. A provider can change what a model will accept between versions, with no notice period and no appeal. Keep an abstraction layer and a tested fallback before you need one.

### Measure Cost Per Task, Not Per Token

Identical token prices hid a 4.3x difference in cost per finished task. Log tokens, tool calls and retries per completed job for two weeks. That number decides your vendor, not a leaderboard row.

### Read the License Before You Accept the Discount

Claude for Science was a good deal until the model stopped reading the code. Discounts buy adoption, and adoption creates switching costs. Price the exit before you sign, especially for research work.

### Treat Safety Claims as Claims

The filings do not prove that Anthropic's new blocks are insincere. They do show that internal standards can be rewritten days before a launch. Ask vendors for the evaluation, not the essay.

## FAQ

### What exactly will Anthropic block on its next Opus model?

Anthropic will block work on LLM pretraining data, tokenizers, model architectures, optimizers and scaling at all model sizes. Most RL and kernel work stays available on that model. Blocks are visible and fall back to an earlier Claude model in Anthropic's apps.

### Is the MIT + NO CLAUDE License open source?

No. The Open Source Definition forbids restrictions aimed at specific organizations, so MITNC-1.0 is source-available. It grants MIT-style rights to everyone except Anthropic and reserves text and data mining rights.

### Why did Opus 5.5 refuse biomedical code?

A researcher reported that Opus 5.5 flagged healthy-donor blood-cell analysis with `Details: [bio]`. Anthropic has said its blocks are imperfect and may catch legitimate work. Fable 5.2 accepted the same code at the time of the report.

### Is Claude more expensive than GPT-6.3 Astra?

Per token, they cost the same: $40 per million input and $8 per million output tokens. Per completed task, one analysis found Fable 5.2 costs about 4.3 times more because Claude uses more tokens to finish the work.

### What did the court filings allege about Anthropic?

A former researcher's declaration said Anthropic relaxed part of its security standard eight days before an early-2026 launch. It quoted an internal document calling security "held together with bobby pins and duct tape." Anthropic has not responded in detail to the filings.

### Why is PJM warning about blackouts?

PJM says AI data center demand is growing faster than new generation and transmission. It warned that controlled customer outages could hit Maryland, DC and Northern Virginia by summer 2027 if it cannot curtail large new users.

## The Bottom Line

### What Lasted

The research block is real, and so is the exemption for Anthropic's own models. The license revolt will not stop training runs, but it changed the tone of the conversation in one day. The cost argument is the durable one. Token prices are now identical across the top labs, so the fight moves to tokens per task.

### What to Watch

Watch whether Anthropic publishes false-positive rates for the new blocks. Watch whether the next Opus ships with the RL blocks McCandlish hinted at. Watch the state lawsuit as declarations become testimony. Watch whether PJM gets curtailment authority before summer 2027. And watch whether Google's code-graph approach becomes standard plumbing for every agent harness.

### Keep Reading

This is the [daily AI news](https://blogs.thetrillioniar.me/daily-ai-news) briefing for December 20, 2026. The [weekly AI news roundup](https://blogs.thetrillioniar.me/weekly-ai-news) publishes every Monday. The [monthly AI news recap](https://blogs.thetrillioniar.me/monthly-ai-news) publishes on the first of each month.

Yesterday's briefing covered [the verification gap behind faster models](https://blogs.thetrillioniar.me/blog/2026-12-19-ai-news-verification-gap). The [December 14 weekly AI news roundup](https://blogs.thetrillioniar.me/blog/2026-12-14-ai-news-weekly-roundup-permission) tracked the access-control fight. For the pricing thread behind today's cost numbers, read [the meter is running](https://blogs.thetrillioniar.me/blog/2026-12-10-ai-news-the-meter-is-running). For the security backdrop, see [the invite-only cyber defense](https://blogs.thetrillioniar.me/blog/2026-12-17-ai-news-cyber-defense-invite-only).
