## Design Pattern Documentation: GoF Creational: Abstract Factory

### 1. Pattern Name

**Abstract Factory**

The Abstract Factory is a creational design pattern that provides an interface for creating families of **related or interdependent products** without specifying their concrete classes.

The importance of this pattern as a common term ("speaking code") is that it immediately signals to architects and developers the guaranteed compatibility of products created by one factory. This is critical for ensuring low coupling and system flexibility, especially at the initialization stage.

### 2. Problem

A typical problem arises when an application must work with several **families of related products**, and it is necessary to ensure that products within one family are always compatible (e.g., all components have a single style: Modern, Victorian, ArtDeco).

**Critical aspects of the problem:**

1.  **Dependency on Concrete Classes (High Coupling):** If client code (e.g., logic that builds a furniture set) directly uses the `new` operator to create concrete products (e.g., `new ModernChair()`, `new ModernSofa()`), it becomes tightly coupled to these classes.
2.  **Violation of OCP (Open/Closed Principle):** When adding a new product family (e.g., "Cyberpunk" style furniture), a significant part of the client code that builds furniture sets would have to be changed, as it must know about the new concrete classes.
3.  **Family Inconsistency:** If product creation is distributed across different parts of the client code, there is a high risk of accidentally combining incompatible products (e.g., a "Modern" chair and a "Victorian" sofa).

The pattern solves how to create objects from different variants without tying client code to their concrete classes.

### 3. Solution

The key idea of the Abstract Factory is to introduce an abstraction layer — a **Factory interface** — that declares creation methods for **each product type** (e.g., `createChair()`, `createSofa()`). Each **Concrete Factory** (e.g., `ModernFurnitureFactory`) implements this interface, ensuring the return of products belonging to **one compatible variant**.

Client code interacts exclusively with these abstract interfaces, which allows replacing the Concrete Factory (changing furniture style) without changing the client's logic (DIP). The actual creation of concrete objects (the `new` operator) is encapsulated within the Concrete Factories.

#### 3.1. UML Class Diagram (PlantUML)

The diagram demonstrates the Abstract Factory architecture using the example of creating furniture families (Chair, Sofa) in different styles (Modern, Victorian).

```plantuml
@startuml
skinparam ClassAttributeIconSize 0
skinparam defaultFontName "Arial"

package Domain.Products <<Rectangle>> {
    interface Chair <<Abstract Product>> {
        + sitOn(): String
    }
    interface Sofa <<Abstract Product>> {
        + lieOn(): String
    }
    class ModernChair implements Chair
    class VictorianChair implements Chair
    class ModernSofa implements Sofa
    class VictorianSofa implements Sofa

    Chair <|.. ModernChair
    Chair <|.. VictorianChair
    Sofa <|.. ModernSofa
    Sofa <|.. VictorianSofa
}

package Domain.Factories <<Rectangle>> {
    interface FurnitureFactory <<Abstract Factory>> {
        + createChair(): Chair
        + createSofa(): Sofa
    }
    class ModernFurnitureFactory implements FurnitureFactory
    class VictorianFurnitureFactory implements FurnitureFactory
    
    FurnitureFactory <|.. ModernFurnitureFactory
    FurnitureFactory <|.. VictorianFurnitureFactory
}

package Application.Client {
    class FurnitureClient {
        - factory: FurnitureFactory
        + manufactureSet(): String
    }
}

' Creation relationships (dependency inside Concrete Factories)
ModernFurnitureFactory ..> ModernChair : <<creates>>
ModernFurnitureFactory ..> ModernSofa : <<creates>>
VictorianFurnitureFactory ..> VictorianChair : <<creates>>
VictorianFurnitureFactory ..> VictorianSofa : <<creates>>

' Client's dependency on Abstractions (DIP)
FurnitureClient o-- FurnitureFactory
FurnitureClient .> Chair
FurnitureClient .> Sofa

note right of FurnitureClient
Client depends only on
Factory interfaces (DIP).
end note

@enduml
```

#### 3.2. Pseudocode

