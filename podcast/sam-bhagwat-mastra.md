# What Sam Bhagwat taught me about knowing when to build another framework

*Dev Propulsion Labs · May 2025*

I'm Victoria Melnikova, and I talked to Sam Bhagwat a few months after Mastra came out of YC's Winter 2025 batch. Sam had already built Gatsby, sold it to Netlify, and decided he was done with developer tools. Then he built another one. The part of this conversation I keep repeating to founders is how he describes the moment you stop hedging and commit.

- YouTube: https://youtu.be/4zvIv8ROAI0
- Show notes: https://evilmartians.com/events/podcast-sam-bhagwat-mastra-gatsby

Mastra is a TypeScript framework for building AI agents. Sam also wrote a short book, *Principles of Building AI Agents*, which is the kind of thing you do when you've decided the category needs explaining before it needs selling.

## 2025 feels like 2016 did

Sam's read on this moment comes straight from the Gatsby years. People picked up Gatsby to find out what React was, not because they had a blog to ship.

> "people were building Gatsby sites as a way to learn React"

He pointed out how contested React was in 2016 and 2017: the encapsulation of HTML, CSS, and JavaScript into a single JSX component, the virtual DOM, all of it argued over. Developers wanted to try it on something low stakes, so they built portfolio sites. His argument is that AI agents are in the same place now, except the curiosity isn't confined to frontend people. It's across the whole ecosystem.

## They didn't set out to build a framework

Sam and his co-founders Shane and Abhi left Netlify at different points and started building an AI-powered CRM. Then they got to the AI parts and found themselves writing agents, workflows, and RAG from scratch. They'd assumed someone had already solved this in JavaScript. The AI SDK was good. Most of the rest wasn't.

> "there's good, there's better, and then there's like this isn't even really in the same vicinity"

That's his comparison of Gatsby's developer experience, Next's, and what he found in the AI framework space. His inside-out view was that nothing was built for TypeScript people, and the quality bar was nowhere near where he wanted it. So they stopped building the CRM. Sam is blunt that there's no halfway option here: you either stay on the shore and live the life you planned, or you get on the boat.

## The first launch got an "oh, that's nice"

Mastra started in early October. The first version was visual-first rather than code-first, three weeks of work, and they took it to Next.js Conf. The reaction was polite, which Sam read correctly as a miss. Another three-week cycle, another launch, an initial burst of users, and then almost nobody stuck around.

What fixed it was three months in San Francisco during YC, surrounded by other startups in the batch who were using Mastra and complaining in Slack all day. They invited founders to their apartment to whiteboard what they were trying to build with AI, sometimes in Python, which was fine because the point was understanding the use case. When they relaunched in mid-February, it went viral.

The second thing he credits is content. Shane lived a few minutes' walk from the apartment Sam and Abhi shared, so he started recording videos on the walk over, talking through RAG or evals, and posting them on LinkedIn. Sam wrote the book. None of it is about Mastra directly.

Sam's conclusion was that the best way to tell people about Mastra was to talk about AI engineering, because anyone interested in AI engineering then finds the framework on their own.

## Elastic v2 was a boundary, not a compromise

Mastra ships under the Elastic v2 license instead of MIT. Sam's reasoning is about timing: open source projects used to get a year or two of toiling in the dark before anyone paid attention. Mastra grew faster in seven or eight months than Gatsby did in its first couple of years, which means the bright lights arrive before you've figured out what the landscape looks like. One comment on the Hacker News launch post raised it, and a person or two has told him their company has a strong stance on licenses. Otherwise, explaining the reasoning has been enough.

I think setting a boundary like this is a skill, not a retreat. It's what makes the project survivable.

## Vibe code, but stay in the conversation

Sam vibe codes, mostly examples, like a detective game where the LLM drives the characters' conversations. His rule is about attention. He compares it to a conversation where you're either really in tune with the other person or quietly tuning out while they drone on.

> "vibe code but like vibe code in like high attuness"

If you go browse Reddit while the model works, it goes off the rails and you don't notice. You'll still be faster. You'll also be less attentive to the whole process.

The biggest technical rabbit hole he described was the workflows migration to v-next, which kept the syntax, added multi-engine support, and dropped the parts that had caused problems. Workflows are core to the product, so it meant five or six weeks before they could cut a release. They did it anyway.

## What keeps him going

His answer to my warm fuzzy question, the one I ask everyone, was the Discord.

> "Showing up and logging on to Discord and seeing all the excitement that the folks in the community have. Everyone's excited about technology again, and we have the tremendous luxury of working on something we care about with folks we enjoy working with."

Part of that luxury is that they recruited people they'd worked with at Gatsby, so the band is back together. And his advice to anyone trying Mastra isn't to ship something important. Build the book recommender, or the storybook generator Shane made for his three-year-old daughter.

> "tap into that inner child in yourself"
