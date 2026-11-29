# Level 3 · Distributed systems: ChaiCart splits into teams

ChaiCart now has 10 million users, 60 engineers and five cities. One codebase and one database slow everyone down. This level is about many machines and many teams working as one system.

## 3.1 Availability, reliability and SLAs

**The situation.** A large IT company wants ChaiCart to run its office canteens, and its contract asks for **99.99% availability**. The founder says, "Sure, we're basically always up." Last month ChaiCart was down for 3 hours across two incidents. Is 99.99% even possible, and what would it take?

**Why the obvious answer fails.** "Always up" isn't measurable. And every server, database, network link and third-party API you depend on adds its own chance of failure.

**The idea: measure availability, and design for it.** Availability is the share of time the system works. Each extra "nine" cuts the allowed downtime by a factor of 10:

| Availability | Downtime per year | Downtime per month |
| --- | --- | --- |
| 99% | about 3.65 days | about 7.3 hours |
| 99.9% | about 8.8 hours | about 44 minutes |
| 99.99% | about 53 minutes | about 4.4 minutes |
| 99.999% | about 5.3 minutes | about 26 seconds |

Last month's 3 hours puts ChaiCart below 99.6%. At 99.99%, you get about 4 minutes a month, which isn't even enough time for a human to wake up and log in. That level of availability needs automatic failover.

**How dependencies combine**

- **In sequence** (A needs B, and B needs C), you multiply: an app at 99.9% calling a database at 99.9% gives 99.9% × 99.9% ≈ **99.8%**. Every extra dependency lowers the total.
- **In parallel** (either copy can serve), you multiply the chances of failure: two independent copies at 99% each are both down only 1% × 1% of the time, giving **99.99%**.

So redundancy raises availability, and long chains of dependencies lower it. The copies must fail independently. Two servers on the same power supply, or in the same data centre, often fail together.

**The vocabulary teams use**

- **SLI (service level indicator):** what you measure, such as the percentage of order requests that succeed within 1 second.
- **SLO (service level objective):** your internal target, such as 99.95% of orders succeeding in a month.
- **SLA (service level agreement):** the promise in a contract, with penalties. It's usually looser than the SLO, so you have a safety margin.
- **Error budget:** what the SLO leaves you. A 99.9% SLO allows 0.1% failure, about 43 minutes a month. If you've used it up, you slow down risky releases. If there's plenty left, you ship faster.

**Related terms, often confused**

- **Reliability:** the system does the right thing, not just responds. Returning the wrong order quickly counts as available but not reliable.
- **Fault tolerance:** the system keeps working through a failure with no visible interruption, which is stricter than high availability.
- **MTBF and MTTR:** the mean time between failures and the mean time to recover. You can raise availability by failing less often, or by recovering faster, and recovering faster is usually cheaper.

Cloud providers split each region into separate data centres called **availability zones**. Running across two or three zones protects against a single data centre failing. Running across regions protects against a whole region going down, at a much higher cost and complexity.

**Think about it**

1. A ChaiCart order depends on the API (99.95%), the order database (99.95%), the payment gateway (99.9%) and the SMS provider (99.5%). What's the best possible availability of "place an order"? Which dependency would you remove from the critical path first?
2. How could you add a second payment gateway, and how does that change the maths?
3. Your SLO is 99.9%, and you've already had 40 minutes of downtime this month. A risky database migration is planned for tomorrow. What do you do?
4. Is 99.999% worth it for ChaiCart's menu browsing? For its payments? Explain with cost in mind.

*Hints:* (1) About 99.3%. Send the SMS asynchronously, so a slow SMS provider can't block an order. (2) With failover between them, two 99.9% gateways reach about 99.9999% combined, assuming their failures are independent. (3) The budget is nearly spent, so postpone the migration or do it with a tested rollback plan. (4) Each nine costs much more than the one before. Most products pick different targets for different features.

## 3.2 CAP, PACELC and consistency models