The pseudocode demonstrates how a client (e.g., `OrderProcessor` module) uses an Abstract Factory to create a compatible set of products without knowing their concrete classes.

```pseudocode
// 1. Abstract Products
interface Chair is
    method getStyle(): string
    method sitOn(): string

// 2. Abstract Factory
interface FurnitureFactory is
    method createChair(): Chair
    method createSofa(): Sofa

// 3. Concrete Factory (Modern)
class ModernFurnitureFactory implements FurnitureFactory is
    method createChair(): Chair is
        return new ModernChair() // Instantiation of concrete product
    method createSofa(): Sofa is
        return new ModernSofa()

// 4. Client Code
class OrderProcessor is
    private factory: FurnitureFactory // Dependency on Abstraction

    constructor OrderProcessor(factory: FurnitureFactory) is
        this.factory = factory // DIP: Dependency Injection

    method assembleOrder() is
        chair = this.factory.createChair() // Product creation via factory
        sofa = this.factory.createSofa()

        // Client works only with interfaces (Polymorphism)
        print("Created chair in style: " + chair.getStyle())
        print("Created sofa in style: " + sofa.getStyle())
        
        // Compatibility guarantee: style(chair) == style(sofa)
        if (chair.getStyle() == sofa.getStyle()) then
            print("Set is compatible and ready!")
        else
            print("ERROR: Incompatible set!")
```

#### 3.3. Code Example (Java Implementation)

```java
import java.util.UUID;

// =========================================================
// 1. DOMAIN LAYER: Abstract Products (Interfaces)
// =========================================================

public interface Chair {
    String getStyle();
    String sitOn(); // Encapsulated business logic (Information Expert)
}

public interface Sofa {
    String getStyle();
    String lieOn();
}

// =========================================================
// 2. DOMAIN LAYER: Concrete Products
// =========================================================

class ModernChair implements Chair {
    @Override
    public String getStyle() {
        return "Modern";
    }

    @Override
    public String sitOn() {
        return "Sitting on a sleek modern chair. Very ergonomic.";
    }
}

class VictorianChair implements Chair {
    @Override
    public String getStyle() {
        return "Victorian";
    }

    @Override
    public String sitOn() {
        return "Sitting on a plush, ornate Victorian chair. Very formal.";
    }
}

// ... (Analogous implementations for ModernSofa and VictorianSofa)

class ModernSofa implements Sofa {
    @Override
    public String getStyle() {
        return "Modern";
    }

    @Override
    public String lieOn() {
        return "Lying on minimalist Modern sofa.";
    }
}

class VictorianSofa implements Sofa {
    @Override
    public String getStyle() {
        return "Victorian";
    }

    @Override
    public String lieOn() {
        return "Lying on luxurious Victorian chaise lounge.";
    }
}


// =========================================================
// 3. DOMAIN LAYER: Abstract Factory (Interface)
// =========================================================

public interface FurnitureFactory {
    Chair createChair();
    Sofa createSofa();
}

// =========================================================
// 4. INFRASTRUCTURE/FACTORY LAYER: Concrete Factories
// =========================================================

class ModernFurnitureFactory implements FurnitureFactory {
    @Override
    public Chair createChair() {
        return new ModernChair(); // Direct instantiation encapsulated here
    }

    @Override
    public Sofa createSofa() {
        return new ModernSofa();
    }
}

class VictorianFurnitureFactory implements FurnitureFactory {
    @Override
    public Chair createChair() {
        return new VictorianChair();
    }

    @Override
    public Sofa createSofa() {
        return new VictorianSofa();
    }
}

// =========================================================
// 5. APPLICATION LAYER: Client (The business logic consuming products)
// =========================================================

// Utility class for configuration (used in main application setup)
record FactoryConfig(String style) {}

public class FurnitureOrderService {
    private final FurnitureFactory factory; // DIP: Dependency on abstraction

    // DIP: Mandatory Constructor Injection
    public FurnitureOrderService(FurnitureFactory factory) {
        if (factory == null) {
            throw new IllegalArgumentException("Furniture Factory must not be null.");
        }
        this.factory = factory;
    }

    /**
     * Manufactures a complete, compatible set of furniture.
     * Logic relies only on abstract interfaces, ensuring Low Coupling.
     */
    public String manufactureSet() {
        // Factory guarantees compatibility within the set.
        var chair = factory.createChair(); 
        var sofa = factory.createSofa();

        if (!chair.getStyle().equals(sofa.getStyle())) {
            // This should ideally never happen if factories are implemented correctly.
            throw new IllegalStateException("Incompatible set produced by factory!");
        }

        return String.format(
            "Manufactured %s set: \n- Chair: %s\n- Sofa: %s\n", 
            chair.getStyle(), 
            chair.sitOn(), 
            sofa.lieOn()
        );
    }
}

// =========================================================
// MAIN APPLICATION ENTRY POINT (Simulation/Client Setup)
// =========================================================

class ApplicationConfigurator {
    public static void main(String[] args) {
        // 1. Read configuration (often from environment/properties)
        var config = new FactoryConfig("Modern"); 

        // 2. Select Concrete Factory based on configuration
        FurnitureFactory factory;
        if ("Modern".equals(config.style())) {
            factory = new ModernFurnitureFactory();
        } else if ("Victorian".equals(config.style())) {
            factory = new VictorianFurnitureFactory();
        } else {
            throw new IllegalArgumentException("Unknown style specified.");
        }

        // 3. Instantiate Client/Service, injecting the chosen factory
        var service = new FurnitureOrderService(factory);
        
        // 4. Execute operation (Client code is decoupled and unaware of concrete styles)
        System.out.println(service.manufactureSet());

        // --- Demo OCP (changing style dynamically without changing service logic) ---
        var victorianFactory = new VictorianFurnitureFactory();
        var victorianService = new FurnitureOrderService(victorianFactory);
        System.out.println("\n--- Switching to Victorian Style (OCP) ---");
        System.out.println(victorianService.manufactureSet());
    }
}
```

