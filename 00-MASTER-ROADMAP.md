# Java Senior / Mid-Senior Interview — Master Study Roadmap & Knowledge Graph

Target role: Senior/Mid-Senior Java Spring Boot Microservices Developer · Starting point: 4 YOE, Java 8 familiarity · Sequence: Module 1 → 6, do not skip ahead.

Legend: every micro-topic carries a `[Cross-Links]` tag naming the modules/topics it causally affects. Open `mindmaps/markmap-java-roadmap.html` in a browser for the interactive, zoomable version.

## How To Use This Roadmap
- Say `Teach <Topic ID>` (e.g. `Teach 1.7`) to generate an in-depth note, two Mermaid diagrams, cross-module correlations, flashcards, and a mind map refresh.
- Study order is strictly sequential; `[Cross-Links]` tags tell you which earlier/later nodes to revisit.
- A topic is complete when its status line changes from `[ ]` to `[x]` and the mind map has been regenerated.

## Module 0: Foundations (Basics First — Start Here)

### 0.0 Java Foundations
- [x] Status: Studied — note: `module-0-foundations/notes/0.0-java-foundations.md`
- Java program structure, `javac` → bytecode → JVM, classpath
  - [Cross-Links] → **1.3** classloading and Metaspace build on this; → **6.1** agent config is just another text-based toolchain.
- Variables, primitives vs references, autoboxing
  - [Cross-Links] → **1.1** primitive streams avoid boxing; → **1.2** collections store references only.
- OOP: class, object, encapsulation, inheritance, polymorphism, abstraction
  - [Cross-Links] → **5.1** SOLID is the disciplined version of these four words; → **2.1** Spring beans are objects managed by a container.
- Interfaces vs abstract classes, `static` / `final`
  - [Cross-Links] → **1.1** functional interfaces are single-method interfaces; → **5.2** Strategy pattern relies on the interface seam.
- Generics basics and type erasure intuition
  - [Cross-Links] → **1.1** `Function<T,R>` and `Optional<T>`; → **1.2** `List<T>` and `Map<K,V>`.
- Collections basics: `List`, `Set`, `Map`, `ArrayList` vs `LinkedList`
  - [Cross-Links] → **1.2** HashMap treeification and ConcurrentHashMap; → **3.5** Redis data structures mirror these shapes.
- Exceptions: checked vs unchecked, try-with-resources
  - [Cross-Links] → **2.3** `@RestControllerAdvice` + `ProblemDetail`; → **3.4** unclosed JDBC resources cause pool leaks.
- Threads basics: `Thread`, `Runnable`, `start()` vs `run()`
  - [Cross-Links] → **1.4** thread lifecycle and executors; → **1.7** virtual threads are threads without the cost.

## Module 1: Core Java Revision & Modern Java (Java 8 → 11 → 17 → 21 LTS)

### 1.1 Java 8 Deep Revision
- [x] Status: Studied (2026-12-02) — note: `module-1-core-java-modern-java/notes/1.1-java-8-deep-revision.md`
- [Cross-Links] (discovered in session 1.1) → **2.6** benchmark warm-up with JMH and keep strategy lambdas mockable in `@WebMvcTest`; → **4.5** Resilience4j recovery order must match `exceptionally`/`whenComplete` ordering.
- Lambda internals (`invokedynamic`, no anonymous-class bytecode)
  - [Cross-Links] → **1.4** JMM: captured variables must be effectively final to be safely published across threads; → **5.2** Strategy pattern becomes a one-line lambda injected via Spring `Map<String, Strategy>`; → **2.3** `@Transactional` self-invocation still applies when the lambda body is executed inside the target class.
- Functional Interfaces (`Function`, `Consumer`, `Supplier`, `Predicate`, custom `@FunctionalInterface`)
  - [Cross-Links] → **6.3** Spring AI `FunctionCallback` maps a Java functional interface to an LLM-callable tool; → **2.2** `@Conditional` registrations defer bean creation through supplier-style callbacks.
- Stream API pipeline execution: intermediate vs terminal operations, laziness
  - [Cross-Links] → **3.3** JPA `Stream<Entity>` holds a JDBC connection open while iterating, so it directly consumes **3.4** HikariCP pool capacity; → **5.3** token-bucket rate limiters can be modeled as lazy streams.
- Stream short-circuiting (`findFirst`, `anyMatch`, `limit`) and ordered vs unordered sources
  - [Cross-Links] → **3.1** early-exit queries reduce index scan cost; → **4.3** Kafka batch consumers short-circuit on a poison record and route it to a DLQ instead of reprocessing the whole poll.
- `Optional` anti-patterns (`get()`, `isPresent()` chains, Optional as a field/parameter)
  - [Cross-Links] → **6.3** LLM structured-output parsers should return `Optional.empty()` for missing fields, never null; → **3.3** Java Record DTO projections pair naturally with Optional return types.
- `CompletableFuture` chaining, composition, and exception handling (`thenCompose` vs `thenApply`, `exceptionally`, `handle`)
  - [Cross-Links] → **4.2** `WebClient` returns `Mono` (lazy, cancellable) while `RestClient` is synchronous — compare composition semantics; → **4.5** Resilience4j decorators wrap completion stages; → **2.5** async security filters must propagate context across stages.

