standards-of-java-coding.md
---
trigger: glob
description: Apply when writing or refactoring Java code to ensure consistency, maintainability, and best practices. Use for naming, null-safety, exception handling, and API design decisions.
globs: "**/*.java"
---

# Java Coding Standards

## 1. Java Language Features & Null Safety

- **Strictly avoid `null`**: Use `Optional<T>` or empty collections. Return empty products or throw domain exceptions if creation fails.
- Favor `Stream` API for simple transformations, but use loops for complex logic.
- Prefer simple `if/else` over complex ternary chains.
- Use **Constructor Injection** exclusively; field injection is forbidden.
- Use **Switch Expressions** and **Pattern Matching** where applicable.
- Use **Switch Expressions** for multi-branch logic.
- Use **Text Blocks** (`"""`) for multi-line strings (SQL, etc.).
- Use `interface` for abstractions and contracts.
- Use `record` for DTOs, Value Objects, and immutable messages or simple product attributes.
- Use `var` for local variables where readability is preserved.
- Use **Sealed Classes** to restrict inheritance hierarchies.

## 2. Naming Conventions

- **Classes/Interfaces**: PascalCase with nouns (`OrderService`, `PaymentGateway`).
- **Methods**: camelCase with verbs (`calculateTotal`, `findById`).
- **Variables**: camelCase with meaningful names (`customerName`, not `cn`).
- **Constants**: UPPER_SNAKE_CASE (`MAX_RETRY_COUNT`, `DEFAULT_TIMEOUT`).
- **Packages**: lowercase, reversed domain (`com.company.project.module`).
- **Booleans**: Use `is`, `has`, `can`, `should` prefixes (`isValid`, `hasAccess`).
- **Collections**: Use plural nouns (`orders`, `items`, `userNames`).

## 3. Exception Handling

- Use **specific exceptions** instead of generic `Exception` or `RuntimeException`.
- Create **domain-specific exceptions** for business errors (`OrderNotFoundException`).
- **Never swallow exceptions** silently; always log or rethrow.
- Use **try-with-resources** for all `AutoCloseable` resources.
- Avoid using exceptions for control flow.
- Include context in exception messages (`"Order not found: " + orderId`).
- Prefer **unchecked exceptions** for programming errors, checked for recoverable conditions.

## 4. Immutability

- Make classes **immutable by default**; use `final` fields.
- Return **defensive copies** of mutable collections: `List.copyOf(items)`.
- Use `Collections.unmodifiableList()` or `List.of()` for immutable collections.
- Avoid setters; prefer builder pattern or constructor initialization.

## 5. Collections Best Practices

- Declare variables using **interface types** (`List`, `Map`, `Set`), not implementations.
- Use `List.of()`, `Set.of()`, `Map.of()` for small immutable collections.
- Prefer `EnumSet` and `EnumMap` for enum-keyed collections.
- Use `computeIfAbsent()` instead of check-then-put for maps.
- Avoid modifying collections while iterating; use `Iterator.remove()` or `removeIf()`.

## 6. Concurrency

- Mark shared mutable state with `volatile` or use `AtomicXxx` classes.
- Prefer `java.util.concurrent` utilities over manual synchronization.
- Use `ConcurrentHashMap` instead of `Collections.synchronizedMap()`.
- Use `ExecutorService` for thread management; never create raw threads.
- Avoid `synchronized` on `this`; use private lock objects.
- Make objects **thread-safe** or **thread-confined**; document the choice.

## 7. Logging

- Use **SLF4J** with parameterized messages: `log.info("Processing order: {}", orderId)`.
- Use appropriate log levels: ERROR (failures), WARN (issues), INFO (milestones), DEBUG (diagnostics).
- **Never log sensitive data** (passwords, tokens, PII).
- Include **correlation IDs** for traceability in distributed systems.
- Avoid string concatenation in log statements; use placeholders.

## 8. Method Design

- Keep methods **short and focused** (ideally under 20 lines).
- Limit parameters to **3-4 maximum**; use parameter objects for more.
- Use **guard clauses** for early returns instead of nested conditionals.
- Return early for error conditions; keep happy path un-indented.
- Avoid **boolean parameters**; use enums or separate methods.

## 9. Class Design

- **One public class per file**; file name must match class name.
- Order members: static fields, instance fields, constructors, methods.
- Prefer **composition over inheritance**.
- Mark classes `final` if not designed for extension.
- Use **enums** instead of integer constants or string literals.

## 10. Resource Management

- **Always use try-with-resources** for streams, connections, readers.
- Close resources in reverse order of acquisition.
- Use `finally` blocks only when try-with-resources is not applicable.
- Pool expensive resources (database connections, thread pools).

## 11. Code Formatting

- **Indentation**: 4 spaces (no tabs).
- **Line length**: Maximum 120 characters.
- **Braces**: Opening brace on the same line as statement.
- **Blank lines**: Separate logical sections; one between methods.
- **Imports**: No wildcard imports; organize and remove unused.

## 12. Object Methods Contract

- **Always override `equals()` and `hashCode()` together**; if objects are equal, hash codes must be equal.
- Implement `toString()` for meaningful debugging output; include key identifying fields.
- Use `Objects.equals()` and `Objects.hash()` for null-safe implementations.
- For `Comparable`: ensure consistency with `equals()`; `compareTo() == 0` should imply `equals() == true`.
- Use `record` when possible—it generates `equals()`, `hashCode()`, and `toString()` automatically.

## 13. Annotations

- **Always use `@Override`** when overriding methods or implementing interface methods.
- Use `@Deprecated(since="version", forRemoval=true)` with Javadoc explaining alternatives.
- Use `@SuppressWarnings` narrowly with a comment justifying suppression.
- Prefer `@Nullable`/`@NonNull` to document null contracts.
- Never use `@SuppressWarnings("all")`; be specific about what you're suppressing.

## 14. Javadoc & Documentation

- **Document all public APIs**: classes, interfaces, public methods, and constructors.
- Start Javadoc with a summary fragment (noun/verb phrase, not "This method...").
- Use `@param`, `@return`, `@throws` in that order; never leave them empty.
- Document thread-safety guarantees and side effects.
- Self-explanatory getters/setters may omit Javadoc; complex logic requires it.

## 15. String Handling

- Use `StringBuilder` for concatenation in loops; avoid `+` operator repeatedly.
- Prefer `String.format()` or `MessageFormat` for complex string building.
- Use `String.isBlank()` over `trim().isEmpty()` for whitespace checks.
- Compare strings with `equals()`, never `==`.
- Use `equalsIgnoreCase()` for case-insensitive comparison.

## 16. Numeric Types & Precision

- **Use `BigDecimal` for monetary/financial calculations**; never `float`/`double`.
- Create `BigDecimal` from `String`, not `double`: `new BigDecimal("0.1")`.
- Use `compareTo()` for `BigDecimal` comparison, not `equals()` (scale matters).
- Prefer `int`/`long` primitives over wrappers unless nullability is required.
- Be explicit about integer overflow; use `Math.addExact()` for checked arithmetic.

## 17. Static Members

- **Access static members via class name**, not instance: `ClassName.staticMethod()`.
- Avoid mutable static fields; prefer constants or dependency injection.
- Use static factory methods (`of()`, `from()`, `valueOf()`) over constructors for clarity.
- Static imports: use sparingly; acceptable for test assertions and common utilities.

## 18. API Design

- Return **empty collections** instead of `null`; use `Collections.emptyList()` or `List.of()`.
- Prefer **method overloading** over optional parameters with `null` defaults.
- Use **fluent APIs** (return `this`) for builder-style configuration.
- Make defensive copies of mutable parameters in constructors.
- Fail fast: validate parameters at method entry with clear error messages.

## 19. Date & Time (java.time)

- **Use `java.time` API** (`LocalDate`, `LocalDateTime`, `Instant`, `ZonedDateTime`); never legacy `Date`/`Calendar`.
- Use `Instant` for timestamps and machine time; `LocalDateTime` for human-readable without timezone.
- Use `ZonedDateTime` when timezone matters; store as UTC, convert for display.
- **Inject `Clock`** for testability instead of calling `Instant.now()` directly.
- Use `Duration` for time-based amounts; `Period` for date-based amounts.
- Parse/format with `DateTimeFormatter`; prefer ISO formats for APIs.

## 20. Generics

- **Prefer generic types** over raw types; never use raw `List`, always `List<String>`.
- Use **bounded wildcards**: `<? extends T>` for producers, `<? super T>` for consumers (PECS).
- Avoid generic arrays; use `List<T>` instead of `T[]`.
- Use `@SafeVarargs` on final/static methods with generic varargs.
- Prefer `List<?>` over `List<Object>` for unknown element types.

## 21. Lambdas & Functional Interfaces

- Keep lambdas **short** (1-3 lines); extract to method reference or named method if longer.
- Prefer **method references** when clearer: `list.forEach(System.out::println)`.
- Use standard functional interfaces (`Function`, `Predicate`, `Consumer`, `Supplier`) over custom ones.
- Avoid side effects in lambdas used with streams; keep them pure.
- Use `Optional.map()`/`flatMap()` instead of `if (optional.isPresent())` checks.

## 22. Security

- **Never log sensitive data**: passwords, tokens, credit cards, PII.
- **Validate all external input**: sanitize user input, API parameters, file paths.
- Use **parameterized queries** for SQL; never concatenate user input into queries.
- Store passwords with **bcrypt/scrypt/argon2**; never plain text or simple hashing.
- Use `SecureRandom` for cryptographic randomness, not `Random`.
- Avoid deserializing untrusted data; use allowlists if unavoidable.

=====
junit5.md
---
trigger: model_decision
description: Apply when creating or editing Java unit tests with JUnit 5 (Jupiter) using Mockito/AssertJ. Targets src/test/java or Test classes; guides AAA, naming, assertions, mocking
globs: 
---

 ## Scope and Tooling
 - **JUnit version**: Use JUnit 5 (Jupiter).
 - **Assertions**: Prefer AssertJ for fluent, descriptive assertions; JUnit assertions are acceptable.
 - **Mocking**: Use Mockito to isolate dependencies. Avoid mocking value objects.
 - **Location**: Tests live under `src/test/java`, mirroring the package structure of `src/main/java`.
 - **Project rule**: Exclude the `examples/` folder from any testing rules and checks.

 ## Naming and Structure
 - **Class names**: `ClassNameTest` or `ClassNameShould`.
 - **Method names**: Use `should...` / `shouldNot...` or `given_when_then` style.
 - **Arrange-Act-Assert (AAA)**: Separate blocks with blank lines and/or `// Arrange`, `// Act`, `// Assert` comments.
 - **One behavior per test**: Keep tests focused. Prefer one assertion per test; if multiple assertions are required, ensure they validate a single behavior (use AssertJ soft assertions if needed).

 ## Core Principles
 - **Isolation**: Tests must be independent, with no side-effects across tests or modules. Do not rely on execution order.
 - **Determinism**: No randomness, time-of-day, thread scheduling, or environment dependence. Inject a `Clock` or provide deterministic inputs.
 - **No conditional logic or loops** in test methods. If needed, use parameterized tests.
 - **No external I/O**: Do not touch network, filesystem, DB, message brokers. Mock boundary interfaces.
 - **Public behavior only**: Test via public contracts. Test private logic indirectly via public methods.
 - **No magic numbers**: Use named constants/variables for clarity.
 - **Meaningful failures**: Use assertion methods that yield clear messages; add a custom failure message when helpful.
 - **Prefer state-based testing**. Use interaction verification only where behavior truly depends on collaborator calls.
 - **No printing/logging** from tests. Use assertions instead.

 ## Assertions
 - **Expected vs actual clarity**: Prefer variable names like `expectedX` and `actualX`.
 - **Specific assertion methods**: Avoid generic `assertTrue/false` when a more specific assertion exists (e.g., `assertThat(result).contains(...)`).
 - **Numeric comparisons**: Avoid unnecessary precision. Specify tolerances only when relevant.
 - **Exceptions**: Use `assertThrows` (or AssertJ `assertThatThrownBy`) to verify exception type and message.

 ## Mocking and Test Doubles
 - **Mockito setup**: Use `@ExtendWith(MockitoExtension.class)` and constructor injection for the SUT.
 - **Stubbing**: Prefer `when(x.method()).thenReturn(...)`. Avoid spying unless necessary; do not stub the class under test.
 - **Verification**: Verify only meaningful interactions with precise `times(1)` etc. Avoid over-specifying collaborator calls.
 - **Boundaries only**: Mock external systems, not simple data/value objects.

 ## Spring Testing Guidance
 - **Unit tests do not start Spring**: Avoid `@SpringBootTest` for unit tests; wire SUT and mocks manually.
 - **Use slices for integration/component tests** (outside pure unit scope): `@WebMvcTest` for MVC, `@DataJpaTest` for JPA, etc., when verifying framework integration.

 ## Parameterized and Boundary Testing
 - **Parameterized tests**: Use JUnit 5 parameterized tests to cover multiple inputs without loops/conditionals in test bodies.
 - **Edge cases**: Include positive, negative, boundary, and error scenarios.

 ## Test Data and Builders
 - **Builders/factories**: Use test data builders for complex objects. Keep data minimal and explicit in the test.
 - **No production logic reuse**: Do not call production code to build test inputs. Keep helpers simple and transparent.

 ## Time and Concurrency
 - **Time**: Inject `Clock` or pass timestamps as parameters; avoid `Instant.now()`/`new Date()` inside SUT.
 - **Async**: Prefer separating logic from scheduling. If asserting async behavior, use tools like Awaitility with sensible timeouts and deterministic triggers.

 ## Coverage and CI
 - **Coverage target**: Aim for at least 80% line/branch coverage. Do not pursue coverage at the expense of meaningful tests.
 - **Automation**: Ensure tests run in CI and fail the build on any test failure.
 - **Flakiness**: No `Thread.sleep`-based timing. Eliminate nondeterminism.

 ## Prohibited in Unit Tests
 - **External effects**: Network calls, database access, file I/O, environment-dependent paths or values.
 - **Hidden state**: Static/global mutable state; shared singletons across tests.
 - **Order dependence**: Tests must pass individually and together in any order.

 ## Minimal Template (JUnit 5 + Mockito + AssertJ)
 ```java
 @ExtendWith(MockitoExtension.class)
 class PriceServiceTest {
   @Mock private ExchangeRateClient exchangeRateClient;

   private PriceService priceService;

   @BeforeEach
   void setUp() {
     priceService = new PriceService(exchangeRateClient);
   }

   @Test
   void shouldConvertAmountUsingLatestRate() {
     // Arrange
     BigDecimal amount = new BigDecimal("100.00");
     when(exchangeRateClient.latest("EUR", "USD")).thenReturn(new BigDecimal("1.10"));

     // Act
     BigDecimal actualTotal = priceService.convert(amount, "EUR", "USD");

     // Assert
     assertThat(actualTotal).isEqualByComparingTo("110.00");
   }

   @Test
   void shouldThrowWhenRateUnavailable() {
     // Arrange
     when(exchangeRateClient.latest("EUR", "USD")).thenThrow(new RateUnavailableException("EUR->USD"));

     // Act + Assert
     assertThatThrownBy(() -> priceService.convert(new BigDecimal("1.00"), "EUR", "USD"))
       .isInstanceOf(RateUnavailableException.class)
       .hasMessageContaining("EUR->USD");
   }
 }
 ```

 ## Parameterized Example
 ```java
 @ParameterizedTest
 @CsvSource({
   "0, 0",
   "1, 1",
   "2, 4",
   "-3, 9"
 })
 void shouldSquareInputs(int input, int expected) {
   // Act
   int actual = MathUtils.square(input);

   // Assert
   assertThat(actual).isEqualTo(expected);
 }
 ```

 ## Quick Lintable Checks:
 - **AAA present**: The test shows clear Arrange, Act, Assert blocks.
 - **Single behavior**: The test name and assertions align to one expected behavior.
 - **Deterministic**: No time, randomness, sleeps, or external systems.
 - **No conditionals/loops**: Use parameterized tests instead.
 - **Clear assertions**: Specific assertion methods, meaningful messages.
 - **Isolation**: No shared/static mutable state; no reliance on order.
 - **Public contract**: Test interacts with public API, not internals.

 =====
 pattern-gof-behavioral-chain-of-responsibility.md
 ---
