## Design Pattern Documentation: GoF Behavioral: Memento | Snapshot

### 1. Pattern Name

**Memento**. Also known as **Snapshot**.

This pattern is a behavioral design pattern that allows saving and restoring the previous state of an object without revealing the details of its implementation. In professional communication, the term "Memento" immediately signals the implementation of a history or rollback mechanism, usually in conjunction with the Command pattern.

### 2. Problem

**Problem:** How to create a full snapshot (copy) of an object's internal state, including its private fields, so that this snapshot can be used to restore a previous state, but **without violating the object's encapsulation**.

Typical consequences of a naive approach (external state copying):

1.  **Encapsulation Violation:** If an external object (e.g., a history manager) tries to copy the state, it must access the Originator's private fields, which violates information hiding. This makes the Originator fragile: any change in internal structure (e.g., adding/deleting a field) requires changing all code responsible for copying, which is outside the class.
2.  **Dependency on Implementation Details:** Classes that store history (Caretakers) become dependent on the Originator's internal details, which increases coupling.
3.  **Manipulation Risk:** If a state snapshot has public fields, any object can change the saved state, compromising the integrity of the history.

### 3. Solution

The key idea of the **Memento** pattern is to **delegate** the creation and restoration of a state snapshot to the owner object itself (**Originator**), as only it has full access to its private state.

**Main Roles:**

1.  **Originator:** The object whose state needs to be saved. The Originator creates a Memento, passing its internal state to it (method `createMemento()`), and can restore its state from a Memento (method `restore()`).
2.  **Memento:** An object that stores a snapshot of the Originator's state. It is an **immutable Value Object**. Its content is **inaccessible** to any object except the Originator that created it.
3.  **Caretaker:** An object responsible for storing a history of Mementos (e.g., a stack for "undo" functionality). The Caretaker works with a Memento only through a **restricted interface** (e.g., `SnapshotMetadata`), which exposes only metadata (creation time, operation name), but not the saved state itself. This ensures that the Caretaker cannot manipulate the internal state.

#### 3.1. UML Class Diagram (PlantUML)

The diagram shows how the Originator delegates the storage of a Memento to the Caretaker, which, in turn, is restricted in its access to the internal state by using the `SnapshotMetadata` abstraction.

```plantuml
@startuml
skinparam ClassAttributeIconSize 0

interface SnapshotMetadata <<Metadata>> {
  + getTimestamp(): Instant
  + getOperationName(): String
}

class Originator <<Entity>> {
  - content: String
  - cursorPosition: int
  --
  + createMemento(name: String): SnapshotMetadata
  + restore(memento: SnapshotMetadata): void
  + type(text: String): void
}

record TextEditorMemento implements SnapshotMetadata {
  - content: String {private access}
  - cursorPosition: int {private access}
  -- Memento internals --
  + getSavedContent(): String
  + getSavedCursorPosition(): int
}

class Caretaker <<Pure Fabrication>> {
  - history: Stack<SnapshotMetadata>
  --
  + addMemento(m: SnapshotMetadata): void
  + getLatestMemento(): Optional<SnapshotMetadata>
}

Originator -up-> TextEditorMemento : creates (save)
Originator .right.> TextEditorMemento : restores (uses internal getters)

Caretaker *-- "history" SnapshotMetadata : stores
TextEditorMemento .up.|> SnapshotMetadata

note right of TextEditorMemento
  //TextEditorMemento is immutable (record)
  //and contains the Originator's private state.//
  //The Originator has full access to all fields.//
end note

note left of Caretaker
  //The Caretaker sees only
  //SnapshotMetadata, being unable
  //to read or change the private state.//
end note

@enduml
```

#### 3.2. Pseudocode

Using the example of a text editor (Originator) that saves snapshots in a CommandHistory (Caretaker).

```pseudocode
// Originator Class (Text Editor)
class TextEditor is
    private field content: String
    private field cursorPosition: Integer

    // 1. Originator creates Memento, passing its state to it.
    method createMemento(operationName: String): Memento is
        return new TextEditorMemento(this.content, this.cursorPosition, operationName)

    // 2. Originator restores state from Memento.
    // The Originator bypasses the access restrictions imposed on the Caretaker.
    method restore(m: Memento) is
        this.content = m.getSavedContent()
        this.cursorPosition = m.getSavedCursorPosition()

    // Business logic that changes state
    method insert(text: String) is
        // ... change content and cursorPosition
    
// Memento Class (Immutable State Snapshot)
record TextEditorMemento implements SnapshotMetadata is
    private field savedContent: String
    private field savedCursorPosition: Integer
    private field name: String
    private field timestamp: Instant // Metadata

    // Getters, accessible only to Originator (if it's an inner class)
    method getSavedContent(): String
    method getSavedCursorPosition(): Integer
    
    // SnapshotMetadata interface, accessible to Caretaker (for metadata)
    method getName(): String
    method getTimestamp(): Instant

// Caretaker Class (Command/History Manager)
class CommandHistory is
    private field history: Stack<SnapshotMetadata> // Stores only via restricted interface

    method save(editor: TextEditor, operationName: String) is
        // Caretaker asks Originator to create Memento
        memento = editor.createMemento(operationName)
        this.history.push(memento) // Stores Memento
        
    method undo(editor: TextEditor) is
        if history.isNotEmpty() then
            // Caretaker retrieves snapshot
            lastMemento = history.pop()
            
            // Caretaker delegates restoration to Originator (Originator knows
            // how to work with the concrete Memento type)
            editor.restore(lastMemento)
```