### 1.2 Collections Framework Internals
- [ ] Status: not studied
- `HashMap` internals: hash function, bucket array, load factor, resizing, Java 8 treeification (TREEIFY_THRESHOLD=8)
  - [Cross-Links] → **3.1** B-Tree index trades treeification for disk-page locality; → **5.3** consistent hashing avoids the full rehash storm that a HashMap resize causes.
- Hash collisions and equals/hashCode contract (why mutable keys break lookups)
  - [Cross-Links] → **3.4** cache keys built from mutable DTOs silently miss Redis/Hibernate 2nd-level cache; → **1.6** Records get value-based equals/hashCode for free.
- `ConcurrentHashMap`: Java 7 segments vs Java 8 CAS + synchronized bins, `computeIfAbsent`
  - [Cross-Links] → **1.4** happens-before guarantees make visibility explicit; → **3.3** Hibernate 2nd-level cache region concurrency; → **4.5** in-JVM rate-limiter counter maps.
- `CopyOnWriteArrayList` and when copy-on-write is correct (read-heavy, rarely mutated)
  - [Cross-Links] → **2.1** `BeanPostProcessor` lists are registered at startup then only read; → **6.3** Spring AI advisor chains are immutable after context refresh.
- `BlockingQueue` implementations (`ArrayBlockingQueue`, `LinkedBlockingQueue`, `SynchronousQueue`, `PriorityBlockingQueue`)
  - [Cross-Links] → **1.4** `ExecutorService` delegates its work queue here; → **2.4** Tomcat's accept/backlog queue; → **4.3** producer buffer before Kafka send.
- `Comparable` vs `Comparator` and stable sorting
  - [Cross-Links] → **2.4** Spring Data `Sort` objects become SQL `ORDER BY`; → **3.1** composite index column order must match the Comparator chain or the index is unusable.

### 1.3 JVM & Memory Management
- [ ] Status: not studied
- Heap structure: Eden, Survivor S0/S1, Old Gen, promotion thresholds, allocation rate
  - [Cross-Links] → **3.4** long-lived pooled connections promote to Old Gen, so a pool leak becomes a full-GC event; → **2.6** Actuator `jvm.memory.used` metrics.
- Metaspace vs PermGen, class metadata, classloader leaks
  - [Cross-Links] → **2.3** CGLIB proxies generate classes per bean, so runaway proxy creation exhausts Metaspace; → **2.6** repeated `@SpringBootTest` contexts leak loaders.
- Stack vs Heap: frames, local variables, escape analysis
  - [Cross-Links] → **1.7** virtual thread stacks are heap-allocated continuations, not native stacks; → **1.4** deep recursion vs `StackOverflowError`.
- Garbage collectors: G1GC (regions, humongous objects, pause target) vs ZGC (colored pointers, load barriers, sub-ms pauses)
  - [Cross-Links] → **5.3** latency SLO design; → **2.6** Micrometer GC pause histograms feed alerting; → **4.5** circuit-breaker trip thresholds should reflect real pause times.
- Memory leaks in Java: static maps, unclosed resources, listener leaks, classloader leaks
  - [Cross-Links] → **1.4** `ThreadLocal` values retained by pooled threads; → **3.3** detached entities accumulating in a persistence context; → **3.4** HikariCP `leakDetectionThreshold`.
- Thread dumps and heap dumps analysis basics (`jcmd`, `jstack`, MAT, async-profiler)
  - [Cross-Links] → **2.4** Tomcat thread-pool exhaustion diagnosis; → **3.4** pool starvation confirmation; → **1.7** pinning detection in virtual-thread dumps.

### 1.4 Multithreading & Concurrency
- [ ] Status: not studied
- Thread lifecycle: NEW → RUNNABLE → BLOCKED → WAITING → TIMED_WAITING → TERMINATED
  - [Cross-Links] → **2.4** Tomcat worker threads cycle through these states under load; → **4.3** Kafka consumer rebalance pauses threads in WAITING.
- `volatile` vs `synchronized` vs `ReentrantLock` (visibility, mutual exclusion, fairness, condition queues)
  - [Cross-Links] → **1.7** `synchronized` causes virtual-thread pinning, so replace with `ReentrantLock`; → **3.2** pessimistic DB locking is the cross-process analogue.
- Java Memory Model: happens-before, `final` field semantics, safe publication
  - [Cross-Links] → **3.3** Hibernate 1st-level cache is not thread-safe; → **5.3** CAP visibility vs consistency trade-off; → **4.4** outbox event visibility after commit.
- `ExecutorService` thread pools: core/max size, queue types, rejection policies, `ForkJoinPool`
  - [Cross-Links] → **2.4** Spring `@Async` executor configuration; → **3.4** HikariCP sizing must align with pool thread count (threads × per-thread connections); → **4.5** Resilience4j bulkhead is the modern isolation primitive.
- `ThreadLocal` and its memory-leak risks in pooled-thread environments
  - [Cross-Links] → **2.3** Spring transaction context and **2.5** `SecurityContextHolder` are ThreadLocal-based — remove() is mandatory; → **1.7** virtual threads invalidate the "one request = one platform thread" assumption.

### 1.5 Java 11 LTS Upgrades
- [ ] Status: not studied
- Local-Variable Type Inference (`var`): rules, limitations, readability boundaries
  - [Cross-Links] → **6.3** inferred types in structured-output mapping; → **1.6** Records keep types explicit where `var` would obscure them.
