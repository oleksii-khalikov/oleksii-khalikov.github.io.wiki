## Design Pattern Documentation: GRASP: Indirection

### 1. Pattern Name

**Indirection (or Mediation)**.

The Indirection pattern is a tactical means to reduce dependencies between elements by introducing a mediator (intermediary). In the context of Enterprise architecture, this name serves as a common term to describe mechanisms that separate a client from direct interaction with a provider, particularly concerning the use of interfaces (**DIP**) and architectural layers (**Layers**). The use of standardized pattern names, such as "Indirection," ensures a common language (Speaking Code) within a team, which is critically important for understanding the architect's intentions.

### 2. Problem

The problem that Indirection solves is **high coupling** between two or more system elements.

If object A (Client) calls the methods of object B (Provider) directly, object A becomes strongly dependent on the specific implementation of object B. This direct dependency leads to the following negative consequences, which we, as architects, must resolutely eliminate:

1.  **System Fragility:** Any change in the implementation of object B (e.g., changing a method signature, adding or removing dependencies) requires a change in the code of object A (the Client).
2.  **Impossibility of Reuse:** Object A cannot be easily used with another provider without modification.
3.  **Violation of OCP and DIP:** Direct dependency on concrete classes violates the Open/Closed Principle (OCP) and the Dependency Inversion Principle (DIP), as the dependency is on concrete details.

The pattern resolves **how to avoid direct coupling** between elements to minimize the impact of changes in dependent components.

### 3. Solution

The solution is to assign the responsibility for mediation between objects A and B to an **intermediate object (Mediator)**.

The intermediate object takes on the responsibility of receiving a request from the client and delegating it to the final provider. This is achieved through the use of abstractions (interfaces), such that the Client (A) interacts only with the Mediator's interface, and the Mediator delegates the work, minimizing direct coupling. This is a tactical manifestation of DIP: we depend on abstractions, not on concrete implementations.

Typical GoF patterns that use Indirection: **Decorator**, **Proxy**, **Adapter**, **Facade**, **Command**.

#### 3.1. UML Class Diagram (PlantUML)

The following diagram demonstrates how a mediator object (NotificationMediator) is used to separate a client controller (ClientController) from specific notification services (EmailServiceImpl), the dependency on which is inverted through the `NotificationService` interface.

```plantuml
@startuml
skinparam classAttributeIconSize 0

package Domain.Abstractions <<Rectangle>> {
    interface NotificationService {
        + send(event: NotificationEvent): void
    }
    record NotificationEvent {
        + recipient: String
        + message: String
    }
}

package Infrastructure.Persistence <<Database>> {
    class AuditServiceImpl implements AuditService {
        + log(event: NotificationEvent): void
    }
    class EmailServiceImpl implements NotificationService {
        + send(event: NotificationEvent): void
    }
}

package Application.Services <<Rectangle>> {
    class NotificationMediator << (F, #FF7700) Pure Fabrication >> {
        - service: NotificationService
        - auditService: AuditService
        + sendNotification(event: NotificationEvent): void
    }
    class ClientController {
        - mediator: NotificationMediator
        + handleUserAction(data: String): void
    }
}

ClientController -> NotificationMediator : uses (Indirection)
NotificationMediator --> NotificationService : delegates (DIP)
NotificationMediator --> AuditService : delegates

NotificationService <|.. EmailServiceImpl
AuditService <|.. AuditServiceImpl
@enduml
```

#### 3.2. Pseudocode

The pseudocode illustrates how the **NotificationMediator** (Mediator) receives a request, performs auxiliary logic (auditing), and then delegates the main work to the provider through an abstract interface.