**The situation.** To get closer to 99.99%, ChaiCart now runs in two regions, Mumbai and Hyderabad, each with a copy of the data. One evening, the network link between them fails for 3 minutes. Both regions are up and serving customers, but they can't talk to each other.

A customer in Pune, served by Mumbai, spends her last ₹100 of wallet balance. At the same moment, her brother is logged into the same family account through Hyderabad and tries to spend the same ₹100. What should Hyderabad do?

**Why there's no perfect answer.** Hyderabad can't know what Mumbai just did. It has exactly two choices:

- **Refuse or wait** until the link is back. The data stays correct, but the brother sees an error.
- **Accept** the payment. The app stays up, but the account may now be overspent, and you'll have to sort it out later.

**The idea: the CAP theorem.** In a distributed system, a **network partition** (P), meaning some machines can't reach others, will happen sooner or later. When it does, you must choose between:

- **Consistency (C):** every read sees the latest write, or gets an error.
- **Availability (A):** every request gets a response, even if the data might be stale.

You can't have both during a partition. So "CP or AP?" really means: "When the network splits, do we prefer correct or available?" And the answer can differ for each feature.

| ChaiCart feature | During a partition, prefer | Why |
| --- | --- | --- |
| Wallet balance, payments | Consistency | Overspending costs real money |
| Last samosa in stock | Consistency, or allow a small oversell and refund | Depends on how bad an oversell is |
| Menu browsing | Availability | A price a few minutes old is fine |
| Ratings, "likes" | Availability | Counts can catch up later |
| Rider location | Availability | The next update replaces it anyway |

**PACELC: the rest of the time.** CAP only talks about partitions, which are rare. PACELC adds the everyday trade-off: if there's a **P**artition, choose **A** or **C**; **E**lse, when everything is healthy, choose **L**atency or **C**onsistency. Even with a perfect network, waiting for a copy in another region to confirm every write adds tens of milliseconds. Many systems accept slightly stale reads in exchange for speed.

**Consistency models, from strongest to weakest**

| Model | Promise | Example |
| --- | --- | --- |
| Strong (linearizable) | Everyone sees every write immediately, in one agreed order | Wallet balance |
| Read-your-own-writes | You always see your own changes; others may see them later | Your edited profile shows your new name at once |
| Monotonic reads | You never see data go back in time | Order status never jumps back from "delivered" to "preparing" |
| Causal | Things that depend on each other appear in order | A reply never appears before the message it answers |
| Eventual | If writes stop, all copies end up the same | Rating counts, view counts |

Stronger models are easier to reason about but slower and less available. Weaker models are faster and stay up, but your code must handle stale data.

**Think about it**

1. For each ChaiCart feature, decide CP or AP during a partition: coupon redemption with a limit of one per user, the stall's "open/closed" switch, the customer's saved addresses, the order chat with the rider.
2. You chose availability for stock counts, and during a partition 12 extra samosas were sold. What should the business process be?
3. Explain to a non-engineer why "just make it consistent and available" isn't possible during a network split.
4. In normal operation (no partition), why might you still choose eventual consistency for the home feed?

*Hints:* (1) Coupons and the open/closed switch: consistency, or the business loses money and orders get stuck. Addresses and chat: availability is usually fine. (2) Detect it, apologise, refund automatically and offer a coupon. Design the process along with the system. (3) Use a two-branch shop analogy where the phone line between branches is down. (4) Lower latency and lower cost, and nobody is hurt by a slightly old feed.

## 3.3 Message queues, pub/sub and event-driven design

**The situation.** The "Place order" API now does seven things, one after another, before replying: save the order, charge the payment, alert the stall, send an SMS, email an invoice, add loyalty points and log analytics. It takes 3 seconds. When the SMS provider slows down, orders start timing out, even though the order itself was saved and paid for. And at 8 pm, when orders jump tenfold for an hour, the email and analytics systems fall over and drag ordering down with them.

