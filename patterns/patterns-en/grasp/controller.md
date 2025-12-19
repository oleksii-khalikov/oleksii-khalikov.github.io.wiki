## Design Pattern Documentation: GRASP: Controller

### 1. Pattern Name

**Controller**

The name "Controller" in GRASP terms refers to an object that is not part of the user interface (UI) and is responsible for receiving and processing system events, as well as coordinating the application's response.

**Importance as a Common Term:**

The use of standardized names, such as "Controller" (along with Command or Facade, with which it is closely related), is critically important for ensuring a common language (Speaking Code) within a team. This significantly facilitates the reading and understanding of the architecture, allowing reference to a time-tested solution for decomposing layers. The Controller is the first object outside the UI layer that receives and coordinates a system operation.

### 2. Problem

**Problem:** How to determine which object should be assigned the responsibility for handling an incoming system event (e.g., a button press, an API call, or message processing)?

A typical recurring problem is the risk of **high coupling** and **low cohesion**, which arise if the responsibility for handling an event is placed directly on:

1. **Presentation Layer Objects (UI):** This leads to a violation of low coupling, as UI objects gain a direct dependency on the detailed business logic of the Domain Layer.
2. **Domain Layer Objects (Entities):** This violates high cohesion, as Domain objects, which should be focused on invariants and business rules (Information Expert), begin to contain logic for coordinating Presentation logic.

**Critical Consequences:** If the Controller does not delegate the execution of **business rules and invariants** to Domain Objects (according to the **Information Expert** principle), it turns into a **"Bloated Controller"** or a "God Object." This is a violation of the **SRP (Single Responsibility Principle)** and leads to procedural code within an object-oriented architecture, making maintenance difficult.

### 3. Solution

**Key Idea:** The solution is to introduce a **Controller** class (often located at the Application/Service Layer level), which acts as an intermediary between the Presentation and Domain layers.

**Controller's Mechanism of Action:**

1. **Receiving a Request:** The Controller is the first object outside the UI layer to receive a system event (usually in the form of a DTO or request).
2. **Coordination (Orchestration):** The Controller identifies the necessary Domain objects and resources (e.g., Repositories), creates **transaction boundaries**, and manages the sequence of actions.
3. **Delegation (Information Expert):** The Controller **delegates** the execution of *business rules and invariants* to the appropriate Domain objects (Information Expert) and delegates *persistence* to Repository/Mapper objects (Pure Fabrication). The Controller itself does not contain the main business rules.

**The Controller is a "Pure Fabrication" (GRASP)**, as it does not represent a concept from the problem domain but is created artificially to support the architectural principles of Low Coupling and High Cohesion.

#### 3.1. UML Class Diagram (PlantUML)

The diagram illustrates the structure of the Controller pattern, acting as a Service Layer that uses DIP for interaction with the Repository (Infrastructure) and delegates logic to the domain entity (Information Expert).

```plantuml
@startuml
!pragma layout smetana
skinparam defaultFontName Arial
skinparam shadowing false

package "1. Presentation Layer" {
  [Client Controller] << Web/API >>
}

package "2. Application Layer" {
  class OrderService << Controller (Pure Fabrication) >> {
    - repository: OrderRepository
    + processOrder(OrderRequest request)
  }
}

package "3. Domain Layer" {
  interface OrderRepository << Interface / DIP >>
  class Order << Entity (Information Expert) >> {
    - orderId: UUID {read only}
    - status: OrderStatus
    + applyDiscount(BigDecimal amount)
    + calculateTotal(): BigDecimal
    + updateStatus(OrderStatus newStatus)
  }
  enum OrderStatus
}

package "4. Infrastructure Layer" {
  class JpaOrderRepository << Persistence >> {
    + save(Order order)
  }
}

record OrderRequest << DTO / Command >> {
  + orderId: UUID
  + discountAmount: BigDecimal
}

[Client Controller] --> OrderService : processOrder(request)
OrderService .> OrderRequest : uses (DTO)
OrderService .up.|> OrderRepository : depends on (DIP)
OrderRepository <|.. JpaOrderRepository : implements

OrderService -> Order : delegates behavior (Tell, Don't Ask)
OrderService -> JpaOrderRepository : persistence (save)

note top of OrderService: Transaction Boundary
note right of Order: Encapsulates business logic
@enduml
```

#### 3.2. Pseudocode

