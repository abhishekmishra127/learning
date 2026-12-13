# 05. Testing and Security
 
Priority: high, and cheap to stand out with. Timeline: testing in week 4, security in week 11, habits throughout.
 
## Why it matters
 
Many candidates show features; few show that those features are tested and safe. This is a differentiator at mid-senior level, and it matters more when AI writes more of the code.
 
## Testing
 
### What to learn
- [ ] Test pyramid: unit vs integration vs end-to-end, and where the value actually is
- [ ] Integration tests against a REAL test database (not mocks of the DB)
- [ ] Test setup: transactions or truncation between tests, factories/fixtures
- [ ] Mocking only at boundaries (email, payment, third-party APIs)
- [ ] Testing async jobs and queues
- [ ] Frontend testing: component tests (React Testing Library), a few Playwright end-to-end flows
- [ ] Coverage as a signal, not a goal
 
### Apply it to the project
- [ ] Integration tests for auth, a core CRUD flow and the reminder job
- [ ] Tests run in CI on every pull request
- [ ] One regression test written for every bug you fix
 
## Security
 
### What to learn (OWASP-style checklist)
- [ ] Injection: SQL injection (parameterized queries), command injection
- [ ] Broken authentication and session handling
- [ ] Broken access control: IDOR (checking that user A can't read user B's record by changing an ID)
- [ ] XSS and CSRF: how they work and how frameworks help or hurt
- [ ] Secrets management: env vars, never commit keys, rotate if leaked
- [ ] Dependency risk: audit packages, lock files, minimal dependencies
- [ ] Security headers, CORS configured deliberately
- [ ] Logging without leaking secrets or personal data
- [ ] Data protection basics: encryption in transit and at rest; GDPR basics if targeting Europe
 
### Apply it to the project
- [ ] Walk through the OWASP top list against your own app and note each finding
- [ ] Write tests that try to access another tenant's data
- [ ] Add rate limiting and lockouts on login
- [ ] Run a dependency audit and fix or document what remains
 
## Interview questions to be able to answer
 
1. Unit vs integration tests: what do you rely on and why?
2. How do you test code that talks to a database?
3. What is an IDOR and how did you prevent it?
4. How do you store passwords and secrets?
5. How would you review AI-generated code for security problems?
 
## Done when
 
Your repo has a green CI test run, a tenant-isolation test, and a written security checklist with every item either fixed or consciously accepted.
 
