## Design Pattern Documentation: GRASP: Creator

### 1. Pattern Name

**Creator**

The Creator pattern is one of the nine fundamental principles of responsibility assignment in object-oriented design (GRASP — General Responsibility Assignment Software Patterns/Principles). Its main purpose is to govern who should create new instances of classes.

Using the term "Creator" in professional communication allows for quick identification of where object initialization logic should reside. This ensures that the dependency of object creation remains within closely related classes, maintaining low coupling and high cohesion.

### 2. Problem

Object creation is one of the most common and critical operations in any object-oriented system.

**Typical Problem:** Who should be assigned the responsibility for creating an instance of class A?

If the responsibility for creating object A is assigned to an inappropriate class (e.g., an external service or a controller that has no direct relationship to A), it leads to critical architectural defects:

1. **High Coupling:** The class that creates A becomes rigidly dependent on the specific implementation of A's constructor. Any changes to A's constructor or its dependencies will require changes in the creator class.
2. **Low Cohesion:** Factory classes that create many unrelated objects can turn into a "God Object," as they gather the initialization logic for a large number of unrelated elements, violating the single responsibility principle (SRP).

### 3. Solution

The **key idea** of the Creator pattern is to assign the responsibility for creating an instance of class A to class B if class B has natural associations or the data necessary for this operation.

**Conceptual Foundation (Creator Conditions):** Assign class B the responsibility for creating object A if (preferably several of) the following conditions are met:

*   Instances of B **contain** or **compositionally aggregate** instances of A. This is the strongest and most desirable condition.
*   Instances of B **closely use** instances of A.
*   Instances of B have the **initializing information** to create A and can pass it.

This solution ensures that the initialization dependency remains within closely related classes, maintaining low coupling and high cohesion.

#### 3.1. UML Class Diagram (PlantUML)

The diagram illustrates the application of the Creator pattern in a **Rich Domain Model** (using the `Order` aggregate as an example), where `Order` acts as the Creator for its dependent entities `OrderItem` (Compositional Aggregation).

```plantuml
@startuml
!pragma layout smetana
hide circle

package "Domain Layer" {
    class Order << Aggregate Root, Creator >> {
        - id: UUID
        - items: List<OrderItem>
        - status: OrderStatus
        -- Methods --
        + addProduct(product: Product, quantity: int)
        + calculateTotal(): BigDecimal
    }

    class OrderItem << Entity, Created Object >> {
        - id: UUID
        - product: Product
        - quantity: int
        -- Constructor --
        ~ OrderItem(Product, int)
        + calculateSubtotal(): BigDecimal
    }

    record Product << Value Object >> {
        + name: String
        + price: BigDecimal
    }

    Order "1" *-- "0..*" OrderItem : aggregates / creates
    Order "1" --> "1..*" Product : uses (initial info)
    OrderItem "1" --> "1" Product : depends on (calculates subtotal)
}
@enduml
```

#### 3.2. Pseudocode

The pseudocode demonstrates that the `Order` class (Creator) takes responsibility for creating and correctly initializing `OrderItem` (Created Object), using the necessary initializing data (`Product`, `Quantity`).

```pseudocode
// Creator Class: Order
class Order {
    List<OrderItem> items

    // Public method for an external client (e.g., Service Layer)
    method addProduct(product: Product, quantity: int) {
        // 1. Check domain invariants before creation
        if (quantity <= 0) {
            throw DomainValidationException("Quantity must be positive.")
        }
        
        // 2. Order acts as Creator, using a package-private/private constructor of Item
        var newItem = new OrderItem(product, quantity) // GRASP: Creator
        
        // 3. Add to the internal state of the aggregate
        items.add(newItem)
    }
}

// Created Object: OrderItem
class OrderItem {
    Product product
    int quantity

    // Restricted constructor, accessible only to the Creator
    constructor OrderItem(product: Product, quantity: int) {
        this.product = product
        this.quantity = quantity
    }
    
    // GRASP: Information Expert: Logic is located in the object that owns the data
    method calculateSubtotal() {
        return product.price * quantity
    }
}
```

#### 3.3. Code Example (Java Implementation)

