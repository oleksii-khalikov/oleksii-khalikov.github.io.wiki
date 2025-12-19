## Design Pattern Documentation: GRASP: Information Expert

### 1. Pattern Name

**Information Expert**.

This pattern is one of the nine fundamental principles of **GRASP (General Responsibility Assignment Software Patterns)**, designed to guide the assignment of responsibilities to objects. It plays a critical role in professional communication, allowing architects and developers to refer to a clearly defined standard that ensures consistency in system decomposition. Using patterns as common terms significantly facilitates reading and understanding the architecture of a codebase, reducing the need for detailed descriptions of the author's intent.

### 2. Problem

A typical, recurring problem that this pattern solves is: **How to determine the basic principle for assigning responsibilities (logic, calculations, validation rules) to objects in a system?**.

If the logic that operates on data is placed in an external class (e.g., in a Service Layer), rather than in the object that contains this data, the following critical architectural defects arise:

1. **Anemic Domain Model:** Entities become simple data structures (DTO/Entity) without behavior, and all business logic is concentrated in the Service Layer. This violates the definition of an object as an entity with state and behavior.
2. **High Coupling and Low Cohesion:** An external class is forced to access the internal state of objects (often through public getters) to process data, violating encapsulation. This leads to classes having unrelated responsibilities.
3. **Violation of the Single Responsibility Principle (SRP):** Services become bloated and take on responsibilities that should be performed by the domain objects themselves.

To maintain the health of an Enterprise system, it is critically important that logic is processed where the data it uses is located.

### 3. Solution

**Key Idea:** Assign responsibility to the class that has the necessary information to perform it.

This means that **business logic** (e.g., calculating the total cost, changing status, applying a discount, validation) should be encapsulated in the object that stores the data required for this operation.

Thus, the Information Expert pattern promotes the creation of a **Rich Domain Model** and ensures adherence to the **Tell, Don't Ask (TDA)** principle. Instead of an external controller "asking" for data to process, it "tells" the Expert object to perform an action.

For example, if we need to calculate the total amount of an order, the `Order` object (which contains a list of `LineItem`s and knows the aggregation rules) is the Expert for this responsibility. In turn, `LineItem` is the Expert for calculating its own subtotal (price × quantity), as it possesses this information.

#### 3.1. UML Class Diagram (PlantUML)

The diagram demonstrates how the responsibility for calculating the total amount is delegated from the `Order` aggregate (the Expert) to its constituent parts, `LineItem` (sub-Experts), which is the basis of a Rich Domain Model.

```puml
@startuml
skinparam ClassAttributeIconSize 0

package "ua.architect.domain" {

    abstract class ValueObject <<(V, #00FF00) Value Object>>

    record Money extends ValueObject {
        - amount: BigDecimal
    }

    class Product <<Entity>> {
        - name: String
        - price: Money
    }

    class LineItem <<Entity>> {
        - product: Product
        - quantity: int
        -- Methods --
        + getSubtotal(): Money <<Information Expert>>
    }

    class Order <<Aggregate Root>> {
        - items: List<LineItem>
        - status: OrderStatus
        -- Methods --
        + calculateTotal(): Money <<Information Expert>>
        + markAsPaid(): void
    }
}

package "ua.architect.application" {
    class OrderService <<(S, #CCCCFF) Service Layer>> {
        + finalizeOrderTotal(orderId: String): Money
    }
}

package "ua.architect.infrastructure" {
    interface OrderRepository <<(R, #FFCC99) Repository>>
}

OrderService --> Order : delegates business flow
OrderService ..> OrderRepository : uses persistence

Order "1" *-- "many" LineItem : composition
LineItem --> Product : association

Order -> LineItem : calls getSubtotal()

note top of Order::calculateTotal
  Order is the primary Expert for the total sum
  (Aggregates all LineItem data).
end note

note right of LineItem::getSubtotal
  LineItem is the Expert for its subtotal
  (holds Price and Quantity).
end note
@enduml
```

#### 3.2. Pseudocode

The pseudocode illustrates the delegation of responsibility, where the calculation logic is located directly in the objects that own the data (`items`, `quantity`, `price`).