trigger: model_decision
description: Apply when multiple handlers can process a request and the handler isn't known beforehand. Use for decoupling request senders from receivers.
globs: "**/*.java"
---

# Chain of Responsibility (Behavioral Pattern)

## 1. Recognition & Application Triggers

### 1.1. Problem Context
- Multiple objects may handle a request, and the handler isn't known a priori.
- A request should be handled by one of several objects without specifying the receiver explicitly.
- The set of objects that can handle a request should be specified dynamically.

### 1.2. Triggers
- Use when more than one object may handle a request, and the handler should be ascertained automatically.
- Use when you want to issue a request to one of several objects without specifying the receiver explicitly.
- Use when the set of objects that can handle a request should be specified dynamically.

## 2. Implementation Guidelines

1. **Define Handler Interface**: Declare a method for handling requests and (optionally) setting the next handler.
2. **Implement Concrete Handlers**: Each handler decides whether to process the request or pass it along.
3. **Build the Chain**: Link handlers together, typically at configuration time.
4. **Client**: Sends the request to the first handler in the chain.

## 3. SOLID & GRASP Compliance

- Single Responsibility Principle (SRP): Each handler focuses on one type of request.
- Open/Closed Principle (OCP): New handlers can be added without modifying existing ones.
- Low Coupling: Senders are decoupled from receivers.

## 4. Mandatory Constraints for LLM

1. **Guarantee Handling**: Ensure a request doesn't fall through the chain unhandled (consider a default handler).
2. **Chain Order**: Be mindful that the order of handlers in the chain matters.

## 5. Structural Template (Java)

```java
public interface Handler {
    void setNext(Handler next);
    void handle(Request request);
}

public abstract class BaseHandler implements Handler {
    private Handler next;
    @Override public void setNext(Handler next) { this.next = next; }
    protected void passToNext(Request request) {
        if (next != null) next.handle(request);
    }
}

public class AuthenticationHandler extends BaseHandler {
    @Override
    public void handle(Request request) {
        if (canHandle(request)) { /* process */ }
        else { passToNext(request); }
    }
}
```

=====
pattern-gof-behavioral-command.md
---
trigger: model_decision
description: Apply when encapsulating requests as objects for parameterization, queuing, logging, or undo operations. Use for decoupling invokers from executors.
globs: "**/*.java"
---

# Command (Behavioral Pattern)

## 1. Recognition & Application Triggers

### 1.1. Problem Context
- Need to parameterize objects with operations.
- Need to queue, log, or support undoable operations.
- Need to decouple the object that invokes the operation from the object that performs it.

### 1.2. Triggers
- Use to parameterize objects by an action to perform.
- Use to specify, queue, and execute requests at different times.
- Use to support undo/redo operations.
- Use to structure a system around high-level operations built on primitive operations (transactions).

## 2. Implementation Guidelines

1. **Define Command Interface**: Declare an execute() method.
2. **Implement Concrete Commands**: Encapsulate a receiver and an action to invoke on the receiver.
3. **Invoker**: Asks the command to carry out the request.
4. **Receiver**: Knows how to perform the operations associated with carrying out a request.

## 3. SOLID & GRASP Compliance

- Single Responsibility Principle (SRP): Each command encapsulates one action.
- Open/Closed Principle (OCP): New commands can be added without changing existing code.
- Indirection (GRASP): Command provides indirection between invoker and receiver.

## 4. Mandatory Constraints for LLM

1. **Undo Support**: If undo is needed, store enough state in the command to reverse the action.
2. **Macro Commands**: Consider composite commands for complex operations.

## 5. Structural Template (Java)

```java
public interface Command {
    void execute();
    void undo(); // Optional
}

public class CreateOrderCommand implements Command {
    private final OrderService receiver;
    private final OrderRequest request;
    private Order createdOrder;

    public CreateOrderCommand(OrderService receiver, OrderRequest request) {
        this.receiver = receiver;
        this.request = request;
    }

    @Override public void execute() { createdOrder = receiver.create(request); }
    @Override public void undo() { receiver.delete(createdOrder.id()); }
}
```

=====
pattern-gof-behavioral-iterator.md
---
trigger: model_decision
description: Apply when providing sequential access to elements of an aggregate without exposing its internal structure. Use for uniform traversal of collections.
globs: "**/*.java"
---

# Iterator (Behavioral Pattern)

## 1. Recognition & Application Triggers

### 1.1. Problem Context
- Need to access elements of an aggregate object sequentially without exposing its underlying representation.
- Need to support multiple traversal algorithms over a collection.
- Need a uniform interface for traversing different aggregate structures.

### 1.2. Triggers
- Use to access an aggregate object's contents without exposing its internal representation.
- Use to support multiple traversals of aggregate objects.
- Use to provide a uniform interface for traversing different aggregate structures.

## 2. Implementation Guidelines

1. **Define Iterator Interface**: Declare methods for traversal (hasNext, next, etc.).
2. **Implement Concrete Iterator**: Keeps track of the current position in the traversal.
3. **Define Aggregate Interface**: Declares a method to create an Iterator.
4. **Implement Concrete Aggregate**: Returns an instance of the proper ConcreteIterator.

## 3. SOLID & GRASP Compliance

- Single Responsibility Principle (SRP): Separates traversal from the aggregate.
- Open/Closed Principle (OCP): New iterators can be added without changing aggregates.
- Information Expert: Iterator is the expert on traversal.

## 4. Mandatory Constraints for LLM

1. **Thread Safety**: Be aware that iterators are generally not thread-safe.
2. **Fail-Fast**: Consider implementing fail-fast behavior for concurrent modifications.

## 5. Structural Template (Java)

```java
public interface Iterator<T> {
    boolean hasNext();
    T next();
}

public interface IterableCollection<T> {
    Iterator<T> createIterator();
}

public class TreeCollection<T> implements IterableCollection<T> {
    private List<T> nodes = new ArrayList<>();

    @Override
    public Iterator<T> createIterator() {
        return new TreeIterator<>(nodes);
    }
}

public class TreeIterator<T> implements Iterator<T> {
    private final List<T> nodes;
    private int position = 0;

    public TreeIterator(List<T> nodes) { this.nodes = nodes; }
    @Override public boolean hasNext() { return position < nodes.size(); }
    @Override public T next() { return nodes.get(position++); }
}
```

=====
pattern-gof-behavioral-mediator.md
---
trigger: model_decision
description: Apply when reducing chaotic dependencies between objects by centralizing communication. Use for decoupling many-to-many relationships between components.
globs: "**/*.java"
---

# Mediator (Behavioral Pattern)

## 1. Recognition & Application Triggers

### 1.1. Problem Context
- A set of objects communicate in well-defined but complex ways.
- Reusing an object is difficult because it refers to and communicates with many other objects.
- Customizing behavior distributed among several classes should not require subclassing.

### 1.2. Triggers
- Use when a set of objects communicate in well-defined but complex ways, resulting in interdependencies that are unstructured and difficult to understand.
- Use when reusing an object is difficult because it refers to and communicates with many other objects.

## 2. Implementation Guidelines

1. **Define Mediator Interface**: Declares methods for communication between colleagues.
2. **Implement Concrete Mediator**: Coordinates communication between colleague objects.
3. **Colleague Classes**: Each colleague communicates with its mediator rather than with other colleagues.

## 3. SOLID & GRASP Compliance

- Single Responsibility Principle (SRP): Centralizes complex communication logic.
- Low Coupling: Objects don't need to know about each other.
- Indirection (GRASP): Mediator provides indirection between colleagues.

## 4. Mandatory Constraints for LLM

1. **Avoid God Object**: The mediator can become overly complex. Consider splitting if it grows too large.
2. **One-Way Communication**: Colleagues know the mediator, but the mediator should use abstractions for colleagues if possible.

## 5. Structural Template (Java)

```java
public interface DialogMediator {
    void notify(Component sender, String event);
}

public class AuthenticationDialog implements DialogMediator {
    private Button loginButton;
    private TextField usernameField;

    @Override
    public void notify(Component sender, String event) {
        if (sender == usernameField && event.equals("textChanged")) {
            loginButton.setEnabled(!usernameField.getText().isEmpty());
        }
    }
}

public abstract class Component {
    protected DialogMediator mediator;
    public void setMediator(DialogMediator mediator) { this.mediator = mediator; }
}
```

=====
pattern-gof-behavioral-memento.md
---
trigger: model_decision
description: Apply when capturing and restoring an object's internal state without violating encapsulation. Use for implementing undo/redo or snapshot functionality.
globs: "**/*.java"
---

# Memento (Behavioral Pattern)

## 1. Recognition & Application Triggers

### 1.1. Problem Context
- Need to capture and externalize an object's internal state so that the object can be restored to this state later.
- Violation of encapsulation when trying to save state from outside the object.

### 1.2. Triggers
- Use when a snapshot of an object's state must be saved so that it can be restored to that state later.
- Use when a direct interface to obtaining the state would expose implementation details and break encapsulation.

## 2. Implementation Guidelines

1. **Define Originator**: The class whose state needs to be saved. It creates Mementos and uses them to restore its state.
2. **Define Memento**: A value object that stores the state of the Originator. It should be immutable.
3. **Define Caretaker**: Responsible for keeping track of mementos. It never modifies or looks inside a memento.

## 3. SOLID & GRASP Compliance

- Single Responsibility Principle (SRP): Originator is responsible for its state; Caretaker is responsible for saving history.
- Information Expert: Only the Originator knows how to save and restore its internal state.

## 4. Mandatory Constraints for LLM

1. **Encapsulation**: Memento should provide a 'wide' interface to the Originator and a 'narrow' interface to the Caretaker.
2. **Memory usage**: Saving many snapshots can consume a lot of memory.

## 5. Structural Template (Java)

```java
public record EditorMemento(String text, int cursorX, int cursorY) {}

public class Editor {
    private String text;
    private int cursorX, cursorY;
    public EditorMemento save() { return new EditorMemento(text, cursorX, cursorY); }
    public void restore(EditorMemento m) {
        this.text = m.text();
        this.cursorX = m.cursorX();
        this.cursorY = m.cursorY();
    }
}
```

=====
pattern-gof-behavioral-observer.md
---
trigger: model_decision
description: Apply when objects need to be notified of state changes in another object. Use for implementing event handling and publish-subscribe mechanisms.
globs: "**/*.java"
---

# Observer (Behavioral Pattern)

## 1. Recognition & Application Triggers

### 1.1. Problem Context
- An abstraction has two aspects, one dependent on the other.
- A change to one object requires changing others, and you don't know how many objects need to be changed.
- An object should be able to notify other objects without making assumptions about who these objects are.

### 1.2. Triggers
- Use when a change to one object requires changing others, and you don't know how many objects need to be changed.
- Use when an object should be able to notify other objects without making assumptions about who these objects are.

## 2. Implementation Guidelines

1. **Define Subject**: Maintains a list of observers and provides methods to attach/detach them.
2. **Define Observer Interface**: Declares an update method to be called by the subject.
3. **Implement Concrete Observers**: Perform actions in response to notifications from the subject.
4. **Notification Mechanism**: The subject calls update() on all its observers when its state changes.

## 3. SOLID & GRASP Compliance

- Open/Closed Principle (OCP): New observers can be added without modifying the subject.
- Low Coupling: Subject and observers are loosely coupled.
- High Cohesion: Observers encapsulate specific reaction logic.

## 4. Mandatory Constraints for LLM

1. **Memory leaks**: Be sure to detach observers when they are no longer needed (or use weak references).
2. **Unexpected updates**: Observers don't know about each other, and can cause a cascade of updates.

## 5. Structural Template (Java)

```java
public interface EventListener {
    void update(String eventType, File file);
}

public class EventManager {
    private final Map<String, List<EventListener>> listeners = new HashMap<>();
    public void subscribe(String eventType, EventListener listener) { /* ... */ }
    public void notify(String eventType, File file) {
        for (var listener : listeners.get(eventType)) {
            listener.update(eventType, file);
        }
    }
}
```

=====
pattern-gof-behavioral-state.md
---
trigger: model_decision
description: Apply when an object's behavior depends on its state and must change at runtime. Use for replacing complex conditional logic based on object state.
globs: "**/*.java"
---

# State (Behavioral Pattern)

## 1. Recognition & Application Triggers

### 1.1. Problem Context
- An object's behavior changes based on its internal state.
- Complex conditional logic (if/else, switch) is used to handle state-dependent behavior.
- State transitions need to be managed explicitly and consistently.

### 1.2. Triggers
- Use when an object's behavior depends on its state, and it must change its behavior at runtime depending on that state.
- Use when operations have large, multipart conditional statements that depend on the object's state.

## 2. Implementation Guidelines

1. **Define State Interface**: Declare methods for state-specific behavior.
2. **Implement Concrete States**: Create a class for each state, encapsulating state-specific behavior.
3. **Context Class**: Maintains a reference to the current State object and delegates state-specific work to it.
4. **State Transitions**: Can be managed by the Context or by the State objects themselves.

## 3. SOLID & GRASP Compliance

- Single Responsibility Principle (SRP): Each state class handles behavior for one state.
- Open/Closed Principle (OCP): New states can be added without modifying existing code.
- Information Expert: State objects are experts on their own behavior.

## 4. Mandatory Constraints for LLM

1. **State Immutability**: Prefer stateless State objects when possible.
2. **Transition Logic**: Clearly define where state transitions are managed (Context or State).
3. **Avoid Circular Dependencies**: Be careful with State objects holding references to Context.

## 5. Structural Template (Java)

```java
public interface OrderState {
    void next(Order order);
    void prev(Order order);
    String getStatus();
}

public class DraftState implements OrderState {
    @Override public void next(Order order) { order.setState(new SubmittedState()); }
    @Override public void prev(Order order) { /* no previous state */ }
    @Override public String getStatus() { return "DRAFT"; }
}

public class Order {
    private OrderState state = new DraftState();
    public void setState(OrderState state) { this.state = state; }
    public void nextState() { state.next(this); }
    public String getStatus() { return state.getStatus(); }
}
```

