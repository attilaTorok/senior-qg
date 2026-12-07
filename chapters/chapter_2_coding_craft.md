# Chapter 2: Coding Craft

**Status:** Ready (Attempt 1 passed, score 8.1 / 10)
**Next step:** Move on to Chapter 3.

Acronyms used in this file:

* **JVM**: Java Virtual Machine
* **GC**: Garbage Collection
* **OOPs**: Ordinary Object Pointers (JVM object references; 4 bytes with Compressed OOPs on heaps < 32 GB)
* **FIFO**: First-In, First-Out
* **CAS**: Compare-And-Swap (lock-free atomic CPU instruction)
* **JDK**: Java Development Kit
* **AOP**: Aspect-Oriented Programming
* **OS**: Operating System
* **PECS**: Producer `extends`, Consumer `super`
* **JFR**: Java Flight Recorder
* **JIT**: Just-In-Time (HotSpot runtime compiler)
* **AOT**: Ahead-of-Time (compile-time native binary or cache generation)
* **DCE**: Dead Code Elimination
* **JMH**: Java Microbenchmark Harness
* **BOM**: Bill of Materials (centralized dependency version alignment)
* **ABI**: Application Binary Interface (compile-time public signature surface)
* **PR**: Pull Request
* **NPE**: NullPointerException

## Attempt 1

### Questions and Your Grades

| \# | Topic | Your grade | Summary |
| :--- | :--- | :--- | :--- |
| Q1 | Collections & complexity | 1.00 / 1.0 | Nailed `LinkedList` node/O(n) flaws and `ArrayDeque` + `HashSet` O(1) design |
| Q2 | JVM heap & `fastutil` | 0.90 / 1.0 | Strong on boxing overhead and `fastutil`; note boxed `Long` is 24 bytes (~80B per `HashMap.Node`) |
| Q3 | Proxy mechanisms | 0.80 / 1.0 | Good on compile-time vs. runtime cost; ByteBuddy/CGLIB generate a **subclass** (not an interface) |
| Q4 | Interception failure modes | 0.75 / 1.0 | Caught missing interface + `final` method; JDK Dynamic Proxy is a **runtime** mechanism |
| Q5 | Algebraic domain modeling | 1.00 / 1.0 | Complete coverage of `sealed`, `record`, and compile-time exhaustive `switch` checks |
| Q6 | Virtual threads & pinning | 1.00 / 1.0 | Exact explanation of carrier pinning, `ReentrantLock`, and Java 24+ (JEP 491) resolution |
| Q7 | PECS signatures | 0.85 / 1.0 | Right wildcard directions; parameterize `<T>` for reusable library signatures |
| Q8 | Invariants & domain types | 0.75 / 1.0 | Right on immutable `record` value objects; name **compact constructors** for validation |
| Q9 | `assert` vs. validation | 0.90 / 1.0 | Caught `-ea` disabled default; valid use is expensive internal invariant checks in tests |
| Q10 | Black-box inspection & isolation | 1.00 / 1.0 | Strong pairing of JFR/thread dumps (`BLOCKED`) with Adapter + Bulkhead isolation |
| Q11 | JIT & JMH | 0.70 / 1.0 | Identified DCE; JMH uses a **standard HotSpot JVM** with `Blackhole` (`volatile`/intrinsics), not a modified JVM |
| Q12 | Maven version skew | 0.95 / 1.0 | Great on `<dependencyManagement>` + `maven-enforcer-plugin`; note `-Dincludes=` syntax |
| Q13 | Multi-module build boundaries | 0.20 / 1.0 | `implementation` hides dependencies from downstream **compile classpaths**, preventing cascade recompilation |
| Q14 | Code review & ownership | 0.65 / 1.0 | Caught N+1 I/O and `null` swallowing; add parallel stream `ArrayList` race condition & PR checklist |
| Q15 | Stubs & stack choice | 0.60 / 1.0 | Good framework trade-offs; distinguished **Stub** (canned interface impl) from **Spy** (wraps real object) |
| Q16 | Java 25 / Spring Boot 4 startup | 0.85 / 1.0 | Strong on `/actuator/startup` and lazy-init risks; add **Java 25 AOT Cache** and fail-fast boot checks |

**Score: 12.9 / 16.0 $\rightarrow$ 8.1 / 10 (Ready)**

### Full Questions, Your Answers, and Model Answers

#### Q1. Collections & Complexity

