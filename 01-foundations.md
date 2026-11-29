# Level 1 · Foundations: ChaiCart goes online

ChaiCart has one server and its first 1,000 customers. By the end of this level you can trace a tap on a phone all the way to your code and back, and pick the right way for apps to talk to each other.

## 1.1 Thinking like a system designer

**The situation.** ChaiCart's founder tells you: "Build the app. Customers pick a tea stall, order, pay and track the rider." You have a laptop and a blank editor. Where do you start?

**Why the obvious fix fails.** Most people start drawing boxes: app, server, database. But you don't yet know how many people will use it, how fast it must be, or what happens if it goes down for ten minutes. Two very different systems both fit "build the app". One costs ₹5,000 a month, the other ₹5 lakh.

**The idea: requirements first, boxes second.** Split the request into two lists.

- **Functional requirements** say what the system does: browse stalls, place an order, pay, track the rider, rate the order.
- **Non-functional requirements** say how well it must do it: how fast (latency), how much traffic (throughput), how often it may be down (availability), whether every user must see the same data at once (consistency), and what it may cost.

Non-functional requirements decide the architecture. "Track the rider" is easy for 100 users and hard for 1 million riders sending a location every 5 seconds.

**Back-of-the-envelope estimation.** Designers turn vague goals into rough numbers in a few minutes. The goal is the right order of magnitude, not precision. Say ChaiCart aims for 1 million daily users:

1. Each user opens the app 3 times a day and each visit makes about 10 requests: 1,000,000 × 3 × 10 = 30 million requests a day.
2. A day has 86,400 seconds, call it 100,000. So that's about 300 requests per second on average.
3. Traffic is bunched around breakfast and evening tea. Assume the peak is 5 times the average: about 1,500 requests per second.
4. If 10% of users order once a day, that's 100,000 orders. At about 2 KB per order, that's 200 MB a day, or about 73 GB a year.

Now you know a single database can store a year of orders, but a single small server may not handle 1,500 requests a second. That one estimate already tells you where to focus.

Keep a few rough speeds in your head (approximate, varies by hardware):

| Operation | Rough time |
| --- | --- |
| Read from memory (RAM) | about 100 nanoseconds |
| Random read from an SSD | about 100 microseconds |
| Round trip inside one data centre | about 0.5 milliseconds |
| Round trip Mumbai to the US East Coast | about 200 milliseconds |

Memory is about 1,000 times faster than SSD, and a trip across the world is about 400 times slower than a trip inside a data centre. Much of system design is moving data closer to where it's needed.

**Trade-offs.** Every design choice trades between speed, correctness, availability, cost and simplicity. You can't max out all five. A good designer names the trade-off out loud: "I'm accepting slightly stale menu prices to make browsing fast."

**Think about it**

1. ChaiCart expects 50,000 orders between 6 pm and 9 pm on Diwali. What's the average number of orders per second? What would you plan for at the peak?
2. For the payment step and for the menu page, which non-functional requirement matters most in each, and why are they different?
3. Each stall uploads 30 menu photos of about 500 KB each. How much storage do 20,000 stalls need?
4. Your manager says "make it fast". What questions would you ask to turn that into a requirement you can test?

*Hints:* (1) 3 hours is 10,800 seconds, so about 5 orders a second on average. Plan for several times that. (2) Payments need correctness and consistency, while the menu needs speed and can be slightly stale. (3) About 300 GB. (4) Fast for whom, for which action, measured how? For example: "95% of menu loads under 300 ms on 4G".

## 1.2 How a request finds your server: IP addresses and DNS

**The situation.** ChaiCart's server is running in a data centre in Mumbai. A customer in Pune opens the app. Somehow her phone has to find that one machine among the billions connected to the internet.

**Why the obvious fix fails.** You could hard-code the server's address into the app. That works until the server moves, you add a second server, or you switch cloud providers. Then every installed app breaks until users update it.

**The idea, part 1: IP addresses.** Every device on a network has an IP address, like a postal address for machines.

