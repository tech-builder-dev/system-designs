# Practice question bank

These are open questions with no answer key. Work them out yourself, using the framework in [Level 5](05-interview-playbook.md).

## How to work through these questions on your own

1. Pick one question and set a 45-minute timer.
2. Follow the six steps from lesson 5.1. Write your requirements and estimates down before drawing anything.
3. For each deep dive, name which lesson's concept you're using and what it costs.
4. Afterwards, look for how real companies built something similar. Many publish engineering blogs and conference talks. Compare their choices with yours, and work out why they differ.
5. Do it again a week later without looking at your notes.

The questions below were collected from public interview reports and prep guides. Companies change their questions often, so treat these as practice material, not a list of guaranteed questions.

## Questions reported at big tech companies

| Question | Reported at | Core ideas it tests | Source |
| --- | --- | --- | --- |
| Design a URL shortener | Google, Amazon, Meta and many others | ID generation, caching, read-heavy scale (lesson 5.2) | [Design Gurus](https://designgurus.substack.com/p/30-system-design-interview-questions) |
| Design a rate limiter | Amazon, Google, Uber, Stripe, Microsoft, Atlassian, Pinterest | Algorithms, distributed counters (lesson 3.6) | [Design Gurus](https://designgurus.substack.com/p/30-system-design-interview-questions) |
| Design file storage and sync, like Google Drive or Dropbox | Google, Meta, Amazon, Microsoft, Dropbox | Object storage, sync conflicts across devices | [Design Gurus](https://designgurus.substack.com/p/30-system-design-interview-questions), [DEV](https://dev.to/stack_overflowed/top-30-system-design-interview-questions-in-2026-35cc) |
| Design a social network feed, like X or Instagram | Most large tech companies | Fan-out on write vs read, caching, ranking | [igotanoffer](https://igotanoffer.com/blogs/tech/system-design-interviews), [Exponent via UKY](https://pigmancareers.uky.edu/blog/2024/08/04/how-to-nail-the-system-design-interview-top-system-design-interview-questions-and-answers/) |
| Design a forum or Q&A site, like Reddit or Quora | Top tech companies | Feeds, voting, ranking, moderation | [DEV](https://dev.to/stack_overflowed/top-30-system-design-interview-questions-in-2026-35cc) |
| Design a system for an LLM answering user queries | Google | LLM serving, streaming, rate limits (lesson 4.3) | [Exponent](https://www.tryexponent.com/blog/how-to-nail-the-system-design-interview) |
| Design the OpenAI Playground | OpenAI | Model gateway, quotas, streaming | [Exponent](https://www.tryexponent.com/blog/how-to-nail-the-system-design-interview) |
| Design a ChatGPT-style text generation service | Top tech companies (rated hard) | GPU capacity, queuing, conversation storage | [Educative](https://www.educative.io/courses/grokking-the-system-design-interview/top-20-system-design-interview-questions-in-2026) |
| Design a code deployment system | Top tech companies (rated hard) | Build pipelines, gradual rollout, rollback | [Educative](https://www.educative.io/courses/grokking-the-system-design-interview/top-20-system-design-interview-questions-in-2026) |
| Design collaborative editing, like Google Docs | Top tech companies (rated hard) | Real-time sync, conflict resolution | [Educative](https://www.educative.io/courses/grokking-the-system-design-interview/top-20-system-design-interview-questions-in-2026) |
| Design video conferencing, like Zoom | Top tech companies | UDP, media servers, bandwidth adaptation | [Educative](https://www.educative.io/blog/system-design-interview-questions?aff=xjW0) |

One trend in 2026 reports: questions about LLM infrastructure now reach general software engineer interviews, not only machine learning roles, and discussing cost trade-offs, such as when to cache versus recompute, is said to set strong candidates apart ([Exponent](https://www.tryexponent.com/blog/system-design-interview-guide?src=footer)).

## Questions from Indian tech companies

Indian product companies often ask about their own domain, and probe failure modes and correctness hard.

| Question | Reported at | Core ideas it tests | Source |
| --- | --- | --- | --- |
| Design an event-driven architecture for food delivery orders | Swiggy (CTO round) | Events, sagas, queues (Level 3) | [LeetCode](https://leetcode.com/discuss/interview-experience/5761804/Multiple-SDE-2-Interview-Experiences/) |
| Design a flight booking system | Flipkart | Inventory holds, contention (lesson 5.4) | [Design Gurus](https://www.designgurus.io/answers/detail/what-to-expect-in-the-flipkart-system-design-interview) |
| Design a rate limiter, with and without Redis | Flipkart | Distributed counters (lesson 3.6) | [Design Gurus](https://www.designgurus.io/answers/detail/what-to-expect-in-the-flipkart-system-design-interview) |
| Design a notification service | Flipkart | Queues, retries, multiple channels | [Design Gurus](https://www.designgurus.io/answers/detail/what-to-expect-in-the-flipkart-system-design-interview) |
| Design a Buy Now Pay Later system (machine coding) | Flipkart (Jan 2026) | Ledgers, credit limits, repayment schedules | [LeetCode](https://leetcode.com/discuss/post/8455829/flipkart-sde-2-interview-experience-jan-o8ngx/) |
| Design a photo service with shared albums | Flipkart | Object storage, permissions, sharing | [Glassdoor](https://www.glassdoor.com.au/Interview/Flipkart-Interview-E300494-RVW32648669.htm) |
| Design a project tracker like Jira | Flipkart | Data modelling, search, permissions | [Glassdoor](https://www.glassdoor.com/Interview/Flipkart-Interview-E300494-RVW31451401.htm) |
| Design restaurant search and ranking | Zomato | Search, ranking signals (lesson 4.1) | [JobRise](https://jobrise.io/blog/flipkart-meesho-zomato-interview-india) |
| Design delivery partner assignment | Zomato | Geo indexing, matching (lesson 4.2) | [JobRise](https://jobrise.io/blog/flipkart-meesho-zomato-interview-india) |
| Design a payment gateway, a reconciliation system or a fraud detection system | Razorpay | Idempotency, ledgers, streaming checks | [JobRise](https://jobrise.io/en/blog/flipkart-meesho-zomato-interview-india/) |
| "What happens if this service goes down mid-transaction?" | Razorpay (a typical follow-up) | Sagas, outbox, recovery (lesson 3.5) | [ClavePrep](https://claveprep.com/blog/product-based-companies-interview-prep-india-2026) |
| Design conversations built on Zerodha's own problems, such as partitioning and archiving huge order and trade tables | Zerodha | Partitioning, indexing, self-hosted infrastructure | [Design Gurus](https://www.designgurus.io/answers/detail/what-to-expect-in-the-zerodha-system-design-interview) |

One Zerodha-specific tip from that guide: the company self-hosts much of its stack, so be ready to justify every external managed service you add.

## Go-figure-it-out challenges: real systems at Indian scale

These are open research challenges. Each is inspired by a well-known Indian system, but every number is an **assumption for practice**, not a claim about the real company. Design it yourself first. Then search for the company's engineering blog posts and talks, and compare.

| # | Challenge | Assume | Figure out |
| --- | --- | --- | --- |
| 1 | A stockbroker's order system at market open, like Zerodha | 50,000 orders a second at 9:15 am, millions of app users watching | How are orders validated against margin in milliseconds? How are none lost or duplicated? How does each user see their order status update live? |
| 2 | A live market price feed to millions of phones | Thousands of instruments, many price changes a second each | Push or pull? How do you send only what each user watches? What happens on a slow 3G connection? |
| 3 | A UPI-style payment switch between banks | Very high payment volume, with banks that are sometimes slow | How do you handle a payment stuck in "pending"? How are retries made safe? How does daily reconciliation catch mismatches? |
| 4 | Daily Tatkal train-ticket booking, like IRCTC | A few million users hitting at exactly 10:00 am, every day | What changes from lesson 5.4 when the rush is predictable and daily? How do you stop bots and agents? |
| 5 | Live cricket streaming, like Hotstar during the IPL | Tens of millions watching at once, spiking when a wicket falls | How do CDNs and adaptive video quality cope? How do you scale ahead of a spike you know is coming? How are ads inserted live? |
| 6 | Fantasy team lock at the toss, like Dream11 | Millions of users editing teams in the last 5 minutes | How do you lock every team at exactly the deadline? How do you update leaderboards after every ball? |
| 7 | Flash deals in a festive sale, like Flipkart's Big Billion Days | 100 times normal traffic for a few hours | How do you stop overselling stock while keeping checkout fast? What do you switch off under pressure? |
| 8 | 10-minute grocery delivery, like Zepto or Blinkit | Hundreds of small "dark stores", each with its own stock | How do you keep app stock counts accurate? How do you promise a delivery time you can keep? |
| 9 | Surge pricing for ride-hailing, like Ola or Uber | Demand and supply changing by the minute in each area | How do you divide the city into zones and compute prices in near real time? How do you keep prices stable enough to trust? |
| 10 | Webhook delivery to merchants, like Razorpay | Millions of merchants, some with slow or broken servers | How do you retry without overwhelming anyone? How do merchants verify a webhook is genuine? How do you keep one merchant's outage from slowing others? |
| 11 | An OTP service for a large app | About 100 million SMS a day across several SMS providers | How do you route around a failing provider? How do you rate-limit abuse without blocking real users? |
| 12 | Order tracking with accurate arrival times, like Swiggy | Millions of active orders at dinner time | Which data predicts arrival time? How often do you update it, and how do you push changes to the app? |

For each challenge, also answer the questions an interviewer would ask next: what happens when each component fails, where you need strong consistency, and what the system costs to run.

## Sources

Question lists checked on 29 November 2026:

- [Every System Design Question You'll Get at FAANG, Ranked by Difficulty](https://designgurus.substack.com/p/30-system-design-interview-questions), Design Gurus
- [Top 30 System Design Interview Questions in 2026](https://dev.to/stack_overflowed/top-30-system-design-interview-questions-in-2026-35cc), DEV Community
- [Top 20 System Design Interview Questions in 2026](https://www.educative.io/courses/grokking-the-system-design-interview/top-20-system-design-interview-questions-in-2026), Educative
- [Top 30 System Design Interview Questions](https://www.educative.io/blog/system-design-interview-questions?aff=xjW0), Educative
- [System Design Interview Prep (2026 Guide)](https://www.tryexponent.com/blog/how-to-nail-the-system-design-interview), Exponent
- [System Design Interview Prep & Questions (2026 Guide)](https://www.tryexponent.com/blog/system-design-interview-guide?src=footer), Exponent
- [How to Nail the System Design Interview](https://pigmancareers.uky.edu/blog/2024/08/04/how-to-nail-the-system-design-interview-top-system-design-interview-questions-and-answers/), originally published by Exponent
- [System design interviews](https://igotanoffer.com/blogs/tech/system-design-interviews), igotanoffer
- [What to Expect in the Flipkart System Design Interview](https://www.designgurus.io/answers/detail/what-to-expect-in-the-flipkart-system-design-interview), Design Gurus
- [What to Expect in the Zerodha System Design Interview](https://www.designgurus.io/answers/detail/what-to-expect-in-the-zerodha-system-design-interview), Design Gurus
- [Multiple SDE 2 Interview Experiences](https://leetcode.com/discuss/interview-experience/5761804/Multiple-SDE-2-Interview-Experiences/), LeetCode
- [Flipkart SDE-2 Interview Experience (Jan 2026)](https://leetcode.com/discuss/post/8455829/flipkart-sde-2-interview-experience-jan-o8ngx/), LeetCode
- [Flipkart interview review: shared photo albums](https://www.glassdoor.com.au/Interview/Flipkart-Interview-E300494-RVW32648669.htm), Glassdoor
- [Flipkart interview review: Jira-like system](https://www.glassdoor.com/Interview/Flipkart-Interview-E300494-RVW31451401.htm), Glassdoor
- [Indian Unicorn Interviews: Flipkart, Meesho, Zomato, Razorpay](https://jobrise.io/blog/flipkart-meesho-zomato-interview-india), JobRise
- [Product-Based Companies Interview Prep India 2026](https://claveprep.com/blog/product-based-companies-interview-prep-india-2026), ClavePrep

All lessons, explanations, scenarios and diagrams in this course are original.

---

**Previous:** [Level 5 · Interview playbook](05-interview-playbook.md) · © 2026 Tech Builder · [CC BY-NC-ND 4.0](LICENSE)