* **Question:** You need a strict FIFO queue of job IDs that immediately rejects any ID already waiting in the queue. Why does a single `LinkedList<Long>` hurt both algorithmic speed and JVM cache performance here, and which collection combination replaces it?
* **Your Answer:** LinkedList creates each Node in the memory so it has high memory footprint. Going through the ids to check if it's already in it is O(N) which also not great. An ArrayDequeue<Long> to hold the values which inserts new id O(1) and gets the id O(1) and hold the unique ids in a Set<Long> which by implementation hold only unique values.
* **Full Correct Answer:** A single `LinkedList<Long>` has two flaws here: `contains()` performs an **$O(n)$ linear scan**, and every queued element allocates a separate `Node` wrapper (~24 bytes + pointers) scattered across the heap, causing **CPU cache misses (pointer chasing)** and GC churn. Replace it with an **`ArrayDeque<Long>`** (backed by a contiguous circular array for $O(1)$ amortized `offer`/`poll` and strong cache locality) paired with a **`HashSet<Long>`** (or `fastutil` `LongOpenHashSet`) for $O(1)$ duplicate lookups—removing the ID from the set when polled.

#### Q2. JVM Heap & `fastutil`

* **Question:** Your service caches 20 million `long` user IDs mapped to `long` timestamps and suffers long GC pauses. Explain the exact JVM object header and boxing overhead of `HashMap<Long, Long>` vs. primitive structures, and when you would reach for `fastutil`.
* **Your Answer:** long 8 byte, Long 26 byte. Long also have overhead header and the value boxing which is 16 byte. So it's like long 8 byte vs Node Long around 70, the map creates a node which also has higher memory footprint. Here fastutil can be used wiht Long2LongHashMap (or similar I don't know the exact name), which allows primitives to be used for a HashMap without the Obecjt header, boxing.
* **Full Correct Answer:** On a 64-bit HotSpot JVM, a primitive `long` is **8 bytes**, whereas a boxed `Long` is **24 bytes** (12-byte object header + 8-byte value + 4 bytes padding to an 8-byte boundary). In `HashMap<Long, Long>`, every entry allocates a `HashMap.Node` (~32 bytes) plus two boxed `Long` objects (~80 bytes total per entry vs. 16 bytes of raw data), creating tens of millions of heap objects that trigger long GC pauses. Reach for **`fastutil`** (`Long2LongOpenHashMap`) when storing millions of raw primitives in memory—it uses open-addressed parallel `long[]` arrays with zero boxing, cutting heap usage by ~75%.

#### Q3. Proxy Mechanisms

* **Question:** Compare compile-time annotation processing, JDK Dynamic Proxies, and ByteBuddy/CGLIB bytecode generation across runtime overhead and how they intercept method calls.
* **Your Answer:** compile-time annotation processing is when the code is compilled the generated code contains everything which is added by the annotation. Proxies requires interfaces and overrideable methods to work, the two mentioned bytecode generators fix this when a class is not implementing any interface, it generates it so proxies can work on it (how spring works). This is generated runtime which slows startup since on startup these are generated while the AOT does it compile time makes startup much faster. When writing code, you just call a class method and under the hood the proxy is created and the real call goes through that proxy.
* **Full Correct Answer:**
    * **Compile-Time Annotation Processing (e.g., MapStruct, Lombok):** Generates `.java`/`.class` code during `javac` compilation—**zero runtime overhead**, no reflection, and full GraalVM AOT compatibility.
    * **JDK Dynamic Proxy (`java.lang.reflect.Proxy`):** Built into the JDK; creates a runtime proxy class implementing target interfaces and routes calls through an `InvocationHandler` (small reflection dispatch overhead, **interface-only**).
    * **Bytecode Generation (ByteBuddy / CGLIB):** Dynamically generates a **subclass** of the target class at runtime and overrides non-final methods to intercept calls. Works without interfaces, but adds startup class-generation cost and requires reachability metadata for GraalVM native images.

#### Q4. Interception Failure Modes

* **Question:** You annotate `public final void charge()` on a concrete `PaymentService` class (implementing no interfaces) with `@Transactional`. Why do both JDK Dynamic Proxies and CGLIB/ByteBuddy subclass proxies fail to intercept this method?
* **Your Answer:** Because there is no implemented interface so compile time proxies cannot be added, also the final method is not overrideable. CGLIB would try to create a proxy to wrap the transactional method which fails for the same problem as above.
* **Full Correct Answer:**
    1. **JDK Dynamic Proxies** operate at **runtime** exclusively by implementing interfaces; since `PaymentService` implements no interface, a JDK proxy cannot even be created for it.
    2. **CGLIB / ByteBuddy** work by generating a runtime **subclass** and overriding methods; because `charge()` is marked **`final`**, the JVM forbids overriding it in a subclass, so calls bypass the proxy interceptor and invoke the raw target method directly.

