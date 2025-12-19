## Design Pattern Documentation: GRASP: Pure Fabrication

### 1. Pattern Name

**Pure Fabrication**

The "Pure Fabrication" pattern is one of the nine fundamental principles of GRASP (General Responsibility Assignment Software Patterns/Principles). Its name serves as a common term in professional dialogue, allowing architects to quickly identify classes that have been **artificially created** to perform a specific set of duties not directly related to the objects of the problem domain.

Using the term "Pure Fabrication" (e.g., for Repositories or Service Layers) immediately communicates the architectural intent: to isolate technical or auxiliary logic into a separate class to maintain **High Cohesion** and **Low Coupling** in the main Domain Model.

### 2. Problem

The main problem that the pattern solves arises when responsibilities cannot be logically assigned to any object of the Domain layer according to the **Information Expert** principle.

For example, responsibilities related to **persistence**, logging, security, or calling external APIs do not make sense as part of the `Order` domain object. If we assign such "foreign" responsibilities to an existing domain object (e.g., by adding a `Order.saveToDatabase()` method), it will lead to:

1. **Violation of the Single Responsibility Principle (SRP) / Low Cohesion:** The domain object will be overloaded with unrelated responsibilities (business rules + persistence logic), making it difficult to understand and maintain.
2. **High Coupling:** The domain object will start to depend on infrastructure details (SQL, JDBC, ORM, Connection Pool), which complicates testing, isolation, and database changes.

The pattern decides where to assign responsibility to avoid these critical violations when the Information Expert Principle cannot be applied.

### 3. Solution

The solution is to create an **artificial class (Pure Fabrication)** that does not represent a concept from the problem domain but is assigned a set of highly cohesive responsibilities.

This fabricated class acts as a mediator or a specialized mechanism for performing technical operations. In the context of enterprise applications, a Pure Fabrication is often implemented as:

*   **Repository:** Encapsulates data access logic, isolating the Domain from SQL/ORM.
*   **Service Layer / Controller:** Orchestrates the work of Domain Objects and Repositories, acting as a transactional boundary rather than a place to store business logic.
*   **Factories or Loggers:** Classes created to support encapsulated auxiliary functionality.

The use of Pure Fabrication allows for the maintenance of a **Rich Domain Model**, where business logic (e.g., `Order.calculateTotal()`) remains in the entity (Information Expert), and infrastructure logic (`save()`) is moved to the Fabrication. This mechanism also supports **Indirection** and the **Dependency Inversion Principle (DIP)**.

#### 3.1. UML Class Diagram (PlantUML)

The following UML diagram illustrates the use of the Pure Fabrication pattern in the role of a Repository (`JdbcOrderRepository`) to isolate the `Order` domain object from database details.

```plantuml
@startuml
!pragma layout smetana
title GRASP: Pure Fabrication (Repository Pattern)

interface OrderRepository {
    + findById(id: UUID): Optional<Order>
    + save(order: Order)
}

class Order << (E, #AAFFAA) Entity >> {
    - id: UUID
    - status: Status
    - items: List<LineItem>
    + calculateTotal(): BigDecimal
    + ship()
}

class JdbcOrderRepository << (F,#FFCCAA) Pure Fabrication >> {
    - dataSource: DataSource
    + findById(id: UUID): Optional<Order>
    + save(order: Order)
}

class OrderService << (C,#ADD1B2) Controller >> {
    - repository: OrderRepository
    - log: Logger
    + placeOrder(dto: OrderRequest)
}

OrderService --> OrderRepository : uses (DIP)
OrderService -> Order : delegates business logic (IE)
OrderRepository <|.. JdbcOrderRepository : "implements"
JdbcOrderRepository --> Order : "maps data to/from"

note bottom of Order #lightgreen
  **Information Expert (Domain Logic):**
  - calculateTotal()
  - ship()
end note

note right of JdbcOrderRepository #pink
  **Pure Fabrication (Infrastructure):**
  Isolates persistence/SQL logic.
  Focuses exclusively on I/O (High Cohesion).
end note

@enduml
```

#### 3.2. Pseudocode

The pseudocode demonstrates how the **Controller (OrderService)** delegates business logic to the **Expert (Order)**, and the Pure Fabrication (**JdbcOrderRepository**) performs the technical function of saving.

