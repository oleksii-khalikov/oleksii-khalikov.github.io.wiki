## Design Pattern Documentation: GoF Behavioral: Visitor

### 1. Pattern Name

**Visitor**.

The Visitor pattern is a **behavioral** design pattern that allows separating algorithms (behavior) from the objects (data) on which they operate. In professional communication, a reference to "Visitor" immediately indicates a strategy aimed at adding new functionality to an existing hierarchy without modifying it, which is critically important for maintaining architectural stability and adhering to the **Open/Closed Principle (OCP)**.

### 2. Problem

A typical problem arises when it's necessary to extend the functionality of a complex object structure (e.g., a `Composite` hierarchy or domain entities) with a new operation (e.g., exporting to JSON, auditing, calculating specific metrics), but:

1.  **SRP/High Cohesion is violated:** New logic (e.g., export) is not related to the primary responsibility of the class (e.g., geodata, financial invariants), which leads to "polluting" the domain model with infrastructure or auxiliary details.
2.  **OCP is violated:** If adding new behavior requires modifying existing element classes, the system becomes fragile. If you try to bypass this by placing the logic in client code, it leads to the need for massive conditional constructs (`if/else` or `switch`) to check the type of each element.
3.  **Extension difficulties:** With the addition of new element types (`Concrete Element`) or new operations (e.g., export to YAML, export to PDF), code containing type checks has to be constantly changed, which leads to the "Shotgun Surgery" anti-pattern.

The **Visitor** pattern solves how to add new, independent behavior without changing element classes, thus satisfying **SRP** (by separating responsibilities) and **OCP** (closed for modification).

### 3. Solution

The key idea of the pattern is to extract an operation that varies depending on the type into a separate Visitor object, which acts as a **Pure Fabrication**. This is achieved through a mechanism of **Double Dispatch**.

1.  **Elements** become "accepting" objects that only know how to accept a Visitor via an `accept(Visitor v)` method.
2.  The **Visitor** is an encapsulation of new behavior that has a specialized `visit()` method for each concrete element type.
3.  Inside the `accept(this)` method, the element calls the corresponding Visitor method, passing itself as an argument (`v.visitConcreteElement(this)`). This allows the element (which knows its concrete type) to inform the Visitor which version of the logic needs to be executed.

Thus, the pattern allows adding new algorithms (**OCP**) by grouping them into a new `Visitor` class.

#### 3.1. UML Class Diagram (PlantUML)

The diagram displays the main roles: `Element` (the component that accepts), `Visitor` (the interface for the new operation), and `Concrete Visitor` (the concrete algorithm).

```plantuml
@startuml
' Style settings for better readability
skinparam classAttributeIconSize 0
skinparam genericDisplay old

package Domain_Elements <<Rectangle>> {
    interface Element << Component >> {
        + accept(visitor: Visitor)
    }

    class ConcreteBook implements Element {
        - price: BigDecimal
        + calculateRevenue(): BigDecimal
        + accept(visitor: Visitor)
    }
    
    class ConcreteSubscription implements Element {
        - monthlyFee: BigDecimal
        + calculateRevenue(): BigDecimal
        + accept(visitor: Visitor)
    }

    ConcreteBook --|> Element
    ConcreteSubscription --|> Element
    
    note right of Element : Domain Classes (closed for modification)
}

package Application_Algorithms <<Rectangle>> {
    interface Visitor << Abstract Operation >> {
        + visit(book: ConcreteBook)
        + visit(subscription: ConcreteSubscription)
    }

    class JsonExportVisitor implements Visitor {
        - output: String
        + visit(book: ConcreteBook)
        + visit(subscription: ConcreteSubscription)
        + getExportResult(): String
    }
    
    note left of JsonExportVisitor : Pure Fabrication\nfor implementing external logic (SRP)
}

' Relationships
Element .> Visitor : "refers to" (for accept)
ConcreteBook ..> Visitor : "calls" (Double Dispatch)
ConcreteSubscription ..> Visitor : "calls" (Double Dispatch)
Client --> Element : Works with a collection of Element
Client -> JsonExportVisitor : Creates and runs
@enduml
```

#### 3.2. Pseudocode

The pseudocode illustrates the key roles and the double dispatch process.

```pseudocode
// 1. Visitor Interface (defines new behavior)
interface ProductVisitor is
    method visit(book: ConcreteBook)
    method visit(subscription: ConcreteSubscription)

// 2. Element Interface (defines that the object can be visited)
interface ProductElement is
    method accept(visitor: ProductVisitor)

// 3. Element Implementation
class ConcreteBook implements ProductElement is
    field title: String
    field price: BigDecimal

    method accept(visitor: ProductVisitor) is
        // Double dispatch step
        visitor.visit(this)
    
// 4. Concrete Visitor Implementation
class JsonExportVisitor implements ProductVisitor is
    field accumulator: String = ""

    method visit(book: ConcreteBook) is
        // Logic specific to Book
        this.accumulator += "{" + book.title + ", price: " + book.price + "}"

    method visit(subscription: ConcreteSubscription) is
        // Logic specific to Subscription
        this.accumulator += "{" + subscription.name + ", monthlyFee: " + subscription.monthlyFee + "}"

    method getExportResult(): String is
        return this.accumulator

// 5. Client code that traverses the structure
class CatalogProcessor is
    field elements: List<ProductElement>

    method process(visitor: ProductVisitor) is
        foreach (element in this.elements) do
            // Client doesn't know the concrete type, just calls accept
            element.accept(visitor)
```

