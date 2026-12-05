# Chapter 2: Coding Craft

**Status:** In progress (Study guide complete; ready for Attempt 1 diagnostic)
**Next step:** Review all 10 topics below, then take the 10-question Senior-level test.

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
* **AOT**: Ahead-of-Time (compile-time native binary generation)
* **DCE**: Dead Code Elimination
* **JMH**: Java Microbenchmark Harness
* **BOM**: Bill of Materials (centralized dependency version alignment)
* **PR**: Pull Request
* **NPE**: NullPointerException

---

## Distilled Study Notes (Exam Cheat Sheet)

### 1. Algorithmic Complexity, JVM Heap Layout & Collections

* **Streaming Top-$K$ vs. Full Sort:**
  * Collecting and sorting $N$ events takes $O(N \log N)$ time and $O(N)$ memory (risking `OutOfMemoryError` at 50M+ events).
  * Counting frequencies in a map ($U$ unique keys) and maintaining a bounded `PriorityQueue` (configured as a **min-heap** of size $K$) takes **$O(U \log K)$** time and **$O(U + K)$** space.
  * *Why a min-heap for Top-$K$?* The smallest of the current top $K$ sits at the root (`peek()`), allowing $O(1)$ comparison and $O(\log K)$ eviction when a higher-frequency item arrives.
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

---

### 2. Metaprogramming & Proxies

* **Compile-Time Annotation Processing:** Generates `.java` or `.class` files during `javac` compilation (e.g., Lombok, MapStruct). Zero runtime reflection overhead and GraalVM-friendly.
* **JDK Dynamic Proxy (`java.lang.reflect.Proxy`):** Built into the JDK; intercepts method calls via an `InvocationHandler` at runtime, **but requires the target to implement an interface**.
* **Bytecode Generation (ByteBuddy / CGLIB):** Dynamically generates a **subclass** at runtime when no interface exists. Cannot intercept `final` classes or `final` methods (because subclasses cannot override `final`), and runtime class generation requires reachability metadata for GraalVM native images.

---

### 3. Modern Java (17/21+) & Virtual Threads

* **Algebraic Data Modeling:**
  * `sealed` interfaces/classes restrict which subtypes can implement or extend them.
  * `record`s provide concise, shallowly immutable value carriers with generated constructors, accessors, `equals`, `hashCode`, and `toString`.
  * **Pattern Matching in `switch`** enables exhaustive type checks without `instanceof` casts—if a new permitted subtype is added to a `sealed` hierarchy, the compiler flags any unhandled `switch` statement.
* **Virtual Threads (Project Loom, Java 21):**
  * **Platform Threads** wrap OS threads 1:1 (~1 MB stack each); blocking on I/O leaves an expensive OS thread idle.
  * **Virtual Threads** are lightweight JVM-scheduled threads multiplexed onto a small pool of carrier platform threads. On blocking I/O, the JVM unmounts the virtual thread's stack to the heap so the carrier thread runs other work—scaling to hundreds of thousands of concurrent I/O-bound tasks.
  * **When They Degrade & Thread Pinning:** Virtual threads do **not** speed up CPU-bound tasks. In Java 21, entering a `synchronized` block and performing blocking I/O **pins** the virtual thread to its carrier OS thread, starving the carrier pool. Replace `synchronized` around I/O with `ReentrantLock` so the JVM can unmount cleanly.

---

### 4. Generics & Reusable API Design (PECS)

* **Invariance:** Java generics are invariant (`List<Integer>` is **not** a subtype of `List<Number>`).
* **PECS (Producer `extends`, Consumer `super`):**
  * **Producer (`List<? extends T>`):** Parameter supplies `T` instances to read from (e.g., `source` buffer). You cannot add elements to it (except `null`).
  * **Consumer (`List<? super T>`):** Parameter accepts `T` instances written into it (e.g., `destination` collection).
  * *Signature example:* `<T> void copyAll(List<? extends T> source, List<? super T> destination)` allows copying `List<Integer>` into `List<Number>` or `List<Object>`.

---

### 5. Primitive Obsession, Invariants & Defensive Coding

* **Primitive Obsession:** Using raw primitives (`String`, `long`) for domain concepts (e.g., `transfer(String fromId, String toId, long cents)`), allowing callers to swap parameters or pass invalid values without compile-time protection. Wrap them in domain value objects (`record AccountId(String value)`, `record Money(long cents)`).
* **Design by Contract:**
  * **Preconditions:** Validated at method entry (`Objects.requireNonNull`, `IllegalArgumentException`).
  * **Class Invariants:** Conditions that must hold across an object's entire lifetime—enforced inside a `record` compact constructor or class constructor.
  * **Post-conditions:** Guarantees about return state when a method completes.
* **Why `assert` Is Dangerous in Production:** Java's `assert` keyword is **disabled by default** unless the JVM starts with `-ea`. Never use `assert` for public API validation or security checks; reserve it only for expensive internal invariant checks during testing.

---

### 6. Undocumented APIs & Behavioral Inference