- Standard `HttpClient`: sync vs async, `HttpRequest.BodyPublishers`, `CompletableFuture` integration
  - [Cross-Links] → **4.2** evolutionary path to Spring 6 `RestClient` / `WebClient`; → **4.5** timeout settings must mirror Resilience4j `TimeLimiter`.
- New `String` and `Files` utility methods (`isBlank`, `lines`, `repeat`, `readString`, `writeString`)
  - [Cross-Links] → **2.2** externalized configuration file parsing; → **6.3** prompt-template loading from disk.
- Nest-Based Access Control (nestmates, removing synthetic accessors)
  - [Cross-Links] → **5.2** Builder pattern with nested static classes; → **2.1** generated proxy classes accessing private members.

### 1.6 Java 17 LTS Upgrades
- [ ] Status: not studied
- Records: canonical constructor, compact constructor validation, immutability, DTO usage
  - [Cross-Links] → **3.3** Spring Data DTO projections map directly into Records; → **6.3** LLM structured output deserializes to Records; → **3.4** Records make stable cache keys.
- Sealed Classes and Interfaces: `permits`, exhaustiveness, domain modelling
  - [Cross-Links] → **5.2** closed Strategy hierarchies; → **1.7** pattern matching for switch achieves exhaustive compile-time handling.
- Pattern Matching for `instanceof`
  - [Cross-Links] → **5.2** replaces manual Visitor/type-check chains in polymorphic dispatch.
- Switch Expressions: arrow syntax, `yield`, multi-label cases
  - [Cross-Links] → **1.7** extended to pattern matching for switch over sealed types.
- Text Blocks (`"""`): indentation stripping, escaping
  - [Cross-Links] → **2.2** embedded YAML/JSON config snippets; → **6.3** multi-line prompt templates.
- Helpful `NullPointerExceptions` (precise offending variable in the message)
  - [Cross-Links] → **2.6** faster root-cause analysis in Actuator error responses; → **3.3** null entity references behind `LazyInitializationException`.

### 1.7 Java 21 LTS Upgrades
- [ ] Status: not studied
- Virtual Threads (Project Loom): carrier threads, continuation mounting/unmounting, scheduler
  - [Cross-Links] → **2.4** Tomcat virtual-thread executor lifts the platform-thread ceiling, so the bottleneck moves to **3.4** HikariCP pool size → **4.5** Resilience4j bulkheads and **4.2** downstream timeouts become the new guardrails.
- Virtual-thread pinning: `synchronized`, native methods, and `ReentrantLock` remediation
  - [Cross-Links] → **1.4** replace `synchronized` with `ReentrantLock`; → **2.3** transaction/proxy boundaries must not hold locks across unmount points.
- Sequenced Collections: `SequencedCollection`, `SequencedSet`, `SequencedMap`, `reversed()`
  - [Cross-Links] → **2.4** cursor-based pagination and stable sort order; → **3.1** ordered index scans.
- Record Patterns: destructuring Records in `instanceof` and `switch`
  - [Cross-Links] → **1.6** Records as DTOs; → **6.3** decompose LLM structured-output objects without boilerplate getters.
- Pattern Matching for `switch` (finalized in Java 21)
  - [Cross-Links] → **1.6** sealed hierarchies get exhaustive handling; → **5.2** Strategy selection via type instead of if-else chains.

## Module 2: Spring Core & Spring Boot 3.x In-Depth

### 2.1 Spring Core & IoC Internals
- [ ] Status: not studied
- `BeanFactory` vs `ApplicationContext`: lazy vs eager instantiation, extra infrastructure beans
  - [Cross-Links] → **2.2** auto-configuration requires the full `ApplicationContext` event machinery; → **2.6** test slices start a minimal context.
- Bean lifecycle: instantiation → populate properties → `Aware` callbacks → `BeanPostProcessor` → `@PostConstruct` → `InitializingBean` → destruction
  - [Cross-Links] → **2.3** AOP proxies are created in the `BeanPostProcessor` phase; → **3.4** HikariCP bean initialization order matters for early JPA access.
- `BeanNameAware`, `BeanFactoryAware`, `ApplicationContextAware` and why `Aware` interfaces are a smell
  - [Cross-Links] → **5.1** Dependency Inversion violation; → **5.2** prefer injection over service-locator style.
- Bean scopes (singleton, prototype, request, session) and scoped proxies
  - [Cross-Links] → **2.5** request-scoped `SecurityContextHolder`; → **1.4** ThreadLocal vs scoped-proxy correlation; → **2.4** request-scoped beans must not outlive the Tomcat request thread.

### 2.2 Spring Boot Auto-Configuration
- [ ] Status: not studied
- How `@SpringBootApplication` works: `@SpringBootConfiguration`, `@EnableAutoConfiguration`, `@ComponentScan`
  - [Cross-Links] → **2.1** context refresh triggers bean lifecycle; → **2.6** `@SpringBootTest` reuses the same bootstrap.
- `@Conditional` family (`@ConditionalOnClass`, `@ConditionalOnMissingBean`, `@ConditionalOnProperty`)
  - [Cross-Links] → **2.3** user-defined beans suppress auto-config via `@ConditionalOnMissingBean`; → **4.5** simple in-memory vs Redis config switching by property.
