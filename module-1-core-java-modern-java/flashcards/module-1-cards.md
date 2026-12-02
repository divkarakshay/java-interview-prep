# Module 1 — Active Recall Flashcards

Do **Basics** first. Unlock **Advanced** after the deep layer feels comfortable.

## Basics (do these now)

---
### Card 1: What a Lambda Is
**Q:** In one sentence, what is a lambda, and what must the expected type look like for it to compile?
**A:** A lambda is an unnamed method you pass around as a value: `(params) -> body`. It compiles only when the target type is an interface with exactly one abstract method (a functional interface). That one-method rule is why `Function<T,R>` and `Predicate<T>` exist as standard shapes. Trade-off: compact code versus a type inference error if the target type is ambiguous.

---
### Card 2: Stream Is Lazy
**Q:** `orders.stream().filter(...).map(...)` — how much work has happened so far, and what triggers it?
**A:** Nothing. `filter` and `map` only append pipeline stages; work starts when a terminal operation (`toList`, `count`, `findFirst`, `forEach`) runs. That is laziness, and it enables short-circuiting — `findFirst` stops pulling as soon as it finds a match. Trade-off: laziness avoids wasted work but makes exceptions surface at the terminal call, far from the offending lambda.

---
### Card 3: Intermediate vs Terminal
**Q:** Name three intermediate operations and three terminal operations, and state the single-use rule.
**A:** Intermediate: `filter`, `map`, `sorted`, `limit`, `peek`. Terminal: `toList`, `collect`, `count`, `anyMatch`, `forEach`. A stream can be consumed only once; calling a second terminal op throws `IllegalStateException`. Trade-off: single-use enables one-pass streaming but means you must call `stream()` again for a second traversal.

---
### Card 4: Optional Basics
**Q:** Why does `findById` return `Optional<Order>` instead of `null`, and what is the safest way to get the value?
**A:** It makes "not found" part of the method contract so the compiler forces the caller to handle it, instead of an NPE at 3 a.m. The safe form is `orElseThrow(() -> new OrderNotFoundException(id))` or `orElseGet(Supplier)`. Never call `get()` unchecked, and never use Optional as a field or parameter. Trade-off: explicit absence handling adds a line of code but eliminates an entire class of null bugs.

---
### Card 5: map vs flatMap
**Q:** `Optional.of(code).map(service::findOptional)` — what type comes out and how do you fix it?
**A:** `Optional<Optional<Result>>`, because `map` wraps whatever the mapper returns. Use `flatMap(service::findOptional)` when the mapper already returns an Optional. Same rule for streams: `flatMap` flattens a stream of streams. Trade-off: `flatMap` requires the mapper to never return null, so guard the boundary.

---
### Card 6: CompletableFuture in One Minute
**Q:** What does `thenApply` do versus `thenCompose`, and what does `exceptionally` add?
**A:** `thenApply` transforms the completed value (map). `thenCompose` chains another asynchronous stage and flattens `CompletableFuture<CompletableFuture<T>>` into `CompletableFuture<T>` (flatMap). `exceptionally` recovers a failed stage with a fallback. Trade-off: `thenCompose` adds a stage/hop but prevents lost inner futures and swallowed errors.

---
### Card 7: Java 11–21 Syntax Refresh
**Q:** Give one example each of `var`, a Java 17 record, a switch expression, and a Java 21 virtual thread.
**A:** `var name = "Asha";` (local inference only); `record Money(BigDecimal amount, String currency) {}` (immutable data carrier); `int day = switch (d) { case MONDAY -> 1; default -> 0; };`; `Thread.ofVirtual().start(() -> work());`. Trade-off: concise syntax shifts weight to readers who must know the rules (e.g. `var` needs an initializer, records are final).

---
### Card 8: When to Read the Deep Layer
**Q:** Which three Java 8 features are most likely to be probed for internals in a 4-YOE interview, and why?
**A:** Lambda (`invokedynamic`/hidden classes), Stream (laziness, short-circuit, stateful `sorted`), and CompletableFuture (completion graph, executor choice, exception semantics). Interviewers use them to test whether you can explain latency and memory behavior, not syntax. Optional is usually probed through anti-patterns. Trade-off: knowing internals costs study time but pays off in debugging and design questions.

