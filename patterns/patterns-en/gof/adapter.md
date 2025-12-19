## Design Pattern Documentation: GoF Structural: Adapter | Wrapper

### 1. Pattern Name

**Adapter**. Also known as **Wrapper**.

**Purpose:** Adapter is a structural pattern that allows objects with incompatible interfaces to collaborate. 

Using the term "Adapter" in professional communication instantly identifies that a given piece of code is responsible for converting the interface or data format of one object to make it usable by another. This is critically important for ensuring a common language (Speaking Code) in a team.

### 2. Problem

A typical problem arises when it's necessary to use an existing class (Service), but its interface (method names, data types, parameter order) is incompatible with the interface expected by your client code (Client Interface).

**Why this is critical:**
1.  **Impossibility of Modification:** Often, the Service is part of an external 3rd-party library, legacy code, or has many dependencies, which makes its direct modification impossible or undesirable.
2.  **High Coupling:** If client code starts containing data conversion logic (e.g., converting XML to DTO) or hardcodes calls to incompatible methods, it becomes highly dependent on the Service's details. Any change in the Service (e.g., a change in XML format) leads to a cascade of changes in the client.
3.  **SRP Violation:** The client's business logic gets mixed with integration and data conversion logic, violating the Single Responsibility Principle (SRP).

### 3. Solution

The solution is to create a special intermediary class — the **Adapter**.

**Key idea:** The Adapter must:
1.  Inherit or implement the interface expected by the Client (Client Interface).
2.  Contain a reference to the object that needs to be adapted (Service), using composition (Object Adapter).
3.  Intercept calls from the Client via the Client Interface and translate them into calls to the Service's methods in the format and order expected by the Service.

Thus, the Adapter acts as an intermediate object (Indirection), reducing the direct dependency between the client and the incompatible service. Client code works with the Adapter through an abstract interface, without knowing the concrete implementation of the Service.

#### 3.1. UML Class Diagram (PlantUML)

We use the **Object Adapter** approach, which is based on composition.

```plantuml
@startuml
!theme toy

title "GoF Pattern: Object Adapter"

interface ClientTarget << Target Interface >> {
    + processData(request: RequestDto): ResponseDto
}

class LegacyService << Service >> {
    + processXml(xmlInput: String): String
}

class LegacyToClientAdapter << Adapter >> {
    - service: LegacyService
    + processData(request: RequestDto): ResponseDto
    -- internal logic --
    - convertToXml(request: RequestDto): String
    - convertFromXml(xmlResponse: String): ResponseDto
}

class Client << Client >> {
    - target: ClientTarget
    + performOperation()
}

Client .> ClientTarget : depends on >

LegacyToClientAdapter .up.|> ClientTarget
LegacyToClientAdapter *-down- LegacyService : wraps (composition)

note right of LegacyToClientAdapter
    Performs data format conversion
    (e.g., DTO -> XML -> DTO)
end note

@enduml
```

#### 3.2. Pseudocode

The pseudocode demonstrates the conversion logic inside the `LegacyToClientAdapter` class.

```pseudocode
// 1. Interface expected by the client
interface ClientTarget is
    method processData(request: RequestDto): ResponseDto

// 2. Class to be adapted (Service)
class LegacyService is
    method processXml(xmlInput: String): String

// 3. Adapter that implements ClientTarget and uses LegacyService
class LegacyToClientAdapter implements ClientTarget is
    private field service: LegacyService

    constructor LegacyToClientAdapter(service: LegacyService) is
        this.service = service

    method processData(request: RequestDto): ResponseDto is
        // Step 1: Convert the modern DTO request into the legacy XML format
        xmlInput = convertToXml(request)
        
        // Step 2: Call the Service
        xmlResponse = service.processXml(xmlInput)
        
        // Step 3: Convert the XML response back into the modern DTO format
        return convertFromXml(xmlResponse)

    // Private methods that perform data conversion
    method convertToXml(request: RequestDto): String is
        // ... Logic for converting DTO fields to an XML string
    
    method convertFromXml(xmlResponse: String): ResponseDto is
        // ... Logic for parsing the XML string and creating a ResponseDto
```

#### 3.3. Code Example (Java Implementation)

According to **SRP** and **GRASP: Pure Fabrication** principles, we separate the format conversion logic to avoid polluting the client's business logic with infrastructure details.

