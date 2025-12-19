## Design Pattern Documentation: GoF Behavioral: Mediator | Controller

### 1. Pattern Name

**Mediator**. Also known as **Intermediary** or **Controller**.

The Mediator pattern is a common language for describing a mechanism that eliminates direct dependencies between interacting objects (Components), forcing them to communicate only through a single mediator object. This is a tactical application of the **Indirection (GRASP)** principle, which makes the architecture understandable and flexible.

### 2. Problem

A typical and recurring problem solved by the Mediator pattern is the emergence of **Chaotic Dependencies (High Coupling)** between many Components (objects) of a system.

**Essence of the problem:**
In complex subsystems, such as user interface forms, elements often need to react to each other's actions (e.g., clicking the "Submit" button requires validation of all fields). If this logic is implemented directly in the Components' code:

1.  **Low Reusability:** A class becomes tightly coupled with dozens of other colleague classes. For example, a checkbox cannot be used in another form because it has a direct dependency on a text field in the current dialog.
2.  **Maintenance Complexity (Shotgun Surgery):** Changes in the interaction between two Components require modification of code in both classes and, possibly, in all others that use them.
3.  **Violation of SRP and Low Cohesion:** Logic that should concern *coordination* is smeared across Component classes, violating the Single Responsibility Principle (SRP) and reducing their cohesion.

### 3. Solution

The **key idea** is to extract the complex network of interconnections between objects into a separate **Mediator** class. Components stop direct communication with each other and only address the Mediator.

**Mechanism:**

1.  **Components** contain a reference to the Mediator interface (via aggregation).
2.  When an important event occurs in a Component (e.g., a button press), it calls the `notify(sender, event)` method on its Mediator. The Component does not know who will receive this request or how it will be processed.
3.  The **Mediator** receives the notification, identifies the sender and the event.
4.  The **Mediator** executes coordination logic, calling the appropriate methods of other Components to ensure a sequence of actions.

Thus, instead of having chaotic "many-to-many" relationships between Components, they have only a "many-to-one" dependency (on the Mediator), ensuring **Low Coupling**. The Mediator often acts as a **Pure Fabrication**, created for architectural control.

#### 3.1. UML Class Diagram (PlantUML)

The diagram displays the main roles of the pattern: `Mediator` (interface), `Component` (base class containing a reference to the Mediator), and their concrete implementations.

```plantuml
@startuml
!theme plain
title GoF: Mediator Pattern Structure

interface Mediator << (I,#CCCCFF) Mediator >> {
  + notify(sender: Component, event: String)
}

abstract class Component << (A,#LightBlue) Abstract >> {
  # mediator: Mediator
  + Component(mediator: Mediator)
}

class ConcreteMediator implements Mediator {
  - componentA: ConcreteComponentA
  - componentB: ConcreteComponentB
  + ConcreteMediator(a: ComponentA, b: ComponentB)
  + notify(sender: Component, event: String) : void
}

class ConcreteComponentA extends Component {
  + requestChange() : void
  + updateStatus(status: String) : void
}

class ConcreteComponentB extends Component {
  + doBusinessLogic() : void
}

' Relations
Mediator <|.. ConcreteMediator : << implements >>
Component <|-- ConcreteComponentA
Component <|-- ConcreteComponentB

' Aggregation in Mediator (it manages components)
ConcreteMediator "1" *-- "1" ConcreteComponentA : manages
ConcreteMediator "1" *-- "1" ConcreteComponentB : manages

' Dependency: Components rely on Mediator interface
Component -up-> Mediator : uses (DIP)

@enduml
```

#### 3.2. Pseudocode

The pseudocode illustrates how a Concrete Component (`ConcreteComponentA`) initiates an action, and `ConcreteMediator` coordinates the execution of business logic in another Component (`ConcreteComponentB`).

```pseudocode
// 1. Mediator Interface
interface Mediator is
    method notify(sender: Component, event: string)

// 2. Base Component Class
abstract class Component is
    protected field mediator: Mediator
    constructor Component(mediator: Mediator) is
        this.mediator = mediator
    
// 3. Concrete Mediator (Coordinator)
class ConcreteMediator implements Mediator is
    private field componentA: ConcreteComponentA
    private field componentB: ConcreteComponentB

    constructor ConcreteMediator(componentA, componentB) is
        this.componentA = componentA
        this.componentB = componentB
        // Bind components to this mediator
        componentA.mediator = this
        componentB.mediator = this
    
    method notify(sender: Component, event: string) is
        if (sender == componentA and event == "A_CHANGED") then
            // Component A changed. Mediator delegates action to Component B.
            // ComponentA does not know about ComponentB's existence.
            componentB.doBusinessLogic() 
        else if (sender == componentB and event == "B_FINISHED") then
            // Component B finished. Mediator notifies A.
            componentA.updateStatus("Ready")

// 4. Component that initiates a request
class ConcreteComponentA extends Component is
    method requestChange() is
        // ... Logic of Component A ...
        mediator.notify(this, "A_CHANGED")

// 5. Component that executes logic
class ConcreteComponentB extends Component is
    method doBusinessLogic() is
        // ... Complex business logic ...
        mediator.notify(this, "B_FINISHED")
```

