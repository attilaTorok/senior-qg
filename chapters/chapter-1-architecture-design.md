# Chapter 1: Software Architecture & Design

**Status:** Ready (Attempt 2 passed, score 7.1 / 10)
**Next step:** Move on to Chapter 2: Coding Craft.

Acronyms used in this file:

* **LOC**: Lines Of Code
* **ADR**: Architecture Decision Record (a short document recording a design decision and why it was made)
* **ORM**: Object-Relational Mapper (maps database rows to code objects)
* **HTTP**: HyperText Transfer Protocol
* **API**: Application Programming Interface
* **SLO**: Service Level Objective (a target such as 99.9% availability)
* **ACID**: Atomicity, Consistency, Isolation, Durability (transaction guarantees)
* **AZ**: Availability Zone (an isolated data center inside a cloud region)
* **2PC**: Two-Phase Commit (a distributed transaction protocol)
* **OCP**: Open/Closed Principle (software entities should be open for extension, closed for modification)

---

## Attempt 2

### Questions and Your Grades

| # | Topic | Your grade | Summary |
| --- | --- | --- | --- |
| Q1 | Monolith vs. microservices & ADRs | 8.5/10 | Nailed extraction criteria, own DB, and ADR sections; prefer async event feeds over sync calls back to monolith |
| Q2 | Distributed consistency | 5.5/10 | Got idempotency keys right, missed Transactional Outbox + background relay mechanics |
| Q3 | Conflicting requirements | 7.5/10 | Caught freshness conflict, atomic conditional update, and reconciliation; missed retry/idempotency conflict |
| Q4 | Multi-region rate limiting | 7.5/10 | Strong on central vs. local and fail-closed vs. fail-open; missed naming an algorithm (Token Bucket / Sliding Window) |
| Q5 | Contracts & parallel teams | 5.5/10 | Covered API contracts and error codes, missed event-driven rules (schema versioning, idempotency, ordering) |
| Q6 | Pattern selection | 5.0/10 | Named Strategy and Saga, missed Cache-aside and why naive alternatives fail |
| Q7 | Cost vs. SLO | 6.0/10 | Right on Multi-AZ and staging shutdown, confused idle read replicas with Multi-AZ failover |
| Q8 | Resilience stack | 7.5/10 | Great on Circuit Breaker, Bulkhead, and Jitter; missed timeouts and moving Marketing-Tracker to async |
| Q9 | Legacy migration | 9.5/10 | Complete walkthrough: characterization tests, Ports & Adapters, Strangler Fig swap, and cleanup |
| Q10 | Multi-tenancy | 8.5/10 | Accurate comparison and trade-offs; add automated migration pipelines (e.g., Flyway) |

**Average: 7.1 / 10** (sum 71 / 100)

### Full Questions, Your Answers, and Model Answers

#### Q1. Monolith vs. Microservices & ADRs
* **Question:** Your logistics modular monolith has a Route-Optimization module whose heavy graph calculations spike CPU and require weekly algorithm releases, while the rest of the app deploys monthly. Would you extract it, how do you handle its database access, and what three sections go into the ADR?
* **Your Answer:** I would. The reason is it needs a different utilization than the rest of the application, also doing spikes hinders the performance of the other modules and it can be deployed alone, while the whole application can stick for the monthly deployment. It adds an infra overhead. It would have its own database and for the calculations it could read its database or call the existing application to require data. It's decided if the calculation module database is updated by the application itself or not. In the ADR context of it would go alongside with the decision and the consequences. Context would have what it is about and how does it handle the communication between the microservice and the existing application, decision is why did we extract it into a microservice, consequences would have the tradeoffs.
* **Full Correct Answer:** Yes, extract it—it meets two concrete extraction criteria: **independent scaling** (CPU-heavy spikes isolated from core traffic) and **independent deployment cadence** (weekly vs. monthly releases). Give the extracted service **its own private database** (never share tables with the monolith). Instead of synchronous calls back to the monolith during heavy calculations, feed it the required route data asynchronously via **domain events** so it maintains a local read-optimized replica. Document the choice in an ADR with three sections: **Context** (problem, scaling/release constraints), **Decision** (extracting Route-Optimization with event-fed local storage), and **Consequences** (added infrastructure/CI/CD overhead, network latency, and eventual consistency).

