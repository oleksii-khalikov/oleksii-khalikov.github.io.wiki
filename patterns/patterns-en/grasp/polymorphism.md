## Design Pattern Documentation: GRASP: Polymorphism

### 1. Pattern Name

**Polymorphism**

The Polymorphism pattern is an evaluative GRASP principle that defines how to handle related but variable elements based on their type. It is one of the three main principles of OOP, along with encapsulation and inheritance.

Using the term **"Polymorphism"** in a professional dialogue instantly communicates the architectural intent: to eliminate explicit branching of logic (`if/else` or `switch`) and replace it with a clean polymorphic call, which significantly improves code readability and supports OCP. In fact, every Enterprise pattern used in the course is implemented through polymorphic behavior.

### 2. Problem

**Problem:** How to handle alternative behaviors that depend on the type of an object, and how to create pluggable software components.

This problem arises when a system requires a certain operation (e.g., price calculation, applying a commission, data processing), but the logic for its execution varies significantly depending on the specific type of data or an external condition (e.g., customer type, product type, country of taxation).

A traditional procedural approach that relies on explicit branching — massive `if/else` or `switch` constructs — leads to critical architectural violations:

1. **Violation of OCP (Open/Closed Principle):** When a new type or behavior variant is added (e.g., a new tax rule), the central method containing the `switch` has to be modified. The code becomes fragile and closed for extension.
2. **Low Reusability (DRY):** The logic for type checking and handling is duplicated in different parts of the system, which complicates maintenance.
3. **Violation of Information Expert (GRASP):** The processing logic (e.g., calculating the area of a shape) is moved to an external service instead of being located in the object that owns the data (`Shape`), causing "service bloat."

### 3. Solution

**Key Idea:** Assign the responsibility for defining a variation of behavior to the type (class) for which this variation occurs, using polymorphic operations.

Instead of an external class (the Client) checking the type and deciding which procedure to call, the Client interacts with an abstraction (an interface). The receiving object, thanks to the late binding mechanism, executes its unique implementation. This is achieved using the **Strategy Pattern**, which allows encapsulating each variable algorithm in a separate class and making these classes interchangeable.

**Conceptual Foundation:** The client (e.g., `PricingService`) depends on an interface (`TaxCalculationStrategy`), not on concrete implementations (e.g., `DomesticTaxStrategy` or `InternationalTaxStrategy`).

#### 3.1. UML Class Diagram (PlantUML)

The diagram demonstrates how the Strategy pattern, implemented through Polymorphism, eliminates the need for conditional branching of tax logic in `PricingService`.

```puml
@startuml
!pragma layout smetana
hide circle

interface TaxCalculationStrategy {
    + BigDecimal calculateTax(BigDecimal price)
}

class PricingService {
    - TaxCalculationStrategy strategy
    + PricingService(strategy: TaxCalculationStrategy)
    + calculateFinalPrice(price: BigDecimal): TaxedItem
}

class DomesticTaxStrategy {
    + BigDecimal calculateTax(BigDecimal price)
}

class InternationalTaxStrategy {
    + BigDecimal calculateTax(BigDecimal price)
}

record TaxedItem {
    + BigDecimal price()
    + BigDecimal taxAmount()
    + BigDecimal finalPrice()
}

' Connections
' 1. Implementation: Concrete strategies implement the interface
DomesticTaxStrategy <|.. TaxCalculationStrategy
InternationalTaxStrategy <|.. TaxCalculationStrategy

' 2. Composition/Aggregation: The service (Context) contains a reference to the Strategy (DIP)
PricingService *-- TaxCalculationStrategy : uses >

' 3. Dependency: Result
PricingService .right.> TaxedItem : creates >

' Comments
note top of TaxCalculationStrategy: Stable Interface (DIP, Protected Variations)
note right of PricingService: Context (GRASP: Controller/Service Layer)\nDelegates variable behavior to Strategy

@enduml
```

#### 3.2. Pseudocode

The pseudocode illustrates how `PricingService` delegates the execution of a variable tax calculation algorithm to an injected `Strategy` object, using the polymorphic method `calculateTax`.

```
// Context (PricingService)
class PricingService
    private Strategy: TaxCalculationStrategy // Dependency via interface

    method calculateFinalPrice(basePrice: BigDecimal): TaxedItem
        // No if/else or switch, only a polymorphic call
        tax = Strategy.calculateTax(basePrice)
        finalPrice = basePrice + tax
        return new TaxedItem(basePrice, tax, finalPrice)
    end method
end class

// Strategy (TaxCalculationStrategy)
interface TaxCalculationStrategy
    method calculateTax(price: BigDecimal): BigDecimal
end interface

// Concrete Implementation (DomesticTaxStrategy)
class DomesticTaxStrategy implements TaxCalculationStrategy
    method calculateTax(price: BigDecimal): BigDecimal
        return price * 0.20 // 20%
    end method
end class
```

#### 3.3. Code Example (Java Implementation)

