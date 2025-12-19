## Design Pattern Documentation: GoF Structural: Proxy

### 1. Pattern Name

**Proxy**

**Essence:** The **Proxy** pattern provides a substitute or placeholder object for another object. The proxy controls access to the original object, allowing additional actions to be performed (e.g., lazy initialization, caching, or rights checking) before or after the actual call.

In professional dialogue, using the term "Proxy" instantly communicates the architectural intent: there is an auxiliary layer that intercepts calls to the main (often heavy or remote) object to add functionality or optimize resource usage.

### 2. Problem

The problem arises when it's necessary to manage access to an object that is:

1.  **Excessively resource-intensive (Heavyweight):** The object consumes significant resources (RAM, initialization time, network connections) and is needed only occasionally. Its constant presence in memory leads to wasted resources, but direct implementation of **Lazy Initialization** in client code leads to logic duplication.
2.  **Remote:** The object is located on another server. A mechanism is needed to manage network details (Remote Proxy), while client code should call it as a local object.
3.  **Vulnerable or requires control (Protection/Access Control):** It's necessary to check client access rights before performing an operation, or to ensure auditing/logging of calls. If this logic is built directly into the main object, it violates its **Single Responsibility Principle (SRP)**.
4.  **Needs optimization via caching:** For frequently repeated requests that yield the same result, it's necessary to cache the response (Caching Proxy) to avoid re-executing an expensive operation (e.g., a database query).

Without the Proxy pattern, client code becomes tightly coupled with infrastructure details (initialization, network, security), which complicates maintenance and contradicts OCP.

### 3. Solution

The key idea is to create a **Proxy** class that implements the same **Service Interface** as the real object (`Service`). This allows the Proxy to act as its full-fledged substitute for client code.

