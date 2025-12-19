## Design Pattern Documentation: GoF Creational: Factory Method | Virtual Constructor

### 1. Pattern Name

**Factory Method**. Also known as **Virtual Constructor**.

The Factory Method is a creational pattern that provides an interface for creating objects in a superclass, but allows subclasses to alter the type of objects that will be created.

Using standardized pattern names, such as "Factory Method," allows developers, regardless of language or project, to speak a "common language," which significantly facilitates reading and understanding code. When you see that a pattern is applied, you immediately understand what classes should exist, what fields they should have, and what features of functionality are expected, which reduces the effort of reverse-engineering the author's intent.

### 2. Problem

The problem arises when the developer's code that uses a product becomes tightly coupled to specific product classes.

Consider a logistics application. Initially, it only supports transportation by trucks (class `Truck`). If the need later arises to add sea transportation (`Ship`), most of the code is already tied to the `Truck` class. Adding `Ship` or any other new type of transport would require making changes throughout the entire codebase. As a result, you get unpleasant code filled with conditional operators (`if`/`switch`) that change behavior depending on the class of the transport object.

This tight coupling violates the **OCP (Open/Closed Principle)**, according to which a class should be open for extension but closed for modification. When requirements change (e.g., adding a new type of transport), you have to modify existing client code (the code that uses the transport), which can lead to errors in already working logic.

Furthermore, direct instantiation of objects via the `new` operator in client code violates the **SRP (Single Responsibility Principle)**, as a class that has the main business logic (e.g., logistics) also takes on the responsibility of creating helper objects (products).

### 3. Solution

The key idea of the Factory Method is to replace direct constructor calls (using `new`) with calls to a special **factory method**. Objects are still created via `new`, but this operator is called inside the factory method.

**Mechanism:**

1.  A **product interface (`Product`)** is defined, which is common to all objects that can be created.
2.  A **creator class (`Creator`)** is defined, which declares a **factory method (`factoryMethod()`)**. The return type of this method must match the product interface.
3.  The factory method in the base creator class can be declared as **abstract**, which forces subclasses to implement their own versions of this method.
4.  **Concrete Creators** inherit from the base creator class and **override the factory method** so that it returns different types of concrete products (`Concrete Products`).

Client code (the code that uses the creator) works only with abstract types (`Product` and `Creator`). This allows subclasses to change the type of created objects without breaking the client logic.

The solution is not ready-made code, but a template that needs to be adapted. For example, a factory method may not create new instances every time; it can return existing objects from a cache, object pool, or other source.

#### 3.1. UML Class Diagram (PlantUML)

The diagram displays the main roles:
*   `Product` (Product Interface).
*   `ConcreteProduct` (Concrete Product).
*   `Creator` (Abstract Creator).
*   `ConcreteCreator` (Concrete Creator).

```plantuml
@startuml
title Factory Method Pattern

interface Product {
    + operation(): String
}

class ConcreteProductA {
    + operation(): String
}

class ConcreteProductB {
    + operation(): String
}

abstract class Creator {
    + someOperation(): String
    --
    + {abstract} factoryMethod(): Product
}

class ConcreteCreatorA {
    + factoryMethod(): Product
}

class ConcreteCreatorB {
    + factoryMethod(): Product
}

' Inheritance and implementation relationships
Product <|.. ConcreteProductA
Product <|.. ConcreteProductB

Creator <|-- ConcreteCreatorA
Creator <|-- ConcreteCreatorB

' Dependency relationship (Creator depends on Product, created via factoryMethod)
Creator ..> Product : creates

' Creator calls factoryMethod to create Product
ConcreteCreatorA --> ConcreteProductA : creates >
ConcreteCreatorB --> ConcreteProductB : creates >
@enduml
```

#### 3.2. Pseudocode

This pseudocode demonstrates how the `Creator` class uses the abstract `factoryMethod` to implement its main business logic (`someOperation`), delegating product creation to subclasses.

