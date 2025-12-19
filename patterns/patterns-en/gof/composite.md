## Design Pattern Documentation: GoF Structural: Composite | Object Tree

### 1. Pattern Name

**Composite**. Also known as **Object Tree**.

The Composite pattern is a structural design pattern that allows composing objects into tree-like structures (container-objects containing other objects and/or other containers), and then working with these structures as if they were individual objects. Using the name "Composite" in professional communication instantly identifies the architectural intent — the system's ability to recursively process complex and simple elements alike, ensuring OCP.

### 2. Problem

A typical problem arises when the main application model can be represented as a tree (e.g., an order consisting of products and boxes, which in turn can contain other products or smaller boxes).

**Problem:** How to determine the total cost or perform an operation on such a structure if the client code should not depend on the specific classes of components, nesting levels, or their types (Leaf or Container)?

A direct approach (unpacking all boxes, iterating through all products, and manual calculation) requires the client to know all classes and structural details, making the code cumbersome, hard to maintain, and impossible to extend (OCP violation).

### 3. Solution

The key idea of the Composite pattern is to define a **common interface (Component)** that must be implemented by both simple objects (**Leaf**) and complex objects (**Composite/Container**).

Thus, client code works only with the Component interface, not knowing whether it is processing a simple element or a complex container. When an operation is called on a Container, it recursively delegates this operation to its child elements and summarizes the results. This allows behavior to be executed recursively across the entire object structure.

#### 3.1. UML Class Diagram (PlantUML)

The diagram displays the main roles:
*   `Component`: A common interface for all elements.
*   `Leaf`: A simple element (e.g., `Product`).
*   `Composite`: A complex element containing a collection of `Component`.

```plantuml
@startuml
skinparam ClassAttributeIconSize 0

interface PackageComponent <<Component>> {
    + calculateTotalCost(): BigDecimal
}

class Product <<Leaf>> {
    - name: String
    - unitPrice: BigDecimal
    - quantity: int
    + calculateTotalCost(): BigDecimal
}

class PackageComposite <<Composite>> {
    - children: List<PackageComponent>
    - packingFee: BigDecimal
    + addComponent(component: PackageComponent)
    + calculateTotalCost(): BigDecimal
}

PackageComponent <|.. Product
PackageComponent <|.. PackageComposite
PackageComposite "1" *-- "0..*" PackageComponent : contains
(Client) ..> PackageComponent
@enduml
```

#### 3.2. Pseudocode

The pseudocode illustrates how a Container (Box) delegates cost calculation to its child elements, demonstrating the principle of polymorphism:

```pseudocode
// 1. Component Interface
interface Component is
    method getPrice(): Decimal // Polymorphic operation
    
// 2. Leaf (Product)
class Product implements Component is
    field price: Decimal
    
    method getPrice() is
        return this.price // Returns its own cost

// 3. Container (Box)
class Box implements Component is
    field children: array of Component 
    field packagingCost: Decimal // Container's own cost

    method getPrice() is
        total = 0
        // Recursive delegation: iterate over all children
        foreach (child in children) do
            total += child.getPrice() 
        
        total += this.packagingCost // Add the cost of the packaging itself
        return total

// 4. Client
class OrderProcessor is
    method process(rootComponent: Component) is
        return rootComponent.getPrice() // Client works only with Component
```

#### 3.3. Code Example (Java Implementation)

We implement a `Rich Domain Model`, where calculation logic is encapsulated in objects (`Information Expert`), using `records` for immutable Value Objects and `BigDecimal` for financial accuracy.

