# What Monica Sarbu taught me about building the database her own nonprofit needed

*Dev Propulsion Labs · November 2023*

I'm Victoria Melnikova, and this was my first conversation with Monica Sarbu, a little over two years before she came back on the show to talk about rebuilding Xata from scratch. In 2023 she was a founder with an Elastic acquisition and an IPO behind her, and the thing I didn't expect was that Xata started as a procurement problem at her mentorship nonprofit.

- YouTube: https://youtu.be/hGlh97nEMgc
- Show notes: https://evilmartians.com/events/dev-propulsion-labs-episode-3-monica-sarbu-xata

Monica was in Berlin, with a nine-year-old daughter and roughly a decade of monitoring work behind her. We spent the first half of the episode in the years before Xata existed, because that's where most of her decisions were made.

## Beats won a crowded market by watching network traffic

Before Beats, Monica spent five or six years building monitoring tools for telecom. When she started a new company, she wanted to reuse that knowledge for monitoring in general, and she walked straight into one of the most crowded categories in infrastructure. Her own framing of the problem was the founder's version: why start another one when the existing ones are successful?

The answer was a different vantage point. Every other monitoring company was collecting logs and metrics. Packetbeat started from network traffic, and only later added logs and metrics on top. Observability wasn't a common term yet when she began.

It wasn't an open source project at first. She made it open source because she wasn't a strong frontend engineer, and building a UI people could actually visualize data in was hard. So she used Kibana and shipped extensions on top of it. By the end there were seven or eight Beats, each one an agent you installed on a server to collect a different kind of operational data, and the customers ranged from tiny companies to organizations sending her volumes of data she hadn't believed were possible.

## Selling to Elastic was her Series A

Berlin in 2015 had almost no investors who believed in open source, and fewer who understood devtools. Monica and her team funded the company out of their own pockets. When acquisition interest started arriving, she treated it as the alternative to the round she couldn't raise.

Joining Elastic meant she could influence the Elasticsearch and Kibana roadmaps, which were the pieces she needed for an end-to-end monitoring product anyway. She stayed five or six years, kept operating as an independent team inside the company, and was there for the IPO and the celebration at the exchange. She also flagged something about 2015 that most people skip past: Elastic was fully distributed from day one, which let a very small team hire the best engineers anywhere. She hasn't worked from an office since.

## A mentorship nonprofit is what made her start a database company

Monica started speaking about diversity at women-in-tech conferences and quickly realized the audience already knew everything she had to say. So she moved her talks to mainstream technical conferences, where managers came up afterward and told her they hadn't realized any of it.

During the pandemic she wanted to do more, having heard too many bad stories from other women in tech, and founded tupu.io as a mentorship nonprofit. Her reasoning for mentorship over books is practical: books answer general problems, and the problem you actually have at work is specific. Sometimes one short conversation with someone outside your company changes everything. She was blunt that building a nonprofit is much harder than building a for-profit company, and that she'd have liked more support to do it better.

Running tupu is what produced Xata. The team needed a relational database to store mentors, mentees, and the relationships between them, with full-text search so a marketing mentee could find marketing mentors. They wanted a spreadsheet-style UI like Airtable for doing the matching manually, they wanted it fully managed because a nonprofit has no resources to spend on a data platform, and they needed it to work with serverless applications. Nothing on the market did all of that.

## Developers were using Airtable as a serverless database

The reason that gap existed is that serverless applications can't hold a connection open to a traditional database, and at the time there were very few serverless databases to pick from. So developers reached for Airtable, a tool never designed to be a database, because the usability was there.

Xata's answer was to put Airtable's usability on top of a traditional database, and the two features Monica singled out as genuinely new were database branching and file attachments. The branching workflow worked like a Vercel deploy preview for your schema: branch the database, change the schema, optionally copy the data across, and merge into production when it looks right, wired into GitHub and Vercel. File attachments made images and PDFs a native data type rather than something you bolted onto object storage yourself.

## Build the product instead of buying the attention

Monica's view of devtools marketing splits companies into two kinds: the ones that build a technical product and spend heavily on marketing it, and the ones that build a very good product. Xata was the second kind, by choice. Her argument is that a product you have to push people into isn't a long-term success.

What she did invest in was getting her own engineers in front of users. Everyone on the team was encouraged to speak at conferences, because developers who talk directly to the people using their features find out what to improve far faster than developers who read a ticket.

The fundraising story underneath this one deserves its own line. Xata was her first time raising, as a solo female founder in a Berlin ecosystem where every investor she knew had b2c experience. One of Elastic's founders told her not to worry about it, and he was right. Her takeaway turned into an action: she became an angel investor specifically because she'd found it hard to get diversity onto her own cap table, and she wants to help other founders get it onto theirs.
