# What we learned about marketing a developer tool to people who hate marketing

*Dev Propulsion Labs · April 2023*

I'm Victoria Melnikova, and I opened this episode by calling technical marketing a swear word in our industry. Within a minute, three of the four panelists had agreed with me and the fourth had said he'd been forced into it. Then they spent an hour and twenty minutes explaining how they do it anyway.

- YouTube: https://youtu.be/oHm5QTK4oMc
- Show notes: https://evilmartians.com/events/dev-propulsion-labs-tech-marketing-done-right

The panel was Salma Alam-Naylor, senior staff developer experience engineer at Netlify and a weekly Twitch streamer; Paul Copplestone, CEO and co-founder of Supabase, recording during one of their launch weeks; Brad Gessler, who bootstrapped a company to $10M ARR and was then writing about Rails for Fly.io; and Vladimir Dementyev, AnyCable's author and a principal backend engineer at Evil Martians.

## The first rule is not to call it technical marketing

Brad went first and set the frame for the whole episode.

> "The first rule of technical marketing is to not call it technical marketing and not think of it that way."

His version is a conversation with a customer who happens to be very technical, will ask hard questions, and will smell a bluff from a mile away. You find out what problems they actually have, solve those problems, and then tell them you did. The last step is the one engineers skip.

Paul's practice at Supabase is close to the same thing with a schedule attached. Engineers spend three months building, then put down the programming hat and pick up the writing hat for a couple of weeks to write down what they built and why. He added a distinction I use with clients now: customers will tell you the feature they want, not the problem they have. Your job is to dig out the problem, solve it properly, and come back with both the fix and the reason it's the right fix.

Vladimir came at it from open source. Nobody finds your project by scrolling GitHub. People read newsletters, follow other people, and see things in their feeds, so without any presence in the community your project does not exist to anyone outside your team. His reframe is that marketing is the communication channel between you and your users, and without users you can't improve the thing, because you only have your own limited problem space to work from.

## Developers are hard to sell to and great at selling to each other

Salma's contribution was the sentence I've quoted most often since.

> "Developers are actually really hard to sell to."

> "Developers are great at selling to each other."

If a tool solves your problem or is just shiny and exciting, you get on social media and tell people. So the job is reaching the early adopters who love new tools, giving them something worth talking about, and letting them do the spreading. Her analogy was air fryers, which people have been selling to each other for years without any help from a marketing department.

She also made the point that goes missing in devtools: most developers are not online all the time, and the early adopter crowd is not the whole market. Meetups, conferences, and in some cases the company rather than the individual are how you reach everyone else.

## Write for the reader who doesn't know what you know

I asked what makes a good technical article. Salma's answer started from her previous job teaching music to 11-to-18-year-olds, where a single classroom holds specialist instrumentalists and kids who've never touched an instrument. You write for the full range: start at the basics, build up, use analogies for the abstract parts, and put extra reading at the end for the people who want it. Experts don't resent a clear explanation.

Her practical list was specific. Strip out everything unrelated to the problem you're solving. Remove your own preferences, because a tutorial on Postgres and Express has no business making the reader install Tailwind. Never post images of code, since nobody can copy them. Link a ready-made project, and if you can, a one-click deploy.

Vladimir argued for a different goal. He doesn't want the reader to copy and paste; he wants them to close the tab and go build something. So he deliberately leaves out some implementation detail and links the specs and RFCs for people who want the hardcore version, on the theory that technical learning only sticks through practice. He also admitted his short answer when people ask how to write a good post: a catchy title and a good illustration.

## Retire "blazing fast"

When I asked about pet peeves, Salma didn't hesitate.

> "Two words, blazing fast. I don't know how many times people have said their app is blazing fast. It doesn't even mean anything anymore."

Her broader complaint was landing pages that all say the same thing, which usually means someone who doesn't build software has decided what builders want to hear. What developers want is what your product does, what problem it solves, and how quickly they can get it running.

Paul's pet peeve was pricing. "Call for pricing" on a website is a hard stop for a developer, and it damages adoption. Developers need to know what this costs now and what it will cost as usage grows, because at some point they have to take that story to their manager. They also need to know they won't be locked in and squeezed later. His position was that charging money is fine and that being transparent about how is the part that matters.

## Hostility beats indifference

Brad's advice for shipping fast was aimed at the fear of being torn apart on Hacker News. He reads that reaction as a kind of affection: love and hate sit close together, and the opposite of both is indifference.

> "You don't want to ship something where people are indifferent about it."

If people are upset your thing is broken, they wanted it to work. Ask what would make it better, build that, ship it, and some of those angry commenters become your loudest fans.

## The feedback arrives three years late

The closing question on this show is what I call the warm fuzzy, and Vladimir's answer was about patience. When you release a project, write posts, and give talks, the response in the first months is often nothing at all. Then years later someone walks up to say they saw his RailsConf 2018 talk on authorization, adopted it immediately, and now have a whole project built on it.

The business version happened too. A YC alumnus got in touch about AnyCable because their site was growing and they had scaling problems, having found a post from three years earlier. That turned into a client. His takeaway was that if the thing you built genuinely solves a problem, write about it somewhere and give it time.

Salma's was smaller and about one person. She made a TikTok last year from an old Twitch clip, said something about how writing your first line of code makes you a developer, then deleted the account and forgot about it. Six months later someone turned up in her stream to say they'd seen it.

Brad's was about Chris Oliver and GoRails, and the number of people who got productive in Rails because of videos and a Discord server, which is what the whole episode was really about: the marketing that works doesn't look like marketing.