- `AutoConfiguration.imports` (Spring Boot 3) vs legacy `spring.factories`
  - [Cross-Links] → **2.1** `BeanPostProcessor` registration order; → **6.2** custom Spring Boot starter skills can generate these files.
- Externalized configuration & profiles: `@ConfigurationProperties` vs `@Value`, property precedence, `application-{profile}.yml`
  - [Cross-Links] → **4.5** centralized config server refreshes these properties; → **3.4** HikariCP sizing comes from here; → **6.3** AI model API keys injected through the same mechanism.

### 2.3 Spring AOP & Proxies
- [ ] Status: not studied
- JDK Dynamic Proxy vs CGLIB: interface-based vs subclass-based, final classes/methods, ExposeProxy
  - [Cross-Links] → **1.3** CGLIB class generation fills Metaspace; → **2.1** proxies are built at the `BeanPostProcessor` stage; → **1.6** Records are final, so CGLIB cannot proxy them.
- AspectJ pointcuts, advice types, `@Around` ordering, `@EnableAspectJAutoProxy`
  - [Cross-Links] → **2.6** Mockito struggles with proxied beans; → **5.2** Decorator/Proxy pattern in Spring clothing.
- **The `@Transactional` self-invocation trap** — internal calls bypass the proxy
  - [Cross-Links] → **3.2** transaction boundaries determine lock duration and isolation; → **5.2** extract to another bean or use `AopContext.currentProxy()`.
- Exception handling with `@RestControllerAdvice` and `ProblemDetail` (RFC 7807)
  - [Cross-Links] → **2.4** content negotiation determines the error payload shape; → **4.5** API Gateway error mappings should mirror the same schema; → **2.6** Micrometer tags error types for SLOs.

### 2.4 Web Layer & REST Best Practices
- [ ] Status: not studied
- Embedded Tomcat thread model: acceptor, poller, worker threads, virtual threads in Boot 3.2+
  - [Cross-Links] → **1.7** virtual threads remove the carrier-thread ceiling and expose **3.4** HikariCP pool starvation as the real bottleneck; → **4.5** bulkhead limits replace thread-pool isolation.
- Request lifecycle through `DispatcherServlet`: `HandlerMapping`, `HandlerAdapter`, `ViewResolver`/`HttpMessageConverter`
  - [Cross-Links] → **2.3** proxy-based advice wraps the handler; → **2.5** `SecurityFilterChain` sits before the servlet.
- Validation with `jakarta.validation` (`@Valid`, `@Validated`, `@NotNull`, custom constraints, method validation)
  - [Cross-Links] → **3.3** entity constraints vs DTO constraints; → **2.3** validation failures map to `ProblemDetail` responses.
- Pagination and sorting (`Pageable`, `Sort`, keyset/cursor vs offset pagination)
  - [Cross-Links] → **3.1** offset pagination degrades on deep pages without a covering index; → **1.2** Comparator chain determines index usability.
- Content negotiation (JSON, XML, `produces`/`consumes`, `HttpMessageConverter`)
  - [Cross-Links] → **2.3** RFC 7807 `ProblemDetail` is JSON-specific; → **4.2** Feign/RestClient must declare matching media types.
- API versioning strategies (URI path, query param, header, media type) and deprecation
  - [Cross-Links] → **4.5** API Gateway routes by version prefix; → **6.3** OpenAPI-generated clients bind to a specific version.

### 2.5 Spring Security 6
- [ ] Status: not studied
- `SecurityFilterChain` architecture replacing `WebSecurityConfigurerAdapter`
  - [Cross-Links] → **2.4** filter chain is registered ahead of `DispatcherServlet`; → **2.6** `@SpringBootTest` + `MockMvc` security setup.
- `DelegatingFilterProxy`, `FilterChainProxy`, and filter ordering (`OncePerRequestFilter`)
  - [Cross-Links] → **2.3** AOP advice order relative to security filters; → **2.4** Tomcat request lifecycle entry point.
- Stateless JWT authentication flow (filter, `AuthenticationManager`, `SecurityContextHolder`)
  - [Cross-Links] → **1.4** SecurityContext is ThreadLocal-based → with **1.7** virtual threads, context propagation must be explicit.
- RBAC with `@PreAuthorize`, method security, and expression-based authorization
  - [Cross-Links] → **2.3** method security is another AOP proxy layer; → **5.1** separation of authentication and authorization concerns.
- OAuth2 / OIDC Resource Server basics (JWT decoder, issuer URI, scopes vs authorities)
  - [Cross-Links] → **4.5** API Gateway validates tokens before routing; → **4.2** downstream service-to-service calls propagate bearer tokens.
- CORS vs CSRF: when each applies in a stateless SPA/mobile architecture
  - [Cross-Links] → **4.5** Gateway-level CORS policy; → **2.4** preflight requests bypass the controller layer.

### 2.6 Testing & Observability
- [ ] Status: not studied
- JUnit 5: lifecycle, parameterized tests, assertions, `@Nested`, extensions
  - [Cross-Links] → **5.1** testability drives design; → **2.3** self-invocation bugs need an integration-style test.