#### Q2. Distributed Consistency
* **Question:** A Ride-Booking service saves a `REQUESTED` trip in PostgreSQL and publishes a `TripRequested` event to Kafka. A crash between the DB commit and Kafka publish currently drops trips, and network retries occasionally dispatch two drivers. How do you guarantee reliable event publishing and prevent duplicate dispatches without 2PC?
* **Your Answer:** The db commit and the kafka publish would be in one transaction, both fails or both succeeds never just one. With an idempotency key and status not to run the same twice and to see if something is not done and has to be done again.
* **Full Correct Answer:** Because PostgreSQL and Kafka cannot share a direct atomic transaction without 2PC, use the **Transactional Outbox** pattern:
    1. Write the `REQUESTED` trip record **and** an `outbox` event row inside **one local PostgreSQL ACID transaction** (either both commit or both roll back).
    2. A separate **background relay** (polling or log-tailing via CDC) reads unpublished rows from the outbox table and publishes them to Kafka, marking them as sent.
    3. Because the relay guarantees *at-least-once* delivery and networks can retry, attach a unique **idempotency key** (`trip_id` / request ID) to the event and enforce idempotency in the Driver-Dispatch consumer (storing processed keys in the same local transaction as driver assignment) so duplicate messages never dispatch two drivers.

#### Q3. Conflicting Requirements
* **Question:** A flash-sale ticketing platform promises zero overselling of 500 VIP seats while syncing partner seat allotments via a batch job every 30 minutes. Identify the two core conflicts in these requirements and redesign the write path and batch job roles to resolve them.
* **Your Answer:** The batch job runs 30 minutes interval and we must not allow overselling. It's contradicting because in that interval the overselling is not guaranteed. On selling a seat the database have to be updated with quantity check, so if there is no more seat (or not enough) it's not possible, also then other requests instantly see the change. The batch job can remain as a fallback.
* **Full Correct Answer:** The two conflicts are:
    1. **Freshness vs. Zero Overselling:** A 30-minute batch interval leaves a massive stale window where multiple channels can sell the same seats.
    2. **Exactly-Once Reservation vs. Network Retries:** Retried purchase requests can double-decrement inventory if not deduplicated.
    * **Redesign:** Drive inventory updates in near real time via events/APIs, and guard the write path with an **atomic conditional update** (`UPDATE seats SET available = available - :n WHERE event_id = :id AND available >= :n`) paired with a transactional **idempotency key**. If `0` rows are updated, reject immediately as sold out. Demote the 30-minute batch job to a **reconciliation** safety net that audits and corrects drift.

#### Q4. Multi-Region Rate Limiting
* **Question:** You run an API across EU and US regions with a strict 100 req/min limit per API key on an expensive AI-inference endpoint and a 1,000 req/min limit on a public status endpoint. Compare central vs. local rate-limiting state, choose an algorithm, and define partition behavior (`fail-open` vs. `fail-closed`) for each endpoint.
* **Your Answer:** The expensive endpoint is the fail-closed, it must not be allowed if something is not right because of the cost, while the public status endpoint is safe to be fail-open. Central is better if we want to achieve a global limit across all regions but it's slower because of latency, the local is faster and easier but we cannot achieve a global limit. If the requirement also needs it, the api would have the central while the public can have a local rate limit.
* **Full Correct Answer:**
    * **Algorithms:** Use **Sliding Window** (smooths request counting without boundary bursts) or **Token Bucket** (allows controlled short bursts with a steady refill rate).
    * **State Placement:** A **central store** (e.g., global Redis) enforces a strict global 100 req/min cap across EU and US, at the cost of cross-region network latency and a central dependency. **Local per-instance** limiters add zero network overhead, but the true global limit scales to $N \times \text{limit}$ across $N$ instances (or use a **hybrid** regional quota with async sync). Use central/hybrid state for the strict AI endpoint and fast local limits for the status endpoint.
    * **Partition Behavior:** **Fail-closed** on the AI-inference endpoint to prevent runaway compute costs during a limiter outage; **fail-open** on the public status endpoint to prioritize availability.

