# What Sarah Wooders taught me about agents that can't remember anything

*Dev Propulsion Labs · September 2025*

I'm Victoria Melnikova, and I invited Sarah Wooders onto Dev Propulsion Labs after watching her present at a Georgian event in Datadog's office. She's CTO and co-founder of Letta, and her talk was about stateful agents, a term her team started using around a blog post in February. We build agentic workflows for devtool clients at Evil Martians, so the gap she was describing was one I'd been bumping into without a name for it.

- YouTube: https://youtu.be/9ZdAIfLfY4w
- Show notes: https://evilmartians.com/events/podcast-sarah-wooders-letta

Letta grew out of MemGPT, a project Sarah and her co-founder Charles worked on as PhD students at Berkeley. It was an agent on top of GPT-4 that could call tools to read and write its own context and a vector database, instructed to manage its own memory. The paper described it as an operating system for LLMs. Tool calling had only just shipped, so using it to work around the context window was a new idea at the time.

## The models are brilliant and they wake up blank

Sarah's framing of the core limitation is the one that gave the episode its title.

> "It's kind of like if you've seen the movie Memento... if you have a person that just forgets every single day or forgets every five minutes... That's basically what LLMs are."

Her point isn't that the models are weak. They know more than any human and they're very good at coding. What they don't have is persistence or identity. Every conversation is a brand new instance, and you're the one consolidating a book for them to read each time they wake up.

## Deep research agents lose the plot

The use case that surprised me most was deep research, because memory sounds irrelevant there. It isn't.

A long-horizon task can run 15 or 20 minutes with the LLM called over and over. Sarah's team kept seeing agents start out researching something and, five minutes later, forget what they were doing. Same memory problem, different costume.

Letta's answer is scaffolding rather than a bigger window. The agent writes its plan of action into its own context and checks items off as it goes, and that alone keeps it from derailing.

Their other memory use case is less obvious. Bilt Rewards, the credit card built around paying rent, is one of Letta's biggest customers, and they use agents to learn from transactions and interactions over time. All of that is unstructured. The agent derives a user profile out of it that feeds recommendations and other parts of the platform.

## Most "agents" are workflows with an LLM bolted on

I asked whether enterprises are about to adopt agentic workflows widely. Sarah thinks it'll take longer than the noise suggests, and she was precise about why the noise exists.

> "A lot of people just added LLMs into [existing workflows] and then called them an agent... that's inherently still very different from something that's like an agent that has identity, that works autonomously, that learns."

Workflow engines have existed for years. Enterprises already have workflows, so dropping an LLM into one is low friction and gets you an "enterprise agentic workflow" with almost no change in the underlying technology. Her test for whether these are the same thing: try implementing Claude Code on top of a workflow engine. It might be technically possible. It makes no sense.

So she expects the workflow-plus-LLM adoption to keep going, while genuinely autonomous agents land first at companies out in front on technology and reach large enterprises with a lag.

## Sell into a problem, not into an AI budget

Related advice for founders chasing those enterprise budgets, and this is the part I'd underline for every startup we work with.

Having a champion inside the company helps, ideally someone who already used your tool personally. But Sarah flagged a trap in the AI budget itself. You might close a first-year contract against money that was allocated before anyone knew what to spend it on, and then have nothing to renew on, because renewal requires business value and business value requires a problem.

She sees it in how those customers behave. They arrive with long feature lists, and when she asks why they want a feature, the answer is that other frameworks have it. There's no business case underneath to tie any of it to. Letta focuses instead on people who are actually trying to build something with stateful agents.

## Open source the orchestration, sell the UI and the hosting

Letta was open source from the start because MemGPT was a research project. After the company formed they could have forked it closed, and chose not to.

> "We want to do that agentic orchestration in an open way... allowing developers to have as much control as possible over their context window, being able to see what tokens are going in and out."

Sarah assumes the big labs' APIs will eventually go stateful themselves, with server-side tool execution and memory management happening behind the curtain. Letta's bet is on the opposite: you can see how your data is stored and how the context window gets compiled. The commercial pieces are the UI and the hosting infrastructure, which she sees no benefit in opening, since you could always build your own UI.

Marketing follows the same logic. They publish how they architect agents and how they evaluate them, an agent stack post that was their biggest hit, their number one open source result on Terminal-Bench, and RecoveryBench, research on how well different models recover after they mess up. Growth has been inbound and PLG, not the hundreds-of-cold-emails funnel she was taught in YC, which she says has gotten much harder.

On MCP, she's grateful it exists and frustrated by where it is.

> "MCP is super early... there's a ton of differences in how people implement the protocol. Auth hasn't really been figured out. There's a big lack of standardization."

Before MCP, integrations were a distraction from the agent work her team wanted to do. Now the protocol exists but servers are flaky, per-user auth is unclear, and she can't tell customers to run production agents on it with a straight face.

Her warm fuzzy was about timing. She used to read about Bell Labs and the early internet and think how obvious those ideas look in retrospect, and wish she'd been around to pick them up.

> "I feel like with AI, this is our version of that. There's just so much opportunity. Everything is so undefined. There's a ton of white space... so much low hanging fruit."