- Mockito: mocking vs stubbing, `@MockBean`, argument captors, spy pitfalls with proxies
  - [Cross-Links] → **2.3** AOP-proxied beans break naive `spy()` usage; → **4.2** mock Feign/RestClient calls in contract tests.
- `@SpringBootTest` vs `@WebMvcTest` vs `@DataJpaTest` and Testcontainers
  - [Cross-Links] → **1.3** repeated contexts cause Metaspace/classloader leaks; → **3.3** `@DataJpaTest` exposes the N+1 query problem; → **3.5** Redis Testcontainer for cache tests.
- Spring Boot Actuator: health, info, metrics endpoints, custom health indicators
  - [Cross-Links] → **4.5** Kubernetes liveness/readiness probes target Actuator; → **3.4** HikariCP metrics exposed here.
- Micrometer: counters, timers, tags, Prometheus registry, SLO-oriented metrics
  - [Cross-Links] → **1.3** GC pause timers; → **4.5** circuit-breaker state metrics; → **5.3** RED/USE method for metric design.
- Distributed tracing with OpenTelemetry / Zipkin: trace IDs, spans, context propagation
  - [Cross-Links] → **4.3** Kafka headers carry trace context across async boundaries; → **4.2** `RestClient`/`WebClient` interceptors inject headers; → **1.4** ThreadLocal-based context breaks on virtual threads.

## Module 3: Databases, Persistence & Caching

### 3.1 SQL & Database Internals
- [ ] Status: not studied
- ACID properties and how a database enforces each (WAL, undo/redo logs, locking)
  - [Cross-Links] → **3.2** isolation levels trade consistency for concurrency; → **4.4** Saga trades ACID for eventual consistency across services.
- Indexing: B-Tree structure, clustered vs non-clustered, covering indexes, write amplification
  - [Cross-Links] → **1.2** HashMap treeification is the in-memory analogue; → **3.4** write amplification lowers effective pool throughput.
- Composite index column order (leftmost prefix rule) and cardinality
  - [Cross-Links] → **1.2** Comparator chain must match column order; → **2.4** multi-column `Sort` requests.
- Query execution plans with `EXPLAIN ANALYZE`: seq scan vs index scan, nested loop vs hash join
  - [Cross-Links] → **3.3** the standard way to prove an N+1 problem; → **3.4** long plans hold HikariCP connections longer.
- Normalization vs denormalization and when to break the rules for read performance
  - [Cross-Links] → **4.1** database-per-service forces controlled duplication; → **4.4** CQRS read models are intentionally denormalized.

### 3.2 Transactions & Locking
- [ ] Status: not studied
- Isolation levels: Read Uncommitted, Read Committed, Repeatable Read, Serializable
  - [Cross-Links] → **3.1** ACID 'I' implementation; → **4.4** distributed Sagas cannot provide true serializability across services.
- Dirty reads, non-repeatable reads, phantom reads (with a comparison table in the note)
  - [Cross-Links] → **3.3** Hibernate 1st-level cache can hide repeatable-read effects inside one persistence context.
- Optimistic locking (`@Version`) vs pessimistic locking (`SELECT ... FOR UPDATE`) — comparison table
  - [Cross-Links] → **4.4** outbox pattern needs atomic write + event publish; → **5.4** e-commerce inventory concurrency case study; → **3.4** pessimistic locks hold pool connections longer.
- Deadlocks: detection, lock ordering, timeout strategies
  - [Cross-Links] → **4.2** retry with idempotency keys must handle deadlock rollbacks; → **4.5** Resilience4j Retry config.
- Transaction boundaries in Spring: `@Transactional` propagation, rollback rules, read-only hints
  - [Cross-Links] → **2.3** self-invocation trap invalidates the boundary; → **1.4** ThreadLocal-bound transaction context; → **3.4** boundary length directly sets connection hold time.

### 3.3 Spring Data JPA & Hibernate Internals
- [ ] Status: not studied
- Entity lifecycle states: Transient, Persistent, Detached, Removed and the persistence context
  - [Cross-Links] → **3.2** dirty checking flushes at transaction commit; → **3.4** 1st-level cache is the persistence context.
- Dirty checking and flush modes (`AUTO`, `COMMIT`, `MANUAL`), `@DynamicUpdate`
  - [Cross-Links] → **3.1** unnecessary UPDATEs create index write amplification; → **3.4** longer flush = longer connection hold.
- Lazy vs Eager loading and `LazyInitializationException` (Open Session in View trade-offs)
  - [Cross-Links] → **2.4** OSIV keeps a session/connection open for the whole request → **3.4** HikariCP starvation.
- **The N+1 Query Problem**: detection, `JOIN FETCH`, `@EntityGraph`, `BatchSize`
  - [Cross-Links] → **3.1** confirm with `EXPLAIN ANALYZE`; → **3.4** N+1 multiplies connection hold time; → **2.6** `@DataJpaTest` + SQL statement counting.
- DTO Projections with Java Records (interface-based vs class-based)
  - [Cross-Links] → **1.6** Records are the ideal projection target; → **6.3** same Records serve as LLM structured-output types.
- Hibernate 2nd-level cache and query cache (when it hurts more than it helps)
  - [Cross-Links] → **3.5** Redis as a distributed 2nd-level cache; → **1.2** `ConcurrentHashMap` concurrency model underneath.

