## Design Pattern Documentation: GoF Behavioral: Iterator | Cursor

### 1. Pattern Name

**Iterator**. Also known as **Cursor**.

This pattern belongs to the behavioral patterns of GoF. Its purpose is to define a mechanism for traversing collection elements without exposing its internal representation to the client (e.g., whether it's a list, stack, tree, or graph). Using the term "Iterator" in communication instantly signals the extraction of traversal logic into a separate object, ensuring high flexibility and adherence to encapsulation principles.

### 2. Problem

The problem solved by the Iterator pattern is **high coupling** between client code and the internal structure of collections.

1.  **Blurring of Responsibility (SRP Violation):** Collections can have a complex internal structure (e.g., trees or graphs). If traversal algorithms (e.g., depth-first or breadth-first search) are built directly into the collection class, it blurs its primary responsibility — efficient data storage.
2.  **Complexity of Traversing Variable Structures:** For complex data structures (e.g., trees), several different traversal algorithms may be needed, and adding new algorithms leads to bloat of the main collection class (violating OCP and SRP).
3.  **High Client Coupling:** Client code that needs to work with different collections is forced to be tied to specific collection classes and their unique access methods.

### 3. Solution

The key idea is to **extract traversal behavior** (the algorithm) into an independent object — the **Iterator**.

The Iterator is a separate object that encapsulates traversal details (e.g., current position), allowing multiple iterators to simultaneously and independently traverse the same collection. All iterators must implement a single interface (e.g., `hasNext()`, `getNext()`), which makes client code compatible with any type of collection or traversal algorithm.

The collection itself must provide a **factory method** (`createIterator()`) that returns an Iterator object compatible with its structure. Thus, the client works only with `Collection` and `Iterator` interfaces, without knowing the concrete classes, which ensures low coupling.

#### 3.1. UML Class Diagram (PlantUML)

The diagram displays the main roles: `Component` (the interface that unites the Collection), `ConcreteCollection`, `Iterator` (traversal interface), `ConcreteIterator`.

```plantuml
@startuml
!theme mars

interface Iterator<T> {
    + hasNext(): boolean
    + next(): T
}

interface CustomCollection<T> {
    + createIterator(): Iterator<T>
}

class ConcreteCollection<T> implements CustomCollection<T> {
    - elements: List<T>
    + getElements(): List<T>
    --
    + createIterator(): Iterator<T> 
}

class ListIterator<T> implements Iterator<T> {
    - collection: ConcreteCollection<T>
    - currentIndex: int
    --
    + ListIterator(collection: ConcreteCollection<T>)
    + hasNext(): boolean
    + next(): T
}

' Relationships
CustomCollection <|-- ConcreteCollection
Iterator <|-- ListIterator

' Collection aggregates elements and creates Iterator
ConcreteCollection "1" o-- "*" T : stores
ConcreteCollection ..> Iterator : creates (Factory Method)
ListIterator "1" *-- "1" ConcreteCollection : uses (reference to aggregate)

note right of ListIterator: Encapsulates traversal logic and state (currentIndex)
note top of ConcreteCollection: Implements Factory Method to create iterator
@enduml
```

#### 3.2. Pseudocode

The pseudocode demonstrates how a Collection (as a Creator) creates a specific Iterator, and how the Client interacts exclusively with the Iterator interface:

```pseudocode
// 1. Iterator Interface
interface ProfileIterator is
    method getNext(): Profile
    method hasMore(): bool

// 2. Concrete Iterator (e.g., for traversing Facebook friends)
class FacebookIterator implements ProfileIterator is
    private field network: Facebook
    private field cache: array of Profile
    private field currentPosition: int = 0
    
    constructor FacebookIterator(network: Facebook) is
        this.network = network
        // Initialization or lazy loading of cache
        this.cache = network.fetchProfiles("friends")
    
    method getNext() is
        if hasMore() then
            result = this.cache[currentPosition]
            currentPosition++
            return result
        else
            throw NoSuchElementException
        
    method hasMore() is
        return currentPosition < cache.length

// 3. Collection Interface (Social Network)
interface SocialNetwork is
    method createFriendsIterator(profileId): ProfileIterator

// 4. Client Code (Spammer/Service)
class NotificationService is
    method send(iterator: ProfileIterator, message: string) is
        while (iterator.hasMore()) do
            profile = iterator.getNext()
            System.sendEmail(profile.getEmail(), message)
```

#### 3.3. Code Example (Java Implementation)

```java
package domain.model;

import java.util.List;
import java.util.Optional;

// 1. Abstract Product / Data Carrier
public record Profile(String id, String email, String name) {}

// 2. Iterator Interface
public interface ProfileIterator {
    // + hasNext(): boolean (checks if there are more elements)
    boolean hasNext();

    // + next(): T (returns the next element)
    Optional<Profile> next(); 
}

// 3. Collection Interface
// Responsible for providing a factory method
public interface ProfileCollection {
    ProfileIterator createIterator();
    ProfileIterator createCoworkersIterator(); // Example of a variant traversal
}

// 4. Concrete Iterator
// Encapsulates traversal logic and current state
class FriendsIterator implements ProfileIterator {
    // Using List<Profile> for simplicity, but this could be 
    // a reference to a complex structure (e.g., a tree)
    private final List<Profile> profiles;
    private int position = 0;

    // DIP: The iterator receives the data it works with, but doesn't know how it was stored
    public FriendsIterator(List<Profile> profiles) {
        this.profiles = profiles;
    }

    @Override
    public boolean hasNext() {
        return position < profiles.size();
    }

    @Override
    public Optional<Profile> next() {
        if (hasNext()) {
            var profile = profiles.get(position);
            position++;
            return Optional.of(profile);
        }
        return Optional.empty(); // Using Optional for safety
    }
}

// 5. Concrete Collection (SocialNetwork - Context)
public class FacebookSocialNetwork implements ProfileCollection {
    // Internal, hidden data structure (Intrinsic State)
    private final List<Profile> allUsers;

    public FacebookSocialNetwork(List<Profile> allUsers) {
        this.allUsers = allUsers;
    }

    // Factory method that creates a specific traversal implementation
    @Override
    public ProfileIterator createIterator() {
        // Logic that determines traversal order (e.g., only active friends)
        var friends = allUsers.stream()
                .filter(p -> p.email().endsWith("@example.com")) // Example filter
                .toList();
        
        // Return a new, isolated iterator instance
        return new FriendsIterator(friends);
    }
    
    @Override
    public ProfileIterator createCoworkersIterator() {
        // Example of another traversal algorithm (OCP)
        var coworkers = allUsers.stream()
                .filter(p -> p.email().startsWith("dev")) 
                .toList();
        return new FriendsIterator(coworkers); 
    }
}

// 6. Client
// Client depends only on the ProfileIterator interface
public class ClientService {
    // Dependency injection via interface (DIP/Low Coupling)
    public void sendNotifications(ProfileCollection network, String message) {
        // Client doesn't know if it's working with a List, Tree, or Graph.
        // It only works with the Iterator contract.
        var iterator = network.createIterator();
        
        while (iterator.hasNext()) {
            iterator.next().ifPresent(profile -> 
                System.out.printf("Sending to %s: %s%n", profile.email(), message)
            );
        }
    }
}
```

#### 3.4. Step-by-Step Instructions (How to Implement)

To successfully implement the Iterator pattern, follow these architectural steps:

1.  **Declare Iterator Interface:** Create a common traversal interface (e.g., `ProfileIterator`) that should contain a minimal set of methods needed for traversal, such as `hasNext()` and `next()`.
2.  **Declare Collection Interface:** Define a collection interface (e.g., `ProfileCollection`) that declares a **factory method** (`createIterator()`). This method must return an object of type `Iterator`.
3.  **Implement Concrete Iterators:** Create classes that implement `Iterator` (e.g., `FriendsIterator`). Each such class encapsulates a specific traversal algorithm and stores the internal traversal state (e.g., current position or cache), independently of other iterators.
4.  **Implement Concrete Collection:** The collection class (e.g., `FacebookSocialNetwork`) must implement the `Collection` interface and its `createIterator()` factory method. In this method, a new instance of a concrete iterator is created and returned, and it is usually passed a reference to the collection itself or its internal data.
5.  **Ensure Interaction via Interfaces:** Make sure that client code (e.g., `ClientService`) works with the collection and iterator **exclusively through their interfaces** (`ProfileCollection` and `ProfileIterator`). This breaks direct dependency on concrete classes, supporting DIP.
6.  **Replace Traversal Logic:** In client code, find all places where direct loops or traversal logic were used and replace them with the use of obtained Iterator objects.

### 4. Consequences

#### Pros

1.  **Single Responsibility Principle (SRP):** Traversal logic is completely separated from data storage logic in the collection, making both classes more focused and manageable.
2.  **Open/Closed Principle (OCP):** You can add new types of traversals (new `ConcreteIterator`) or new types of collections without having to change existing client code that works with interfaces.
3.  **Low Coupling:** Client code does not depend on the internal implementation details of the collection.
4.  **Parallel Traversal:** Since each Iterator object contains its own traversal state, the same collection can be traversed in parallel or traversal can be paused and resumed later.

#### Cons/Trade-offs

1.  **Increased Code Complexity:** For simple collections (e.g., `List` or `Array`), implementing separate `Iterator` and `Collection` classes can be overkill, as it increases the total number of classes.
2.  **Efficiency:** In some specialized cases, direct access to collection elements may be less efficient than using an Iterator object.
3.  **Artifact Creation:** Implementing the pattern requires introducing new classes and interfaces, which complicates the initial project structure.

---

# LLM Agent RuleSet: Iterator (Behavioral Pattern)

## 1. Recognition & Application Triggers

### 1.1. Problem Context
- Need to access elements of an aggregate object sequentially without exposing its underlying representation.
- Need to support multiple traversals of aggregate objects.
- Need to provide a uniform interface for traversing different aggregate structures.

### 1.2. Triggers
- Use to access an aggregate object's contents without exposing its internal representation.
- Use to support multiple traversals of aggregate objects.
- Use to provide a uniform interface for traversing different aggregate structures.

## 2. Implementation Guidelines

### 2.1. Structural Rules
1. **Define Iterator Interface**: Declare methods for traversing (next, hasNext).
2. **Implement Concrete Iterator**: Stores current position and traversal logic for a specific aggregate.
3. **Define Aggregate Interface**: Declares a method for creating an iterator.
4. **Implement Concrete Aggregate**: Returns an instance of the corresponding Concrete Iterator.

### 2.2. Java 21 & Coding Standards
- Use `interface` for abstractions and contracts.
- Use `record` for DTOs, Value Objects, and immutable messages.
- Use `var` for local variables where readability is preserved.
- **Strictly avoid `null`**: Use `Optional<T>` or empty collections.
- Use **Constructor Injection** exclusively; field injection is forbidden.
- Use **Switch Expressions** and **Pattern Matching** where applicable.
- Use **Text Blocks** (`"""`) for multi-line strings (SQL, etc.).

## 3. SOLID & GRASP Compliance

- Single Responsibility Principle (SRP): Move traversal logic out of the aggregate class.
- Open/Closed Principle (OCP): New types of collections and iterators can be added without breaking existing code.
- Polymorphism: Client uses the Iterator interface regardless of the collection type.

## 4. Mandatory Constraints for LLM

1. **Fail-fast vs Fail-safe**: Decide how to handle concurrent modifications to the collection during iteration.
2. **State management**: The iterator must maintain its own state (e.g., current index).

## 5. Structural Template (Java)

```java
public interface Iterator<T> {
    T next();
    boolean hasNext();
}

public class ListIterator<T> implements Iterator<T> {
    private final List<T> list;
    private int index = 0;
    public ListIterator(List<T> list) { this.list = list; }
    @Override public boolean hasNext() { return index < list.size(); }
    @Override public T next() { return list.get(index++); }
}
```
