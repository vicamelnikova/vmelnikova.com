# What Ivar Østhus taught me about where to draw the open core line

*Dev Propulsion Labs · November 2023*

I'm Victoria Melnikova, and I closed out this stretch of Dev Propulsion Labs with Ivar Østhus, co-founder and CTO at Unleash. Most open core founders I talk to draw their paid line around features. Ivar draws his around organizations, and he has the measurements to defend it.

- YouTube: https://youtu.be/1kz7D7eMjQM
- Show notes: https://evilmartians.com/events/dev-propulsion-labs-episode-5-ivar-eusthus-unleash

Unleash started in a basement in Norway as a side project, and Ivar and his brother turned it into a full-time business in early 2021. The company sells feature management to enterprises. The thing Ivar sells internally is the open source project.

## Release nights in Norway are why Unleash exists

In 2014 Ivar was a tech lead at a large Norwegian company running more than 20 teams on one service. Releases happened a few times a year, on release nights, with people called in to work through the night on a high-risk operation. The company had already decided to move to continuous release, and Ivar's team set itself a weekly cadence: plan on Monday, ship something to users by Friday.

The problem was that real features take longer than a week, and the increments that fit inside a week often don't make sense to turn on for everyone. Feature branches made everything hard to test and left product managers with nothing to look at. He read up on trunk-based development, tried the feature-flag tools that existed, and none of them worked as a service across the multiple languages his microservices were written in.

So he built one in a couple of weeks. It was crude compared to what Unleash is now, but it let the team merge unfinished work into main and collect feedback from a small group of early users with low risk.

## A WordPress landing page was the whole business plan

For years it stayed a side project with a few maintainers. Then companies started running it in production, and they began emailing Ivar personally asking whether they could pay him to host it, or pay him to build an enterprise feature. That's when he brought in his brother, who had gone the management and business route while Ivar stayed technical.

They started in 2019 and spent a year talking to potential customers before anything else. The validation step was deliberately cheap: a very basic WordPress page with a sign-up button, and the question was whether anyone at all would sign up. What you bought was the open source project, hosted. Within a few weeks someone they'd never heard of signed up, having found it through the project.

His one piece of advice for founders is to start there. He didn't automate the hosting until there were ten customers, and only wrote a script then because doing it by hand was getting tedious and slightly different every time. Infrastructure as code and Kubernetes came at hundreds of customers, along with people hired to run it. Your goal early on is a customer you can learn from, not a product you're proud of.

## The line is the size of the team, not the feature

Ivar's open core boundary is the clearest I've heard anyone state on this show. Core feature flagging is free and open source: targeting, turning things on and off, all of it, for an individual developer or a small team. The paid product starts where organizational needs start.

The Enterprise version starts when you have many teams, compliance requirements, different permission levels across parts of the company, rules about who can change what in production, four-eyes approval on a flag, or an SLA you need somebody to answer. It's built directly on top of the same core and wears the same UI.

He admitted, on the show, that Unleash hadn't been transparent enough about where the line sat, that the internal decisions had been careful but the public explanation hadn't, and that he was writing a blog post about the philosophy. I appreciated that more than a clean answer would have been. We've drawn a similar waterline on imgproxy, where resizing and optimization stay free forever and the extras like watermarking and smart object detection sit behind a plan.

## 85% of the engineering goes into the free product on purpose

The number that makes the strategy legible: Unleash has measured the ratio between open source adoption and paying customers since 2021, and it has stayed stable. A bigger open source user base brings more customers, and commercial success sends more users back to the open source project. Because of that, roughly 85% of the previous year's work went directly into the open source product.

The sales team knows this and agrees with it, which removes the fight that kills most open core companies. Nobody is lobbying to hold a feature back to make the Enterprise tier sellable.

It works because of who Unleash sells to: companies with more than a thousand employees and 500 to 600 developers, often in finance or government. Buying software there is slow, with procurement, security reviews, and a long list of people who have to sign off. A strong open source product lets developers prove the thing solves their problem before anyone talks to sales, so the technical win is already in hand and the commercial conversation is only about terms.

## Human feedback arrives hours after you start, not weeks

Unleash's product vision is what Ivar calls purpose-driven feature management, and it's really an argument about feedback. There are technical metrics: error rates, response times, memory. There are product metrics: conversion, workflow duration. And then there's the one he says people forget, which is talking to actual humans.

His point is about timing. You can get human feedback earliest of all, within hours of starting a feature, before it works properly, because you can turn it on for the specific people who asked for it. That's not A/B testing or experimentation, which come much later. It's finding out whether you understood the problem.

Once you know which metrics matter for a given feature, the rollout can be automated against thresholds: don't progress to a wider audience until the error rate, the response time, and the customer effort score all clear their bars. Ship fast, but not faster than the evidence.

One more thing he said that I liked, given he runs a feature flag company. He'd be careful about building a new feature flag system today, because the category is crowded. There will always be badly solved problems worth going after, and the only way to find out that many people have one is to try to sell them something.