#### Q5. Contracts & Parallel Teams
* **Question:** Three teams are building an event-driven billing platform in parallel (Usage Collector, Invoice Engine, PDF Sender). Beyond defining initial payload schemas, what contract rules and runtime failure modes must you specify upfront to prevent integration breakdowns?
* **Your Answer:** API contract between them with error codes as well to know how the api works and when results in what. What the error codes means. What is sync and what can be async also ideal to know beforehand with on failure rollback handling.
* **Full Correct Answer:** Alongside event payload schemas and event names, specify:
    * **Schema evolution & versioning rules:** Enforce backwards/forwards compatibility (e.g., additive-only fields, schema registry checks) so teams can deploy independently without breaking consumers.
    * **Idempotency keys & deduplication:** Every event must carry a unique `event_id` so consumers safely ignore duplicate deliveries.
    * **Ordering & out-of-order handling:** Define partitioning keys (e.g., `account_id`) and timestamps/sequence numbers so late usage events don't corrupt closed invoices.
    * **Poison-pill & failure handling:** Define retry policies, Dead Letter Queues (DLQs), and compensating workflows when downstream steps fail (e.g., invalid email address on PDF Sender).

#### Q6. Pattern Selection
* **Question:** Name the best design pattern and explain why the obvious naive alternative fails for: (a) an export engine supporting CSV, Parquet, and XML chosen at runtime; (b) a 4-step loan approval workflow spanning external credit, fraud, and underwriting APIs; (c) a high-read, low-write currency exchange rate service.
* **Your Answer:** a) strategy, based on what we need to export the correct strategy will be selected. b) Saga pattern is for multi-step distributed workflows c) pattern no idea, caching and a database needed which performs better on high read so good indexing is needed.
* **Full Correct Answer:**
    * **(a) Strategy Pattern (with a Plugin/Factory Registry):** Encapsulates each export format behind a common `Exporter` interface selected at runtime. *Why naive fails:* A large `if/else` or `switch` block violates the **Open/Closed Principle** (adding a format forces edits to core orchestration code), while subclassing couples export formatting to workflow logic.
    * **(b) Orchestrated Saga:** A central coordinator drives each local step and triggers **compensating actions** if a later external API fails. *Why naive fails:* A single distributed transaction (**2PC**) cannot span external third-party APIs and blocks resources under network failures.
    * **(c) Cache-Aside (with Read Replicas):** Application checks an in-memory cache (e.g., Redis) first, loading from the DB on misses and invalidating/updating on rare rate writes. *Why naive fails:* Scaling only the primary relational database is expensive and creates a single read bottleneck for mostly static data.

#### Q7. Cost vs. SLO
* **Question:** Your payment gateway has a **99.95% monthly SLO** (~21.6 minutes of downtime). Management demands a 30% infrastructure cost cut. Evaluate three proposals against your error budget: (a) switching the primary DB from Multi-AZ to Single-AZ, (b) removing two idle read replicas, and (c) shutting down staging clusters overnight.
* **Your Answer:** a) nope, switching would not be a good idea, it will raise issues rather than solves anything, b) also no, if the primary fails for some reason we don't have a backup and the SLO breach will be higher than the defined, c) is the way, when the staging cluster is not needed, it can be shut down which could save costs.
* **Full Correct Answer:**
    * **(a) Reject (Multi-AZ $\rightarrow$ Single-AZ):** A single AZ outage or failover can last hours, instantly burning your entire 21.6-minute monthly error budget and breaching the 99.95% SLO.
    * **(b) Approve (Remove idle read replicas):** Read replicas serve read scaling, not automatic primary write failover (which Multi-AZ handles). Removing underutilized replicas cuts compute cost safely without risking your SLO.
    * **(c) Approve (Shut down staging overnight):** Non-production environments do not affect production availability SLOs, making scheduled off-hours shutdowns an immediate, zero-risk cost win.

#### Q8. Resilience Stack
* **Question:** An Insurance Quote endpoint synchronously calls Driving-History, Credit-Score, and Marketing-Tracker APIs. Credit-Score becomes sluggish (8s latency), exhausting worker threads and taking down the entire service. Redesign this flow using specific resilience patterns and explain why retries require jitter.
* **Your Answer:** Introduce circuit breaker not to spam a failing or overloaded component, introduce bulkhead to define the maximum number of threads and running threads concurrently for components, so they couldn't exhaust the applications available threads. Adding jitter to delay requests can help with balancing loads also allow a component which is currently in half-open stage to get back into closed instead of overloading it again which results in opening the circuit breaker again and fail the component.
* **Full Correct Answer:**
    * **Sync vs. Async Split:** Move non-critical **Marketing-Tracker** off the synchronous request path into an async event/queue, and run required calls (Driving-History and Credit-Score) in parallel.
    * **Timeouts & Deadline Budget:** Enforce strict per-call timeouts inside an overall request deadline so calls fail fast instead of hanging for 8 seconds.
    * **Bulkhead:** Isolate thread/connection pools per downstream API so Credit-Score cannot starve Driving-History or incoming quote threads.
    * **Circuit Breaker:** Trip to **Open** when Credit-Score latency/error thresholds breach, failing fast and probing recovery in **Half-Open**.
    * **Why Jitter:** Without random **jitter**, exponential backoff retries from thousands of concurrent failures fire in synchronized waves—creating a **thundering herd / retry storm** that overwhelms a recovering or Half-Open service and trips the breaker open again.

