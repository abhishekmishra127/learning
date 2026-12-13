# 02. Node.js Backend Architecture

Priority: very high. Timeline: weeks 3-4, then reinforced through every later phase.

## Why it matters

You're pivoting toward Node backend roles. Interviewers at 5 years expect you to design and harden a service, not only write routes.

## What to learn

### API design
- [ ] REST done well: resource naming, status codes, consistent error shape
- [ ] Pagination, filtering, sorting conventions
- [ ] Idempotency keys for POST requests that must not run twice
- [ ] Versioning strategy (URL vs header) and backward compatibility
- [ ] OpenAPI/Swagger documentation

### Structure and code quality
- [ ] Layering: routes/controllers, services, repositories
- [ ] Dependency injection basics, config management (env validation)
- [ ] Input validation with Zod (or similar) at the boundary
- [ ] Centralized error handling and typed errors
- [ ] Structured logging with request IDs

### Auth
- [ ] Sessions vs JWT: trade-offs, when each fits
- [ ] Access + refresh tokens, rotation, revocation
- [ ] Password hashing (argon2 or bcrypt), never roll your own
- [ ] OAuth 2.0 / OIDC flow at a conceptual level (login with Google)
- [ ] Role-based access control (RBAC), per-resource authorization checks

### Reliability
- [ ] Rate limiting (per IP and per user)
- [ ] Caching with Redis: cache-aside pattern, TTLs, invalidation
- [ ] Background jobs and queues (BullMQ or similar): retries, backoff, dead-letter handling
- [ ] Graceful shutdown, health checks
- [ ] Timeouts and retries on outbound calls

### Node internals (interview staples)
- [ ] Event loop phases, microtasks vs macrotasks
- [ ] Blocking the loop: what causes it and how to avoid it
- [ ] Streams and backpressure, worker threads vs child processes
- [ ] Memory leaks: common causes and how to find them

## Practice

- [ ] Build the same endpoint three times: naive, validated, and hardened. Compare.
- [ ] Load test one endpoint (autocannon or k6) before and after adding Redis caching.
- [ ] Write a job that fails twice then succeeds; verify retry/backoff behavior.

## Apply it to the project

- [ ] Auth with refresh-token rotation and RBAC (admin vs staff vs client)
- [ ] Zod validation on every endpoint, one error format everywhere
- [ ] Redis cache for expensive reads
- [ ] BullMQ job for deadline reminder emails with retries
- [ ] Rate limiting on login and public endpoints

## Interview questions to be able to answer

1. Explain the Node event loop. What blocks it?
2. JWT vs server sessions: which would you pick for this app and why?
3. How do you handle a job that must run exactly once?
4. Design cache invalidation for a frequently updated record.
5. How do you shut down a Node service without dropping requests?
6. How would you stop a user from brute-forcing login?

## Done when

Someone can attack your API with bad input, bad tokens and bursts of traffic, and it responds with clean errors instead of falling over.