#### 3.3. Code Example (Java Implementation)

```java
package com.architect.visitor;

import java.math.BigDecimal;
import java.util.UUID;
import java.util.List;
import java.util.ArrayList;
import java.util.stream.Collectors;

// =======================================================
// DOMAIN LAYER (ELEMENTS)
// =======================================================

/** Element Interface: A component that accepts a visitor. */
public interface ProductElement {
    void accept(ProductVisitor visitor);
}

/** Concrete Element A: Book. */
public record Book(
        UUID id,
        String title,
        BigDecimal price) implements ProductElement {

    @Override
    public void accept(ProductVisitor visitor) {
        // Double dispatch: call the method specific to Book.
        visitor.visit(this);
    }
}

/** Concrete Element B: Subscription. */
public record Subscription(
        UUID id,
        String name,
        int durationMonths,
        BigDecimal monthlyFee) implements ProductElement {

    // Example of domain logic (Information Expert)
    public BigDecimal calculateTotal() {
        return monthlyFee.multiply(BigDecimal.valueOf(durationMonths));
    }

    @Override
    public void accept(ProductVisitor visitor) {
        // Double dispatch: call the method specific to Subscription.
        visitor.visit(this);
    }
}

// =======================================================
// INFRASTRUCTURE LAYER (VISITORS - PURE FABRICATION)
// =======================================================

/** Visitor Interface: Defines an API for each concrete entity. */
public interface ProductVisitor {
    void visit(Book book);
    void visit(Subscription subscription);
}

/** Concrete Visitor X: JSON export logic. */
public class JsonExportVisitor implements ProductVisitor {

    private final List<String> exportedData = new ArrayList<>();

    // This is Pure Fabrication: export responsibility, not related to domain.
    @Override
    public void visit(Book book) {
        var json = String.format("{\"type\": \"Book\", \"title\": \"%s\", \"price\": %s}",
                book.title(), book.price());
        exportedData.add(json);
    }

    @Override
    public void visit(Subscription subscription) {
        var json = String.format("{\"type\": \"Subscription\", \"name\": \"%s\", \"total_revenue\": %s}",
                subscription.name(), subscription.calculateTotal());
        exportedData.add(json);
    }

    public String getJsonOutput() {
        return exportedData.stream()
                .collect(Collectors.joining(",\n", "[\n", "\n]"));
    }
}

/** Concrete Visitor Y: Total cost calculation logic (could be financial audit). */
public class PriceAuditVisitor implements ProductVisitor {
    private BigDecimal totalRevenue = BigDecimal.ZERO;

    @Override
    public void visit(Book book) {
        totalRevenue = totalRevenue.add(book.price());
    }

    @Override
    public void visit(Subscription subscription) {
        totalRevenue = totalRevenue.add(subscription.calculateTotal());
    }

    public BigDecimal getTotalRevenue() {
        return totalRevenue;
    }
}

// =======================================================
// APPLICATION LAYER (CLIENT)
// =======================================================

/** Client: processes a collection of elements using an injected Visitor. */
public class ApplicationClient {

    private final List<ProductElement> catalog;

    // Use Constructor Injection to pass dependencies
    public ApplicationClient(List<ProductElement> catalog) {
        this.catalog = catalog;
    }

    public void runExport() {
        var exporter = new JsonExportVisitor();
        
        // Traverse the collection, delegating (Indirection)
        for (var product : catalog) {
            product.accept(exporter);
        }

        System.out.println("--- Export Results ---");
        System.out.println(exporter.getJsonOutput());
    }

    public void runAudit() {
        var auditor = new PriceAuditVisitor();
        for (var product : catalog) {
            product.accept(auditor);
        }
        System.out.println("\n--- Audit Results ---");
        System.out.println("Total Revenue: " + auditor.getTotalRevenue());
    }

    public static void main(String[] args) {
        var book = new Book(UUID.randomUUID(), "Refactoring Guru", new BigDecimal("79.90"));
        var subscription = new Subscription(UUID.randomUUID(), "Monthly VIP", 3, new BigDecimal("15.00"));

        var products = List.of(book, subscription);
        var client = new ApplicationClient(products);

        client.runExport();
        client.runAudit();
    }
}
```

#### 3.4. Step-by-Step Instructions (How to Implement)