```pseudocode
// LineItem (sub-Expert) knows how to calculate its subtotal.
CLASS LineItem:
    FIELD product: Product
    FIELD quantity: Integer

    METHOD getSubtotal(): Money
        // Uses local data (product.price and quantity)
        RETURN product.price * self.quantity 

// Order (main Expert) aggregates the results.
CLASS Order:
    FIELD items: List<LineItem>
    
    METHOD calculateTotal(): Money
        VAR total = new Money(0)
        FOR item IN self.items:
            total = total + item.getSubtotal() // Delegation (Tell, Don't Ask)
        RETURN total

// Service Layer (Controller) only orchestrates the process but does not perform the calculation.
CLASS OrderService:
    METHOD finalizeOrder(orderId): Money
        VAR order = repository.findById(orderId)
        order.markAsProcessing()
        VAR total = order.calculateTotal() // Calling the Expert
        RETURN total
```

#### 3.3. Code Example (Java Implementation)

```java
package ua.architect.domain;

import java.math.BigDecimal;
import java.util.Collections;
import java.util.List;
import java.util.Optional;

// Value Object: Monetary amount (immutable)
record Money(BigDecimal amount) {
    public Money {
        // Invariant validation
        if (amount == null || amount.compareTo(BigDecimal.ZERO) < 0) {
            throw new IllegalArgumentException("Money amount cannot be null or negative.");
        }
    }

    public Money add(Money other) {
        return new Money(this.amount.add(other.amount()));
    }

    // Logic required for calculation
    public Money multiply(int factor) {
        return new Money(this.amount.multiply(BigDecimal.valueOf(factor)));
    }
}

// Domain Entity / Value Object: Product
record Product(String name, Money price) {}

/**
 * LineItem: Information Expert for calculating its own line item total.
 * Business logic (calculation and quantity validation) is located here.
 */
class LineItem {
    private final Product product;
    private final int quantity;

    public LineItem(Product product, int quantity) {
        // Quantity validation - an expert's invariant
        if (quantity <= 0) {
            throw new IllegalArgumentException("Quantity must be positive.");
        }
        this.product = product;
        this.quantity = quantity;
    }

    // Information Expert: Logic uses local data (product price and quantity)
    public Money getSubtotal() {
        return product.price().multiply(this.quantity);
    }
    
    // ... getters ...
}

/**
 * Order: Aggregate Root and Information Expert for the total order calculation.
 */
class Order {
    private final List<LineItem> items;
    private OrderStatus status;

    public Order(List<LineItem> items) {
        if (items == null || items.isEmpty()) {
            throw new IllegalArgumentException("Order must contain items.");
        }
        this.items = Collections.unmodifiableList(items);
        this.status = OrderStatus.NEW;
    }

    // Information Expert: Calls sub-Experts to aggregate results.
    public Money calculateTotal() {
        var total = new Money(BigDecimal.ZERO);
        for (var item : items) {
            // Tell, Don't Ask: Delegate the calculation to LineItem
            total = total.add(item.getSubtotal()); 
        }
        return total;
    }

    // Business Logic Method: State transition logic (Expert)
    public void markAsPaid() {
        if (this.status != OrderStatus.NEW) {
            throw new IllegalStateException("Cannot mark a non-NEW order as paid.");
        }
        this.status = OrderStatus.PAID;
    }
    
    // ... getters ...
}

// --- Application Layer (Pure Fabrication / Controller) ---

// Minimal repository interface for DIP
interface OrderRepository {
    Optional<Order> findById(String id);
    void save(Order order);
}

// Service Layer: Coordinator, transactional boundary. 
class OrderService {
    // DIP: Dependency injection via constructor (Low Coupling)
    private final OrderRepository repository;

    public OrderService(OrderRepository repository) { // Constructor Injection
        this.repository = repository;
    }

    public Money finalizeOrderTotal(String orderId) {
        // 1. Orchestration: Obtaining the Expert (Order)
        var order = repository.findById(orderId).orElseThrow(
            () -> new RuntimeException("Order not found: " + orderId)
        );

        // 2. Delegation: We call business rules on the Expert
        var total = order.calculateTotal(); 
        order.markAsPaid();
        
        // 3. Saving state via Pure Fabrication (Repository)
        repository.save(order);

        return total;
    }
}
```

