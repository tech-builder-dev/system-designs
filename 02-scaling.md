# Level 2 · Scaling: ChaiCart goes viral

A food blogger posts about ChaiCart and traffic jumps from 1,000 to 1 million users. One server can't cope. This level adds each building block only when something breaks.

## 2.1 Scaling up vs scaling out, and stateless servers

**The situation.** At 1 pm on the Monday after the blog post, the app stops responding. The server's CPU sits at 100%. It can handle about 400 requests a second, and 1,500 are arriving.

**Why the obvious fix fails (eventually).** The first fix is to buy a bigger machine. This is **vertical scaling**, or scaling up, and it's often the right first move: no code changes, done in an hour. But it has limits:

- There's a biggest machine you can rent, and the price climbs steeply near the top.
- It's still one machine. When it fails, or you reboot it to apply an update, ChaiCart is down.
- Resizing usually means a restart, so you get some downtime.

**The idea: add more machines.** **Horizontal scaling**, or scaling out, means running many ordinary servers side by side and spreading requests across them. Need more capacity? Add servers. One fails? The others carry on.

There's a catch. ChaiCart's code stores each user's login session in the server's memory, and photos on its local disk. With two servers, a customer logs in on server 1, her next request lands on server 2, and she's suddenly logged out.

**Make servers stateless.** For horizontal scaling to work, any server must be able to handle any request. So move all state out of the servers:

- **Sessions** go into a shared store such as Redis, or into a signed token (such as a JWT) that the client sends with every request.
- **Uploaded files** go to shared object storage (lesson 2.8), not to local disk.
- **Data** lives in the database, which every server shares.

Now servers are interchangeable, like cattle rather than pets. You can add, remove or replace them at any time.

**Autoscaling.** Cloud platforms can add servers when CPU or request rates rise, and remove them when traffic drops. Two cautions: a new server takes time to boot and warm up, and sudden spikes can outrun it. For known peaks, like the morning chai rush or a cricket final, scale up ahead of time on a schedule.

| | Vertical (scale up) | Horizontal (scale out) |
| --- | --- | --- |
| How | Bigger machine | More machines |
| Code changes | None | Servers must be stateless |
| Limit | Biggest machine available | Practically none for app servers |
| Failure | One machine, so total outage | Lose one of many |
| Best for | Early stage, databases, quick fixes | Web and API servers at any real scale |

In practice teams do both: scale stateless app servers out, and scale the database up for as long as they can. Databases are much harder to scale out (lessons 2.6 and 2.7).

**Think about it**

1. After adding a second server, users complain that their carts randomly empty. What's the likely cause, and what are two ways to fix it?
2. Is it ever wrong to scale out? When would you deliberately stay on one bigger machine?
3. A new server takes 3 minutes to start and pass health checks. Traffic doubles in 60 seconds when an IPL match ends. How do you handle it?
4. Which of these make a server stateful: an in-memory cache of menus, a WebSocket connection, a log file on local disk, a background job running on a timer?

*Hints:* (1) Carts are stored in one server's memory. Move them to Redis or the database, or use sticky sessions as a stopgap. (2) Small apps, early products, and databases where splitting adds a lot of complexity. (3) Scale on a schedule before the match ends, and keep spare capacity. (4) The WebSocket and the timer job create real state. The cache is fine if it can be lost. Logs should be shipped off the server.

## 2.2 Load balancers and reverse proxies

**The situation.** ChaiCart now runs four stateless app servers. But the app knows only one address, `api.chaicart.in`. Who decides which server gets each request? And when server 3 crashes at 8 pm, who stops sending customers to it?

**Why the obvious fix fails.** You could list all four IP addresses in DNS and let clients pick one, which is called DNS round robin. But DNS answers are cached for minutes or hours, so a dead server keeps getting traffic. DNS can't check whether a server is healthy, and some users stick to one server while others pile onto another.

**The idea: one front door that distributes the work.** A **load balancer** sits in front of the servers. Clients only ever talk to it. It sends each request to a healthy server and keeps checking the servers in the background.