#### Q5. Algebraic Domain Modeling

* **Question:** How do `sealed` interfaces, `record`s, and exhaustive pattern matching in `switch` improve domain modeling over traditional class hierarchies?
* **Your Answer:** With sealed interfaces we can restrict what can implement or extend it. Records creates value objects, after creation it's internal states cannot be modified and hashcode, tostring and equals are generated with getters. Pattern matching switch eliminates the need for instanceof and casting and using sealed interfaces shows compile time problem if a new entry is added to the sealed interface which is not handled by the switch.
* **Full Correct Answer:** Together they form **Algebraic Data Types (Sum + Product types)** in Java:
    * **`sealed` interfaces** close the type hierarchy to a fixed set of `permits` subtypes.
    * **`record`s** eliminate boilerplate for immutable data carriers (generating canonical constructors, accessors, `equals`, `hashCode`, and `toString`).
    * **Pattern matching in `switch`** deconstructs records safely without `instanceof` casts and provides **compile-time exhaustiveness checking**—if a developer adds a new subtype to the `sealed` interface, every `switch` expression missing that case fails to compile immediately.

#### Q6. Virtual Threads & Pinning

* **Question:** In Java 21, why does executing a blocking database call inside a `synchronized` block on a Virtual Thread degrade throughput, how do you fix it in code, and what changed regarding this in Java 24/25?
* **Your Answer:** Because it blocks the whole carrier (the carrier runs a set of virtual threads), the fix was for it ReentrantLock which allows to dismount the carrier while the vt is blocked. In java24 it's fixed and in the mentioned scenario the carrier can dismount itself in a block I/O when using synchronized
* **Full Correct Answer:** In Java 21, acquiring a `synchronized` monitor ties the lock to the underlying OS **carrier thread**, causing **thread pinning**—when the virtual thread hits blocking I/O, the JVM cannot unmount it from the carrier, starving the carrier pool and degrading throughput. Replacing `synchronized` around I/O operations with **`java.util.concurrent.locks.ReentrantLock`** allows the JVM to cleanly unmount the virtual thread onto the heap while waiting. In **Java 24+ (JEP 491)**, the JVM decoupled `synchronized` monitors from carrier threads so virtual threads unmount cleanly even inside `synchronized` blocks.

#### Q7. PECS Signatures

* **Question:** Write the generic method signature for `copyAll(source, destination)` so it can copy elements from a `List<Integer>` into a `List<Number>` or `List<Object>`, and explain why both `? extends` and `? super` are required.
* **Your Answer:** copyAll(List<? extends Integer> source, List<? super Nubmer> destination). ? extends T means only lists are accepted which holds T or T any subclass and ? super T means only lists are accapted which holds T or it's parent.
* **Full Correct Answer:**
  ```java
  public static <T> void copyAll(List<? extends T> source, List<? super T> destination)
  ```
  Because Java generics are **invariant** (`List<Integer>` is not a subtype of `List<Number>`), **PECS** (Producer `extends`, Consumer `super`) is required: `source` produces `T` items to read (`? extends T` allows `List<Integer>` when `T = Number`), while `destination` consumes `T` items written into it (`? super T` allows `List<Number>` or `List<Object>`).

#### Q8. Invariants & Domain Types

* **Question:** Why is `void transfer(String fromId, String toId, String currency, long cents)` error-prone in production APIs, and how do Java `record`s enforce class invariants at construction?
* **Your Answer:** using primitives and plain objects as params are changeable and someone can rewrite it. Records are value objects by default so changing the params to records like record Money(String fromId,...) and passing it to void transfer(Money money) makes it safe.
* **Full Correct Answer:** Passing raw primitives (**Primitive Obsession**) provides zero compile-time type safety—callers can accidentally swap `fromId` and `toId` or pass negative `cents` without compiler errors. Wrapping concepts into dedicated `record` value types (`AccountId`, `Money`) prevents parameter-swapping bugs, and defining a **compact constructor** enforces **class invariants** at instantiation so invalid objects can never exist:
  ```java
  public record Money(String currency, long cents) {
      public Money {
          Objects.requireNonNull(currency);
          if (cents < 0) throw new IllegalArgumentException("cents must be >= 0");
      }
  }
  ```

#### Q9. `assert` vs. Validation