#### 3.3. Code Example (Java Implementation)

```java
import java.time.Instant;
import java.util.Stack;
import java.util.Optional;

// --- 1. Domain/SnapshotMetadata.java: Restricted interface for Caretaker (DIP) ---
// Caretaker sees Memento only through this abstraction
public interface SnapshotMetadata {
    Instant getTimestamp();
    String getOperationName();
}

// --- 2. Domain/TextEditor.java: Originator ---
public class TextEditor {
    private String content;
    private int cursorPosition;

    public TextEditor(String content) {
        if (content == null) throw new IllegalArgumentException("Content cannot be null");
        this.content = content;
        this.cursorPosition = content.length();
    }

    // Business logic (Originator's core responsibility)
    public void type(String text) {
        // In a Rich Domain Model, logic resides here (Information Expert)
        this.content = content.substring(0, cursorPosition) + text + content.substring(cursorPosition);
        this.cursorPosition += text.length();
    }

    // Creates Memento (saves state)
    public TextEditorMemento createMemento(String operationName) {
        // Originator passes its internal state to Memento
        return new TextEditorMemento(this.content, this.cursorPosition, operationName);
    }

    // Restores state from Memento
    public void restore(SnapshotMetadata memento) {
        // Originator must know the concrete Memento type to restore internal state
        if (!(memento instanceof TextEditorMemento concreteMemento)) {
            throw new IllegalArgumentException("Invalid Memento type provided.");
        }
        
        // Restoring internal state
        this.content = concreteMemento.content();
        this.cursorPosition = concreteMemento.cursorPosition();
        System.out.printf("Restored: operation '%s' at %s%n", concreteMemento.operationName(), concreteMemento.getTimestamp());
    }

    public String getContent() {
        return this.content;
    }

    // TextEditorMemento: Immutable Value Object (Snapshot)
    // Originator has access to its private fields, Caretaker only to SnapshotMetadata
    public record TextEditorMemento(
            String content, 
            int cursorPosition, 
            String operationName) implements SnapshotMetadata {
        
        // Override to ensure immutability and validation
        public TextEditorMemento {
             if (content == null) throw new IllegalArgumentException("Content cannot be null");
        }
        
        @Override
        public Instant getTimestamp() {
            return Instant.now();
        }

        @Override
        public String getOperationName() {
            return operationName;
        }
    }
}

// --- 3. Infrastructure/CommandHistory.java: Caretaker ---
// Pure Fabrication, responsible for storage (SRP)
public class CommandHistory {
    private final Stack<SnapshotMetadata> history = new Stack<>();

    public void addMemento(SnapshotMetadata memento) {
        this.history.push(memento);
        System.out.printf("Caretaker: Saved snapshot '%s'.%n", memento.getOperationName());
    }

    public Optional<SnapshotMetadata> getLatestMemento() {
        if (history.isEmpty()) {
            return Optional.empty();
        }
        // Caretaker returns a restricted interface
        return Optional.of(history.pop());
    }
}

// --- 4. Application/Demo.java: Client code ---
class MementoDemo {
    public static void main(String[] args) {
        var editor = new TextEditor("Start of the file.");
        var history = new CommandHistory();

        // 1. Operation A: Insert text
        history.addMemento(editor.createMemento("Initial Save"));
        
        editor.type(" Java 21"); 
        history.addMemento(editor.createMemento("Insert Java 21"));

        System.out.println("State 2: " + editor.getContent());

        // 2. Operation B: Add text
        editor.type(" Architecture");
        
        System.out.println("State 3: " + editor.getContent());
        
        // 3. Rollback to State 2
        System.out.println("\n--- Performing UNDO ---");
        history.getLatestMemento().ifPresent(editor::restore);
        System.out.println("Current State (Undo 1): " + editor.getContent()); 
        
        // 4. Rollback to State 1 (Initial Save)
        System.out.println("\n--- Performing UNDO ---");
        history.getLatestMemento().ifPresent(editor::restore);
        System.out.println("Current State (Undo 2): " + editor.getContent()); 
    }
}
```

#### 3.4. Step-by-Step Instructions (How to Implement)

The Memento pattern is implemented to ensure the isolation of the Originator object from the mechanism of storing its state:

1.  **Define Originator:** Identify the class that needs the ability to save and restore its state (e.g., `TextEditor`). If the class depends on other objects or is part of a complex hierarchy, it must independently manage the process of copying its dependencies.
2.  **Create Memento Interface (SnapshotMetadata):** Create a restricted interface that contains only methods accessible to the Caretaker (e.g., `getTimestamp()`, `getOperationName()`). This ensures the principle of encapsulation and adherence to DIP.
3.  **Create Memento Class:** Create a concrete Memento class or record (e.g., `TextEditorMemento`) that implements `SnapshotMetadata`. This class should contain private fields that reflect the entire state of the Originator. Ensure that the Memento is immutable.
4.  **Add methods to Originator:** Add a `createMemento()` method that instantiates a Memento, passing it the Originator's current internal state (the Originator has full access to its state, including private). Add a `restore(SnapshotMetadata memento)` method that accepts a restricted interface but internally knows how to extract (via explicit type casting) the necessary state for restoration.
5.  **Create Caretaker:** Create a Caretaker class (e.g., `CommandHistory`) responsible for storing Mementos (often in the form of a `Stack`). The Caretaker should work with Mementos exclusively through the restricted `SnapshotMetadata` interface.
6.  **Configure Client:** Client code (e.g., a Command Layer) should initiate state saving by calling `Originator.createMemento()` before performing an operation, and then pass the received Memento to the Caretaker for storage.


### 4. Consequences

#### Pros

1.  **Encapsulation Protection:** Memento allows creating snapshots of an object's internal state, including private data, without violating the principle of information hiding. This ensures that clients (Caretakers) cannot accidentally or intentionally change the Originator's internal state.
2.  **Low Coupling:** The Caretaker depends only on the Memento abstraction (metadata), not on the concrete classes of the Originator or its internal details, which increases flexibility.
3.  **Undo/Redo Support:** The pattern is the most popular mechanism for implementing reversible operations and maintaining history, especially in combination with the Command pattern.
4.  **Simplified Originator:** The Originator's code becomes cleaner, as the Caretaker takes on the responsibility of maintaining history and managing the Memento's lifecycle.

#### Cons/Trade-offs

1.  **High Memory Consumption:** If the Originator has a large or complex state, frequent creation and storage of Mementos (especially for a large history) can lead to excessive RAM usage.
2.  **Complexity of Handling Composite Objects:** Cloning complex objects with circular references or references to external resources can be very difficult to implement in a Memento.
3.  **Additional Complexity:** Introducing three main classes and at least one interface (Originator, Memento, Caretaker, SnapshotMetadata) increases the overall complexity of the codebase, which can be excessive for simple objects.
4.  **Lifecycle Management:** The Caretaker must track the Originator's lifecycle to timely destroy obsolete Mementos that are no longer needed for restoration.

---

# LLM Agent RuleSet: Memento (Behavioral Pattern)

## 1. Recognition & Application Triggers

### 1.1. Problem Context
- Need to capture and externalize an object's internal state so that the object can be restored to this state later.
- Violation of encapsulation when trying to save state from outside the object.

### 1.2. Triggers
- Use when a snapshot of an object's state must be saved so that it can be restored to that state later.
- Use when a direct interface to obtaining the state would expose implementation details and break encapsulation.

## 2. Implementation Guidelines

### 2.1. Structural Rules
1. **Define Originator**: The class whose state needs to be saved. It creates Mementos and uses them to restore its state.
2. **Define Memento**: A value object that stores the state of the Originator. It should be immutable.
3. **Define Caretaker**: Responsible for keeping track of mementos. It never modifies or looks inside a memento.

### 2.2. Java 21 & Coding Standards
- Use `interface` for abstractions and contracts.
- Use `record` for DTOs, Value Objects, and immutable messages.
- Use `var` for local variables where readability is preserved.
- **Strictly avoid `null`**: Use `Optional<T>` or empty collections.
- Use **Constructor Injection** exclusively; field injection is forbidden.
- Use **Switch Expressions** and **Pattern Matching** where applicable.
- Use **Text Blocks** (`"""`) for multi-line strings (SQL, etc.).

## 3. SOLID & GRASP Compliance

- Single Responsibility Principle (SRP): Originator is responsible for its state; Caretaker is responsible for saving history.
- Information Expert: Only the Originator knows how to save and restore its internal state.

## 4. Mandatory Constraints for LLM

1. **Encapsulation**: Memento should provide a 'wide' interface to the Originator and a 'narrow' interface to the Caretaker.
2. **Memory usage**: Saving many snapshots can consume a lot of memory.

## 5. Structural Template (Java)

```java
public record EditorMemento(String text, int cursorX, int cursorY) {}

public class Editor {
    private String text;
    private int cursorX, cursorY;
    public EditorMemento save() { return new EditorMemento(text, cursorX, cursorY); }
    public void restore(EditorMemento m) {
        this.text = m.text();
        this.cursorX = m.cursorX();
        this.cursorY = m.cursorY();
    }
}
```