#### 3.3. Code Example (Java Implementation)

```java
package com.architect.mediator.app;

import java.util.Objects;

// ===================== 1. Domain/Infrastructure Definitions =====================
/** Value Object for passing state between layers. */
record StatusUpdate(String status) {}

/** Mediator Interface. */
interface AppMediator {
    void notify(AppElement sender, String event);
}

/** Base Class for all interacting Components. (DIP) */
abstract class AppElement {
    protected final AppMediator mediator;

    protected AppElement(AppMediator mediator) {
        this.mediator = Objects.requireNonNull(mediator);
    }
}

// ===================== 2. Concrete Components (Colleagues) =====================
/**
 * Initiator Component.
 * Does not know about SaveButton, only about Mediator.
 */
class DataInputForm extends AppElement {
    private String data = "initial";

    public DataInputForm(AppMediator mediator) {
        super(mediator);
    }

    public void changeData(String newData) {
        this.data = newData;
        System.out.println("Form: Data updated to " + newData);
        // Notify Mediator about an internal event
        mediator.notify(this, "DATA_UPDATED");
    }

    public String getData() {
        return data;
    }
}

/**
 * Receiver Component.
 * Changes its state according to Mediator's instructions.
 */
class SaveButton extends AppElement {
    private boolean enabled = false;

    public SaveButton(AppMediator mediator) {
        super(mediator);
    }

    public void enable() {
        if (!enabled) {
            enabled = true;
            System.out.println("Button: ENABLED. Ready to save.");
        }
    }

    public void disable() {
        if (enabled) {
            enabled = false;
            System.out.println("Button: DISABLED. Data is fresh.");
        }
    }
    
    public void click() {
        if (enabled) {
            mediator.notify(this, "BUTTON_CLICKED");
        } else {
            System.out.println("Button: Cannot click, disabled.");
        }
    }
}

// ===================== 3. Concrete Mediator =====================
/**
 * Concrete Mediator (ApplicationWorkflow).
 * Centralizes interaction logic (Pure Fabrication).
 */
class ApplicationWorkflow implements AppMediator {
    private final DataInputForm dataInput;
    private final SaveButton saveButton;

    // Constructor injection of components it manages.
    public ApplicationWorkflow(DataInputForm dataInput, SaveButton saveButton) {
        this.dataInput = dataInput;
        this.saveButton = saveButton;
    }

    // Coordination method
    @Override
    public void notify(AppElement sender, String event) {
        if (sender == dataInput && "DATA_UPDATED".equals(event)) {
            // When the form is updated, we must enable the save button.
            System.out.println("Mediator: Notifying button to enable due to data change.");
            saveButton.enable();
            
        } else if (sender == saveButton && "BUTTON_CLICKED".equals(event)) {
            // When the button is clicked, execute transactional logic (e.g., DAO call)
            System.out.println("Mediator: Executing save operation for data: " + dataInput.getData());
            // And after successful save, disable the button
            saveButton.disable(); 
        }
    }
}

// ===================== 4. Client/Demonstration =====================
public class MediatorDemo {
    public static void main(String[] args) {
        // 1. Create Components (which will have references to the Mediator)
        // We need to create a mediator stub for circular dependencies first
        AppMediator mediatorStub = null;
        DataInputForm dataInput = new DataInputForm(mediatorStub);
        SaveButton saveButton = new SaveButton(mediatorStub);
        
        // 2. Create Concrete Mediator and inject Components
        AppMediator mediator = new ApplicationWorkflow(dataInput, saveButton);
        
        // Set real references to the Mediator in the Components
        // (This is where a Dependency Injection Framework would perform injection)
        AppElement dataInputReal = new DataInputForm(mediator);
        AppElement saveButtonReal = new SaveButton(mediator);

        // --- Demonstration ---
        
        // Client interacts with DataInputForm
        // 1. Data change -> Mediator notifies button -> Button ENABLED
        ((DataInputForm) dataInputReal).changeData("New Value for Save");
        
        // 2. Button click -> Mediator executes save logic -> Button DISABLED
        ((SaveButton) saveButtonReal).click();
        
        // 3. Attempt to click disabled button
        ((SaveButton) saveButtonReal).click(); 
    }
}
```

#### 3.4. Step-by-Step Instructions (How to Implement)