```java
package com.architect.adapter.domain;

import java.math.BigDecimal;
import java.util.Objects;
import java.util.Optional;

// 1. Value Object / DTOs (Java 21 Records)
public record ModernRequest(String transactionId, BigDecimal amount) {}
public record ModernResponse(String transactionId, Optional<String> status) {}

// 2. Client Interface (Target) - Interface expected by the Client (DIP)
public interface ModernPaymentGateway {
    ModernResponse execute(ModernRequest request);
}

// 3. Legacy Service (Adapted object)
// Imagine this is a class from a closed library
class LegacyXmlService {
    // Equivalent to complexService.processXml(xmlInput: String): String
    public String sendRequest(String xmlPayload) {
        if (xmlPayload.contains("<amount>1000")) {
            return "<response><id>TXN-123</id><status>ACCEPTED</status></response>";
        } else {
            return "<response><id>TXN-400</id><status>FAILED</status></response>";
        }
    }
}
```

```java
package com.architect.adapter.integration;

import com.architect.adapter.domain.ModernPaymentGateway;
import com.architect.adapter.domain.ModernRequest;
import com.architect.adapter.domain.ModernResponse;
import com.architect.adapter.domain.LegacyXmlService;
import java.util.Optional;

// 4. Adapter - implements ClientTarget and wraps Service
// Responsible for conversion, adhering to SRP
public class LegacyServiceAdapter implements ModernPaymentGateway {
    
    // Composition: store a reference to the Legacy Service
    private final LegacyXmlService legacyService;

    // DIP: Use constructor injection
    public LegacyServiceAdapter(LegacyXmlService legacyService) {
        this.legacyService = Objects.requireNonNull(legacyService, "Legacy service cannot be null.");
    }

    @Override
    public ModernResponse execute(ModernRequest request) {
        // Step 1: Convert ModernRequest to XML (simulation)
        var xmlPayload = convertToXml(request);
        
        // Step 2: Delegate work to the incompatible service
        var xmlResponse = legacyService.sendRequest(xmlPayload);
        
        // Step 3: Convert XML response to ModernResponse
        return convertFromXml(xmlResponse);
    }
    
    // --- Data conversion logic (SRP) ---
    
    private String convertToXml(ModernRequest request) {
        // In real life, this would be XML Marshalling (JAXB or other)
        return String.format(
            "<request><id>%s</id><amount>%s</amount></request>",
            request.transactionId(), 
            request.amount()
        );
    }
    
    private ModernResponse convertFromXml(String xmlResponse) {
        // In real life, this would be an XML Parser (DOM/SAX or other)
        
        // Very simplified parsing for demonstration
        var id = xmlResponse.substring(xmlResponse.indexOf("<id>") + 4, xmlResponse.indexOf("</id>"));
        var status = xmlResponse.substring(xmlResponse.indexOf("<status>") + 8, xmlResponse.indexOf("</status>"));

        return new ModernResponse(id, Optional.of(status));
    }
}
```

#### 3.4. Step-by-Step Instructions (How to Implement)

Sequence for implementing the Adapter pattern (Object Adapter):

1.  **Identify Incompatible Components:** Identify two incompatible classes: a useful but unchangeable **Service** (with an incompatible interface) and one or more **Client** classes that need its functionality.
2.  **Declare Client Interface (Target):** Create an interface (`ClientTarget`, or `ModernPaymentGateway`) that describes the protocol expected by your client code (your main business logic).
3.  **Create Adapter Class:** Create an `Adapter` class (`LegacyServiceAdapter`) that implements this **Client Target Interface**.
4.  **Compose Service:** Add a field in the `Adapter` class to store a reference to the **Service** object (`LegacyXmlService`). Initialize this field via the constructor, adhering to the Dependency Inversion Principle (DIP).
5.  **Implement Methods:** Implement the `ClientTarget` methods in the Adapter. Inside these methods, the Adapter should:
    *   Convert client's input data into a format understandable by the Service.
    *   Delegate the call to the Service.
    *   Convert the Service's response back into a format understandable by the Client.
6.  **Use Adapter by Client:** Configure the Client code to receive an `Adapter` instance (via injection or a factory) and interact with it exclusively through the **Client Target Interface**.

### 4. Consequences

#### Pros