#### Q9. Legacy Migration
* **Question:** You must decouple a legacy `PayrollCalculator` class where core tax rules are hardcoded directly against Hibernate entities and an external HR SOAP client. Outline the safe, incremental steps and architectural pattern to migrate it without a big-bang rewrite.
* **Your Answer:** Strangler fig approach would be ideal. First if tests are not present or not extensive, write them. Test the existing legacy calculator as it is to have a base to work with. After that build an abstraction, still the legacy code but now it communicates through well defined ports and adapters. Then we can introduce new code which will be the improved ports and adapters. It can easily be switched and run the tests to see if the migration was a success or not. If it is, the legacy code can be thrown away and the new version is safe to be used. So first tests, then abstraction, then new code, test it again then throw away the legacy code.
* **Full Correct Answer:** Use **Hexagonal Architecture (Ports & Adapters)** combined with **Branch by Abstraction** and **Strangler Fig**:
    1. **Characterization Tests:** Write black-box tests capturing current input/output behavior before touching production logic.
    2. **Define Ports (Branch by Abstraction):** Extract domain-owned interfaces (ports) for persistence and HR data so core tax rules depend only on abstractions, not Hibernate or SOAP.
    3. **Wrap Legacy Adapters:** Implement the initial adapters using the existing Hibernate/SOAP code and verify all characterization tests stay green.
    4. **Strangler Fig Migration:** Build clean domain entities and new adapters behind the ports, migrate calculation paths incrementally while keeping the system releasable at every commit, and delete the legacy code once traffic reaches zero.

#### Q10. Multi-Tenancy
* **Question:** You are architecting a healthcare SaaS for 35 hospital networks requiring strict compliance isolation, independent point-in-time restores, and zero noisy-neighbor risk. Choose a tenancy model, contrast it with the other two models, and state how you manage schema migrations.
* **Your Answer:** Based on the requirements it has to have a database per tenant. It gives us isolation, independent restores and zero neighbor risk but it's the most costly and hardest to maintain. Other approach could be schema per tenant, same database but on different schemas, but it doesn't give us the best isolation while the migration could be easier. Or the last option is shared schema which is the easiest but breaches everything is required.
* **Full Correct Answer:** Choose **Database per Tenant**. It guarantees physical/instance-level data isolation for healthcare compliance, independent point-in-time backups/restores per hospital network, and eliminates noisy-neighbor CPU/I/O contention.
    * **Contrast:** **Shared schema** (`tenant_id` column) is cheapest and runs one migration, but risks cross-tenant data leaks on query bugs and suffers noisy-neighbor contention; **Schema per tenant** offers logical separation inside one DB instance, but still shares compute/storage resources and complicates single-tenant point-in-time restores.
    * **Schema Migrations:** Because 35 databases cannot be updated manually, run **automated schema migration pipelines** (e.g., Flyway or Liquibase in CI/CD) that version-control migrations, execute them sequentially or in controlled batches across all tenant databases, and halt/alert on failure.

---

## Attempt 1

### Questions and Your Grades

| # | Topic | Your grade | Your answer (summary) |
| --- | --- | --- | --- |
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
* **Saga**: a sequence of local transactions, each with a compensating action (e.g., refund, cancel) if a later step fails. An **orchestrated saga** has one coordinator that drives the steps. A **choreographed saga** has services react to each other's events.
* **2PC**: a coordinator locks resources in all participants, then commits or aborts. Blocks under failure and scales poorly, so it is rarely used across services.
* **Transactional outbox**: write the business change and an "event to publish" row in the same local DB transaction. A relay publishes the row afterwards. This avoids the "saved but event lost" problem.
  Your PENDING order idea is correct. Add: **idempotency keys** (repeated payment callbacks must not charge twice) and a **timeout** that cancels orders stuck in PENDING.