- **Health checks.** Every few seconds it calls something like `GET /health` on each server. After a few failures, that server is taken out of rotation, and it comes back once it recovers.
- **Layer 4 or layer 7.** A layer 4 load balancer only looks at IP addresses and ports, so it's very fast and doesn't care what the traffic contains. A layer 7 load balancer reads the HTTP request itself, so it can route by path (`/payments` to one pool, `/menu` to another), by header or by cookie.

**How it picks a server**

| Algorithm | How it works | Good when |
| --- | --- | --- |
| Round robin | Next server in turn | Servers and requests are similar |
| Weighted round robin | Bigger servers get a bigger share | Servers differ in size |
| Least connections | Server with the fewest active connections | Requests vary in length, or WebSockets |
| Least response time | Fastest-responding server | Latency matters most |
| Hash of user or IP | The same user always goes to the same server | You need stickiness or per-server caches |

**Reverse proxies.** A **reverse proxy** stands in front of servers and handles requests on their behalf. A load balancer is one kind. Reverse proxies also take on shared chores, so app servers don't have to:

- **TLS termination:** decrypt HTTPS once at the edge.
- **Compression** and **caching** of common responses.
- **Rate limiting** and blocking bad traffic.
- **Hiding** the internal servers' addresses and layout.

A **forward proxy** is the opposite: it sits in front of clients, as an office network proxy does, and sends their requests out to the internet.

Popular tools include Nginx, HAProxy and Envoy, plus the managed load balancers every cloud provider offers.

**Trade-offs.** The load balancer is now the one thing every request depends on. If it fails, everything fails. Run it as a redundant pair, where a standby takes over the shared address if the active one dies, or use a managed cloud load balancer that's already redundant. Each layer you add also adds a little latency and one more thing to configure.

**Think about it**

1. One of your four servers is an older, slower machine, and its users see more timeouts. Which algorithm change fixes this?
2. `/health` returns 200, yet that server answers every real request with an error because its database connection broke. How would you design a better health check?
3. You add two new servers, but all the long-lived WebSocket connections stay on the old four. Why, and what can you do?
4. Should the load balancer pass on the customer's real IP address to app servers? How does it do that, and why might you need it?

*Hints:* (1) Weighted round robin, or least response time. (2) A deep health check that also tests the database and other key dependencies, but carefully, so one slow dependency doesn't take every server out at once. (3) Connections only move when they reconnect. Use least connections, and spread reconnections gradually. (4) Yes, through a header such as `X-Forwarded-For`. You need it for rate limiting, fraud checks and logs.

## 2.3 Caching

**The situation.** With six app servers behind the load balancer, the app servers are fine, but the database is at 95% CPU. You look at the query log: 80% of all queries ask for the same few things, such as the menus of the 500 most popular stalls and the home-screen list of offers. These change maybe once an hour, yet the database works them out from scratch 2,000 times a second.

**Why the obvious fix fails.** Adding more app servers makes it worse, because they all hit the same database. A bigger database buys a few weeks. The real waste is doing the same work over and over.

**The idea: remember answers.** A **cache** keeps the results of expensive work in fast storage, usually memory, so the next request can reuse them. A **cache hit** means the answer was there. A **cache miss** means you have to fetch it from the source and usually store it for next time.

The benefit compounds. Say a cache read takes 1 ms and a database read takes 20 ms:

- With a 90% hit rate, the average is 0.9 × 1 + 0.1 × 20 = 2.9 ms, about 7 times faster.
- The database now handles only 10% of the reads, so it gets 90% of its capacity back.

**Where caches live.** Caching happens at every layer: in the app on the phone, in a CDN close to the user (lesson 2.4), in the reverse proxy, in each app server's memory, in a shared cache such as Redis or Memcached, and inside the database itself. The closer to the user, the faster, and the harder it is to update.

**How reads and writes work with a cache**

