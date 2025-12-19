## Design Pattern Documentation: GoF Behavioral: Command | Action

### 1. Pattern Name

**Command**. Also known as **Action**, **Transaction**

The Command pattern is a behavioral design pattern that turns a request into a standalone object containing all information about that request. In professional dialogue, using the term "Command" immediately indicates the intention to separate the object that initiates an operation (Sender/Invoker) from the object that performs it (Receiver), creating a layer of **Indirection (GRASP)**. This significantly facilitates reading and understanding the architecture, allowing reference to a time-tested solution.

### 2. Problem

**Problem:** How to separate the object that calls an operation from the object that performs it, if you need to support flexibility, queues, deferred execution, or an undo mechanism, without creating tight coupling?

This problem typically arises in systems with a graphical user interface (GUI), where the same operation (e.g., "Copy") can be triggered from different places: a toolbar button, a context menu, or a keyboard shortcut.

If the operation's implementation is placed directly in the GUI classes or if subclasses of base elements are created for each call, this leads to:
1.  **Class Bloat and Code Duplication:** The operation's code is duplicated or called improperly, complicating maintenance.
2.  **High Coupling:** User interface classes (Sender) become tightly dependent on specific business logic (Receiver), violating the **Low Coupling (GRASP)** and **Single Responsibility Principle (SRP)**.

### 3. Solution

The **Command** pattern proposes extracting all request details (the object to be called, the method, parameters) into a separate *Command* object. The command acts as an intermediary between the sender (Sender/Invoker) and the receiver (Receiver), encapsulating the action.

**Key mechanism ideas:**

1.  **Request Abstraction:** A `Command` interface is created, containing a single `execute()` method (or similar).
2.  **Concrete Commands:** Each class implementing `Command` stores a reference to a **Receiver** (a business logic object) and all necessary parameters (as fields).
3.  **Delegation:** The sender object calls only the command's `execute()` method, without knowing which Receiver will execute the request and how. The command then delegates the actual work to the Receiver object.

This allows the sender (e.g., a button) to work with any command through a common interface, ensuring **Low Coupling**. Since a Command is an object, it can be stored (e.g., in a stack for Undo), passed as an argument, or queued.

#### 3.1. UML Class Diagram (PlantUML)

The diagram shows the main components of the **Command** pattern in the context of a text editor with support for operation history (Undo), where the command saves the state of the `Editor` (Receiver) before execution.

```plantuml
@startuml
!theme toy
skinparam class {
    BackgroundColor White
    BorderColor #227744
}
skinparam interface {
    BackgroundColor #AAFFAA
    BorderColor #227744
}

package domain.editor {
    interface Command <<Command>> {
        + execute(): boolean
        + undo(): void
    }

    class EditorState <<ValueObject>> {
        - text: String
        + EditorState(text)
    }
    
    class Editor <<Receiver>> {
        - text: String
        - history: Stack<EditorState>
        + getText(): String
        + setText(text: String): void
        + getSelection(): String
        + deleteSelection(): void
        + replaceSelection(text: String): void
        + saveState(): EditorState
        + restoreState(state: EditorState): void
    }

    abstract class AbstractTextCommand {
        # editor: Editor
        # backup: EditorState
        + AbstractTextCommand(editor)
        + saveBackup(): void
    }

    class CutCommand
    class PasteCommand
    
    AbstractTextCommand <|-- CutCommand
    AbstractTextCommand <|-- PasteCommand
    
    Command <|-- AbstractTextCommand
    
    CutCommand -up-|> Command
    PasteCommand -up-|> Command

    EditorState *-right- Editor : restores >
    Editor "1" <-- "1" AbstractTextCommand : uses
    
    note right of Editor
      <<Information Expert>>
      Encapsulates
      text editing logic.
    end note
}

package application.invoker {
    class Application <<Client/Invoker>> {
        - activeEditor: Editor
        - history: Stack<Command>
        + executeCommand(cmd: Command): void
        + undo(): void
    }
    
    Application *-left- Editor : owns
    Application "1" *-- "many" Command : stores in history
    
    note left of Application
      <<Controller/Pure Fabrication>>
      Coordinates execution and 
      manages history (Memento).
    end note
}
@enduml
```

#### 3.2. Pseudocode

The pseudocode illustrates how a Command (e.g., `CutCommand`) uses a backup mechanism (`Memento`) to support the `undo()` operation, and `Application` manages a command queue.

```pseudocode
// 1. Command Interface
interface Command is
    method execute(): boolean  // True if state changed
    method undo(): void

// 2. Receiver
class Editor is
    field text: string
    method getSelection(): string
    method deleteSelection()
    method replaceSelection(text: string)
    // ...

// 3. Concrete Command
class CutCommand implements Command is
    private field editor: Editor
    private field backup: EditorState // Memento/Snapshot

    constructor CutCommand(editor) is
        this.editor = editor
    
    method saveBackup() is
        this.backup = editor.saveState() // EditorState (Memento)

    method execute() is
        // 1. Save state for Undo
        this.saveBackup()
        
        // 2. Delegate work to Receiver
        clipboard = editor.getSelection()
        editor.deleteSelection()
        
        return true // Change occurred

    method undo() is
        if (backup != null)
            editor.restoreState(backup)

// 4. Sender/Client (Invoker/Client)
class Application is
    private field history: Stack<Command> // Command history

    method executeCommand(command: Command) is
        if (command.execute())
            history.push(command) // Add to history if executed

    method undo() is
        command = history.pop()
        if (command != null)
            command.undo()
```