* **Question:** Why is Java's `assert` keyword dangerous for public API precondition checks in production, and what is its legitimate use case?
* **Your Answer:** Because without the -ea vm flag the assertions are not enforced so sticking to and old school if and throw is the right approach. Assert usage can be useful for testing but not in prod.
* **Full Correct Answer:** Java's `assert` keyword is **disabled by default** at runtime unless the JVM is started with `-ea` (`-enableassertions`), meaning any public API precondition check written with `assert` is silently skipped in production. Use explicit `if` checks throwing `IllegalArgumentException` / `Objects.requireNonNull` for public APIs, and reserve `assert` strictly for **expensive internal invariant checks** during testing/development (e.g., verifying $O(n)$ data structure integrity) where the runtime overhead would hurt production latency.

#### Q10. Black-Box Inspection & Isolation

* **Question:** A vendor SDK claims its `publishAsync()` method is non-blocking, yet your request threads stall under load. Without source code, how do you verify its true runtime behavior, and how do you isolate it in your codebase?
* **Your Answer:** With JFR or checking the java dump to check if there is a BLOCKED call where it shouldn't be. In the codebase an ideal solution is to create an Adapter for the vendor sdk with Bulkhead, so it couldn't block the whole flow and/or fail fast if there is no more allocable thread left.
* **Full Correct Answer:** Capture a **thread dump (`jstack`)** or **Java Flight Recorder (JFR)** profile under load to inspect request threads—seeing threads in `BLOCKED` (contending on an internal `synchronized` monitor) or `RUNNABLE`/`WAITING` inside synchronous socket I/O proves `publishAsync()` is blocking caller threads (you can also inspect bytecode with `javap -c`). Isolate the SDK behind a domain-owned **Adapter** backed by a dedicated, **bounded executor pool (Bulkhead)** with explicit timeouts so vendor stalls fail fast without starving application request threads.

#### Q11. JIT & JMH

* **Question:** A colleague benchmarks a calculation loop with `System.nanoTime()` in `main()` and sees near-zero nanoseconds because the computed value is never read. Which JIT optimization caused this fake result, and how does JMH's `Blackhole` prevent it?
* **Your Answer:** JIT optimizes the code and if there is no real use of a value and never even returned it's marked as dead code and eliminated by JIT. It runs the code on a modified jvm where the values are volatile tricking JIT into let it remain in the code so we can see the real values.
* **Full Correct Answer:** The HotSpot C2 JIT compiler performed **Dead Code Elimination (DCE)**—proving the loop's computed result was never read and stripping the calculation out completely. **JMH** runs on a **standard HotSpot JVM** (not a modified JVM) using isolated warmup forks and feeds results into `Blackhole.consume()`, which uses `volatile` reads/writes and compiler intrinsics to make the output appear externally observed so the JIT cannot eliminate it.

#### Q12. Maven Version Skew

* **Question:** A Maven service compiles cleanly but throws `NoSuchMethodError` at runtime inside a transitive JSON dependency. Which Maven command pinpoints the conflicting dependency path, and why is `<dependencyManagement>` + `maven-enforcer-plugin` superior to `<exclusions>`?
* **Your Answer:** I might have added a dependency which has a transitive dependency with a different version from what I already have. with mvn dependency:tree -Dverbose -Dincludes:<groupId:artifactId> I'm able to find what I'm looking for and check the versions. <dependencyManagement> + maven-enforcer-plugin can be used for globally set a dependency version and enforce it when building the code, if something is broken, the build fails. While exclusion is just a for a single dependency and if later I add one more which has again this dependecny as a transitive one, then this issue arises once again.
* **Full Correct Answer:** Run **`mvn dependency:tree -Dverbose -Dincludes=groupId:artifactId`** to see which dependency path resolved the winning version and which versions were omitted. Declaring the exact version in **`<dependencyManagement>`** (or a BOM) locks that version globally across all transitive paths, whereas `<exclusions>` only patches one parent dependency and breaks again whenever another dependency introduces the same transitive artifact. Adding **`maven-enforcer-plugin`** (`dependencyConvergence` rule) fails the build immediately if version skew reappears.

#### Q13. Multi-Module Build Boundaries

