## Design Pattern Documentation: GoF Structural: Decorator | Wrapper

### 1. Pattern Name

**Decorator**. Also known as **Wrapper**.

Decorator is a structural design pattern that allows dynamically adding new behavior to objects by placing them in special wrapper objects that contain this behavior. Using the term "Decorator" or "Wrapper" in developer communication instantly indicates a mechanism for extending functionality through **composition**, rather than static inheritance, which is critical for creating a flexible architecture.

### 2. Problem

A typical problem solved by the Decorator is the need to **dynamically extend an object's functionality at runtime** and **combine several behavior variants**.

If we use traditional **inheritance** to add new features (e.g., logging, caching, encryption), two critical problems arise:

1. **Static nature of inheritance:** An object's behavior is fixed at compile time. We cannot change it at runtime.
2. **Combinatorial subclass explosion:** If we need to support all possible combinations of features (e.g., "Logging + Encryption", "Encryption + Compression", "Compression + Logging"), we have to create a huge number of subclasses, each implementing a unique combination. This leads to code bloat and makes the system extremely difficult to maintain.

The pattern solves how to attach additional responsibilities to objects, avoiding the fragility and inefficiency caused by rigid inheritance.

### 3. Solution

The key idea of the Decorator pattern is to wrap an object (called a **Component**) in one or more wrapper objects (Decorators) that implement the same interface as the original object.

This is achieved by using **Composition/Aggregation** (Delegation/Composition) instead of inheritance. Each Decorator contains a reference to the wrapped object (which also has the type of the common interface), allowing for the creation of a **recursive composition** or "stack of wrappers".

The wrapper intercepts the call, performs its additional behavior (e.g., logging), and then **delegates** the call to the wrapped object. Thanks to the common interface, client code can work with a "pure" component as well as a wrapped one, without knowing how many decorators are applied, which ensures **OCP**.

#### 3.1. UML Class Diagram (PlantUML)

The diagram displays the main roles of the pattern: `Component` (interface), `ConcreteComponent` (base implementation), `BaseDecorator` (abstract intermediary class), and `ConcreteDecorators` (concrete wrappers).

```plantuml
@startuml
skinparam handwritten false
skinparam ClassAttributeIconSize 0

interface Component << (I,#ADD1B2) >> {
  + request(data: String): String
}

class ConcreteComponent << (C, YellowGreen) >> implements Component {
  + request(data: String): String
}

abstract class BaseDecorator << (A, RoyalBlue) >> implements Component {
  # wrappee: Component
  + BaseDecorator(wrappee: Component)
  + request(data: String): String
}

class EncryptionDecorator extends BaseDecorator {
  + request(data: String): String
}

class LoggingDecorator extends BaseDecorator {
  + request(data: String): String
}

' Relationship: BaseDecorator aggregates Component (delegation)
BaseDecorator "1" o--> "1" Component : wrappee

' Client interacts with abstraction
Client ..> Component : uses

note left of EncryptionDecorator : Adds behavior BEFORE / AFTER delegation
@enduml
```

#### 3.2. Pseudocode

Using the example of adding Encryption and Logging functionality to a base Data Processing component.

```pseudocode
// Component interface representing common functionality
interface DataProcessor is
    method process(data: String): String

// Concrete component (Base function)
class BasicProcessor implements DataProcessor is
    method process(data: String): String is
        // Performs main work (e.g., compression)
        return "Processed(" + data + ")"

// Base Decorator (Abstract wrapper for delegation)
abstract class ProcessorDecorator implements DataProcessor is
    protected field wrappee: DataProcessor

    constructor ProcessorDecorator(source: DataProcessor) is
        this.wrappee = source

    method process(data: String): String is
        // Delegation: calls the method of the wrapped object
        return wrappee.process(data)

// Concrete Decorator: Logging
class LoggingDecorator extends ProcessorDecorator is
    method process(data: String): String is
        // Logic BEFORE
        log.info("Starting processing...")
        
        // Delegation
        result = super.process(data)
        
        // Logic AFTER
        log.info("Processing finished.")
        return result

// Concrete Decorator: Encryption
class EncryptionDecorator extends ProcessorDecorator is
    method process(data: String): String is
        // Logic BEFORE: Encryption
        encryptedData = encrypt(data)
        
        // Delegation
        result = super.process(encryptedData)
        
        // Logic AFTER
        return result // Decryption might be needed here, depending on requirements

// Client code: Dynamic composition
class ClientApplication is
    method configureAndRun() is
        // 1. Base component
        var processor = new BasicProcessor()
        
        // 2. Stack creation: Wrap BasicProcessor in Logging, then in Encryption
        // (Stack: Encryption -> Logging -> BasicProcessor)
        var secureProcessor = new EncryptionDecorator(
                                new LoggingDecorator(
                                    processor
                                )
                              )
        
        secureProcessor.process("Secret message") 
        // Encryption calls Logging, which calls BasicProcessor
```

#### 3.3. Code Example (Java Implementation)

