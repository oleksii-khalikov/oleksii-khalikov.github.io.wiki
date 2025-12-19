## Design Pattern Documentation: GRASP: Low Coupling

### 1. Pattern Name

**Low Coupling**

Low Coupling is an **evaluative pattern** from the GRASP (General Responsibility Assignment Software Patterns/Principles) set, used to assess the quality of responsibility assignment.

As a common term, "Low Coupling" or "Loose Coupling" immediately indicates to an architect or developer that an element (class, module, subsystem) should have minimal dependency on other elements, their internal structure, or specific implementations. This is key to implementing the **DIP (Dependency Inversion Principle)** and **OCP (Open/Closed Principle)**.

### 2. Problem

The problem that the Low Coupling pattern solves is **High Coupling**. High coupling occurs when one element has excessive knowledge of or reliance on the details of another element.

The consequences of high coupling are critical, especially in large-scale enterprise applications:

1. **Cascade of Changes (Shotgun Surgery):** Changes in one class (e.g., changing a method signature or adding a new field) trigger a chain reaction, requiring modifications in all dependent classes. This makes the system fragile and difficult to maintain. If an element depends on another, changes in the depended-on element also affect the dependent one.
2. **Low Flexibility and Reusability:** A class tightly bound to specific implementations cannot be easily extracted and reused in another context or module, as it brings along its entire existing dependency hierarchy.
3. **Violation of OCP and DIP:** Direct dependency on concrete classes instead of abstractions (interfaces) makes it impossible to extend the system without modification, which directly contradicts SOLID principles.

### 3. Solution

The solution is to **assign responsibilities in such a way that the coupling of elements remains low**.

Low Coupling is achieved through the tactical use of OOP and GRASP principles:

1. **Dependency on Abstractions:** Use **interfaces** or abstract classes instead of concrete implementations. This allows for easy replacement of components, satisfying the **Dependency Inversion Principle (DIP)**.
2. **Indirection:** Introducing an intermediate object (e.g., a **Controller/Service**, which is often a **Pure Fabrication**) to mediate between two other objects, so they are not directly linked.
3. **High Cohesion:** Classes with high cohesion, which are focused on a single topic, naturally have fewer external dependencies.

The implementation of patterns such as **Strategy**, **Adapter**, **Factory Method**, or **Proxy** is a typical way to achieve Low Coupling, as they require working with interfaces.

#### 3.1. UML Class Diagram (PlantUML)

The diagram demonstrates how `OrderService` (the Client) achieves Low Coupling by depending only on the `TaxStrategy` abstraction (the Strategy), rather than on concrete implementations (e.g., `VATTaxStrategy`).

```plantuml
@startuml
!pragma packageStyle rectangle

package Domain.Model {
    class Order {
        - id: OrderId
        - subtotal: Money
        + calculateFinalPrice(strategy: TaxStrategy): Money
    }
    
    interface TaxStrategy {
        + calculateTax(amount: Money): TaxResult
    }
    
    Order "1" *-- "1" TaxStrategy : uses >
}

package Application.Service <<Service Layer>> {
    class OrderService {
        - taxStrategy: TaxStrategy
        + OrderService(taxStrategy: TaxStrategy)
        + processOrder(request: OrderRequest): Order
    }
    
    OrderService "1" *-- "1" TaxStrategy : injects/uses >
}

package Infrastructure.Taxation {
    class VATTaxStrategy {
        + calculateTax(amount: Money): TaxResult
    }
    
    class NoTaxStrategy {
        + calculateTax(amount: Money): TaxResult
    }
    
    VATTaxStrategy .up.|> TaxStrategy
    NoTaxStrategy .up.|> TaxStrategy
}

OrderService ..> Order : uses (Information Expert)
OrderService ..> TaxStrategy : depends on (DIP/Low Coupling)

@enduml
```

#### 3.2. Pseudocode

The pseudocode illustrates how `OrderService` uses an injected strategy without knowing its concrete type, which ensures Low Coupling.