* **Question:** In a multi-module Gradle build, why should internal dependencies use `implementation` rather than `api`, and how does that affect incremental build speed?
* **Your Answer:** It adds the dependency to the code and not just runtime so if the dependency changes it changed in the code as well.
* **Full Correct Answer:** Declaring a dependency as **`implementation`** keeps it strictly on the module's own compile classpath and exposes it to consumers **only at runtime**, whereas **`api`** leaks the dependency onto the **compile classpath** of every downstream module (causing **ABI leakage**). Using `implementation` isolates internal library upgrades—when an internal dependency's signatures change, Gradle only recompiles that module instead of triggering cascade recompilation across all downstream modules.

#### Q14. Code Review & Ownership

* **Question:** A PR contains `items.stream().forEach(i -> results.add(repo.find(i)));` alongside `catch (Exception e) { return null; }`. Identify the three concrete risks in this code and outline your checklist before merging someone else's PR.
* **Your Answer:** N+1 query problem, it should be batched. Swallowing exceptions and returing null into the list which can be later accessed with NPE
* **Full Correct Answer:**
    * **Three Concrete Risks:**
        1. **Unsynchronized Stream Mutation:** Mutating an external `ArrayList` inside `.forEach()` is non-idiomatic and causes data races (`ArrayIndexOutOfBoundsException` or lost items) if later switched to `.parallelStream()`.
        2. **N+1 I/O Bottleneck:** Executing `repo.find(i)` per item triggers $N$ database round-trips instead of a single batched query (`findAllById`).
        3. **Swallowing Broad Exceptions into `null`:** Catching `Exception` hides root causes and injects `null` elements into `results`, causing downstream `NullPointerException`s.
    * **Patch Ownership Checklist:** Before merging, verify: (1) domain logic stays decoupled from framework types, (2) edge cases and failure paths have unit/integration tests, (3) structured logging/metrics exist for production diagnosis, and (4) the change is backwards-compatible and safe to roll back.

#### Q15. Stubs & Stack Choice

* **Question:** How does a **stub** differ from a **mock** when two developers build a workflow and an external client in parallel? When would you choose Spring Boot over a minimal stack (e.g., Javalin + JDK `HttpClient`)?
* **Your Answer:** Mock is giving back what we tell it while stub is calling the real methods while I'm also able to change methods and check the behaviour like capturing params etc. With a shared stub, both teams can implement their solutions againts the same contract. When we need to have the full spring ecosystem which does all the heavy lifting by default, while the minimal stack can be appealing because it's lightweght, spins up fast and needs little memory, but whatever more I would need, I have to implement it (configurations, dependency injection etc.)
* **Full Correct Answer:**
    * **Stub vs. Mock (vs. Spy):** A **Stub** is a lightweight implementation of the shared interface that returns hardcoded, deterministic responses (and simulated errors) so workflow development and tests run without the real external client; a **Mock** verifies interaction expectations (e.g., `verify(client).call(...)`), while a **Spy** wraps a real object to observe calls.
    * **Stack Choice:** Choose **Spring Boot** when production requirements need batteries-included plumbing—security, observability/metrics, transaction management, connection pooling, and team familiarity—avoiding reinventing infrastructure code. Choose a minimal stack when tight memory/startup budgets and explicit wiring outweigh ecosystem breadth.

#### Q16. Java 25 / Spring Boot 4 Startup

* **Question:** Your Spring Boot 4 service on Java 25 takes 35 seconds to start, and you want to stay on the standard HotSpot JVM (no GraalVM Native Image). How do you profile and speed up startup, and why should you avoid global `spring.main.lazy-initialization=true` in production?
* **Your Answer:** With actuator/startup I can check which beans are slow. Adding @Lazy can be an it can be an option or the mentioned property change but it then moves this time for the customer(s) who request it first because it has to be created, while multiple customers hit it the same time first they also have to wait for the singleton lock to create the bean.
* **Full Correct Answer:**
    * **Profile & Speed Up on HotSpot:** Enable `BufferingApplicationStartup` (`/actuator/startup`) to pinpoint the exact slow beans (typically Hibernate metamodel generation, Flyway, or eager network clients). Enable **Java 25's AOT Cache** (`-XX:AOTCacheOutput` training run + `-XX:AOTCache` in production) and **Spring AOT** (`-Dspring.aot.enabled=true`) to skip runtime classpath scanning and class loading while keeping full HotSpot JIT throughput, and apply targeted `@Lazy` only to non-critical beans.
    * **Why Avoid Global Lazy Init in Production:** (1) It shifts multi-second initialization onto the first live user requests, causing latency spikes and singleton lock contention under concurrent traffic; (2) it disables **fail-fast startup validation**, allowing broken configuration or bean wiring to pass health checks and crash mid-traffic.

## Distilled Study Notes (Exam Cheat Sheet)

