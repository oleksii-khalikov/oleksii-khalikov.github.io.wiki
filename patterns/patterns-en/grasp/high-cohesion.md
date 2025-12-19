## Design Pattern Documentation: GRASP: High Cohesion

### 1. Pattern Name

**High Cohesion**

High Cohesion is an evaluative GRASP pattern (General Responsibility Assignment Software Patterns/Principles). Its main purpose is to ensure that the responsibilities assigned to a particular element (class, module) are strongly related and highly focused on a specific topic.

Using the term "High Cohesion" in professional dialogue instantly indicates the need to refactor or design classes in such a way that they are manageable and understandable. This principle is necessary to support **Low Coupling**.

### 2. Problem

A typical problem that High Cohesion solves is the emergence of **Low Cohesion**. Low cohesion occurs when an element has too many unrelated responsibilities, leading to a "God Object" or "Service Bloat".

Critical consequences of low cohesion:

1. **Violation of the Single Responsibility Principle (SRP):** The class becomes overloaded with unrelated functions, making it difficult to understand and maintain.
2. **Anemic Domain Model:** Objects only store data (DTO/Entity), and all business logic is spread across external services (Service Layer). This violates the definition of an object as an entity with state and behavior.
3. **Low Reusability:** Low-cohesion classes are difficult to isolate and reuse.

### 3. Solution

The solution is to assign responsibilities in such a way as to ensure that the responsibilities within a class are **strongly related and focused** on a single topic. This principle is applied in conjunction with the **Information Expert** principle (GRASP). Logic should be placed in the class that possesses the information necessary to perform this duty.

By using the **Rich Domain Model** strategy, we ensure that a domain object encapsulates both state (data) and behavior (business rules), ensuring focus and manageability.

#### 3.1. UML Class Diagram (PlantUML)

The diagram demonstrates a highly cohesive `Order` entity (as an Expert), which encapsulates the calculation logic, delegating it to `OrderLine`. The external `OrderService` layer (Pure Fabrication/Controller) only orchestrates the process and does not contain business logic.

```plantuml
@startuml
skinparam ClassAttributeIconSize 0
skinparam defaultFontName Courier
hide circle

package Domain.Model <<Rectangle>> {
    class Order << Aggregate Root / High Cohesion >> {
        - id: UUID
        - status: OrderStatus
        - items: List<OrderLine>
        -- Business Logic --
        + calculateTotal(): BigDecimal
        + applyDiscount(percent): void
        + validateStatusTransition(newStatus): boolean
    }

    class OrderLine << Value Object / Expert >> {
        - product: Product
        - quantity: int
        -- Business Logic --
        + calculateSubtotal(): BigDecimal
    }

    record Product {
        - name: String
        - price: BigDecimal
    }
}

package Application.Service << Rectangle >> {
    class OrderService << Controller / Pure Fabrication >> {
        + orderRepository: OrderRepository
        -- Orchestration / Transaction --
        + finalizeOrder(orderId): BigDecimal
    }
}

package Infrastructure.Persistence << Rectangle >> {
    interface OrderRepository
    class JpaOrderRepository implements OrderRepository
}

' GRASP Connections
Order "1" *-- "many" OrderLine : contains
OrderLine "many" *-- "1" Product : refers to
OrderService --> OrderRepository : uses
OrderService ..> Order : manages

note bottom of Order
[[Information Expert]]
Owns the data for calculateTotal()
end note

note top of OrderService
[[Service Layer / Transaction Boundary]]
Delegates business logic to the domain
end note
@endumll
```

#### 3.2. Pseudocode

The pseudocode illustrates how `Order` (High Cohesion/Expert) performs a complex duty by delegating it to local objects.

```pseudocode
// OrderService (Controller/Pure Fabrication) - Low Cohesion
FUNCTION finalizeOrder(orderId):
    // 1. Transaction Boundary
    BEGIN TRANSACTION
    
    // 2. Orchestration
    order = OrderRepository.findById(orderId)
    
    // 3. Delegation (Core logic is inside the entity)
    total = order.calculateTotal() 
    order.changeStatus(COMPLETED)
    
    OrderRepository.save(order)
    
    COMMIT TRANSACTION
    RETURN total

// Order (Rich Entity / High Cohesion) - Expert for total
FUNCTION calculateTotal():
    total = BigDecimal.ZERO
    
    FOR EACH item IN this.items:
        // Delegation to nested Expert
        subtotal = item.calculateSubtotal() 
        total = total.add(subtotal)
    
    // Apply internal rules (e.g., global VAT, discount)
    RETURN total.applyVAT()

// OrderLine (Rich Entity / High Cohesion) - Expert for subtotal
FUNCTION calculateSubtotal():
    // Logic is focused on its own data (Product price and Quantity)
    RETURN this.product.price.multiply(this.quantity)
```

#### 3.3. Code Example (Java Implementation)

