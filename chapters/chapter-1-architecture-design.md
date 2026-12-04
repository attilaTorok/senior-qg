# Chapter 1: Software Architecture & Design
**Status:** Not ready (Attempt 1 failed, score 4.3 / 10)
**Next step:** Study the distilled notes and links below, then retake with a hard Senior-level assessment.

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
- **OCP**: Open/Closed Principle (software entities should be open for extension, closed for modification)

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
- **Local per-instance limits**: fast, but the effective global limit becomes roughly $N \times \text{the per-instance limit}$.
- **Hybrid**: split a regional quota per region and sync counters asynchronously.
- **Partition behavior**: decide **fail-open** (allow traffic, protects availability) or **fail-closed** (block traffic, protects backends), per endpoint.

**Q5. Notification platform for parallel teams.**
Contracts-first is correct. Define the message schema, event names, versioning rules, delivery status events, and idempotency keys before work starts. Contracts reduce integration pain but do not remove it. You still need to handle ordering, duplicates, provider-specific failures (an SMS vendor rejecting a number), and backwards compatibility when a schema changes.

**Q6. Pattern selection.**
| Scenario | Pattern | Rejected alternative and why |
|----------|---------|------------------------------|
| CLI tool that loads plugins | **Plugin registry** with a **Strategy** interface | Hard-coded if/else: every new plugin changes core code (violates OCP) |
| Runtime switching between payment providers | **Strategy** (selected by config or factory) | Subclassing per provider: couples provider logic to the flow |
| Multi-step onboarding with compensating actions | **Saga** (orchestrated) | Single big transaction: spans external systems, cannot roll back |
| Read-heavy product catalog | **Cache-aside** and/or read replicas (optionally CQRS, Command Query Responsibility Segregation) | Scaling only the primary database: expensive and a single bottleneck |

**Q7. Cost vs. SLO.**
- **99.9% availability** allows about **43 minutes of downtime per 30-day month** ($0.1\% \times 43,200\text{ minutes}$). Exceeding this breaches the SLO.
- **Cost drivers**: managed broker, read replicas, multi-AZ deployment, and cross-AZ data transfer.
- **Where to cut without breaking the SLO**: remove replicas if read load does not need them, right-size instances, shut down non-production environments outside working hours, and use reserved or savings-plan pricing for steady load.
- **Keep**: multi-AZ for the critical path, since a single-AZ failure would consume the error budget.

**Q8. Synchronous fan-out.**
- **Failure modes**: total latency adds up, one slow service slows the whole request, and threads or connections pile up (cascading failure).
- **Redesign**:
    - Timeouts on every call, plus an overall deadline budget for the request.
    - Retries only for **idempotent** operations, with exponential backoff and **jitter** (random delay), and a **retry budget** to prevent retry storms.
    - **Circuit breaker** with states **Closed** (normal), **Open** (failing fast), and **Half-Open** (probing recovery).
    - **Bulkhead**: separate thread or connection pools per downstream service.
- **Sync vs. async**: keep sync only where the response needs the result. Make notifications, analytics, and similar side effects asynchronous via events or a queue. Independent calls can run in parallel and be awaited together.

**Q9. Dependency inversion migration.**
- "Domain" means the business logic and rules, not just data classes. Domain code should not know about the ORM or HTTP client.
- **Ports and adapters** (Hexagonal architecture): the domain defines interfaces (ports), and adapters implement them for the ORM, HTTP, etc.
- **Characterization tests** first, to capture current behavior whatever the implementation.
- **Strangler fig** and **branch by abstraction**: introduce the new seam, move one call at a time behind it, and keep the system releasable after each step.

**Q10. Multi-tenancy.**
A **tenant** is a customer organization (B2B client), not an individual user. Multi-tenancy means one system serves many tenants with isolated data.
| Model | Isolation | Migrations | Noisy neighbors | Backups | Cost |
|-------|-----------|-----------|-----------------|---------|------|
| Shared schema (`tenant_id` column) | Weakest, leak risk | One migration | High risk | One backup, per-tenant restore is hard | Lowest |
| Schema per tenant | Medium | N migrations | Medium | Per-schema possible | Medium |
| Database per tenant | Strongest | N migrations, automate it | Lowest | Per-tenant backups | Highest |

For 50 enterprise customers with compliance requirements, a **database per tenant** (or a hybrid where large or regulated tenants get their own database) is the usual defensible choice. Justify it with compliance, per-tenant restore needs, and automated migration pipelines.

---

## Distilled Study Notes (Exam Cheat Sheet)

### 1. Modular Monolith & ADRs
- **Default Architecture:** Start with a **modular monolith**—a single deployable unit divided into strict domain modules. Each module owns its code and its database tables (no cross-module SQL joins; communicate via in-process interfaces or domain events).
- **Microservice Extraction Criteria:** Split a module out only when justified by concrete operational friction:
    1. **Independent scaling:** Uneven compute/memory spikes (e.g., heavy Monday analytics impacting checkout).
    2. **Deployment cadence:** Teams need independent release cycles without coordinating monolith deployments.
    3. **Team autonomy:** Clear ownership across separate teams.
- **Extraction Consequences (ADRs):** Record decisions using **Context $\rightarrow$ Decision $\rightarrow$ Consequences**. Splitting a service introduces network latency, separate CI/CD and infrastructure overhead, and data decoupling (replacing SQL joins with event-fed read models).