```java
import java.util.Base64;

// Domain/Abstraction Layer
// 1. Component Interface
public interface DataProcessor {
    String process(String data);
}

// Concrete Component
public class BasicDataProcessor implements DataProcessor {
    @Override
    public String process(String data) {
        System.out.println("[CORE] Processing data: " + data.substring(0, Math.min(20, data.length())) + "...");
        // Simulation of base processing
        return "PROCESSED(" + data.length() + ")";
    }
}

// Base Decorator
public abstract class ProcessorDecorator implements DataProcessor {
    // Aggregation: reference to the wrapped object
    private final DataProcessor wrappee; 

    // DIP: Constructor injection is mandatory!
    protected ProcessorDecorator(DataProcessor wrappee) {
        this.wrappee = wrappee;
    }

    @Override
    public String process(String data) {
        // Delegation of execution
        return wrappee.process(data);
    }
}

// Concrete Decorator A: Adds Logging functionality
public class LoggingDecorator extends ProcessorDecorator {
    public LoggingDecorator(DataProcessor wrappee) {
        super(wrappee);
    }

    @Override
    public String process(String data) {
        System.out.println("[LOG] Request received. Data size: " + data.length());
        
        // Delegate to the next component in the stack
        var result = super.process(data);
        
        System.out.println("[LOG] Request completed. Result: " + result);
        return result;
    }
}

// Concrete Decorator B: Adds Encryption functionality
public class EncryptionDecorator extends ProcessorDecorator {
    public EncryptionDecorator(DataProcessor wrappee) {
        super(wrappee);
    }

    @Override
    public String process(String data) {
        // Additional logic: Encryption BEFORE passing
        System.out.println("[SECURITY] Encrypting payload...");
        var encryptedData = Base64.getEncoder().encodeToString(data.getBytes());
        
        // Delegate encrypted payload
        var result = super.process(encryptedData);
        
        System.out.println("[SECURITY] Encryption layer finished.");
        return result;
    }
}

// Client Code (Configuration)
public class DecoratorClient {
    public static void main(String[] args) {
        // 1. Base component
        DataProcessor baseProcessor = new BasicDataProcessor();
        
        // 2. Stack composition (Encryption -> Logging -> BasicDataProcessor)
        // The secureProcessor object implements DataProcessor, satisfying LSP/DIP.
        DataProcessor secureProcessor = new EncryptionDecorator(
                                        new LoggingDecorator(
                                            baseProcessor
                                        ));
        
        String sensitivePayload = "Account: 12345; Value: 999.99";
        
        System.out.println("--- Starting Secure Processing Stack ---");
        secureProcessor.process(sensitivePayload);
    }
}
```

#### 3.4. Step-by-Step Instructions (How to Implement)

The Decorator pattern is implemented through Composition, which allows achieving the **Open/Closed Principle (OCP)**.

1. **Define Component Interface:** Create a common interface or abstract class that declares operations to be performed by both the base object and all decorators. This is a stable contract that should not change.
2. **Create Concrete Component:** Implement a class that contains the main, base behavior (e.g., `BasicDataProcessor`).
3. **Create Base Decorator:** Create an abstract class that:
    *   Implements the `Component` interface.
    *   Contains a protected field-reference to the wrapped object (also of type `Component`).
    *   Implement **Constructor Injection** to initialize this reference (`DIP` - Dependency Inversion Principle).
    *   Implement base methods by **delegating** calls to the wrapped object (`wrappee.process()`).
4. **Create Concrete Decorators:** Inherit them from `Base Decorator`. Each concrete decorator should override methods, adding its unique logic (e.g., logging, rights checking, caching) *before* or *after* calling the base class method (delegation).
5. **Compose Objects:** Client code creates a base object and wraps it in the required stack of decorators, passing the previous decorator to the constructor of the next, working exclusively through the `Component` interface.

### 4. Consequences

#### Pros

1. **Open/Closed Principle (OCP):** You can add new responsibilities (decorators) without modifying existing classes (components or other decorators).
2. **Dynamic Extension:** An object's behavior can be changed or combined at runtime, which is impossible to achieve with inheritance.
3. **High Cohesion and SRP:** The decorator allows extracting auxiliary logic (e.g., logging or encryption) from the main class, keeping it focused on its key business responsibility (SRP).
4. **Flexible Combination:** Ability to combine multiple functionalities by creating a "stack" of wrappers (e.g., `CompressionDecorator` over `EncryptionDecorator`), avoiding a combinatorial explosion of subclasses.

#### Cons/Trade-offs

1.  **Increased Structural Complexity:** Introducing many new classes (interface, base decorator, concrete decorators) increases the overall codebase and complicates initial understanding of the structure.
1.  **Configuration Complexity:** The code responsible for initializing and composing the decorator stack can look cumbersome and awkward.
1.  **Order Dependency:** Behavior can depend on the order in which decorators are placed in the stack (e.g., logging should be external to encryption), which complicates maintenance.
1.  **Removal Complexity:** Removing a specific wrapper from an already compiled stack can be a difficult task.

---

# LLM Agent RuleSet: Decorator (Structural Pattern)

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

### 2.1. Structural Rules
1. **Define Component Interface**: Common interface for both objects and decorators.
2. **Implement Concrete Component**: The basic object to which additional responsibilities can be added.
3. **Define Base Decorator**: Implements the Component interface and wraps a Component object.
4. **Implement Concrete Decorators**: Add specific responsibilities by overriding Component methods and calling the wrapped object.

### 2.2. Java 21 & Coding Standards
- Use `interface` for abstractions and contracts.
- Use `record` for DTOs, Value Objects, and immutable messages.
- Use `var` for local variables where readability is preserved.
- **Strictly avoid `null`**: Use `Optional<T>` or empty collections.
- Use **Constructor Injection** exclusively; field injection is forbidden.
- Use **Switch Expressions** and **Pattern Matching** where applicable.
- Use **Text Blocks** (`"""`) for multi-line strings (SQL, etc.).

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
