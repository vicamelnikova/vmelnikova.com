# What Shanea Leven taught me about the cost of code nobody understands

*Dev Propulsion Labs · December 2023*

I'm Victoria Melnikova, and I went into this episode expecting a product conversation and got a post-mortem instead. Shanea Leven, CEO and co-founder of CodeSee, opened with the day at Docker that cost her team six months of work, and the reason it happened was not a hard bug. It was that nobody left in the building understood that part of the codebase.

- YouTube: https://youtu.be/huBNVL-gkdI
- Show notes: https://evilmartians.com/events/dev-propulsion-labs-episode-6-shanea-leven-codesee

CodeSee was eleven people when we recorded, building tooling that helps developers understand large codebases. Shanea's background runs through Docker and Google, and she talks about code comprehension the way people talk about a problem they have personally lost money to.

## A bug two days before launch cost six months and ten engineers

The feature Shanea's team was shipping at Docker had been on customer wishlists for four or five years. Ten engineers worked on it for six months. Two days before launch, a critical bug surfaced in an area of the code that everything else ran through, and Docker had been through employment changes. The people who knew that area were gone. There was no documentation.

> "We were too terrified to go and start mucking with things because we could cause like catastrophic downstream effects."

The feature never shipped. Shanea said this wasn't the first or second or third time something like it had happened to her, only the most visceral. Afterward she went looking for how other companies handle it.

> "I started looking around for solutions of like how do other people do this. The answer is they don't, they just struggle through it."

I hear a version of this from almost every engineering leader I talk to. Nobody questions why large codebases are hard to understand, because everyone has accepted that all code is like that. Shanea's whole company comes from refusing to accept it.

## The AI feature was on the roadmap before AI was the story

When I asked about the Microsoft and OpenAI partnership, I expected the 2023 answer about adding AI to a product. Shanea pushed back on the framing. Adding AI to CodeSee's existing code analysis had been on the roadmap from the start, and the partnership made it faster and easier rather than possible. They didn't build a side project, they integrated the thing they were already going to build.

What makes it different from code-completion tools, in her telling, is the combination of visuals and questions. A developer who doesn't yet have the vocabulary to ask a good question can start from the diagram, and the answers then send them back to the diagram. I said it sounded like magic. She corrected me.

> "It is not magic, it's just good engineering."

## Humans will have to understand code that AI wrote

The line I keep coming back to was Shanea's read on where this goes. Codebases are not getting smaller, and AI is about to write a great deal more of them.

> "We haven't fixed the problems yet of humans being able to understand code that other humans have written, but we're going to have to have humans understand code that AI is written."

This was December 2023, before the agentic coding wave. Two years on, every team I work with is living inside exactly that problem: review has become the bottleneck, and the person reviewing often has no author to ask.

## Partnering beats trying to win every category

Shanea was open about changing her mind. Three years earlier her answer to "what sets you apart" would have been that CodeSee would build the best tools and do everything best. By the time we spoke, she thought the opposite. SaaS pushes every company to do one thing well, which leaves developers assembling a pipeline of single-purpose tools and living with the seams.

So CodeSee went the other way, partnering with Microsoft and OpenAI and shipping into VS Code with plans for the other editors developers actually use. Her bet was that platform companies win, and that CodeSee's job was to do its one thing, visibility into the code, in as many places as possible.

## Build the relationships before you need them

I asked Shanea what she'd tell women, and particularly Black women, trying to break into developer tools, where she is one of very few. Her answer was unglamorous and practical: build relationships with decision makers. Meet principals early in their careers, take them for coffee, follow up after conferences, use LinkedIn if that's what you have. The network you are part of as an early-stage founder is what gets the company off the ground.

She also named the hardest part of the job, and it wasn't fundraising or hiring. As CEO you have to make high-stakes decisions before you have any data to optimize against, while simultaneously learning every function of the business. Her advice there was to take it one step at a time, which sounds like a platitude until you've watched a founder try to do it.

Her warm fuzzy was small and specific: showing the tool to developers six, seven, eight times a day, and watching someone's eyes light up when they realize they can use it for something she hadn't thought of.
