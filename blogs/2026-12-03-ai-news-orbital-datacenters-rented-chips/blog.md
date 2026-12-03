---
title: "AI News Dec 3: The Exit Plan Is Orbit, On-Prem and Rented Chips"
meta_title: "Daily AI News Dec 3: Orbital Datacenters, Rented Chips"
author: Abdul Hadi
date: 2026-12-03
updated: 2026-12-03
slug: 2026-12-03-ai-news-orbital-datacenters-rented-chips
image_alt: "Editorial card for Daily AI News Dec 3 with the headline The Exit Plan and three statistics: 1M satellites approved, 28% of Flock cut, and $12.2B Salesforce guide missed"
description: "Daily AI news for Dec 3: Nvidia plans an orbital datacenter, Meta rents Google TPUs, Claude goes on-prem, and Flock cuts 28% of staff."
keywords: daily AI news, AI news today, orbital datacenters, Nvidia SpaceX, Kyber Galaxy, Meta TPU lease, Claude on-prem, Flock layoffs, Salesforce guidance, Siri AI news
tags: AI, LLM, TechNews, Nvidia, Chips, Policy, Privacy
---

## Today's Storylines

### The Industry Found an Exit

The daily AI news for December 3 is about an industry looking for a way out. Nvidia wants to put datacenters in orbit. Meta wants to rent chips instead of buying them. Anthropic will now run Claude inside your own building.

That is the AI news today. None of these moves makes AI cheaper or safer on its own. Each one moves a cost, a risk, or a legal problem somewhere the customer cannot see it.

### The Five-Minute Version

- Nvidia and SpaceX unveiled Kyber Galaxy, a 72-GPU orbital rack, with a first launch planned for next year.
- Jensen Huang spent 11 hours before two House committees and conceded that Nvidia chips have been smuggled to China.
- AWS will run Claude inside customer datacenters through AI Factories, with inference staying on premises.
- Meta is nearing two chip-rental deals with Crux AI and Google Cloud, each reported in the tens of billions.
- Flock Safety cut 28% of its staff, about 350 jobs, after cities canceled license-plate camera contracts.
- Apple signed more than 20 news publishers to feed Siri AI, without disclosing the terms.
- Salesforce guided fourth-quarter revenue to $12.2 billion, below the $12.3 billion analysts expected.

### Why This Edition Follows the Exit

The loudest story this week was a product launch. The durable story is the exit: compute leaving the planet, capex leaving the balance sheet, inference leaving the vendor's cloud, and accountability leaving the room.

This edition follows the exit. For the week as a whole, read the [weekly AI news roundup](/weekly-ai-news). For the longer trend, the [monthly AI news recap](/monthly-ai-news) explains how AI got priced in November. Every briefing since September sits in the [daily AI news](/daily-ai-news) archive.

## Nvidia Is Putting a Datacenter in Orbit Because Earth Said No