**Q3. Conflicting requirements.**
The conflicts are:
1. **Freshness**: an hourly sync means stock can be stale, causing overselling.
2. **Exactly-once effects**: retries can decrement stock twice.
   Fix: create a **reservation** with an atomic conditional update, e.g. `UPDATE stock SET qty = qty - :n WHERE sku = :sku AND qty >= :n`, guarded by an idempotency key. Update inventory from events in near real time. Keep the hourly job as a **reconciliation** safety net. A lock alone does not solve cross-system conflicts and reduces throughput.

**Q4. Multi-region rate limiting.**
* **Algorithms**: token bucket (allows bursts, refills at a steady rate) vs. sliding window (smoother counting).
* **Central store** (e.g., Redis in one region): accurate globally, but adds cross-region latency to every request.
* **Local per-instance limits**: fast, but the effective global limit becomes roughly $N \times \text{the per-instance limit}$.
* **Hybrid**: split a regional quota per region and sync counters asynchronously.
* **Partition behavior**: decide **fail-open** (allow traffic, protects availability) or **fail-closed** (block traffic, protects backends), per endpoint.

**Q5. Notification platform for parallel teams.**
Contracts-first is correct. Define the message schema, event names, versioning rules, delivery status events, and idempotency keys before work starts. Contracts reduce integration pain but do not remove it. You still need to handle ordering, duplicates, provider-specific failures (an SMS vendor rejecting a number), and backwards compatibility when a schema changes.

**Q6. Pattern selection.**

| Scenario | Pattern | Rejected alternative and why |
| --- | --- | --- |
| CLI tool that loads plugins | **Plugin registry** with a **Strategy** interface | Hard-coded if/else: every new plugin changes core code (violates OCP) |
| Runtime switching between payment providers | **Strategy** (selected by config or factory) | Subclassing per provider: couples provider logic to the flow |
| Multi-step onboarding with compensating actions | **Saga** (orchestrated) | Single big transaction: spans external systems, cannot roll back |
| Read-heavy product catalog | **Cache-aside** and/or read replicas (optionally CQRS, Command Query Responsibility Segregation) | Scaling only the primary database: expensive and a single bottleneck |

**Q7. Cost vs. SLO.**
* **99.9% availability** allows about **43 minutes of downtime per 30-day month** ($0.1\% \times 43,200\text{ minutes}$). Exceeding this breaches the SLO.
* **Cost drivers**: managed broker, read replicas, multi-AZ deployment, and cross-AZ data transfer.
* **Where to cut without breaking the SLO**: remove replicas if read load does not need them, right-size instances, shut down non-production environments outside working hours, and use reserved or savings-plan pricing for steady load.
* **Keep**: multi-AZ for the critical path, since a single-AZ failure would consume the error budget.

**Q8. Synchronous fan-out.**
* **Failure modes**: total latency adds up, one slow service slows the whole request, and threads or connections pile up (cascading failure).
* **Redesign**:
    * Timeouts on every call, plus an overall deadline budget for the request.
    * Retries only for **idempotent** operations, with exponential backoff and **jitter** (random delay), and a **retry budget** to prevent retry storms.
    * **Circuit breaker** with states **Closed** (normal), **Open** (failing fast), and **Half-Open** (probing recovery).
    * **Bulkhead**: separate thread or connection pools per downstream service.
* **Sync vs. async**: keep sync only where the response needs the result. Make notifications, analytics, and similar side effects asynchronous via events or a queue. Independent calls can run in parallel and be awaited together.

**Q9. Dependency inversion migration.**
* "Domain" means the business logic and rules, not just data classes. Domain code should not know about the ORM or HTTP client.
* **Ports and adapters** (Hexagonal architecture): the domain defines interfaces (ports), and adapters implement them for the ORM, HTTP, etc.
* **Characterization tests** first, to capture current behavior whatever the implementation.
* **Strangler fig** and **branch by abstraction**: introduce the new seam, move one call at a time behind it, and keep the system releasable after each step.

**Q10. Multi-tenancy.**
A **tenant** is a customer organization (B2B client), not an individual user. Multi-tenancy means one system serves many tenants with isolated data.