```java
package com.architect.composite.domain.model;

import java.math.BigDecimal;
import java.util.ArrayList;
import java.util.List;
import java.util.Objects;

// =========================================================================
// DOMAIN LAYER
// =========================================================================

// 1. Component Interface (Common abstraction)
// Uses sealed interface to limit concrete implementations, enhancing safety (Java 21)
public sealed interface PackageComponent permits Product, PackageComposite {
    // Polymorphic operation
    BigDecimal calculateTotalCost();
}

// 2. Leaf (Simple Component - Product)
public record Product(
    String name,
    BigDecimal unitPrice,
    int quantity
) implements PackageComponent {
    
    public Product {
        // Enforcing invariants on creation
        Objects.requireNonNull(name, "Product name must not be null");
        if (quantity <= 0 || unitPrice.compareTo(BigDecimal.ZERO) < 0) {
             throw new IllegalArgumentException("Invalid price or quantity for " + name);
        }
    }
    
    // GRASP: Information Expert - Product knows its own cost calculation
    @Override
    public BigDecimal calculateTotalCost() {
        return unitPrice.multiply(BigDecimal.valueOf(quantity));
    }
}

// 3. Composite (Container - Package)
public final class PackageComposite implements PackageComponent {
    private final String name;
    private final List<PackageComponent> children;
    private final BigDecimal packingFee; 

    // DIP: Constructor Injection of immutable parts/data
    public PackageComposite(String name, BigDecimal packingFee) {
        this.name = Objects.requireNonNull(name, "Package name must not be null");
        this.packingFee = Objects.requireNonNull(packingFee, "Packing fee must not be null");
        this.children = new ArrayList<>();
    }

    // Management of children (Composition)
    // Note: Mutability is encapsulated here, the internal list is private.
    public void addComponent(PackageComponent component) {
        this.children.add(Objects.requireNonNull(component, "Component cannot be null"));
    }

    public List<PackageComponent> getChildren() {
        return List.copyOf(children); // Ensure external consumers cannot mutate the internal state
    }
    
    // Polymorphic operation: Aggregates children results + own cost
    @Override
    public BigDecimal calculateTotalCost() {
        // Start with own packing fee
        var totalCost = packingFee;
        
        // Recursively delegate and accumulate
        for (var component : children) {
            totalCost = totalCost.add(component.calculateTotalCost());
        }
        return totalCost;
    }
}

// =========================================================================
// APPLICATION LAYER (Client)
// =========================================================================

public class OrderProcessor {

    // The client works only with the abstraction, unaware of the concrete type (Leaf or Composite)
    // Satisfies OCP and Low Coupling
    public BigDecimal calculateOrderPrice(PackageComponent rootComponent) {
        // The implementation delegates the logic back to the expert component (Tell, Don't Ask)
        return rootComponent.calculateTotalCost();
    }
}
```

#### 3.4. Step-by-Step Instructions (How to Implement)

1.  **Analyze Structure:** Identify the tree-like structure in the domain and divide it into simple elements (`Leaf`) and containers (`Composite`).
2.  **Create Component:** Define a common interface (`PackageComponent`) that declares all operations to be supported by both Leaves and Composites (e.g., `calculateTotalCost()`).
3.  **Implement Leaf:** Create classes for simple elements (`Product`) that implement the Component interface and contain only their own logic (according to **Information Expert**).
4.  **Create Composite:** Create a Container class (`PackageComposite`) that also implements the Component interface and contains an internal collection (`List<PackageComponent>`) to store child elements.
5.  **Add Child Management:** In the Composite class, implement methods for adding/removing child elements (e.g., `addComponent()`).
6.  **Implement Recursion:** In the Component method of the Composite class (e.g., `calculateTotalCost()`), add logic that iterates over the internal collection, calls the same polymorphic method on each child element, and aggregates the result.
7.  **Client Dependency:** Ensure that client code (`OrderProcessor`) depends exclusively on the `PackageComponent` interface, allowing it to process any structure without modification (Low Coupling, OCP).

### 4. Consequences

#### Pros

1. **Unified Work:** Allows working with both individual objects and groups of objects (structures) using a common interface.
2. **OCP (Open/Closed Principle):** Ability to add new types of Leaves or Composites without changing the client code that processes the structure.
3. **Flexibility and Polymorphism:** Simplifies working with complex trees by leveraging recursion and polymorphism.

#### Cons/Trade-offs

1. **Structural Complexity:** Introducing an additional interface and classes can be excessive for very simple, non-hierarchical structures.
2. **Violation of ISP (Interface Segregation Principle):** If child management methods (`add`, `remove`) are placed in the root `Component` interface, Leaves will get methods they don't need, which is a trade-off for unification.
3. **Initialization Complexity:** Building complex Composite trees can be confusing, so it is often recommended to use the **Builder** pattern to manage this process.

---

# LLM Agent RuleSet: Composite (Structural Pattern)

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

### 2.1. Structural Rules
1. **Define Component Interface**: Declare common operations for both simple and complex elements.
2. **Implement Leaf**: Represents end objects of the composition. A leaf has no children.
3. **Implement Composite**: Stores child components and implements child-related operations. Delegates work to children.
4. **Uniformity**: Ensure both Leaf and Composite implement the same Component interface.

### 2.2. Java 21 & Coding Standards
- Use `interface` for abstractions and contracts.
- Use `record` for DTOs, Value Objects, and immutable messages.
- Use `var` for local variables where readability is preserved.
- **Strictly avoid `null`**: Use `Optional<T>` or empty collections.
- Use **Constructor Injection** exclusively; field injection is forbidden.
- Use **Switch Expressions** and **Pattern Matching** where applicable.
- Use **Text Blocks** (`"""`) for multi-line strings (SQL, etc.).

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