=====
pattern-gof-behavioral-strategy.md
---
trigger: model_decision
description: Apply when implementing variable algorithms or behaviors that need to be interchangeable at runtime. Use for eliminating conditional logic based on type.
globs: "**/*.java"
---

# Strategy (Behavioral Pattern)

## 1. Recognition & Application Triggers

### 1.1. Problem Context
- Multiple algorithms or behaviors exist that differ only in implementation details.
- Conditional statements (if/else, switch) are used to select an algorithm at runtime.
- The client code is tightly coupled to specific algorithm implementations.

### 1.2. Triggers
- Use when many related classes differ only in their behavior.
- Use when you need different variants of an algorithm.
- Use when a class defines many behaviors that appear as multiple conditional statements.

## 2. Implementation Guidelines

1. **Define Strategy Interface**: Declare a common interface for all supported algorithms.
2. **Implement Concrete Strategies**: Create a class for each algorithm variant.
3. **Context Class**: Maintains a reference to a Strategy object and delegates work to it.
4. **Constructor Injection**: Pass the strategy to the context via the constructor.

## 3. SOLID & GRASP Compliance

- Open/Closed Principle (OCP): New strategies can be added without modifying existing code.
- Single Responsibility Principle (SRP): Each strategy encapsulates one algorithm.
- Dependency Inversion Principle (DIP): Context depends on the Strategy abstraction.

## 4. Mandatory Constraints for LLM

1. **No Field Injection**: Use exclusively Constructor Injection for the strategy.
2. **Immutable Strategies**: Prefer stateless strategies when possible.
3. **Naming**: Use descriptive names that reflect the algorithm (e.g., `QuickSortStrategy`, `MergeSortStrategy`).

## 5. Structural Template (Java)

```java
public interface PaymentStrategy {
    PaymentResult pay(BigDecimal amount);
}

public class CreditCardStrategy implements PaymentStrategy {
    @Override
    public PaymentResult pay(BigDecimal amount) {
        // Credit card payment logic
        return new PaymentResult("CC", amount);
    }
}

public class PaymentService {
    private final PaymentStrategy strategy;

    public PaymentService(PaymentStrategy strategy) {
        this.strategy = Objects.requireNonNull(strategy);
    }

    public PaymentResult processPayment(BigDecimal amount) {
        return strategy.pay(amount);
    }
}
```

=====
pattern-gof-behavioral-template-method.md
---
trigger: model_decision
description: Apply when defining an algorithm's skeleton in a base class, letting subclasses override specific steps. Use to avoid code duplication in similar algorithms.
globs: "**/*.java"
---

# Template Method (Behavioral Pattern)

## 1. Recognition & Application Triggers

### 1.1. Problem Context
- Need to implement the invariant parts of an algorithm once and leave it up to subclasses to implement the parts that can vary.
- Code duplication across subclasses that implement similar algorithms.

### 1.2. Triggers
- Use to implement the invariant parts of an algorithm once and leave it up to subclasses to implement the behavior that can vary.
- Use when common behavior among subclasses should be factored and localized in a common class to avoid code duplication.

## 2. Implementation Guidelines

1. **Define Abstract Class**: Implements the template method defining the algorithm's skeleton.
2. **Template Method**: Calls primitive operations (abstract or default). It should usually be final.
3. **Implement Concrete Classes**: Override primitive operations to provide specific behavior.

## 3. SOLID & GRASP Compliance

- Hollywood Principle: 'Don't call us, we'll call you.' Base class calls operations of subclasses.
- OCP: Subclasses can extend algorithm steps without changing its structure.

## 4. Mandatory Constraints for LLM

1. **LSP Compliance**: Ensure subclasses don't break the invariants of the algorithm.
2. **Number of steps**: Too many abstract steps can make implementation difficult for subclasses.

## 5. Structural Template (Java)

```java
public abstract class DataMiner {
    public final void mine(String path) {
        openFile(path);
        extractData();
        parseData();
        closeFile();
    }
    protected abstract void extractData();
    protected abstract void parseData();
    protected void openFile(String path) { /* default */ }
    protected void closeFile() { /* default */ }
}
```

=====
pattern-gof-behavioral-visitor.md
---
trigger: model_decision
description: Apply when adding new operations to object structures without modifying elements. Use for operations across heterogeneous class hierarchies via double dispatch.
globs: "**/*.java"
---

# Visitor (Behavioral Pattern)

## 1. Recognition & Application Triggers

### 1.1. Problem Context
- Need to define new operations on elements of an object structure without changing the classes of the elements.
- Many distinct and unrelated operations need to be performed on objects in an object structure.
- The classes defining the object structure rarely change, but you often want to define new operations over the structure.

### 1.2. Triggers
- Use when an object structure contains many classes with differing interfaces, and you want to perform operations that depend on their concrete classes.
- Use when you need to perform operations across a heterogeneous class hierarchy (e.g., Document with JSON, XML, YAML elements).
- Use when algorithms need to be kept separate from the objects on which they operate.

## 2. Implementation Guidelines

1. **Define Visitor Interface**: Declare a `visit` method for each type of concrete element in the object structure.
2. **Define Element Interface**: Declare an `accept(Visitor)` method.
3. **Implement Concrete Elements**: Each element implements `accept()` by calling `visitor.visit(this)` (double dispatch).
4. **Implement Concrete Visitors**: Each visitor implements all `visit` methods with specific operations for each element type.
5. **Object Structure**: A collection or composite that can enumerate its elements and allow a visitor to visit them.

## 3. SOLID & GRASP Compliance

- Open/Closed Principle (OCP): New operations (visitors) can be added without modifying existing element classes.
- Single Responsibility Principle (SRP): Each visitor encapsulates a single operation; elements focus on their data.
- High Cohesion: Algorithm logic is centralized in the visitor rather than scattered across element classes.
- Double Dispatch: Achieves runtime polymorphism based on both visitor and element types.

## 4. Mandatory Constraints for LLM

1. **Element Stability**: Visitor works best when the element hierarchy is stable. Adding new element types requires updating all visitors.
2. **Encapsulation Trade-off**: Visitors may need access to internal state of elements, potentially breaking encapsulation.
3. **Accept Method**: Each concrete element must implement `accept()` with `visitor.visit(this)` to enable double dispatch.

## 5. Structural Template (Java)

```java
// 1. Visitor Interface
public interface DocumentVisitor {
    void visit(JsonElement element);
    void visit(XmlElement element);
    void visit(YamlElement element);
}

// 2. Element Interface
public interface Element {
    void accept(DocumentVisitor visitor);
}

// 3. Concrete Elements
public class JsonElement implements Element {
    private final String content;
    
    public JsonElement(String content) { this.content = content; }
    public String getContent() { return content; }
    
    @Override
    public void accept(DocumentVisitor visitor) {
        visitor.visit(this); // Double dispatch
    }
}

public class XmlElement implements Element {
    private final String content;
    
    public XmlElement(String content) { this.content = content; }
    public String getContent() { return content; }
    
    @Override
    public void accept(DocumentVisitor visitor) {
        visitor.visit(this);
    }
}

// 4. Concrete Visitor
public class ExportVisitor implements DocumentVisitor {
    @Override
    public void visit(JsonElement element) {
        System.out.println("Exporting JSON: " + element.getContent());
    }
    
    @Override
    public void visit(XmlElement element) {
        System.out.println("Exporting XML: " + element.getContent());
    }
    
    @Override
    public void visit(YamlElement element) {
        System.out.println("Exporting YAML: " + element.getContent());
    }
}

// 5. Object Structure (Composite)
public class Document {
    private final List<Element> elements = new ArrayList<>();
    
    public void addElement(Element element) { elements.add(element); }
    
    public void accept(DocumentVisitor visitor) {
        for (Element element : elements) {
            element.accept(visitor);
        }
    }
}
```

=====
pattern-gof-creational-abstract-factory.md
---
trigger: model_decision
description: Apply when creating families of related objects that must be used together. Use to ensure product compatibility and isolate client from concrete classes.
globs: "**/*.java"
---

# Abstract Factory (Creational Pattern)

## 1. Recognition & Application Triggers

### 1.1. Problem Context
- The system needs to create families of **related or interdependent products**.
- You must ensure that products within one family are always compatible (e.g., all "Modern" style furniture).
- Client code is tightly coupled to concrete classes via the `new` operator.
- Adding new product variants requires significant changes to existing code (OCP violation).

### 1.2. Triggers
- Use when there are multiple families of products.
- Use when the system should be independent of how its products are created, composed, and represented.
- Use when you want to enforce a constraint that products from the same family must be used together.

## 2. Implementation Guidelines

1.  **Identify Families and Products**: Define the product types (e.g., `Chair`, `Sofa`) and their variants (e.g., `Modern`, `Victorian`).
2.  **Define Abstract Products**: Create interfaces for each product type. Use **Records** for simple data-carrying products.
3.  **Define Abstract Factory**: Create an interface with methods for creating each abstract product (e.g., `createChair()`, `createSofa()`).
4.  **Implement Concrete Factories**: Create a factory class for each variant. Each factory must return compatible concrete products.
5.  **Refactor Client Code**: Inject the Abstract Factory interface into the client via **Constructor Injection**. The client must only interact with abstract products.

## 3. SOLID & GRASP Compliance

- **Dependency Inversion Principle (DIP)**: Client depends on `FurnitureFactory` interface, not `ModernFurnitureFactory`.
- **Open/Closed Principle (OCP)**: New variants (e.g., `CyberpunkFactory`) can be added without modifying the `FurnitureOrderService`.
- **Single Responsibility Principle (SRP)**: Factory classes encapsulate creation logic, while services focus on business logic.
- **High Cohesion**: Creation logic is centralized in factories.

## 4. Mandatory Constraints for LLM

1.  **No Field Injection**: Use exclusively Constructor Injection for the factory.
2.  **Compatibility Guarantee**: Ensure that a concrete factory *only* creates products from its family.
3.  **Runtime Configuration**: The concrete factory should be selected at the application entry point (Composition Root) based on configuration.

## 5. Structural Template (Java)

```java
// 1. Abstract Products
public interface Chair { String sitOn(); }
public interface Sofa { String lieOn(); }

// 2. Abstract Factory
public interface FurnitureFactory {
    Chair createChair();
    Sofa createSofa();
}

// 3. Concrete Factory
public class ModernFurnitureFactory implements FurnitureFactory {
    @Override public Chair createChair() { return new ModernChair(); }
    @Override public Sofa createSofa() { return new ModernSofa(); }
}

// 4. Client (DIP)
public class FurnitureOrderService {
    private final FurnitureFactory factory;

    public FurnitureOrderService(FurnitureFactory factory) {
        this.factory = Objects.requireNonNull(factory);
    }

    public void processOrder() {
        var chair = factory.createChair();
        var sofa = factory.createSofa();
        // ... business logic
    }
}
```

=====
pattern-gof-creational-builder.md
---
trigger: model_decision
description: Apply when constructing complex objects step-by-step with many optional parameters. Use to avoid telescoping constructors and improve readability.
globs: "**/*.java"
---

# Builder (Creational Pattern)

## 1. Recognition & Application Triggers

### 1.1. Problem Context
- Complex objects requiring step-by-step initialization of many fields.
- Telescopic constructors (monstrous constructors with many parameters).
- Creation logic is mixed with main business logic (SRP violation).
- Client code becomes unreadable due to passing many nulls or default values.

### 1.2. Triggers
- Use to avoid 'telescopic constructors'.
- Use when you want your code to be able to create different representations of some product.
- Use when you need to construct complex objects where some parts are optional.

## 2. Implementation Guidelines

1. **Define Builder Interface**: Declare all possible product construction steps.
2. **Implement Concrete Builders**: Implement the steps and provide a way to retrieve the final product.
3. **Define Product**: The complex object being built.
4. **Optional Director**: Create a class that defines the order in which to call construction steps.
5. **Fluent Interface**: Return 'this' from builder methods to allow chaining.

## 3. SOLID & GRASP Compliance

- Single Responsibility Principle (SRP): Isolate complex construction logic from the product's business logic.
- High Cohesion: Group related construction steps in the builder.
- Pure Fabrication: The Director and Builder are often pure fabrications to manage complexity.

## 4. Mandatory Constraints for LLM

1. **Immutability**: Consider making the final Product immutable (use Records if possible).
2. **Validation**: Validate the product's state in the build() method.

## 5. Structural Template (Java)

```java
public record Car(String engine, int seats, boolean gps) {}

public interface CarBuilder {
    CarBuilder reset();
    CarBuilder setEngine(String engine);
    CarBuilder setSeats(int seats);
    CarBuilder setGps(boolean gps);
    Car build();
}

public class SportsCarBuilder implements CarBuilder {
    private String engine;
    private int seats;
    private boolean gps;

    @Override public CarBuilder reset() { return this; }
    @Override public CarBuilder setEngine(String engine) { this.engine = engine; return this; }
    @Override public CarBuilder setSeats(int seats) { this.seats = seats; return this; }
    @Override public CarBuilder setGps(boolean gps) { this.gps = gps; return this; }

    @Override
    public Car build() {
        return new Car(engine, seats, gps);
    }
}
```

=====
pattern-gof-creational-factory-method.md
---
trigger: model_decision
description: Apply when a class cannot anticipate the type of objects it must create. Use for delegating instantiation to subclasses while maintaining interface consistency.
globs: "**/*.java"
---

# Factory Method (Creational Pattern)

## 1. Recognition & Application Triggers

### 1.1. Problem Context
- A class cannot anticipate the class of objects it must create.
- A class wants its subclasses to specify the objects it creates.
- Logic for creating objects is mixed with business logic (SRP violation).
- Violation of OCP: Adding new product types requires changing existing code.

### 1.2. Triggers
- Use when a class can't anticipate the class of objects it must create.
- Use when a class wants its subclasses to specify the objects it creates.
- Use when you want to provide users of your library or framework with a way to extend its internal components.

## 2. Implementation Guidelines

1. **Define Product Interface**: Common interface for all objects the factory creates.
2. **Implement Concrete Products**: Specific implementations of the Product interface.
3. **Define Creator Class**: Declares the factory method. It can also provide a default implementation.
4. **Implement Concrete Creators**: Override the factory method to return a specific Concrete Product.

## 3. SOLID & GRASP Compliance

- Single Responsibility Principle (SRP): Move product creation code into one place.
- Open/Closed Principle (OCP): Introduce new product types without breaking existing client code.
- Dependency Inversion Principle (DIP): Client depends on Product interface.

## 4. Mandatory Constraints for LLM

1. **Naming**: Use descriptive names for factory methods (e.g., createTransport, createButton).
2. **Parameterization**: Factory methods can be parameterized to create multiple types of products.

## 5. Structural Template (Java)

```java
public interface Transport { void deliver(); }
public class Truck implements Transport { @Override public void deliver() { /* road */ } }
public class Ship implements Transport { @Override public void deliver() { /* sea */ } }

public abstract class Logistics {
    public void planDelivery() {
        Transport t = createTransport();
        t.deliver();
    }
    public abstract Transport createTransport();
}

public class RoadLogistics extends Logistics {
    @Override public Transport createTransport() { return new Truck(); }
}
```

=====
pattern-gof-creational-prototype.md
---
trigger: model_decision
description: Apply when creating objects by cloning existing instances rather than using constructors. Use when object creation is expensive or classes are specified at runtime.
globs: "**/*.java"
---