**Why the obvious fix fails.** Making each step faster doesn't remove the real problem: the customer is waiting on things she doesn't care about, and one slow, unimportant service can break the important one.

**The idea: do the critical part now, everything else later.** Split the work into two parts:

- **Synchronous (the customer waits):** save the order and take the payment. Reply "order placed".
- **Asynchronous (in the background):** publish an `OrderPlaced` message. Other services pick it up and do their part in their own time.

The tool that makes this work is a **message queue**: a durable buffer between a **producer**, which sends messages, and **consumers**, which process them.

- **Decoupling:** the order service doesn't need to know who sends SMS, or whether that service is up right now.
- **Load levelling:** at the 8 pm peak, messages pile up in the queue, and consumers work through them at a steady pace instead of crashing.
- **Retries:** if processing fails, the message stays in the queue and is tried again.

**Queue or pub/sub?**

- In a **work queue**, each message is handled by one consumer out of a pool, like a token counter handing out jobs. Good for "resize this photo".
- In **publish/subscribe (pub/sub)**, each message goes to every subscriber of a **topic**. One `OrderPlaced` event reaches the stall alerts, SMS, email, loyalty and analytics services independently. Adding a new subscriber needs no change to the order service.

**Two families of tools**

| | Classic message brokers | Log-based streaming |
| --- | --- | --- |
| Examples | RabbitMQ, Amazon SQS | Apache Kafka, Redpanda, Amazon Kinesis |
| Messages after processing | Removed | Kept for days, so they can be replayed |
| Ordering | Usually not guaranteed | Guaranteed within a partition (for example, per order ID) |
| Best for | Task queues, background jobs | Event streams, analytics, many independent readers |

**Delivery guarantees.** Networks fail at awkward moments, so brokers promise one of:

- **At most once:** a message may be lost, but it's never repeated.
- **At least once:** a message is never lost, but it may arrive twice. This is the most common choice.
- **Exactly once:** very hard to achieve end to end. In practice you get the same effect with at-least-once delivery plus **idempotent** consumers, which can safely process the same message twice. For example, the loyalty service records the order ID and ignores it the second time.

Messages that keep failing go to a **dead-letter queue** for a human to inspect, instead of blocking the queue forever.

**Event-driven architecture.** When services mostly communicate by publishing events ("this happened") instead of calling each other ("do this"), the system is event-driven. Two related patterns you'll hear about:

- **Event sourcing:** store every event (order placed, paid, picked up, delivered) as the source of truth, and work out the current state from them. You get a complete audit trail, at the cost of more complexity.
- **CQRS (Command Query Responsibility Segregation):** use separate models for writing and reading, such as the order database for writes and a search index kept up to date by events for the stall's dashboard.

**Trade-offs.** Asynchronous systems are harder to debug, because one action is now scattered across many services and moments. Data is eventually consistent, so a loyalty point might appear a few seconds late. And the broker itself must be highly available.

**Think about it**

1. For each of the seven steps in the situation, decide whether it stays synchronous or moves to a queue. Defend the payment decision especially.
2. The SMS consumer crashes for 20 minutes during dinner. What happens to the customers' messages? What should happen when it comes back?
3. A customer gets two loyalty-point credits for one order. Why does at-least-once delivery cause this, and how do you fix it?
4. `OrderPicked` arrives before `OrderPaid` for the same order. How can you keep events for one order in order?
5. The queue holds 2 million unprocessed messages and is still growing. List what you'd check and the options you have.

*Hints:* (1) Payment usually stays synchronous, because the customer needs to know it succeeded. Everything else can be async. (2) They wait in the queue and send when the consumer recovers. Consider skipping messages that are too old to be useful. (3) Duplicate delivery. Record processed order IDs. (4) Use the order ID as the partition key. (5) Consumer errors, slow dependencies and the consumer count. Scale the consumers, shed low-value work and check the dead-letter queue.

## 3.4 Monolith to microservices: API gateways and service discovery