1.  **Define Variation Point (Elements):** Identify an existing class hierarchy (e.g., `Book`, `Subscription`) to which new, independent operations need to be added.
2.  **Declare Visitor Interface (`ProductVisitor`):** Create an interface that declares an overloaded `visit()` method for each concrete element class that can be "visited" (e.g., `visit(Book)`, `visit(Subscription)`).
3.  **Declare Element Interface (`ProductElement`):** Create a base interface for all elements, adding a single public method `void accept(ProductVisitor visitor)` to it.
4.  **Implement `accept()`:** In each concrete element class (e.g., `Book`), implement the `accept()` method. Inside this method, call the corresponding specialized method on the Visitor object, passing itself (`this`) as an argument (`visitor.visit(this)`) — this is **Double Dispatch**.
5.  **Create Concrete Visitor (`JsonExportVisitor`):** Implement `ProductVisitor` as a **Pure Fabrication**. Place the new logic (export, audit) in it, ensuring high cohesion of this class.
6.  **Use Visitor:** In client code (e.g., `ApplicationClient`), create the required `Visitor` and traverse the element structure, calling `element.accept(visitor)` for each object, avoiding `instanceof` and explicit type checks.
7.  **Isolate Dependencies:** Ensure that all dependencies (e.g., on repositories or DataSource) for processing, if needed by the Visitor, are injected via its constructor (DIP), not hardcoded.

### 4. Consequences

#### Pros

1. **OCP Adherence:** Adding new behavior (a new `Visitor`) does not require changing existing element classes (`Element`), making the system open for extension and closed for modification.
2. **SRP/High Cohesion Adherence:** Separates algorithms from data structures, keeping the responsibilities of each class focused. Domain objects remain clean (Rich Domain Model), and the `Visitor` encapsulates auxiliary logic.
3. **Flexible Behavior Management:** Allows grouping related operations (e.g., all types of exports) in one `Visitor` class, instead of smearing them across the entire element hierarchy.
4. **Effective Structure Traversal:** Ideally suited for recursive work with complex structures, such as `Composite` trees, allowing the `Visitor` to accumulate intermediate state.

#### Cons/Trade-offs

1. **OCP Violation for Visitors:** If a new *type* of element (`New Element`) is added to the hierarchy, the `Visitor` interface must be changed, and *all* its existing implementations must be updated. This is the main drawback of the pattern.
2. **Increased Structural Complexity:** Introducing two additional hierarchies (`Element` and `Visitor`) increases the total number of classes, which can be excessive for simple applications.
3. **Encapsulation Issues:** A `Visitor` often needs access to the internal state of elements. If fields are private, this may require compromises (e.g., providing getters or using nested classes), which can weaken encapsulation.
4. **Element Hierarchy Rigidity:** After implementing `accept()`, adding or removing an element becomes difficult, as it causes chain changes in all `Visitor`s.

---

# LLM Agent RuleSet: Visitor (Behavioral Pattern)

## 1. Recognition & Application Triggers

### 1.1. Problem Context
- An object structure contains many classes of objects with differing interfaces, and you want to perform operations on these objects that depend on their concrete classes.
- Need to perform many unrelated operations on objects in an object structure.
- Adding new operations requires modifying existing classes (OCP violation).

### 1.2. Triggers
- Use when an object structure contains many classes of objects with differing interfaces, and you want to perform operations on these objects that depend on their concrete classes.
- Use when many distinct and unrelated operations need to be performed on objects in an object structure, and you want to avoid 'polluting' their classes with these operations.

## 2. Implementation Guidelines

### 2.1. Structural Rules
1. **Define Visitor Interface**: Declares a visit() method for each class of Concrete Element in the object structure.
2. **Implement Concrete Visitors**: Implement each operation declared by the Visitor interface.
3. **Define Element Interface**: Declares an accept() method that takes a visitor as an argument.
4. **Implement Concrete Elements**: Implement accept() by calling the corresponding visit() method on the visitor (Double Dispatch).

### 2.2. Java 21 & Coding Standards
- Use `interface` for abstractions and contracts.
- Use `record` for DTOs, Value Objects, and immutable messages.
- Use `var` for local variables where readability is preserved.
- **Strictly avoid `null`**: Use `Optional<T>` or empty collections.
- Use **Constructor Injection** exclusively; field injection is forbidden.
- Use **Switch Expressions** and **Pattern Matching** where applicable.
- Use **Text Blocks** (`"""`) for multi-line strings (SQL, etc.).

## 3. SOLID & GRASP Compliance

- Single Responsibility Principle (SRP): Move unrelated operations into visitor classes.
- Open/Closed Principle (OCP): Add new operations by adding new visitor classes without changing elements.
- Pure Fabrication: Visitors are often pure fabrications.

## 4. Mandatory Constraints for LLM

1. **Stable Element Hierarchy**: Visitor is difficult to use if the element hierarchy changes frequently.
2. **Broken Encapsulation**: Visitors often require elements to provide public access to their internal state.

## 5. Structural Template (Java)

```java
public interface Visitor {
    void visitDot(Dot dot);
    void visitCircle(Circle circle);
}

public interface Shape {
    void accept(Visitor v);
}

public class Dot implements Shape {
    @Override public void accept(Visitor v) { v.visitDot(this); }
}

public class XMLExportVisitor implements Visitor {
    @Override public void visitDot(Dot dot) { /* export dot to XML */ }
    @Override public void visitCircle(Circle c) { /* export circle to XML */ }
}
```