```pseudocode
// 1. Product Interface (Transport)
interface Transport is
    method deliver(): string // Common operation
    
// 2. Concrete Products (Truck and Ship)
class Truck implements Transport is
    method deliver(): string is
        return "Delivering cargo by road."

class Ship implements Transport is
    method deliver(): string is
        return "Delivering cargo by sea."

// 3. Abstract Creator (Logistics)
abstract class Logistics is
    // Factory method declared as abstract to force subclasses to implement it.
    abstract method createTransport(): Transport 

    // Main business logic that uses the product,
    // but does not depend on its concrete class.
    method planDelivery(destination: string): string is
        // Call the factory method instead of the 'new' operator.
        transport = this.createTransport()
        
        result = "Logistics planning for " + destination
        result = result + " using: " + transport.deliver()
        
        return result

// 4. Concrete Creators (RoadLogistics and SeaLogistics)
class RoadLogistics extends Logistics is
    method createTransport(): Transport is
        return new Truck()

class SeaLogistics extends Logistics is
    method createTransport(): Transport is
        return new Ship()

// Client code
class Application is
    method main() is
        RoadLogistics roadLog = new RoadLogistics()
        SeaLogistics seaLog = new SeaLogistics()
        
        // Client works with the Logistics abstraction
        print roadLog.planDelivery("Kyiv") // Uses Truck
        print seaLog.planDelivery("Odesa") // Uses Ship
```

#### 3.3. Code Example (Java Implementation)

The provided example implements a logistics system where the client code works with the `Logistics` abstraction, delegating the creation of a specific transport vehicle (product) to subclasses `RoadLogistics` and `SeaLogistics`.

```java
package com.architect.factorymethod.domain;

// 1. Product Interface
public interface Transport {
    /** Defines the delivery operation. */
    String deliver();
}

// 2. Concrete Product A
final class Truck implements Transport {
    @Override
    public String deliver() {
        return "Delivering cargo by road (Truck).";
    }
}

// 2. Concrete Product B
final class Ship implements Transport {
    @Override
    public String deliver() {
        return "Delivering cargo by sea (Ship).";
    }
}

// 3. Creator (Abstract Creator)
public abstract class Logistics {

    /** 
     * The factory method that subclasses must override 
     * to create a specific Transport object.
     * @return An object implementing Transport.
     */
    public abstract Transport createTransport();

    /** 
     * The main business logic that uses the product. 
     * Does not depend on the concrete product class (SOLID: DIP).
     */
    public String planDelivery(String destination) {
        // Use the factory method to get the product.
        final var transport = createTransport();
        
        // Business logic, open for extension with new transport types (SOLID: OCP).
        return String.format("Logistics plan to %s: %s", 
                             destination, 
                             transport.deliver());
    }
}

// 4. Concrete Creator A
final class RoadLogistics extends Logistics {
    @Override
    public Transport createTransport() {
        // Create Concrete Product A
        return new Truck();
    }
}

// 4. Concrete Creator B
final class SeaLogistics extends Logistics {
    @Override
    public Transport createTransport() {
        // Create Concrete Product B
        return new Ship();
    }
}

// Client code (Demonstration)
class LogisticsApp {
    public static void main(String[] args) {
        // Use Constructor Injection to introduce a Concrete Creator
        Logistics roadLog = new RoadLogistics();
        System.out.println(roadLog.planDelivery("Kyiv Industrial Park")); // Road
        
        Logistics seaLog = new SeaLogistics();
        System.out.println(seaLog.planDelivery("Odesa Port")); // Sea
    }
}
```

#### 3.4. Step-by-Step Instructions (How to Implement)

Creating the Factory Method pattern requires a structured approach to ensure compliance with OOP principles.

1.  **Create Product Interface:** Define a common interface (or abstract class) that declares methods to be implemented by all product variants. For example, `Transport` with a `deliver()` method.
2.  **Create Concrete Products:** Create classes that implement the product interface. For example, `Truck` and `Ship`.
3.  **Create Abstract Creator:** Create an abstract class that declares an **abstract factory method** (e.g., `createTransport()`). Ensure the return type of this method is the product interface (`Product`).
4.  **Implement Creator's Main Logic:** In the `Creator` class, implement the main business logic (e.g., `planDelivery()`), where instead of a direct product constructor call, the abstract factory method is called (`this.createTransport()`).
5.  **Create Concrete Creators:** For each product variant, create a subclass (e.g., `RoadLogistics`, `SeaLogistics`) that inherits from `Creator`.
6.  **Override Factory Method:** In each `Concrete Creator`, override the factory method (`createTransport()`) to return the corresponding `Concrete Product`.
7.  **Replace Instantiation:** Analyze client code and replace all direct product constructor calls (`new ConcreteProductA()`) with calls to factory methods via the `Creator`. The client should now work with the `Creator` through its abstract interface.