**The situation.** ChaiCart has 60 engineers working in one codebase that's deployed as a single application, called a **monolith**. A build takes 40 minutes. The team releases once a week, because every release needs everyone's changes tested together. Last Friday, a bug in the ratings code crashed the whole app, payments included. The rider team wants to try a different database, but everyone shares one.

**Why the obvious fix fails.** Many teams react by splitting everything into 50 tiny services at once. They end up with a **distributed monolith**: services that must all be deployed together and call each other constantly. It has all the problems of a monolith, plus network failures between every piece.

**The idea: split along business boundaries, gradually.**

1. First, organise the monolith into clear modules with clean boundaries, a **modular monolith**. Often this is enough.
2. Then pull out a module as its own service only when there's a clear reason: a different team owns it, it scales differently, or it needs to be more reliable.
3. Draw boundaries around business capabilities: orders, payments, catalogue, riders, notifications.
4. Each service owns its data. Other services ask it through its API or listen to its events, and never read its database directly (the lesson from 1.5 again).

| | Monolith | Microservices |
| --- | --- | --- |
| Deploys | All together | Each service on its own |
| Failure | One bug can take down everything | Damage is contained, if designed well |
| Scaling | Scale everything together | Scale only the busy parts |
| Data | One shared database, easy joins | One database per service, harder queries across services |
| Debugging | One process, one log | Requests span many services, so you need tracing |
| Best for | Small teams, early products | Many teams, mature products |

Services are usually packaged as **containers**, lightweight bundles of code plus everything it needs to run, and managed by an orchestrator such as **Kubernetes**. The orchestrator starts and restarts them, scales them and places them on machines.

**API gateway: one front door for many services.** The apps shouldn't need to know that ChaiCart now has 25 services. An **API gateway** sits at the edge and:

- routes `/orders/*` to the order service and `/menu/*` to the catalogue service
- checks the login token once, so each service doesn't have to
- applies rate limits and logs every request
- can combine several internal calls into one response for the app

Some teams run a separate gateway per type of client, a pattern called **backend for frontend (BFF)**: one tuned for the mobile apps, another for the stall tablets.

**Service discovery: how services find each other.** Containers come and go all day, and their addresses keep changing. A **service registry** keeps the current list of healthy instances for each service.

- In **client-side discovery**, the caller asks the registry for addresses and picks one itself.
- In **server-side discovery**, the caller talks to a fixed address, such as a load balancer or a DNS name like `payments.internal`, which forwards to a healthy instance. Kubernetes works this way by default.

At larger scale, teams add a **service mesh**: a small proxy next to every service that handles discovery, encryption between services, retries and metrics, so application code doesn't have to.

**Think about it**

1. Which three parts of ChaiCart would you pull out of the monolith first, and why those?
2. The order service needs the stall's name and address for every order. Should it call the catalogue service each time, keep its own copy, or read the catalogue database? Compare the options.
3. After the split, one "place order" request touches 9 services, and it's slow somewhere. How would you find where?
4. What are the risks of putting too much business logic in the API gateway?
5. Your team is 6 engineers. Someone proposes microservices "so we're ready for scale". What's your answer?

*Hints:* (1) For example notifications (simple, async), payments (needs strict reliability and its own audits) and rider tracking (very different load). (2) Usually a local copy, updated from catalogue events. Never read the other service's database. (3) Distributed tracing (lesson 3.7). (4) It becomes a new monolith that every team needs to change. (5) Usually a well-organised modular monolith is better at that size.

## 3.5 Transactions across services: 2PC, sagas, idempotency and the outbox

**The situation.** Placing an order now touches four services, each with its own database: the order service creates the order, the payment service charges the wallet, the stall service reserves stock and the rider service assigns a rider. One evening, the payment succeeds but the stall service is down, so no stock is reserved. The customer is charged ₹120, and no order is ever prepared.