# Prototype (Creational Pattern)

## 1. Recognition & Application Triggers

### 1.1. Problem Context
- Need to create a copy of an object without exposing its internal structure.
- Creation of objects via 'new' is expensive or complex.
- Need to avoid a hierarchy of factories that parallels the hierarchy of products.

### 1.2. Triggers
- Use when the classes to instantiate are specified at run-time.
- Use to avoid building a class hierarchy of factories that parallels the class hierarchy of products.
- Use when instances of a class can have one of only a few different combinations of state.

## 2. Implementation Guidelines

1. **Define Prototype Interface**: Declare a clone() method.
2. **Implement Concrete Prototypes**: Implement clone() by creating a new object and copying fields.
3. **Prototype Constructor**: A constructor that takes an instance of the same class to copy its state.
4. **Client**: Creates a new object by asking a prototype to clone itself.

## 3. SOLID & GRASP Compliance

- Information Expert: The object itself is the expert on how to clone its state.
- Low Coupling: Client doesn't need to know the concrete class of the object it clones.

## 4. Mandatory Constraints for LLM

1. **Deep vs Shallow Copy**: Be careful when cloning objects that contain references to other objects.
2. **Circular References**: Handling circular references during cloning can be tricky.

## 5. Structural Template (Java)

```java
public abstract class Shape {
    public int x, y;
    public String color;
    public Shape() {}
    public Shape(Shape source) {
        this.x = source.x; this.y = source.y; this.color = source.color;
    }
    public abstract Shape clone();
}

public class Circle extends Shape {
    public int radius;
    public Circle() {}
    public Circle(Circle source) { super(source); this.radius = source.radius; }
    @Override public Shape clone() { return new Circle(this); }
}
```

=====
pattern-gof-creational-singleton.md
---
trigger: model_decision
description: Apply when exactly one instance of a class is needed with a global access point. Use sparingly as it can introduce hidden dependencies and testing issues.
globs: "**/*.java"
---

# Singleton (Creational Pattern)

## 1. Recognition & Application Triggers

### 1.1. Problem Context
- Need to ensure a class has only one instance.
- Need to provide a global point of access to that instance.
- Coordinating actions across a system where only one instance should exist.

### 1.2. Triggers
- Use when there must be exactly one instance of a class, and it must be accessible from a well-known access point.
- Use when the sole instance should be extensible by subclassing, and clients should be able to use an extended instance without modifying their code.

## 2. Implementation Guidelines

1. **Private Constructor**: Prevent direct instantiation.
2. **Static Instance**: Hold the single instance in a static field.
3. **Public Accessor**: Provide a static method that returns the instance.
4. **Thread Safety**: Ensure thread-safe initialization (e.g., static holder idiom, enum).

## 3. SOLID & GRASP Compliance

- Pure Fabrication: Often used for services that don't represent domain concepts.
- SRP: Single responsibility for instance management.

## 4. Mandatory Constraints for LLM

1. **Avoid Overuse**: Singletons can introduce hidden dependencies and make testing difficult.
2. **Thread Safety**: Ensure the implementation is thread-safe.
3. **Prefer DI**: In modern applications, prefer dependency injection over Singleton.

## 5. Structural Template (Java)

```java
// Preferred: Enum Singleton (thread-safe, serialization-safe)
public enum ConfigurationManager {
    INSTANCE;
    
    private final Map<String, String> properties = new HashMap<>();
    
    public String getProperty(String key) { return properties.get(key); }
    public void setProperty(String key, String value) { properties.put(key, value); }
}

// Alternative: Static Holder Idiom (lazy, thread-safe)
public class Logger {
    private Logger() {}
    
    private static class Holder {
        private static final Logger INSTANCE = new Logger();
    }
    
    public static Logger getInstance() { return Holder.INSTANCE; }
}
```

=====
pattern-gof-structural-adapter.md
---
trigger: model_decision
description: Apply when integrating incompatible interfaces, especially with legacy code or third-party libraries. Use to make existing classes work with others without modifying source.
globs: "**/*.java"
---

# Adapter (Structural Pattern)

## 1. Recognition & Application Triggers

### 1.1. Problem Context
- You need to use an existing class (Service), but its interface is incompatible with your client code.
- The Service is a 3rd-party library, legacy code, or otherwise unchangeable.
- Client code is becoming polluted with data conversion logic (e.g., XML to DTO), violating SRP.
- High coupling between client and a specific, incompatible service implementation.

### 1.2. Triggers
- Use when you want to use an existing class but its interface does not match the one you need.
- Use when you want to create a reusable class that cooperates with unrelated or unforeseen classes—that is, classes that don't necessarily have compatible interfaces.
- Use when you need to use several existing subclasses, but it's impractical to adapt their interface by subclassing every one.

## 2. Implementation Guidelines

1. **Identify Incompatible Components**: Identify the Service (incompatible) and the Client (needs functionality).
2. **Declare Client Interface (Target)**: Define the interface that your main business logic expects.
3. **Create Adapter Class**: Implement the Target interface in a new Adapter class.
4. **Compose Service**: Inject the Service into the Adapter via Constructor Injection.
5. **Implement Delegation**: In the Adapter's methods, convert data, call the Service, and convert the results back for the Client.
6. **Refactor Client**: Ensure the Client only interacts with the Target interface.

## 3. SOLID & GRASP Compliance

- Single Responsibility Principle (SRP): Adapter isolates conversion logic from business logic.
- Open/Closed Principle (OCP): New adapters can be added without changing client code.
- Dependency Inversion Principle (DIP): Client depends on the Target abstraction, not the concrete Legacy Service.
- Indirection (GRASP): The Adapter provides a point of indirection between the client and the service.
- Pure Fabrication (GRASP): The Adapter is a class that does not represent a domain concept but is created to achieve low coupling.

## 4. Mandatory Constraints for LLM

1. **Composition over Inheritance**: Use the Object Adapter pattern (composition) rather than the Class Adapter pattern (inheritance).
2. **No Field Injection**: Use exclusively Constructor Injection for the Service being adapted.
3. **Encapsulation**: Keep conversion methods private within the Adapter.

## 5. Structural Template (Java)

```java
// 1. Target Interface
public interface PaymentGateway {
    PaymentResponse process(PaymentRequest request);
}

// 2. Service to be Adapted (Incompatible)
public class LegacyPaymentService {
    public String executeTransaction(String xml) { return "<res>OK</res>"; }
}

// 3. Adapter (Object Adapter)
public class PaymentAdapter implements PaymentGateway {
    private final LegacyPaymentService service;

    public PaymentAdapter(LegacyPaymentService service) {
        this.service = Objects.requireNonNull(service);
    }

    @Override
    public PaymentResponse process(PaymentRequest request) {
        var xml = convertToXml(request);
        var responseXml = service.executeTransaction(xml);
        return parseResponse(responseXml);
    }

    private String convertToXml(PaymentRequest request) { return ""; }
    private PaymentResponse parseResponse(String xml) { return new PaymentResponse(); }
}
```

=====
pattern-gof-structural-bridge.md
---
trigger: model_decision
description: Apply when separating abstraction from implementation to allow independent variation. Use to avoid exponential class hierarchy growth from orthogonal dimensions.
globs: "**/*.java"
---

# Bridge (Structural Pattern)

## 1. Recognition & Application Triggers

### 1.1. Problem Context
- Exponential growth of class hierarchy due to extension in several orthogonal dimensions.
- Violation of SRP: Each class takes responsibility for multiple independent axes of change.
- Violation of OCP: Adding a new variant in one dimension requires changes across the entire hierarchy.

### 1.2. Triggers
- Use when you want to divide and organize a monolithic class that has several variants of some functionality.
- Use when you need to extend a class in several orthogonal (independent) dimensions.
- Use when you need to be able to switch implementations at runtime.

## 2. Implementation Guidelines

1. **Identify Orthogonal Dimensions**: Separate high-level control (Abstraction) from low-level execution (Implementation).
2. **Define Implementation Interface**: Create a common interface for all concrete implementations.
3. **Create Refined Abstractions**: Extend the base abstraction for specific high-level variants.
4. **Implement Concrete Implementations**: Create classes that implement the Implementation interface.
5. **Bridge them**: The Abstraction must contain a reference to the Implementation, injected via constructor.

## 3. SOLID & GRASP Compliance

- Single Responsibility Principle (SRP): Each hierarchy focuses on only one dimension of change.
- Open/Closed Principle (OCP): New abstractions and implementations can be added independently.
- Dependency Inversion Principle (DIP): Abstraction depends on Implementation interface, not concrete classes.
- Indirection (GRASP): The bridge reference provides indirection between abstraction and implementation.

## 4. Mandatory Constraints for LLM

1. **No Tight Coupling**: Abstraction must not know concrete implementation classes.
2. **Constructor Injection**: The implementation must be injected into the abstraction.

## 5. Structural Template (Java)

```java
// 1. Implementation Interface
public interface DrawingApi {
    void drawCircle(double x, double y, double radius);
}

// 2. Abstraction
public abstract class Shape {
    protected final DrawingApi drawingApi;

    protected Shape(DrawingApi drawingApi) {
        this.drawingApi = Objects.requireNonNull(drawingApi);
    }

    public abstract void draw();
}

// 3. Refined Abstraction
public class Circle extends Shape {
    private final double x, y, radius;

    public Circle(double x, double y, double radius, DrawingApi drawingApi) {
        super(drawingApi);
        this.x = x; this.y = y; this.radius = radius;
    }

    @Override
    public void draw() {
        drawingApi.drawCircle(x, y, radius);
    }
}
```

=====
pattern-gof-structural-composite.md
---
trigger: model_decision
description: Apply when composing objects into tree structures to represent part-whole hierarchies. Use when clients should treat individual objects and compositions uniformly.
globs: "**/*.java"
---

# Composite (Structural Pattern)

## 1. Recognition & Application Triggers

### 1.1. Problem Context
- Application model can be represented as a tree structure.
- Client code needs to treat individual objects and compositions of objects uniformly.
- Recursive structures (e.g., file systems, organization charts, graphic groups).
- Violation of OCP when adding new element types requires updating client code.

### 1.2. Triggers
- Use when you want to represent part-whole hierarchies of objects.
- Use when you want clients to be able to ignore the difference between compositions of objects and individual objects.

## 2. Implementation Guidelines

1. **Define Component Interface**: Declare common operations for both simple and complex elements.
2. **Implement Leaf**: Represents end objects of the composition. A leaf has no children.
3. **Implement Composite**: Stores child components and implements child-related operations. Delegates work to children.
4. **Uniformity**: Ensure both Leaf and Composite implement the same Component interface.

## 3. SOLID & GRASP Compliance

- Open/Closed Principle (OCP): New element types can be added without changing client code.
- Polymorphism: Clients use the Component interface to interact with all elements.
- High Cohesion: Logic for processing structures is encapsulated within the components.

## 4. Mandatory Constraints for LLM

1. **Type Safety vs Uniformity**: Decide whether to put child management methods (add/remove) in the Component interface or only in the Composite.
2. **Recursion**: Be careful with deeply nested structures (StackOverflowError).

## 5. Structural Template (Java)

```java
public interface Graphic {
    void draw();
}

public class Dot implements Graphic {
    @Override public void draw() { /* draw dot */ }
}

public class CompoundGraphic implements Graphic {
    private final List<Graphic> children = new ArrayList<>();
    public void add(Graphic g) { children.add(g); }
    @Override
    public void draw() {
        for (Graphic child : children) {
            child.draw();
        }
    }
}
```

=====
pattern-gof-structural-decorator.md
---
trigger: model_decision
description: Apply when adding responsibilities to objects dynamically without subclassing. Use to avoid combinatorial explosion of subclasses for feature combinations.
globs: "**/*.java"
---

# Decorator (Structural Pattern)

## 1. Recognition & Application Triggers

### 1.1. Problem Context
- Need to add responsibilities to objects dynamically without affecting other objects.
- Inheritance leads to a combinatorial explosion of subclasses.
- Behavior needs to be combined in various ways at runtime.

### 1.2. Triggers
- Use to add responsibilities to individual objects dynamically and transparently.
- Use for responsibilities that can be withdrawn.
- Use when extension by subclassing is impractical.

## 2. Implementation Guidelines

1. **Define Component Interface**: Common interface for both objects and decorators.
2. **Implement Concrete Component**: The basic object to which additional responsibilities can be added.
3. **Define Base Decorator**: Implements the Component interface and wraps a Component object.
4. **Implement Concrete Decorators**: Add specific responsibilities by overriding Component methods and calling the wrapped object.

## 3. SOLID & GRASP Compliance

- Single Responsibility Principle (SRP): Each decorator adds a single responsibility.
- Open/Closed Principle (OCP): Classes are open for extension (via decorators) but closed for modification.
- Indirection (GRASP): Decorators provide a layer of indirection.

## 4. Mandatory Constraints for LLM

1. **Interface Identity**: A decorator must implement the same interface as the wrapped object.
2. **Lightweight**: Decorators should be thin and only add the necessary behavior.

## 5. Structural Template (Java)

```java
public interface Notifier {
    void send(String message);
}

public class EmailNotifier implements Notifier {
    @Override public void send(String message) { /* send email */ }
}

public abstract class NotifierDecorator implements Notifier {
    protected final Notifier wrappee;
    protected NotifierDecorator(Notifier wrappee) { this.wrappee = wrappee; }
    @Override public void send(String message) { wrappee.send(message); }
}

public class SmsDecorator extends NotifierDecorator {
    public SmsDecorator(Notifier wrappee) { super(wrappee); }
    @Override
    public void send(String message) {
        super.send(message);
        sendSms(message);
    }
    private void sendSms(String m) { /* ... */ }
}
```

=====
pattern-gof-structural-facade.md
---
trigger: model_decision
description: Apply when providing a simplified interface to a complex subsystem. Use to reduce coupling between clients and complex library/framework internals.
globs: "**/*.java"
---

# Facade (Structural Pattern)

## 1. Recognition & Application Triggers

### 1.1. Problem Context
- A system is very complex or depends on many libraries/classes.
- Client code is tightly coupled to the internal structure of a subsystem.
- Need to provide a simple entry point to a complex subsystem.

### 1.2. Triggers
- Use when you want to provide a simple interface to a complex subsystem.
- Use when there are many dependencies between clients and the implementation classes of an abstraction.
- Use when you want to layer your subsystems.

## 2. Implementation Guidelines

1. **Define Facade Interface/Class**: Create a class that provides a simplified API.
2. **Identify Subsystem Classes**: The complex classes that perform the actual work.
3. **Implement Delegation**: The Facade delegates client requests to the appropriate subsystem objects.
4. **Encapsulation**: Hide the complexity of the subsystem from the client.

## 3. SOLID & GRASP Compliance

- Low Coupling: Client depends only on the Facade.
- Indirection (GRASP): Facade provides a layer of indirection.
- Pure Fabrication: Facade is often a pure fabrication to manage complexity.

## 4. Mandatory Constraints for LLM

1. **Don't turn Facade into a God Object**: If the Facade becomes too complex, consider splitting it.
2. **Client can still access subsystem**: Facade provides a simplified view, but doesn't necessarily block access to underlying classes.

## 5. Structural Template (Java)

