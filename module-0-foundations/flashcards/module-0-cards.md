# Module 0 — Foundations Flashcards

---
### Card 1: Compile and Run
**Q:** What are the steps from a `.java` file to a running program, and where does the classpath fit?
**A:** `javac` compiles source into `.class` bytecode; the JVM's classloader loads that bytecode (and class metadata into Metaspace), verifies it, and executes it. The classpath is the list of locations the classloader searches for classes and third-party jars. Trade-off: bytecode portability means the same jar runs on any JVM, but you still must match the JVM version to the compiled class-file version.

---
### Card 2: Primitives vs References
**Q:** Why can `int x = 0;` never be null but `Integer x = 0;` can, and why does that matter in a stream of 10M records?
**A:** Primitives hold values directly; wrappers are objects on the heap and can be null. Autoboxing silently allocates a wrapper per element, so 10M boxed `Integer`s means 10M objects and extra GC work. Use primitive streams (`IntStream`, `LongStream`) or primitive fields when throughput matters. Trade-off: wrappers give you null-as-absence and collection compatibility; primitives give speed and memory.

---
### Card 3: Interface vs Abstract Class
**Q:** You need to inject three interchangeable pricing implementations into a Spring service. Interface or abstract class, and why?
**A:** Interface — it is a pure contract, a class can implement many, and Spring can inject `Map<String, PricingRule>` keyed by bean name. An abstract class is for closely related classes that share state or partial implementation, and Java allows only one superclass. Trade-off: interfaces make substitution easy but cannot hold instance state; abstract classes share code but couple the hierarchy.

---
### Card 4: Generics
**Q:** Why does `List<String>` exist if Java could just check types at runtime?
**A:** Generics move type errors to compile time and remove casts from client code. At runtime Java erases the parameter type, so `List<String>` and `List<Integer>` are the same class — you cannot use `instanceof List<String>`. Trade-off: compile-time safety and readability versus no runtime type information.

---
### Card 5: ArrayList vs LinkedList
**Q:** A service keeps 100k IDs in a list and mostly iterates with occasional index lookup. Which implementation and why?
**A:** `ArrayList`. It is a contiguous array, so iteration is cache-friendly and `get(i)` is O(1). `LinkedList` is O(n) for index access and allocates a node per element. Trade-off: `LinkedList` only wins for frequent insert/delete when you already hold the node reference, which is rare in backend code.

---
### Card 6: Exceptions
**Q:** When should you catch `Exception` in a Spring service, and what is the alternative?
**A:** Almost never — catching broadly hides bugs and turns a clear failure into a bad response. Let unchecked exceptions propagate to `@RestControllerAdvice` and map them to a `ProblemDetail`. Handle checked exceptions only where you can actually recover or translate them. Trade-off: broad catches give superficial resilience; narrow handling preserves diagnosability and correct HTTP semantics.

---
### Card 7: start() vs run()
**Q:** A developer calls `thread.run()` and claims "multithreading doesn't work". Explain.
**A:** `run()` is a normal method call on the current thread. `start()` asks the JVM to create a new thread and then invokes `run()` on it. Trade-off: calling `run()` directly is sometimes useful for synchronous unit testing, but in production it silently serializes work.

---
### Card 8: Stack, Heap, Metaspace
**Q:** A recursive method throws `StackOverflowError` while a leaked static map causes `OutOfMemoryError: Java heap space`. Where does each live?
**A:** Stack frames (local variables, call frames) live per thread on the stack; recursion exhausts it. Objects live on the shared heap, reclaimed by GC — a static map keeps references alive so GC cannot reclaim them. Class metadata lives in Metaspace, which is why generating many proxy classes can exhaust it. Trade-off: stack is fast and automatically cleaned; heap is shared and needs GC; Metaspace grows with class count.