```java
package com.principal.architect.domain.order;

import java.math.BigDecimal;
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;
import java.util.UUID;

// 1. Initializing Information (Value Object)
public record Product(UUID id, String name, BigDecimal price) {
    public Product {
        if (price == null || price.compareTo(BigDecimal.ZERO) <= 0) {
            throw new IllegalArgumentException("Product price must be positive.");
        }
    }
}

// 2. Created Object (Entity)
class OrderItem {
    private final UUID id;
    private final Product product;
    private final int quantity;

    // Restricted constructor to ensure creation is controlled by the Creator (Order)
    OrderItem(Product product, int quantity) { 
        if (quantity <= 0) {
            throw new IllegalArgumentException("Quantity must be greater than zero.");
        }
        this.id = UUID.randomUUID();
        this.product = product;
        this.quantity = quantity;
    }

    // GRASP: Information Expert
    public BigDecimal calculateSubtotal() {
        return product.price().multiply(BigDecimal.valueOf(quantity));
    }
    
    public UUID getId() { return id; }
    public int getQuantity() { return quantity; }
}

// 3. Creator Class (Aggregate Root / Creator)
public class Order {
    private final UUID id;
    private final List<OrderItem> items;

    public Order(UUID id) {
        this.id = id;
        this.items = new ArrayList<>();
    }

    /**
     * GRASP: Creator. 
     * Order takes responsibility for creating OrderItem,
     * as it compositionally aggregates it and provides the necessary data.
     */
    public void addProduct(Product product, int quantity) {
        // Additional logic can be here: check if the order can be changed
        
        // Creation of the dependent object (OrderItem)
        var newItem = new OrderItem(product, quantity);
        
        this.items.add(newItem);
    }
    
    // GRASP: Information Expert: Calculation of the total sum
    public BigDecimal calculateTotal() {
        return items.stream()
                .map(OrderItem::calculateSubtotal)
                .reduce(BigDecimal.ZERO, BigDecimal::add);
    }

    public List<OrderItem> getItems() { 
        return Collections.unmodifiableList(items); 
    }
    public UUID getId() { return id; }
}
```

#### 3.4. Step-by-Step Instructions (How to Implement)

Creating the Creator pattern requires a sequence aimed at encapsulating the initialization logic:

1. **Identify the Created Object (A):** Identify the class that will be a component of another object (e.g., `OrderItem`).
2. **Identify the Creator Class (B):** Choose the class that has the most natural relationship with A, usually aggregation or composition (e.g., `Order` contains `OrderItem`).
3. **Restrict the Constructor of A:** Set the constructor of the created object (A) as `package-private` or `protected` (depending on the package structure) to prevent direct instantiation from the outside (e.g., from the Service Layer).
4. **Create a Public Factory Method in B:** In the Creator class (B), create a public method (e.g., `addProduct(Product, quantity)`) that will accept all necessary initializing data.
5. **Encapsulate `new` in B:** Inside this public method, place the constructor call `new A(...)`, passing the necessary parameters to it. This ensures that all creation logic is isolated.
6. **Apply Invariants:** Before the actual `new` call, check if the initializing data complies with domain rules and invariants. This ensures that the created object is always in a correct state.

### 4. Consequences

#### Pros

1. **Low Coupling:** External client code (Service Layer) depends only on the Creator's public method, not on the details of the created object's constructor.
2. **High Cohesion:** Logic related to the aggregate's lifecycle is encapsulated within the Creator itself, making it focused.
3. **Encapsulation of Invariants:** The Creator controls creation, ensuring that the aggregate is always valid (e.g., an `OrderItem` cannot be created with a zero quantity).
4. **Adherence to Information Expert:** The class that has the initialization information receives the responsibility for creation.

#### Cons/Trade-offs

1. **Risk of God Object:** If a class starts creating too many different, unrelated objects (violating SRP), it can turn into a "God Object."
2. **Limited Flexibility (OCP):** The Creator creates a direct dependency via `new`. If the creation logic is conditional and variable (requiring the addition of new subclasses), the use of GoF factory patterns (Factory Method, Abstract Factory) is necessary to adhere to OCP.
3. **Dependency on a Concrete Class:** A rigid dependency on a specific class A is created, which is a compromise in favor of simplicity and domain.
4. **Initial Overhead:** For simple objects that rarely change, implementing the Creator may seem like an unnecessary complication (over-engineering).

---

# LLM Agent RuleSet: Creator (GRASP Pattern)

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

### 2.1. Structural Rules
1. **Identify Container/Recorder**: Find classes that already have a close relationship with the object to be created.
2. **Add Create Method**: Implement a method in the Creator that instantiates and returns (or stores) the object.
3. **Pass Initializing Data**: The Creator should have or receive the data needed to initialize the new object.

### 2.2. Java 21 & Coding Standards
- Use `interface` for abstractions and contracts.
- Use `record` for DTOs, Value Objects, and immutable messages.
- Use `var` for local variables where readability is preserved.
- **Strictly avoid `null`**: Use `Optional<T>` or empty collections.
- Use **Constructor Injection** exclusively; field injection is forbidden.
- Use **Switch Expressions** and **Pattern Matching** where applicable.
- Use **Text Blocks** (`"""`) for multi-line strings (SQL, etc.).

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
