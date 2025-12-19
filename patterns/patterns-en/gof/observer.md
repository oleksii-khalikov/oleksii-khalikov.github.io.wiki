## Design Pattern Documentation: GoF Behavioral: Observer | Event-Subscriber | Listener

### 1. Pattern Name

**Observer**. Also known as **Event-Subscriber**, **Listener**.

The Observer pattern is a behavioral GoF pattern that defines a subscription mechanism allowing one object (**Publisher/Subject**) to automatically notify a group of dependent objects (**Subscribers/Observers**) about changes in its state. Using this term as a common language (Speaking Code) allows developers to instantly identify a dynamic, one-way dependency between components, where a change in one object causes a cascade of reactions in others.

### 2. Problem

A typical problem arises when a change of state in one object (Publisher) requires changes or actions in other objects (Subscribers), but the exact set of these dependent classes is **unknown in advance or changes dynamically at runtime**.

If the Publisher has a direct dependency on concrete Subscriber classes, this leads to:

1.  **High Coupling:** The Publisher becomes dependent on the concrete implementations of all objects it must notify. Any change in the interface or logic of one of the Subscribers requires modification of the Publisher's code.
2.  **OCP Violation (Open/Closed Principle):** Adding a new type of Subscriber forces changes to the existing Publisher code to add notification logic. The code becomes fragile and closed for extension.
3.  **Inefficient Notification:** If the Publisher notifies everyone indiscriminately (e.g., sends messages to all users, not just interested ones), it leads to wasted resources.

### 3. Solution

The key idea is to **introduce a subscription/unsubscription mechanism** that decouples the Publisher from its Observers using an abstraction (interface).

The **Publisher** maintains a list of references to objects that implement a common **Subscriber Interface**. When an event occurs (state change), the Publisher iterates through this list and calls a notification method (`update`) on each Subscriber.

This ensures:

*   **Low Coupling:** The Publisher interacts only with the `Subscriber` interface, which allows easy addition of new concrete `Subscriber` classes without changing the Publisher's code.
*   **Dynamic Management:** Subscribers can join or leave the observation list at runtime.

#### 3.1. UML Class Diagram (PlantUML)

The diagram shows the main roles: `StockPublisher` (Subject), `StockSubscriber` (Observer), and their concrete implementations, as well as `StockChangeRecord` (event/context), using composite aggregation for the list of subscribers.

```plantuml
@startuml
skinparam style strictuml
hide empty members

title GoF: Observer Pattern (Stock Update)

interface StockPublisher {
    + subscribe(s: StockSubscriber)
    + unsubscribe(s: StockSubscriber)
    + notifySubscribers(event: StockChangeRecord)
}

interface StockSubscriber {
    + update(event: StockChangeRecord)
}

class Product << (R,orchid) Record >> {
    + sku: String
    + name: String
    + price: BigDecimal
}

class StockChangeRecord << (R,yellow) DTO >> {
    + product: Product
    + oldQuantity: int
    + newQuantity: int
}

class WarehouseStock implements StockPublisher {
    - stock: Map<String, Integer>
    - subscribers: List<StockSubscriber>
    + changeStock(sku: String, quantity: int)
    - createEvent(sku: String, old: int, new: int): StockChangeRecord
}

class EmailNotifier implements StockSubscriber {
    + update(event: StockChangeRecord)
}

class Logger implements StockSubscriber {
    + update(event: StockChangeRecord)
}

StockPublisher <|.. WarehouseStock : realizes
StockSubscriber <|.. EmailNotifier : realizes
StockSubscriber <|.. Logger : realizes

WarehouseStock "1" o--> "many" StockSubscriber : has subscribers
WarehouseStock ..> StockChangeRecord : creates
StockChangeRecord --> Product : contains
@enduml
```

#### 3.2. Pseudocode

Pseudocode for the key `changeStock` method in the Publisher, which initiates notification.