### 2. Hexagonal Architecture & Strangler Fig
- **Ports & Adapters:** Keep core business rules (**Domain**) completely decoupled from frameworks, databases, and external APIs. Dependencies point **inward**:
    - **Ports:** Narrow, domain-owned interfaces (following Interface Segregation) defining what the domain needs (e.g., `OrderRepository`, `PaymentGateway`).
    - **Adapters:** Infrastructure implementations plugged into those ports (e.g., `PostgresOrderAdapter`, `StripeAdapter`).
- **Safe Legacy Migration Workflow:**
    1. **Characterization Tests:** Write black-box tests around existing behavior first so regressions are caught immediately.
    2. **Branch by Abstraction:** Wrap the legacy component behind a seam/interface without changing behavior.
    3. **Strangler Fig:** Implement clean adapters behind the seam, migrate call sites incrementally, verify green tests at every step, and delete the legacy adapter once traffic reaches zero.

### 3. Transactional Outbox & Saga
- **The Dual-Write Problem:** Saving to a database and immediately publishing to a message broker (e.g., Kafka) without coordination risks partial failure if the process crashes between the two calls.
- **Two-Phase Commit (2PC):** Locks resources across distributed nodes to guarantee atomic commits. Blocks under failure and scales poorly—avoid across microservices.
- **Transactional Outbox:** Persist the business entity and an `outbox` event record within **one local ACID transaction**. A background relay polls/tails the outbox table and publishes to the broker. Because relays guarantee *at-least-once* delivery, consumers must use **idempotency keys** to ignore duplicate messages.
- **Saga Pattern:** Manages multi-step distributed workflows via local transactions paired with **compensating actions** (e.g., refunding payment, releasing stock) if a downstream step fails:
    - **Orchestrated:** A central coordinator directs steps and triggers rollbacks on failure (easier to trace complex flows).
    - **Choreographed:** Services react independently to domain events (looser coupling, harder to debug end-to-end).

### 4. The Resilience Stack
- **Timeouts & Deadline Budgets:** Enforce strict timeouts on every external call inside an overall request deadline so slow dependencies cannot exhaust server threads.
- **Retries with Exponential Backoff & Jitter:** Retry *only* **idempotent** operations. Add **jitter** (random delay) to exponential backoff to prevent a **thundering herd / retry storm** where synchronized retries crush a recovering service. Cap total retry traffic with a **retry budget**.
- **Circuit Breaker:**
    - **Closed:** Normal operation; requests pass through while failure rates are monitored.
    - **Open:** Failure threshold breached; requests fail fast immediately without calling the broken dependency.
    - **Half-Open:** After a cooldown timer, a limited number of probe requests test whether the dependency has recovered.
- **Bulkhead:** Partition thread pools or connection pools per downstream dependency so a slowdown in a non-critical service (e.g., Recommendations) cannot starve critical paths (e.g., Checkout).
- **Sync vs. Async Split:** Execute independent required calls in parallel; offload non-blocking side effects (analytics, emails) to asynchronous queues/events.

### 5. Multi-Region Rate Limiting
- **Algorithms:**
    - **Token Bucket:** Allows short traffic bursts up to bucket capacity while enforcing a steady long-term refill rate.
    - **Sliding Window:** Smooths request counting across rolling time windows, avoiding boundary spikes seen in fixed windows.
- **State Placement Trade-offs:**
    - **Central Store (e.g., Redis):** Globally accurate limits, but adds cross-region network latency and a central dependency.
    - **Local Per-Instance:** Zero network latency, but effective global limit becomes roughly $N \times \text{instance limit}$.
    - **Hybrid:** Allocate regional quotas and synchronize counters asynchronously.
- **Partition Failure Mode (Per Endpoint):**
    - **Fail-Closed:** Reject requests when the limiter is unreachable (use for security-sensitive endpoints like `/login` to block credential stuffing).
    - **Fail-Open:** Allow requests through when the limiter fails (use for high-availability public endpoints like a product catalog).

### 6. Multi-Tenancy & SLO Error Budgets
- **SLO & Error Budget Math:** A **99.9% monthly SLO** permits **0.1% downtime** ($\approx 43.2\text{ minutes}$ per 30-day month). Dropping below 99.9% availability breaches the SLO.
- **Cost Optimization vs. Reliability:** Cut waste that does not threaten the error budget (remove underutilized read replicas, right-size instances, schedule non-prod shutdowns, use reserved capacity). Preserve **Multi-AZ** on critical paths because a single AZ outage will burn the entire monthly budget.
- **Multi-Tenancy Models:**
    - **Shared Schema (`tenant_id`):** Lowest cost and single migration, but carries cross-tenant data leak risk and noisy-neighbor contention.
    - **Schema per Tenant:** Logical separation inside one database; moderate isolation and migration effort.
    - **Database per Tenant:** Strongest isolation, independent per-tenant backup/restore, and regulatory compliance for enterprise clients; requires automated schema migration tooling across all databases (or a hybrid tiering model).

### 7. Distributed Data & Concurrency
- **Near Real-Time Events + Reconciliation:** Batch syncs (e.g., hourly inventory jobs) create stale read windows that cause overselling. Drive state updates via near real-time events and keep the batch job strictly as a **reconciliation** safety net.
- **Atomic Conditional Updates:** Avoid distributed locks across services. Enforce invariants inside the database engine using atomic conditional writes:
  ```sql
  UPDATE stock SET qty = qty - :n WHERE sku = :sku AND qty >= :n;
  ```
  If `0` rows are updated, reject the order cleanly as out-of-stock.
- **Transactional Idempotency:** Store the client's **idempotency key** and execute the business write inside the **same local ACID transaction** so retried requests return the original response without double-charging or double-decrementing inventory.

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
