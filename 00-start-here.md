# Start here

A free, document-only course that teaches system design the way real systems grow: a problem shows up first, and only then does the tool that solves it arrive.

## Why this course is different

Most system design material reads like a glossary: a term, a definition, pros and cons. You finish knowing words, not when to use them. This course flips the order.

- **Problem first, concept second.** Every lesson opens with a situation where something is breaking or missing. You feel the need for REST, a cache or a queue before you meet it.
- **One story, start to finish.** You follow ChaiCart, a fictional tea-and-snacks delivery startup, from one server to millions of users. Each new tool joins a system you already understand.
- **Numbers, not just words.** Lessons use rough real-world figures (latency, throughput, storage) so you learn to estimate, which is what interviews test.
- **Trade-offs over definitions.** Every concept ends with when to pick it and when not to.
- **Practice after every concept.** Each lesson closes with questions to think through, like "writes to your database are slow: what would you change?", with short hints.
- **An open question bank at the end.** Real interview prompts and Indian-scale challenges (stock brokers at market open, train ticket rushes, payments) for you to work out on your own.

## Who it's for

- Software engineers with 0 to 5 years of experience preparing for system design rounds.
- Developers who build features but want to understand the architecture around them.
- Anyone curious how apps like Swiggy, WhatsApp or Zerodha stay up under huge traffic.

You need basic programming knowledge. You don't need any prior distributed systems experience.

## Course map

![Course map: five levels and the question bank](images/course-map.png)

Each level follows ChaiCart through one stage of growth, and each file in this repository is one level. The question bank at the end is where you practise without help.

## How every lesson works

Every lesson follows the same five steps, so you always know where you are.

1. **The situation.** ChaiCart hits a real problem, with numbers.
2. **Why the obvious fix fails.** The first idea most people try, and where it breaks.
3. **The idea.** The concept that solves it, explained from scratch.
4. **Trade-offs.** When to use it, when not to, and what it costs.
5. **Think about it.** Three or four questions to work through before moving on, with short hints.

Take your time with the questions. Write an answer down, even a rough one, before reading the hint. That's where most of the learning happens.

## Meet ChaiCart

ChaiCart is a made-up startup that delivers tea and snacks from local tea stalls in about 20 minutes. It's simple enough to picture and rich enough to need almost every idea in system design.

| Stage | Users | What ChaiCart is dealing with | Level |
| --- | --- | --- | --- |
| Day 1 | 1,000 | One server, one database, a mobile app that has to talk to it | 1 |
| Goes viral | 1 million | The server falls over at lunchtime, pages load slowly, the database chokes | 2 |
| Five cities | 10 million | 60 engineers, many services, payments that must never double-charge | 3 |
| New features | 10 million+ | Menu search, nearest-rider maps, an AI assistant that takes orders | 4 |
| You, interviewing | Any | Designing a new system from a blank page in 45 minutes | 5 |

All ChaiCart numbers are made up but realistic. Where a lesson mentions a real company, it says so.

## How to take this course

- **Go in order.** Each level builds on the one before it. Level 5 assumes you know Levels 1 to 4.
- **Pace yourself.** One lesson a day takes about four weeks. Each lesson takes 15 to 25 minutes, plus time for the questions.
- **Draw as you go.** Sketch each architecture on paper. Drawing it yourself is a core interview skill.
- **Finish with the question bank.** It has no answer key on purpose. Use the Level 5 framework, then compare your design with how real companies have written about theirs on their engineering blogs.

**Next:** [Level 1 · Foundations](01-foundations.md)

## License

Copyright © 2026 Tech Builder. All text, diagrams and questions in this course are licensed under [Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International (CC BY-NC-ND 4.0)](https://creativecommons.org/licenses/by-nc-nd/4.0/).

**You may** share this course in full, unchanged, for free, as long as you credit Tech Builder and link back to [Tech Builder AI Agents and System Designs](https://newsletter.techbuilder.dev).

**You may not:**

- Sell it, or use it in any paid product, course, coaching programme or paywalled platform.
- Change, adapt, translate, rewrite or build on it, including turning it into videos, slides or posts, without written permission.
- Copy parts of it into your own materials, or remove this notice or the author credit.

For permissions beyond this license, contact hello@techbuilder.dev.

Company names such as Zerodha, Swiggy or WhatsApp appear only as examples. This course is not affiliated with or endorsed by any of them.
