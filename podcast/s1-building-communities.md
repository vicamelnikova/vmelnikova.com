# What we learned about building communities around products

*Dev Propulsion Labs · March 2023*

I'm Victoria Melnikova, and this was the first episode we ever recorded. Four people who run developer communities for a living spent an hour and a half disagreeing with each other, and the most useful disagreement was about whether you can build a community at all.

- YouTube: https://youtu.be/-wqWQoqz9F0
- Show notes: https://evilmartians.com/events/dev-propulsion-labs-building-communities-around-products

The panel was Don Goodman-Wilson, who founded Katsudon.tech after developer relations work at GitHub, Slack and Sqreen; Sylwia Vargas, then running DevRel at StackBlitz; Ben Arent, developer relations manager at Teleport; and Andrey Sitnik, author of PostCSS, Autoprefixer and Browserslist, and a principal frontend engineer at Evil Martians.

## You can't create a community, only facilitate one

Don's position was the sharpest thing said all episode, and he called it his spicy take.

> "You can't create community, it's not a thing that you can do."

His argument: communities are gatherings of people who came together to solve a problem none of them can solve alone. Creating a community therefore implies creating a problem, and people only show up if solving it is in their own interest. What you can do is find a problem that isn't solved yet, find the people already working on it in isolation, and get them into the same room.

He was explicit about what that rules out. Opening a Discord server or putting a project on GitHub is providing a platform, not a community, and plenty of startups mistake the first for the second. The first move should be talking to people you already know who could seed it.

Ben had a worked example from the other direction. Before Mux launched, they noticed the video encoding world was split between video engineers and streamers with no shared place to argue about codecs, so they built that place first and let what they heard there shape the product.

Andrey's answer to who should be in charge came from Wikipedia, where he was an administrator. The project started as a scratchpad for people writing a real encyclopedia, and then the contributors took it over.

> "The whole Wikipedia was made not by the creator but by the community."

He watched the same thing happen to PostCSS. He designed it as a modular processor, people arrived and said they wanted a different system, and projects like CSSnext built their own brands on top of his technology. His word for the right role is embassy rather than leadership. He also gave the honest version of the downside: with no strong opinion about how the processor should be used, every plugin author had their own view, and most users just wanted one solution rather than a kit.

## Start when you're ready to show up, not before

Sylwia's answer to the timing question was as soon as possible, with two conditions attached: you're ready to show up consistently, and you're ready to support the community manager.

> "There's nothing worse in my opinion than building a momentum building a community you know building that trust and then just like disappearing because you have other priorities."

She also named the reason developer tool companies need this more than most. We say our product is built by engineers for engineers, and small companies tend to hire like-minded people even when they're trying not to, so you end up in a bubble with blind spots. A community whose feedback you trust is the cheapest way out of it. And a safe space to give feedback isn't enough on its own. People need to see their input acted on.

On who should lead it, she pushed back on the stereotype. Not the bubbly person, but someone honest and transparent who communicates with integrity, works as a diplomat, delivers bad news as well as good, and has a team behind them to pull in for technical depth.

## Incentives have to create value for the participant

Don reframed the usual question. Companies ask what a community is worth to the product. The better question is what value the product brings to the community, because that's what keeps people participating.

His examples were concrete. GitHub's sticker collection worked as currency ten years ago because getting one meant you'd met someone from GitHub, and rare designs carried status. Contributing to a well-known open source project improves your CV, your pay, and how your boss sees you. At Slack, he helped run a small venture fund that seeded three or four companies building chat apps for the marketplace, which was a real incentive even though the strategy didn't pan out.

Ben's version at Teleport is shaped by their privacy stance. They don't track installs, so they ask people to self-report by curling a message after installing, and send swag in return. They start with the lowest-value item and make you earn it, by showing a deployed cluster. The limited editions include a plushie.

Andrey's was cheapest of all. When someone built a PostCSS plugin, he'd tweet it from the project account and write suggestions for improving it. People were thrilled that somebody had noticed.

## Burnout in open source is a feedback problem, not a workload problem

Andrey made the point I think about most. At a job, burnout comes from working too much. In open source it comes from a lack of feedback, and we use the same word for two different things.

Early open source worked more like a village doctor arrangement: you did the work, and the village gave back in money, respect, personal contact, and the chance to change minds. Now, he argued, the industry treats open source as a labor market rather than a set of people. A maintainer gets one or two warm messages a month against four or five from outraged users. Conferences platform developers rather than maintainers. And the money that does flow goes to the top of the dependency tree, because sponsors only know the projects in their package.json.

His proposal was a subscription model that spreads a donation across every dependency, not just the visible ones. His estimate was that about 80% of open source maintainers don't want the job anymore and keep doing it out of obligation.

He also had a wry observation about why PostCSS has no toxicity problem: most community members never write messages to each other, they just write plugins.

## Set the culture early, because fixing it later is brutal

Don ran an online model train community years ago and had toxic members. He and the other moderators acted fast, and they handled it in public, so every other member could see the behavior wasn't tolerated. Participation grew afterward, because people felt safe.

When I asked whether you can clean up a mature community, he said yes but barely. The older it is, the more set the culture is, and you need perseverance, intervention, and the stomach to watch your member count fall while the toxic part leaves.

Sylwia's framing was that the emotion you found the community on becomes the emotion of the community. Gather people around anger or frustration and that's what you get. Gather them around solving something and the mindset shifts. She gave a shout-out to Sarah Rainsberger for how the Astro Discord holds space for its contributors, and made a point about rewarding documentation work, since people who start by fixing docs often move into engineering, and great docs may be exactly what your framework is missing.

Her last pitfall was about who designs these spaces. Most are built by men, and the problems that don't occur to the designers are the ones that hit everyone else. Her fix was a diverse team, on the grounds that open-mindedness doesn't substitute for lived experience.

Don added a recommendation I didn't expect.

> "Whatever you do for the love of God do not use slack for your discussion platform please."

No moderation tools, and design decisions that will never be reversed because Slack was built for a different use case. He recommends Discord instead, which does have ways to cut off common harassment vectors.

Ben closed on Teleport's own mistake: for a while, anyone who downloaded the community edition rather than enterprise was treated as someone who doesn't pay us. Some of their best advocates run the product in a home lab and Teleport at work, and they'd never have found that out by sorting people into two buckets.