```pseudocode
// Application Layer (Controller/Service)

class OrderService {
    // Dependency Inversion: dependency on an abstraction
    private final TaxStrategy taxStrategy;

    constructor OrderService(TaxStrategy taxStrategy) {
        this.taxStrategy = taxStrategy;
    }

    method processOrder(OrderRequest request) {
        // 1. Create or load the Domain object
        var order = new Order(request.items, request.currency);

        // 2. Delegation: Tax calculation logic is delegated to the Strategy (Low Coupling)
        var taxResult = this.taxStrategy.calculateTax(order.getSubtotal());

        // 3. Business logic: Final calculation is delegated to the Order (Information Expert)
        var finalOrder = order.calculateFinalPrice(taxResult.amount);

        // 4. Delegation: Saving via Pure Fabrication (Repository)
        repository.save(finalOrder);
        
        return finalOrder;
    }
}
```

#### 3.3. Code Example (Java Implementation)

```java
// --- 1. Domain Layer (Abstractions and Rich Model) ---

package com.example.domain;

import java.math.BigDecimal;
import java.util.Optional;

// Value Object for financial calculations (Immutability is mandatory)
public record Money(BigDecimal amount, String currency) {
    public Money {
        if (amount.compareTo(BigDecimal.ZERO) < 0) {
            throw new IllegalArgumentException("Amount cannot be negative.");
        }
    }
    
    public Money add(Money other) {
        if (!this.currency.equals(other.currency())) {
            throw new IllegalArgumentException("Currency mismatch.");
        }
        return new Money(this.amount.add(other.amount()), this.currency);
    }
}

// Abstraction (Stable Interface) - DIP/Protected Variations
public interface TaxStrategy {
    TaxResult calculateTax(Money amount);
}

public record TaxResult(Money taxAmount, String name) {}

// Entity (Information Expert)
public class Order {
    private final String id;
    private Money subtotal;
    private Money finalPrice;

    // Rich Domain Model: business logic resides here
    public Order(String id, Money subtotal) {
        this.id = id;
        this.subtotal = subtotal;
        this.finalPrice = subtotal; // Initial value
    }

    // Logic is encapsulated (Information Expert)
    public Money applyTax(TaxResult tax) {
        // Validation logic here...
        this.finalPrice = subtotal.add(tax.taxAmount());
        return this.finalPrice;
    }
    
    public Money getSubtotal() {
        return subtotal;
    }
    // ... other business methods (e.g., changeStatus())
}

// --- 2. Infrastructure Layer (Concrete Implementations) ---

package com.example.infrastructure;

import com.example.domain.Money;
import com.example.domain.TaxResult;
import com.example.domain.TaxStrategy;
import java.math.BigDecimal;

// Concrete Strategy (High Cohesion, implements the variation point)
public class VATTaxStrategy implements TaxStrategy {
    private static final BigDecimal VAT_RATE = new BigDecimal("0.20");

    @Override
    public TaxResult calculateTax(Money amount) {
        var taxAmount = amount.amount().multiply(VAT_RATE);
        return new TaxResult(new Money(taxAmount, amount.currency()), "VAT_20%");
    }
}

public class NoTaxStrategy implements TaxStrategy {
    @Override
    public TaxResult calculateTax(Money amount) {
        return new TaxResult(new Money(BigDecimal.ZERO, amount.currency()), "NO_TAX");
    }
}

// --- 3. Application Layer (Service/Controller) ---

package com.example.application;

import com.example.domain.*;
import com.example.infrastructure.VATTaxStrategy;

// Controller/Service (Pure Fabrication/Transaction Boundary)
public class OrderService {
    // DIP: Dependency on abstraction (TaxStrategy), NOT VATTaxStrategy
    private final TaxStrategy taxStrategy;
    
    // FORBIDDEN: Field Injection. Mandatory: Constructor Injection (DIP compliance)
    public OrderService(TaxStrategy taxStrategy) {
        this.taxStrategy = taxStrategy;
    }

    // This method is Low Coupled because it only works with the TaxStrategy interface.
    public Order createOrder(String orderId, Money basePrice) {
        // 1. Orchestration
        var order = new Order(orderId, basePrice);
        
        // 2. Delegation to the injected, abstract strategy
        var taxResult = taxStrategy.calculateTax(order.getSubtotal());
        
        // 3. Delegation to the Information Expert (Order entity)
        order.applyTax(taxResult); 
        
        System.out.println("Order " + orderId + " created with tax: " + taxResult.name());

        // 4. Save to Repository (omitted for brevity, typically another dependency)
        return order;
    }
}

// Example usage
class Client {
    public static void main(String[] args) {
        // Client/Composition Root selects the concrete strategy
        TaxStrategy vatStrategy = new VATTaxStrategy(); 
        
        // OrderService is unaware if it is using VAT or NoTax strategy (Low Coupling)
        var service = new OrderService(vatStrategy); 
        
        var basePrice = new Money(new BigDecimal("100.00"), "USD");
        service.createOrder("ORD-001", basePrice);
    }
}
```

