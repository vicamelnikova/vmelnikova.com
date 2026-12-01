# What Nikita Shamgunov taught me about choosing your customer before your product

*Dev Propulsion Labs · November 2023*

I'm Victoria Melnikova, and this is the Dev Propulsion Labs episode I still quote at founders. Nikita Shamgunov was running Neon and sitting as a partner at Khosla Ventures at the same time, having already co-founded MemSQL and scaled it to around $40M ARR. The line that stuck with me wasn't about databases at all.

- YouTube: https://youtu.be/wLRnSH_gxCo
- Show notes: https://evilmartians.com/events/dev-propulsion-labs-episode-2-nikita-shamgunov-neon

Nikita's path ran through competitive programming in post-Soviet St. Petersburg, where professors moonlighted teaching math and computer science at his high school. He reached the ACM ICPC finals twice and took a bronze medal. He emailed the dean of the ITMO computer science department, a department of maybe 30 or 40 students a year, and got accepted on the spot.

## The sale you choose becomes the company you build

At MemSQL, the first customer came through an introduction from Gary Tan. They closed $50,000 nine months in, worked hard to keep that customer, and lost them a few months later because the technology wasn't ready. By summer there was another sale, this time for a distributed system they hadn't built yet. They raised more capital, sprinted, shipped it, and hired a head of sales. That sequence set the company's path.

> "And the kind of sale you're pursuing kind of defines the type of company, the ideal customer profile (ICP), and it becomes part of the architecture of your company, actually."

By late 2023 Neon had already passed SingleStore's customer count, with 200,000 databases signed up and most of them on the free tier. SingleStore's revenue was still far larger. Same founder, opposite strategies, and Nikita was deliberate about the difference the second time around.

> "It will define what the technology looks and feels like. It will define the team you're actually building."

## Most of the time you're climbing

I asked whether product-market fit feels like a wheel rolling downhill. At SingleStore it never did, because every time they hit a revenue goal they raised the bar. Neon felt easier at the low end of the market, but the deal sizes were smaller and pushing upmarket meant figuring out a new cohort from scratch each time.

> "It's so much slower going uphill, and then you zip through downhill, and then you're climbing again. So most of the time, you're climbing."

He tracks it with OKRs and says the method matters less than setting goals and hitting them. In enterprise sales half the deals close in the last few weeks of the quarter and a chunk of those on the final day, so you don't know whether you made the number until midnight. The part founders underweight is accountability across the whole company.

> "That's one of the operating principles in a startup—everything is important. If you think something is not important, just don't do it at all."

## He gives Neon's design a six out of ten

Neon's brand was one of the reasons I wanted him on the show. The website, the positioning, the way the whole thing looked next to other infrastructure companies. I told him so, and he didn't take it.

> "As for the internal design, I'll give us a six out of ten, but I want it to be a nine. So, we'll step up."

The brand work came from Pixel Point, a European agency he was happy to name, and a Head of Design was starting on September 4th. The website copy was aimed deliberately at a deeply technical reader who knows modern cloud architecture, maybe further into the weeds than it needed to go. Underneath it sits the systems work that makes the database behave like a URL: separation of storage and compute, next-generation storage, autoscaling.

> "I think the package is good, but it's not at the iPhone level yet."

He also named Supabase as his fiercest competitor and credited them with pushing Neon to be better. Nobody says that on a podcast unless they mean it.

## Cross $20M fast or you can't afford the engineering

For a founder who came up through SQL Server and distributed systems, Nikita was the most commercially blunt guest of the season. Neon introduced billing in April 2023 and was ahead of plan by the time we recorded. His threshold is a baseline somewhere north of $20 million in annual run rate, because below that a hardcore technology company is too expensive to operate. Somewhere around $30 to $40 million you get optionality: you can decide how large engineering and sales should be, or constrain the company and run it profitably.

The team side of that has its own rule. Nikita's framing is that the team you build is the company you build, and the architectural decision to separate storage and compute told him exactly who belonged on the founding team. Stas and Heikki filled that DNA. Two other early founders didn't work out, one asked to leave and one self-selected out when the uncertainty got uncomfortable, and he counts both as good outcomes.

## The Ballmer bit

The warm fuzzy at the end of every episode asks what makes a founder feel great about what they're doing right now. Nikita's answer was developers, and then the team that gets to build something from nothing.

> "That vibe from Steve Ballmer in the '90s where he's jumping on stage and yelling 'developers, developers, developers' kind of never gets old."

His call to action was equally unvarnished: go to neon.tech, take it for a spin, and if it sucks, don't use it.