| Model | Isolation | Migrations | Noisy neighbors | Backups | Cost |
| --- | --- | --- | --- | --- | --- |
| Shared schema (`tenant_id` column) | Weakest, leak risk | One migration | High risk | One backup, per-tenant restore is hard | Lowest |
| Schema per tenant | Medium | N migrations | Medium | Per-schema possible | Medium |
| Database per tenant | Strongest | N migrations, automate it | Lowest | Per-tenant backups | Highest |

For 50 enterprise customers with compliance requirements, a **database per tenant** (or a hybrid where large or regulated tenants get their own database) is the usual defensible choice. Justify it with compliance, per-tenant restore needs, and automated migration pipelines.

---

## Distilled Study Notes (Exam Cheat Sheet)

### 1. Modular Monolith & ADRs
* **Default Architecture:** Start with a **modular monolith**—a single deployable unit divided into strict domain modules. Each module owns its code and its database tables (no cross-module SQL joins; communicate via in-process interfaces or domain events).
* **Microservice Extraction Criteria:** Split a module out only when justified by concrete operational friction:
    1. **Independent scaling:** Uneven compute/memory spikes (e.g., heavy Monday analytics impacting checkout).
    2. **Deployment cadence:** Teams need independent release cycles without coordinating monolith deployments.
    3. **Team autonomy:** Clear ownership across separate teams.
* **Extraction Consequences (ADRs):** Record decisions using **Context** $\rightarrow$ **Decision** $\rightarrow$ **Consequences**. Splitting a service introduces network latency, separate CI/CD and infrastructure overhead, and data decoupling (replacing SQL joins with event-fed read models).

### 2. Hexagonal Architecture & Strangler Fig
* **Ports & Adapters:** Keep core business rules (**Domain**) completely decoupled from frameworks, databases, and external APIs. Dependencies point **inward**:
    * **Ports:** Narrow, domain-owned interfaces (following Interface Segregation) defining what the domain needs (e.g., `OrderRepository`, `PaymentGateway`).
    * **Adapters:** Infrastructure implementations plugged into those ports (e.g., `PostgresOrderAdapter`, `StripeAdapter`).
* **Safe Legacy Migration Workflow:**
    1. **Characterization Tests:** Write black-box tests around existing behavior first so regressions are caught immediately.
    2. **Branch by Abstraction:** Wrap the legacy component behind a seam/interface without changing behavior.
    3. **Strangler Fig:** Implement clean adapters behind the seam, migrate call sites incrementally, verify green tests at every step, and delete the legacy adapter once traffic reaches zero.

### 3. Transactional Outbox & Saga
* **The Dual-Write Problem:** Saving to a database and immediately publishing to a message broker (e.g., Kafka) without coordination risks partial failure if the process crashes between the two calls.
* **Two-Phase Commit (2PC):** Locks resources across distributed nodes to guarantee atomic commits. Blocks under failure and scales poorly—avoid across microservices.
* **Transactional Outbox:** Persist the business entity and an `outbox` event record within **one local ACID transaction**. A background relay polls/tails the outbox table and publishes to the broker. Because relays guarantee *at-least-once* delivery, consumers must use **idempotency keys** to ignore duplicate messages.
* **Saga Pattern:** Manages multi-step distributed workflows via local transactions paired with **compensating actions** (e.g., refunding payment, releasing stock) if a downstream step fails:
    * **Orchestrated:** A central coordinator directs steps and triggers rollbacks on failure (easier to trace complex flows).
    * **Choreographed:** Services react independently to domain events (looser coupling, harder to debug end-to-end).

### 4. The Resilience Stack
* **Timeouts & Deadline Budgets:** Enforce strict timeouts on every external call inside an overall request deadline so slow dependencies cannot exhaust server threads.
* **Retries with Exponential Backoff & Jitter:** Retry *only* **idempotent** operations. Add **jitter** (random delay) to exponential backoff to prevent a **thundering herd / retry storm** where synchronized retries crush a recovering service. Cap total retry traffic with a **retry budget**.
* **Circuit Breaker:**
    * **Closed:** Normal operation; requests pass through while failure rates are monitored.
    * **Open:** Failure threshold breached; requests fail fast immediately without calling the broken dependency.
    * **Half-Open:** After a cooldown timer, a limited number of probe requests test whether the dependency has recovered.