### 3.4 Connection Pooling & Caching
- [ ] Status: not studied
- HikariCP sizing formula (`connections = ((core_count * 2) + effective_spindle_count)`), pool starvation, timeouts
  - [Cross-Links] → **1.7** virtual threads make far more concurrent requests possible, so the pool becomes the hard ceiling → **2.4** Tomcat threads; → **3.2** long transactions hold connections; → **4.5** bulkhead protects the pool.
- HikariCP leak detection, `maximumPoolSize`, `connectionTimeout`, `idleTimeout`
  - [Cross-Links] → **1.3** heap dumps identify leaked connection holders; → **2.6** Actuator exposes pool metrics.
- Hibernate 1st-level vs 2nd-level cache: scope, eviction, staleness risks
  - [Cross-Links] → **3.5** cache-aside with Redis for cross-node consistency; → **3.3** persistence context lifetime.

### 3.5 Redis & NoSQL
- [ ] Status: not studied
- Redis data structures (String, Hash, List, Set, Sorted Set, Streams) and use-case mapping
  - [Cross-Links] → **4.3** Redis Streams as a lightweight Kafka alternative; → **4.4** Sorted Sets for outbox ordering.
- Caching strategies: Cache-Aside, Write-Through, Write-Behind (comparison table)
  - [Cross-Links] → **3.4** pool pressure changes under cache stampede; → **4.4** write-behind resembles the outbox pattern's async publish.
- Cache stampede, penetration, breakdown, and mitigation (lock, bloom filter, TTL jitter)
  - [Cross-Links] → **4.5** Resilience4j RateLimiter/Bulkhead as the second line of defense; → **3.1** bloom filter as an index-like guard.
- Distributed locks with Redis (Redlock controversy, fencing tokens)
  - [Cross-Links] → **3.2** DB pessimistic locking comparison; → **5.4** e-commerce inventory concurrency case study.
- MongoDB basics and when to choose a Document DB over an RDBMS
  - [Cross-Links] → **4.1** database-per-service lets each service pick its store; → **3.1** join vs embedding trade-off.

## Module 4: Microservices Architecture & Distributed Systems

### 4.1 Microservices Decomposition
- [ ] Status: not studied
- Monolith → Microservices migration with the Strangler Fig pattern
  - [Cross-Links] → **4.5** API Gateway routes incremental slices to new services; → **3.1** keep shared schema temporarily during migration.
- Bounded contexts and DDD basics (ubiquitous language, aggregates, anti-corruption layer)
  - [Cross-Links] → **5.1** SRP at the service boundary; → **5.2** Aggregate as a consistency boundary.
- Database-per-Service pattern and the end of cross-service joins
  - [Cross-Links] → **4.4** Sagas and outbox replace distributed joins; → **3.1** deliberate data duplication; → **3.5** each service chooses its own store.

### 4.2 Synchronous Communication
- [ ] Status: not studied
- `RestClient` vs `WebClient` vs Spring Cloud OpenFeign (blocking vs reactive vs declarative)
  - [Cross-Links] → **1.5** `HttpClient` is the foundation; → **1.1** `CompletableFuture` vs Reactor composition; → **1.7** virtual threads make blocking clients cheap again.
- Timeouts: connect, read, and whole-request (`TimeLimiter`) configuration
  - [Cross-Links] → **4.5** Resilience4j `TimeLimiter`; → **3.4** downstream timeouts must be shorter than the caller's connection hold time.
- Retries and exponential backoff with jitter
  - [Cross-Links] → **4.5** Resilience4j Retry / CircuitBreaker interaction; → **4.3** at-least-once delivery means consumers must deduplicate.
- Idempotency Keys for safe retries (store-and-replay pattern)
  - [Cross-Links] → **4.4** outbox events are also at-least-once; → **3.2** optimistic `@Version` detects duplicate updates; → **5.4** order-creation case study.

### 4.3 Asynchronous Event-Driven Architecture
- [ ] Status: not studied
- Kafka architecture: brokers, topics, partitions, consumer groups, offsets, rebalancing
  - [Cross-Links] → **4.1** bounded contexts communicate by events; → **1.2** partition ordering vs `BlockingQueue` FIFO semantics.
- Partition keys, ordering guarantees, and consumer lag
  - [Cross-Links] → **5.3** consistent hashing determines partition routing; → **5.4** order events must stay ordered per order ID.
- Delivery semantics: at-most-once, at-least-once, exactly-once (comparison table)
  - [Cross-Links] → **4.2** idempotency keys tame at-least-once duplicates; → **4.4** outbox gives effective exactly-once side effects.
- Dead Letter Topics (DLQ), poison pills, and replay strategy
  - [Cross-Links] → **1.1** short-circuiting on a bad record; → **2.6** trace ID propagation into the DLQ message.
- Consumer rebalancing, `max.poll.records`, and `session.timeout.ms` tuning
  - [Cross-Links] → **1.4** thread WAITING states during rebalance; → **3.4** DB writes during rebalance hold pool connections.

### 4.4 Distributed Data Patterns
- [ ] Status: not studied
- Saga Pattern: choreography vs orchestration (comparison table)
  - [Cross-Links] → **3.2** local ACID transactions per step; → **5.4** e-commerce order/inventory case study.
