## Design Pattern Documentation: GoF Behavioral: Chain of Responsibility | Chain of Command

### 1. Pattern Name

**Chain of Responsibility**. Also known as **Chain of Command** or **Transaction**.

This pattern is a behavioral pattern that allows a request to be transformed into a standalone object. The name "Chain of Responsibility" serves as a common term, allowing developers to quickly identify a mechanism where requests pass through a dynamic chain of handlers until one of them takes responsibility.

### 2. Problem

A typical problem arises when it's necessary for a request (e.g., a system event, API call) to go through a series of sequential checks or processings, but the exact sequence or specific types of processing are unknown in advance or may change dynamically.

If the processing logic (e.g., authentication, validation, caching) is implemented directly in the main class or using massive conditional operators (`if`/`switch`), this leads to:

1.  **OCP Violation (Open/Closed Principle):** Each addition of a new processing step (a new check) requires modification of the central class, making it fragile.
2.  **Low Cohesion and SRP Violation:** The central class accumulates unrelated logic, complicating its understanding and reuse.
3.  **Code Duplication (DRY Violation):** If some steps need to be reused elsewhere in the system, the processing code has to be duplicated.

The pattern solves how to avoid tight dependency between the sender of a request and all potential receivers, while maintaining the order of execution.

### 3. Solution

The CoR pattern proposes **transforming each processing or validation step into a standalone handler object**. These handlers are linked in a sequential chain via a reference to the next handler.

**Key idea:** When a handler receives a request, it decides:
1.  Whether it can handle the request.
2.  Whether the request should be passed to the next handler in the chain.

All handlers must implement a common interface (e.g., `handle(Request)`). This allows client code to work with any handler without being tied to its concrete type, and to **dynamically** change the processing chain. Thanks to this structure, the request moves along the chain until it is handled or reaches the end.

#### 3.1. UML Class Diagram (PlantUML)

The diagram displays the main roles: `Handler` (interface), `BaseHandler` (abstract implementation for delegation mechanism), and `ConcreteHandler` (specific logic).

```plantuml
@startuml
!theme toy

interface Request {
    + getContext(): String
    + isValid(): boolean
    + isAuthenticated(): boolean
}

interface Response {
    + getMessage(): String
}

interface Handler {
    + setNext(handler: Handler): Handler
    + handle(request: Request): Optional<Response>
}

abstract class BaseHandler implements Handler {
    # nextHandler: Handler
    + setNext(handler: Handler): Handler
    # handleNext(request: Request): Optional<Response>
}

class ValidationHandler extends BaseHandler {
    + handle(request: Request): Optional<Response>
}

class AuthenticationHandler extends BaseHandler {
    + handle(request: Request): Optional<Response>
}

class BusinessLogicHandler extends BaseHandler {
    + handle(request: Request): Optional<Response>
}

' Aggregation relationship: BaseHandler contains a reference to the next Handler
BaseHandler "1" o--> "0..1" Handler : nextHandler
' Usage relationship
Client .up.> Handler : initiates
@enduml
```

#### 3.2. Pseudocode

The pseudocode demonstrates the logic of a base handler, which contains a template for delegation, and an example of a concrete handler that decides whether to continue the chain.

```pseudocode
// Handler Abstraction
interface Handler is
    method setNext(handler: Handler): Handler
    method handle(request: Request): Optional<Response>

// Base Handler (delegation template)
abstract class BaseHandler implements Handler is
    protected field nextHandler: Handler

    method setNext(handler: Handler): Handler is
        this.nextHandler = handler
        return handler

    method handleNext(request: Request): Optional<Response> is
        // Pass request further down the chain
        if (this.nextHandler != null)
            return this.nextHandler.handle(request)
        else
            // End of chain: request successfully passed all handlers
            return Optional.empty()

class AuthenticationHandler extends BaseHandler is
    method handle(request: Request): Optional<Response> is
        if (!request.isAuthenticated())
            // Handler decided: request is invalid, stop the chain
            return Optional.of(new ErrorResponse("401 Unauthorized: Access Denied"))
        
        // Authentication successful, pass it on
        print("Authentication OK. Passing to the next handler.")
        return super.handleNext(request)

// Client code (chain creation)
chain = new AuthenticationHandler()
chain.setNext(new ValidationHandler())
       .setNext(new BusinessLogicHandler()) 

// Execution:
result = chain.handle(clientRequest) 
```

#### 3.3. Code Example (Java Implementation)