```java
import java.math.BigDecimal;
import java.util.Objects;

// 1. Domain/Abstraction Layer (DIP & OCP)
// Abstraction for polymorphic behavior
public interface TaxCalculationStrategy {
    BigDecimal calculateTax(BigDecimal price);
}

// Value Object (Java 21 Record for Immutability)
public record TaxedItem(
        BigDecimal price,
        BigDecimal taxAmount,
        BigDecimal finalPrice
) {
    public TaxedItem {
        Objects.requireNonNull(price);
        Objects.requireNonNull(taxAmount);
        Objects.requireNonNull(finalPrice);
    }
}

// 2. Concrete Strategy Implementations
public class DomesticTaxStrategy implements TaxCalculationStrategy {
    private static final BigDecimal DOMESTIC_RATE = new BigDecimal("0.20"); // 20%

    @Override
    public BigDecimal calculateTax(BigDecimal price) {
        // Logic specific to this type (Information Expert)
        return price.multiply(DOMESTIC_RATE);
    }
}

public class InternationalTaxStrategy implements TaxCalculationStrategy {
    private static final BigDecimal INTERNATIONAL_RATE = new BigDecimal("0.05"); // 5%

    @Override
    public BigDecimal calculateTax(BigDecimal price) {
        return price.multiply(INTERNATIONAL_RATE);
    }
}

// 3. Application/Service Layer (Context/Controller)
// Depends on the abstraction (TaxCalculationStrategy)
public class PricingService {
    private final TaxCalculationStrategy strategy; // DIP: Constructor injection

    // Constructor injection is a mandatory requirement of DIP
    public PricingService(TaxCalculationStrategy strategy) {
        this.strategy = strategy;
    }

    // A method that delegates variable behavior
    public TaxedItem calculateFinalPrice(BigDecimal basePrice) {
        // No 'if/else' or 'switch'
        var tax = strategy.calculateTax(basePrice);
        var finalPrice = basePrice.add(tax);

        return new TaxedItem(basePrice, tax, finalPrice);
    }
}
```

#### 3.4. Step-by-Step Instructions (How to Implement)

1. **Define the Interface (Abstraction):** Create a common interface (e.g., `TaxCalculationStrategy`) that declares a single polymorphic method (e.g., `calculateTax()`). This interface should be as stable as possible (Protected Variations).
2. **Create Concrete Strategy Classes:** For each behavior variant (e.g., `DomesticTaxStrategy`, `InternationalTaxStrategy`), create a separate class that implements the Strategy interface. In these classes, encapsulate the logic specific to that type (Information Expert).
3. **Define the Context (Client):** Define the class that will use the variable algorithm (e.g., `PricingService`). This class is the Context; it depends on the Strategy abstraction.
4. **Implement DIP:** Use **Constructor Injection** to pass the Strategy object into the Context. This ensures that the Context depends only on the interface, not on a concrete implementation (Low Coupling).
5. **Delegate Execution:** Replace all conditional blocks (`if/else` or `switch`) in the Context with a direct call to the polymorphic method through the Strategy object (`strategy.calculateTax(...)`).
6. **Object Management:** At the Composition Root level (usually in the Application Layer), create and select the required concrete Strategy, and then inject it into the Context.

### 4. Consequences

#### Pros

1. **Resilience to Change (OCP):** The ability to add new behavior variants (new tax strategies) without modifying existing client code (`PricingService`). The code is open for extension but closed for modification.
2. **Low Coupling:** The client code depends only on the Strategy abstraction, not on its concrete classes, which increases modularity and reusability.
3. **High Cohesion:** The logic that changes depending on the type (algorithm) is encapsulated in the type itself (the Strategy class), in accordance with the Information Expert principle.
4. **Elimination of Conditional Expressions:** Replacing cumbersome `if/else` or `switch` statements with a clean polymorphic call significantly improves readability.

#### Cons/Trade-offs

1. **Increased Structural Complexity:** Implementing a hierarchy of Strategies and an interface requires creating more classes, which may seem like over-engineering for very simple, rarely changing tasks.
2. **Need for Flexible Initialization:** The client code (or an IoC container) must have logic to select and instantiate the correct Strategy object, which shifts the responsibility for choosing the algorithm to the Context.
3. **Dependency on Inheritance/Implementation:** The pattern requires creating a hierarchy that, if incorrectly designed, can lead to a violation of the Liskov Substitution Principle (LSP).

---

# LLM Agent RuleSet: Polymorphism (GRASP Pattern)

## 1. Recognition & Application Triggers

### 1.1. Problem Context
- How to handle related but varying behaviors based on type?
- Massive switch or if/else blocks based on object type.

### 1.2. Triggers
- Use when behavior varies by type.
- Use to replace conditional logic with polymorphic method calls.

## 2. Implementation Guidelines

### 2.1. Structural Rules
1. **Define Common Interface**: Create an interface for the varying behavior.
2. **Implement Concrete Variants**: Create a class for each behavior variant.
3. **Invoke Polymorphically**: Call the method on the interface, allowing the runtime to select the correct implementation.

### 2.2. Java 21 & Coding Standards
- Use `interface` for abstractions and contracts.
- Use `record` for DTOs, Value Objects, and immutable messages.
- Use `var` for local variables where readability is preserved.
- **Strictly avoid `null`**: Use `Optional<T>` or empty collections.
- Use **Constructor Injection** exclusively; field injection is forbidden.
- Use **Switch Expressions** and **Pattern Matching** where applicable.
- Use **Text Blocks** (`"""`) for multi-line strings (SQL, etc.).

## 3. SOLID & GRASP Compliance

- Open/Closed Principle (OCP): New variants can be added without modifying existing code.
- Indirection: Polymorphism via interfaces provides indirection.

## 4. Mandatory Constraints for LLM

1. **Inheritance depth**: Prefer shallow hierarchies.

## 5. Structural Template (Java)

```java
public interface TaxCalculator { BigDecimal calculate(Order o); }
public class VATCalculator implements TaxCalculator { ... }
public class USATaxCalculator implements TaxCalculator { ... }

public class Order {
    public void applyTax(TaxCalculator calculator) {
        this.tax = calculator.calculate(this);
    }
}
```
