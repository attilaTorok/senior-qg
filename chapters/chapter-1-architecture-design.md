# Chapter 1: Software Architecture & Design
**Status:** Not ready (Attempt 1 failed, score 4.3 / 10)
**Next step:** Study the links below, then retake with the light question set.
Acronyms used in this file:
- **LOC**: Lines Of Code
- **ADR**: Architecture Decision Record (a short document recording a design decision and why it was made)
- **ORM**: Object-Relational Mapper (maps database rows to code objects)
- **HTTP**: HyperText Transfer Protocol
- **API**: Application Programming Interface
- **SLO**: Service Level Objective (a target such as 99.9% availability)
- **ACID**: Atomicity, Consistency, Isolation, Durability (transaction guarantees)
- **AZ**: Availability Zone (an isolated data center inside a cloud region)
- **2PC**: Two-Phase Commit (a distributed transaction protocol)
---
## Attempt 1
### Questions and Your Grades
| # | Topic | Your grade | Your answer (summary) |
|---|-------|-----------|-----------------------|
| Q1 | Monolith vs. microservices | 6/10 | Modular monolith, map code and DB first, define boundaries |
| Q2 | Consistency across order and payment | 5/10 | Order in PENDING state, payment updates it, orchestration |
| Q3 | Conflicting requirements (inventory) | 6/10 | Hourly sync creates a stale window, need reservation and locking |
| Q4 | Multi-region rate limiting | 4/10 | Global bucket is accurate but slower, per-instance is fast but loses the global limit |
| Q5 | Notification platform for parallel teams | 6/10 | Define contracts (schema and interfaces) first, teams stay autonomous |
| Q6 | Pattern selection | 2/10 | Named Maven, properties-driven code, and "correct indexes" (not patterns) |
| Q7 | Cost vs. SLO | 0/10 | Not answered |
| Q8 | Synchronous fan-out | 6/10 | Timeouts, circuit breakers, bulkheads, sync vs. async split |
| Q9 | Dependency inversion migration | 7/10 | Characterization tests first, then mappers and orchestration services |
| Q10 | Multi-tenancy | 1/10 | Thought it meant one tenant with many users |
**Average: 4.3 / 10** (sum 43 / 100)
### Model Answers
**Q1. Monolith vs. microservices.**
Choose a **modular monolith**: one deployable with strict module boundaries. Extract a service only when there is a concrete reason, such as independent scaling, a different deployment cadence, or a separate team owning it. Before any feature work, map the code modules and the database tables each module owns, then decide per feature whether it extends an existing module or needs a new one. Record the decision in an ADR. Missing from your answer: the extraction criteria.
**Q2. Consistency across order and payment.**
- **Saga**: a sequence of local transactions, each with a compensating action (e.g., refund, cancel) if a later step fails. An **orchestrated saga** has one coordinator that drives the steps. A **choreographed saga** has services react to each other's events.
- **2PC**: a coordinator locks resources in all participants, then commits or aborts. Blocks under failure and scales poorly, so it is rarely used across services.
- **Transactional outbox**: write the business change and an "event to publish" row in the same local DB transaction. A relay publishes the row afterwards. This avoids the "saved but event lost" problem.
  Your PENDING order idea is correct. Add: **idempotency keys** (repeated payment callbacks must not charge twice) and a **timeout** that cancels orders stuck in PENDING.
  **Q3. Conflicting requirements.**
  The conflicts are:
1. **Freshness**: an hourly sync means stock can be stale, causing overselling.
2. **Exactly-once effects**: retries can decrement stock twice.
   Fix: create a **reservation** with an atomic conditional update, e.g. `UPDATE stock SET qty = qty - :n WHERE sku = :sku AND qty >= :n`, guarded by an idempotency key. Update inventory from events in near real time. Keep the hourly job as a **reconciliation** safety net. A lock alone does not solve cross-system conflicts and reduces throughput.
   **Q4. Multi-region rate limiting.**