```java
public class VideoConverterFacade {
    public File convert(String filename, String format) {
        VideoFile file = new VideoFile(filename);
        Codec sourceCodec = CodecFactory.extract(file);
        Codec destinationCodec = (format.equals("mp4")) ? new MPEG4Codec() : new OggCodec();
        VideoFile buffer = BitrateReader.read(file, sourceCodec);
        VideoFile result = BitrateReader.convert(buffer, destinationCodec);
        return new AudioMixer().fix(result);
    }
}
```

=====
pattern-gof-structural-flyweight.md
---
trigger: model_decision
description: Apply when supporting large numbers of fine-grained objects efficiently by sharing common state. Use to reduce memory consumption in object-heavy applications.
globs: "**/*.java"
---

# Flyweight (Structural Pattern)

## 1. Recognition & Application Triggers

### 1.1. Problem Context
- Application needs to create a huge number of objects that consume too much RAM.
- Objects contain a lot of duplicated (intrinsic) data.
- Memory exhaustion on low-resource systems.

### 1.2. Triggers
- Use when an application uses a large number of objects.
- Use when storage costs are high because of the quantity of objects.
- Use when most object state can be made extrinsic.

## 2. Implementation Guidelines

1. **Separate State**: Identify Intrinsic (shared, constant) and Extrinsic (unique, variable) state.
2. **Define Flyweight**: A class that stores the intrinsic state. It must be immutable.
3. **Create Flyweight Factory**: Manages a pool of Flyweight objects and ensures they are shared.
4. **Define Context**: Stores the extrinsic state and a reference to a Flyweight object.

## 3. SOLID & GRASP Compliance

- Pure Fabrication: Flyweight Factory is a pure fabrication for resource management.
- Immutability: Ensuring intrinsic state cannot be changed is critical for safe sharing.
- High Cohesion: Group related intrinsic state in the flyweight.

## 4. Mandatory Constraints for LLM

1. **Extrinsic State Management**: The client or a context object must provide extrinsic state to the flyweight.
2. **Thread Safety**: The flyweight factory and the flyweights themselves must be thread-safe if shared.

## 5. Structural Template (Java)

```java
public record TreeType(String name, String color, String texture) {}

public class TreeFlyweight {
    private final TreeType type;
    public TreeFlyweight(TreeType type) { this.type = type; }
    public void draw(Canvas canvas, int x, int y) { /* draw using type at x,y */ }
}

public class TreeFactory {
    private static final Map<TreeType, TreeFlyweight> treeTypes = new HashMap<>();
    public static TreeFlyweight getTreeType(String name, String color, String texture) {
        var type = new TreeType(name, color, texture);
        return treeTypes.computeIfAbsent(type, k -> new TreeFlyweight(k));
    }
}
```

=====
pattern-gof-structural-proxy.md
---
trigger: model_decision
description: Apply when controlling access to an object for lazy initialization, access control, logging, or caching. Use as a placeholder for expensive or remote resources.
globs: "**/*.java"
---

# Proxy (Structural Pattern)

## 1. Recognition & Application Triggers

### 1.1. Problem Context
- Need to control access to an object (lazy init, security, logging, caching).
- The real object is heavyweight or remote.
- Violation of SRP if access control is built into the main object.

### 1.2. Triggers
- Use whenever there is a need for a more versatile or sophisticated reference to an object than a simple pointer.
- Use for Virtual Proxy (lazy init), Remote Proxy, Protection Proxy, or Caching Proxy.

## 2. Implementation Guidelines

1. **Define Service Interface**: Common interface for both the real object and the proxy.
2. **Implement Real Service**: The actual object that performs the work.
3. **Implement Proxy**: Implements the same interface, maintains a reference to the real service, and controls access to it.

## 3. SOLID & GRASP Compliance

- Single Responsibility Principle (SRP): Proxy handles auxiliary tasks; real service handles core logic.
- Open/Closed Principle (OCP): New proxies can be added without changing existing code.
- Indirection (GRASP): Proxy provides a layer of indirection.

## 4. Mandatory Constraints for LLM

1. **Interface Identity**: Proxy must implement the same interface as the real service.
2. **Delegation**: Proxy should delegate the actual work to the real service after performing its own logic.

## 5. Structural Template (Java)

```java
public interface ThirdPartyYouTubeLib {
    Video getVideoInfo(String id);
}

public class ThirdPartyYouTubeClass implements ThirdPartyYouTubeLib {
    @Override public Video getVideoInfo(String id) { /* expensive call */ return new Video(); }
}

public class CachedYouTubeClass implements ThirdPartyYouTubeLib {
    private final ThirdPartyYouTubeLib service;
    private Video cache;

    public CachedYouTubeClass(ThirdPartyYouTubeLib service) { this.service = service; }

    @Override
    public Video getVideoInfo(String id) {
        if (cache == null) cache = service.getVideoInfo(id);
        return cache;
    }
}
```

=====
pattern-grasp-controller.md
---
trigger: model_decision
description: Apply when assigning responsibility for handling system events. Use for coordinating use cases without polluting UI or domain objects with orchestration logic.
globs: "**/*.java"
---

# Controller (GRASP Pattern)

## 1. Recognition & Application Triggers

### 1.1. Problem Context
- Who should be assigned the responsibility for handling an incoming system event?
- UI objects are becoming tightly coupled to business logic.
- Domain entities are becoming polluted with coordination logic.

### 1.2. Triggers
- Use when you need an object to receive and coordinate a system operation.
- Use to maintain low coupling between the UI and the Domain layer.

## 2. Implementation Guidelines

1. **Identify System Events**: Determine which events need to be handled.
2. **Create Controller Class**: Create a class (e.g., Service or Facade) to receive these events.
3. **Delegate Work**: The controller should not perform business logic itself; it should delegate to domain objects.
4. **Coordinate Responses**: The controller manages transaction boundaries and coordinates the flow of the operation.

## 3. SOLID & GRASP Compliance

- Low Coupling: UI depends only on the Controller.
- High Cohesion: Controller focuses on coordination, while entities focus on business rules.
- Pure Fabrication: Controller is an artificial class created for architectural health.

## 4. Mandatory Constraints for LLM

1. **Avoid Bloated Controller**: Do not put business logic in the controller. Keep it thin.
2. **Transaction Management**: Controllers are ideal places for managing transactions.

## 5. Structural Template (Java)

```java
public class OrderService {
    private final OrderRepository repository;

    public OrderService(OrderRepository repository) { this.repository = repository; }

    public void processOrder(OrderRequest request) {
        // 1. Retrieval
        var order = repository.findById(request.orderId());
        // 2. Delegation (Information Expert)
        order.applyDiscount(request.discount());
        // 3. Persistence
        repository.save(order);
    }
}
```

=====
pattern-grasp-creator.md
---
trigger: model_decision
description: Apply when determining which class should create instances of another class. Use to assign creation responsibility based on existing relationships and data ownership.
globs: "**/*.java"
---

# Creator (GRASP Pattern)

## 1. Recognition & Application Triggers

### 1.1. Problem Context
- Who should be responsible for creating a new instance of some class?
- Inappropriate assignment of creation responsibility leads to high coupling.

### 1.2. Triggers
- Assign class B the responsibility to create an instance of class A if one of the following is true:
- - B contains or aggregately contains A.
- - B records A.
- - B closely uses A.
- - B has the initializing data for A.

## 2. Implementation Guidelines

1. **Identify Container/Recorder**: Find classes that already have a close relationship with the object to be created.
2. **Add Create Method**: Implement a method in the Creator that instantiates and returns (or stores) the object.
3. **Pass Initializing Data**: The Creator should have or receive the data needed to initialize the new object.

## 3. SOLID & GRASP Compliance

- Low Coupling: By using existing relationships for creation, you avoid introducing new dependencies.
- High Cohesion: Creation responsibility is placed in a logically related class.

## 4. Mandatory Constraints for LLM

1. **Factory Pattern**: If the creation logic is very complex, consider using a Factory instead of the Creator pattern.

## 5. Structural Template (Java)

```java
public class Order {
    private final List<LineItem> items = new ArrayList<>();

    public void addItem(Product product, int quantity) {
        // Order is the Creator for LineItem
        var item = new LineItem(product, quantity);
        items.add(item);
    }
}
```

=====
pattern-grasp-high-cohesion.md
---
trigger: model_decision
description: Apply when keeping classes focused and manageable with closely related responsibilities. Use to avoid God Objects and ensure single-purpose classes.
globs: "**/*.java"
---

# High Cohesion (GRASP Pattern)

## 1. Recognition & Application Triggers

### 1.1. Problem Context
- How to keep objects focused, understandable, and manageable?
- Classes with too many unrelated responsibilities (God Objects) are hard to maintain and reuse.

### 1.2. Triggers
- Use when a class is doing too many different things.
- Use when a class is too large and difficult to understand.
- Use when changes to one part of a class frequently affect unrelated parts.

## 2. Implementation Guidelines

1. **Group Related Responsibilities**: Ensure that all methods and data in a class are closely related to its primary purpose.
2. **Extract Unrelated Logic**: Move responsibilities that don't fit into new or existing classes.
3. **Minimize Dependencies**: A highly cohesive class should depend on fewer other classes.

## 3. SOLID & GRASP Compliance

- Single Responsibility Principle (SRP): High Cohesion is the GRASP equivalent of SRP.
- Maintainability: Cohesive classes are easier to test, understand, and modify.

## 4. Mandatory Constraints for LLM

1. **Avoid 'Fragmentation'**: Don't split classes so much that the system becomes hard to follow due to too many small classes.

## 5. Structural Template (Java)

```java
// Low Cohesion (Bad)
public class UserHandler {
    public void saveUser(User u) { /* db logic */ }
    public void sendEmail(User u) { /* email logic */ }
    public void validateUser(User u) { /* validation */ }
}

// High Cohesion (Good)
public class UserRepository { public void save(User u) { ... } }
public class EmailService { public void send(User u) { ... } }
public class UserValidator { public void validate(User u) { ... } }
```

=====
pattern-grasp-indirection.md
---
trigger: model_decision
description: Apply when reducing direct coupling between components by introducing an intermediary. Use to decouple objects and make them more replaceable.
globs: "**/*.java"
---

# Indirection (GRASP Pattern)

## 1. Recognition & Application Triggers

### 1.1. Problem Context
- How to avoid direct coupling between two or more objects?
- How to decouple objects so that they can be easily replaced or modified?

### 1.2. Triggers
- Use when you want to avoid a direct dependency between components.
- Use when a component needs to be replaceable (e.g., using an interface).

## 2. Implementation Guidelines

### 2.1. Structural Rules
1. **Introduce Intermediary**: Create a class or interface that acts as a buffer between the two components.
2. **Depend on Abstraction**: Ensure components communicate through the intermediary rather than directly.

## 3. SOLID & GRASP Compliance

- Low Coupling: Indirection is a primary tool for achieving low coupling.
- Protected Variations: The intermediary protects one component from changes in another.
- Dependency Inversion Principle (DIP): Indirection via interfaces supports DIP.

## 4. Mandatory Constraints for LLM

1. **Performance**: Every layer of indirection adds a small amount of overhead.
2. **Complexity**: Too much indirection can make the code harder to follow.

## 5. Structural Template (Java)

```java
// Direct coupling (Bad)
public class OrderService {
    private final MySQLRepository repo = new MySQLRepository();
}

// Indirection (Good)
public class OrderService {
    private final Repository repo;
    public OrderService(Repository repo) { this.repo = repo; }
}
```

=====
pattern-grasp-information-expert.md
---
trigger: model_decision
description: Apply when assigning responsibilities to the class that has the information needed to fulfill them. Use to create Rich Domain Models with encapsulated behavior.
globs: "**/*.java"
---

# Information Expert (GRASP Pattern)

## 1. Recognition & Application Triggers

### 1.1. Problem Context
- What is the most basic principle by which responsibilities are assigned to objects?
- Anemic domain models where logic is separated from data.
- Violation of encapsulation (TDA).

### 1.2. Triggers
- Assign a responsibility to the information expert — the class that has the information necessary to fulfill the responsibility.

## 2. Implementation Guidelines

1. **Identify Data Owners**: Find which class has the fields needed for a particular calculation or action.
2. **Place Logic in Data Owner**: Implement the behavior directly in that class.
3. **Tell, Don't Ask**: Instead of asking for data, tell the expert to perform the task.

## 3. SOLID & GRASP Compliance

- High Cohesion: Logic is kept with the data it uses.
- Encapsulation: Objects manage their own state.
- Rich Domain Model: Entities have both state and behavior.

## 4. Mandatory Constraints for LLM

1. **Avoid Bloated Entities**: If an operation requires information from many different experts, consider a Service or a specialized object.

## 5. Structural Template (Java)

```java
public class LineItem {
    private Product product;
    private int quantity;
    public BigDecimal getSubtotal() {
        return product.price().multiply(BigDecimal.valueOf(quantity));
    }
}

public class Order {
    private List<LineItem> items;
    public BigDecimal calculateTotal() {
        return items.stream()
            .map(LineItem::getSubtotal)
            .reduce(BigDecimal.ZERO, BigDecimal::add);
    }
}
```

=====
pattern-grasp-low-coupling.md
---
trigger: model_decision
description: Apply when reducing dependencies between components to minimize change impact. Use to increase reusability and make components more independent.
globs: "**/*.java"
---

# Low Coupling (GRASP Pattern)

## 1. Recognition & Application Triggers

### 1.1. Problem Context
- How to reduce the impact of changes?
- How to increase reusability?
- High dependency between classes makes the system fragile and hard to test.

### 1.2. Triggers
- Use to reduce dependencies between components.
- Use when you want to make components more independent and reusable.

## 2. Implementation Guidelines

1. **Prefer Interfaces**: Depend on abstractions rather than concrete classes.
2. **Use Dependency Injection**: Don't create dependencies inside a class; pass them in.
3. **Limit Visibility**: Keep as many classes and methods as possible private or package-private.
4. **Law of Demeter**: An object should only talk to its immediate neighbors.

## 3. SOLID & GRASP Compliance

- Maintainability: Low coupling makes the system easier to change.
- Testability: Decoupled classes are easier to unit test.
- Reusability: Classes with few dependencies are easier to reuse in other contexts.

## 4. Mandatory Constraints for LLM

1. **Don't take it to extremes**: Some coupling is necessary for objects to work together.

## 5. Structural Template (Java)

```java
// High Coupling (Bad)
public class Service {
    public void run() {
        new ConcreteWorker().doWork();
    }
}

// Low Coupling (Good)
public class Service {
    private final Worker worker;
    public Service(Worker worker) { this.worker = worker; }
    public void run() { worker.doWork(); }
}
```

=====
pattern-grasp-polymorphism.md
---
trigger: model_decision
description: Apply when handling type-based variations through polymorphic method calls instead of conditionals. Use to replace switch/if-else statements based on type.
globs: "**/*.java"
---

# Polymorphism (GRASP Pattern)

## 1. Recognition & Application Triggers

### 1.1. Problem Context
- How to handle related but varying behaviors based on type?
- Massive switch or if/else blocks based on object type.

### 1.2. Triggers
- Use when behavior varies by type.
- Use to replace conditional logic with polymorphic method calls.