**Why the obvious fix fails.** In lesson 2.5, one database transaction made these steps all-or-nothing. But a transaction can't span four separate databases owned by four teams.

**Option 1: two-phase commit (2PC).** A coordinator asks every participant, "Can you commit?" (prepare). If all say yes, it tells them all "commit". If any says no, everyone rolls back. It gives real atomicity, but:

- every participant holds locks while waiting, so it's slow under load
- if the coordinator crashes mid-way, participants can be stuck holding locks
- every service must support it

So 2PC is used inside some databases, but rarely across microservices.

**Option 2: sagas.** A **saga** splits the big transaction into a sequence of local transactions, one per service. If a step fails, the saga runs **compensating actions** that undo the earlier steps.

| Step | Action | Compensation if a later step fails |
| --- | --- | --- |
| 1 | Create order (status: pending) | Mark order cancelled |
| 2 | Charge wallet ₹120 | Refund ₹120 |
| 3 | Reserve stock at the stall | Release the stock |
| 4 | Assign a rider | Release the rider |
| 5 | Mark order confirmed | Nothing to undo |

There are two ways to run a saga:

- **Choreography:** each service listens for events and reacts. `OrderCreated` triggers the payment, `PaymentDone` triggers the stock reservation, and so on. There's no central control, but the overall flow is hard to see.
- **Orchestration:** one orchestrator service tells each service what to do and tracks the state. It's easier to understand and monitor, and it's usually the better choice for important flows like orders.

Sagas are **eventually consistent**: for a moment, the customer may be charged before stock is reserved. Design the user experience to match, such as showing "Confirming your order...".

**Idempotency: make retries safe.** In distributed systems, retries are everywhere, and a retry can repeat an action. The client sends an **idempotency key**, a unique ID for one intended action, with each request. The server saves the key with the result. If the same key arrives again, it returns the saved result instead of charging twice. Every payment API worth using supports this, and so should yours.

**The outbox pattern: never lose an event.** The order service must save the order *and* publish `OrderCreated`. If it saves and then crashes before publishing, the rest of the saga never starts. Writing to two systems like this is called the **dual-write problem**. The fix:

1. In the same local database transaction, write the order and an "outbox" row containing the event.
2. A separate process reads new outbox rows and publishes them to the message broker, marking each one as sent.
3. If it crashes, it simply resumes. Events may be published twice, so consumers must be idempotent.

**Think about it**

1. In the saga above, the refund in step 2's compensation also fails. What should the system do?
2. A customer taps "Pay" twice quickly on a slow network. Walk through how an idempotency key prevents a double charge. Where would you store the keys, and for how long?
3. Would you choose choreography or orchestration for: the order flow, sending marketing emails after the first order, updating search when a menu changes?
4. Why is "save to the database, then publish to Kafka" in application code not safe? Describe exactly when it breaks.
5. A bank transfer between two of your own users on different shards: saga or 2PC? What would you consider?

*Hints:* (1) Retry with backoff, then raise an alert for a person to handle, and never silently drop it. Keep a log of every compensation. (2) Same key, same saved result, no second charge. Store keys for at least as long as clients might retry, often 24 hours or more. (3) Orchestration for orders, choreography for the other two. (4) A crash between the two steps. (5) Some systems use 2PC or a single shared ledger for strict money movement. Weigh correctness against complexity.

## 3.6 Protecting the system: timeouts, retries, circuit breakers and rate limits

**The situation.** Two incidents in one week:

1. The payment gateway starts taking 30 seconds to respond instead of 300 ms. The order service's worker threads all sit waiting on it. Soon the order service can't accept any requests, then the API gateway backs up, and finally menu browsing fails too, even though menus have nothing to do with payments. One slow dependency took down everything. This is called a **cascading failure**.
2. A competitor's script scrapes every menu at 5,000 requests a second, and a coupon-abuse bot tries 1 million coupon codes in an hour.

**Why the obvious fixes fail.** "Just retry" makes incident 1 worse, because every retry adds load to a service that's already struggling. "Just add servers" makes incident 2 expensive without stopping it.