```pseudocode
// 1. Domain Entity (Information Expert)
class Order {
    field Status status;
    field List<LineItem> items;

    method calculateTotal() {
        // Business Rule: Logic stays here
        return items.sum(item.getPrice() * item.getAmount());
    }
}

// 2. Pure Fabrication (Repository Implementation)
class JdbcOrderRepository implements OrderRepository {
    // Highly cohesive persistence logic, violates domain rules.
    
    method save(Order order) {
        // 1. Map Order object to SQL/parameters.
        // 2. Execute UPDATE or INSERT query on Database.
        // This is necessary infrastructure work.
    }
}

// 3. Service Layer (Controller)
class OrderService {
    field OrderRepository repository; // DIP via Interface

    method processShipment(UUID orderId) {
        Order order = repository.findById(orderId);
        
        // Coordination / Orchestration
        if (order.isPresent()) {
            order.get().ship(); // Delegation of core logic to IE
            repository.save(order.get()); // Delegation of persistence to Pure Fabrication
        }
    }
}
```

#### 3.3. Code Example (Java Implementation)

```java
package com.architect.domain.model;

import java.math.BigDecimal;
import java.util.List;
import java.util.UUID;
import java.util.Optional;
import java.util.Collections;

// Domain Entity (Information Expert)
// Contains state and business behavior (Rich Domain Model)
public class Order {
    private final UUID id;
    private OrderStatus status;
    private final List<LineItem> items;

    // Factory method (Creator pattern) or Constructor Injection
    public Order(UUID id, OrderStatus status, List<LineItem> items) {
        this.id = id;
        this.status = status;
        this.items = Collections.unmodifiableList(items);
    }

    // Business Logic Method (Information Expert Principle)
    public BigDecimal calculateTotal() {
        // Logic should reside in the class that holds the data.
        return items.stream()
                .map(LineItem::getSubtotal)
                .reduce(BigDecimal.ZERO, BigDecimal::add);
    }

    // Business Logic to change state
    public void markAsShipped() {
        if (this.status != OrderStatus.READY_FOR_SHIPMENT) {
            throw new IllegalStateException("Order must be READY_FOR_SHIPMENT to ship.");
        }
        this.status = OrderStatus.SHIPPED;
    }

    // Getters for external access (minimal exposure)
    public UUID getId() { return id; }
    public OrderStatus getStatus() { return status; }
    // ...
}

// Value Object (Immutable Data Carrier)
record LineItem(Product product, int quantity) {
    public BigDecimal getSubtotal() {
        return product.price().multiply(new BigDecimal(quantity));
    }
}

// Domain Abstraction (Interface)
// Defined in the Domain Layer (DIP)
public interface OrderRepository {
    Optional<Order> findById(UUID id);
    void save(Order order);
}

// -----------------------------------------------------------
// Infrastructure Layer (Pure Fabrication Implementation)
// -----------------------------------------------------------

package com.architect.infrastructure.persistence;

import com.architect.domain.model.Order;
import com.architect.domain.repository.OrderRepository;
import java.util.Optional;
import java.util.UUID;
import javax.sql.DataSource; // Dependency on Infrastructure

// Pure Fabrication (JdbcOrderRepository): Created artificially to handle Persistence I/O.
// Violates SRP in abstract terms, but achieves High Cohesion for I/O logic.
public class JdbcOrderRepository implements OrderRepository {

    private final DataSource dataSource; // Constructor Injection (DIP)

    // DIP: Injected Infrastructure dependency
    public JdbcOrderRepository(DataSource dataSource) {
        this.dataSource = dataSource;
    }

    @Override
    public Optional<Order> findById(UUID id) {
        // SQL code goes here, converting ResultSet -> Order
        return Optional.empty(); // Stub
    }

    @Override
    public void save(Order order) {
        // Logic to map Order fields to INSERT/UPDATE SQL statement
        // Example: preparedStatement.executeUpdate("UPDATE ORDERS SET status = ? WHERE id = ?");
        System.out.printf("PERSISTENCE: Saving Order %s with status %s%n", order.getId(), order.getStatus());
    }
}
```

#### 3.4. Step-by-Step Instructions (How to Implement)

To successfully implement the **Pure Fabrication** pattern in the role of a **Repository**, follow this architectural sequence:

1. **Define Core Domain Responsibilities (IE/Rich Domain Model):** Identify the classes that are Information Experts (e.g., `Order`, `LineItem`). Ensure that all business logic, validation, and invariants are encapsulated in these objects.
2. **Isolate Foreign Responsibilities:** Identify operations that are not part of the domain (Persistence, API Access, I/O). These responsibilities require a Pure Fabrication.
3. **Create an Abstraction (Interface):** Declare an interface for the Pure Fabrication in the Domain layer (e.g., `OrderRepository`). This interface represents a stable contract for the infrastructure, ensuring **DIP**.
4. **Create the Fabrication Class (Pure Fabrication Class):** Implement a concrete class (e.g., `JdbcOrderRepository`) that implements this interface. This class should contain only logic related to its focused technical responsibility (High Cohesion).
5. **Break Couplings (Low Coupling):** Ensure that the Fabrication class depends on low-level infrastructure components (e.g., `DataSource`), but the Domain layer and the Service layer depend only on the abstraction (`OrderRepository`).
6. **Implement the Controller (Service Layer):** Create an `OrderService` that accepts an `OrderRepository` via constructor injection. This Controller should **orchestrate** calls: it calls `OrderRepository.findById()`, delegates business rules to the domain object (`order.markAsShipped()`), and then calls `OrderRepository.save()`.

### 4. Consequences

#### Pros

1. **Adherence to SRP and High Cohesion:** Domain classes remain focused exclusively on business rules, while infrastructure details are moved to a specialized Fabrication class, which complies with the Single Responsibility Principle.
2. **Low Coupling and DIP:** The Domain layer is isolated from the infrastructure (SQL, JDBC). Thanks to DIP (using the Repository interface), the storage implementation can be easily replaced (e.g., from SQL to NoSQL or In-Memory for testing) without changing the main business logic.
3. **Support for Rich Domain Model:** The pattern allows for the full use of object-oriented principles, encapsulating behavior in objects (Information Expert), instead of creating "anemic domain models."
4. **Reusability:** Fabrication classes (such as loggers or factories) can be easily reused in different modules, as they have a clearly defined, highly cohesive purpose.

#### Cons/Trade-offs

1. **Increased Structural Complexity:** The introduction of additional classes (interface + concrete implementation) increases the total number of artifacts in the system, which can be over-engineering for very simple tasks.
2. **Need for Mapping:** A Fabrication class that functions as a Data Mapper must contain logic for converting (mapping) data between domain objects and the storage format (e.g., converting an `Order` to a `ResultSet` and vice versa).
3. **Need for Synchronization:** Changes in the Domain Model (e.g., adding a new field) will require synchronous modification of the code in the Fabrication class (Repository) to ensure correct saving.
4. **Limitation for Simple Domain Model:** If the system uses a Simple Domain Model (Entity without behavior) and a Service Layer, extracting a separate Pure Fabrication (Repository) is not as dramatic, but for a Rich Domain Model, it is a necessity.

---

# LLM Agent RuleSet: Pure Fabrication (GRASP Pattern)

## 1. Recognition & Application Triggers

### 1.1. Problem Context
- Where to place a responsibility when none of the domain classes are suitable experts?
- Placing logic in domain classes violates high cohesion or SRP.

### 1.2. Triggers
- Use when you need a place for logic that doesn't naturally belong to any domain object (e.g., persistence, logging, security).
- Use to maintain high cohesion in domain classes.

## 2. Implementation Guidelines

### 2.1. Structural Rules
1. **Identify 'Artificial' Class**: Create a class that doesn't represent a domain concept.
2. **Assign Responsibility**: Give it a clearly defined, highly cohesive set of responsibilities.
3. **Implement as Service or Utility**: Often implemented as a Service, Repository, or Helper.

### 2.2. Java 21 & Coding Standards
- Use `interface` for abstractions and contracts.
- Use `record` for DTOs, Value Objects, and immutable messages.
- Use `var` for local variables where readability is preserved.
- **Strictly avoid `null`**: Use `Optional<T>` or empty collections.
- Use **Constructor Injection** exclusively; field injection is forbidden.
- Use **Switch Expressions** and **Pattern Matching** where applicable.
- Use **Text Blocks** (`"""`) for multi-line strings (SQL, etc.).

## 3. SOLID & GRASP Compliance

- Single Responsibility Principle (SRP): Move infrastructure or cross-cutting concerns out of domain objects.
- High Cohesion: Fabrication classes are highly focused on a specific technical task.
- Low Coupling: Provides a way to decouple domain objects from technical details.

## 4. Mandatory Constraints for LLM

1. **Avoid Bloated Fabrications**: Don't use them as a dumping ground for unrelated logic.

## 5. Structural Template (Java)

```java
// Repository is a Pure Fabrication
public interface OrderRepository {
    void save(Order order);
    Order findById(UUID id);
}
```