#### 3.4. Step-by-Step Instructions (How to Implement)

Implementing the Abstract Factory pattern requires clear structuring to ensure compliance with **OCP** and **DIP**.

1.  **Define Family and Variants:** Create a matrix that divides objects by **product type** (e.g., Chair, Sofa) and **variant** (e.g., Modern, Victorian).
2.  **Create Abstract Products (Interfaces):** Declare interfaces for each product type (`Chair`, `Sofa`). They should contain methods required by the client (e.g., `sitOn()`), which corresponds to the **Polymorphism** principle.
3.  **Create Concrete Products:** Implement classes for each variant (`ModernChair`, `VictorianSofa`) that implement the corresponding product interfaces.
4.  **Create Abstract Factory (Interface):** Declare a Factory interface (`FurnitureFactory`) that contains one creation method (e.g., `createChair()`) for each Abstract Product type. All methods must return Abstract Products.
5.  **Create Concrete Factories:** Implement the Abstract Factory for each Variant (`ModernFurnitureFactory`, `VictorianFurnitureFactory`). In these classes, encapsulate the logic of direct creation of concrete objects (using `new`), ensuring that all created products belong to one compatible family.
6.  **Factory Initialization:** Create initialization logic at program startup that selects the required Concrete Factory (e.g., based on configuration or system settings) and instantiates it.
7.  **Client Refactoring (DIP):** Ensure that client code (where products are needed) depends only on the Abstract Factory interface (via constructor injection) and Abstract Products. Replace all direct constructor calls (`new`) with calls to factory methods.

### 4. Consequences

#### Pros

1.  **Guaranteed Product Compatibility:** The factory ensures that products created within one Concrete Factory are always compatible.
2.  **Low Coupling:** Client code depends only on abstract interfaces of the Factory and Products (DIP), not on concrete classes. This makes it resilient to changes in implementations.
3.  **Adherence to OCP:** Easy to add new family variants (new furniture styles) without modifying existing client code, which complies with the Open/Closed Principle.
4.  **Isolation of Creation Logic (SRP):** The logic of instantiating complex product families is moved to separate factory classes, which increases the cohesion (High Cohesion) of client code.

