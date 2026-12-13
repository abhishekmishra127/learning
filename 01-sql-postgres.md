# 01. SQL and Postgres
 
Priority: highest. Timeline: weeks 1-2, then ongoing practice (30 min a few times a week).
 
## Why it matters
 
Backend interviews, especially in Europe, test SQL hard. Mongo alone won't carry you. Most real performance problems are database problems.
 
## What to learn
 
### Fundamentals
- [ ] SELECT, WHERE, GROUP BY, HAVING, ORDER BY, LIMIT/OFFSET
- [ ] INNER, LEFT, RIGHT, FULL joins and when each is wrong
- [ ] Subqueries vs CTEs (`WITH`), recursive CTEs
- [ ] Window functions: `ROW_NUMBER`, `RANK`, `LAG/LEAD`, running totals, `PARTITION BY`
- [ ] Aggregations with `FILTER`, `COALESCE`, `CASE`
 
### Schema design
- [ ] Normalization (1NF-3NF) and when to denormalize on purpose
- [ ] Primary keys (serial vs UUID trade-offs), foreign keys, unique and check constraints
- [ ] One-to-many, many-to-many (join tables), soft deletes
- [ ] Data types: `timestamptz`, `numeric` for money, `jsonb` and when to use it
 
### Performance
- [ ] Indexes: B-tree, composite (column order matters), partial, covering
- [ ] Reading `EXPLAIN` and `EXPLAIN ANALYZE`: seq scan vs index scan, cost, rows estimates
- [ ] The N+1 query problem and how ORMs cause it
- [ ] Pagination: offset vs keyset (cursor) pagination
- [ ] Connection pooling (pg pool, PgBouncer)
 
### Transactions and correctness
- [ ] ACID in plain words
- [ ] Isolation levels (read committed, repeatable read, serializable) and anomalies
- [ ] Locks, `SELECT ... FOR UPDATE`, deadlocks
- [ ] Idempotent writes and upserts (`ON CONFLICT`)
 
### Migrations
- [ ] Writing and ordering migrations; zero-downtime changes (add column, backfill, then constrain)
- [ ] Rollback strategy
 
## Practice
 
- [ ] Solve about 30 SQL problems (joins, windows, aggregations, dedupe, top-N per group). Use any free SQL practice site.
- [ ] Take one slow query, make it fast, and write down before/after timings.
- [ ] Deliberately create an N+1 in your ORM code, then fix it.
 
## Apply it to the project
 
- [ ] Model the core entities in Postgres (clients, filings, deadlines, reminders, users)
- [ ] Add indexes for your real queries and prove each one with `EXPLAIN ANALYZE`
- [ ] Write migrations, including one that backfills data safely
- [ ] Use a transaction for any multi-step write (for example create filing + schedule reminders)
 
## Interview questions to be able to answer
 
1. When would an index not be used?
2. What does a composite index (a, b) help with, and what doesn't it?
3. Explain a deadlock and how to prevent it.
4. Offset vs keyset pagination: trade-offs?
5. How would you add a NOT NULL column to a 100M-row table without downtime?
6. Write: top 3 orders per customer, using a window function.
 
## Done when
 
You can read a query plan out loud, justify every index in your project, and solve a medium window-function problem without looking anything up.
 
