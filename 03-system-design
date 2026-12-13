# 03. System Design

Priority: high. Timeline: dedicated study in week 8, but start light reading in week 1 and keep a weekly 1-2 hour slot.

## Why it matters

At 5 years, interviews expect you to reason about trade-offs, not only code. This is also the skill AI tools can't replace for you.

## What to learn

### Building blocks
- [ ] Load balancers, reverse proxies, CDNs
- [ ] Caching layers (client, CDN, application, database) and invalidation
- [ ] Databases: SQL vs NoSQL, replication, read replicas, sharding at a conceptual level
- [ ] Queues and streams (when async beats sync)
- [ ] Object storage, search (full-text vs dedicated search engine)
- [ ] Rate limiting algorithms (token bucket, sliding window)

### Concepts
- [ ] Latency vs throughput; capacity estimation (back-of-envelope math)
- [ ] CAP theorem and eventual consistency in practical terms
- [ ] Monolith vs microservices: why most products should start as a monolith
- [ ] Idempotency, retries, exactly-once vs at-least-once
- [ ] Failure modes: what breaks first and how you'd notice

### A repeatable framework (use it every time)
1. Clarify requirements (functional and non-functional)
2. Estimate scale (users, requests/sec, storage)
3. Sketch the API and data model
4. Draw the high-level design
5. Deep-dive on the hardest 1-2 parts
6. Discuss bottlenecks, failures and trade-offs

## Designs to practice (one every 2-3 days, 30-40 min out loud)

- [ ] URL shortener
- [ ] Rate limiter
- [ ] Notification / reminder system (directly relevant to your project)
- [ ] Chat application
- [ ] News feed
- [ ] File upload and processing pipeline
- [ ] Multi-tenant SaaS (CA firms as tenants)

## Reading (selective, not cover to cover)

- *Designing Data-Intensive Applications*: replication, partitioning, transactions chapters
- Engineering blogs from companies at scale: read how they actually solved one problem

## Apply it to the project

- [ ] Write a one-page architecture doc for your project: components, data flow, trade-offs
- [ ] Write down: "What breaks at 10x users? At 100x?" and your answer
- [ ] Decide and document multi-tenancy approach (shared schema with tenant_id vs separate schemas)

## Interview questions to be able to answer

1. Design a reminder system that never misses a deadline.
2. Where would you add a cache, and what could go wrong?
3. Why not microservices for this product?
4. How would you make writes safe if a request is retried?
5. What's your plan if the primary database goes down?

## Done when

You can fill a 40-minute whiteboard slot with a clear structure, state trade-offs without being prompted, and say "it depends" followed by the actual dependencies.