The pseudocode demonstrates the role of the Controller as an object that *coordinates* work, delegating *business logic* to the Domain Object (Order) and *persistence* to the Repository.

```pseudocode
// OrderService (Controller) - Orchestration and Transaction Boundaries
FUNCTION processOrder(request: OrderRequest)
BEGIN TRANSACTION
    // 1. Expert Retrieval
    order = orderRepository.findById(request.orderId)
    
    // 2. Delegation of business logic (Information Expert)
    // The Controller DOES NOT EXECUTE the logic, it only delegates
    order.applyDiscount(request.discountAmount) 
    order.updateStatus(OrderStatus.PROCESSING)
    
    // 3. Saving state (Persistence, Pure Fabrication)
    orderRepository.save(order)
COMMIT TRANSACTION
RETURN order.calculateTotal()
```

#### 3.3. Code Example (Java Implementation)

```java
import java.math.BigDecimal;
import java.util.Optional;
import java.util.UUID;
import java.util.List;

// --- 1. Domain Layer (Information Expert) ---

enum OrderStatus { DRAFT, PROCESSING, COMPLETED }

// Domain Entity (Rich Domain Model)
class Order {
    private final UUID orderId;
    private OrderStatus status;
    private final List<LineItem> items;
    
    // Private constructor enforces controlled creation (Creator pattern)
    private Order(UUID orderId, OrderStatus status, List<LineItem> items) {
        this.orderId = orderId;
        this.status = status;
        this.items = items;
    }

    public static Order create(UUID orderId, List<LineItem> items) {
        // Business Invariant: initial status is DRAFT
        return new Order(orderId, OrderStatus.DRAFT, items);
    }
    
    // Business Logic Method (Information Expert)
    public void applyDiscount(BigDecimal amount) {
        if (status != OrderStatus.DRAFT) {
            throw new IllegalStateException("Cannot modify non-draft order.");
        }
        // ... complex discount application logic ...
    }

    // Business Logic Method (Information Expert)
    public BigDecimal calculateTotal() {
        return items.stream()
                .map(LineItem::calculateSubtotal)
                .reduce(BigDecimal.ZERO, BigDecimal::add);
    }

    public void updateStatus(OrderStatus newStatus) {
        this.status = newStatus;
    }
    
    // Getters for necessary state access (controlled by Information Hiding)
    public UUID getOrderId() { return orderId; }
    public OrderStatus getStatus() { return status; }
}

// Value Object/Detail
record LineItem(BigDecimal unitPrice, int quantity) {
    public BigDecimal calculateSubtotal() {
        return unitPrice.multiply(BigDecimal.valueOf(quantity));
    }
}

// Domain Abstraction (DIP)
interface OrderRepository {
    Optional<Order> findById(UUID id);
    void save(Order order);
}

// --- 2. Application Layer (GRASP Controller / Service Layer) ---

record DiscountRequest(UUID orderId, BigDecimal discountAmount) {}

class OrderService {
    // Dependency Injection (DIP): Always inject abstractions via constructor
    private final OrderRepository repository;

    public OrderService(OrderRepository repository) {
        this.repository = repository;
    }
    
    // Controller Method: Coordinates Business Use Case
    // Assumes @Transactional handles transaction boundary (as Service Layer)
    public BigDecimal applyDiscountToOrder(DiscountRequest request) {
        
        // 1. Retrieval
        var order = repository.findById(request.orderId())
                .orElseThrow(() -> new IllegalArgumentException("Order not found"));

        // 2. Delegation of Business Logic (Tell, Don't Ask)
        // Logic resides in the Entity (Information Expert)
        order.applyDiscount(request.discountAmount());
        order.updateStatus(OrderStatus.PROCESSING);

        // 3. Persistence
        repository.save(order);
        
        return order.calculateTotal();
    }
}

// --- 3. Infrastructure Layer (Pure Fabrication Implementation) ---
// Note: In real life, this would use JPA/Hibernate/JDBC
class InMemoryOrderRepository implements OrderRepository {
    // Simplified implementation for demonstration
    @Override
    public Optional<Order> findById(UUID id) {
        // Assuming we fetch from "database"
        if (id.toString().equals("12345678-0000-0000-0000-000000000000")) {
            var items = List.of(new LineItem(new BigDecimal("100.00"), 2));
            return Optional.of(Order.create(id, items));
        }
        return Optional.empty();
    }

    @Override
    public void save(Order order) {
        System.out.println("Order " + order.getOrderId() + " saved with status: " + order.getStatus());
    }
}
```