* **Inspecting Black-Box Libraries:** When vendor Javadoc is vague or wrong, verify runtime behavior using:
  * **`jstack` / Thread Dumps & Java Flight Recorder (JFR):** Detect `BLOCKED` threads on hidden `synchronized` monitors, synchronous socket I/O inside supposedly async methods, or unbounded internal thread pools.
  * **`javap -c`:** Disassemble `.class` bytecode to inspect locking, allocations, and exception paths.
* **Anti-Corruption Isolation:** Wrap third-party clients behind a domain-owned **Adapter** interface, enforce explicit timeouts, and isolate blocking calls inside a **bounded executor pool (Bulkhead)** so vendor stalls cannot exhaust application request threads.

---

### 7. Empirical Benchmarking & JVM Traps

* **Why Naive `System.nanoTime()` Loops Fail:**
  * **Cold Start / JIT Warmup:** HotSpot starts in interpreted mode before C2 compiles hot paths into optimized native code.
  * **Dead Code Elimination (DCE):** If a benchmark computes a result that is never read, the JIT removes the entire computation.
  * **Constant Folding & Loop Unrolling:** Constant inputs get precomputed once at JIT compile time.
* **JMH (Java Microbenchmark Harness):** Runs isolated JVM forks with dedicated warmup iterations and passes return values into a **`Blackhole`** (using `volatile` reads / compiler intrinsics) so the JIT cannot eliminate measured code.

---

### 8. Dependency & Build Management

* **Transitive Version Skew:** When multiple dependencies pull different versions of the same library, Maven resolves the **nearest definition** in the tree while Gradle resolves the **highest version**, risking runtime `NoSuchMethodError` or `ClassNotFoundException`.
* **Diagnosis & Enforcement:**
  * Run **`mvn dependency:tree -Dverbose -Dincludes=<groupId:artifactId>`** (or `./gradlew dependencyInsight`) to trace conflicting versions.
  * Lock versions globally via **`<dependencyManagement>`** or a **BOM** (Bill of Materials) rather than fragile local `<exclusions>`.
  * Add **`maven-enforcer-plugin`** (`dependencyConvergence` rule) to fail builds immediately on version conflicts.
* **Multi-Module Encapsulation:** In Gradle, declare internal dependencies with `implementation` instead of `api` so changes in an internal library do not force downstream consumer modules to recompile.

---

### 9. Clean Code & Patch Ownership

* **Clean Code Violations to Catch in Reviews:**
  * **Side-Effect Stream Mutation:** Mutating an external `ArrayList` inside `.forEach(...)` breaks thread safety (causing lost elements or `ArrayIndexOutOfBoundsException` if switched to `.parallelStream()`). Prefer pure `.map(...).toList()` pipelines.
  * **N+1 I/O Inside Loops:** Querying a database per element inside a stream instead of batching I/O.
  * **Swallowing Broad Exceptions:** Catching `Exception` and returning `null` hides failure root causes and triggers downstream `NullPointerException`s.
  * **Framework Leakage:** Passing `HttpServletRequest` or persistence entities into core domain logic.
* **Patch Ownership:** Merging a colleague's PR makes you jointly accountable for production behavior—verify edge-case tests, error handling, observability (logs/metrics), and safe rollback before approving.

---

### 10. Library Selection, Modern Runtimes & Stubs

* **Classic Spring Boot vs. Minimal Stacks:**
  * **Spring Boot:** Relies on runtime classpath scanning, reflection, and CGLIB proxies to deliver rich auto-configuration, security, and observability out of the box—trading higher RAM (~300+ MB) and slower startup for rapid development.
  * **Minimal Stack (e.g., Javalin + JDK `HttpClient` + Jackson):** Explicit wiring, tiny footprint, and fast startup, but requires building operational plumbing manually.
* **Modern Low-Footprint JVM Runtimes:**
  * **Micronaut & Quarkus:** Shift dependency injection, configuration parsing, and AOP proxy generation from **runtime to compile/build time**, cutting startup to <1s and slashing RAM without leaving the JVM ecosystem.
  * **GraalVM Native Image (AOT):** Compiles bytecode ahead-of-time into a standalone native executable (~20–50 ms startup, ~30–60 MB RAM). Operates under a **closed-world assumption** (requiring build-time reachability metadata for reflection/proxies), incurs slower CI builds, and often has lower peak throughput than a warmed-up HotSpot JIT for sustained high-load services.
* **Stubs for Parallel Development:** Define a shared interface first and implement a deterministic **Stub** returning canned responses (and simulated error cases) so workflow development and testing proceed without waiting for the real external client.

---

## Study Links

* Java Performance & JVM Memory Layout (Shipilëv): https://shipilev.net/jvm/objects-inside-out/
* `fastutil` Primitive Collections: https://fastutil.di.unimi.it/
* Project Loom / Virtual Threads (JEP 444): https://openjdk.org/jeps/444
* Effective Java (Joshua Bloch) — Generics (PECS) & Defensive Copies
* Java Microbenchmark Harness (JMH): https://github.com/openjdk/jmh
* Maven Dependency Convergence Enforcer: https://maven.apache.org/enforcer/enforcer-rules/dependencyConvergence.html
* Quarkus Architecture: https://quarkus.io/vision/
* Micronaut Compile-Time DI: https://docs.micronaut.io/latest/guide/
* GraalVM Native Image Basics: https://www.graalvm.org/latest/reference-manual/native-image/