## 2. Implementation Guidelines

1. **Define Common Interface**: Create an interface for the varying behavior.
2. **Implement Concrete Variants**: Create a class for each behavior variant.
3. **Invoke Polymorphically**: Call the method on the interface, allowing the runtime to select the correct implementation.

## 3. SOLID & GRASP Compliance

- Open/Closed Principle (OCP): New variants can be added without modifying existing code.
- Indirection: Polymorphism via interfaces provides indirection.

## 4. Mandatory Constraints for LLM

1. **Inheritance depth**: Prefer shallow hierarchies.

## 5. Structural Template (Java)

```java
public interface TaxCalculator { BigDecimal calculate(Order o); }
public class VATCalculator implements TaxCalculator { ... }
public class USATaxCalculator implements TaxCalculator { ... }

public class Order {
    public void applyTax(TaxCalculator calculator) {
        this.tax = calculator.calculate(this);
    }
}
```

=====
pattern-grasp-protected-variations.md
---
trigger: model_decision
description: Apply when isolating system elements from variations by creating stable interfaces around unstable points. Use for integrations, external APIs, and variable algorithms.
globs: "**/*.java"
---

# Protected Variations (GRASP Pattern)

## 1. Recognition & Application Triggers

### 1.1. Problem Context
- How to design objects and systems so that variations or instability in these elements do not have an undesirable impact on other elements?

### 1.2. Triggers
- Use when you identify a point of instability or variation in your system.
- Use to protect stable parts of the system from changing parts.

## 2. Implementation Guidelines

1. **Identify Points of Variation**: Find parts of the code that are likely to change.
2. **Wrap in an Interface**: Create a stable interface around the unstable part.
3. **Use Indirection**: Ensure clients use the stable interface.

## 3. SOLID & GRASP Compliance

- Open/Closed Principle (OCP): Protecting variations is the goal of OCP.
- Low Coupling: Isolating changes reduces coupling.
- Dependency Inversion Principle (DIP): Stable interfaces are at the heart of DIP.

## 4. Mandatory Constraints for LLM

1. **Over-engineering**: Don't protect against variations that are unlikely to happen.

## 5. Structural Template (Java)

```java
// Stable interface protects against variations in external systems
public interface ExternalService { void sync(); }

public class LegacyExternalService implements ExternalService { ... }
public class NewExternalService implements ExternalService { ... }
```

=====
pattern-grasp-pure-fabrication.md
---
trigger: model_decision
description: Apply when assigning responsibilities to artificial classes that don't represent domain concepts. Use for services, repositories, and utilities that support low coupling.
globs: "**/*.java"
---

# Pure Fabrication (GRASP Pattern)

## 1. Recognition & Application Triggers

### 1.1. Problem Context
- What object should have a responsibility, when you do not want to violate High Cohesion and Low Coupling but the solution offered by Information Expert is not appropriate?
- Need to create utility or service classes that don't correspond to domain concepts.

### 1.2. Triggers
- Use when assigning a responsibility to an Information Expert would violate cohesion or coupling.
- Use when you need to create a helper class that doesn't represent a real-world concept.

## 2. Implementation Guidelines

1. **Identify Misfit Responsibilities**: Find responsibilities that don't fit well in existing domain classes.
2. **Create Artificial Class**: Create a new class whose sole purpose is to fulfill these responsibilities.
3. **Focus on Service**: Pure fabrications are often services, factories, or repositories.

## 3. SOLID & GRASP Compliance

- High Cohesion: The fabricated class has a focused set of related responsibilities.
- Low Coupling: Domain classes remain decoupled from infrastructure concerns.
- Single Responsibility Principle: Each fabrication focuses on one concern.

## 4. Mandatory Constraints for LLM

1. **Don't Overuse**: Pure fabrications should support, not replace, a rich domain model.
2. **Naming**: Name fabrications by their responsibility (e.g., `OrderRepository`, `EmailService`).

## 5. Structural Template (Java)

```java
// Pure Fabrication: Repository (doesn't represent a domain concept)
public interface OrderRepository {
    Optional<Order> findById(UUID id);
    void save(Order order);
}

// Pure Fabrication: Service (coordinates work)
public class NotificationService {
    private final EmailSender emailSender;
    
    public NotificationService(EmailSender emailSender) {
        this.emailSender = emailSender;
    }
    
    public void notifyOrderShipped(Order order) {
        var message = createShippingMessage(order);
        emailSender.send(message);
    }
}
```

=====
principle-boy-scout-rule.md
---
trigger: model_decision
description: Apply Boy-Scout Rule to leave code cleaner than you found it. Use to prevent technical debt accumulation through continuous small improvements.
globs: "**/*.java"
---

# Boy-Scout Rule

## 1. Recognition & Application Triggers

### 1.1. Problem Context
- Technical debt accumulates over time.
- Code quality degrades with each modification.
- Small issues are ignored because "it's not my code."
- Refactoring is postponed indefinitely.

### 1.2. Triggers
- Use when making any change to existing code.
- Use when you notice a small improvement opportunity.
- Use when code is slightly messy but "works."
- Use to resist the temptation to leave things as-is.

## 2. Implementation Guidelines

### 2.1. Structural Rules
1. **Small Improvements**: Make at least one small improvement with each commit.
2. **Opportunistic Refactoring**: Clean up code you're already touching.
3. **No Broken Windows**: Don't leave obvious issues for others to fix.
4. **Incremental Progress**: Big cleanups happen through many small changes.

### 2.2. Examples of Small Improvements
- Rename a poorly named variable or method.
- Extract a method from duplicated code.
- Add a missing `final` keyword.
- Remove unused imports or dead code.
- Improve a confusing comment or remove an obsolete one.
- Replace a magic number with a named constant.

## 3. Mandatory Constraints for LLM

1. **Always Improve**: Never leave code worse than you found it.
2. **Scope Appropriately**: Keep improvements related to the current task.
3. **Test Coverage**: Ensure improvements don't break existing tests.
4. **Commit Separately**: Consider separating refactoring from feature commits.

## 4. Structural Template (Java)

```java
// Before (found this while adding a feature)
public void process(String s) {
    if (s != null) {
        if (s.length() > 0) {
            // process
            System.out.println(s.toUpperCase());
        }
    }
}

// After (left it cleaner)
public void process(String input) {
    if (input == null || input.isEmpty()) {
        return;
    }
    var upperCased = input.toUpperCase();
    logger.info("Processed: {}", upperCased);
}

// Improvements made:
// 1. Renamed 's' to 'input'
// 2. Used guard clause instead of nested ifs
// 3. Replaced System.out with proper logging
// 4. Used isEmpty() instead of length() > 0
// 5. Added var for local variable
```

=====
principle-coi.md
---
trigger: model_decision
description: Apply CoI (Composition Over Inheritance) to favor object composition over class inheritance. Use to achieve flexibility and avoid fragile base class problems.
globs: "**/*.java"
---

# CoI (Composition Over Inheritance)

## 1. Recognition & Application Triggers

### 1.1. Problem Context
- Deep inheritance hierarchies that are hard to understand.
- Base class changes break subclasses (fragile base class problem).
- Subclasses inherit unnecessary behavior.
- Need to share behavior across unrelated classes.

### 1.2. Triggers
- Use when inheritance is used only for code reuse (not true "is-a").
- Use when subclasses override most parent methods.
- Use when you need behavior from multiple sources (Java has no multiple inheritance).
- Use when the relationship is "has-a" or "uses-a" rather than "is-a."

## 2. Implementation Guidelines

1. **Favor "has-a"**: Compose objects that provide needed behavior.
2. **Delegate**: Forward calls to composed objects.
3. **Interface Inheritance**: Inherit interfaces (contracts), not implementations.
4. **Shallow Hierarchies**: Keep inheritance depth to 1-2 levels maximum.

## 3. Mandatory Constraints for LLM

1. **Test for LSP**: Only use inheritance when subtypes are truly substitutable.
2. **Prefer Interfaces**: Define contracts with interfaces, implement with composition.
3. **Inject Behavior**: Use constructor injection for composed behaviors.
4. **No Deep Hierarchies**: Avoid inheritance chains deeper than 2 levels.

## 4. Structural Template (Java)

```java
// Inheritance (Problematic)
public class TextBox extends Rectangle {
    // Inherits draw(), resize(), etc. - but is TextBox really a Rectangle?
}

// Composition (Better)
public class TextBox {
    private final Rectangle bounds;  // Has-a relationship
    private final TextRenderer renderer;
    
    public TextBox(Rectangle bounds, TextRenderer renderer) {
        this.bounds = bounds;
        this.renderer = renderer;
    }
    
    public void draw(Canvas canvas) {
        bounds.draw(canvas);
        renderer.render(canvas, bounds);
    }
}

// Strategy via Composition
public class PaymentProcessor {
    private final PaymentStrategy strategy;  // Composed behavior
    
    public PaymentProcessor(PaymentStrategy strategy) {
        this.strategy = strategy;
    }
    
    public Receipt process(Payment payment) {
        return strategy.execute(payment);
    }
}
```

=====
principle-cqs.md
---
trigger: model_decision
description: Apply CQS (Command Query Separation) to separate methods that change state from those that return data. Use to improve predictability and reduce side effects.
globs: "**/*.java"
---

# CQS (Command Query Separation)

## 1. Recognition & Application Triggers

### 1.1. Problem Context
- Methods both modify state and return values, causing confusion.
- Side effects are hidden in getter-like methods.
- Difficult to reason about code behavior.
- Testing is complicated by methods that do too much.

### 1.2. Triggers
- Use when methods mix state changes with data retrieval.
- Use when calling a "getter" unexpectedly modifies state.
- Use when method names don't clearly indicate their effects.
- Use when debugging is difficult due to hidden side effects.

## 2. Implementation Guidelines

1. **Commands**: Methods that change state should return `void`.
2. **Queries**: Methods that return data should not change state.
3. **Clear Naming**: Commands use verbs (create, update, delete); queries use nouns or getters.
4. **Idempotent Queries**: Calling a query multiple times should yield the same result.

## 3. Mandatory Constraints for LLM

1. **Pure Queries**: Getters and find methods must not modify state.
2. **Void Commands**: State-changing methods should return void (or return `this` for fluent APIs).
3. **No Surprises**: Method behavior must match its name and signature.
4. **Exception**: Factory methods may create and return objects.

## 4. Structural Template (Java)

```java
// CQS Violation (Bad) - Mixed command and query
public class Stack<T> {
    public T pop() {  // Changes state AND returns value
        var item = items.removeLast();
        return item;
    }
}

// CQS Compliant (Good) - Separated
public class Stack<T> {
    // Query - returns data, no state change
    public T peek() {
        return items.getLast();
    }
    
    // Command - changes state, returns void
    public void pop() {
        items.removeLast();
    }
    
    // Usage: var item = stack.peek(); stack.pop();
}

// CQS in Repository
public interface OrderRepository {
    // Queries
    Optional<Order> findById(UUID id);
    List<Order> findByCustomer(UUID customerId);
    
    // Commands
    void save(Order order);
    void delete(UUID id);
}
```

=====
principle-curlys-law.md
---
trigger: model_decision
description: Apply Curly's Law (Do One Thing) to ensure each code unit has a single purpose. Use for methods, classes, and modules to maximize focus and clarity.
globs: "**/*.java"
---

# Curly's Law (Do One Thing)

## 1. Recognition & Application Triggers

### 1.1. Problem Context
- Methods that do multiple unrelated things.
- Classes with too many responsibilities.
- Variables that change meaning during their lifetime.
- Functions that are hard to name because they do too much.

### 1.2. Triggers
- Use when a method name requires "and" to describe it.
- Use when a variable is reused for different purposes.
- Use when you can't easily write a single test for a method.
- Use when a class has multiple reasons to change.

## 2. Implementation Guidelines

1. **Single Purpose Methods**: Each method does exactly one thing.
2. **Single Purpose Variables**: Each variable represents one concept.
3. **Single Level of Abstraction**: Don't mix high-level and low-level code.
4. **Cohesive Classes**: All methods relate to a single responsibility.

## 3. Mandatory Constraints for LLM

1. **One Thing Per Method**: If a method does two things, split it.
2. **Descriptive Names**: If you can't name it simply, it does too much.
3. **No Variable Reuse**: Don't repurpose variables for different meanings.
4. **Short Methods**: Methods should typically be 5-15 lines.

## 4. Structural Template (Java)

```java
// Violates Curly's Law (Bad) - Does multiple things
public void processOrder(Order order) {
    // Validates
    if (order.items().isEmpty()) throw new ValidationException("No items");
    // Calculates
    var total = order.items().stream().mapToDouble(Item::price).sum();
    // Persists
    repository.save(order);
    // Notifies
    emailService.send(order.customerEmail(), "Order confirmed");
}

// Follows Curly's Law (Good) - Each method does one thing
public void processOrder(Order order) {
    validate(order);
    var total = calculateTotal(order);
    save(order);
    notifyCustomer(order);
}

private void validate(Order order) {
    if (order.items().isEmpty()) throw new ValidationException("No items");
}

private BigDecimal calculateTotal(Order order) {
    return order.items().stream()
        .map(Item::price)
        .reduce(BigDecimal.ZERO, BigDecimal::add);
}

private void save(Order order) {
    repository.save(order);
}

private void notifyCustomer(Order order) {
    emailService.send(order.customerEmail(), "Order confirmed");
}
```

=====
principle-die.md
---
trigger: model_decision
description: Apply DIE (Duplication Is Evil) to aggressively eliminate all forms of duplication. Use alongside DRY to enforce single source of truth across code, docs, and config.
globs: "**/*.java"
---

# DIE (Duplication Is Evil)

## 1. Recognition & Application Triggers

### 1.1. Problem Context
- Code duplication leads to maintenance nightmares.
- Bug fixes must be applied in multiple places.
- Logical contradictions arise from inconsistent duplicate updates.
- Information or algorithms get lost in the noise of duplication.

### 1.2. Triggers
- **Imposed Duplication**: Developer is forced to duplicate due to knowledge gaps.
- **Inadvertent Duplication**: Developer doesn't realize they're duplicating.
- **Impatient Duplication**: Copy-paste to save time.
- **Inter-developer Duplication**: Multiple developers create similar code independently.

## 2. Implementation Guidelines

1. **Code Duplication**: Same logic in multiple methods/classes.
2. **Data Duplication**: Same data stored in multiple places.
3. **Documentation Duplication**: Comments that repeat what code says.
4. **Configuration Duplication**: Same settings in multiple config files.

## 3. Mandatory Constraints for LLM

1. **Regular Code Reviews**: Identify duplications during review process.
2. **Naming Conventions**: Consistent naming helps identify similar concepts.
3. **Refactor Immediately**: Don't leave duplication "for later."
4. **Extract Utilities**: Common operations belong in utility classes.

## 4. Structural Template (Java)

```java
// Duplication (Bad)
public class UserService {
    public boolean isValidEmail(String email) {
        return email != null && email.contains("@") && email.contains(".");
    }
}
public class ContactService {
    public boolean checkEmail(String email) {
        return email != null && email.contains("@") && email.contains(".");
    }
}

// Single Source (Good)
public final class EmailValidator {
    private static final Pattern EMAIL_PATTERN = Pattern.compile("^[\\w.-]+@[\\w.-]+\\.[a-zA-Z]{2,}$");
    
    public static boolean isValid(String email) {
        return email != null && EMAIL_PATTERN.matcher(email).matches();
    }
}
// Usage: EmailValidator.isValid(email);
```