1. **Low Coupling:** Client code does not have a direct dependency on the concrete implementation of the Service or its incompatible interface. The dependency is through the Client Interface, which increases flexibility.
2. **Single Responsibility Principle (SRP):** The Adapter isolates interface and data conversion logic (DTO-XML-DTO) from the main business logic of the Client.
3. **Open/Closed Principle (OCP):** You can add new types of adapters (e.g., for another Legacy Service) without changing existing client code because it works with an abstraction.
4. **Reuse:** The Service can be reused in different parts of the system or projects through different adapters, each offering the required interface.

#### Cons/Trade-offs

1. **Increased Complexity:** Introducing additional classes and interfaces (Adapter, Client Interface) increases the overall codebase and complicates initial understanding of the structure.
2. **Potential Overkill:** For very simple classes that rarely change, it's sometimes easier to make direct changes to the Service than to create a full-fledged Adapter.
3. **Additional Calls:** Every call from the Client must go through the Adapter, which performs data conversion. This adds execution overhead (though minimal on modern JVMs).

---

# LLM Agent RuleSet: Adapter (Structural Pattern)

## 1. Recognition & Application Triggers

### 1.1. Problem Context
- You need to use an existing class (Service), but its interface is incompatible with your client code.
- The Service is a 3rd-party library, legacy code, or otherwise unchangeable.
- Client code is becoming polluted with data conversion logic (e.g., XML to DTO), violating SRP.
- High coupling between client and a specific, incompatible service implementation.

### 1.2. Triggers
- Use when you want to use an existing class but its interface does not match the one you need.
- Use when you want to create a reusable class that cooperates with unrelated or unforeseen classes—that is, classes that don't necessarily have compatible interfaces.
- Use when you need to use several existing subclasses, but it's impractical to adapt their interface by subclassing every one.

## 2. Implementation Guidelines

### 2.1. Structural Rules
1. **Identify Incompatible Components**: Identify the Service (incompatible) and the Client (needs functionality).
2. **Declare Client Interface (Target)**: Define the interface that your main business logic expects.
3. **Create Adapter Class**: Implement the Target interface in a new Adapter class.
4. **Compose Service**: Inject the Service into the Adapter via Constructor Injection.
5. **Implement Delegation**: In the Adapter's methods, convert data, call the Service, and convert the results back for the Client.
6. **Refactor Client**: Ensure the Client only interacts with the Target interface.

### 2.2. Java 21 & Coding Standards
- Use `interface` for abstractions and contracts.
- Use `record` for DTOs, Value Objects, and immutable messages.
- Use `var` for local variables where readability is preserved.
- **Strictly avoid `null`**: Use `Optional<T>` or empty collections.
- Use **Constructor Injection** exclusively; field injection is forbidden.
- Use **Switch Expressions** and **Pattern Matching** where applicable.
- Use **Text Blocks** (`"""`) for multi-line strings (SQL, etc.).

## 3. SOLID & GRASP Compliance

- Single Responsibility Principle (SRP): Adapter isolates conversion logic from business logic.
- Open/Closed Principle (OCP): New adapters can be added without changing client code.
- Dependency Inversion Principle (DIP): Client depends on the Target abstraction, not the concrete Legacy Service.
- Indirection (GRASP): The Adapter provides a point of indirection between the client and the service.
- Pure Fabrication (GRASP): The Adapter is a class that does not represent a domain concept but is created to achieve low coupling.

## 4. Mandatory Constraints for LLM

1. **Composition over Inheritance**: Use the Object Adapter pattern (composition) rather than the Class Adapter pattern (inheritance).
2. **No Field Injection**: Use exclusively Constructor Injection for the Service being adapted.
3. **Encapsulation**: Keep conversion methods private within the Adapter.

## 5. Structural Template (Java)

```java
// 1. Target Interface
public interface PaymentGateway {
    PaymentResponse process(PaymentRequest request);
}

// 2. Service to be Adapted (Incompatible)
public class LegacyPaymentService {
    public String executeTransaction(String xml) { return "<res>OK</res>"; }
}

// 3. Adapter (Object Adapter)
public class PaymentAdapter implements PaymentGateway {
    private final LegacyPaymentService service;

    public PaymentAdapter(LegacyPaymentService service) {
        this.service = Objects.requireNonNull(service);
    }

    @Override
    public PaymentResponse process(PaymentRequest request) {
        var xml = convertToXml(request);
        var responseXml = service.executeTransaction(xml);
        return parseResponse(responseXml);
    }

    private String convertToXml(PaymentRequest request) { return ""; }
    private PaymentResponse parseResponse(String xml) { return new PaymentResponse(); }
}
```