- **Algorithms**: token bucket (allows bursts, refills at a steady rate) vs. sliding window (smoother counting).
- **Central store** (e.g., Redis in one region): accurate globally, but adds cross-region latency to every request.
- **Local per-instance limits**: fast, but the effective global limit becomes roughly N × the per-instance limit.
- **Hybrid**: split a regional quota per region and sync counters asynchronously.
- **Partition behavior**: decide **fail-open** (allow traffic, protects availability) or **fail-closed** (block traffic, protects backends), per endpoint.
  **Q5. Notification platform for parallel teams.**
  Contracts-first is correct. Define the message schema, event names, versioning rules, delivery status events, and idempotency keys before work starts. Contracts reduce integration pain but do not remove it. You still need to handle ordering, duplicates, provider-specific failures (an SMS vendor rejecting a number), and backwards compatibility when a schema changes.
  **Q6. Pattern selection.**
  | Scenario | Pattern | Rejected alternative and why |
  |----------|---------|------------------------------|
  | CLI tool that loads plugins | **Plugin registry** with a **Strategy** interface | Hard-coded if/else: every new plugin changes core code |
  | Runtime switching between payment providers | **Strategy** (selected by config or factory) | Subclassing per provider: couples provider logic to the flow |
  | Multi-step onboarding with compensating actions | **Saga** (orchestrated) | Single big transaction: spans external systems, cannot roll back |
  | Read-heavy product catalog | **Cache-aside** and/or read replicas (optionally CQRS, Command Query Responsibility Segregation) | Scaling only the primary database: expensive and a single bottleneck |
  **Q7. Cost vs. SLO.**
- **99.9% availability** allows about **43 minutes of downtime per 30-day month** (0.1% × 43,200 minutes).
- **Cost drivers**: managed broker, read replicas, multi-AZ deployment, and cross-AZ data transfer.
- **Where to cut without breaking the SLO**: remove replicas if read load does not need them, right-size instances, shut down non-production environments outside working hours, and use reserved or savings-plan pricing for steady load.
- **Keep**: multi-AZ for the critical path, since a single-AZ failure would consume the error budget.
  **Q8. Synchronous fan-out.**
- **Failure modes**: total latency adds up, one slow service slows the whole request, and threads or connections pile up (cascading failure).
- **Redesign**:
    - Timeouts on every call, plus an overall deadline budget for the request.
    - Retries only for **idempotent** operations, with exponential backoff and **jitter** (random delay), and a **retry budget** to prevent retry storms.
    - **Circuit breaker** with states Closed, Open, and Half-Open.
    - **Bulkhead**: separate thread or connection pools per downstream service.
- **Sync vs. async**: keep sync only where the response needs the result. Make notifications, analytics, and similar side effects asynchronous via events or a queue. Independent calls can run in parallel and be awaited together.
  **Q9. Dependency inversion migration.**
- "Domain" means the business logic and rules, not just data classes. Domain code should not know about the ORM or HTTP client.
- **Ports and adapters** (Hexagonal architecture): the domain defines interfaces (ports), and adapters implement them for the ORM, HTTP, etc.
- **Characterization tests** first, to capture current behavior whatever the implementation.
- **Strangler fig** and **branch by abstraction**: introduce the new seam, move one call at a time behind it, and keep the system releasable after each step.
  **Q10. Multi-tenancy.**
  A **tenant** is a customer organization. Multi-tenancy means one system serves many tenants with isolated data.
  | Model | Isolation | Migrations | Noisy neighbors | Backups | Cost |
  |-------|-----------|-----------|-----------------|---------|------|
  | Shared schema (`tenant_id` column) | Weakest, leak risk | One migration | High risk | One backup, per-tenant restore is hard | Lowest |
  | Schema per tenant | Medium | N migrations | Medium | Per-schema possible | Medium |
  | Database per tenant | Strongest | N migrations, automate it | Lowest | Per-tenant backups | Highest |
  For 50 enterprise customers with compliance requirements, a **database per tenant** (or a hybrid where large or regulated tenants get their own database) is the usual defensible choice. Justify it with compliance and per-tenant restore needs.
---
## Study Links
- Modular monolith: https://www.kamilgrzybek.com/blog/posts/modular-monolith-primer
- Architecture Decision Records: https://adr.github.io/
- Strangler Fig: https://martinfowler.com/bliki/StranglerFigApplication.html
- Transactional outbox: https://microservices.io/patterns/data/transactional-outbox.html
- Saga: https://microservices.io/patterns/data/saga.html
- Timeouts, retries, backoff, jitter: https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/
- Circuit breaker: https://martinfowler.com/bliki/CircuitBreaker.html
- Bulkhead: https://learn.microsoft.com/en-us/azure/architecture/patterns/bulkhead
- Hexagonal architecture: https://alistair.cockburn.us/hexagonal-architecture/
- Rate limiting: https://www.cloudflare.com/learning/bots/what-is-rate-limiting/
- Multi-tenancy patterns: https://learn.microsoft.com/en-us/azure/azure-sql/database/saas-tenancy-app-design-patterns
- SLOs and error budgets: https://sre.google/sre-book/service-level-objectives/
- Book: *Designing Data-Intensive Applications* (Martin Kleppmann), chapters on replication, transactions, and distributed systems
---
## Attempt Log
| Attempt | Date | Score | Result |
|---------|------|-------|--------|
| 1 | 2026-11-12 | 4.3 / 10 | Not ready |
| 2 | (pending) | | |