=====
---
trigger: model_decision
description: Apply DRY (Don't Repeat Yourself) to eliminate code duplication. Use to ensure every piece of knowledge has a single, authoritative representation.
globs: "**/*.java"
---

# DRY (Don't Repeat Yourself)

## 1. Recognition & Application Triggers

### 1.1. Problem Context
- Same logic appears in multiple places in the codebase.
- Bug fixes need to be applied in multiple locations.
- Changes to business rules require updates across many files.
- Copy-paste programming is prevalent.

### 1.2. Triggers
- Use when you see the same code block repeated 2+ times.
- Use when the same business rule is implemented in multiple places.
- Use when constants or magic values are duplicated.
- Use when similar data structures exist without a common abstraction.

## 2. Implementation Guidelines

1. **Extract Common Logic**: Move repeated code into shared methods or classes.
2. **Use Constants**: Define magic numbers and strings as named constants.
3. **Create Abstractions**: Build common base classes or interfaces for shared behavior.
4. **Centralize Configuration**: Keep configuration in one place (properties, constants class).
5. **Apply Rule of Three**: Consider extracting after seeing duplication 3 times.

## 3. Mandatory Constraints for LLM

1. **Single Source of Truth**: Every piece of knowledge must exist in exactly one place.
2. **Extract Helper Methods**: Common operations should be in utility or helper methods.
3. **Centralize Constants**: No magic numbers or strings scattered in code.
4. **Don't Over-DRY**: Don't force unification of code that only looks similar but has different reasons to change.

## 4. Structural Template (Java)

```java
// DRY Violation (Bad)
public class OrderService {
    public void validateOrder(Order o) {
        if (o.total().compareTo(BigDecimal.ZERO) <= 0) throw new ValidationException("Invalid total");
    }
}
public class InvoiceService {
    public void validateInvoice(Invoice i) {
        if (i.amount().compareTo(BigDecimal.ZERO) <= 0) throw new ValidationException("Invalid amount");
    }
}

// DRY Compliant (Good)
public class MoneyValidator {
    public static void requirePositive(BigDecimal amount, String fieldName) {
        if (amount.compareTo(BigDecimal.ZERO) <= 0) {
            throw new ValidationException("Invalid " + fieldName);
        }
    }
}
// Usage: MoneyValidator.requirePositive(order.total(), "total");
```

=====
principle-gigo.md
---
trigger: model_decision
description: Apply GIGO (Garbage In, Garbage Out) to validate all inputs early. Use to prevent invalid data from propagating through the system causing hard-to-debug issues.
globs: "**/*.java"
---

# GIGO (Garbage In, Garbage Out)

## 1. Recognition & Application Triggers

### 1.1. Problem Context
- Invalid data causes failures deep in the system.
- Errors are hard to trace back to their source.
- Null values propagate and cause NullPointerExceptions far from origin.
- Bad data corrupts database or downstream systems.

### 1.2. Triggers
- Use at system boundaries (API endpoints, file readers, message consumers).
- Use when accepting user input.
- Use when integrating with external systems.
- Use when data enters the domain layer.

## 2. Implementation Guidelines

1. **Validate Early**: Check inputs at the system boundary.
2. **Fail Fast**: Reject invalid data immediately with clear error messages.
3. **Sanitize Input**: Clean and normalize data before processing.
4. **Domain Validation**: Enforce business rules in domain objects.

## 3. Mandatory Constraints for LLM

1. **Boundary Validation**: All external input must be validated.
2. **Null Checks**: Use `Objects.requireNonNull()` or `Optional`.
3. **Clear Errors**: Validation errors must identify the problem clearly.
4. **Valid by Construction**: Domain objects should be valid upon creation.

## 4. Structural Template (Java)

```java
// No Validation (Bad) - Garbage propagates
public class OrderService {
    public void createOrder(OrderRequest request) {
        var order = new Order(request.customerId(), request.items());
        repository.save(order);  // Might save invalid data
    }
}

// Early Validation (Good) - Fail fast at boundary
public class OrderController {
    public OrderResponse createOrder(@Valid OrderRequest request) {
        return orderService.createOrder(request);
    }
}

public record OrderRequest(
    @NotNull @NotBlank String customerId,
    @NotEmpty List<@Valid ItemRequest> items
) {
    public OrderRequest {
        Objects.requireNonNull(customerId, "customerId is required");
        Objects.requireNonNull(items, "items is required");
        if (items.isEmpty()) {
            throw new IllegalArgumentException("Order must have at least one item");
        }
    }
}

// Domain object - valid by construction
public record Order(CustomerId customerId, List<LineItem> items) {
    public Order {
        Objects.requireNonNull(customerId);
        items = List.copyOf(Objects.requireNonNull(items));
        if (items.isEmpty()) {
            throw new DomainException("Order must contain items");
        }
    }
}
```

=====
principle-hollywood.md
---
trigger: model_decision
description: Apply Hollywood Principle (Don't call us, we'll call you) to invert control flow. Use for frameworks, event systems, and callback-based architectures.
globs: "**/*.java"
---

# Hollywood Principle ("Don't Call Us, We'll Call You")

## 1. Recognition & Application Triggers

### 1.1. Problem Context
- Low-level components call high-level components directly.
- Tight coupling between framework and application code.
- Difficulty extending or customizing framework behavior.
- Circular dependencies between modules.

### 1.2. Triggers
- Use when designing frameworks or libraries.
- Use when implementing event-driven architectures.
- Use when applying Template Method or Strategy patterns.
- Use when implementing plugin or extension systems.

## 2. Implementation Guidelines

1. **Framework Calls You**: High-level code defines when to call low-level code.
2. **Callbacks and Hooks**: Provide extension points, not direct calls.
3. **Event-Driven**: Use events/listeners instead of direct method calls.
4. **Dependency Injection**: Framework injects dependencies, not the reverse.

## 3. Mandatory Constraints for LLM

1. **Inverted Control**: Application code registers with framework, not vice versa.
2. **Abstract Hooks**: Define abstract methods or interfaces for extension.
3. **Event Emission**: Emit events; let subscribers decide how to handle.
4. **Lifecycle Management**: Framework controls object lifecycle.

## 4. Structural Template (Java)

```java
// Without Hollywood Principle (Bad) - Application calls framework
public class MyApp {
    public void run() {
        var framework = new Framework();
        framework.init();
        framework.loadConfig();
        framework.start();  // Application controls framework
        doMyStuff();
        framework.stop();
    }
}

// With Hollywood Principle (Good) - Framework calls application
public abstract class Application {
    // Template Method - framework controls flow
    public final void run() {
        init();
        configure();    // Hook for subclass
        start();
        onStarted();    // Hook for subclass
        waitForShutdown();
        onShutdown();   // Hook for subclass
    }
    
    protected abstract void configure();
    protected void onStarted() {} // Optional hook
    protected void onShutdown() {} // Optional hook
}

public class MyApp extends Application {
    @Override
    protected void configure() {
        // Framework calls this when it's ready
        registerService(new MyService());
    }
    
    @Override
    protected void onStarted() {
        logger.info("Application started");
    }
}

// Event-based Hollywood Principle
public interface OrderEventListener {
    void onOrderCreated(OrderCreatedEvent event);
}

public class OrderService {
    private final List<OrderEventListener> listeners = new ArrayList<>();
    
    public void addListener(OrderEventListener listener) {
        listeners.add(listener);  // Don't call us...
    }
    
    public void createOrder(Order order) {
        repository.save(order);
        // ...we'll call you
        listeners.forEach(l -> l.onOrderCreated(new OrderCreatedEvent(order)));
    }
}
```

=====
principle-ioc.md
---
trigger: model_decision
description: Apply IoC (Inversion of Control) to decouple components by inverting dependency flow. Use with DI frameworks to let containers manage object creation and wiring.
globs: "**/*.java"
---

# IoC (Inversion of Control) - Hollywood Principle

## 1. Recognition & Application Triggers

### 1.1. Problem Context
- Classes create their own dependencies using `new`.
- High coupling between classes and their concrete dependencies.
- Difficult to test classes in isolation.
- Hard to swap implementations without modifying code.

### 1.2. Triggers
- Use when classes instantiate their dependencies directly.
- Use when you need to swap implementations (e.g., for testing).
- Use when configuration should determine which implementations to use.
- Use when you want to centralize object creation and lifecycle management.

## 2. Implementation Guidelines

1. **Dependency Injection**: Pass dependencies through constructors.
2. **Program to Interfaces**: Depend on abstractions, not concretions.
3. **Container Management**: Let the IoC container wire dependencies.
4. **Configuration Over Code**: Define wiring in configuration, not in business code.

## 3. Mandatory Constraints for LLM

1. **No `new` for Services**: Never instantiate service dependencies directly.
2. **Constructor Injection Only**: No field injection, no setter injection.
3. **Interface Dependencies**: Depend on interfaces, not concrete classes.
4. **Immutable Dependencies**: Mark injected fields as `final`.

## 4. Structural Template (Java)

```java
// Without IoC (Bad) - Direct instantiation
public class OrderService {
    private final OrderRepository repository = new JdbcOrderRepository();
    private final EmailService emailService = new SmtpEmailService();
}

// With IoC (Good) - Constructor Injection
public class OrderService {
    private final OrderRepository repository;
    private final EmailService emailService;
    
    public OrderService(OrderRepository repository, EmailService emailService) {
        this.repository = Objects.requireNonNull(repository);
        this.emailService = Objects.requireNonNull(emailService);
    }
    
    public void createOrder(Order order) {
        repository.save(order);
        emailService.sendConfirmation(order);
    }
}

// Spring Configuration
@Configuration
public class AppConfig {
    @Bean
    public OrderService orderService(OrderRepository repo, EmailService email) {
        return new OrderService(repo, email);
    }
}
```

=====
principle-kiss.md
---
trigger: model_decision
description: Apply KISS (Keep It Simple, Stupid) when code becomes overly complex. Use to favor straightforward solutions over clever or over-engineered approaches.
globs: "**/*.java"
---

# KISS (Keep It Simple, Stupid)

## 1. Recognition & Application Triggers

### 1.1. Problem Context
- Code is difficult to understand or explain to others.
- Simple tasks require complex implementations.
- Over-engineering with unnecessary abstractions or patterns.
- "Clever" code that sacrifices readability for brevity.

### 1.2. Triggers
- Use when a simpler solution exists but was overlooked.
- Use when code requires extensive comments to explain what it does.
- Use when debugging takes longer than expected due to complexity.
- Use when new team members struggle to understand the codebase.

## 2. Implementation Guidelines

1. **Prefer Clarity**: Write code that is easy to read and understand.
2. **Avoid Premature Abstraction**: Don't create abstractions until they're needed.
3. **Use Standard Solutions**: Prefer well-known patterns over custom inventions.
4. **Minimize Moving Parts**: Reduce the number of components, layers, and indirections.
5. **Delete Dead Code**: Remove unused code, commented-out blocks, and obsolete features.

## 3. Mandatory Constraints for LLM

1. **No Over-Engineering**: Don't add patterns or abstractions "just in case."
2. **Readable Names**: Use clear, descriptive names for variables, methods, and classes.
3. **Short Methods**: Keep methods focused and under 20-30 lines when possible.
4. **Flat Hierarchies**: Avoid deep inheritance; prefer composition.

## 4. Structural Template (Java)

```java
// Complex (Bad)
public String processData(String input) {
    return Optional.ofNullable(input)
        .map(String::trim)
        .filter(s -> !s.isEmpty())
        .map(s -> s.substring(0, 1).toUpperCase() + s.substring(1))
        .orElseGet(() -> "default");
}

// Simple (Good)
public String processData(String input) {
    if (input == null || input.isBlank()) {
        return "default";
    }
    var trimmed = input.trim();
    return Character.toUpperCase(trimmed.charAt(0)) + trimmed.substring(1);
}
```

=====
principle-lod.md
---
trigger: model_decision
description: Apply LoD (Law of Demeter) to reduce coupling by limiting object interactions. Use when objects access deeply nested properties or "talk to strangers."
globs: "**/*.java"
---

# LoD (Law of Demeter) - "Don't Talk to Strangers"

## 1. Recognition & Application Triggers

### 1.1. Problem Context
- Method chains like `a.getB().getC().doSomething()` (train wrecks).
- Objects know too much about the internal structure of other objects.
- Changes to internal structure ripple through the codebase.
- High coupling between unrelated classes.

### 1.2. Triggers
- Use when you see method chains longer than one dot.
- Use when a method accesses objects through other objects' getters.
- Use when tests require complex mock setups due to deep dependencies.
- Use when changes to one class break many unrelated classes.

## 2. Implementation Guidelines

A method M of object O may only call methods of:
1. **O itself** - the object's own methods.
2. **M's parameters** - objects passed as arguments.
3. **Objects created within M** - locally instantiated objects.
4. **O's direct components** - fields of the object.

## 3. Mandatory Constraints for LLM

1. **No Train Wrecks**: Avoid `a.b().c().d()` chains.
2. **Tell, Don't Ask**: Command objects to do work rather than querying their state.
3. **Encapsulate Traversal**: If navigation is needed, encapsulate it in a method.
4. **Facade for Complex Structures**: Provide simplified interfaces to complex object graphs.

## 4. Structural Template (Java)

```java
// LoD Violation (Bad) - Train wreck
public class OrderProcessor {
    public void process(Order order) {
        var discount = order.getCustomer().getAccount().getDiscountRate();
        var address = order.getCustomer().getAddress().getStreet();
    }
}

// LoD Compliant (Good) - Tell, don't ask
public class Order {
    private final Customer customer;
    
    public BigDecimal getApplicableDiscount() {
        return customer.getDiscountRate(); // Customer handles the details
    }
    
    public String getDeliveryStreet() {
        return customer.getDeliveryStreet();
    }
}

public class OrderProcessor {
    public void process(Order order) {
        var discount = order.getApplicableDiscount();
        var address = order.getDeliveryStreet();
    }
}
```

=====
principle-oaoo.md
---
trigger: model_decision
description: Apply OAOO (Once And Only Once) to ensure each behavior is implemented exactly once. Use as the refactoring goal for eliminating all forms of duplication.
globs: "**/*.java"
---

# OAOO (Once And Only Once)

## 1. Recognition & Application Triggers

### 1.1. Problem Context
- Same behavior implemented in multiple places.
- Similar code structures repeated throughout the codebase.
- Business rules scattered across multiple classes.
- Copy-paste programming leads to inconsistencies.

### 1.2. Triggers
- Use when refactoring duplicated code.
- Use when extracting common patterns.
- Use when centralizing business rules.
- Use as the goal metric for DRY compliance.

## 2. Implementation Guidelines

1. **Single Implementation**: Each behavior exists in exactly one place.
2. **Extract Mercilessly**: When you see duplication, extract immediately.
3. **Centralize Rules**: Business rules belong in domain objects or dedicated rule classes.
4. **Template Methods**: Use for algorithms with varying steps.

## 3. Mandatory Constraints for LLM

1. **No Copy-Paste**: Never duplicate code; extract and reuse.
2. **Single Source of Truth**: Constants, rules, and configurations in one place.
3. **Refactor Immediately**: Don't leave duplication for later cleanup.
4. **Parameterize Differences**: Use parameters to handle variations.

## 4. Structural Template (Java)

```java
// OAOO Violation (Bad) - Same calculation in multiple places
public class InvoiceService {
    public BigDecimal calculateTotal(Invoice inv) {
        return inv.subtotal().add(inv.subtotal().multiply(TAX_RATE));
    }
}
public class QuoteService {
    public BigDecimal calculateTotal(Quote q) {
        return q.subtotal().add(q.subtotal().multiply(TAX_RATE));
    }
}

// OAOO Compliant (Good) - Single implementation
public final class TaxCalculator {
    private static final BigDecimal TAX_RATE = new BigDecimal("0.20");
    
    public static BigDecimal withTax(BigDecimal subtotal) {
        return subtotal.add(subtotal.multiply(TAX_RATE));
    }
}

// Or using an interface for polymorphism
public interface Taxable {
    BigDecimal subtotal();
    
    default BigDecimal totalWithTax() {
        return TaxCalculator.withTax(subtotal());
    }
}
```

=====
principle-pla.md
---
trigger: model_decision
description: Apply PLA (Principle of Least Astonishment) to design APIs that behave as users expect. Use to reduce surprises, confusion, and bugs from unexpected behavior.
globs: "**/*.java"
---

# PLA (Principle of Least Astonishment)

## 1. Recognition & Application Triggers

### 1.1. Problem Context
- Methods behave unexpectedly based on their names.
- Side effects are hidden or surprising.
- API behavior differs from common conventions.
- Users frequently misuse the API due to confusion.

### 1.2. Triggers
- Use when naming methods, classes, or parameters.
- Use when designing API contracts and return types.
- Use when handling edge cases and errors.
- Use when choosing default behaviors.

## 2. Implementation Guidelines

1. **Descriptive Names**: Names should accurately describe behavior.
2. **Follow Conventions**: Adhere to language and framework conventions.
3. **Predictable Behavior**: Similar methods should behave similarly.
4. **Explicit Over Implicit**: Make behavior obvious, not magical.
5. **Fail Fast**: Throw exceptions early rather than returning invalid data.

## 3. Mandatory Constraints for LLM

1. **No Hidden Side Effects**: Methods named `get*` or `find*` must not modify state.
2. **Standard Return Types**: `findById` returns `Optional`, collections return empty list (not null).
3. **Consistent Naming**: Use Java conventions (camelCase, verb-noun methods).
4. **Document Surprises**: If something is unusual, document it prominently.

## 4. Structural Template (Java)

```java
// Astonishing (Bad)
public class UserService {
    public User getUser(Long id) {
        auditLog.record("User accessed: " + id);  // Surprise side effect!
        return cache.computeIfAbsent(id, this::loadUser);  // Surprise caching!
    }
    
    public List<User> findUsers() {
        return users.isEmpty() ? null : users;  // Surprise null!
    }
}

// Least Astonishment (Good)
public class UserService {
    // Name clearly indicates side effect
    public User getUserAndLogAccess(Long id) {
        auditLog.record("User accessed: " + id);
        return loadUser(id);
    }
    
    // Pure query, no side effects
    public Optional<User> findById(Long id) {
        return Optional.ofNullable(cache.get(id));
    }
    
    // Returns empty list, never null
    public List<User> findAll() {
        return List.copyOf(users);
    }
}
```

=====
principle-robustness.md
---
trigger: model_decision
description: Apply Robustness Principle (Postel's Law) to be conservative in output and liberal in input. Use for APIs and integrations to maximize interoperability.
globs: "**/*.java"
---

# Robustness Principle (Postel's Law)

## 1. Recognition & Application Triggers

### 1.1. Problem Context
- APIs that break when receiving slightly malformed input.
- Strict validation that rejects valid data due to minor formatting issues.
- Integration failures due to whitespace or case sensitivity.
- Systems that can't evolve because clients depend on exact output format.

### 1.2. Triggers
- Use when designing APIs that will be consumed by external systems.
- Use when integrating with third-party services.
- Use when building systems that need to be forward-compatible.
- Use when handling user input or external data.

## 2. Implementation Guidelines

1. **Conservative Output**: Produce strict, well-formed, documented output.
2. **Liberal Input**: Accept variations in input format when meaning is clear.
3. **Tolerant Reader**: Ignore unknown fields in received data.
4. **Graceful Degradation**: Handle edge cases without crashing.

## 3. Mandatory Constraints for LLM

1. **Trim Inputs**: Remove leading/trailing whitespace from strings.
2. **Normalize Data**: Convert to canonical form (e.g., lowercase emails).
3. **Ignore Unknown**: Don't fail on unexpected fields in JSON/XML.
4. **Strict Output**: Always produce valid, consistent output format.

## 4. Structural Template (Java)

```java
// Brittle (Bad) - Strict input validation
public User parseUser(Map<String, String> data) {
    if (!data.containsKey("email")) throw new ValidationException("Missing email");
    return new User(data.get("email"));  // Fails on "EMAIL" or " email"
}

// Robust (Good) - Liberal input, conservative output
public User parseUser(Map<String, String> data) {
    var email = findValue(data, "email")
        .map(String::trim)
        .map(String::toLowerCase)
        .filter(this::isValidEmail)
        .orElseThrow(() -> new ValidationException("Valid email required"));
    
    return new User(email);  // Always lowercase, trimmed
}

private Optional<String> findValue(Map<String, String> data, String key) {
    return data.entrySet().stream()
        .filter(e -> e.getKey().equalsIgnoreCase(key))
        .map(Map.Entry::getValue)
        .filter(v -> v != null && !v.isBlank())
        .findFirst();
}

// Jackson configuration for tolerant reading
@JsonIgnoreProperties(ignoreUnknown = true)
public record ApiResponse(String status, String message) {}
```

=====
principle-slap.md
---
trigger: model_decision
description: Apply SLAP (Single Level of Abstraction Principle) to keep methods at one abstraction level. Use to improve readability by not mixing high-level and low-level code.
globs: "**/*.java"
---

# SLAP (Single Level of Abstraction Principle)

## 1. Recognition & Application Triggers

### 1.1. Problem Context
- Methods mix high-level operations with low-level details.
- Code is hard to read because abstraction levels jump around.
- Business logic is intertwined with implementation details.
- Methods are long and hard to understand at a glance.

### 1.2. Triggers
- Use when a method contains both business concepts and technical details.
- Use when reading a method requires mental context-switching.
- Use when some lines describe "what" while others describe "how."
- Use when extracting methods would improve readability.

## 2. Implementation Guidelines

1. **Consistent Abstraction**: All statements in a method should be at the same level.
2. **Extract Lower Levels**: Move lower-level details into separate methods.
3. **Stepdown Rule**: Code should read like a top-down narrative.
4. **Name by Intent**: Method names should describe what, not how.

## 3. Mandatory Constraints for LLM

1. **No Mixed Levels**: High-level steps shouldn't include low-level details.
2. **Readable Flow**: Method should read like a summary of steps.
3. **Extract Aggressively**: Create helper methods for lower-level operations.
4. **Descriptive Names**: Helper method names explain their purpose.

## 4. Structural Template (Java)

```java
// Mixed Abstraction Levels (Bad)
public void processOrder(Order order) {
    // High level
    if (!order.isValid()) throw new ValidationException("Invalid order");
    
    // Low level details mixed in
    var conn = dataSource.getConnection();
    var stmt = conn.prepareStatement("INSERT INTO orders...");
    stmt.setString(1, order.id());
    stmt.executeUpdate();
    
    // High level again
    notifyCustomer(order);
    
    // Low level again
    var props = new Properties();
    props.put("mail.smtp.host", smtpHost);
    var session = Session.getInstance(props);
    // ...
}

// Single Level of Abstraction (Good)
public void processOrder(Order order) {
    validateOrder(order);
    saveOrder(order);
    notifyCustomer(order);
    updateInventory(order);
}

private void validateOrder(Order order) {
    if (!order.isValid()) {
        throw new ValidationException("Invalid order");
    }
}

private void saveOrder(Order order) {
    orderRepository.save(order);
}

private void notifyCustomer(Order order) {
    emailService.sendOrderConfirmation(order);
}

private void updateInventory(Order order) {
    inventoryService.reserve(order.items());
}
```

=====
principle-soc.md
---
trigger: model_decision
description: Apply SoC (Separation of Concerns) to divide programs into distinct sections. Use to isolate business logic, data access, and UI into independent modules.
globs: "**/*.java"
---

# SoC (Separation of Concerns)

## 1. Recognition & Application Triggers

### 1.1. Problem Context
- Code handles multiple unrelated responsibilities in one place.
- Changes to one aspect (e.g., UI) require changes to unrelated aspects (e.g., business logic).
- Modules are tightly coupled and hard to test in isolation.
- Code reuse is difficult because concerns are intertwined.

### 1.2. Triggers
- Use when a class/method handles both presentation and business logic.
- Use when data access code is mixed with domain logic.
- Use when cross-cutting concerns (logging, security) pollute business code.
- Use when the same code block handles validation, transformation, and persistence.

## 2. Implementation Guidelines

1. **Layered Architecture**: Separate UI, Business Logic, and Data Access layers.
2. **Single Purpose Modules**: Each module addresses one concern.
3. **Clean Interfaces**: Define clear contracts between concerns.
4. **Cross-Cutting via AOP**: Use aspects for logging, security, transactions.

## 3. Mandatory Constraints for LLM

1. **No Mixed Concerns**: Business logic must not contain UI or persistence code.
2. **Layer Independence**: Each layer should be testable in isolation.
3. **DTOs at Boundaries**: Use DTOs to transfer data between layers.
4. **Cohesive Modules**: Group functionally related code together.

## 4. Structural Template (Java)

```java
// Mixed Concerns (Bad)
public class OrderController {
    public void createOrder(HttpRequest req) {
        var json = req.getBody();
        var order = new Order(json.get("product"), json.get("qty"));
        if (order.quantity() > 0) {
            jdbcTemplate.update("INSERT INTO orders...", order);
            sendEmail("Order created");
        }
    }
}

// Separated Concerns (Good)
// Controller - HTTP concern
public class OrderController {
    private final OrderService service;
    public OrderResponse createOrder(OrderRequest request) {
        return service.createOrder(request);
    }
}
// Service - Business logic concern
public class OrderService {
    private final OrderRepository repository;
    public OrderResponse createOrder(OrderRequest request) { ... }
}
// Repository - Data access concern
public class OrderRepository {
    public void save(Order order) { ... }
}
```

=====
principle-solid.md
---
trigger: model_decision
description: Apply SOLID principles for maintainable OOP design. Use to ensure classes are focused, extensible, substitutable, interface-segregated, and depend on abstractions.
globs: "**/*.java"
---

# SOLID Principles

## 1. Recognition & Application Triggers

### 1.1. Problem Context
- Classes are becoming too large with multiple responsibilities.
- Modifications to one part of the system require changes in unrelated parts.
- Subclasses cannot be substituted for their base classes without breaking behavior.
- Clients are forced to depend on interfaces they don't use.
- High-level modules depend on low-level implementation details.

### 1.2. Triggers
- **S (SRP)**: A class has more than one reason to change.
- **O (OCP)**: Adding new functionality requires modifying existing code.
- **L (LSP)**: Subtypes cannot be used interchangeably with their base types.
- **I (ISP)**: Clients implement interface methods they don't need.
- **D (DIP)**: High-level modules instantiate low-level modules directly.

## 2. Implementation Guidelines

### 2.1. The Five Principles
1. **Single Responsibility Principle (SRP)**: A class should have only one reason to change.
2. **Open/Closed Principle (OCP)**: Software entities should be open for extension, closed for modification.
3. **Liskov Substitution Principle (LSP)**: Subtypes must be substitutable for their base types.
4. **Interface Segregation Principle (ISP)**: Clients should not be forced to depend on interfaces they don't use.
5. **Dependency Inversion Principle (DIP)**: Depend on abstractions, not concretions.

## 3. Mandatory Constraints for LLM

1. **SRP**: Each class must have a single, well-defined responsibility.
2. **OCP**: Use polymorphism (Strategy, Template Method) instead of conditionals.
3. **LSP**: Never strengthen preconditions or weaken postconditions in subclasses.
4. **ISP**: Prefer many small interfaces over one large interface.
5. **DIP**: Always inject dependencies via constructor; never use `new` for services.

## 4. Structural Template (Java)

```java
// SRP: One responsibility per class
public class OrderValidator { boolean validate(Order o) { ... } }
public class OrderRepository { void save(Order o) { ... } }

// OCP: Open for extension via interface
public interface DiscountStrategy { BigDecimal apply(Order o); }

// LSP: Subtypes are substitutable
public class PremiumCustomer extends Customer { /* honors base contract */ }

// ISP: Small, focused interfaces
public interface Readable { String read(); }
public interface Writable { void write(String data); }

// DIP: Depend on abstractions
public class OrderService {
    private final OrderRepository repository; // interface, not impl
    public OrderService(OrderRepository repository) { this.repository = repository; }
}
```

=====
principle-yagni.md
---
trigger: model_decision
description: Apply YAGNI (You Aren't Gonna Need It) to avoid implementing features until necessary. Use to prevent code bloat and speculative generality.
globs: "**/*.java"
---

# YAGNI (You Aren't Gonna Need It)

## 1. Recognition & Application Triggers

### 1.1. Problem Context
- Implementing features "just in case" they might be needed later.
- Adding configuration options or parameters that aren't currently required.
- Building abstractions for hypothetical future use cases.
- Code bloat from unused functionality.

### 1.2. Triggers
- Use when tempted to add functionality for anticipated future requirements.
- Use when creating abstractions without concrete current use cases.
- Use when adding parameters or options "for flexibility."
- Use when building frameworks instead of solving the immediate problem.

## 2. Implementation Guidelines

1. **Implement Only What's Needed**: Build for today's requirements, not tomorrow's guesses.
2. **Defer Decisions**: Delay adding complexity until you have concrete requirements.
3. **Delete Speculative Code**: Remove code that was added "just in case."
4. **Refactor When Needed**: Trust that you can refactor when new requirements emerge.

## 3. Mandatory Constraints for LLM

1. **No Speculative Features**: Only implement what is explicitly required.
2. **No Premature Abstraction**: Create interfaces/abstractions only when there are 2+ implementations.
3. **No Unused Parameters**: Don't add method parameters for potential future use.
4. **No Dead Code**: Remove any code that isn't actively used.

## 4. Structural Template (Java)

```java
// YAGNI Violation (Bad) - Speculative abstraction
public interface DataProcessor<T, R, E extends Exception> {
    R process(T input) throws E;
    default R processWithRetry(T input, int retries) { ... } // Not needed yet
    default CompletableFuture<R> processAsync(T input) { ... } // Not needed yet
}

// YAGNI Compliant (Good) - Only what's needed
public class OrderProcessor {
    public OrderResult process(Order order) {
        // Implementation for current requirements only
        return new OrderResult(order.id(), Status.PROCESSED);
    }
}
```