### 1. Algorithmic Complexity, JVM Heap Layout & Collections

* **Streaming Top-**$K$ **vs. Full Sort:**
    * Collecting and sorting $N$ events takes $O(N \log N)$ time and $O(N)$ memory (risking `OutOfMemoryError` at 50M+ events).
    * Counting frequencies in a map ($U$ unique keys) and maintaining a bounded `PriorityQueue` (configured as a **min-heap** of size $K$) takes $O(U \log K)$ time and $O(U + K)$ space.
    * *Why a min-heap for Top-*$K$*?* The smallest of the current top $K$ sits at the root (`peek()`), allowing $O(1)$ comparison and $O(\log K)$ eviction when a higher-frequency item arrives.
* **HotSpot JVM Object & Boxing Overhead:**
    * Every object on a 64-bit HotSpot JVM carries a **12-byte object header** (mark word + class pointer) and is padded to an 8-byte boundary.
    * **Primitives vs. Wrappers:** `int` = **4 bytes** vs. `Integer` = **16 bytes**; `long` = **8 bytes** vs. `Long` = **24 bytes**.
    * **Primitive Arrays (`long[]`) vs. Object Arrays (`Long[]` / `ArrayList<Long>`):** `long[]` allocates a single array header and packs raw 8-byte values contiguously, giving CPU **spatial locality** (L1/L2 cache hits). `Long[]` stores 4-byte references pointing to scattered `Long` objects on the heap—causing **pointer chasing** (CPU cache misses) and heavy GC tracing.
    * **`HashMap<Long, Long>` Cost:** Each entry allocates a `HashMap.Node` (~32B) + boxed key (24B) + boxed value (24B) $\approx$ **80 bytes per entry** (vs. 16 bytes of raw data).
    * **Primitive Collections (`fastutil` / Eclipse Collections):** Libraries like `fastutil` (`Long2LongOpenHashMap`, `LongOpenHashSet`, `IntArrayList`) use open-addressed parallel primitive arrays (`long[] keys`, `long[] values`), eliminating boxing and cutting memory usage by ~75% under heavy numerical workloads.

| Collection | Underlying Structure | Time Complexity | Best For & JVM Caveats |
| :--- | :--- | :--- | :--- |
| **`ArrayList<T>`** | Resizable `Object[]` | $O(1)$ get, $O(n)$ middle insert | Default list; contiguous array gives strong CPU cache locality. |
| **`LinkedList<T>`** | Doubly-linked `Node` objects | $O(1)$ ends, $O(n)$ search/get | **Avoid in almost all cases:** per-element `Node` allocation hurts GC and CPU cache. |
| **`ArrayDeque<T>`** | Circular `Object[]` | $O(1)$ amortized both ends | Best FIFO queue or stack; zero node allocations, outperforms `LinkedList`. |
| **`HashMap<K,V>`** | Bucket array + `Node` / Red-Black tree | $O(1)$ avg lookup | Fast key-value lookup; treeifies buckets at $\ge 8$ collisions. |
| **`TreeMap<K,V>`** | Red-Black tree | $O(\log n)$ lookup | Sorted keys and range queries (`subMap`, `floorKey`). |
| **`PriorityQueue<T>`** | Flat `Object[]` binary heap | $O(1)$ `peek`, $O(\log n)$ `offer`/`poll` | Top-$K$ and scheduling; standard iterator order is **not** sorted. |
| **`ConcurrentHashMap`** | Lock-free reads + bucket CAS/`synchronized` | $O(1)$ avg concurrent lookup | Thread-safe maps/counters; far faster than `Collections.synchronizedMap`. |

### 2. Metaprogramming & Proxies

* **Compile-Time Annotation Processing:** Generates `.java` or `.class` files during `javac` compilation (e.g., Lombok, MapStruct). Zero runtime reflection overhead and GraalVM-friendly.
* **JDK Dynamic Proxy (`java.lang.reflect.Proxy`):** Built into the JDK; intercepts method calls via an `InvocationHandler` at runtime, **but requires the target to implement an interface**.
* **Bytecode Generation (ByteBuddy / CGLIB):** Dynamically generates a **subclass** at runtime when no interface exists. Cannot intercept `final` classes or `final` methods (because subclasses cannot override `final`), and runtime class generation requires reachability metadata for GraalVM native images.

### 3. Modern Java (17–25) & Virtual Threads

