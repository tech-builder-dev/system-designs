# Level 5 · Interview playbook and case studies

You now have the building blocks. This level shows how to combine them under interview pressure, with three fully worked designs.

## 5.1 A 45-minute framework for any design question

**The situation.** The interviewer says, "Design a ticket booking system," and goes quiet. Most candidates panic and start drawing boxes. Nine minutes later, they discover the interviewer meant 10 million users in a 10-minute rush, not a small cinema website.

**The idea: the same six steps, every time.** Interviewers aren't checking whether you know the "right" answer. They're watching how you think: whether you clarify, estimate, make choices, explain trade-offs and notice failure modes.

1. **Clarify requirements (about 5 minutes).**
    - Functional: what must it do? Pick the 3 or 4 core features and say which ones you're leaving out.
    - Non-functional: scale, latency, availability, consistency. Ask: "Is it acceptable to oversell one seat?"
    - Write them down where the interviewer can see them.
2. **Estimate (about 5 minutes).** Requests per second (average and peak), read-to-write ratio, storage per year, bandwidth. Round aggressively. Say what each number tells you: "Reads are 100 times writes, so caching and replicas will matter."
3. **Define the API and data model (5 to 10 minutes).** List the key endpoints (`POST /bookings`, `GET /shows/{id}/seats`) and the main tables or entities with their keys. This forces clarity before any architecture.
4. **Draw the high-level design (10 to 15 minutes).** Clients, load balancer, services, databases, caches, queues. Walk one request through it from start to finish. Keep it simple first; it must work before it scales.
5. **Deep dives (10 to 15 minutes).** Pick the two or three hardest parts, or the ones the interviewer steers you towards:
    - Where is the bottleneck at 10 times the load?
    - What happens when each component fails?
    - Where do you need strong consistency, and where is eventual consistency fine?
    - Which concept from this course solves it, and what does it cost?
6. **Wrap up (2 or 3 minutes).** Summarise the design, name the trade-offs you made, and list what you'd improve with more time: monitoring, security, costs, multi-region.

**What strong answers have in common**

- They say trade-offs out loud: "I'm choosing X, which costs Y, because Z matters more here."
- They tie every component to a requirement. A cache appears because reads are heavy, not because caches are popular.
- They talk numbers.
- They treat the interviewer as a colleague, checking in: "Should I go deeper on payments or on seat locking?"

**Common mistakes**

- Jumping to a diagram before requirements.
- Naming technologies without reasons ("Kafka, Redis, Cassandra...").
- Designing for Google-sized scale when the question implied a small system, or the other way round.
- Ignoring failure: every box should answer, "What if this dies?"
- Running out of time on the easy parts and never reaching the interesting ones.

**Practise this**

1. Set a 45-minute timer and design ChaiCart from scratch on a blank page, using only the six steps. Where did you run out of time?
2. For one question in the [practice question bank](06-practice-question-bank.md), write only steps 1 and 2. Then ask a friend to challenge your numbers.
3. Record yourself explaining a design out loud. Count how many times you said a trade-off explicitly.

## 5.2 Worked case study: a URL shortener

**The prompt.** "Design a service like a link shortener: turn a long URL into a short one, and send anyone who opens the short link to the original." It's a classic first question because it's small but touches estimation, ID generation, caching and scale.

**Step 1: Requirements**

- Functional: create a short link, redirect to the original, optional custom alias, optional expiry, click counts for the link owner.
- Out of scope: user accounts in detail, link editing.
- Non-functional: redirects must be very fast (under about 50 ms on the server) and highly available. Links must never point to the wrong place. Reads vastly outnumber writes.

**Step 2: Estimates**

- 100 million new links a month ≈ 40 writes a second on average.
- Reads at 100 times writes ≈ 4,000 redirects a second, with peaks of perhaps 20,000.
- 5 years × 1.2 billion links a year = 6 billion links. At about 500 bytes each, that's about 3 TB. Too much for one comfortable database, so plan to shard.
- Code length: using 62 characters (a–z, A–Z, 0–9), 7 characters give 62^7 ≈ 3.5 trillion combinations, far more than 6 billion.

**Step 3: API and data**

- `POST /links` with `{long_url, alias?, expires_at?}` returns `{short_url}`.
- `GET /{code}` returns a redirect to the long URL.
- Data: `code → {long_url, owner_id, created_at, expires_at}`. Lookups are always by code, which suits a key-value store or a SQL table sharded by code.

**Step 4: High-level design**

1. Create: client → load balancer → link service. The service generates a code, saves it, and returns the short URL.
2. Redirect: client → CDN or edge cache → load balancer → redirect service → cache (Redis) → database on a miss.
3. Every redirect publishes a click event to a queue. An analytics consumer updates counts in the background.