## Advanced (unlock after the deep layer)

---
### Card A1: invokedynamic vs Anonymous Class
**Q:** Replacing anonymous comparators with lambdas worsens cold-start latency but improves steady state. Why?
**A:** The first execution invokes `LambdaMetafactory.metafactory`, spins a hidden class in Metaspace and links a `ConstantCallSite`; anonymous classes have no such bootstrap. After warm-up the JIT inlines the lambda body and non-capturing lambdas reuse one instance. Measure with JMH including warm-up. Trade-off: startup latency and Metaspace footprint versus throughput and source readability.

---
### Card A2: Accidental Capture
**Q:** A loop creates 1M predicates. Who pays for 1M hidden-class instances?
**A:** Only capturing lambdas. HotSpot caches a singleton per call site when the lambda captures nothing; a captured local becomes a field and each evaluation allocates. Hoisting constants to `static final` removes the capture. Trade-off: inline readability versus allocation rate in hot paths.

---
### Card A3: Stream + JPA + HikariCP
**Q:** `Stream<Order>` with `sorted().limit(100).toList()` causes OOM and HikariCP timeouts. Walk the chain.
**A:** `sorted()` buffers all elements in heap while the Hibernate-backed stream holds a JDBC connection for the whole traversal; more concurrent requests mean more long-held connections, so the fixed pool starves. Push sort/filter into SQL or use a bounded priority queue. Trade-off: in-memory flexibility versus connection hold time and heap pressure.

---
### Card A4: Short-Circuiting
**Q:** Which operations stop pulling the source early, and why does it matter in a consumer?
**A:** `anyMatch`, `allMatch`, `noneMatch`, `findFirst`, `findAny`, `limit`, `takeWhile` use `tryAdvance` and stop early. Full reductions drain everything. Early exit lets a consumer route a poison record to a DLQ immediately. Trade-off: latency win but result depends on encounter order (`findAny` is nondeterministic under `parallel()`).

---
### Card A5: orElse vs orElseGet
**Q:** `orElse(defaultFromRemote())` adds 40ms to every hit. Fix it.
**A:** `orElse` evaluates its argument eagerly; `orElseGet(() -> defaultFromRemote())` only calls the supplier when empty. Also audit for unchecked `get()`, `map` returning nested Optionals, and Optional fields. Trade-off: lazy fallback saves latency but the supplier must be thread-safe.

---
### Card A6: thenApply vs thenCompose
**Q:** You get `CompletableFuture<CompletableFuture<Quote>>`. Diagnose and rewrite.
**A:** `thenApply` mapped a future into a value. Use `thenCompose` (flatMap) so the inner stage is awaited and flattened; `thenCombine` for two independent stages; `allOf` to wait for all but inspect each stage for failures. Trade-off: an extra stage versus lost/ignored inner failures.

---
### Card A7: whenComplete Is Not Recovery
**Q:** You return a fallback from `whenComplete` but still get a 500. Why?
**A:** `whenComplete` observes and returns the original outcome — the exception remains. Use `exceptionally` or `handle`. Order matters: `whenComplete` before `exceptionally` sees the original error; after it, `ex == null`. Trade-off: recovery hides failures from upstream resilience decorators unless rethrown.

---
### Card A8: Common-Pool Starvation
**Q:** `supplyAsync(fn)` with no executor plus `parallelStream()` under load stalls every async stage. Fix?
**A:** Both default to `ForkJoinPool.commonPool()`; parallel-stream tasks occupy all workers. Pass an explicit executor (virtual-thread executor in Java 21) and use a dedicated `ForkJoinPool` for CPU-parallel work. Trade-off: virtual threads remove the thread ceiling, so protect HikariCP with a Resilience4j bulkhead (1.7 / 3.4 / 4.5).

---