- **IPv4** addresses look like `203.0.113.42`. They're 32 bits long, so there are only about 4.3 billion of them, which the world has run out of.
- **IPv6** addresses look like `2001:db8::1`. They're 128 bits long, enough for every device for the foreseeable future.
- **Public** addresses are reachable from the internet. **Private** addresses (such as `192.168.x.x` or `10.x.x.x`) only work inside one network. Your home router gives each device a private address and shares one public address for all of them.
- **Static** addresses never change, which servers need. **Dynamic** addresses are handed out and may change, which is fine for phones.

**The idea, part 2: DNS, the internet's phonebook.** The Domain Name System turns a name people can remember, `chaicart.in`, into an IP address. The app only knows the name, so you can move servers by changing one DNS entry.

When the phone looks up `chaicart.in` for the first time:

1. It checks its own cache. Nothing there yet.
2. It asks a **recursive resolver**, usually run by the mobile network, or a public one such as 8.8.8.8.
3. The resolver asks a **root server**: "Who handles `.in`?"
4. The root points to the **`.in` TLD (top-level domain) server**, which says: "`chaicart.in` is handled by these nameservers."
5. The resolver asks ChaiCart's **authoritative nameserver**, which answers with the IP address.
6. Every step caches the answer for a time called the **TTL (time to live)**, so the next lookup is almost instant.

Common record types:

| Record | Maps | Example use |
| --- | --- | --- |
| A | name → IPv4 address | `chaicart.in` → `203.0.113.42` |
| AAAA | name → IPv6 address | same, for IPv6 |
| CNAME | name → another name | `www.chaicart.in` → `chaicart.in` |
| MX | domain → mail server | where email to `@chaicart.in` goes |
| TXT | domain → text | proving you own the domain |
| NS | domain → its nameservers | who is authoritative for `chaicart.in` |

**Trade-offs.** A long TTL (say a day) means fewer lookups and faster apps, but a change takes up to a day to reach everyone. A short TTL (say 60 seconds) lets you switch servers quickly, but your nameservers get far more queries. Many teams lower the TTL a day before a planned migration and raise it again afterwards. DNS can also return different addresses to different users, which is a simple way to spread load or send users to the nearest region.

**Think about it**

1. You moved ChaiCart to a new server an hour ago, but some users still reach the old one. Why, and what would you do differently next time?
2. DNS answers are cached everywhere. What could go wrong if an attacker managed to put a fake answer into a resolver's cache?
3. In October 2016, an attack on the DNS provider Dyn made many large sites unreachable even though their servers were fine. How would you protect ChaiCart from a DNS provider outage?
4. Why do phones on mobile data often get a different public IP address every few hours, and why doesn't that matter to ChaiCart's server?

*Hints:* (1) Old answers are still cached until their TTL runs out. Lower the TTL before migrating. (2) Users get sent to a fake server. Look up DNSSEC. (3) Use two independent DNS providers. (4) The server only needs the address for the length of one connection.

## 1.3 How data travels: TCP, UDP and the network layers

**The situation.** The phone now has ChaiCart's IP address. It needs to send an order: "2 masala chai, 1 samosa, pay ₹120." The internet doesn't carry messages whole. It chops them into small **packets** that travel separately, sometimes by different routes. Packets get lost, duplicated or arrive out of order.

At the same time, each rider's phone sends its location every few seconds. If one location update goes missing, nobody cares, because a newer one is coming.

**Why the obvious fix fails.** If every app handled lost and reordered packets itself, every developer would rebuild the same tricky logic, and most would get it wrong. And one rule can't fit both cases: an order must arrive perfectly, while a location update should arrive fast or not at all.

**The idea, part 1: layers.** Networking is split into layers, each doing one job and trusting the layer below. The classic OSI model has seven layers. In practice, engineers think in four:

| Layer | Job | Examples |
| --- | --- | --- |
| Application | What the message means | HTTP, DNS, WebSocket |
| Transport | Getting data between two programs, reliably or not | TCP, UDP, QUIC |
| Internet | Routing packets between networks | IP |
| Link | Moving bits across one physical link | Wi-Fi, Ethernet, 4G/5G |

When people say "layer 4" or "layer 7" (you'll see this with load balancers in Level 2), they mean the transport layer and the application layer of the OSI model.

**The idea, part 2: TCP for things that must arrive.** TCP (Transmission Control Protocol) makes an unreliable network feel reliable:

- It opens a connection with a three-step **handshake** (SYN, SYN-ACK, ACK) before sending data.
- It numbers every byte, so the receiver can put data back in order.
- The receiver acknowledges what it got. Anything not acknowledged is sent again.
- It slows down when the receiver or the network is overloaded (flow control and congestion control).

The cost: the handshake takes a full round trip before any data moves, and one lost packet holds up everything behind it until it's resent. That second problem is called **head-of-line blocking**.

**The idea, part 3: UDP for things that must be fast.** UDP (User Datagram Protocol) just sends packets. No handshake, no ordering, no resending. It's the right tool when late data is useless: video calls, online games, live sports streams, rider location pings and most DNS lookups.

**QUIC, the modern middle ground.** QUIC runs on top of UDP but adds reliability, encryption and multiple independent streams, so one lost packet only delays its own stream. HTTP/3 runs on QUIC.

**Trade-offs**

| | TCP | UDP |
| --- | --- | --- |
| Delivery | Guaranteed, in order | Best effort |
| Setup cost | One round trip handshake | None |
| Overhead | Higher | Very low |
| Use for | Orders, payments, web pages, APIs | Live video, voice, games, location pings |

**Think about it**

1. ChaiCart wants to add live video of the tea being made. Would you send the video over TCP or UDP? What happens to the viewer when a packet is lost in each case?
2. A customer on a weak 3G signal says the app "freezes for a second, then everything appears at once". Which TCP behaviour explains this?
3. Why does it make sense for DNS lookups to use UDP, but large DNS responses to fall back to TCP?
4. If the TCP handshake costs one round trip, how much time does it add for a user in Mumbai talking to a server in the US? How could you avoid that cost?

*Hints:* (1) UDP: a brief glitch. TCP: the video stalls while waiting for the resend. (2) Head-of-line blocking. (3) Lookups are tiny and one round trip matters, but UDP messages have size limits. (4) About 200 ms. Put servers closer to users, and reuse connections instead of opening new ones.

## 1.4 Speaking HTTP, and keeping it private with HTTPS

**The situation.** TCP now delivers bytes reliably between the phone and the server. But bytes alone mean nothing. The phone needs a standard way to say "give me the menu for stall 42", and the server needs a standard way to answer "here it is" or "that stall doesn't exist".

There's a second problem. A customer orders from a café's free Wi-Fi. Anyone on that network can watch the traffic go by, including her login and payment details.

**Why the obvious fix fails.** Inventing your own message format works until you need a browser, a cache, a proxy or a third-party tool to understand it. None of them will. And "we'll encrypt it ourselves" is how most security bugs begin.

**The idea, part 1: HTTP.** HTTP (Hypertext Transfer Protocol) is a shared language of requests and responses.

A request has a **method**, a **path**, **headers** (extra information) and sometimes a **body**:

```
GET /stalls/42/menu HTTP/1.1
Host: api.chaicart.in
Authorization: Bearer <token>
Accept: application/json
```

A response has a **status code**, headers and a body:

```
HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: max-age=60

{"stall": 42, "items": [{"name": "Masala chai", "price": 30}]}
```

| Method | Meaning | Safe to repeat? |
| --- | --- | --- |
| GET | Read something | Yes |
| POST | Create something or trigger an action | No: two POSTs can make two orders |
| PUT | Replace something completely | Yes |
| PATCH | Change part of something | Depends |
| DELETE | Remove something | Yes |

| Status range | Meaning | Common examples |
| --- | --- | --- |
| 2xx | It worked | 200 OK, 201 Created |
| 3xx | Look elsewhere | 301 Moved, 304 Not Modified |
| 4xx | The client made a mistake | 400 Bad Request, 401 Unauthorized, 404 Not Found, 429 Too Many Requests |
| 5xx | The server failed | 500 Internal Error, 503 Unavailable |

HTTP is **stateless**: each request stands alone, and the server doesn't remember the previous one. Logins work by sending a cookie or token with every request. Statelessness turns out to be a gift in Level 2, because it lets any server handle any request.

**HTTP versions in one line each.** HTTP/1.1 handles one request at a time per connection. HTTP/2 sends many requests at once over one TCP connection. HTTP/3 does the same over QUIC, avoiding TCP's head-of-line blocking.

**The idea, part 2: HTTPS.** HTTPS is HTTP sent inside a TLS (Transport Layer Security) tunnel. TLS gives three guarantees:

- **Privacy:** traffic is encrypted, so the café Wi-Fi only sees scrambled bytes.
- **Integrity:** any change to the data in transit is detected.
- **Authentication:** the server proves it really is `api.chaicart.in` with a **certificate** signed by a certificate authority that the phone already trusts.

In TLS 1.3, the client and server agree on keys in a single round trip, and a returning client can sometimes send data straight away. Today HTTPS is the default for every public site and API.

**Trade-offs.** TLS adds a little latency and CPU work, which is tiny on modern hardware. The real cost is operational: certificates expire, and an expired certificate takes your whole site down. Automate renewal.

**Think about it**

1. A customer taps "Place order", the network drops, and the app retries the same POST. What could go wrong, and how could the API prevent it?
2. Should "cancel order" be a DELETE, a POST or a PATCH? Defend your choice.
3. The menu changes about once an hour. Which response header could save ChaiCart millions of requests a day?
4. Your certificate expires at 2 am on a Saturday. What breaks, and what process would have prevented it?

*Hints:* (1) A duplicate order. Send a unique idempotency key with each order (see Level 3). (2) Cancelling usually changes the order's status rather than deleting it, so PATCH or a POST to `/orders/{id}/cancel`. (3) `Cache-Control`. (4) Every HTTPS client refuses to connect. Automate renewal and alert well before expiry.

## 1.5 Web services and APIs: why REST came to the rescue

**The situation.** ChaiCart started as a website, where the server builds HTML pages and sends them to the browser. Within three months, the team has to support all of this:

- an Android app and an iOS app for customers
- a tablet app for tea-stall owners to accept orders
- a rider app that shows pickups and sends locations
- a payment gateway that must tell ChaiCart when a payment succeeds
- an IT company in Hinjewadi that wants its canteen system to place 500 bulk orders every morning, automatically

None of these is a person looking at a web page. They're **programs talking to programs**.

**Why the obvious fixes fail.** Teams usually try three things first, and companies really did each of them before web services became common:

1. **Let every app read the database directly.** Now every app holds a database password, and anyone who decompiles the Android app has it too. And when you rename one column, five apps break at once.
2. **Have the apps read the HTML pages and pull data out of them** (known as screen scraping). Any change to the page design breaks the apps.
3. **Swap files every night.** The canteen system uploads a spreadsheet of orders at midnight. But tea ordered at midnight is cold by 9 am, and nobody can tell when an upload has failed.

What ChaiCart needs is one front door: a single, stable way for any program to ask the server to do something, over the network, without knowing how the server works inside. That front door is a **web service**, and the contract it offers is its **API** (Application Programming Interface).

**Early web services were heavy.** In the early 2000s the main standard was SOAP: XML messages wrapped in envelopes, described by long contract files. It worked, but even a simple call needed a lot of tooling and boilerplate.

**The idea: REST.** REST (Representational State Transfer) is a style that reuses what the web already does well. Instead of inventing new rules, it uses plain HTTP the way it was designed:

- **Everything is a resource with an address (URL).** Stalls, menus, orders and riders are nouns: `/stalls/42`, `/orders/9001`.
- **HTTP methods are the verbs.** GET reads, POST creates, PUT or PATCH updates, DELETE removes.
- **Resources travel as representations**, usually JSON, which every language can read.
- **Every request stands alone (stateless).** The request carries everything needed, including the login token, so any server can answer it.
- **Responses say whether they can be cached**, so phones, proxies and CDNs can skip repeat work.

ChaiCart's API becomes predictable for every team and partner:

| Action | Request |
| --- | --- |
| List stalls near me | `GET /stalls?lat=18.52&lng=73.85&radius=2km` |
| See a menu | `GET /stalls/42/menu` |
| Place an order | `POST /orders` with the items in the body |
| Check an order | `GET /orders/9001` |
| Cancel an order | `POST /orders/9001/cancel` |
| Canteen bulk order | `POST /orders` 500 times, or `POST /bulk-orders` once |

The Android app, the iOS app and the canteen system all use the same API. The database can change completely behind it, and nobody outside notices.

**Good REST habits**

- Use plural nouns (`/orders`, not `/getOrder`), and let the method carry the verb.
- Version the API (`/v1/orders`), so you can change it without breaking old apps still installed on people's phones.
- Paginate long lists (`?limit=20&cursor=...`) rather than returning 10,000 rows.
- Return clear status codes and error bodies: `422` with `{"error": "stall_closed"}` beats `200` with `{"success": false}`.
- For events partners care about ("payment succeeded", "order delivered"), use **webhooks**: the server calls the partner's URL instead of the partner asking every few seconds.

**Where REST starts to strain, and what came next**

The ChaiCart home screen needs nearby stalls, today's offers, the last order and the wallet balance. That's four REST calls on a patchy 4G connection, and each one returns fields the screen never shows.

- **GraphQL** (created at Facebook) lets the client send one query that names exactly the fields it needs, from several resources at once. It's great for apps with many different screens. The costs: caching is harder, and one careless query can be very expensive for the server.
- **gRPC** (created at Google) is for services calling each other inside your own data centre. It sends compact binary messages (Protocol Buffers) over HTTP/2, generates client code from a strict contract and supports streaming. It's fast and type-safe, but browsers don't speak it natively and you can't read its messages by eye.

| | REST | GraphQL | gRPC |
| --- | --- | --- | --- |
| Best for | Public APIs, partners, most CRUD | Apps with many varied screens | Internal service-to-service calls |
| Data format | JSON (readable) | JSON | Binary (compact) |
| Caching | Easy, uses HTTP caching | Harder | Build it yourself |
| Learning curve | Low | Medium | Medium |
| Watch out for | Many round trips, over-fetching | Expensive queries, complexity | Browser support, debugging |

A common setup: REST for partners and the public, GraphQL or a tailored backend for the mobile apps, and gRPC between internal services.

**Think about it**

1. Before reading on, list three ways two programs could exchange data without an API. For each one, name what breaks first as ChaiCart grows.
2. Design the REST endpoints for "reorder my last order" and "rate the rider". Which methods and URLs would you use, and why?
3. The canteen system calls `GET /orders/{id}` every 5 seconds for 500 orders to see when each is delivered. What load does that create, and how would you redesign it?
4. You need to rename the `price` field to `price_paise`, but two-year-old app versions are still in use. How do you ship the change without breaking them?
5. ChaiCart's order service calls the pricing service 20,000 times a second. Would you choose REST or gRPC for that call? What would make you change your mind?

*Hints:* (1) Shared database, screen scraping, file swaps. They fail on security, coupling and freshness. (2) For example `POST /orders/{id}/reorder` and `POST /orders/{id}/rider-rating`, because both create something new. (3) 100 requests a second of almost pure waste. Use a webhook. (4) Add the new field alongside the old one, or release `/v2`, then retire the old one once usage drops. (5) gRPC, for speed and a strict contract. Readability and team familiarity might favour REST.

## 1.6 Real-time updates: polling, long polling, SSE and WebSockets

**The situation.** Two complaints arrive in the same week. Customers want to watch the rider move on a map, like they do on other delivery apps. And stall owners miss orders, because the tablet only shows new ones when someone taps refresh.

**Why the obvious fix fails.** HTTP works by the client asking and the server answering. The server can't speak first. The obvious fix is **polling**: the app asks "anything new?" every 2 seconds. With 200,000 people tracking orders at dinner time, that's 100,000 requests a second, and almost every answer is "no change". You'd pay for a fleet of servers to say nothing.

**The idea: keep a channel open so the server can push.** There are four common techniques, each a step up from the last.

1. **Short polling.** Ask on a timer. Simple and works everywhere, but wasteful, and updates are delayed by up to one interval.
2. **Long polling.** The client asks, and the server holds the request open until there's news or a timeout (say 30 seconds), then the client asks again. Far fewer empty answers, and it still works through any proxy.
3. **Server-Sent Events (SSE).** The client opens one HTTP connection and the server streams events down it for as long as needed. It only goes one way, from server to client. Browsers reconnect automatically. It's ideal for status updates, live scores and AI chat answers that appear word by word.
4. **WebSockets.** The connection starts as HTTP, then "upgrades" to a two-way channel where both sides can send messages at any time with very little overhead. It's the right tool for chat, multiplayer games and live collaboration.

When the app is closed, none of these work. Then you send **push notifications** through Apple's and Google's services (APNs and FCM), which wake the phone.

| | Direction | Overhead | Good for | Watch out for |
| --- | --- | --- | --- | --- |
| Short polling | Client asks | High | Rare updates, simple dashboards | Wasted requests, delay |
| Long polling | Client asks, server waits | Medium | Fallback when nothing else works | Many held requests |
| SSE | Server → client | Low | Order status, feeds, streaming AI answers | One way only |
| WebSockets | Both ways | Lowest per message | Chat, rider tracking, games | Stateful connections are harder to scale |
| Push notification | Server → phone OS | Low | App closed or in background | Delivery isn't guaranteed or instant |

**The hidden cost: open connections are stateful.** With plain REST, any server can answer any request. With WebSockets, customer A's connection lives on server 3. When her rider's location arrives at server 7, it has to reach server 3 somehow. The usual answer is a shared message channel (pub/sub, covered in Level 3) that every server listens to. Each server can also hold only so many open connections, so you plan capacity by connections, not just requests.

**Think about it**

1. For ChaiCart, which technique would you use for: the rider map, the stall's new-order alert, the order status ("preparing", "picked up") and a "your tea has arrived" alert when the app is closed?
2. 300,000 customers keep WebSockets open, and each server holds 50,000 connections. How many servers do you need, and what happens to those connections when you deploy new code?
3. A rider sends a location every 2 seconds, but the customer's phone is on a train with a flaky signal. What should happen to the updates missed while the phone was offline?
4. Why do AI chat apps often stream their answers with SSE rather than WebSockets?

*Hints:* (1) For example WebSocket or SSE for the map, WebSocket for the stall, SSE for the status, push for the closed app. (2) At least 6, plus spare capacity. Deploys must drain connections gradually, and clients must reconnect with backoff. (3) Skip them and send only the latest position. Old locations are worthless. (4) Text only flows one way, and SSE is plain HTTP, so it works with existing infrastructure.

## Level 1 recap: one request's full journey

![A first visit takes four round trips before the menu arrives](images/request-journey.png)

On a first visit, the phone needs a DNS lookup, a TCP handshake and a TLS handshake before it can even ask for the menu. At 50 ms per round trip, that's about 200 ms before the first byte arrives. This is why apps cache DNS answers, keep connections open and put servers close to users.

---

**Next:** [Level 2 · Scaling](02-scaling.md) · © 2026 Tech Builder · [CC BY-NC-ND 4.0](LICENSE)