* **Bulkhead:** Partition thread pools or connection pools per downstream dependency so a slowdown in a non-critical service (e.g., Recommendations) cannot starve critical paths (e.g., Checkout).
* **Sync vs. Async Split:** Execute independent required calls in parallel; offload non-blocking side effects (analytics, emails) to asynchronous queues/events.

### 5. Multi-Region Rate Limiting
* **Algorithms:**
    * **Token Bucket:** Allows short traffic bursts up to bucket capacity while enforcing a steady long-term refill rate.
    * **Sliding Window:** Smooths request counting across rolling time windows, avoiding boundary spikes seen in fixed windows.
* **State Placement Trade-offs:**
    * **Central Store (e.g., Redis):** Globally accurate limits, but adds cross-region network latency and a central dependency.
    * **Local Per-Instance:** Zero network latency, but effective global limit becomes roughly $N \times \text{instance limit}$.
    * **Hybrid:** Allocate regional quotas and synchronize counters asynchronously.
* **Partition Failure Mode (Per Endpoint):**
    * **Fail-Closed:** Reject requests when the limiter is unreachable (use for security-sensitive endpoints like `/login` to block credential stuffing).
    * **Fail-Open:** Allow requests through when the limiter fails (use for high-availability public endpoints like a product catalog).

### 6. Multi-Tenancy & SLO Error Budgets
* **SLO & Error Budget Math:** A **99.9% monthly SLO** permits **0.1% downtime** ($\approx 43.2\text{ minutes}$ per 30-day month). Dropping below 99.9% availability breaches the SLO.
* **Cost Optimization vs. Reliability:** Cut waste that does not threaten the error budget (remove underutilized read replicas, right-size instances, schedule non-prod shutdowns, use reserved capacity). Preserve **Multi-AZ** on critical paths because a single AZ outage will burn the entire monthly budget.
* **Multi-Tenancy Models:**
    * **Shared Schema (`tenant_id`):** Lowest cost and single migration, but carries cross-tenant data leak risk and noisy-neighbor contention.
    * **Schema per Tenant:** Logical separation inside one database; moderate isolation and migration effort.
    * **Database per Tenant:** Strongest isolation, independent per-tenant backup/restore, and regulatory compliance for enterprise clients; requires automated schema migration tooling across all databases (or a hybrid tiering model).

### 7. Distributed Data & Concurrency
* **Near Real-Time Events + Reconciliation:** Batch syncs (e.g., hourly inventory jobs) create stale read windows that cause overselling. Drive state updates via near real-time events and keep the batch job strictly as a **reconciliation** safety net.
* **Atomic Conditional Updates:** Avoid distributed locks across services. Enforce invariants inside the database engine using atomic conditional writes:
  ```sql
  UPDATE stock SET qty = qty - :n WHERE sku = :sku AND qty >= :n;
  ```
  If `0` rows are updated, reject the order cleanly as out-of-stock.
* **Transactional Idempotency:** Store the client's **idempotency key** and execute the business write inside the **same local ACID transaction** so retried requests return the original response without double-charging or double-decrementing inventory.

---

## Study Links

* Modular monolith: https://www.kamilgrzybek.com/blog/posts/modular-monolith-primer
* Architecture Decision Records: https://adr.github.io/
* Strangler Fig: https://martinfowler.com/bliki/StranglerFigApplication.html
* Transactional outbox: https://microservices.io/patterns/data/transactional-outbox.html
* Saga: https://microservices.io/patterns/data/saga.html
* Timeouts, retries, backoff, jitter: https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/
* Circuit breaker: https://martinfowler.com/bliki/CircuitBreaker.html
* Bulkhead: https://learn.microsoft.com/en-us/azure/architecture/patterns/bulkhead
* Hexagonal architecture: https://alistair.cockburn.us/hexagonal-architecture/
* Rate limiting: https://www.cloudflare.com/learning/bots/what-is-rate-limiting/
* Multi-tenancy patterns: https://learn.microsoft.com/en-us/azure/azure-sql/database/saas-tenancy-app-design-patterns
* SLOs and error budgets: https://sre.google/sre-book/service-level-objectives/
* Book: *Designing Data-Intensive Applications* (Martin Kleppmann), chapters on replication, transactions, and distributed systems

---

## Attempt Log

| Attempt | Date | Score | Result |
| --- | --- | --- | --- |
| 1 | 2026-11-12 | 4.3 / 10 | Not ready |
| 2 | 2026-12-04 | 7.1 / 10 | Ready |