#### 3.4. Step-by-Step Instructions (How to Implement)

The Low Coupling pattern is a guiding principle that should be implemented through tactical patterns, such as Strategy or Indirection.

1. **Identify the Variable Part:** Identify the element or logic that is most unstable or prone to change (e.g., tax calculation algorithms, external APIs).
2. **Create an Abstraction (Interface):** Declare a stable interface (e.g., `TaxStrategy`) that will represent the contract for the variable behavior. This interface should be placed in the Domain Layer so that high-level code (Service) can rely on it (DIP).
3. **Create Concrete Implementations:** Implement the necessary variations (e.g., `VATTaxStrategy`, `NoTaxStrategy`) in the Infrastructure Layer. These classes should depend on the abstraction, not the other way around.
4. **Identify the Client:** Identify the class (e.g., `OrderService` or an `Order` Entity) that needs to use this variable functionality. The client becomes the high-level module.
5. **Implement Indirection (DIP):** Ensure that the Client (e.g., `OrderService`) receives the dependency (the concrete Strategy) **exclusively through the interface** (`TaxStrategy`), using **Constructor Injection**. Direct use of the `new` operator for concrete strategies in the service is **forbidden**.
6. **Delegate the Work:** In the high-level module (`OrderService`), replace all conditional constructs (`if`/`switch`) that previously controlled the logic with a polymorphic call to the injected interface (`taxStrategy.calculateTax(...)`).

### 4. Consequences

#### Pros

1. **High Flexibility:** Elements become independent, allowing for easy replacement of dependent components (e.g., switching to a new database or changing an algorithm).
2. **Isolation of Changes (OCP):** Changing the internal logic of a concrete implementation (e.g., `VATTaxStrategy`) does not affect the client code (`OrderService`), as it works with an abstraction. The code is open for extension but closed for modification.
3. **Reusability:** A class with low coupling is easier to extract and reuse in another context or module.
4. **Simplified Testing:** Components that depend on abstractions can be easily tested by injecting mocks or stubs for these abstractions.
5. **High Cohesion:** High cohesion is maintained because the class does not take on unrelated responsibilities that belong to its dependencies.

#### Cons/Trade-offs

1. **Increased Structural Complexity:** The introduction of an abstraction (interface) and an intermediate object (Controller/Service) increases the total number of classes, which complicates the initial configuration.
2. **Additional Level of Indirection:** An excessive number of abstraction levels used to achieve Low Coupling can make it difficult to trace the code's execution flow.
3. **Risk of Over-engineering:** For extremely simple tasks where the logic is guaranteed not to change, the excessive use of abstractions can be an unnecessary complication.

---

# LLM Agent RuleSet: Low Coupling (GRASP Pattern)

## 1. Recognition & Application Triggers

### 1.1. Problem Context
- How to reduce the impact of changes?
- How to increase reusability?
- High dependency between classes makes the system fragile and hard to test.

### 1.2. Triggers
- Use to reduce dependencies between components.
- Use when you want to make components more independent and reusable.

## 2. Implementation Guidelines

### 2.1. Structural Rules
1. **Prefer Interfaces**: Depend on abstractions rather than concrete classes.
2. **Use Dependency Injection**: Don't create dependencies inside a class; pass them in.
3. **Limit Visibility**: Keep as many classes and methods as possible private or package-private.
4. **Law of Demeter**: An object should only talk to its immediate neighbors.

### 2.2. Java 21 & Coding Standards
- Use `interface` for abstractions and contracts.
- Use `record` for DTOs, Value Objects, and immutable messages.
- Use `var` for local variables where readability is preserved.
- **Strictly avoid `null`**: Use `Optional<T>` or empty collections.
- Use **Constructor Injection** exclusively; field injection is forbidden.
- Use **Switch Expressions** and **Pattern Matching** where applicable.
- Use **Text Blocks** (`"""`) for multi-line strings (SQL, etc.).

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