#### Cons/Trade-offs

1.  **Increased Complexity and Code Quantity:** Implementing the pattern requires creating many new classes and interfaces, which can be over-engineering for simple systems.
2.  **Difficulty of Adding a New Product Type:** If a new **product type** (e.g., `Table`) needs to be added to an existing family, the **Abstract Factory interface** and all its Concrete Implementations must be changed. This partially violates OCP at the Factory level.
3.  **Initial Abstraction Rigidity:** The Abstract Factory interface defines a fixed set of products that can be created. If a product does not fit into this family, it cannot be created through this Factory.

---

# LLM Agent RuleSet: Abstract Factory (Creational Pattern)

## 1. Recognition & Application Triggers

### 1.1. Problem Context
- The system needs to create families of **related or interdependent products**.
- You must ensure that products within one family are always compatible (e.g., all "Modern" style furniture).
- Client code is tightly coupled to concrete classes via the `new` operator.
- Adding new product variants requires significant changes to existing code (OCP violation).

### 1.2. Triggers
- Use when there are multiple families of products.
- Use when the system should be independent of how its products are created, composed, and represented.
- Use when you want to enforce a constraint that products from the same family must be used together.

## 2. Implementation Guidelines

### 2.1. Structural Rules
1.  **Identify Families and Products**: Define the product types (e.g., `Chair`, `Sofa`) and their variants (e.g., `Modern`, `Victorian`).
2.  **Define Abstract Products**: Create interfaces for each product type. Use **Records** for simple data-carrying products.
3.  **Define Abstract Factory**: Create an interface with methods for creating each abstract product (e.g., `createChair()`, `createSofa()`).
4.  **Implement Concrete Factories**: Create a factory class for each variant. Each factory must return compatible concrete products.
5.  **Refactor Client Code**: Inject the Abstract Factory interface into the client via **Constructor Injection**. The client must only interact with abstract products.

### 2.2. Java 21 & Coding Standards
- Use `interface` for Abstract Factory and Abstract Products.
- Use `record` for DTOs or simple product attributes.
- Use `var` for local variables to improve readability.
- **Strictly avoid `null`**: Return empty products or throw domain exceptions if creation fails.

## 3. SOLID & GRASP Compliance

- **Dependency Inversion Principle (DIP)**: Client depends on `FurnitureFactory` interface, not `ModernFurnitureFactory`.
- **Open/Closed Principle (OCP)**: New variants (e.g., `CyberpunkFactory`) can be added without modifying the `FurnitureOrderService`.
- **Single Responsibility Principle (SRP)**: Factory classes encapsulate creation logic, while services focus on business logic.
- **High Cohesion**: Creation logic is centralized in factories.

## 4. Mandatory Constraints for LLM

1.  **No Field Injection**: Use exclusively Constructor Injection for the factory.
2.  **Compatibility Guarantee**: Ensure that a concrete factory *only* creates products from its family.
3.  **Runtime Configuration**: The concrete factory should be selected at the application entry point (Composition Root) based on configuration.

## 5. Structural Template (Java)

```java
// 1. Abstract Products
public interface Chair { String sitOn(); }
public interface Sofa { String lieOn(); }

// 2. Abstract Factory
public interface FurnitureFactory {
    Chair createChair();
    Sofa createSofa();
}

// 3. Concrete Factory
public class ModernFurnitureFactory implements FurnitureFactory {
    @Override public Chair createChair() { return new ModernChair(); }
    @Override public Sofa createSofa() { return new ModernSofa(); }
}

// 4. Client (DIP)
public class FurnitureOrderService {
    private final FurnitureFactory factory;

    public FurnitureOrderService(FurnitureFactory factory) {
        this.factory = Objects.requireNonNull(factory);
    }

    public void processOrder() {
        var chair = factory.createChair();
        var sofa = factory.createSofa();
        // ... business logic
    }
}
```