| Pattern | How it works | Good | Risk |
| --- | --- | --- | --- |
| Cache-aside (most common) | App checks the cache; on a miss it reads the database and fills the cache | Simple, only caches what's used | First request is slow; data can go stale |
| Read-through | The cache itself loads from the database on a miss | Cleaner app code | Needs a cache that supports it |
| Write-through | Every write goes to the cache and the database together | Cache is always fresh | Writes are slower |
| Write-around | Writes go only to the database; the cache fills on later reads | Doesn't fill the cache with data nobody reads | Recent writes miss the cache |
| Write-back | Writes go to the cache, which saves to the database later | Very fast writes | Data is lost if the cache dies first |

**When the cache is full: eviction.** Memory runs out, so something has to go. **LRU** (least recently used) removes what hasn't been touched longest, and it's the usual default. **LFU** (least frequently used) removes what's used least often. A **TTL** (time to live) removes items after a set time, whatever happens.

**The hard part: invalidation.** When a stall owner changes the price of masala chai from ₹30 to ₹35, the cached menu is now wrong. Your options:

- **Short TTLs:** stale for at most, say, 60 seconds. Simple, and often good enough.
- **Delete on write:** when the menu changes, delete its cache key so the next read reloads it.
- **Versioned keys:** store `menu:42:v7`. A change creates `v8`, and the old version simply expires.

**Failure modes to know by name**

- **Cache stampede (thundering herd).** A popular key expires and 5,000 requests miss at the same moment, all hitting the database. Fixes: let only one request reload while the others wait, refresh popular keys just before they expire, and add a little randomness to TTLs.
- **Hot keys.** One key, such as a celebrity's stall during a promotion, gets so much traffic that one cache node can't keep up. Copy it to several nodes, or cache it in app memory too.
- **Cache penetration.** Requests for things that don't exist (`stall 99999999`) always miss and always hit the database. Cache the "not found" answer briefly too.

**What not to cache.** Don't make money decisions from cached data. Show a cached wallet balance on screen if you like, but read the real balance from the database before charging it.

**Think about it**

1. Your cache hit rate drops from 95% to 60% overnight with no code changes. What would you investigate?
2. A stall owner marks samosas as sold out, but customers keep ordering them for another 10 minutes. Which caching choices caused this, and how would you fix it without losing the performance gains?
3. At midnight a promo cache with 10,000 keys all expires at once, and the database falls over. Why, and what's the fix?
4. Your write operations are slow because every write also updates three caches synchronously. What would you change?
5. Would you cache the rider's live location? For how long, and where?

*Hints:* (1) A changed key format, a cache restart, new traffic patterns, or memory pressure causing evictions. (2) The TTL is too long and there's no invalidation. Delete the key when the menu changes, and check stock again at checkout. (3) They were all set at the same moment with the same TTL. Add random jitter to the TTLs. (4) Switch to delete-on-write or write-around, or update the caches asynchronously. (5) Yes, in memory or Redis, for only a few seconds. It goes stale almost immediately.

## 2.4 CDNs: serving content from close to the user

**The situation.** ChaiCart launches in Delhi, Kolkata and Guwahati. Customers there say menus take 2 to 3 seconds to show up. The menu text is small, but each menu has 30 photos of about 500 KB, all sent from the Mumbai data centre. The monthly bandwidth bill has tripled too.

**Why the obvious fix fails.** Faster servers in Mumbai don't help, because the delay is distance: every round trip from Guwahati to Mumbai and back takes time, and a page needs dozens of them. Running full data centres in every city is far too expensive for a tea startup.

**The idea: copies at the edge.** A **CDN** (Content Delivery Network) is a network of servers, called **edge servers**, in many cities around the world. They cache content close to users. The first user in Kolkata to load a samosa photo gets it from Mumbai through the CDN, and the CDN keeps a copy in Kolkata. Every later user in Kolkata gets it from a few kilometres away.

- **Pull CDN:** the edge fetches from your server (the **origin**) the first time a file is requested, then caches it. Easy to set up, and the most common kind.
- **Push CDN:** you upload files to the CDN ahead of time. Useful for large files you know will be popular, such as an app update or a video premiere.

**What CDNs handle well**

