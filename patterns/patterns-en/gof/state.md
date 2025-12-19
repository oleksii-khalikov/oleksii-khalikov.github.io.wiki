## Design Pattern Documentation: GoF Behavioral: State | Finite-State Machine

### 1. Pattern Name

**State**. Also known as **Finite-State Machine, FSM**.

The State pattern belongs to behavioral design patterns and allows an object to change its behavior when its internal state changes, so that to an external observer it appears as if the object has changed its class. Using the name "State" in professional dialogue instantly communicates an architectural decision based on polymorphic dispatch of behavior, dependent on context.

### 2. Problem

A typical, recurring problem solved by the State pattern arises when an object has a finite number of states, and its behavior differs significantly in each of them.

**Problem:** How to manage state-dependent logic and transitions between states, while avoiding violation of the **Open/Closed Principle (OCP)**.

If state-dependent logic is placed directly in the Context class (e.g., `Document` or `Order`), this leads to:

1.  **Massive Conditionals:** Each method that has different logic for different states turns into a huge `switch` or `if/else` block that checks the value of an internal state field.
2.  **Fragility and OCP Violation:** Any addition of a new state or change in a transition rule requires modification of code in *all* methods containing conditional operators. This complicates system extension and leads to "Shotgun Surgery," where one change needs to be made in dozens of places.
3.  **Low Cohesion and SRP Violation:** The Context class takes on too many responsibilities: managing main business logic, storing data, and, at the same time, managing all possible state transitions, which leads to a "God Object".

### 3. Solution

The State pattern proposes **extracting logic specific to each state into a separate polymorphic object**.

**Key idea:** The Context (e.g., `DocumentContext`) contains a reference to an object representing its current state (of type `DocumentState`), and delegates to it the execution of all operations that depend on the state. Instead of the Context itself deciding which logic to execute, it simply calls a polymorphic method of the state.

*   **State Transition:** Transitioning to another state is done by replacing the `State` object within the Context. These transitions can be initiated by the `ConcreteState` objects themselves, as they contain the logic that determines whether a transition is permissible.

This architectural solution is a direct implementation of **GRASP: Protected Variations** and **Polymorphism**, allowing client code (the Context) to work with a stable interface, protecting it from frequent changes in state logic.

#### 3.1. UML Class Diagram (PlantUML)

The diagram shows the structure of the State pattern, where the Context delegates operations to an object that implements the `DocumentState` interface.

```plantuml
@startuml
!theme toy
skinparam classAttributeIconSize 0

interface DocumentState {
  + publish(document: DocumentContext) : void
  + review(document: DocumentContext) : void
}

class DocumentContext <<Context>> {
  - state: DocumentState
  - isAdmin: boolean
  
  + DocumentContext(isAdmin: boolean, content: String)
  + changeState(newState: DocumentState) : void
  + publish() : void
  + review() : void
  + isAdmin() : boolean
}

class DraftState <<Concrete State>> {
  + publish(document: DocumentContext) : void
  + review(document: DocumentContext) : void
}

class InModerationState <<Concrete State>> {
  + publish(document: DocumentContext) : void
  + review(document: DocumentContext) : void
}

class PublishedState <<Concrete State>> {
  + publish(document: DocumentContext) : void
  + review(document: DocumentContext) : void
}

DocumentContext "1" *-- "1" DocumentState : current State
' DIP: Context depends on abstraction
DocumentState <|.. DraftState
DocumentState <|.. InModerationState
DocumentState <|.. PublishedState

' Association (transition) between states
DraftState .> InModerationState : transition
InModerationState .> PublishedState : transition
InModerationState .> DraftState : transition (revert) 
@enduml
```

#### 3.2. Pseudocode

The pseudocode demonstrates delegation in the Context and transition logic in a Concrete State.