#### 3.4. Step-by-Step Instructions (How to Implement)

1. **Define the Responsibility and Data:** Identify the specific responsibility (e.g., calculating a total, changing status, validation) and the data (fields) required to fulfill it.
2. **Choose the Expert Class:** Assign the responsibility to the class that contains the most of this data (Information Expert). For example, logic operating on the `quantity` field should be in the class that contains `quantity` (`LineItem` or `Order`).
3. **Encapsulate Business Logic:** Move all core business logic, validation, and invariants directly into the Expert class. Ensure that the object encapsulates both state and behavior (Rich Domain Model).
4. **Decomposition and Delegation:** If the main Expert (`Order`) requires information or calculations from its aggregated or associated objects (`LineItem`), it should delegate the execution of their local responsibilities to them (call `item.getSubtotal()`), rather than extracting data to process it itself.
5. **Ensure TDA:** For interaction between external layers (Service Layer) and the domain, use the **Tell, Don't Ask** principle. The external layer should invoke a verb (`order.markAsPaid()`) on the Expert, rather than querying data for further processing (`order.getStatus()`, `if/else`, `order.setStatus()`).
6. **Isolate Infrastructure:** Responsibilities that are not directly related to the domain (e.g., DB operations, logging, auditing) should be moved to **Pure Fabrication** classes, such as Repositories or Services, to maintain the high cohesion of the Expert.

### 4. Consequences

#### Pros

1. **High Cohesion:** Logic and data are located in the same class, which makes the objects focused and easier to understand.
2. **Low Coupling:** The dependency of other classes (e.g., Service Layer) on the internal structure of domain objects is reduced, as they only call public methods.
3. **Adherence to SRP/TDA:** The domain object is responsible for logic related only to its data, preventing "Service Bloat."
4. **Effective Use of OOP:** Supports a Rich Domain Model, allowing the use of inheritance, polymorphism, and GoF patterns to extend the system.

#### Cons/Trade-offs

1. **Risk of "God Object":** If a developer applies delegation incorrectly, a single object can become an Expert for too many unrelated responsibilities, violating SRP.
2. **Initial Design Complexity:** Requires more time and effort at the initial stage for proper decomposition and definition of invariants, compared to a simple Transaction Script.
3. **ORM Integration Difficulties:** Historically, ORM frameworks (Data Mapper) often provide better native support for Anemic Domain Models, which may require additional mappers or configuration to work with a Rich Domain Model.
4. **Serialization Complexity:** Objects with built-in behavior are more difficult to serialize if they need to be transmitted over a network (e.g., REST DTO), which may require an additional conversion layer (Entity -> DTO).

---

# LLM Agent RuleSet: Information Expert (GRASP Pattern)

## 1. Recognition & Application Triggers

### 1.1. Problem Context
- What is the most basic principle by which responsibilities are assigned to objects?
- Anemic domain models where logic is separated from data.
- Violation of encapsulation (TDA).

### 1.2. Triggers
- Assign a responsibility to the information expert — the class that has the information necessary to fulfill the responsibility.

## 2. Implementation Guidelines

### 2.1. Structural Rules
1. **Identify Data Owners**: Find which class has the fields needed for a particular calculation or action.
2. **Place Logic in Data Owner**: Implement the behavior directly in that class.
3. **Tell, Don't Ask**: Instead of asking for data, tell the expert to perform the task.

### 2.2. Java 21 & Coding Standards
- Use `interface` for abstractions and contracts.
- Use `record` for DTOs, Value Objects, and immutable messages.
- Use `var` for local variables where readability is preserved.
- **Strictly avoid `null`**: Use `Optional<T>` or empty collections.
- Use **Constructor Injection** exclusively; field injection is forbidden.
- Use **Switch Expressions** and **Pattern Matching** where applicable.
- Use **Text Blocks** (`"""`) for multi-line strings (SQL, etc.).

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
