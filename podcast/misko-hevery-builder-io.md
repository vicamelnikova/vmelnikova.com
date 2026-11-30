# What Miško Hevery taught me about earning the right to scale

*Dev Propulsion Labs · December 2023*

I'm Victoria Melnikova, and I expected this episode to be about frameworks. Miško Hevery created AngularJS at Google, spent 16 years there, and is now CTO at Builder.io working on Qwik. The thing I wrote down afterward had nothing to do with rendering. It was a line about not designing for scale until you've earned the right to.

- YouTube: https://youtu.be/FsgRU1rcnRI
- Show notes: https://evilmartians.com/events/dev-propulsion-labs-episode-7-mishko-hevery-builderio-angular-qwik

Miško started Angular about a year before his oldest child was born, as a side project in his free time while working at Google. It was open source from day one, and Google took it over later rather than the other way around. He called that a happy accident.

## Angular was built for designers and taken over by developers

The original goal was narrower than anyone remembers. Miško wanted to know whether you could build UIs without knowing how to code, so that web designers who understood HTML could assemble a basic interface. It turned out that lowering the bar for designers lowers it for developers too, and developers are where it took off.

He credits timing and completeness. Backbone gave you reactivity but not rendering or application architecture, so you glued small technologies together. Angular did the whole job in one piece, and it arrived early. He was clear that its influence was never the plan.

The part he wanted people to hear was about the work after the prototype. Building something that proves the idea to yourself is maybe 20% of the problem. The rest is documentation, backwards compatibility, polish, and explaining it, which is also the part almost nobody finds fun.

## Hydration is why every framework boots at the same speed

Builder.io has a tool called Mitosis that generates output for Angular, React, Vue, Svelte and the rest. That gave the team an unusual experiment: the same site, built in every major framework. The performance came out roughly the same each time. The only version that was genuinely fast was the one with no JavaScript attached.

Miško's explanation is that every framework boots the same way. To start, it needs to know where the components are, where the bindings are, what the state is, and where the listeners are, and every framework gets that information by re-executing the application end to end. The server already knew all of it during SSR and threw it away. Qwik's bet is to persist it instead and resume on the client, so there's nothing to execute on startup.

His complaint about benchmarks follows from that. Most of them measure adding and removing rows after the JavaScript VM has warmed up, which tells you nothing about the first second of a page. The two numbers he cares about are how long before you can click a button and have the click register, and how long after that before the UI updates. Most frameworks are decent at the second and bad at the first.

> "I don't know if Qwik will succeed. I mean, I certainly hope so."

He was more confident about the direction than about his own framework.

> "I think this is the last generation of hydration based frameworks that we have."

## Earn the right to scale

The line I took away came when I asked how he balances technical ambition against business reality. He deflected, said he isn't good at it, and credited Builder's CEO Steve with pulling him back to earth. Then he gave me the framing.

> "Don't design a system from day one to be unbelievably scalable and do everything because you don't actually know if that system is the right system."

Build the simplest thing that works, smoke and mirrors included, and ship it. If nobody wants it, you've learned a pile of things cheaply. If it sticks, go back and fix the shortcuts, because now you know they're worth fixing. He says engineers naturally want to design everything perfectly on day one, and the thing we forget is that we have opinions rather than knowledge until a customer touches it.

I work with 40+ devtools startups a year, and the expensive mistake is almost always the architecture built for a load that never arrived.

## Open source is free as in speech, not free as in beer

Miško is blunt about the economics. He's entirely for free as in speech: take it, copy it, build on it. Free as in beer is a different claim, because the person maintaining it has a family and college tuition.

> "I think it's a good way to become poor."

That's his verdict on maintaining open source alone, without a sponsor like Google or Builder behind you. He also named the structural problem: a large company that wants to give back has no obvious recipient, because it depends on thousands of projects rather than one, and most of those have no entity that can accept a check. On top of that sits the culture problem, people arriving in your issue tracker demanding you fix their thing, without a reproduction case, having paid nothing.

His own answer is the Next.js model, which Builder is copying with Qwik: ship the open source tooling, make it work beautifully with the thing you sell, and don't require anyone to buy it.

## ChatGPT is system one, and we have nothing for system two

Miško's favorite book is *Thinking, Fast and Slow*, which he calls the operating manual for the brain. His read on LLMs is that system one, the fast associative part, is now solved extremely well. System two, the part that makes plans, sets goals and checks whether what system one produced makes any sense, we have no inkling of how to build.

His test case is a yogurt recipe. Ask for it, and you get it. Ask for half, and you usually get it. Ask for a seventh, and garbage comes out, because nobody on the internet has written a one-seventh yogurt recipe and dividing by seven is system two work.

His call to action was to go learn different things, travel, pick up languages, and compare for yourself, because we label things true or false when the truth has more nuance than that. His warm fuzzy was simpler: faster websites mean a less frustrating life for everyone.
