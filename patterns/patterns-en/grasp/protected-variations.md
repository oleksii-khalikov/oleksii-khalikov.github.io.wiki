## Design Pattern Documentation: GRASP: Protected Variations

### 1. Pattern Name

**Protected Variations**

This pattern is a fundamental principle of **GRASP (General Responsibility Assignment Software Patterns/Principles)**. In professional dialogue, using this term instantly indicates a strategy of isolating code from instability by creating a stable interface around predictable points of change (e.g., integrations, platforms, algorithms). Its application is a tactical implementation of the **Open/Closed Principle (OCP)** and the **Dependency Inversion Principle (DIP)**.

### 2. Problem

The problem arises when parts of a system that are predictably **unstable** (e.g., external payment APIs, different tax algorithms, or dependencies on a specific cloud platform) are called directly by highly abstract modules (e.g., the main business logic service).

If a highly abstract module has a direct dependency on a concrete, unstable component, this leads to:

1. **High Coupling:** Any update or change in the unstable component (e.g., a change in an external API's signature) requires modification of the high-level classes that depend on it.
2. **OCP Violation:** The main business logic (which should be closed for modification) becomes "open for modification" every time a new variation is added (e.g., a new payment method or a new tax calculation), which leads to system fragility.

The critical problem that the pattern solves is: **How to design objects and subsystems so that variations or instability in some elements do not have an undesirable impact on other elements of the system?**.

### 3. Solution

The key idea is to **identify points of predicted instability** and **create a stable interface (abstraction) around them**. The high-level component (the client) should have a dependency exclusively on this stable abstraction, not on its concrete implementations.

This is achieved by:

1. **Creating a stable interface:** Defining a common interface (e.g., `PaymentStrategy`) that represents a single, unchanging contract for all variations.
2. **Using Polymorphism:** Creating concrete classes (`CreditCardStrategy`, `PayPalStrategy`) that implement this interface, encapsulating the unique logic of the variation.
3. **Dependency Inversion (DIP):** The client class (`PaymentService`) receives the dependency through constructor injection, working only with the `PaymentStrategy` interface.

This ensures that adding a new variation (e.g., `AlipayStrategy`) does not require any changes to the client code, satisfying OCP.

#### 3.1. UML Class Diagram (PlantUML)

The diagram illustrates how `PaymentService` (the protected element) is isolated from specific payment mechanisms (the points of variation) using the `PaymentStrategy` interface.

```plantuml
@startuml
skinparam ClassAttributeIconSize 0
skinparam packageStyle rectangle

!define Interface interface
!define Record record
!define Class class

package "1. Application Layer (Client)" {
    Class PaymentService {
        - paymentStrategy: PaymentStrategy
        + PaymentService(strategy: PaymentStrategy)
        + handlePayment(amount: BigDecimal): PaymentResult
    }
}

package "2. Domain Layer (Abstraction)" {
    Interface PaymentStrategy << Stable Interface >> {
        + process(amount: BigDecimal): PaymentResult
    }
    Record PaymentResult << Value Object >>
    
    PaymentService "1" *-- "1" PaymentStrategy : depends on (DIP)
}

package "3. Infrastructure Layer (Instability / Variations)" {
    Class CreditCardStrategy {
        + process(amount: BigDecimal): PaymentResult
    }
    Class PayPalStrategy {
        + process(amount: BigDecimal): PaymentResult
    }
    
    CreditCardStrategy .up.|> PaymentStrategy
    PayPalStrategy .up.|> PaymentStrategy
}

note left of PaymentService
  **Protected Element**
  //Protected from changes in strategies (OCP)//
end note

note right of PaymentStrategy
  **Point of Protection**
  //Stable contract//
end note
@enduml
```

#### 3.2. Pseudocode

The pseudocode demonstrates that `PaymentService` does not contain conditional operators for selecting an algorithm but delegates execution to the polymorphic `PaymentStrategy` object.

```
CLASS PaymentService:
    // Dependency is injected via the constructor (DIP)
    FIELD strategy: PaymentStrategy 
    
    METHOD handlePayment(amount: BigDecimal): PaymentResult
        // 1. Core Logic (Validation)
        IF amount < 0 THEN
            THROW NewDomainException("Amount is negative")
        END IF
        
        // 2. Delegation: Call on the stable interface
        result = this.strategy.process(amount)
        
        // 3. Return the result
        RETURN result
    END METHOD
END CLASS

INTERFACE PaymentStrategy:
    // Common interface for all variations
    METHOD process(amount: BigDecimal): PaymentResult
END INTERFACE
```

#### 3.3. Code Example (Java Implementation)

```java
import java.math.BigDecimal;

// 1. Domain Layer (Abstraction & Value Objects)

public record PaymentResult(String status, String transactionId) {
    public boolean isSuccessful() {
        return "SUCCESS".equals(status);
    }
}

public interface PaymentStrategy {
    PaymentResult process(BigDecimal amount);
}

// 2. Infrastructure Layer (Variations)

public class CreditCardStrategy implements PaymentStrategy {
    @Override
    public PaymentResult process(BigDecimal amount) {
        // Logic specific to the external Credit Card API (point of instability)
        System.out.printf("Processing Credit Card payment for: %.2f%n", amount);
        // Encapsulation of complexity
        return new PaymentResult("SUCCESS", "CC_" + System.currentTimeMillis());
    }
}

public class PayPalStrategy implements PaymentStrategy {
    @Override
    public PaymentResult process(BigDecimal amount) {
        // Logic specific to the PayPal API
        if (amount.compareTo(new BigDecimal("1000")) > 0) {
            return new PaymentResult("DECLINED", "MAX_LIMIT");
        }
        System.out.printf("Processing PayPal payment for: %.2f%n", amount);
        return new PaymentResult("SUCCESS", "PP_" + System.currentTimeMillis());
    }
}

// 3. Application Layer (Protected Element / Client)

public class PaymentService {
    // Rigid dependency (DIP) only on the abstraction, not on a concrete class
    private final PaymentStrategy paymentStrategy; 

    // Constructor Injection (DIP Mandatory)
    public PaymentService(PaymentStrategy paymentStrategy) {
        this.paymentStrategy = paymentStrategy;
    }

    // The method remains STABLE (OCP), regardless of the addition of new strategies
    public PaymentResult handlePayment(BigDecimal amount) {
        if (amount.compareTo(BigDecimal.ZERO) < 0) {
            throw new IllegalArgumentException("Amount cannot be negative.");
        }
        
        // Delegation to the stable PaymentStrategy interface
        return paymentStrategy.process(amount); 
    }
    
    // Example of use in client code:
    public static void main(String[] args) {
        // The client chooses a concrete strategy
        PaymentService creditCardService = new PaymentService(new CreditCardStrategy());
        System.out.println(creditCardService.handlePayment(new BigDecimal("50.00")));
        
        PaymentService paypalService = new PaymentService(new PayPalStrategy());
        System.out.println(paypalService.handlePayment(new BigDecimal("1500.00"))); // Declined due to internal logic
    }
}
```

#### 3.4. Step-by-Step Instructions (How to Implement)

To successfully implement the Protected Variations pattern using Strategy as a tactical tool, the following steps should be taken:

1. **Identify the Variation:** Clearly define the part of the system that is unstable or prone to frequent changes (e.g., the logic for calling different external APIs).
2. **Create an Abstraction Interface (Strategy Interface):** Declare a stable interface (e.g., `PaymentStrategy`) that declares a single contract required by the client.
3. **Implement Concrete Variations:** Create separate classes for each possible variation (e.g., `CreditCardStrategy`, `PayPalStrategy`) that implement this interface, encapsulating unique low-level logic.
4. **Create a Protected Client (Context):** Create a class that is a client (e.g., `PaymentService`) and contains the main, stable business logic.
5. **Implement Dependencies (DIP):** In the client class, use **Constructor Injection** to receive the `PaymentStrategy` dependency. This ensures that the client depends on the abstraction, not on a concrete implementation.
6. **Delegate:** In the client code, replace all conditional operators (if/switch) that previously checked the type or selected the algorithm with a direct polymorphic call to a method through the abstraction object (`strategy.process(amount)`).

### 4. Consequences

#### Pros

1. **Resilience to Change (OCP):** The main business logic (`PaymentService`) does not require modification when new variations are added (new payment systems), as it depends on a stable interface. The code is open for extension but closed for modification.
2. **Low Coupling:** Modules depend on abstractions (interfaces), not on concrete classes, which significantly increases system flexibility and simplifies refactoring.
3. **Separation of Responsibilities (SRP/High Cohesion):** High-level logic is separated from low-level platform details. Classes that implement concrete mechanisms (strategies) are focused on their narrow tasks.
4. **Simplified Testing:** Thanks to a stable interface, dependencies can be easily replaced with mocks or stubs in unit tests, isolating the testing of business logic from infrastructure calls.

#### Cons/Trade-offs

1. **Increased Structural Complexity:** The introduction of additional interfaces, abstract classes, and concrete implementations increases the total number of artifacts. For very simple, static tasks, this can be **over-engineering**.
2. **Rigidity of the Abstraction:** If the interface that protects the system itself needs to be changed (e.g., adding a mandatory parameter to `process`), all its concrete implementations will have to be modified, which partially violates OCP at this level. Therefore, abstractions should be as stable as possible.
3. **Additional Level of Indirection:** Each call passes through an additional object (the strategy), which slightly complicates tracing the execution flow.

---

# LLM Agent RuleSet: Protected Variations (GRASP Pattern)

## 1. Recognition & Application Triggers

### 1.1. Problem Context
- How to design objects and systems so that variations or instability in these elements do not have an undesirable impact on other elements?

### 1.2. Triggers
- Use when you identify a point of instability or variation in your system.
- Use to protect stable parts of the system from changing parts.

## 2. Implementation Guidelines

### 2.1. Structural Rules
1. **Identify Points of Variation**: Find parts of the code that are likely to change.
2. **Wrap in an Interface**: Create a stable interface around the unstable part.
3. **Use Indirection**: Ensure clients use the stable interface.

### 2.2. Java 21 & Coding Standards
- Use `interface` for abstractions and contracts.
- Use `record` for DTOs, Value Objects, and immutable messages.
- Use `var` for local variables where readability is preserved.
- **Strictly avoid `null`**: Use `Optional<T>` or empty collections.
- Use **Constructor Injection** exclusively; field injection is forbidden.
- Use **Switch Expressions** and **Pattern Matching** where applicable.
- Use **Text Blocks** (`"""`) for multi-line strings (SQL, etc.).

## 3. SOLID & GRASP Compliance

- Open/Closed Principle (OCP): Protecting variations is the goal of OCP.
- Low Coupling: Isolating changes reduces coupling.
- Dependency Inversion Principle (DIP): Stable interfaces are at the heart of DIP.

## 4. Mandatory Constraints for LLM

1. **Over-engineering**: Don't protect against variations that are unlikely to happen.

## 5. Structural Template (Java)

```java
// Stable interface protects against variations in external systems
public interface ExternalService { void sync(); }

public class LegacyExternalService implements ExternalService { ... }
public class NewExternalService implements ExternalService { ... }
```