- Images, CSS, JavaScript and fonts: anything that's the same for every user.
- Video, which is split into small segments so viewers can stream any part. Large live streams, such as cricket matches, lean heavily on CDNs.
- Public API responses that are the same for everyone, like a city's list of open stalls, cached for a few seconds.
- Protection: because the edge absorbs traffic first, CDNs also soak up attacks that flood a site with traffic (DDoS) and handle TLS close to the user.

**Keeping CDN content fresh.** The same invalidation problem from lesson 2.3 applies, just spread over hundreds of servers. The cleanest trick is versioned file names: `menu-photo-42.a81f.jpg`. A new photo gets a new name, so you can cache every file for a year and never purge anything. For files that keep the same name, set a sensible TTL and use the CDN's purge feature when you must.

**Trade-offs.** CDNs cost money per gigabyte, though usually less than serving everything yourself. They can't cache personal data like "my orders". And debugging gets harder, because a user may be seeing an old copy that you can't see.

**Think about it**

1. ChaiCart's homepage shows the same offers to everyone in a city, plus the user's name in the corner. How would you still cache most of it at the CDN?
2. You updated the app's JavaScript, but half of users still run the old version a day later. What went wrong, and how do versioned file names fix it?
3. A stall owner uploads a new menu photo with the same file name. How long might customers see the old one, and what are your options?
4. When would a push CDN be the better choice over a pull CDN for ChaiCart?

*Hints:* (1) Cache the shared page at the edge and load the personal part with a separate API call. (2) The old file was cached under the same name. A new name means a new cache entry. (3) Up to the TTL. Purge it, or give the photo a new name on every upload. (4) For a big launch video or app update that everyone will download at the same moment.

## 2.5 Databases: indexes, transactions, SQL and NoSQL

**The situation.** Three problems land at once:

1. "My orders" takes 4 seconds to load. The `orders` table has 20 million rows.
2. A bug charged a customer's wallet, but the app crashed before the order was saved. She paid ₹120 for nothing.
3. A new engineer says, "Let's move everything to a NoSQL database, they scale better." Half the team agrees.

**The idea, part 1: indexes.** Without an index, finding one customer's orders means reading all 20 million rows, which is called a **full table scan**. An **index** works like the index at the back of a book: a sorted structure (usually a B-tree) that jumps straight to the matching rows.

```sql
CREATE INDEX idx_orders_user_time ON orders (user_id, created_at DESC);
```

Now "the last 10 orders for user 7" reads about 10 rows instead of 20 million, and 4 seconds becomes a few milliseconds.

Indexes aren't free:

- Every write must also update every index, so each extra index slows inserts and updates.
- They use disk and memory.
- Column order matters. An index on `(user_id, created_at)` helps queries that filter by user, but not queries that only filter by date.

**The idea, part 2: transactions and ACID.** Placing an order touches several things: deduct the wallet, create the order, reduce the stall's stock. These must all happen, or none of them. A **transaction** groups them, and relational databases guarantee **ACID**:

| Letter | Means | ChaiCart example |
| --- | --- | --- |
| Atomicity | All or nothing | The wallet is never charged without an order being saved |
| Consistency | Rules always hold | Stock can never go below zero |
| Isolation | Concurrent transactions don't interfere | Two people can't both buy the last samosa |
| Durability | Once committed, it survives a crash | A confirmed order is still there after a power cut |

**The idea, part 3: SQL vs NoSQL.** These aren't rivals. They're tools shaped for different jobs.

- **Relational (SQL)** databases, such as PostgreSQL and MySQL, store tables with a fixed structure, join them flexibly and give strong ACID guarantees. They're the right default for most business data: users, orders, payments.
- **NoSQL** is a family of databases that give up some of that flexibility in exchange for easier horizontal scale or a better fit for one access pattern:

| Type | Model | Examples | Fits ChaiCart for |
| --- | --- | --- | --- |
| Key-value | key → value | Redis, DynamoDB | Sessions, carts, counters |
| Document | JSON-like documents | MongoDB, Firestore | Stall profiles with varied fields |
| Wide-column | Rows spread across many machines, built for huge write volumes | Cassandra, ScyllaDB | Rider location history, event logs |
| Graph | Nodes and relationships | Neo4j | "Customers who order from the same stalls" |
| Time-series | Values over time | TimescaleDB, InfluxDB | Metrics, sensor data |
| Search | Inverted index (Level 4) | Elasticsearch, OpenSearch | Menu search |