Sequential steps for implementing the Mediator pattern:

1.  **Identify Components:** Identify classes (e.g., UI elements or business objects) that need to be independent of each other. They will play the role of **Colleagues**.
2.  **Create Mediator Interface:** Declare a `Mediator` interface with a single notification method, e.g., `notify(sender: Component, event: String)`. This ensures **DIP** and **Low Coupling**.
3.  **Create Base Component:** Create an abstract `Component` class that contains a protected field for storing a reference to the `Mediator`. Ensure this reference is injected via the constructor.
4.  **Create Concrete Components:** Inherit concrete Component classes from `Component`. Modify their internal logic so that instead of directly calling methods of "colleagues," they call `mediator.notify(this, "EventName")`.
5.  **Create Concrete Mediator:** Implement a `ConcreteMediator` (e.g., `ApplicationWorkflow`). It should store references to all Components it manages.
6.  **Centralize Coordination:** Implement coordination logic inside `ConcreteMediator.notify()`. Here, the Mediator decides which methods of which Components should be called in response to an event.
7.  **Client Initialization:** Client code (or a DI container) should create Components, the Mediator, and establish connections (e.g., by passing the Mediator to Components' constructors).

### 4. Consequences

#### Pros

1.  **Low Coupling:** The pattern significantly reduces the dependency of Components on each other, replacing "many-to-many" relationships with a dependency on a single Mediator. This increases system flexibility.
2.  **Separation of Concerns (SRP):** Extracts coordination logic into a separate class, allowing Components to focus on their primary business logic.
3.  **Open/Closed Principle (OCP):** New Mediators can be created for new interaction scenarios without changing Component classes, if their interfaces remain stable.
4.  **Reusability:** Components become more isolated and are easier to move and use in other parts of the program.

#### Cons/Trade-offs

1.  **"God Object" Risk:** Over time, the Mediator can become too complex, taking on an excessive number of unrelated responsibilities, which turns it into a God Object and complicates maintenance. The Mediator should only handle *coordination*.
2.  **Increased Complexity:** Introducing an additional abstraction layer (Mediator interface and concrete class) increases the total number of artifacts and complicates initial understanding of the structure.
3.  **Indirect Communication:** An additional call layer can make it harder to trace the full execution flow.
4.  **Difference from Observer:** Although Mediator and Observer are often used together (e.g., Mediator as Publisher), it's important to remember that Observer creates dynamic one-way dependencies, while Mediator centralizes interaction to eliminate mutual dependencies.

---

# LLM Agent RuleSet: Mediator (Behavioral Pattern)

## 1. Recognition & Application Triggers

### 1.1. Problem Context
- A set of objects communicate in well-defined but complex ways.
- Dependencies between objects are unstructured and difficult to understand (spaghetti code).
- Reuse of an object is difficult because it refers to and communicates with many other objects.

### 1.2. Triggers
- Use when a set of objects communicate in well-defined but complex ways.
- Use when reusing an object is difficult because it refers to and communicates with many other objects.
- Use when a behavior that's distributed between several classes should be customizable without a lot of subclassing.

## 2. Implementation Guidelines

### 2.1. Structural Rules
1. **Define Mediator Interface**: Declare methods for communication between components.
2. **Implement Concrete Mediator**: Coordinates communication between various components. It often stores references to them.
3. **Define Component Classes**: Components don't know about each other; they only know about the mediator.
4. **Implement Communication**: Components notify the mediator about events; the mediator decides who should respond.

### 2.2. Java 21 & Coding Standards
- Use `interface` for abstractions and contracts.
- Use `record` for DTOs, Value Objects, and immutable messages.
- Use `var` for local variables where readability is preserved.
- **Strictly avoid `null`**: Use `Optional<T>` or empty collections.
- Use **Constructor Injection** exclusively; field injection is forbidden.
- Use **Switch Expressions** and **Pattern Matching** where applicable.
- Use **Text Blocks** (`"""`) for multi-line strings (SQL, etc.).

## 3. SOLID & GRASP Compliance

- Single Responsibility Principle (SRP): Centralize communication logic in one place.
- Open/Closed Principle (OCP): New mediators can be introduced without changing components.
- Low Coupling: Components are decoupled from each other.

## 4. Mandatory Constraints for LLM

1. **Avoid God Object**: The Mediator can easily become too complex. If it does, split it.
2. **Performance**: Centralized communication can sometimes be a bottleneck.

## 5. Structural Template (Java)

```java
public interface Mediator {
    void notify(Component sender, String event);
}

public class AuthenticationDialog implements Mediator {
    private Button loginButton;
    private TextBox username;
    @Override
    public void notify(Component sender, String event) {
        if (sender == loginButton && event.equals("click")) {
            // validate username and login
        }
    }
}
```