```pseudocode
// 1. State Interface
interface DocumentState is
    method publish(document: DocumentContext)
    method review(document: DocumentContext)

// 2. Context (DocumentContext)
class DocumentContext is
    private field state: DocumentState
    private field isAdmin: boolean

    constructor DocumentContext(isAdmin, content) is
        this.isAdmin = isAdmin
        this.state = new DraftState()
        
    method changeState(newState: DocumentState) is
        // Logic for Context: simply replace the object
        this.state = newState
        
    // Delegation: No conditional checks in Context
    method publish() is
        this.state.publish(this)
        
// 3. Concrete State (InModerationState)
class InModerationState implements DocumentState is
    method publish(document: DocumentContext) is
        // Logic: State knows how to perform an operation and change the Context (if needed)
        if (document.isAdmin()) then
            // Initiate transition
            document.changeState(new PublishedState())
        else
            print("Access denied.")
```

#### 3.3. Code Example (Java Implementation)

The `DocumentContext` context delegates execution to a polymorphic `DocumentState` object.

```java
package com.architect.domain.document;

import java.util.Objects;

// 1. State Interface
// All state-dependent operations are declared here.
interface DocumentState {
    void publish(DocumentContext document);
    void review(DocumentContext document);
}

// 2. Context
// Embodies the Protected Variations principle: protected from changes in state logic.
final class DocumentContext {
    private DocumentState state;
    private final boolean isAdmin;
    private final String content;

    // DIP: Dependency on abstraction (DocumentState)
    public DocumentContext(boolean isAdmin, String content) {
        this.isAdmin = isAdmin;
        this.content = Objects.requireNonNull(content, "Content cannot be null");
        // Initial state is initialized (Creator, Pure Fabrication)
        this.state = new DraftState();
        System.out.println("Document initialized in DraftState.");
    }

    // State change method (used by State objects)
    public void changeState(DocumentState newState) {
        System.out.printf("STATE TRANSITION: %s -> %s\n", 
                          this.state.getClass().getSimpleName(), 
                          newState.getClass().getSimpleName());
        this.state = newState;
    }
    
    // Public interface - delegates work to the current state.
    public void publish() {
        state.publish(this);
    }

    public void review() {
        state.review(this);
    }

    // Getter for state logic (Information Expert)
    public boolean isAdmin() {
        return isAdmin;
    }
    
    public DocumentState getCurrentState() {
        return state;
    }
}

// 3. Concrete States
// Each class is responsible for its own narrow logic (SRP, High Cohesion)

final class DraftState implements DocumentState {
    @Override
    public void publish(DocumentContext document) {
        System.out.println("DraftState: Document submitted for moderation.");
        // Initiate transition
        document.changeState(new InModerationState());
    }

    @Override
    public void review(DocumentContext document) {
        // Logic specific to this state
        System.out.println("DraftState: Review is only available from Moderation. Current state remains.");
    }
}

final class InModerationState implements DocumentState {
    @Override
    public void publish(DocumentContext document) {
        // Transition logic with role check (Information Expert)
        if (document.isAdmin()) {
            System.out.println("InModerationState: Admin approval received. Publishing.");
            document.changeState(new PublishedState());
        } else {
            System.out.println("InModerationState: Publication requires administrator privileges.");
        }
    }

    @Override
    public void review(DocumentContext document) {
        // Logic for reverting to a previous state
        System.out.println("InModerationState: Reverting to Draft for content fixes.");
        document.changeState(new DraftState());
    }
}

final class PublishedState implements DocumentState {
    @Override
    public void publish(DocumentContext document) {
        // Behavior: ignore, as it's a final state
        System.out.println("PublishedState: Already published. No action taken.");
    }

    @Override
    public void review(DocumentContext document) {
        System.out.println("PublishedState: Cannot review public content.");
    }
}
```

#### 3.4. Step-by-Step Instructions (How to Implement)

1.  **Define Context:** Choose the class that will manage the state (e.g., `DocumentContext`). It must have a `state` field of the `State` interface type.
2.  **Declare State Interface:** Create a `State` interface (`DocumentState`) that declares all operations whose behavior depends on the state (e.g., `publish(Context)`, `review(Context)`).
3.  **Create Concrete States:** For each state (e.g., Draft, Moderation, Published), create a class that implements the `State` interface.
4.  **Extract Logic:** Move logic specific to each state (which was previously in `if/switch` blocks) to the corresponding methods in the `ConcreteState` classes.
5.  **Set Up Back-reference (Context Access):** Each state method accepts a Context object as an argument. This allows state logic to get data (e.g., `isAdmin()` for checking rights) and call the `context.changeState(newState)` method to initiate a transition.
6.  **Delegate in Context:** In the Context class, all public methods (e.g., `publish()`) should simply delegate the call to the current state object, without any conditional checks: `state.publish(this)`.
7.  **Initialization:** At the Context initialization stage, assign it an initial concrete state (e.g., `new DraftState()`).