**The idea: build in shock absorbers.**

**Timeouts.** Never wait forever. Give every network call a timeout based on its normal latency: if payments usually take 300 ms, maybe 2 seconds. A fast failure frees the thread for other work.

**Retries, done carefully.**

- Only retry operations that are safe to repeat, using idempotency keys (lesson 3.5).
- Wait longer between each attempt (**exponential backoff**: for example 100 ms, 200 ms, 400 ms) and add randomness (**jitter**), so thousands of clients don't retry in sync.
- Cap retries, both per request and as a share of total traffic, so retries can't multiply the load during an outage.

**Circuit breakers.** Like the breaker in your home's electrical panel. It watches calls to a dependency:

- **Closed:** calls flow normally.
- **Open:** after too many failures, calls fail immediately without even trying, which gives the dependency room to recover.
- **Half-open:** after a pause, a few test calls go through. If they succeed, the breaker closes again.

While the payment breaker is open, ChaiCart can offer cash on delivery or tell users to try again in a minute, instead of hanging.

**Bulkheads.** Named after a ship's watertight compartments. Give each dependency its own pool of threads or connections, so a stuck payment gateway can only use up the payment pool, and menus keep working.

**Graceful degradation and load shedding.** Decide in advance what to drop under pressure: hide recommendations, show cached menus, pause analytics, and protect ordering and payments above all.

**Rate limiting.** Cap how many requests each client (user, IP address or API key) may make. Reply `429 Too Many Requests` with a `Retry-After` header.

| Algorithm | How it works | Good | Watch out |
| --- | --- | --- | --- |
| Fixed window | Count requests per minute, reset at :00 | Simple | Bursts at window edges can double the rate |
| Sliding window | Count over the last 60 seconds, continuously | Fairer | A little more memory or computation |
| Token bucket | Tokens refill at a steady rate; each request spends one | Allows short bursts, smooth over time | Choosing bucket size and refill rate |
| Leaky bucket | Requests queue and drain at a fixed rate | Very smooth output | Bursts wait or are dropped |

With many API servers, the counters must be shared, usually in Redis, using atomic increments, so a client can't get around the limit by hitting different servers.

**Think about it**

1. Draw the chain of events in incident 1, then add timeouts, a circuit breaker and bulkheads. At what point does each one stop the cascade?
2. Design ChaiCart's rate limits: what limits for login attempts, coupon redemptions, menu reads and the corporate partner API? Per user, per IP or per key?
3. 10,000 phones all lose connection at once and reconnect at once, every 1 second. What is this called, and how do you fix it on the client side?
4. You're designing a distributed rate limiter used by 50 API servers. Where do the counters live, what happens if that store goes down, and should you fail open or fail closed?
5. Which ChaiCart features would you switch off first during a big overload, and which last?

*Hints:* (1) Timeouts free threads, the breaker stops the calls entirely, bulkheads contain the damage. (2) Login and coupons are strict and per user or per IP. Menu reads are loose. The partner API is per key, as agreed in their contract. (3) A thundering herd. Use exponential backoff with jitter. (4) Redis with atomic counters. Many teams fail open for reads and fail closed for logins and payments. (5) Recommendations and analytics go first. Ordering and payments go last.

## 3.7 Seeing and surviving failure: observability and disaster recovery

**The situation.** At 8:15 pm, customers start posting "ChaiCart is so slow tonight" on social media. The engineering team finds out 25 minutes later, from the customer support team. Nobody can tell which of the 25 services is the problem. Meanwhile, the board asks a harder question: "If the Mumbai data centre burned down tonight, how long until we're back, and how much data would we lose?" Nobody knows.

**Why the obvious fix fails.** Adding `print` statements to services doesn't help when one request passes through nine services on forty machines. And a backup that has never been restored is only a hope.

