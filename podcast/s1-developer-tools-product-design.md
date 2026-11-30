# What we learned about designing tools people live inside all day

*Dev Propulsion Labs · May 2023*

I'm Victoria Melnikova, and this was the third round table of our first season, with five people who design developer tools for a living: Joel Hawksley, staff engineer at GitHub and the closest thing the company has to a UI architect; Shannon Soper, product designer at Postman and a Gatsby alum; Anton Lovchikov, product designer at Evil Martians; Aayush Iyer, who leads user experience and UI platform at Algolia; and Jessica Ko, co-founder and CEO of Playbook. What I remember most is how fast the conversation stopped being about aesthetics and turned into a conversation about revenue.

- YouTube: https://youtu.be/PIhJtTboXZ0
- Show notes: https://evilmartians.com/events/dev-propulsion-labs-developer-tools-and-product-design

## Cluttered to one audience is complete to another

Shannon opened with the first thing she ever designed at Gatsby, the plugin library. She shared her sketches in a broad product design Slack community and also with Gatsby's open source community. The designers, almost none of whom worked on developer tools, said it was too cluttered. The developers said it was awesome.

Her conclusion is that developer tools aren't that different from other professional tools, but professionals need data to make decisions. Someone comparing source plugins wants installation instructions, the author, the download count, when it was last updated. Someone ordering an Uber is making a split-second call between cheaper and bigger. One of those interfaces is allowed to have white space.

Joel's version of this at GitHub has a name: cooking for chefs. They're developers building software for developers, and that philosophy went so deep that GitHub had no product managers, and no managers at all, for its first six or seven years. He was equally clear about the cost, which is showing up now that the company has matured. GitHub was representative of a lot of its customers but never all of them, and it's now too big to see the world the way a small company does and too small to see it the way its largest customers do.

Anton pushed the definition wider. He splits products into ones made for consuming and ones made for creating, and devtools sit with graphics editors and audio editors and IDEs in the second group. What they share is the absence of a golden path. An e-commerce team optimizes the funnel toward checkout. A professional tool has no equivalent key action, because someone may open it to write code they never run, copy it, and paste it somewhere else.

Aayush named the failure mode that follows from cooking for chefs. When you understand as a developer what you need from the tool, that understanding can override every signal from developers who don't work like you. His instruction was to compartmentalize what you hear from customers so you're building for each kind of developer rather than for the average one.

## Beginners are a flow, not a persona

Shannon's framing of levels was the most practical thing in the session.

> "they shouldn't stay beginners forever"

So the beginner UI is an initial flow that drops people into the place where they'll be intermediate, and good onboarding is a short-lived feature that makes people intermediate faster. Intermediate is where most of the time goes, which means surfacing the most common actions and keeping tooltips and field labels around, because intermediate users still need reminders. Advanced users need to manipulate data in ways you didn't anticipate, so give them CSV exports of logs and expose APIs.

Anton agreed on the substance and warned against the obvious shortcut. Don't put a wizard at the start asking people to rate their own level. Some underestimate, some overestimate, and you've handed the interface over to a guess. Configure the interface instead, so the 90% who want defaults get them and the rest can pull in what they need.

Jessica made the business case for leaps. Most designers juggle ten or fifteen tools, the bar rises every month, and switching costs mean a new tool has to be surprisingly good rather than slightly better. At Playbook she treats feedback as roughly 50/50: half from users, half from intuition, because users can only describe one step ahead of where they are.

## GitHub's feedback machine has five gates

Joel walked through the process, which is worth copying in pieces even if you'll never need all of it. Internally they're their own customers, so feedback arrives as pull requests multiple times a day. Beyond that there's a maintainers group of a few hundred representative customers under NDA, who get a new issue in a private repo saying here's what we're building and here's what we want feedback on, and who know not to post screenshots. Then a private beta, run on a feature flagging tool called Flipper. Then a public beta through feature preview, the blue dot at the top of GitHub that asks if you want to opt in, which Joel built with his team and which gets good uptake. Then general availability, when the flags come out.

Shannon's methods at a much smaller scale were just as concrete. At Gatsby she replied to everyone who mentioned the project on Twitter and asked what was working. Some assumed she was a competitor, so she asked the founders to like her replies to prove she was legitimate. About 95% of the people she messaged talked to her. At Postman she ran it the other way: segment the users who upgraded after the two-week trial, survey them, and end the survey by asking whether they'd answer follow-up questions. The people who say yes almost always show up. On compensation, her view is that you either let people volunteer or you pay them about one and a half times their hourly rate. A small gift card lands worse than nothing. Swag works better than anyone expects.

## Accessibility is a revenue line

This is where the conversation stopped being about design. Joel had just given a RailsConf talk on GitHub's accessibility work, and the turning point he described wasn't a process change.

> "The trajectory of GitHub's accessibility you could literally plot it on a graph from the day that we hired him"

They hired an engineer who is blind. Beyond that, hitting certain accessibility targets on a timeline was part of the terms of GitHub's acquisition by Microsoft, and the business pressure is now direct: GitHub loses deals because the product doesn't reach the standards some customers require, and those customers have their own legal exposure if they hand inaccessible software to their employees. Accessibility is one of the top three priorities for the entire company.

Jessica was honest about the other end of the scale. In survival mode it isn't the top priority, and what moves her team is having a colorblind engineer who is vocal about it, which makes the problem personal rather than abstract. Anton added the designer's version of the tension: contrast and minimum size rules limit how much you can pack into an interface, and a professional tool needs its information layers. Getting both is the hard part.
