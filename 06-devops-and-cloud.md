# 06. DevOps and Cloud
 
Priority: medium-high. Timeline: weeks 9-10.
 
## Why it matters
 
Mid-senior engineers are expected to get their code to production and keep it healthy. You don't need to be a DevOps specialist, but "I can only run it locally" is a weak answer at 5 years.
 
## What to learn
 
### Docker
- [ ] Writing a Dockerfile; multi-stage builds to keep images small
- [ ] Images vs containers, layers and caching
- [ ] docker-compose for app + Postgres + Redis locally
- [ ] Running as a non-root user; env-based configuration
 
### CI/CD (GitHub Actions)
- [ ] Pipeline stages: install, lint, type-check, test, build, deploy
- [ ] Caching dependencies; running tests against a service database
- [ ] Secrets in CI; protecting the main branch
- [ ] Deploy on merge to main; a way to roll back
 
### One cloud, learned properly (AWS is the safest pick)
- [ ] Compute: a container service or a VM (pick one and understand it)
- [ ] Managed Postgres (RDS or equivalent) and backups
- [ ] Object storage (S3), IAM basics (least privilege), VPC and security groups at a conceptual level
- [ ] DNS, TLS certificates, a CDN for the frontend
- [ ] Cost awareness: what is billing you and how to set budget alerts
 
### Observability
- [ ] Structured logs with request IDs
- [ ] Error tracking (Sentry or similar)
- [ ] Basic metrics: latency, error rate, queue depth
- [ ] Health check endpoints and uptime alerts
 
## Practice
 
- [ ] Deploy a "hello world" API to the cloud before touching the real project
- [ ] Break something on purpose (kill the DB connection) and find it in your logs
- [ ] Practice a rollback
 
## Apply it to the project
 
- [ ] Dockerize the app and run the whole stack with one command
- [ ] CI pipeline that blocks merges on failing tests
- [ ] Deployed environment with managed database, TLS and a custom domain
- [ ] Error tracking and an uptime alert wired up
- [ ] README with architecture diagram and deploy instructions
 
## Interview questions to be able to answer
 
1. Walk me through what happens from `git push` to production.
2. How do you handle database migrations during a deploy?
3. How do you manage secrets across environments?
4. Your API latency just doubled. How do you investigate?
5. How would you do a zero-downtime deploy?
 
## Done when
 
A pull request merges, tests pass, the app deploys itself, and you get an alert if it breaks.
 