**The idea, part 1: observability.** You need to be able to answer "what is happening, and why?" from the outside, without shipping new code. There are three main signals:

- **Logs:** a record of individual events. Write them as structured data (JSON with fields like `order_id`, `user_id`, `latency_ms`), not free text, and include a **request ID** that every service passes along, so you can follow one request end to end.
- **Metrics:** numbers over time, cheap to store and fast to graph. For every service, track the **RED** metrics: **R**ate (requests per second), **E**rrors (failures per second) and **D**uration (latency). For machines, track how busy and how overloaded CPU, memory, disks and network are.
- **Traces:** the full path of one request through every service, with time spent at each hop. This is how you find "the 3 seconds were spent waiting for the coupon service". OpenTelemetry is the common open standard for producing all three signals.

**Look at percentiles, not averages.** If the average latency is 200 ms, but the 99th percentile (p99) is 4 seconds, then 1 in 100 requests is painfully slow, and your busiest customers, who make the most requests, hit it most often. Track p50, p95 and p99.

**Alert on symptoms customers feel**, such as "order success rate below 99% for 5 minutes" or "error budget burning too fast", rather than on every CPU spike. Too many alerts teach people to ignore them. After each incident, write a **blameless postmortem**: what happened, why, and what you'll change, without blaming individuals.

**The idea, part 2: disaster recovery.** Two numbers define your plan:

- **RPO (recovery point objective):** how much data you can afford to lose, measured in time. "At most 1 minute of orders."
- **RTO (recovery time objective):** how long you can afford to be down. "Back within 30 minutes."

| Strategy | How it works | Typical RTO | Cost |
| --- | --- | --- | --- |
| Backup and restore | Regular backups copied to another region | Hours | Low |
| Pilot light | Data copied continuously to another region; minimal servers ready to scale up | Tens of minutes | Medium |
| Warm standby | A smaller, fully working copy running in another region | Minutes | Higher |
| Active-active | Both regions serve live traffic all the time | Seconds, or close to none | Highest, and the most complex |

Whatever you choose: restore backups regularly to prove they work, keep backups in a separate account so one mistake or attacker can't delete everything, and practise failover with planned **game days**. Some teams go further with **chaos engineering**, which means deliberately breaking things in production to prove the system copes.

**Think about it**

1. Your dashboard shows average latency is fine, but complaints are rising. What would you look at next?
2. Design the three alerts you'd want on the order service. What should each one wake someone up for?
3. ChaiCart's CFO says: "We can lose no data and must be back in 5 minutes, but our budget is small." How do you explain the trade-off, and what would you propose?
4. Your nightly database backup has "succeeded" every night for a year. Why might you still lose everything?
5. How would you find which service caused the 8:15 pm slowdown in under 5 minutes next time?

*Hints:* (1) p95 and p99 latency, errors broken down by endpoint and region, recent deploys. (2) For example: order success rate, p99 latency and payment gateway errors, all tied to the SLO. (3) RPO and RTO near zero require active-active, which is expensive. Propose different targets for different data. (4) The backups were never restored, or are stored next to the data they protect, or quietly miss a table. (5) Distributed tracing plus request IDs, and a dashboard comparing all services.

## 3.8 Identity: authentication, OAuth 2.0, OpenID Connect and SSO

**The situation.** Four requests arrive in one sprint:

1. Customers want "Continue with Google" instead of yet another password.
2. The IT company wants its 20,000 employees to sign in to ChaiCart with their existing company accounts.
3. An expense-tracking app wants to read users' ChaiCart order history, with their permission, so canteen spending fills in automatically.
4. A security review finds that an early version of the code stored passwords in plain text.

**Why the obvious fixes fail.** Asking users to give the expense app their ChaiCart password gives that app full control of their account, forever, and there's no way to take back just that access. Running your own login for every corporate customer means managing thousands of passwords that belong to someone else's company.

**The idea, part 1: two separate questions.**