**Step 5: Deep dives**

**How to generate codes.** This is the heart of the question.

| Approach | How | Good | Problem |
| --- | --- | --- | --- |
| Hash and truncate | First 7 characters of a hash of the URL | Same URL gives the same code | Collisions must be checked and resolved |
| Random code | 7 random characters, then check it's unused | Simple, unguessable | Extra lookups as the space fills up |
| Counter plus base62 | Encode an increasing number | No collisions | Codes are guessable; one counter is a bottleneck |
| Pre-allocated ranges | Each server reserves a block of 1 million numbers at a time | No collisions, no central bottleneck | Codes are guessable unless shuffled |

A strong answer: pre-allocated ranges, with the numbers scrambled so codes aren't sequential, plus a uniqueness check for custom aliases.

**301 or 302 redirect?** A 301 (moved permanently) lets browsers cache the redirect, which is fastest but means later clicks never reach you, so analytics miss them. A 302 (temporary) sends every click through your service. Choose based on whether click counts matter.

**Caching.** A small share of links gets most of the clicks. An LRU cache holding the most popular links absorbs most reads. Viral links can also be cached at the CDN for a short time.

**Failure and abuse.** Run several replicas of the redirect service across availability zones. Rate-limit link creation. Scan new URLs against lists of known malicious sites. Remove expired links with a background job, and check expiry on every read anyway.

**Step 6: Trade-offs to state.** Eventual consistency for click counts (fine). Strong consistency for code uniqueness (required). Guessable versus random codes. 301 versus 302.

**Go further on your own**

1. How would you let users see clicks by country and by hour without slowing redirects at all?
2. A link goes viral with 200,000 clicks a second. Which part breaks first?
3. How would you add "this link expires after 100 clicks"? What makes it tricky?
4. Redesign for one region in India and one in Europe, with redirects served locally.

## 5.3 Worked case study: a chat app

**The prompt.** "Design a messaging app with one-to-one and group chats, delivery and read receipts, and online status." It tests real-time connections, ordering, delivery guarantees and fan-out.

**Step 1: Requirements**

- Functional: 1:1 messages, groups of up to 500 members, sent/delivered/read ticks, online and last-seen status, messages waiting for offline users, photos and files.
- Non-functional: delivery in under about half a second when both users are online, messages never lost, correct order within each conversation, very high availability.

**Step 2: Estimates (assumed scale)**

- 100 million daily users × 40 messages each = 4 billion messages a day ≈ 46,000 a second on average, with a peak perhaps 3 times higher.
- At about 200 bytes of text per message, that's about 800 GB a day before media, so the message store must scale horizontally from day one.
- 30 million users connected at once. At 50,000 connections per server, that's about 600 connection servers, plus spare capacity.

**Step 3: API and data**

- Over a WebSocket: `send {conversation_id, client_msg_id, body}`, `ack {msg_id}`, `read {conversation_id, up_to_seq}`.
- Over REST: `GET /conversations/{id}/messages?after_seq=...` to catch up after being offline.
- Message store: partitioned by `conversation_id`, sorted by a per-conversation sequence number `seq`. A wide-column database fits this pattern of writes and reads.

**Step 4: High-level design**

1. Each app keeps a WebSocket open to a **connection server** (lesson 1.6).
2. A **session registry**, an in-memory store, records which connection server each online user is on.
3. When Asha sends a message, her connection server passes it to the **message service**, which assigns the next `seq` for that conversation, saves it durably, and acknowledges to Asha (one tick).
4. The message service looks up Ravi in the session registry and forwards the message to his connection server, which pushes it to his phone. Ravi's app acknowledges it (two ticks).
5. If Ravi is offline, he gets a push notification. When he reconnects, his app asks for everything after the last `seq` it has.
6. Photos are uploaded to object storage (lesson 2.8). The message carries only the link.

**Step 5: Deep dives**

- **Ordering.** Server clocks drift, so don't sort by timestamp. A sequence number per conversation, assigned by the service that owns that conversation, gives every member the same order.
- **No lost, no duplicated messages.** Delivery is at-least-once with retries (lesson 3.3). Each message carries a `client_msg_id`, so a retried send is saved only once, and apps ignore duplicates.
- **Groups.** For a 500-member group, the message is saved once, then sent to each online member's connection server. This is called **fan-out on write**. Very large broadcast channels instead let members fetch new messages when they open the channel (**fan-out on read**).
- **Online status.** Apps send a heartbeat every 30 seconds or so. Status is a key with a short expiry. To avoid huge traffic, only send status updates to people who have that chat open.
- **End-to-end encryption.** If the product needs it, messages are encrypted on the sender's device and decrypted only on recipients' devices. The server routes data it can't read, which affects features like search and spam filtering.