### 4. Consequences

#### Pros

1.  **Adherence to OCP (Open/Closed Principle):** Adding new states (e.g., `ArchivedState`) requires only creating a new class, without changing the Context's code or existing states. This ensures openness for extension and closure for modification.
2.  **Adherence to SRP:** Each State class is focused solely on logic specific to its state, which increases cohesion (High Cohesion) and simplifies understanding.
3.  **Elimination of Conditionals:** Complex and cumbersome `switch` or `if/else` blocks are eliminated, replaced by clean polymorphic calls, which simplifies the code.
4.  **Resilience to Change (Protected Variations):** The Context depends on a stable `State` interface, protecting the main business logic from frequent changes in state management logic.

#### Cons/Trade-offs

1.  **Increased Number of Classes:** Even for simple logic, the pattern requires creating at least three classes (interface + two concrete states), which can seem excessive (over-engineering) for small, rarely changing systems.
2.  **Transition Complexity:** The logic of transitions between states is moved to separate classes, which can make it harder to trace transition logic (compared to a single centralized `switch`).
3.  **Over-engineering Risk:** If the pattern is applied where logic does not change often, it leads to unnecessary work creating additional abstractions.
4.  **Temporary Coupling Increase (State-to-State):** `ConcreteState` objects often know about other `ConcreteState`s to initiate transitions, which creates a link between them, although this is considered acceptable for an FSM.

---

# LLM Agent RuleSet: State (Behavioral Pattern)

## 1. Recognition & Application Triggers

### 1.1. Problem Context
- An object's behavior depends on its state, and it must change its behavior at run-time depending on that state.
- Operations have large, multipart conditional statements that depend on the object's state.

### 1.2. Triggers
- Use when an object's behavior depends on its state, and it must change its behavior at run-time depending on that state.
- Use when operations have large, multipart conditional statements that depend on the object's state.

## 2. Implementation Guidelines

### 2.1. Structural Rules
1. **Define State Interface**: Declares methods for state-specific behaviors.
2. **Implement Concrete States**: Each class implements behavior associated with a specific state of the Context.
3. **Define Context Class**: Maintains an instance of a Concrete State subclass that defines the current state.
4. **State Transition**: Transitions can be handled either in the Context or in the Concrete State classes.

### 2.2. Java 21 & Coding Standards
- Use `interface` for abstractions and contracts.
- Use `record` for DTOs, Value Objects, and immutable messages.
- Use `var` for local variables where readability is preserved.
- **Strictly avoid `null`**: Use `Optional<T>` or empty collections.
- Use **Constructor Injection** exclusively; field injection is forbidden.
- Use **Switch Expressions** and **Pattern Matching** where applicable.
- Use **Text Blocks** (`"""`) for multi-line strings (SQL, etc.).

## 3. SOLID & GRASP Compliance

- Single Responsibility Principle (SRP): Organize logic related to particular states into separate classes.
- Open/Closed Principle (OCP): Introduce new states without changing existing state classes or the context.
- Polymorphism: Behavior changes based on the concrete state object.

## 4. Mandatory Constraints for LLM

1. **State sharing**: If states have no instance variables, they can be shared (Flyweight).
2. **Complex transitions**: Managing many transitions between states can become complicated.

## 5. Structural Template (Java)

```java
public abstract class State {
    protected AudioPlayer player;
    public State(AudioPlayer player) { this.player = player; }
    public abstract void clickLock();
    public abstract void clickPlay();
}

public class LockedState extends State {
    public LockedState(AudioPlayer player) { super(player); }
    @Override public void clickLock() { player.changeState(new ReadyState(player)); }
    @Override public void clickPlay() { /* do nothing */ }
}
```