- **Authentication:** who are you? (Logging in.)
- **Authorization:** what are you allowed to do? (A stall owner can edit their own menu, not someone else's.)

**Storing passwords safely.** Never store a password itself. Store a slow, salted **hash** made with an algorithm designed for passwords, such as Argon2 or bcrypt, so a stolen database can't easily be turned back into passwords. Many Indian apps skip passwords entirely and log in with a one-time code sent by SMS. That's convenient, but it needs strict rate limits (lesson 3.6) and protection against SIM-swap fraud.

**Sessions vs tokens.** After login, the user needs proof of who they are on every request.

- **Server-side session:** a random session ID in a cookie, looked up in a shared store such as Redis. It's easy to revoke instantly.
- **Signed token** (often a **JWT**): the token itself contains the user ID and an expiry time, signed by the server. Any service can check it without a lookup. It's hard to revoke before it expires, so keep access tokens short-lived (minutes) and use a longer-lived **refresh token** to get new ones.

**The idea, part 2: OAuth 2.0, for delegated access (request 3).** OAuth lets a user give another app limited access to their account without sharing their password:

1. The expense app sends the user to ChaiCart's **authorization server**.
2. The user logs in to ChaiCart and approves a specific **scope**: "read order history", nothing else.
3. ChaiCart gives the expense app an **access token** with only that scope.
4. The expense app calls ChaiCart's API with the token. The user can revoke it at any time from their settings.

The recommended way for apps to do this today is the **authorization code flow with PKCE**, which protects the exchange even on phones and in browsers.

**The idea, part 3: OpenID Connect, for login (request 1).** OAuth was designed to grant access, not to say who someone is. **OpenID Connect (OIDC)** adds an identity layer on top of it: along with the access token, you get an **ID token** that says who the user is, signed by the provider. "Continue with Google" is OIDC.

**The idea, part 4: single sign-on, for companies (request 2).** With **SSO**, employees sign in once with their company's identity provider and are let into ChaiCart without a separate password. When someone leaves the company, IT disables one account and access to everything ends. Enterprises use either OIDC or the older XML-based **SAML**. Supporting both is common for business customers.

**Services talking to services.** Inside ChaiCart, services also need to prove who they are. Common approaches are mutual TLS, where both sides present certificates, and OAuth's client credentials flow, which gives a service its own token.

**Think about it**

1. The expense app only needs order history. Which scopes would you offer, and what should the consent screen say?
2. A user reports that her phone was stolen. With JWT access tokens that last 7 days, what can the thief do? How would you redesign the tokens?
3. Why is "login with Google" (OIDC) usually safer for a small startup than building password login itself?
4. A former employee of the IT company still has access 3 weeks after leaving. What went wrong, and how does SSO fix it?
5. Where in ChaiCart's architecture should tokens be checked: at the API gateway, in each service, or both?

*Hints:* (1) For example `orders:read` only. Plain-language consent and an easy way to revoke. (2) Up to 7 days of full access. Use short access tokens, revocable refresh tokens and "log out all devices". (3) No passwords to store or leak, and the provider handles stolen-password and two-factor protection. (4) Separate accounts weren't removed. With SSO, disabling one company account ends access everywhere. (5) Usually both: the gateway checks login, and each service checks its own permissions.

## Level 3 recap: how one order flows

![Only saving and paying make the customer wait; the rest follows one event](images/order-event-flow.png)

The customer waits only for the order to be saved and paid. The outbox makes sure the `OrderPlaced` event is never lost (lesson 3.5), and the broker delivers it to every subscriber independently (lesson 3.3). If the SMS service is down, orders keep flowing. **Exercise:** mark where you'd put timeouts, retries and a circuit breaker (lesson 3.6), and which service you'd watch most closely (lesson 3.7).

---

**Previous:** [Level 2 · Scaling](02-scaling.md) · **Next:** [Level 4 · Modern systems](04-modern-systems.md) · © 2026 Tech Builder · [CC BY-NC-ND 4.0](LICENSE)