```pseudocode
// A component that encapsulates auxiliary logic (Pure Fabrication)
CLASS NotificationMediator {
    PRIVATE service: NotificationService;
    PRIVATE audit: AuditService;

    // Dependency injection via constructor (DIP)
    CONSTRUCTOR(service, audit) {
        THIS.service = service;
        THIS.audit = audit;
    }

    // A method used by the client (Controller)
    PUBLIC METHOD sendNotification(event: NotificationEvent): VOID {
        // 1. Auxiliary logic (Pure Fabrication, High Cohesion)
        THIS.audit.log(event);

        IF (event.recipient IS VALID) {
            // 2. Delegation to the provider via an interface (Indirection, Low Coupling)
            THIS.service.send(event);
        } ELSE {
            THROW new DomainException("Invalid recipient");
        }
    }
}

// The client (Controller) depends only on the Mediator
CLASS ClientController {
    PRIVATE mediator: NotificationMediator;

    PUBLIC METHOD handleUserAction(data: String): VOID {
        event = new NotificationEvent(data);
        
        // Call via the Mediator (Indirection)
        THIS.mediator.sendNotification(event);
    }
}
```

#### 3.3. Code Example (Java Implementation)

```java
// --- 1. Domain/Abstraction Layer ---
package domain.abstractions;

import java.util.Optional;

public record NotificationEvent(String recipient, String message) {
    public NotificationEvent {
        // Business logic/validation for Immutability and State
        if (recipient == null || recipient.isBlank() || message == null || message.isBlank()) {
            throw new IllegalArgumentException("Notification details must not be empty.");
        }
    }
}

public interface NotificationService {
    void send(NotificationEvent event);
}

public interface AuditService {
    void log(NotificationEvent event);
}

// --- 2. Infrastructure Layer (Concrete Implementations) ---
package infrastructure;

import domain.abstractions.AuditService;
import domain.abstractions.NotificationEvent;
import domain.abstractions.NotificationService;

// Pure Fabrication for working with infrastructure (Persistence/I/O)
public class EmailServiceImpl implements NotificationService {
    @Override
    public void send(NotificationEvent event) {
        // Implementation logic for sending email (e.g., using JavaMailSender)
        System.out.printf("LOG: Sending email to %s: %s%n", event.recipient(), event.message());
    }
}

public class ConsoleAuditService implements AuditService {
    @Override
    public void log(NotificationEvent event) {
        // Separated concern: logging/auditing logic
        System.out.printf("AUDIT: Notification attempted for %s%n", event.recipient());
    }
}

// --- 3. Application/Service Layer (Indirection/Mediator) ---
package application.services;

import domain.abstractions.AuditService;
import domain.abstractions.NotificationEvent;
import domain.abstractions.NotificationService;

public class NotificationMediator {

    // DIP: Dependency on abstractions (interfaces)
    private final NotificationService service;
    private final AuditService auditService;

    // Constructor injection (DIP)
    public NotificationMediator(NotificationService service, AuditService auditService) {
        this.service = service;
        this.auditService = auditService;
    }

    public void sendNotification(NotificationEvent event) {
        // 1. Auxiliary logic of the Mediator (Indirection logic)
        this.auditService.log(event);

        // 2. Delegation of the main work (Indirection)
        this.service.send(event);
    }
}

// --- 4. Presentation Layer (Client) ---
package presentation;

import application.services.NotificationMediator;
import domain.abstractions.NotificationEvent;

public class ClientController {
    
    private final NotificationMediator mediator;

    // Constructor injection (DIP)
    public ClientController(NotificationMediator mediator) {
        this.mediator = mediator;
    }

    public void handleUserAction(String user, String content) {
        var event = new NotificationEvent(user, content);
        
        // The client does not know how the message will be sent
        // or whether it will be logged. This is hidden by the Mediator.
        this.mediator.sendNotification(event);
    }
}
```

#### 3.4. Step-by-Step Instructions (How to Implement)

Implementing Indirection through a mediator object requires the following steps to ensure **Low Coupling** and **DIP**:

1. **Identify the Point of Change and the Provider's Interface:** Identify the element that is variable or unstable (e.g., an Email service). Create a stable interface for it (`NotificationService`), which will be the contract for clients.
2. **Create the Mediator's Interface:** Declare an interface or class for the Mediator (`NotificationMediator`), which will be the single point of entry for the Client.
3. **Implement the Provider:** Create a concrete implementation (`EmailServiceImpl`) that implements the Provider's interface (`NotificationService`). This class belongs to the infrastructure layer (Persistence/I/O).
4. **Create the Mediator (Pure Fabrication):** Implement the `NotificationMediator` class as a **Pure Fabrication**, which is not part of the domain but is created for architectural purposes.
5. **Inject the Mediator's Dependencies (DIP):** In the `NotificationMediator`, use **Constructor Injection** to obtain references to all necessary abstractions (`NotificationService`, `AuditService`), ensuring that the Mediator depends on abstractions, not on concrete classes.
6. **Centralize the Mediation Logic:** In the `NotificationMediator`'s methods, place the coordination logic (e.g., calling `AuditService.log()`) and delegate the main work to the provider (`service.send()`), eliminating the direct dependency between the Client and the Provider.
7. **Configure the Client:** Ensure that the Client code (e.g., `ClientController`) depends **exclusively** on the Mediator (`NotificationMediator`), not on the final provider, thus breaking the direct coupling.

### 4. Consequences

#### Pros

1. **Low Coupling:** The pattern significantly reduces the direct dependency between the end elements. The Client (Controller) depends only on the Mediator, and the Mediator on abstractions, which minimizes the impact of changes.
2. **Support for DIP and OCP:** The introduction of interfaces (abstractions) as mediators is a direct implementation of the Dependency Inversion Principle. This ensures **OCP** (openness to extension with a new provider, closed to modification of the Client).
3. **High Cohesion:** Allows separating technical logic (auditing, context checking) into a specialized mediator class, allowing the main components to focus on their key responsibilities.
4. **Protected Variations:** The Mediator creates a stable interface around points of instability (e.g., external APIs).

#### Cons/Trade-offs

1. **Increased Structural Complexity:** The introduction of an additional layer (the Mediator and its interface) increases the total number of classes, which can complicate the initial understanding of the structure.
2. **Additional Call Level:** Every request must pass through an additional object, which creates a small overhead (though the impact is minimal in modern JVMs).
3. **Risk of "Bloated Mediator" (God Object):** There is a risk that developers will start placing all business logic in the Mediator, turning it into a God Object that violates SRP and High Cohesion. The Mediator should be concerned with **coordination**, not the main business logic.

---

# LLM Agent RuleSet: Indirection (GRASP Pattern)

## 1. Recognition & Application Triggers

### 1.1. Problem Context
- How to avoid direct coupling between two or more objects?
- How to decouple objects so that they can be easily replaced or modified?

### 1.2. Triggers
- Use when you want to avoid a direct dependency between components.
- Use when a component needs to be replaceable (e.g., using an interface).

## 2. Implementation Guidelines

### 2.1. Structural Rules
1. **Introduce Intermediary**: Create a class or interface that acts as a buffer between the two components.
2. **Depend on Abstraction**: Ensure components communicate through the intermediary rather than directly.

### 2.2. Java 21 & Coding Standards
- Use `interface` for abstractions and contracts.
- Use `record` for DTOs, Value Objects, and immutable messages.
- Use `var` for local variables where readability is preserved.
- **Strictly avoid `null`**: Use `Optional<T>` or empty collections.
- Use **Constructor Injection** exclusively; field injection is forbidden.
- Use **Switch Expressions** and **Pattern Matching** where applicable.
- Use **Text Blocks** (`"""`) for multi-line strings (SQL, etc.).

## 3. SOLID & GRASP Compliance

- Low Coupling: Indirection is a primary tool for achieving low coupling.
- Protected Variations: The intermediary protects one component from changes in another.
- Dependency Inversion Principle (DIP): Indirection via interfaces supports DIP.

## 4. Mandatory Constraints for LLM

1. **Performance**: Every layer of indirection adds a small amount of overhead.
2. **Complexity**: Too much indirection can make the code harder to follow.

## 5. Structural Template (Java)

```java
// Direct coupling (Bad)
public class OrderService {
    private final MySQLRepository repo = new MySQLRepository();
}

// Indirection (Good)
public class OrderService {
    private final Repository repo;
    public OrderService(Repository repo) { this.repo = repo; }
}
```
