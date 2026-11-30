# What Peer Richelsen taught me about the email that found his co-founder

*Dev Propulsion Labs · November 2023*

I'm Victoria Melnikova, and I booked this episode because of how Peer Richelsen behaved before I ever thought about having him on the show. We were picking a scheduling tool for the Evil Martians website, I asked on Twitter whether to go with Calendly or Cal.com, and the co-founder of Cal.com showed up in my replies and offered a demo. He walked us through round robin so our sales calls could rotate across a shared calendar, and we shipped it.

- YouTube: https://youtu.be/4zAwPR95uA0
- Show notes: https://evilmartians.com/events/dev-propulsion-labs-episode-4-peer-richelsen-cal-com

The story of how Cal.com started is the part I tell most often, because Peer spent seven months trying to hand the project to someone else.

## He tried to give Cal.com away before he built it

Before Cal.com, Peer ran a remote hiring marketplace of his own. It used Calendly, and onboarding asked contractors and companies to paste their Calendly link into a field. For some people that worked. For most of them it didn't, and Peer had no way to see whether a booking had happened, whether someone had pasted the wrong link, or whether someone had forgotten to upgrade their plan. A marketplace has very little margin for that kind of silent failure.

So he googled "Calendly open source alternative" and found nothing. Only Reddit and Hacker News threads of other people asking for the same thing. He put up a landing page with a description, a rough roadmap, and a waitlist.

Then the hiring marketplace got acquired, Peer joined the acquirer as head of product, and he didn't write a line of code on the scheduling project for about seven months. The waitlist kept filling up. Every month a digest arrived telling him another 300 people had signed up for a product that did not exist. He asked on Twitter whether anyone wanted to take it over, offering 10% of the company to whoever did. Nothing. He asked his network. Nothing.

So he emailed the entire waitlist and said he probably wasn't going to continue, and that anyone who wanted the project could have it. Five or ten people replied. The first of them was Bailey, who is now his co-founder. Peer paid him as a contractor for a month or two to see how they worked together, and two or three months after that they launched on Product Hunt.

## Work with someone for 60 days before calling them a co-founder

Peer pushed back hard on the standard advice to found a company with a friend you've known for ten years. His worry is that you'll let things slide, and that you won't have the confronting conversations a company needs.

His alternative is to de-risk it: work together intensely for a few weeks or months, which tells you most of what you need. The first thing he and Bailey did was write a Google Doc of shared vision and values. Ten thousand employees or a hundred? Bootstrapped or venture-funded? A nice cash-flow business, or connecting a billion people? Every later decision gets checked against that document, and when someone steps out of line you can point at the reason.

He said he used to think mission and vision statements were corporate theater, and changed his mind because every decision Cal.com has made traces back to the billion-people line. Work backwards from it: that mission needs funding, that funding is venture capital, so go raise venture capital. Deciding you want to run a VC-backed business first and then looking for an idea is the version that gets people in trouble.

The uncomfortable corollary came up when I asked about his raise, which I put at something north of $30 million in two years. He was honest that they raised in one of the hottest markets in twenty years, had hundreds of people trying to invest, and that no advice he gives will reproduce that. What he will say is this: if you'd happily sell for five million, don't raise your first round at a ten million valuation, because you've just put your own incentives at war with your investors'.

## Open source that doesn't look like open source

Peer's view is that most open source products look like a cheaper knockoff of something, and the reason is structural. There's no director's cut. One person puts the button on the left, the next person puts it on the right, and nobody owns the story.

Cal.com's first or second hire was a designer, brought in as a freelancer and eventually made head of product, so that every product decision goes through design. Peer estimates 60 to 70% of what they launch crosses his desk for a final pass. When an outside contributor opens a pull request, he walks them through the design system himself and moves the button back. Community stays open, consistency stays enforced.

He has the throughput to do it because he's built the tooling for it: bookmarks in Arc that filter to tickets needing prioritization, approved pull requests that haven't merged, high-priority tickets with no design, plus the Refined GitHub extension and its open-everything-in-tabs button. Twenty or thirty issues an hour, twice a week.

The rest of the company runs async. No recurring large meetings, calls capped at four people, Threads instead of Slack so a teammate in Hawaii doesn't wake up to 200 messages they can't reply to in order. Cal.com ships in 37 languages, mostly because the community speaks them.

## Naval told him to make it free, so he made it free

One investor, Naval Ravikant, told Peer that the product was viral enough that it should be free. Peer pushed back, Naval repeated it, and they made it free. Revenue went up, enterprise traction followed, and he hasn't reconsidered. His number for why: asking someone to put in a credit card for even one dollar typically cuts adoption by around 70%.

The advice he gave to founders at the end was consistent with all of it. Don't buy paid marketing. Get 100 people who genuinely love the product, which isn't hard if the product is good, and if it isn't good then build a better one. And be open source, because he has never met a developer who was annoyed that something was.

His warm fuzzy was market size. He'd spent his career in niches, starting with a product for Magic: The Gathering players. Now yoga teachers, hairdressers, lawyers, doctors, and governments book through Cal.com, including people picking up a passport.
