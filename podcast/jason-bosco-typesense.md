# What Jason Bosco taught me about refusing VC money on purpose

*Dev Propulsion Labs · August 2025*

I'm Victoria Melnikova, and I recorded this episode of Dev Propulsion Labs with a founder who has turned down more venture capital than most founders ever get offered. Jason runs Typesense, an open source search engine serving over 10 billion searches a month on Typesense Cloud alone, with 11 people and no outside funding. He's talked to roughly two dozen VCs and said no to all of them.

- YouTube: https://youtu.be/CCiR5_IPlZI
- Show notes: https://evilmartians.com/events/podcast-founder-typesense-jason-bosco

Before Typesense, Jason was the second engineer at Dollar Shave Club, employee number ten or so, and left as VP of Engineering when the company was around 450 to 500 people. In 2012 he and the other early engineers decided Magento couldn't do subscription e-commerce the way they needed, so they rebuilt it in Rails. None of them knew Rails. They were productive inside a month or two.

## Two bad search deployments are a product spec

Jason's first run-in with search was Solr and its XML configs, which he put up with because he didn't know any better. The second was Elasticsearch at Dollar Shave Club, powering search for support agents across customer names, emails, and billing details. As the data grew, it would fail catastrophically, and an engineer would lose a couple of days debugging while agents fell back to slower database search.

His co-founder had hit the same wall at a price-comparison site with billions of rows. So had everyone else they asked. Say "Elasticsearch" to a peer and you get a sigh.

The conclusion they drew was a trade-off, not a complaint. Elasticsearch made everything configurable, which means anything you can dream of probably exists, and it also means hundreds of pages of documentation between you and working search. Typesense took the site and app search slice and drew the line explicitly: zero config for about 80% of use cases, a few flags to tune the next 15%, and a flat no to the last 5%. That last 5% is where complexity explodes.

## Open sourcing the paid features made them better

Typesense started in 2015 as a side project, went open source in 2018, and went full time in 2020. In between, they tried to monetize the usual way: premium features on top, sold as a pro license.

It went badly. One or two people bought it, and one of them bought it out of goodwill because he'd been asking a lot of questions and wanted to compensate them somehow.

Meanwhile Algolia got expensive, and Algolia's unhappy customers started finding Typesense. They asked for Algolia's features, which Typesense added. They also wanted something hosted, and some of them said plainly that they'd pay for it. So Jason and his co-founder quit their jobs, built Typesense Cloud, and open sourced the previously closed features too, since people were offering money for hosting and nobody was buying licenses.

The part he only saw in hindsight is that those formerly closed features matured much faster once open source users could touch them. People used them, found bugs, and reported use cases the team hadn't considered. Feedback to a closed SaaS company feels like filing a form into the void. In open source the discussion is public, and you're talking to the person who wrote the code.

## Profitability is a failing grade in VC land

The conversations with VCs are what sent Jason down the rabbit hole of understanding venture as an investment vehicle: what a fund has to show its own LPs, why nine companies are expected to fail so one can pay back the fund.

> "We don't want the gamble on TypeSense the company to end up affecting TypeSense the product."

He's watched good products shut down because they couldn't hold the trajectory the funding required. He thinks about Typesense on a hundred-year horizon, and VC timelines run about a decade. There's also no middle ground: being profitable reads as failure, because why wouldn't you plow that back into growth?

His other argument is about product shape. Proving VC-scale returns means chasing new market segments, which means niche features, which means a bigger team maintaining more complexity. That's the opposite of the product Typesense is trying to be. Right now the only thing they sell is Typesense, to customers. No second product for investors.

## Billboards instead of a funding announcement

Without funding rounds, Typesense had no standard way to signal that it was real. So they bought billboards, hundreds of them across San Francisco.

> "I didn't realize you were this big, that you could do hundreds of billboards in SF."

That's the feedback they got, and it's exactly what they were buying. Billboards are expensive, which is the whole point: cost is the credibility proxy a press release about a Series A usually provides.

Jason flew out and saw them in person, riding public transit around the city. One stood in front of the Exploratorium, which he'd last visited as an undergrad. He named that as the moment from his career he's most glad about, over the Super Bowl ad he worked on at Dollar Shave Club.

On the team: everyone is engineering except one marketing coordinator. The writing that builds Typesense's presence is Jason at his keyboard, and he's blunt that it takes restraint not to lose an hour to doom scrolling every time he opens the app.

## Find what people will pay for before you build the rest

His advice to early founders is one line, and it's the one I keep repeating to our clients.

> "If it is hard for you as a founder to convince someone to pay you, it's never going to get easier from there."

What you're looking for is the thing someone says they'd happily pay 10x for. Find it early, not later. He thinks that's just product-market fit described honestly.

The warm fuzzy was in the same key. He wakes up, asks what the top thing customers are asking for, works on that, and worries about nothing else. He called it liberating, and said he's found his thing.