* **Algebraic Data Modeling:**
    * `sealed` interfaces/classes restrict which subtypes can implement or extend them.
    * `record`s provide concise, shallowly immutable value carriers with generated constructors, accessors, `equals`, `hashCode`, and `toString`.
    * **Pattern Matching in `switch`** enables exhaustive type checks without `instanceof` casts—if a new permitted subtype is added to a `sealed` hierarchy, the compiler flags any unhandled `switch` statement.
* **Virtual Threads (Project Loom, Java 21+):**
    * **Platform Threads** wrap OS threads 1:1 (~1 MB stack each); blocking on I/O leaves an expensive OS thread idle.
    * **Virtual Threads** are lightweight JVM-scheduled threads multiplexed onto a small pool of carrier platform threads. On blocking I/O, the JVM unmounts the virtual thread's stack to the heap so the carrier thread runs other work—scaling to hundreds of thousands of concurrent I/O-bound tasks.
    * **When They Degrade & Thread Pinning:** Virtual threads do **not** speed up CPU-bound tasks. In Java 21, entering a `synchronized` block and performing blocking I/O **pins** the virtual thread to its carrier OS thread, starving the carrier pool. Replace `synchronized` around I/O with `ReentrantLock` in Java 21 (resolved for `synchronized` in Java 24+ via JEP 491).

### 4. Generics & Reusable API Design (PECS)

* **Invariance:** Java generics are invariant (`List<Integer>` is **not** a subtype of `List<Number>`).
* **PECS (Producer `extends`, Consumer `super`):**
    * **Producer (`List<? extends T>`):** Parameter supplies `T` instances to read from (e.g., `source` buffer). You cannot add elements to it (except `null`).
    * **Consumer (`List<? super T>`):** Parameter accepts `T` instances written into it (e.g., `destination` collection).
    * *Signature example:* `<T> void copyAll(List<? extends T> source, List<? super T> destination)` allows copying `List<Integer>` into `List<Number>` or `List<Object>`.

### 5. Primitive Obsession, Invariants & Defensive Coding

* **Primitive Obsession:** Using raw primitives (`String`, `long`) for domain concepts (e.g., `transfer(String fromId, String toId, long cents)`), allowing callers to swap parameters or pass invalid values without compile-time protection. Wrap them in domain value objects (`record AccountId(String value)`, `record Money(long cents)`).
* **Design by Contract:**
    * **Preconditions:** Validated at method entry (`Objects.requireNonNull`, `IllegalArgumentException`).
    * **Class Invariants:** Conditions that must hold across an object's entire lifetime—enforced inside a `record` **compact constructor** or class constructor.
    * **Post-conditions:** Guarantees about return state when a method completes.
* **Why `assert` Is Dangerous in Production:** Java's `assert` keyword is **disabled by default** unless the JVM starts with `-ea`. Never use `assert` for public API validation or security checks; reserve it only for expensive internal invariant checks during testing.

### 6. Undocumented APIs & Behavioral Inference

* **Inspecting Black-Box Libraries:** When vendor Javadoc is vague or wrong, verify runtime behavior using:
    * **`jstack` / Thread Dumps & Java Flight Recorder (JFR):** Detect `BLOCKED` threads on hidden `synchronized` monitors, synchronous socket I/O inside supposedly async methods, or unbounded internal thread pools.
    * **`javap -c`:** Disassemble `.class` bytecode to inspect locking, allocations, and exception paths.
* **Anti-Corruption Isolation:** Wrap third-party clients behind a domain-owned **Adapter** interface, enforce explicit timeouts, and isolate blocking calls inside a **bounded executor pool (Bulkhead)** so vendor stalls cannot exhaust application request threads.

### 7. Empirical Benchmarking & JVM Traps

* **Why Naive `System.nanoTime()` Loops Fail:**
    * **Cold Start / JIT Warmup:** HotSpot starts in interpreted mode before C2 compiles hot paths into optimized native code.
    * **Dead Code Elimination (DCE):** If a benchmark computes a result that is never read, the JIT removes the entire computation.
    * **Constant Folding & Loop Unrolling:** Constant inputs get precomputed once at JIT compile time.
* **JMH (Java Microbenchmark Harness):** Runs on a **standard HotSpot JVM** using isolated warmup forks and passes return values into a **`Blackhole`** (using `volatile` reads / compiler intrinsics) so the JIT cannot eliminate measured code.

### 8. Dependency & Build Management