```pseudocode
// Publisher Class (WarehouseStock)
class WarehouseStock implements StockPublisher is
    private field subscribers: List<StockSubscriber>
    private field stock: Map<String, Integer>

    method changeStock(sku: String, newQuantity: int) is
        oldQuantity = stock.get(sku)
        stock.put(sku, newQuantity)

        // 1. Create event (Memento/Context)
        event = new StockChangeRecord(product, oldQuantity, newQuantity)

        // 2. Notify all subscribers
        notifySubscribers(event)

    method notifySubscribers(event: StockChangeRecord) is
        foreach (subscriber in subscribers) do
            // Polymorphic call: Publisher doesn't know what Subscriber does
            subscriber.update(event)
        end
end

// Subscriber Class (EmailNotifier)
class EmailNotifier implements StockSubscriber is
    method update(event: StockChangeRecord) is
        if (event.newQuantity < 10 AND event.oldQuantity >= 10) then
            // Logic specific to this subscriber: send email
            sendEmail("Stock alert: " + event.product.name + " is running low.")
        end
end
```

#### 3.3. Code Example (Java Implementation)

```java
import java.math.BigDecimal;
import java.util.ArrayList;
import java.util.List;
import java.util.Map;
import java.util.Optional;
import java.util.concurrent.ConcurrentHashMap;

// --- 1. Domain/Value Objects (Immutable Records) ---

record Product(String sku, String name, BigDecimal price) {
    public Product {
        if (sku == null || sku.isBlank()) throw new IllegalArgumentException("SKU cannot be null or empty.");
    }
}

// Data Transfer Object (Event Context/Memento)
record StockChangeRecord(
    Product product,
    int oldQuantity,
    int newQuantity
) {}

// --- 2. Subscriber Interface (Observer) ---
interface StockSubscriber {
    void update(StockChangeRecord event);
}

// --- 3. Publisher Interface (Subject) ---
interface StockPublisher {
    void subscribe(StockSubscriber subscriber);
    void unsubscribe(StockSubscriber subscriber);
    void changeStock(String sku, int quantity);
}

// --- 4. Concrete Subscribers (Reactions to the Event) ---

class EmailNotifier implements StockSubscriber {
    @Override
    public void update(StockChangeRecord event) {
        if (event.newQuantity() < 5 && event.oldQuantity() >= 5) {
            System.out.println("EMAIL ALERT: Product '" + event.product().name() + 
                               "' stock critically low (" + event.newQuantity() + ").");
        }
    }
}

class Logger implements StockSubscriber {
    @Override
    public void update(StockChangeRecord event) {
        System.out.println("LOG: Stock changed for SKU " + event.product().sku() + 
                           " from " + event.oldQuantity() + " to " + event.newQuantity());
    }
}

// --- 5. Concrete Publisher (Subject/Originator) ---

class WarehouseStock implements StockPublisher {
    // Using ConcurrentHashMap as stock changes can occur in a multithreaded environment
    private final Map<String, Integer> stock;
    private final Map<String, Product> productCatalog;
    
    // Aggregation of subscribers (core of Observer Pattern)
    private final List<StockSubscriber> subscribers; 

    public WarehouseStock(Map<String, Product> catalog) {
        this.stock = new ConcurrentHashMap<>();
        this.productCatalog = catalog;
        this.subscribers = new ArrayList<>();
    }

    @Override
    public void subscribe(StockSubscriber subscriber) {
        if (subscriber != null) {
            this.subscribers.add(subscriber);
        }
    }

    @Override
    public void unsubscribe(StockSubscriber subscriber) {
        this.subscribers.remove(subscriber);
    }

    @Override
    public void changeStock(String sku, int newQuantity) {
        var productOpt = Optional.ofNullable(productCatalog.get(sku));
        
        if (productOpt.isEmpty()) {
            throw new DomainException("Product with SKU " + sku + " not found.");
        }
        
        // --- 1. Capture State Change ---
        var oldQuantity = stock.getOrDefault(sku, 0);
        stock.put(sku, newQuantity);
        
        var event = new StockChangeRecord(productOpt.get(), oldQuantity, newQuantity);
        
        // --- 2. Notify (Decoupled execution) ---
        notifySubscribers(event);
    }

    private void notifySubscribers(StockChangeRecord event) {
        // Publisher iterates through the list and calls the polymorphic update() method
        for (var subscriber : subscribers) {
            subscriber.update(event);
        }
    }
}

// --- Domain Utility / Exception ---
class DomainException extends RuntimeException {
    public DomainException(String message) {
        super(message);
    }
}

// --- Client / Application Example ---
class Application {
    public static void main(String[] args) {
        // Initialize Catalog
        var laptop = new Product("LAP001", "Laptop Pro 21", new BigDecimal("1500.00"));
        var mouse = new Product("MOU005", "Wireless Mouse", new BigDecimal("50.00"));
        Map<String, Product> catalog = Map.of(laptop.sku(), laptop, mouse.sku(), mouse);

        // Create Publisher (WarehouseStock)
        var warehouse = new WarehouseStock(catalog);

        // Create Subscribers
        StockSubscriber emailAlert = new EmailNotifier();
        StockSubscriber logger = new Logger();

        // Subscribe
        warehouse.subscribe(emailAlert);
        warehouse.subscribe(logger);
        
        System.out.println("--- 1. Initial Stock Update ---");
        warehouse.changeStock(laptop.sku(), 20); // Not critically low
        
        System.out.println("\n--- 2. Low Stock Change ---");
        warehouse.changeStock(laptop.sku(), 4); // Triggers email alert
        
        System.out.println("\n--- 3. Unsubscribing Email Notifier ---");
        warehouse.unsubscribe(emailAlert);
        
        System.out.println("\n--- 4. Stock Change After Unsubscribe ---");
        warehouse.changeStock(laptop.sku(), 1); // Only Logger reacts
    }
}
/*
--- 1. Initial Stock Update ---
LOG: Stock changed for SKU LAP001 from 0 to 20

--- 2. Low Stock Change ---
LOG: Stock changed for SKU LAP001 from 20 to 4
EMAIL ALERT: Product 'Laptop Pro 21' stock critically low (4).

--- 3. Unsubscribing Email Notifier ---

--- 4. Stock Change After Unsubscribe ---
LOG: Stock changed for SKU LAP001 from 4 to 1
*/
```

