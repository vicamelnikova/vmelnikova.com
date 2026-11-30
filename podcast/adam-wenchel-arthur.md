# What Adam Wenchel taught me about the gap between a demo and production

*Dev Propulsion Labs · June 2025*

I'm Victoria Melnikova, and this episode with Adam Wenchel, founder and CEO of Arthur, is the one I think about whenever somebody shows me an AI demo that works beautifully on stage. Adam has been building AI infrastructure since 2019, long enough to have watched several hype cycles come and go, and he has a very specific name for the thing that kills most of those demos.

- YouTube: https://youtu.be/FHzuasOfM5U
- Show notes: https://evilmartians.com/events/podcast-adam-wenchel-arthur-ai

When Arthur started, every model was custom built, custom deployed, on custom infrastructure, and the people doing it were PhDs in math. Now any application team willing to learn prompting and vector storage can get an API key and start. Six years in, Adam's assessment was not what I expected from someone that deep in the cycle.

> "I'm more excited today than I've been the entire six years."

## The last mile runs from 90% to 99%

The demos that cause all the buzz, the hackathon project or the thing someone shows the CEO, work about 90% of the time. Then the reaction is: make it real, get it ready for production.

> "you have to go from like working 90% of the time to working like 99% of the time"

That gap is what Adam calls the last mile problem, and it's where Arthur lives. His point about why it's hard now: the old metrics don't transfer. A binary classifier either says it's a picture of a cat or it doesn't. A regression model predicts an age. Those have decades of well understood data science behind them. Generated text doesn't. There are generic notions of quality, like readability and concision and whether the answer addresses the question, but most of what matters is specific to your domain. For a customer service bot, success means how fast the customer got to an outcome they were happy with. Nobody else can define that for you, so Arthur's work is giving people tools to write those custom evals themselves.

## Giving away the evals is the strategy

Arthur open sources its eval engine. Adam's reasoning is unsentimental: the more people who get AI applications into production, the better it is for Arthur, for the industry, and for the people on the receiving end of those applications.

He also listed the second-order benefits, which I think founders underrate. Developers take pride in having their code out in public, so it's good for team morale. It helps recruit, because good developers want to work on things they can send to their friends. And it removes the worst part of the funnel: nobody has to call a salesperson or schedule a demo to find out whether the thing works. They clone it and find out.

Adam was careful about how open source has changed. When he was a developer it was community driven, with contributors arriving from anywhere and nobody trying to profit. Now it's more common that a single company is the benefactor and writes 80 or 90% of the commits. He thinks the virtuous cycle survives that anyway.

## Two years inside a 50,000-person company bought him enterprise empathy

Adam's previous startup was acquired by Capital One in 2015. They were five people. Capital One was 50,000.

> "the skills that make you really like a great startup person are like very counterproductive in a large organization"

At a startup you lock yourself in a closet for two days and write the thing. At a large company, getting anything to move means talking to your peers and building consensus, and those conversations take weeks or months instead of minutes. He spent about a year not understanding that, accidentally burned some bridges, spent the second year mending them, and stayed a third.

What he took away was empathy. Before Capital One, when an enterprise customer said something that seemed irrational, it just seemed irrational. From the inside, the politics and compliance and risk considerations are visible, and the behavior stops being strange. He says that's 100% a competitive advantage in enterprise sales now: every organization has dotted lines and solid lines everywhere and roughly six teams who all claim to be the AI team, and walking in already understanding that is worth a great deal.

## In ten years you coach the bots

Arthur went all in on AI coding tools about six or seven months before we spoke, after a year of occasional use. Adam's prediction for the engineering org that comes out of this is the line that stuck with me.

> "you don't need a 50 person football team"

> "you need like four or five really good coaches"

The coaches still need to understand the full stack down to the hardware, because when something breaks somebody has to figure it out. And he's clear about the trap: the only way you build up that coaching ability is by not being overly reliant on the tools in the first place. That's why senior developers who did all of this by hand are suddenly so valuable.

He's not certain, though, and I appreciated that he said so. He remembers coming out of his computer science degree and being told by senior developers that he'd never be valuable because he didn't know what the compiler was doing or understand assembly. It turned out not to matter much for his generation. Maybe this is like that. He does think we're at peak computer scientist, with the placement rate for new graduates still decent but not what it historically was.

## What makes him feel great

Community, in two places. The team at Arthur, and the student incubator at the University of Maryland, established by the brothers who founded Truebill, now Rocket Money. The student groups are building with generative and agentic AI, and watching them is fun precisely because they have no twenty years of habits to unlearn.

If you want to try it: the eval engine is on GitHub and runs locally, and the hosted platform adds dashboards and what they call continuous eval, the same idea as continuous delivery but for whether your model is getting better or worse as you ship.