The Proxy contains a reference to the real object (or the logic to create it). When receiving a request from a client, the Proxy performs auxiliary logic (e.g., checks rights or initializes the real object if it doesn't exist yet) and only then **delegates** the call.

This solution ensures **OCP**, as new functionality (caching, security) can be added by creating new proxy classes without changing the existing `Service` or `Client`.

#### 3.1. UML Class Diagram (PlantUML)

The diagram shows the structure of a **Virtual Proxy**, which provides lazy initialization of a resource-intensive `RealService`.

```plantuml
@startuml
skinparam ClassAttributeIconSize 0
skinparam InterfaceBackgroundColor #LightYellow
skinparam ClassBackgroundColor White
skinparam class {
    ArrowColor #2A5D84
    BorderColor #2A5D84
}

interface HeavyweightService << Component >> {
    + executeExpensiveOperation(): String
}

class HeavyweightServiceImpl implements HeavyweightService {
    - initialized: boolean
    + HeavyweightServiceImpl()
    + executeExpensiveOperation(): String
}

class VirtualProxy implements HeavyweightService {
    - realService: HeavyweightService
    - needsInitialization: boolean
    
    + VirtualProxy(realService: HeavyweightService)
    + executeExpensiveOperation(): String
    - lazyInit(): void
}

Client ..> HeavyweightService : calls (DIP) 

HeavyweightServiceImpl .up.|> HeavyweightService
VirtualProxy .up.|> HeavyweightService

VirtualProxy *-down-> "1" HeavyweightService : delegates/controls_access
@enduml
```

#### 3.2. Pseudocode

The pseudocode illustrates the mechanism of a Virtual Proxy, which controls whether a resource-intensive `RealService` needs to be created (lazy initialization).

```pseudocode
// Common component interface
interface HeavyweightService {
    method executeExpensiveOperation(): string
}

// Concrete object that consumes a lot of resources
class HeavyweightServiceImpl implements HeavyweightService {
    constructor() {
        // Simulation of resource-intensive initialization
        print("INFO: Creating Heavyweight Service...")
    }

    method executeExpensiveOperation(): string {
        return "Result from Real Service"
    }
}

// Virtual Proxy
class VirtualProxy implements HeavyweightService {
    // Field for storing the real object (initially null)
    private HeavyweightService realService

    method executeExpensiveOperation(): string {
        // 1. Access control: Lazy initialization
        if (this.realService == null) {
            this.realService = new HeavyweightServiceImpl()
        }

        // 2. Delegation of execution
        return this.realService.executeExpensiveOperation()
    }
}
```

#### 3.3. Code Example (Java Implementation)

```java
import java.util.Optional;

// --- 1. Domain/Service Layer Abstraction (Component Interface) ---

/**
 * Service Interface: Defines a common contract for the real service and its Proxy.
 */
public interface HeavyweightService {
    String executeExpensiveOperation();
}

// --- 2. Infrastructure Layer (Real Subject) ---

/**
 * RealSubject: The real resource-intensive service.
 * Simulates long initialization that should only be performed when needed.
 */
class HeavyweightServiceImpl implements HeavyweightService {

    public HeavyweightServiceImpl() {
        // In real life: connect to a database, load large configs, etc.
        try {
            System.out.println("LOG: HeavyweightServiceImpl is being initialized. This takes time...");
            Thread.sleep(2000); 
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
    }

    @Override
    public String executeExpensiveOperation() {
        return "Data processed by the Real Heavyweight Service.";
    }
}

// --- 3. Application/Infrastructure Layer (Proxy) ---

/**
 * VirtualProxy: A proxy that controls access to HeavyweightServiceImpl.
 * Uses Command/Strategy pattern to encapsulate auxiliary logic (Lazy Initialization).
 */
class VirtualProxy implements HeavyweightService {

    private Optional<HeavyweightService> realService = Optional.empty();

    // Architect's Note: Constructor injection of RealService is not used here
    // to adhere to the Virtual Proxy principle, where the Proxy itself controls object creation.
    // If it were a Protection Proxy (Control Access), we would inject it.
    
    // For code clarity, creation of the real object is moved to a private method.
    private HeavyweightService getRealService() {
        if (realService.isEmpty()) {
            System.out.println("LOG: Proxy triggers lazy initialization...");
            realService = Optional.of(new HeavyweightServiceImpl());
        }
        return realService.get();
    }

    @Override
    public String executeExpensiveOperation() {
        var service = getRealService(); // Lazy init happens here
        System.out.println("LOG: Proxy delegates request.");
        return service.executeExpensiveOperation();
    }
}

// --- 4. Client Code ---

public class ProxyClient {
    public static void main(String[] args) {
        // Client uses the Proxy via the common interface
        HeavyweightService proxy = new VirtualProxy();
        
        System.out.println("--- 1. App started. No service initialized yet. ---");
        
        // First call: initialization occurs (2 second delay)
        System.out.println("Client calling service for the first time...");
        var result1 = proxy.executeExpensiveOperation();
        System.out.println("Result 1: " + result1);
        
        System.out.println("\n--- 2. Second call. Initialization skipped (caching behavior). ---");
        
        // Second call: initialization is skipped, the existing object is used
        System.out.println("Client calling service again...");
        var result2 = proxy.executeExpensiveOperation();
        System.out.println("Result 2: " + result2);
    }
}
```

#### 3.4. Step-by-Step Instructions (How to Implement)

Following these steps is necessary to create an architecturally sound Proxy:

1.  **Create Component Interface (`Service Interface`):** Declare a common interface that defines the contract for the main functionality to be performed. This interface ensures DIP, allowing clients to work with an abstraction.
2.  **Implement Real Object (`RealService`):** Create a class that contains the main, resource-intensive, or complex business logic and implements the `Service Interface`.
3.  **Create Proxy Class:** Create a class that also implements the `Service Interface`.
4.  **Create Private Reference:** Embed a private field-reference to an object of type `Service Interface` (or `RealService`) in the `Proxy` class. In the case of a Virtual Proxy, this field is initialized as `null` or `Optional.empty()`.
5.  **Control and Delegate:** In the `Proxy`'s methods that correspond to the contract, add control logic:
    *   **For a Virtual/Lazy Proxy:** Check if `RealService` is initialized. If not, create it.
    *   **For a Protection Proxy:** Perform access rights checks or logging.
    *   **For a Caching Proxy:** Check if the result is in the cache.
    *   After executing the control logic, delegate the main call to the real `RealService` object's method.
6.  **Configure Client:** Ensure that client code works with the `Proxy` object through the common `Service Interface`. This allows replacing the `Proxy` with `RealService` and vice versa without changing the client code, which complies with OCP.

### 4. Consequences

Applying the Proxy pattern is always a conscious trade-off between flexibility and initial complexity.

#### Pros

1.  **Access and Lifecycle Control:** Allows controlling access to the service (Protection Proxy) and managing its lifecycle (Virtual Proxy), deferring initialization of resource-intensive objects until the first access.
2.  **Open/Closed Principle (OCP):** You can add new functionality (logging, caching, monitoring) by creating a new `Proxy` without changing the existing `RealService` or `Client`.
3.  **Separation of Concerns (SRP):** The main service remains clean (focused only on business logic), while auxiliary technical responsibilities (network communication, security, caching) are moved to the proxy class.
4.  **Working with Remote Objects (Remote Proxy):** Hides the complexity of network interaction from the client, making a remote method call (`RMI`, `RPC`) look like a local one.

#### Cons/Trade-offs

1.  **Increased Structural Complexity:** Introducing an additional layer (interface + proxy class) increases the number of artifacts, which can be excessive for simple classes.
2.  **Additional Latency:** Every call now goes through the `Proxy`, which performs additional checks (albeit useful ones), which can create a small delay.
3.  **Interface Limitation:** The proxy must have the same interface as the real object. This limits the ability to add completely new methods not provided for in the initial contract.
4.  **"God Object" Risk:** If the `Proxy` starts to collect too many unrelated responsibilities (caching, security, and logging), it can turn into a "God Object". To avoid this, it's worth using a **Decorator** (for combining functionality) or creating highly specialized `Proxy`s.

---

# LLM Agent RuleSet: Proxy (Structural Pattern)

## 1. Recognition & Application Triggers

### 1.1. Problem Context
- Need to control access to an object (lazy init, security, logging, caching).
- The real object is heavyweight or remote.
- Violation of SRP if access control is built into the main object.

### 1.2. Triggers
- Use whenever there is a need for a more versatile or sophisticated reference to an object than a simple pointer.
- Use for Virtual Proxy (lazy init), Remote Proxy, Protection Proxy, or Caching Proxy.

## 2. Implementation Guidelines

### 2.1. Structural Rules
1. **Define Service Interface**: Common interface for both the real object and the proxy.
2. **Implement Real Service**: The actual object that performs the work.
3. **Implement Proxy**: Implements the same interface, maintains a reference to the real service, and controls access to it.

### 2.2. Java 21 & Coding Standards
- Use `interface` for abstractions and contracts.
- Use `record` for DTOs, Value Objects, and immutable messages.
- Use `var` for local variables where readability is preserved.
- **Strictly avoid `null`**: Use `Optional<T>` or empty collections.
- Use **Constructor Injection** exclusively; field injection is forbidden.
- Use **Switch Expressions** and **Pattern Matching** where applicable.
- Use **Text Blocks** (`"""`) for multi-line strings (SQL, etc.).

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