#### 3.4. Step-by-Step Instructions (How to Implement)

Creating the **Observer** pattern is a direct implementation of the Open/Closed Principle (OCP) and the Dependency Inversion Principle (DIP).

1.  **Define Subscriber Interface:** Declare an interface (e.g., `StockSubscriber`) with a single polymorphic notification method (`update`). This method should accept a context object (DTO/Record) containing information about the event (e.g., `StockChangeRecord`).
2.  **Define Publisher Interface:** Create an interface (e.g., `StockPublisher`) that declares subscriber management methods (`subscribe`, `unsubscribe`).
3.  **Create Concrete Subscribers:** Implement classes (`EmailNotifier`, `Logger`) that implement the Subscriber interface. They encapsulate specific logic for reacting to an event.
4.  **Implement Concrete Publisher:** The class (`WarehouseStock`) must implement the Publisher interface. Add a private field (a collection, e.g., `List<StockSubscriber>`) to store references to Subscriber objects.
5.  **Implement Subscription/Unsubscription Mechanism:** Implement the `subscribe` and `unsubscribe` methods that add/remove objects from the collection.
6.  **Implement Notification Method (`notifySubscribers`):** In this method, the Publisher should iterate through the subscriber collection and call the `update()` method for each of them.
7.  **Integrate Notification into Business Logic:** In the method that changes the Publisher's state (e.g., `changeStock`), capture the necessary change context (create a `StockChangeRecord`) and call `notifySubscribers(event)`.
8.  **Client Configuration:** Client code (or an IoC container) should create instances of the Publisher and Subscribers and call the `subscribe` method to establish dynamic connections.