**Step 6: Trade-offs to state.** Stateful connection servers versus simple stateless ones. Fan-out on write versus on read. Per-conversation ordering instead of a single global order, which would be far too expensive. Storing messages on the server forever versus deleting them after delivery.

**Go further on your own**

1. A user is logged in on a phone and a laptop. How do both stay in sync, including read receipts?
2. One connection server crashes, dropping 50,000 users. What happens to messages sent to them during the next 30 seconds?
3. How would you add "delete for everyone" within 1 hour of sending?
4. Design typing indicators. Do they need to be saved? What delivery guarantee do they need?

## 5.4 Worked case study: flash-sale ticket booking

**The prompt.** "Tickets for a big concert go on sale at 10:00 am. There are 50,000 seats and about 1 million people waiting. Design the booking system." It tests extreme spikes, strict correctness under contention, and graceful handling of far more demand than supply. The same shape appears in train-ticket rushes and limited product drops.

**Step 1: Requirements**

- Functional: see available seats, pick seats, hold them while paying, pay, get a confirmed ticket.
- Non-functional: **never sell one seat twice**; stay up through the spike; be fair, so bots don't win; tell people quickly when it's sold out.

**Step 2: Estimates**

- 1 million users in the first minute, each making about 10 requests, is about 170,000 requests a second at the peak, against 50,000 successful bookings in total.
- Almost all traffic is people refreshing the seat map. Writes, meaning holds and bookings, are a small fraction, but every one of them fights over the same 50,000 rows.

**Step 3: API and data**

- `GET /events/{id}/availability` (cached, roughly accurate).
- `POST /holds` with `{seat_ids}` returns `{hold_id, expires_at}`.
- `POST /bookings` with `{hold_id, idempotency_key}`, followed by payment.
- Seats table: `seat_id, event_id, status (available, held, booked), hold_expires_at, booking_id`.

**Step 4: High-level design**

1. **A virtual waiting room at the edge.** At 10:00, everyone lands in a queue served by the CDN. The system lets people through at a rate the booking backend can handle, say 2,000 a minute, each with a signed admission token. This one idea turns an impossible spike into a steady flow.
2. **Static content from the CDN.** The event page, seat map layout and images never touch your servers.
3. **Availability from a cache.** The seat map shows a view refreshed every second or two. It's allowed to be slightly wrong, because the hold step is the real check.
4. **Holds are an atomic conditional update**, the moment of truth:

```sql
UPDATE seats
SET status = 'held', hold_expires_at = now() + interval '10 minutes'
WHERE seat_id = ANY($1) AND status = 'available';
```

If the number of rows updated is less than the number requested, someone else got a seat first. Undo, and ask the user to pick again.

5. **Payment** runs as a saga with an idempotency key (lesson 3.5). Success marks seats `booked`. Failure or timeout releases them.
6. **A background job** releases expired holds every few seconds, so abandoned seats go back on sale.
7. **Confirmations** (email, SMS, ticket PDF) are sent asynchronously through a queue.

**Step 5: Deep dives**

- **Hot rows.** For unreserved tickets, a single `remaining = 50000` counter becomes one row everyone fights over. Split it into, say, 100 counters of 500, and pick one at random for each purchase.
- **Sharding.** Partition seats by event and section, so different events never compete, and one big event is spread across machines.
- **Bots and fairness.** Rate-limit per account and per device, use CAPTCHA at the waiting room, cap tickets per person, and admit people from the queue in random order or in order of arrival, but never let them skip it.
- **Protect downstream systems.** The payment gateway has its own limits. The waiting room's admission rate must respect them.
- **Selling out.** Once holds plus bookings reach capacity, update the waiting room straight away: "Sold out, but we'll notify you if seats free up."

**Step 6: Trade-offs to state.** Strong consistency only where it matters, at the hold, with caches everywhere else. A fair queue versus raw speed. Hold length: too short frustrates honest payers, too long locks up seats.

**Go further on your own**

1. Redesign so it works for a 20-minute train-ticket rush that happens every single day. What changes when the spike is predictable and daily?
2. Users must be able to choose specific seats side by side. How does that change the hold logic and the user experience?
3. The payment gateway goes down at 10:03 with 30,000 seats on hold. What should happen?
4. How would you measure whether your queue was fair after the sale?

---

**Previous:** [Level 4 · Modern systems](04-modern-systems.md) · **Next:** [Practice question bank](06-practice-question-bank.md) · © 2026 Tech Builder · [CC BY-NC-ND 4.0](LICENSE)