How to choose: start from your **access patterns**, meaning which queries you run, how often, and how much data you have. Then pick the database that makes those queries cheap. Most real systems use several databases side by side, each for what it does best.

**Normalise or denormalise?** Normalising means storing each fact once and joining tables when you read, which is clean and easy to keep correct. Denormalising means copying data, such as storing the stall name inside each order, so reads are faster. The cost is keeping copies in sync. Read-heavy systems usually denormalise their hottest paths.

**Think about it**

1. Your write operations are slow in the database. List at least four things you'd check or change.
2. You add an index, and "my orders" is fast again, but order placement gets 30% slower. Why? Was it worth it?
3. Rider apps send 100,000 location updates a second, and you only ever read the latest one per rider or the last hour of history. Would you store these in PostgreSQL? What would you pick instead, and why?
4. Two customers tap "buy" on the last samosa at the same moment. Walk through how the database makes sure only one succeeds.
5. Your colleague wants to move payments to a document database because "the schema changes often". What would you say?

*Hints:* (1) Too many indexes, long transactions holding locks, many rows updating the same "hot" row, writing one row at a time instead of in batches, slow disks, triggers, and checks for foreign keys or uniqueness. Consider batching, a queue in front of the database (Level 3), or splitting the data (lesson 2.7). (2) Each insert now updates another index. It's usually worth it, because reads vastly outnumber writes. (3) Usually a key-value store for the latest position, plus a wide-column or time-series database for history. (4) Row locks, or an atomic `UPDATE ... SET stock = stock - 1 WHERE stock > 0`. (5) Payments need strong ACID guarantees and audit trails, and a changing schema can be handled with migrations.

## 2.6 Replication and read replicas

**The situation.** At 3 am, the database server's disk fails. The team restores last night's backup, and ChaiCart is down for 2 hours. Six hours of orders are gone, and customers are calling about payments with no matching order. Separately, the monitoring shows that 90% of database queries are reads, and the one machine is struggling to keep up with them.

**Why the obvious fix fails.** More frequent backups shrink the data you lose, but restoring still takes hours, and the database is still one machine doing all the work.

**The idea: keep live copies.** **Replication** means keeping copies of the same data on several machines, updated continuously.

**Primary-replica (also called leader-follower).** The most common setup:

- All writes go to one **primary**.
- The primary records every change in a log and streams it to one or more **replicas**.
- Reads can go to any replica, so read capacity grows with each one you add.
- If the primary dies, a replica is **promoted** to become the new primary. This is called **failover**.

**Synchronous or asynchronous?**

| | Synchronous | Asynchronous |
| --- | --- | --- |
| How | Primary waits for a replica to confirm before saying "saved" | Primary says "saved" at once; replicas catch up shortly after |
| Data loss on failover | None | The last few changes |
| Write speed | Slower | Faster |
| Common choice | One sync replica for safety, others async | Most read replicas |

**The catch: replication lag.** Async replicas can be a fraction of a second, or occasionally minutes, behind. A customer places an order (written to the primary), opens "My orders" (read from a replica), and her order isn't there. She orders again. Ways to give users **read-your-own-writes** behaviour:

- Send a user's reads to the primary for a few seconds after they write.
- Read from the primary for anything the user just changed, such as "my orders" and the wallet.
- Track how far each replica has caught up, and only read from replicas that are up to date.

**Failover is harder than it looks.** If the old primary was only slow, not dead, you can end up with two primaries both accepting writes. This is called **split brain**. Real setups use a coordinator or a voting process to make sure only one primary exists at a time, and they block the old one from accepting writes.

**Other replication styles**

- **Multi-primary:** several nodes, often in different regions, accept writes. It cuts write latency for users far from one region, but two regions can change the same record at the same time, and you need rules to resolve the conflict.
- **Leaderless (quorum):** writes go to several nodes at once, and reads ask several nodes. With N copies, if a write reaches W nodes and a read asks R nodes, and W + R > N, every read overlaps at least one node with the latest write. Cassandra and DynamoDB work this way.