### 4. Consequences

#### Pros

1.  **Adherence to OCP:** New Subscriber classes can be added without changing the Publisher's code, as the Publisher depends only on the `StockSubscriber` abstraction.
2.  **Low Coupling:** The coupling between Publisher and Subscribers is minimal, as the Publisher does not know about the concrete Subscriber classes. This increases modularity.
3.  **Dynamic Relationships:** Connections between components are established and changed at runtime, allowing for flexible adaptation of system behavior.
4.  **Separation of Concerns (SRP):** The logic that generates events (state change) is separated from the logic of reacting to these events, which is encapsulated in the respective Subscribers.

#### Cons/Trade-offs

1.  **Undefined Notification Order:** Subscribers are usually notified in a random order (unless additional measures are taken), which can be a problem for logic dependent on sequence.
2.  **Removal Risk:** Removing a specific Subscriber from the stack can be complicated.
3.  **"Bloated Publisher" Risk:** If the Publisher passes too much data in the `update` method, not all of which is needed by every Subscriber, it can violate the Interface Segregation Principle (ISP) and complicate the interface.
4.  **Initialization Complexity:** Initial configuration and creation of a Subscriber stack can seem cumbersome, especially for simple tasks.
5.  **GC Issues:** If the Publisher stores references to Subscribers, this can prevent garbage collection of Subscriber objects if they are not explicitly unsubscribed.

---

# LLM Agent RuleSet: Observer (Behavioral Pattern)

## 1. Recognition & Application Triggers

### 1.1. Problem Context
- An abstraction has two aspects, one dependent on the other.
- A change to one object requires changing others, and you don't know how many objects need to be changed.
- An object should be able to notify other objects without making assumptions about who these objects are.

### 1.2. Triggers
- Use when a change to one object requires changing others, and you don't know how many objects need to be changed.
- Use when an object should be able to notify other objects without making assumptions about who these objects are.

## 2. Implementation Guidelines

### 2.1. Structural Rules
1. **Define Subject**: Maintains a list of observers and provides methods to attach/detach them.
2. **Define Observer Interface**: Declares an update method to be called by the subject.
3. **Implement Concrete Observers**: Perform actions in response to notifications from the subject.
4. **Notification Mechanism**: The subject calls update() on all its observers when its state changes.

### 2.2. Java 21 & Coding Standards
- Use `interface` for abstractions and contracts.
- Use `record` for DTOs, Value Objects, and immutable messages.
- Use `var` for local variables where readability is preserved.
- **Strictly avoid `null`**: Use `Optional<T>` or empty collections.
- Use **Constructor Injection** exclusively; field injection is forbidden.
- Use **Switch Expressions** and **Pattern Matching** where applicable.
- Use **Text Blocks** (`"""`) for multi-line strings (SQL, etc.).

## 3. SOLID & GRASP Compliance

- Open/Closed Principle (OCP): New observers can be added without modifying the subject.
- Low Coupling: Subject and observers are loosely coupled.
- High Cohesion: Observers encapsulate specific reaction logic.

## 4. Mandatory Constraints for LLM

1. **Memory leaks**: Be sure to detach observers when they are no longer needed (or use weak references).
2. **Unexpected updates**: Observers don't know about each other, and can cause a cascade of updates.

## 5. Structural Template (Java)

```java
public interface EventListener {
    void update(String eventType, File file);
}

public class EventManager {
    private final Map<String, List<EventListener>> listeners = new HashMap<>();
    public void subscribe(String eventType, EventListener listener) { /* ... */ }
    public void notify(String eventType, File file) {
        for (var listener : listeners.get(eventType)) {
            listener.update(eventType, file);
        }
    }
}
```