```java
package com.architect.domain.model;

import java.math.BigDecimal;
import java.util.List;
import java.util.Optional;
import java.util.UUID;

// 1. Value Object (Product)
public record Product(String name, BigDecimal price) {}

// 2. Rich Entity / Value Object (OrderLine) - High Cohesion / Expert
public record OrderLine(Product product, int quantity) {
    
    // Core logic resides where the data is (Information Expert)
    public BigDecimal calculateSubtotal() {
        if (quantity <= 0) {
            throw new IllegalArgumentException("Quantity must be positive.");
        }
        // Logic highly cohesive with its own data
        return product.price().multiply(new BigDecimal(quantity));
    }
}

// 3. Rich Entity / Aggregate Root (Order) - High Cohesion / Expert
public class Order {
    private final UUID id;
    private final List<OrderLine> items;
    private OrderStatus status;

    public Order(UUID id, List<OrderLine> items, OrderStatus status) {
        this.id = id;
        this.items = items;
        this.status = status;
        if (items.isEmpty()) {
            throw new IllegalArgumentException("Order must contain items.");
        }
    }
    
    // Core domain logic highly cohesive with Order state
    public BigDecimal calculateTotal() {
        // High Cohesion: Orchestrates the calculation using its nested experts (OrderLine)
        var total = items.stream()
            .map(OrderLine::calculateSubtotal)
            .reduce(BigDecimal.ZERO, BigDecimal::add);
        
        // Apply complex domain invariant (e.g., 5% tax)
        return total.multiply(new BigDecimal("1.05"));
    }

    public void changeStatus(OrderStatus newStatus) {
        // Example of internal validation logic (High Cohesion)
        if (this.status.equals(OrderStatus.COMPLETED) && newStatus.equals(OrderStatus.CANCELED)) {
            throw new IllegalStateException("Completed order cannot be cancelled.");
        }
        this.status = newStatus;
    }
    
    // Getters for Service Layer (for persistence/DTO mapping)
    public UUID getId() { return id; }
    public List<OrderLine> getItems() { return items; }
    public OrderStatus getStatus() { return status; }
}

// Enums and Interfaces (Simplified for demonstration)
enum OrderStatus { CREATED, COMPLETED, CANCELED }

interface OrderRepository {
    Optional<Order> findById(UUID id);
    void save(Order order);
}
```

#### 3.4. Step-by-Step Instructions (How to Implement)

Implementing High Cohesion requires an initial decomposition aimed at creating a **Rich Domain Model**.

1. **Identify the Expert:** Determine what data is necessary to perform each business duty (e.g., `calculateTotal()` requires a list of `items`). Assign the duty to the class that owns this data (Information Expert principle).
2. **Integrate Behavior:** Integrate methods that manipulate state or compute invariants (`calculateTotal()`, `changeStatus()`) directly into the domain object class (`Order`).
3. **Define Cohesion Boundaries:** For complex duties (that might violate SRP), delegate part of the work to nested objects (e.g., `Order` delegates the calculation of an individual item's cost to `OrderLine`).
4. **Create Pure Fabrications:** Extract infrastructural duties (database work, network communication) into classes that are not part of the domain (`OrderRepository`, `OrderService`) to maintain the high cohesion of domain objects.
5. **Configure the Service Layer:** Ensure that the Service Layer (`OrderService`) only performs orchestration, acting as a transactional boundary, and does not contain business logic. It should call public methods on the domain object (e.g., `order.calculateTotal()`), adhering to the **Tell, Don't Ask (TDA)** principle.

### 4. Consequences

#### Pros

1. **High Cohesion:** The logic and the data it uses are in the same class, which makes the objects focused, manageable, and understandable.
2. **Adherence to SRP:** Clear placement of logic prevents service bloat, as each class has a single, well-defined responsibility.
3. **Low Coupling:** The dependency of other classes on the internal structure of objects is reduced. External classes call only public methods, rather than "pulling" data for processing, which reduces the impact of changes.
4. **Effective Use of OOP:** The pattern supports a Rich Domain Model, allowing for the full power of OOP, including polymorphism and GoF patterns (e.g., Strategy), to be utilized.

#### Cons/Trade-offs

1. **Complexity of Integration with ORM:** If a Rich Domain Model is chosen (for High Cohesion), mapping to a relational database becomes complex. This approach **requires** the use of the **Data Mapper** pattern (ORM, e.g., Hibernate), as simpler approaches (Active Record) do not support such rich logic.
2. **Initial Design Overhead:** Requires more time and effort at the initial decomposition stage to correctly identify experts.
3. **Risk of "God Object":** If a single object accumulates too much unrelated information and duties, it can turn into a "God Object," which negates the benefits of cohesion.
4. **Serialization Complexity:** Objects with built-in business logic and dependencies are more difficult to serialize and transmit over a network than simple DTOs.

---

# LLM Agent RuleSet: High Cohesion (GRASP Pattern)

## 1. Recognition & Application Triggers

### 1.1. Problem Context
- How to keep objects focused, understandable, and manageable?
- Classes with too many unrelated responsibilities (God Objects) are hard to maintain and reuse.

### 1.2. Triggers
- Use when a class is doing too many different things.
- Use when a class is too large and difficult to understand.
- Use when changes to one part of a class frequently affect unrelated parts.

## 2. Implementation Guidelines

### 2.1. Structural Rules
1. **Group Related Responsibilities**: Ensure that all methods and data in a class are closely related to its primary purpose.
2. **Extract Unrelated Logic**: Move responsibilities that don't fit into new or existing classes.
3. **Minimize Dependencies**: A highly cohesive class should depend on fewer other classes.

### 2.2. Java 21 & Coding Standards
- Use `interface` for abstractions and contracts.
- Use `record` for DTOs, Value Objects, and immutable messages.
- Use `var` for local variables where readability is preserved.
- **Strictly avoid `null`**: Use `Optional<T>` or empty collections.
- Use **Constructor Injection** exclusively; field injection is forbidden.
- Use **Switch Expressions** and **Pattern Matching** where applicable.
- Use **Text Blocks** (`"""`) for multi-line strings (SQL, etc.).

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