#### 3.3. Code Example (Java Implementation)

```java
import java.util.ArrayDeque;
import java.util.Deque;
import java.util.Objects;
import java.util.Optional;

// --- 1. Domain/Memento (Value Object) ---
// Using a record for state immutability (EditorState as Memento)
record EditorState(String text) {
    public EditorState {
        Objects.requireNonNull(text);
    }
}

// --- 2. Receiver (Information Expert) ---
// Object that owns business logic (text editing)
class Editor {
    private String text;
    private String clipboard = "";

    public Editor(String initialText) {
        this.text = initialText;
    }
    
    // Business logic:
    public String getSelection() {
        // In a simplified example, select all text
        return text;
    }

    public void deleteSelection() {
        this.text = "";
    }

    public void replaceSelection(String newText) {
        this.text = newText;
    }
    
    // Memento: Create state snapshot
    public EditorState saveState() {
        return new EditorState(this.text);
    }
    
    // Memento: Restore state
    public void restoreState(EditorState state) {
        this.text = state.text();
    }
    
    // Getters and Setters for client
    public String getCurrentText() { return text; }
    public String getClipboard() { return clipboard; }
    public void setClipboard(String clipboard) { this.clipboard = clipboard; }
}

// --- 3. Command Interface ---
interface Command {
    /** Executes the command. Returns true if state changed. */
    boolean execute();

    /** Undoes the command, restoring previous state. */
    void undo();
}

// --- 4. Concrete Commands ---

abstract class AbstractTextCommand implements Command {
    protected final Editor editor;
    protected Optional<EditorState> backup = Optional.empty();

    // DIP: Inject Receiver via constructor
    protected AbstractTextCommand(Editor editor) {
        this.editor = editor;
    }

    // Saves editor state before execution
    protected void saveBackup() {
        this.backup = Optional.of(editor.saveState());
    }

    @Override
    public void undo() {
        backup.ifPresent(editor::restoreState);
    }
}

class CutCommand extends AbstractTextCommand {
    public CutCommand(Editor editor) {
        super(editor);
    }

    @Override
    public boolean execute() {
        if (editor.getCurrentText().isEmpty()) {
            return false;
        }
        
        saveBackup(); // Memento for Undo
        
        // Delegate work to Receiver
        String selection = editor.getSelection();
        editor.setClipboard(selection);
        editor.deleteSelection();
        
        return true;
    }
}

class PasteCommand extends AbstractTextCommand {
    public PasteCommand(Editor editor) {
        super(editor);
    }

    @Override
    public boolean execute() {
        if (editor.getClipboard().isEmpty()) {
            return false;
        }
        
        saveBackup(); // Memento for Undo
        
        // Delegate work to Receiver
        editor.replaceSelection(editor.getClipboard());
        
        return true;
    }
}


// --- 5. Invoker/Client ---
// Manages command execution and history
class Application {
    private final Editor activeEditor;
    private final Deque<Command> history = new ArrayDeque<>(); // Stack for history

    @SuppressWarnings("unused")
    public Application(Editor editor) {
        this.activeEditor = editor;
    }

    public void executeCommand(Command command) {
        if (command.execute()) {
            history.push(command); // Add to history only if executed
        }
    }

    public void undo() {
        if (!history.isEmpty()) {
            var command = history.pop();
            command.undo();
            System.out.println("Undo: Text restored to: " + activeEditor.getCurrentText());
        } else {
            System.out.println("History is empty. Cannot undo.");
        }
    }
    
    public static void main(String[] args) {
        var editor = new Editor("Hello World!");
        var app = new Application(editor);
        
        // Execute Cut
        app.executeCommand(new CutCommand(editor));
        System.out.println("After Cut: " + editor.getCurrentText()); // ""
        
        // Paste something else
        editor.replaceSelection("New Text");
        System.out.println("After Paste (manual): " + editor.getCurrentText()); // "New Text"
        
        // Execute Paste (command)
        app.executeCommand(new PasteCommand(editor));
        System.out.println("After Paste (command): " + editor.getCurrentText()); // "Hello World!" (pasted from clipboard set by CutCommand)

        // Undo CutCommand
        app.undo(); // Undo PasteCommand
        app.undo(); // Undo CutCommand
    }
}
```

#### 3.4. Step-by-Step Instructions (How to Implement)

To successfully implement the **Command** pattern, follow this sequence of actions:

1.  **Declare Command Interface:** Create an interface with a single execution method, e.g., `execute()`, which can return a `boolean` (indicating if state changed). For **Undo** support, add an `undo()` method.
2.  **Define Receiver:** Identify the class or classes that contain the necessary business logic (according to **Information Expert, GRASP**).
3.  **Create Concrete Commands:** For each request (operation), create a separate class (e.g., `CutCommand`). These classes must implement the `Command` interface.
4.  **Encapsulate Request and Receiver:** In each concrete command, declare fields to store a reference to the `Receiver` object and all necessary request parameters. **Use a constructor** to initialize these fields, ensuring **DIP** and immutability (for parameters).
5.  **Implement Delegation:** In the `execute()` method of a concrete command, implement logic that includes:
    *   Creating a state snapshot (`Memento`) for the `undo()` operation (if necessary).
    *   Calling the corresponding methods on the `Receiver` object (delegating the actual work).
6.  **Define Sender/Invoker:** Identify the class that will initiate commands (e.g., `Application` or a controller). It should have a field to store a reference to a `Command` object (or a collection of commands if it manages a queue/history).
7.  **Link Components:** In client code (or a configurator), create `Receiver` objects, then create concrete commands (passing them the `Receiver` and parameters), and finally, assign these commands to the `Sender` object.

### 4. Consequences

#### Pros

1.  **Low Coupling and SRP:** The sender (Invoker) is decoupled from the receiver (Receiver) and depends only on the `Command` abstraction. This minimizes the impact of changes in business logic on client code (satisfying **SRP**).
2.  **Flexibility and OCP:** It is easy to add new commands (new operations) without changing the existing sender (Invoker) code — adherence to the **Open/Closed Principle (OCP)**.
3.  **Request Management Mechanisms:** The pattern allows for easy implementation of operation queues, logging, deferred execution (e.g., for asynchronous tasks), or sending commands over a network.
4.  **Undo/Redo Support:** Since a command is an object containing all details (including a state snapshot `Memento`), it can independently perform an undo operation.
5.  **Command Composition:** A set of simple commands can be assembled into a complex meta-command (macro).

#### Cons/Trade-offs

1.  **Increased Complexity:** The pattern requires introducing a whole layer of new classes (Command interface, concrete commands) between the sender and receiver, which increases the total codebase and complicates initial understanding.
2.  **"Bloated Command" Risk:** If execution logic is not properly delegated to a Receiver (according to Information Expert), but remains in the command itself, the command can violate SRP and become a "God Object".
3.  **Resource Consumption:** Implementing history for Undo/Redo (using `Memento`) can consume a significant amount of RAM, as it's necessary to store copies of previous object states.
4.  **Parameter Handling Necessity:** Since the `execute()` method often accepts no parameters, all necessary data must be passed and stored in the command's fields via the constructor, which increases initialization overhead.

---

# LLM Agent RuleSet: Command (Behavioral Pattern)

## 1. Recognition & Application Triggers

### 1.1. Problem Context
- Need to separate the object that initiates an operation from the object that performs it.
- Need to support undo/redo operations.
- Need to queue operations or execute them at different times.
- High coupling between UI and business logic.

### 1.2. Triggers
- Use when you want to parameterize objects by an action to perform.
- Use when you need to specify, queue, and execute requests at different times.
- Use when you need to support undo.

## 2. Implementation Guidelines

### 2.1. Structural Rules
1. **Define Command Interface**: Declare an execute() method.
2. **Implement Concrete Commands**: Store parameters and a reference to the Receiver. Delegate work to the Receiver in execute().
3. **Define Invoker**: The class that triggers the command.
4. **Define Receiver**: The class that contains the actual business logic.

### 2.2. Java 21 & Coding Standards
- Use `interface` for abstractions and contracts.
- Use `record` for DTOs, Value Objects, and immutable messages.
- Use `var` for local variables where readability is preserved.
- **Strictly avoid `null`**: Use `Optional<T>` or empty collections.
- Use **Constructor Injection** exclusively; field injection is forbidden.
- Use **Switch Expressions** and **Pattern Matching** where applicable.
- Use **Text Blocks** (`"""`) for multi-line strings (SQL, etc.).

## 3. SOLID & GRASP Compliance

- Single Responsibility Principle (SRP): Command class encapsulates a single request.
- Open/Closed Principle (OCP): New commands can be added without changing existing code.
- Indirection (GRASP): Command object provides indirection between invoker and receiver.

## 4. Mandatory Constraints for LLM

1. **Encapsulation**: Concrete commands should contain all information needed for execution.
2. **Undo State**: If supporting undo, commands must store enough state to revert the operation.

## 5. Structural Template (Java)

```java
public interface Command {
    void execute();
    void undo();
}

public class SaveCommand implements Command {
    private final Editor editor;
    private String backup;

    public SaveCommand(Editor editor) { this.editor = editor; }

    @Override
    public void execute() {
        backup = editor.getText();
        editor.save();
    }

    @Override
    public void undo() {
        editor.setText(backup);
    }
}
```