**Think about it**

1. A customer tops up her wallet, refreshes, and sees the old balance. Explain exactly why, and give two fixes.
2. You promote a replica after the primary crashes. Async replication means the last 2 seconds of writes are missing, including 40 orders. What should happen to them?
3. Five read replicas share the read load. A replica falls 10 minutes behind because of a heavy report query. How should the system notice and react?
4. With N = 3 copies, which W and R values give strong reads? What do you give up with W = 3?

*Hints:* (1) Replication lag. Read from the primary after writes, or track replica progress. (2) They may be lost, or recovered from the old primary's logs. This is why payments often use synchronous replication. (3) Monitor lag, and take a lagging replica out of the read pool. Run reports on a dedicated replica. (4) W = 2 with R = 2, or W = 3 with R = 1. With W = 3, any node being down blocks all writes.

## 2.7 Sharding and consistent hashing

**The situation.** Replicas fixed the reads. But every write still goes to one primary, and at the evening peak it's handling 8,000 writes a second, with order events, payments and ratings all landing on one machine. The `orders` table has passed 2 TB, and you're already on the largest machine your cloud provider offers.

**Why the obvious fix fails.** More replicas don't help, because each replica must still apply every write. A bigger machine doesn't exist.

**The idea: split the data itself.** **Partitioning** splits data into pieces. When the pieces live on different machines, each piece is called a **shard**, and each shard is its own smaller database with its own primary and replicas. Each shard now takes only part of the writes.

- **Vertical partitioning** splits by feature: payments in one database, menus in another, ratings in a third. It's easy and often the first step.
- **Horizontal partitioning (sharding)** splits one table's rows across machines: orders for users 1 to 1 million on shard A, and so on.

**Choosing the shard key** is the most important decision, because it's very hard to change later. The **shard key** is the field that decides which shard a row lives on.

| Strategy | How | Good | Risk |
| --- | --- | --- | --- |
| Range | `user_id` 1 to 1M on shard A, 1M to 2M on B | Range queries are easy | New users all land on the newest shard |
| Hash | `hash(user_id) mod N` | Spreads load evenly | Range queries hit every shard |
| Geographic | Shard by city or region | Data sits near its users | Mumbai's shard is 10 times busier than Guwahati's |
| Directory | A lookup table maps each key to a shard | Fully flexible | The lookup table is one more critical system |

**What sharding costs you**

- **Hot shards:** if one key, such as a city during a big festival, gets most of the traffic, its shard melts while others sit idle.
- **Cross-shard queries:** "top 10 stalls across India" must ask every shard and combine the answers.
- **Cross-shard transactions:** moving money between two users on different shards is no longer one simple transaction (Level 3 covers how to handle this).
- **Resharding:** when shards fill up, moving data to new shards without downtime is a project in itself.

Pick a shard key that matches your most common query. For ChaiCart, most queries are "this user's orders", so `user_id` is a natural key. Stall owners' queries ("orders for my stall") then need a second copy of the data, organised by `stall_id`.

**Consistent hashing: adding machines without chaos.** With `hash(key) mod N`, changing N changes almost every result. Going from 4 shards to 5 moves about 80% of all keys, which means a huge data migration or a cache that suddenly misses everything.

**Consistent hashing** fixes this:

1. Picture a circle of hash values, called the ring.
2. Hash each server onto a point on the ring.
3. Hash each key onto the ring too, then walk clockwise to the first server you meet. That server owns the key.
4. Add a server, and it takes over only the keys between it and its neighbour, about 1/N of all keys. Everything else stays put.
5. To avoid uneven gaps, each physical server gets many points on the ring, called **virtual nodes**.

Distributed caches, Cassandra and DynamoDB all use versions of this idea.

**Think about it**