### 4. Consequences

The consequences of applying the Factory Method pattern must be evaluated from a pragmatic architectural perspective, considering both benefits and potential complications.

#### Pros

1. **Low Coupling:** The pattern avoids tight coupling between the creator and concrete product classes. Client code works with products only through their common interface (`Product`), which adheres to the **Dependency Inversion Principle (DIP)**.
2. **Open/Closed Principle (OCP):** You can introduce new product types (e.g., `AirTransport`) by creating a new `Concrete Creator` without changing existing client code or the base `Creator`. This significantly simplifies maintenance and system extension.
3. **Isolation of Creation Code:** Product creation logic is moved to one place (the factory method), which facilitates maintenance and modification of this logic.
4. **Flexible Object Reuse:** The factory method can be used to reuse existing objects (e.g., from an object pool or cache) instead of creating new ones, which is important for resource-intensive objects like database connections.

#### Cons/Trade-offs

1. **Increased Code Complexity:** To implement the pattern, you often have to introduce many new classes and interfaces, even if you only have a few product types. If the class hierarchy is small, this can be an overkill.
2. **Extended Class Hierarchy:** In the worst case, a new `Creator` subclass is needed for each new product type, which can lead to "Parallel Inheritance Hierarchies" that are difficult to maintain.
3. **Combination of Responsibilities (SRP Trade-off):** Although the pattern strives for SRP, the `Creator` class itself contains both main business logic and object creation logic. However, compared to other approaches, this compromise is acceptable.

---

# LLM Agent RuleSet: Factory Method (Creational Pattern)

## 1. Recognition & Application Triggers

### 1.1. Problem Context
- A class cannot anticipate the class of objects it must create.
- A class wants its subclasses to specify the objects it creates.
- Logic for creating objects is mixed with business logic (SRP violation).
- Violation of OCP: Adding new product types requires changing existing code.

### 1.2. Triggers
- Use when a class can't anticipate the class of objects it must create.
- Use when a class wants its subclasses to specify the objects it creates.
- Use when you want to provide users of your library or framework with a way to extend its internal components.

## 2. Implementation Guidelines

### 2.1. Structural Rules
1. **Define Product Interface**: Common interface for all objects the factory creates.
2. **Implement Concrete Products**: Specific implementations of the Product interface.
3. **Define Creator Class**: Declares the factory method. It can also provide a default implementation.
4. **Implement Concrete Creators**: Override the factory method to return a specific Concrete Product.

### 2.2. Java 21 & Coding Standards
- Use `interface` for abstractions and contracts.
- Use `record` for DTOs, Value Objects, and immutable messages.
- Use `var` for local variables where readability is preserved.
- **Strictly avoid `null`**: Use `Optional<T>` or empty collections.
- Use **Constructor Injection** exclusively; field injection is forbidden.
- Use **Switch Expressions** and **Pattern Matching** where applicable.
- Use **Text Blocks** (`"""`) for multi-line strings (SQL, etc.).

## 3. SOLID & GRASP Compliance

- Single Responsibility Principle (SRP): Move product creation code into one place.
- Open/Closed Principle (OCP): Introduce new product types without breaking existing client code.
- Dependency Inversion Principle (DIP): Client depends on Product interface.

## 4. Mandatory Constraints for LLM

1. **Naming**: Use descriptive names for factory methods (e.g., createTransport, createButton).
2. **Parameterization**: Factory methods can be parameterized to create multiple types of products.

## 5. Structural Template (Java)

```java
public interface Transport { void deliver(); }
public class Truck implements Transport { @Override public void deliver() { /* road */ } }
public class Ship implements Transport { @Override public void deliver() { /* sea */ } }

public abstract class Logistics {
    public void planDelivery() {
        Transport t = createTransport();
        t.deliver();
    }
    public abstract Transport createTransport();
}

public class RoadLogistics extends Logistics {
    @Override public Transport createTransport() { return new Truck(); }
}
```