* **Transitive Version Skew:** When multiple dependencies pull different versions of the same library, Maven resolves the **nearest definition** in the tree while Gradle resolves the **highest version**, risking runtime `NoSuchMethodError` or `ClassNotFoundException`.
* **Diagnosis & Enforcement:**
    * Run **`mvn dependency:tree -Dverbose -Dincludes=groupId:artifactId`** (or `./gradlew dependencyInsight`) to trace conflicting versions.
    * Lock versions globally via **`<dependencyManagement>`** or a **BOM** (Bill of Materials) rather than fragile local `<exclusions>`.
    * Add **`maven-enforcer-plugin`** (`dependencyConvergence` rule) to fail builds immediately on version conflicts.
* **Multi-Module Encapsulation:** In Gradle, declare internal dependencies with `implementation` instead of `api` so internal libraries stay off downstream **compile classpaths** (preventing ABI leakage and cascade recompilation).

### 9. Clean Code & Patch Ownership

* **Clean Code Violations to Catch in Reviews:**
    * **Side-Effect Stream Mutation:** Mutating an external `ArrayList` inside `.forEach(...)` breaks thread safety (causing lost elements or `ArrayIndexOutOfBoundsException` if switched to `.parallelStream()`). Prefer pure `.map(...).toList()` pipelines.
    * **N+1 I/O Inside Loops:** Querying a database per element inside a stream instead of batching I/O.
    * **Swallowing Broad Exceptions:** Catching `Exception` and returning `null` hides failure root causes and triggers downstream `NullPointerException`s.
    * **Framework Leakage:** Passing `HttpServletRequest` or persistence entities into core domain logic.
* **Patch Ownership:** Merging a colleague's PR makes you jointly accountable for production behavior—verify edge-case tests, error handling, observability (logs/metrics), and safe rollback before approving.

### 10. Library Selection, Modern Runtimes & Stubs

* **Classic Spring Boot vs. Minimal Stacks:**
    * **Spring Boot:** Relies on runtime classpath scanning, reflection, and CGLIB proxies to deliver rich auto-configuration, security, and observability out of the box—trading higher RAM (~300+ MB) and slower startup for rapid development.
    * **Minimal Stack (e.g., Javalin + JDK `HttpClient` + Jackson):** Explicit wiring, tiny footprint, and fast startup, but requires building operational plumbing manually.
* **Modern Low-Footprint JVM Runtimes & Startup Optimization:**
    * **Micronaut & Quarkus:** Shift dependency injection, configuration parsing, and AOP proxy generation from **runtime to compile/build time**, cutting startup to <1s and slashing RAM without leaving the JVM ecosystem.
    * **GraalVM Native Image (AOT):** Compiles bytecode ahead-of-time into a standalone native executable (~20–50 ms startup, ~30–60 MB RAM). Operates under a **closed-world assumption** (requiring build-time reachability metadata for reflection/proxies), incurs slower CI builds, and often has lower peak throughput than a warmed-up HotSpot JIT.
    * **Java 25 + Spring Boot 4 on HotSpot:** Profile slow beans via `BufferingApplicationStartup` (`/actuator/startup`), combine **Java 25 AOT Cache** (`-XX:AOTCacheOutput` / `-XX:AOTCache`) with **Spring AOT**, and avoid global `spring.main.lazy-initialization=true` in production (which causes first-request latency spikes and disables fail-fast startup validation).
* **Stubs vs. Mocks vs. Spies:**
    * **Stub:** Implements a shared interface returning deterministic canned data (and simulated errors) so parallel teams can build and test against a contract before the real dependency exists.
    * **Mock:** Verifies expected method interactions.
    * **Spy:** Wraps a real object instance to observe or partially override calls.

## Study Links

* Java Performance & JVM Memory Layout (Shipilëv): https://shipilev.net/jvm/objects-inside-out/
* `fastutil` Primitive Collections: https://fastutil.di.unimi.it/
* Project Loom / Virtual Threads (JEP 444 & JEP 491): https://openjdk.org/jeps/444
* Effective Java (Joshua Bloch) — Generics (PECS) & Defensive Copies
* Java Microbenchmark Harness (JMH): https://github.com/openjdk/jmh
* Maven Dependency Convergence Enforcer: https://maven.apache.org/enforcer/enforcer-rules/dependencyConvergence.html
* Gradle Java Library Plugin (`api` vs `implementation`): https://docs.gradle.org/current/userguide/java_library_plugin.html
* Java 25 AOT Cache (Project Leyden / JEP 483 & 514): https://openjdk.org/jeps/483

## Attempt Log

| Attempt | Date | Score | Result |
| :--- | :--- | :--- | :--- |
| 1 | 2026-12-07 | 8.1 / 10 | Ready |