1. You shard orders by `stall_id`. What happens during a promotion when one famous stall gets 50,000 orders in an hour? Would `user_id` be better?
2. With orders sharded by `user_id`, how would you build the "orders for my stall" screen efficiently?
3. Your cache cluster grows from 10 to 11 nodes using `hash mod N`, and the database falls over minutes later. Explain the chain of events.
4. Should you shard before you need to? What are the warning signs that it's time?

*Hints:* (1) One hot shard. `user_id` spreads that load across shards. (2) Keep a second copy organised by `stall_id`, updated from order events (Level 3). (3) Almost every key moved, so nearly every read missed the cache and hit the database. Use consistent hashing. (4) Usually not. The signs: write throughput or data size near one machine's limit, even after caching, replicas and vertical splits.

## 2.8 Storing files: block, file and object storage

**The situation.** ChaiCart now handles lots of files: menu photos from stall owners, ID documents from riders, PDF invoices for corporate customers. Early on they were saved on the app server's local disk. When autoscaling replaced a server, its photos disappeared. Someone then suggested storing images inside the database, and the database tripled in size and slowed to a crawl.

**Why the obvious fixes fail.** A local disk belongs to one machine, and stateless servers (lesson 2.1) can't own files. Databases are built for small structured rows, not millions of 500 KB images, and backups and replication suffer.

**The idea: pick the right kind of storage.**

| Type | What it is | Accessed by | Good for | Not good for |
| --- | --- | --- | --- | --- |
| Block storage | A virtual hard disk attached to one machine | The operating system, as a disk | Databases, anything needing very fast random reads and writes | Sharing between servers |
| File storage | A shared folder many machines can open (network file system) | File paths, like `/shared/reports/` | Legacy apps, shared working files | Huge scale, global access |
| Object storage | A huge flat store of objects, each with a key and metadata | HTTP requests (`PUT`, `GET`) | Photos, videos, backups, logs, data lakes | Editing part of a file, low-latency database work |

Object storage, such as Amazon S3, Google Cloud Storage or Azure Blob Storage, is the usual answer for user files. It's cheap, it scales to practically unlimited size, and providers design it to keep data extremely durable by storing copies across separate locations.

**The standard pattern for ChaiCart's photos**

1. The app asks the API, "I want to upload a photo."
2. The API returns a short-lived **pre-signed URL** that allows exactly one upload to one location.
3. The phone uploads directly to object storage. The photo never passes through your app servers, so they don't spend time or bandwidth on it.
4. The database stores only the object's key, such as `stalls/42/menu/chai.a81f.jpg`.
5. Customers load the photo through the CDN (lesson 2.4).
6. Lifecycle rules move old rider documents to a cheaper "cold" storage tier after 90 days, and delete them when the law allows.

A side note on disks: servers often combine several physical disks with **RAID**, so that losing one disk doesn't lose data. It protects against disk failure, but it's not a backup, because a deleted file is deleted on every disk.

**Think about it**

1. Why is uploading straight from the phone to object storage better than uploading through your API servers? What security checks still need to happen?
2. A stall owner uploads a 12 MB photo straight from their camera. What should happen before customers see it?
3. Rider ID documents are sensitive. How would you store and serve them differently from menu photos?
4. Someone runs a script that deletes every object in the photos bucket. What would have protected you?

*Hints:* (1) It saves app server bandwidth and time. Still check file type and size, and that the user is allowed to upload there. (2) A background job resizes and compresses it into several sizes and checks the content. (3) Keep them in a private bucket, encrypted, with short-lived signed links and access logs, and never on the CDN. (4) Object versioning, deletion protection, tight permissions, and backups in a separate account.

## Level 2 recap: ChaiCart at 1 million users

![At 1 million users, most reads stop at a cache](images/architecture-1m-users.png)

Every box solves a problem from this level. Photos come from the CDN, requests are spread across stateless servers, the cache absorbs repeat reads, and the database is split into shards with replicas. **Exercise:** cover the diagram and redraw it from memory, then write next to each box the lesson that explains why it's there.

---

**Previous:** [Level 1 · Foundations](01-foundations.md) · **Next:** [Level 3 · Distributed systems](03-distributed-systems.md) · © 2026 Tech Builder · [CC BY-NC-ND 4.0](LICENSE)