- **Transactional Outbox Pattern** with Debezium/CDC
  - [Cross-Links] → **3.2** event row inserted in the same local transaction; → **4.3** CDC publishes at-least-once to Kafka; → **1.4** happens-before guarantees after commit.
- CQRS: Command Query Responsibility Segregation and read-model projection
  - [Cross-Links] → **3.1** denormalized read tables; → **3.5** Redis read model; → **4.3** projection consumes the event stream.
- Idempotent consumers and deduplication stores
  - [Cross-Links] → **4.2** idempotency keys; → **3.5** Redis SETNX as a dedup store; → **4.3** at-least-once delivery reality.

### 4.5 Cloud-Native Infrastructure & Resilience
- [ ] Status: not studied
- Spring Cloud Gateway: routes, predicates, filters, rate limiting
  - [Cross-Links] → **2.4** request lifecycle before `DispatcherServlet`; → **5.3** token-bucket algorithm at the edge; → **2.5** centralized JWT validation.
- Service Discovery: Eureka vs Kubernetes DNS / headless services
  - [Cross-Links] → **4.2** client-side load balancing in OpenFeign; → **5.3** L4/L7 load balancing.
- Resilience4j: Circuit Breaker, Bulkhead, Rate Limiter, Time Limiter, Retry
  - [Cross-Links] → **1.4** bulkhead replaces ExecutorService isolation; → **3.4** bulkhead protects HikariCP; → **4.2** retry and timeout composition order.
- Centralized configuration: Spring Cloud Config / Kubernetes ConfigMaps & Secrets, refresh scope
  - [Cross-Links] → **2.2** `@ConfigurationProperties` refresh behavior; → **6.3** model endpoints and keys externalized.
- Containerization & Kubernetes deployment basics for Java (image layers, memory limits, probes)
  - [Cross-Links] → **1.3** heap sizing vs container memory limits (MaxRAMPercentage); → **2.6** Actuator liveness/readiness probes.

## Module 5: Software Architecture (ISA) & System Design (4 YOE Level)

### 5.1 SOLID & Clean Code
- [ ] Status: not studied
- Single Responsibility Principle with real Spring Boot refactoring examples
  - [Cross-Links] → **4.1** bounded context is SRP at service scale; → **2.3** fat service classes hide AOP boundaries.
- Open/Closed Principle: extension without modification via interfaces and Spring plugins
  - [Cross-Links] → **5.2** Strategy pattern with `Map<String, Strategy>` injection; → **2.2** auto-configuration extends behavior without touching core code.
- Liskov Substitution Principle: contracts, preconditions, and surprising subclasses
  - [Cross-Links] → **5.2** Template Method vs Strategy hierarchy design; → **1.6** sealed types enforce valid substitutions.
- Interface Segregation: narrow client-specific interfaces
  - [Cross-Links] → **4.2** separate client interfaces per downstream service; → **2.6** test doubles become smaller.
- Dependency Inversion: depend on abstractions, constructor injection, ports & adapters
  - [Cross-Links] → **2.1** IoC container is the mechanism; → **6.3** Spring AI abstractions keep LLM vendor swappable.

### 5.2 Design Patterns in Java/Spring
- [ ] Status: not studied
- Singleton: Spring singleton bean scope vs GoF singleton, thread-safety pitfalls
  - [Cross-Links] → **2.1** default bean scope; → **1.4** double-checked locking and volatile.
- Factory / Abstract Factory and Spring's `FactoryBean`
  - [Cross-Links] → **2.2** `@Conditional` factories for auto-configuration; → **6.3** `ChatClient` builder factories.
- Builder pattern: Lombok `@Builder`, canonical constructors, telescoping constructor problem
  - [Cross-Links] → **1.6** Records + compact constructor for validation; → **6.3** prompt/model option builders.
- Strategy pattern: eliminating if-else chains with Spring `Map<String, Strategy>` injection
  - [Cross-Links] → **1.1** lambdas as strategies; → **1.6** sealed hierarchies; → **5.1** Open/Closed in practice.
- Observer pattern: Spring events, `@EventListener`, `@TransactionalEventListener`
  - [Cross-Links] → **4.4** outbox publishes after commit; → **3.2** transaction phase coupling.
- Decorator pattern: Spring's `HttpMessageConverter` / wrapper chains
  - [Cross-Links] → **2.4** converter customization; → **4.5** Resilience4j decorators.
- Proxy pattern: JDK/CGLIB proxies, `ProxyFactoryBean`, remote proxies
  - [Cross-Links] → **2.3** AOP implementation; → **5.2** Feign client is a remote proxy.
- Template Method: `JdbcTemplate`, `RestTemplate` callbacks, inheritance hooks
  - [Cross-Links] → **3.1** `JdbcTemplate` vs Hibernate trade-off; → **5.1** Liskov constraints on subclass hooks.

### 5.3 System Design Fundamentals
- [ ] Status: not studied
- Vertical vs horizontal scaling, statelessness, shared-nothing architecture
  - [Cross-Links] → **4.1** service decomposition enables independent scaling; → **1.4** ThreadLocal state blocks horizontal scaling.
- Load balancers: L4 vs L7, algorithms (round robin, least connections, consistent hashing)
  - [Cross-Links] → **4.5** Gateway is an L7 LB; → **5.3** consistent hashing below; → **1.2** HashMap resize analogy.
