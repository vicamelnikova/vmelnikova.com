# What Stefan Avram taught me about skipping the launch theater

*Dev Propulsion Labs · November 2023*

I'm Victoria Melnikova, and I opened season two of Dev Propulsion Labs with Stefan Avram, co-founder and Head of Growth at WunderGraph. I came in expecting growth tactics. Stefan spent most of the hour talking me out of the one tactic every early-stage team asks about first.

- YouTube: https://youtu.be/PJEbDDbcZhU
- Show notes: https://evilmartians.com/events/dev-propulsion-labs-episode-1-stefan-avram-wundergraph

WunderGraph sells an API platform to some of the largest enterprises in the world, and its Cosmo product is a drop-in replacement for Apollo GraphOS. Stefan's answers kept landing in the same place: we tried that, and here is what it actually returned.

## His boss fired him into starting a company

Stefan graduated in 2019 into a job at a cybersecurity startup whose founders had launched and sold five companies before that one. At the holiday party he asked one of them how you get into starting companies. They talked all night, and at the end of it the founder told him:

> "Stefan, in two weeks, I'm going to fire you."

Stefan assumed the man was drunk. Two weeks later his manager said the decision came from upstairs. He walked into the founder's office and got told to go start something.

He moved to Miami in the middle of COVID, worked as an engineer, and read every Paul Graham essay. Then Y Combinator launched its co-founder matching program. Jens Neuse was his first match, with a product called WunderGraph that he was thinking about open sourcing.

> "And it all came from just a random match on, like, Tinder but for finding a co-founder."

## Product Hunt cost a sleepless 24 hours and bought one blog post's traffic

WunderGraph came fourth or fifth of the day. Stefan woke at 3 AM Eastern to launch at 12:01 Pacific and stayed up the entire 24 hours running the campaign: email sends, tweets, European voters in the morning, Americans when they woke up, Pacific voters late so the count kept climbing. Everyone he recruited had to register a Product Hunt account in advance, or they'd be flagged as spam. A competitor one rank below was jumping 100 votes in two minutes.

> "In the end, Product Hunt is a lot of work and it only brought like 2,000 people to our website that day, when one blog post a day can bring literally the same amount."

It did produce VC calls and two customers. He still wouldn't spend that effort again. His broader point is that founders copy what big companies do now instead of what those companies did as startups, then spread themselves across every channel. Try everything once, find the 20% of effort producing 80% of the result, and go all in on it. For WunderGraph that turned out to be blog posts and YouTube, plus a Discord with over a thousand people in it.

## Price it so a CTO can say yes in one sentence

Stefan brought up WinRAR, which gave away immense value behind a pop-up you could click away, and never figured out how to charge for it. His own first attempt at pricing was too high and nobody signed up. The next was too low.

WunderGraph now monetizes three ways: support contracts, a cloud offering, and Cosmo at $10 per million requests. He's blunt about where support sits.

> "But I always tell people, if you have like 10 support contracts, you're not a tech founder, you're a consultant, because you're dealing with bug fixes and just helping them use a product."

The usage-based number does the selling. A competitor's confusing enterprise pricing sends people to WunderGraph already doing the arithmetic in their heads:

> "These guys are asking for $100k a month, which is crazy, but we can self-host and pay for support for $6k with these other guys."

He also had a warning about raising prices on people who already trust you. He described a competing product that moved a customer from $60k a year to $600k, and he put the blame on investor pressure to squeeze existing customers rather than build new value. Nikita Shamgunov at Neon gave him the counter-advice he now repeats: start free, find out what people will pay for, then price on that evidence.

## Not all user feedback is good feedback

Stefan's first rule is that feedback from one paying enterprise, about a feature only that enterprise wants, will turn you into a web shop. The test is whether you can market the thing to everyone else afterward.

His second is to run the interviews properly, using *The Mom Test*, and ask how people do the work today instead of pitching at them. WunderGraph keeps a Slack channel open with every customer, and when a request lands they ask why it would make that person's life easier, then take the same question to other customers. If enough of them want it, it ships.

> "You don't know where you're going with your startup; it's very dark. And the only way you can navigate is if you turn on the lights. And the only way you can turn on the lights is if you listen to your users."

## Partner instead of expanding

The thing I keep coming back to is how little WunderGraph tries to own. They do GraphQL Federation and point everything else at partners: Escape Tech for security, The Guild for consulting, plus Hasura, ChilliCream, and AWS around the Open Federation and Graph Fusion specifications. Stefan credits Neon for the pattern, where the team does the database as a URL and talks to partners for everything around it.

That morning I'd had breakfast with Irina, Evil Martians' CEO, and we'd been talking about starting a GraphQL working group inside our devtool founder community for exactly this reason. One tool that does everything adequately loses to six tools that each do one thing properly.

Stefan's warm fuzzy was that he grabs his phone first thing every morning to check Slack and see what the team shipped, and that his fiancée is the one who drags him away from the computer so he doesn't burn out.