#### 3.4. Step-by-Step Instructions (How to Implement)

The implementation of the Controller pattern (Service Layer) should follow the principles of **DIP**, **SRP**, and **Information Expert**:

1. **Define Domain Objects (Entities):** Identify the main entities (e.g., `Order`, `LineItem`) and encapsulate all related business rules and invariants within them (according to **Information Expert**).
2. **Create Infrastructure Interfaces (DIP):** For all external dependencies (persistence, external APIs), declare interfaces (e.g., `OrderRepository`) in the **Domain Layer**.
3. **Create the Controller (Pure Fabrication):** Create a Controller class (e.g., `OrderService`) in the **Application Layer**. This class is a **Pure Fabrication**, responsible solely for coordination.
4. **Use Constructor Injection (DIP):** Inject all dependencies (e.g., `OrderRepository`) into the Controller exclusively through the constructor, working with **abstractions**, not concrete implementations.
5. **Implement the Controller Method:** Write a method that corresponds to the use case (e.g., `applyDiscountToOrder`). In this method:
    *   **Retrieve** the necessary Domain Objects (via the Repository).
    *   **Delegate** the execution of business logic to the retrieved Domain Object (call `order.applyDiscount()`, rather than implementing the logic in the Service).
    *   **Save** the changed state (via the Repository).
6. **Set Transaction Boundaries:** Define that the Controller's method is a transaction boundary (e.g., by using `@Transactional`), as it orchestrates changes that must be atomically committed (Unit of Work).

### 4. Consequences

#### Pros

1. **Separation of Concerns (SRP/SoC):** Clearly separates Presentation, coordination (Controller), and business rules (Domain Entity), which increases the focus of each class.
2. **Low Coupling and DIP:** The Presentation Layer is not dependent on the complex details of the Domain. The Controller depends only on abstractions, which increases system flexibility and isolates changes.
3. **High Cohesion:** The Controller is focused exclusively on coordinating the use case scenario.
4. **Protected Variations:** The Controller creates a stable interface for the UI, protecting it from changes in the internal implementation of the Domain.

#### Cons/Trade-offs

1. **Risk of "Bloated Controller":** If developers neglect the Information Expert principle and place business logic in the Controller, it becomes a procedural "God Object," negating the benefits of the pattern.
2. **Increased Abstraction:** Introducing an additional layer (Controller) and DTOs increases the number of classes and the overall complexity of the structure, which may be excessive for simple systems (Transaction Script).
3. **Data Mapping:** The need to constantly convert data between Request/DTOs and Domain objects adds routine work.
4. **Complexity of Transaction Boundaries:** In a Rich Domain Model, it can be difficult to determine where exactly a transaction (UoW) should begin and end. The Controller (as a Service Layer) takes on this responsibility.

---

# LLM Agent RuleSet: Controller (GRASP Pattern)

## 1. Recognition & Application Triggers

### 1.1. Problem Context
- Who should be assigned the responsibility for handling an incoming system event?
- UI objects are becoming tightly coupled to business logic.
- Domain entities are becoming polluted with coordination logic.

### 1.2. Triggers
- Use when you need an object to receive and coordinate a system operation.
- Use to maintain low coupling between the UI and the Domain layer.

## 2. Implementation Guidelines

### 2.1. Structural Rules
1. **Identify System Events**: Determine which events need to be handled.
2. **Create Controller Class**: Create a class (e.g., Service or Facade) to receive these events.
3. **Delegate Work**: The controller should not perform business logic itself; it should delegate to domain objects.
4. **Coordinate Responses**: The controller manages transaction boundaries and coordinates the flow of the operation.

### 2.2. Java 21 & Coding Standards
- Use `interface` for abstractions and contracts.
- Use `record` for DTOs, Value Objects, and immutable messages.
- Use `var` for local variables where readability is preserved.
- **Strictly avoid `null`**: Use `Optional<T>` or empty collections.
- Use **Constructor Injection** exclusively; field injection is forbidden.
- Use **Switch Expressions** and **Pattern Matching** where applicable.
- Use **Text Blocks** (`"""`) for multi-line strings (SQL, etc.).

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