- CAP Theorem and PACELC: choosing CP vs AP under partition
  - [Cross-Links] → **4.3** Kafka delivery semantics; → **3.5** Redis vs DB consistency choice; → **4.4** Saga accepts eventual consistency.
- Consistent hashing: virtual nodes, minimal key remapping
  - [Cross-Links] → **4.3** Kafka partition assignment; → **3.5** Redis sharding; → **5.3** load balancer routing.
- CDN: edge caching, cache invalidation, static vs dynamic acceleration
  - [Cross-Links] → **3.5** cache invalidation strategies; → **4.5** Gateway routing to origin.
- API rate limiting algorithms: Token Bucket, Leaky Bucket, sliding window (comparison table)
  - [Cross-Links] → **4.5** Gateway rate limiter + Resilience4j; → **1.1** lazy stream modeling; → **4.2** retry storms amplify rate-limit pressure.

### 5.4 Standard 4-YOE System Design Case Studies
- [ ] Status: not studied
- Design a URL Shortener (hash generation, collision handling, redirects, analytics)
  - [Cross-Links] → **5.3** consistent hashing and CDN; → **3.5** Redis cache-aside; → **3.1** B-Tree lookup.
- Design a Rate Limiter (distributed counters, Lua scripts, fairness)
  - [Cross-Links] → **5.3** token bucket; → **3.5** Redis sorted sets/INCR; → **4.5** Gateway integration.
- Design an E-Commerce Order & Inventory System (concurrency, overselling, distributed transactions)
  - [Cross-Links] → **3.2** optimistic vs pessimistic locking; → **4.4** Saga + outbox; → **4.2** idempotency keys; → **5.3** CAP choices.
- Design a Notification Service (multi-channel fan-out, retries, dedup, delivery receipts)
  - [Cross-Links] → **4.3** Kafka fan-out + DLQ; → **4.4** idempotent consumers; → **2.6** tracing across channels; → **6.3** LLM-generated message templating.

## Module 6: AI Enablement for Java Developers (Agents, Skills & Spring AI)

### 6.1 AI-Assisted Engineering Setup (OpenCode & Agents)
- [ ] Status: not studied
- Configuring custom agents via `opencode.json` (Planner, Java Code Reviewer, Unit Test Generator)
  - [Cross-Links] → **5.1** agent prompts encode SOLID review rules; → **2.6** test-generator agent emits JUnit 5 + Mockito code.
- System prompts, model selection, and permission scoping for safe autonomy
  - [Cross-Links] → **6.3** structured output safety; → **2.5** least-privilege parallels in RBAC.
- Agent workflows for this study roadmap (`Teach <Topic ID>` automation)
  - [Cross-Links] → **6.2** the `java-interview-architect` skill implements this workflow; → markmap MCP refreshes the visual graph.

### 6.2 Building Reusable AI Skills (`SKILL.md`)
- [ ] Status: not studied
- Creating modular skills: Spring Boot Migration, SQL Query Optimizer, OpenAPI Spec Generator
  - [Cross-Links] → **3.1** SQL optimizer reads `EXPLAIN ANALYZE`; → **2.4** OpenAPI generator matches API versioning.
- Skill structure and progressive disclosure (instructions, scripts, references)
  - [Cross-Links] → **6.1** agents load skills on demand; → **5.1** single-responsibility skill design.
- Connecting MCP servers (Database MCP, GitHub MCP, Markmap MCP) to skills
  - [Cross-Links] → **6.3** Spring AI tool calling is the Java-side analogue; → markmap MCP powers this roadmap's mind map.

### 6.3 Spring AI Framework
- [ ] Status: not studied
- Integrating LLMs into Java microservices with `ChatClient` and Spring Boot auto-configuration
  - [Cross-Links] → **2.2** Boot auto-config pattern; → **4.2** `RestClient` semantics under the provider call.
- Prompt templates and conversation memory (`PromptTemplate`, `MessageChatMemoryAdvisor`)
  - [Cross-Links] → **1.6** text blocks for multi-line templates; → **3.5** Redis-backed conversation memory.
- Structured Output mapping directly to Java Records
  - [Cross-Links] → **1.6** Records; → **3.3** same DTO types as JPA projections.
- Advisors API: chaining, observability, and guardrails around model calls
  - [Cross-Links] → **2.3** AOP advice analogy; → **2.6** Micrometer tracing of LLM calls; → **4.5** Resilience4j timeouts on slow models.

### 6.4 RAG & AI Agents in Java
- [ ] Status: not studied
- Vector databases (pgvector / Redis) and similarity search fundamentals
  - [Cross-Links] → **3.5** Redis and RDBMS extension choice; → **3.1** index structures vs vector ANN indexes.
- Embeddings models, chunking strategies, and metadata filtering
  - [Cross-Links] → **6.3** Record-based structured metadata; → **3.1** filtering pushes down to SQL predicates.
- Building a RAG pipeline in Spring Boot (ingest → retrieve → augment → generate)
  - [Cross-Links] → **6.3** `ChatClient` + Advisors; → **4.3** async ingestion via Kafka.
- Function/Tool Calling: giving Java services safe access to internal APIs
  - [Cross-Links] → **2.5** RBAC and least privilege; → **1.1** functional interfaces as callbacks; → **4.2** idempotency keys for agent-triggered writes.