![Editorial card for Daily AI News Dec 3 with the headline The Exit Plan and three statistics: 1M satellites approved, 28% of Flock cut, and $12.2B Salesforce guide missed](https://blogs.thetrillioniar.me/blogs/2026-12-03-ai-news-orbital-datacenters-rented-chips/image.png)

### What Nvidia Announced

At GTC DC on December 2, Nvidia unveiled Kyber Galaxy, a space-qualified version of its Vera Rubin NVL72 rack. It holds 72 Rubin GPUs and 32 Vera CPUs in about one-third of the volume.

Nvidia built it with SpaceX. The first unit is expected to launch next year inside SpaceX's solar-powered Starmind satellites. SpaceX acquired xAI in February 2026, which puts the model lab and the launch provider under one roof.

Nvidia also shipped a Space Computing Platform with GeoNeMo, CuGeo and cuRF libraries. The pitch is simple: process satellite data next to the satellite, then send only the answer down.

### The Cooling Bill Physics Forgot

Space has no air. A datacenter in vacuum cannot dump heat by blowing air across a coil. It must radiate heat away, and radiation scales with the fourth power of temperature.

At a coolant temperature of 100°C, a perfect blackbody rejects about 1.1 kilowatts per square meter. A 175-kilowatt satellite therefore needs roughly 160 square meters of radiator, or about 80 square meters if both sides face away from the sun.

That is a radiator close to the size of a singles tennis court, before you add solar panels, fuel, or the launch fairing. Nvidia's one-third-size rack saves launch mass. It does not repeal thermodynamics.

### The Regulatory Arbitrage

The FCC approved SpaceX's request for up to one million satellites carrying orbital AI datacenters last month. The first satellites must launch by 2033, and the full constellation by 2040.

That approval is the real product. A terrestrial datacenter needs land, water, power, a zoning board, and a community that will not vote it out. An orbital one needs a spectrum license and a rocket.

Local opposition is now a measurable cost. PwC expects about $800 billion of AI infrastructure investment this year, rising toward $1.8 trillion by 2050. Communities that block builds are not stopping the spending. They are pushing it into the sky.

### The Cost Premium Is Still 3x

Boston Consulting Group puts space datacenters at roughly three times the cost of Earth-based ones today. It expects that premium to fall to about 1.5 times within a decade.

The Government Accountability Office listed cooling and orbital traffic as the main hurdles. Google's Project Suncatcher launched a prototype in October. Microsoft, Amazon and Blue Origin are all studying the same idea.

Nvidia's launch is a reference design, not a business case. The business case is that the alternative, a terrestrial build in a hostile county, is getting harder every quarter.

### Sources

- [Nvidia Partners With SpaceX To Launch Datacenters Into Space](https://www.nextplatform.com/compute/2026/12/02/nvidia-partners-with-spacex-to-launch-datacenters-into-space/5313880/), The Next Platform, December 2, 2026
- [FCC authorizes one million satellites for data centers in space](https://www.fcc.gov/document/fcc-authorizes-1-million-satellites-data-centers-space-0), FCC, November 2026
- [Space-based data centers: cost outlook](https://www.bcg.com/publications/2026/space-based-data-centers-cost-outlook), Boston Consulting Group, 2026

## Jensen Huang Spent 11 Hours Admitting What He Denied for a Year

### What Changed Under Oath

Nvidia CEO Jensen Huang testified for 11 hours across two House committees this week. Under questioning, he conceded that advanced Nvidia chips have been smuggled to China.

That is a reversal. Huang had called chip smuggling "fake news" for more than a year. Committee chairman John Moolenaar said Huang "dropped his longstanding argument."

Huang also said Nvidia never sold restricted chips to customers it believed were diverting them. Both statements can be true. A company can obey the export rules and still lose control of its hardware after the sale.

### The Spy Question He Would Not Answer

The hearings were triggered by Huang's affair with Alice Huang. She is the former CEO of Megaspeed, and US officials allege she is a Chinese intelligence asset. He denied knowing she was a spy.

Moolenaar called Huang "naive" about foreign threats. The committee said Alice Huang had unmonitored access to devices holding sensitive Nvidia business information on at least one occasion.

Nvidia's general counsel, Tim Teter, testified the next day. Huang is due back for an open Senate hearing later this week. The transcript of the closed sessions is expected to be published.

### Why the Timing Matters

The testimony landed two miles from GTC DC, where Nvidia was announcing datacenters in space. One stage sold the future. The other stage audited the past.

Nvidia's stock is down about a fifth since the affair became public. S&P Global has put its credit rating under review, citing governance rather than demand. The company can still sell every GPU it makes. The question is who controls where those GPUs end up.

That question gets harder in orbit. A datacenter above the atmosphere is outside the customs regime that failed on the ground.

### Sources

- [Nvidia CEO Jensen Huang concedes AI chips being smuggled to China](https://www.rnz.co.nz/news/world/2972950/nvidia-ceo-jensen-huang-concedes-ai-chips-being-smuggled-to-china), RNZ, December 2, 2026
- [Willful blindness: lawmakers slam Jensen Huang for unsatisfying answers](https://www.rnz.co.nz/news/world/2955092/willful-blindness-lawmakers-slam-jensen-huang-for-unsatisfying-answers-on-nvidia-scandal-chip-smuggling), RNZ, December 2, 2026

## Claude Moves On-Prem Because "Trust Us" Stopped Working

### What AWS Announced

At re:Invent on December 2, AWS said customers can run Anthropic's Claude models inside their own datacenters through AWS AI Factories. Claude is served through Amazon Bedrock, but inference runs on hardware the customer owns.

The setup uses Nitro v7 with Zero Operator Access, on Trainium or Nvidia GPUs. Anthropic says inputs and outputs stay on premises. Akbank, Forlex and Petrobras are named as early customers.

AWS also added a Managed Knowledge Base, agent web search, and WAF controls for AI traffic to Bedrock AgentCore. Customers created twice as many agents in the third quarter as in the previous three quarters combined.

### The Sentence That Explains the Deal

The Register summed up the shift better than any press release: a zero-data-retention agreement is "a promise rather than a technical barrier."

That is the whole market. Enterprises do not want to trust a model vendor's policy. They want the model to run where their security team can see it.

Anthropic's alternative, Enterprise Frontier Safeguards, gives customers a controlled encryption key. It is still in beta and has exceptions when Anthropic-managed storage is involved.

### What Customers Actually Get

They get Claude's weights on their own metal, inside their own network, under their own patch schedule. The model cannot phone home with a prompt because there is no home to phone.

They also get a version of Claude that may lag the hosted model. On-prem releases move slower, because every update has to be validated against the customer's hardware and security posture.

The capacity is fixed. A cloud customer can burst into more GPUs during a launch week. An on-prem customer owns the rack, the power bill, and the queue.

### The Hidden Cost of Owning the Metal

On-prem moves the security burden to the buyer. AWS promises zero operator access, but the customer still secures the building, the network, and the model weights.

It also moves the cost from a monthly bill to a capital budget. That is attractive to a bank or an oil company that already runs datacenters. It is a bad trade for a startup with three engineers.

The deeper shift is strategic. Model vendors spent two years arguing that their cloud was safer than your basement. This week, the largest cloud vendor started selling the basement.

### Sources

- [Run Claude on-premises via AWS AI Factories](https://claude.com/resources/articles/run-claude-on-premises-via-AWS-AI-factories), Anthropic, December 2, 2026
- [AWS will let you run Claude on-prem so you don't have to trust Anthropic with your data](https://www.theregister.com/ai-and-ml/2026/12/02/aws-will-let-you-run-claude-on-prem-so-you-dont-have-to-trust-anthropic-with-your-data/5314063), The Register, December 2, 2026

## Meta Would Rather Rent Google's Chips Than Buy Them

### What Bloomberg Reported

Bloomberg reported on December 2 that Meta is nearing a deal to lease AI chips from a Google-Blackstone venture. Follow-up coverage named two arrangements: capacity from Crux AI, a TPU neocloud, and a separate deal with Google Cloud.

Each deal is reported in the tens of billions of dollars. Neither company has published terms. Crux AI hired Google's vice president of global infrastructure, Bikash Koley, in October.

Meta and Google have discussed putting TPUs in Meta's own datacenters since at least late 2025. The new structure is different. Meta would rent the capacity instead of building it.

### Why Leasing Changes the Math

A GPU purchase is capex. It hits the balance sheet, depreciates over five years, and needs a datacenter, a power contract, and a cooling plant to go with it.

A lease is opex. It shows up as a monthly cost, scales up or down, and keeps debt off the books. For a company already spending tens of billions on infrastructure, that accounting difference is worth as much as the chips.

It also buys speed. Meta can turn on capacity next quarter instead of waiting two years for a build. In a market where the model roadmap changes every six months, speed beats ownership.

### The Strategic Trap

The lease makes Meta dependent on a competitor. Google sells the TPU, owns the cloud, and now rents capacity to the company that runs Instagram and WhatsApp.

If TPU supply tightens, Google's own models get priority. If prices rise, Meta's multi-year contract locks in the increase. If the venture's financing wobbles, Meta's capacity is an asset in someone else's bankruptcy.

That is the same structure that built the AI debt pile. Banks financed chips, landlords financed datacenters, and operators signed long leases. Renting looks lighter until the lease is the largest fixed cost on the income statement.

### Sources

- [Meta Nears Deal to Lease AI Chips From Google-Blackstone Venture](https://www.bloomberg.com/news/articles/2026-12-02/meta-nears-deal-to-lease-ai-chips-from-google-blackstone-venture), Bloomberg, December 2, 2026
- [Meta nears deals worth tens of billions to rent Google's AI chips](https://thenextweb.com/news/meta-google-tpu-crux-ai-blackstone-lease-bloomberg), The Next Web, December 2, 2026

## Flock Cut 28% of Staff After Its Cameras Became the Story

### The Number Behind the Layoff

Flock Safety told employees on December 2 that it is cutting 28% of its staff, more than 350 jobs. The company had about 1,600 employees before an 18% cut in October.

Severance is at least nine weeks plus two weeks per year of service, with COBRA support and a two-year option exercise window. The company was valued at $8.4 billion in its last funding round.

The cuts came in two waves, three months apart. That is not a trim. It is a retreat.

### What Triggered It

Flock sells license-plate readers and a national searchable database of vehicle movements. 404 Media reported that local police used the system to look up cars for ICE. It also reported that a Texas officer searched nationwide for a woman who had self-administered an abortion.

Cities responded by canceling contracts or covering cameras. The company's own customers became its biggest liability. Flock says it will launch a product to curb officer abuse and consolidate its drone business.

### The Irony of the Safety Pitch

Flock's mission is public safety. Its growth problem is that the public stopped feeling safe about Flock.

A national database of every car's location is a powerful crime-fighting tool. It is also a surveillance system that runs without a warrant and depends on the judgment of every officer with a login.

The layoffs do not fix that. They shrink the team that would have to rebuild trust. The new abuse-prevention product is an admission that the old product created the abuse.

### Sources

- [Flock to Layoff More Than a Quarter of Staff After the Company's 'Most Challenging' Year Yet](https://www.404media.co/flock-to-layoff-more-than-a-quarter-of-staff-after-the-companys-most-challenging-year-yet/), 404 Media, December 2, 2026
- [Exclusive: Flock is laying off 28% of its staff](https://www.axios.com/2026/12/02/flock-safety-layoffs), Axios, December 2, 2026

## Apple Put 20 Newsrooms Inside Siri Without Disclosing the Price

### The Publisher List

Apple signed agreements with more than 20 news organizations to supply content to Siri AI. The list includes CNN, Condé Nast, the Los Angeles Times, the Associated Press, The Atlantic and the BBC. It also includes The Guardian, the Washington Post, Axios and USA Today.

Siri will use their reporting when users ask for news. Apple says more regional and global publishers are coming. It did not disclose what any publisher is paid.

The deals follow earlier licensing pacts between OpenAI and the AP, OpenAI and Condé Nast, and CNN and Google. Every major AI assistant now has a newsroom behind it.

### What Apple Gets

Apple gets fresh, licensed answers without crawling the open web or negotiating link by link. That reduces legal risk and gives Siri a citation it can show the user.

It also gets leverage. Publishers need distribution more than Apple needs any single publisher. The terms will be set by the side with the audience.

The timing matters. Siri AI was delayed for years and settled a $250 million class-action suit in May. Apple needs Siri to look reliable before iOS 27 ships broadly.

### What Publishers Get

They get reach, attribution, and a seat in the assistant that may replace search. They do not necessarily get a click.

That is the trade every publisher is making. An answer inside Siri can mention the Washington Post without sending anyone to washingtonpost.com. The value of the brand survives. The visit does not.

Apple has not published per-article fees, query caps, or opt-out terms. Until it does, the deal is a distribution promise with an unknown price.

### Sources

- [Apple Strikes Deals With News Outlets to Power Siri AI, Including CNN, Condé Nast and LA Times](https://variety.com/2026/digital/news/apple-siri-ai-news-outlets-deals-cnn-conde-nast-la-times-1236960843/), Variety, November 30, 2026

## Salesforce's AI Story Met Its P&L

### The Guidance Miss

Salesforce said fourth-quarter sales will be about $12.2 billion, just below the $12.3 billion analysts expected. Remaining performance obligations, a measure of booked business, were $65.3 billion and also missed.

The shares fell about 10% on December 2. The company had beaten third-quarter estimates. The problem was not the quarter. It was the forecast.

Salesforce has spent 2026 arguing that AI agents will expand its seat-based model. The guidance did not show that expansion arriving fast enough.

### The Acquisition Spree

Salesforce has announced more than 10 acquisitions this year. In October it agreed to buy Braze for $5.7 billion. In November it said it would buy Cresta, an AI customer service platform.

CEO Marc Benioff said adoption and consumption of AI products are accelerating. The numbers say the core business is growing slower than the AI story requires.

Buying AI revenue is faster than building it. It is also more expensive, and it does not prove that customers want the AI inside the core product.

### What It Says About Enterprise AI

Enterprise AI is entering the part of the cycle where every vendor has a demo and few have a P&L line. Salesforce is the clearest test because it sells to the exact buyers AI vendors covet.

The guidance miss does not mean AI failed. It means AI revenue is not yet large enough to move a company of Salesforce's size. That is a useful correction to the launch-week narrative.

The next quarter will show whether agents are a new seat, a cheaper add-on, or a feature customers expect for free.

### Sources

- [Salesforce gives outlook that misses estimates, fuelling malaise](https://www.businesstimes.com.sg/companies-markets/salesforce-gives-outlook-misses-estimates-fuelling-malaise), Bloomberg via The Business Times, December 3, 2026

## The Bottom Line

### Three Numbers to Remember

One million satellites, approved by the FCC. Twenty-eight percent of Flock's staff, cut in a single day. Twelve point two billion dollars, the Salesforce forecast that missed by a hundred million.

The first number moves compute off the planet. The second shows what happens when a surveillance product loses public consent. The third shows that AI revenue still has to survive an earnings call.

### What to Watch Next

Watch whether Kyber Galaxy actually launches next year, and whether Nvidia publishes radiator size and cost per token in orbit. Watch the open Senate hearing on Huang and the promised transcript.

Watch whether Meta's leases include capacity guarantees or just priority pricing. Watch whether Apple publishes publisher terms. Watch Flock's next earnings report for canceled contracts.

### Where to Follow This

Yesterday's briefing covered the [cheap models and hidden AI meters](/blog/2026-12-02-ai-news-cheap-models-hidden-meters) behind this week's pricing war. The [November monthly recap](/blog/2026-12-01-ai-news-monthly-recap-november) explains the $3.2 trillion debt layer underneath the chip leases.

This briefing runs every day. The weekly roundup connects the week on Mondays, and the monthly recap covers the month on the first. Both archives are linked at the top of this page.

## FAQ

### Are orbital datacenters actually cheaper than Earth-based ones?

No. Boston Consulting Group puts them at about three times the cost today. The premium may fall to 1.5 times within a decade. They are attractive because land, power and permits are getting harder to secure, not because the physics is cheaper.

### Did Jensen Huang admit that Nvidia chips were smuggled to China?

Yes. Under questioning in closed-door House hearings, Huang conceded that smuggling occurred. He had previously called the claim "fake news." He denied knowing that Alice Huang was a Chinese intelligence asset.

### What does running Claude on-premises actually change?

Prompts and outputs stay inside the customer's datacenter. The model runs on customer-owned GPUs, under the customer's security and patch schedule. The trade-off is fixed capacity, slower model updates, and a larger security burden on the buyer.

### Why is Meta leasing TPUs instead of buying them?

A lease turns capex into opex, avoids adding debt, and delivers capacity faster than a datacenter build. The risk is dependence on a competitor. Google controls the TPU supply and could prioritize its own models during a shortage.

### Why did Flock cut 28% of its staff?

Cities canceled license-plate camera contracts after reports of police misuse. Officers used Flock's national database for ICE lookups and to search for a woman who had an abortion. The backlash hit revenue, and Flock cut more than 350 jobs after an 18% cut in October.