```java
package com.architect.chainofresponsibility.domain;

import java.util.Optional;

// --- DTOs and Value Objects (Java Records) ---

/**
 * A request carrying data for processing. 
 * Using a record ensures Immutability.
 */
public record Request(
        String username,
        boolean isAuthenticated,
        boolean isValidated) {
    
    // Internal logic that can be used by handlers
    public static Request of(String username, boolean auth, boolean validated) {
        return new Request(username, auth, validated);
    }
}

/**
 * A response that can contain an error or success message.
 */
public record Response(
        int code,
        String message) {
    // Success response
    public static Response success(String msg) {
        return new Response(200, msg);
    }
    // Error response
    public static Response failure(String msg) {
        return new Response(400, msg);
    }
}

// --- Domain Interface (Handler) ---

public interface Handler {
    /** 
     * Sets the next element in the chain. 
     * Allows dynamic chain building (Fluent Interface).
     */
    Handler setNext(Handler handler);

    /**
     * Handles the request. 
     * Returns Optional<Response> to avoid returning null.
     */
    Optional<Response> handle(Request request);
}

// --- Base Implementation (Abstract Handler) ---

public abstract class BaseHandler implements Handler { 

    // Aggregation: reference to the next handler (Low Coupling) 
    private Handler nextHandler; 

    @Override
    public Handler setNext(Handler handler) {
        // Ensures OCP: new logic is added, existing is not changed.
        this.nextHandler = handler;
        return handler;
    }

    /**
     * A template method for delegation. 
     * Used if the current handler decides to pass the request on.
     */
    protected Optional<Response> handleNext(Request request) {
        if (nextHandler != null) {
            return nextHandler.handle(request);
        }
        // If end of chain is reached without errors, processing is considered successful.
        return Optional.of(Response.success("Request processed fully."));
    }
}

// --- Concrete Handlers (SRP Compliance) ---

/**
 * Authentication handler. Its SRP: check access rights.
 */
public class AuthenticationHandler extends BaseHandler {

    @Override
    public Optional<Response> handle(Request request) {
        if (!request.isAuthenticated()) {
            // Stop the chain if authentication fails.
            System.out.println("[Auth] FAILURE: User " + request.username() + " is not authenticated.");
            return Optional.of(Response.failure("401 UNAUTHORIZED"));
        }
        System.out.println("[Auth] SUCCESS: Authenticated.");
        return handleNext(request);
    }
}

/**
 * Validation handler. Its SRP: check input data.
 */
public class ValidationHandler extends BaseHandler {

    @Override
    public Optional<Response> handle(Request request) {
        if (!request.isValidated()) {
            // Stop the chain if validation fails.
            System.out.println("[Validation] FAILURE: Data is invalid.");
            return Optional.of(Response.failure("400 BAD REQUEST: Validation failed."));
        }
        System.out.println("[Validation] SUCCESS: Data validated.");
        return handleNext(request);
    }
}

/**
 * Business logic handler (endpoint). Its SRP: execute the main action.
 */
public class BusinessLogicHandler extends BaseHandler {
    @Override
    public Optional<Response> handle(Request request) {
        // Actual business logic (e.g., saving to DB, calling a domain service)
        System.out.println("[Business] SUCCESS: Executing core logic for " + request.username());
        
        // Always return success, as this is the end of the processing chain
        return Optional.of(Response.success("Transaction Complete."));
    }
}

// --- Client / Composition Root ---

public class Application {
    public static void main(String[] args) {
        // Building the processing chain: order is critical
        Handler chain = new AuthenticationHandler();
        chain.setNext(new ValidationHandler())
             .setNext(new BusinessLogicHandler());

        // 1. Successful request (will pass the entire chain)
        var validRequest = Request.of("Archie", true, true);
        System.out.println("\n--- RUNNING VALID REQUEST ---");
        chain.handle(validRequest).ifPresent(System.out::println);

        // 2. Unauthorized request (will stop at the 1st handler)
        var unauthorizedRequest = Request.of("Guest", false, true);
        System.out.println("\n--- RUNNING UNAUTHORIZED REQUEST ---");
        chain.handle(unauthorizedRequest).ifPresent(System.out::println);
    }
}
```

#### 3.4. Step-by-Step Instructions (How to Implement)

Implementing the CoR pattern should follow these steps to ensure modularity and flexibility:

1.  **Define Handler Interface:** Create a common interface that describes a single processing method (`handle`) and a method for setting the next handler (`setNext`).
2.  **Create Abstract Base Class:** Implement a base class with logic for storing a reference to the next handler (`nextHandler`) and a unified delegation method (`handleNext`) that handles the transition to the next element.
3.  **Create Concrete Handlers:** For each type of check (e.g., `AuthenticationHandler`, `ValidationHandler`), create a separate class inheriting from `BaseHandler`. Implement focused processing logic (SRP) in it.
4.  **Define Decision Logic:** In each concrete handler, define the conditions under which the request should be stopped (handled) by the handler, and when it should be passed on via `handleNext(request)`.
5.  **Build the Chain (Client Code):** In client code or at the configuration level (Application Layer/Composition Root), create instances of handlers and link them in the required sequence using the `setNext` method.
6.  **Initiate Request:** Client code calls only the first element of the chain, and the rest of the processing happens automatically through delegation.

### 4. Consequences

#### Pros

1.  **Adherence to OCP (Open/Closed Principle):** You can add new handlers, extending functionality (open for extension), without changing the code of existing handler classes or client code (closed for modification).
2.  **Low Coupling:** Sender objects (Client) do not depend on concrete receiver object classes. They interact only with the `Handler` abstraction.
3.  **Adherence to SRP (Single Responsibility Principle):** Each handler has a single, clearly defined responsibility (e.g., only validation, only authentication), which increases cohesion.
4.  **Flexibility and Dynamic Order Change:** Ability to change the processing order or insert/remove handlers at runtime.
5.  **Logic Decomposition:** Prevents bloating of central methods with large conditional constructs (`switch`/`if-else`).

#### Cons/Trade-offs

1.  **Risk of Unhandled Requests:** If the chain is not configured properly or if no handler decides to handle the request, it may reach the end of the chain and remain unhandled.
2.  **Increased Complexity:** The pattern requires introducing several new classes and interfaces for implementation, which may be over-engineering for very simple tasks where logic is not variable.
3.  **Tracking Complexity:** The processing chain can be long and dynamically assembled, which complicates tracking the execution flow for new developers compared to a simple sequential call.

---

# LLM Agent RuleSet: Chain of Responsibility (Behavioral Pattern)

## 1. Recognition & Application Triggers

### 1.1. Problem Context
- A request needs to pass through a series of sequential checks or processings.
- The exact sequence or specific handlers are unknown in advance or change dynamically.
- Massive if/else or switch blocks for handling different request types.
- Tight coupling between sender and all potential receivers.

### 1.2. Triggers
- Use when more than one object may handle a request, and the handler isn't known a priori.
- Use when you want to issue a request to one of several objects without specifying the receiver explicitly.
- Use when the set of objects that can handle a request should be specified dynamically.

## 2. Implementation Guidelines

### 2.1. Structural Rules
1. **Define Handler Interface**: Declare a method for handling requests and optionally for setting the next handler.
2. **Create Base Handler**: Implement the boilerplate logic for linking and passing requests.
3. **Implement Concrete Handlers**: Implement specific logic. Decide whether to handle the request or pass it on.
4. **Compose the Chain**: Link handler objects together in a sequence.

### 2.2. Java 21 & Coding Standards
- Use `interface` for abstractions and contracts.
- Use `record` for DTOs, Value Objects, and immutable messages.
- Use `var` for local variables where readability is preserved.
- **Strictly avoid `null`**: Use `Optional<T>` or empty collections.
- Use **Constructor Injection** exclusively; field injection is forbidden.
- Use **Switch Expressions** and **Pattern Matching** where applicable.
- Use **Text Blocks** (`"""`) for multi-line strings (SQL, etc.).

## 3. SOLID & GRASP Compliance

- Single Responsibility Principle (SRP): Each handler focuses on a single task.
- Open/Closed Principle (OCP): New handlers can be added without modifying existing code.
- Low Coupling: Sender doesn't know who will eventually handle the request.

## 4. Mandatory Constraints for LLM

1. **Termination**: Ensure the chain either handles the request or has a clear 'end of chain' behavior.
2. **Order Dependency**: Be aware that the order of handlers in the chain can be significant.

## 5. Structural Template (Java)

```java
public interface Handler {
    void setNext(Handler next);
    void handle(Request request);
}

public abstract class BaseHandler implements Handler {
    private Handler next;
    @Override public void setNext(Handler next) { this.next = next; }
    protected void handleNext(Request request) {
        if (next != null) next.handle(request);
    }
}

public class AuthHandler extends BaseHandler {
    @Override
    public void handle(Request request) {
        if (request.isAuthenticated()) {
            handleNext(request);
        } else {
            throw new UnauthorizedException();
        }
    }
}
```
