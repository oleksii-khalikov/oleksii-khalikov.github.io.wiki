## Design Pattern Documentation: GoF Creational: Singleton

### 1. Pattern Name

**Singleton**

Singleton is a creational design pattern that ensures a class has only one instance, while providing a global access point to this instance. As a common term, "Singleton" allows developers to quickly identify components that control access to a shared resource, such as configuration or a database connection pool.

### 2. Problem

The Singleton pattern solves two related problems simultaneously, which is the reason for its controversy and violation of SRP:

1.  **Guarantee of a single instance:** A system often needs objects that must exist in a single instance to control access to limited resources (e.g., a DB connection, logger, or environment settings). A traditional constructor cannot provide this guarantee, as a `new` call by definition always returns a new object.
2.  **Safe global access:** It is necessary to provide a convenient, global access point to this single instance from any part of the program. If simple global variables are used for this, there is a risk that code could accidentally overwrite the reference to this important object, leading to system failure.

### 3. Solution

The key idea of the Singleton pattern is to **prohibit object creation from the outside** and **control its instantiation from within**. This is achieved by turning the class into a self-managing factory for its single instance.

**Main mechanisms:**

1.  **Private constructor:** The class constructor is made private, which makes it impossible for client code to use the `new` operator.
2.  **Static `getInstance()` method:** A public static method is created, which is the single access point to the object. This method implements **Lazy Initialization**: on the first call, it creates a single instance, stores it in a static field, and on all subsequent calls, returns the already saved object.

To ensure correct operation in a multithreaded environment, special handling is required to avoid creating multiple instances (race condition).

#### 3.1. UML Class Diagram (PlantUML)

The diagram displays the main elements of the Singleton pattern, where the **DatabaseConnectionSingleton** class acts as a Singleton, controlling access to a shared resource.

```plantuml
@startuml
class DatabaseConnectionSingleton << (S,#FF7700) Singleton >> {
    -static instance: DatabaseConnectionSingleton
    --
    -DatabaseConnectionSingleton()
    {static} +getInstance(): DatabaseConnectionSingleton
    +query(sql: String): ResultSet
}
@enduml
```

#### 3.2. Pseudocode

The provided pseudocode demonstrates a lazy initialization algorithm with multithreading protection (Double-Checked Locking, which meets the requirements of the source).

```pseudocode
class DatabaseConnectionSingleton is
    // Field for storing the single instance
    private static field instance: DatabaseConnectionSingleton

    // Private constructor prohibits direct creation
    private constructor DatabaseConnectionSingleton() is
        // Initialization of connection to DB
    
    // Static method for controlled access
    public static method getInstance(): DatabaseConnectionSingleton is
        if (DatabaseConnectionSingleton.instance == null) then
            // Acquire thread lock
            acquireThreadLock()
            // Re-check for null to avoid race condition
            if (DatabaseConnectionSingleton.instance == null) then
                DatabaseConnectionSingleton.instance = new DatabaseConnectionSingleton()
        return DatabaseConnectionSingleton.instance
    
    public method query(sql) is
        // Logic for executing Singleton's business function
```

#### 3.3. Code Example (Java Implementation)

Although DCL or Initialization-on-demand holder idiom are often used for thread safety, the provided example demonstrates the classic DCL mechanism, which corresponds to the concept described in the sources, using `volatile` for correct publication of changes.

```java
package com.architect.infrastructure.database;

// Singleton should be final, as its logic is controlled from within and not intended for inheritance.
public final class DatabaseManager { 
    
    // Using volatile guarantees correct object publication after initialization
    private static volatile DatabaseManager instance;

    /**
     * Private constructor that prohibits instantiation from outside.
     */
    private DatabaseManager() {
        // This block contains resource-intensive setup,
        // which should be performed only once.
        if (instance != null) {
            // Protection against reflection (though there are more reliable methods)
            throw new IllegalStateException("Singleton already instantiated.");
        }
        System.out.println("LOG: Initializing permanent database connection pool...");
    }

    /**
     * Global access point to the single instance.
     * Implements lazy initialization and thread safety (Double-Checked Locking).
     * @return the single instance of DatabaseManager.
     */
    public static DatabaseManager getInstance() {
        // First check (without locking) for speed.
        if (instance == null) {
            // Lock only on first creation.
            synchronized (DatabaseManager.class) {
                // Second check to ensure another thread did not create the object
                // while the current thread was waiting for the lock.
                if (instance == null) {
                    instance = new DatabaseManager();
                }
            }
        }
        return instance;
    }

    /**
     * Example of Singleton's business functionality (resource access control).
     */
    public void executeQuery(String sql) {
        // Logic for using a single DB connection
        if (sql.isBlank()) {
            throw new IllegalArgumentException("SQL query cannot be blank.");
        }
        System.out.printf("DB LOG: Executed [%s] on shared resource.\n", sql);
    }
}
```

#### 3.4. Step-by-Step Instructions (How to Implement)

Creating and using the Singleton pattern:

1.  **Add a private static field:** Add a private static field to the class to store the single Singleton instance.
2.  **Create a public static method:** Declare a public static method, e.g., `getInstance()`, which will be the only way to get an instance.
3.  **Implement lazy initialization:** Inside the static method, implement "Lazy Initialization": on the first call, create a new object and save it in the static field. On all subsequent calls, return the cached instance.
4.  **Ensure thread safety:** If the system is multithreaded, add a synchronization mechanism (e.g., `synchronized` block or DCL) to prevent multiple instances from being created by different threads.
5.  **Privatize the constructor:** Make the class constructor private to prevent client code from using the `new` operator.
6.  **Replace constructor calls:** Review client code and replace all direct Singleton constructor calls with calls to its static `getInstance()` method.

### 4. Consequences

#### Pros

1. **Guaranteed single instance:** The pattern guarantees that only one instance of a class exists.
2. **Controlled global access:** Provides a global but safe access point to the instance, protecting it from unauthorized overwriting.
3. **Lazy initialization:** The object is created only when it is first requested, which saves system resources at program startup.
4. **Serves as a Facade:** Often used to implement a Facade to a complex subsystem, hiding the object creation mechanism.

#### Cons/Trade-offs

1. **Violation of SRP:** The pattern violates the Single Responsibility Principle (SRP), as it solves two problems (guarantee of uniqueness and global access), not one.
2. **Testing difficulty:** Singleton objects are extremely difficult to test because the private constructor and static methods make it difficult to create mock objects. Many testing frameworks rely on inheritance, which cannot be applied to classes with private constructors and static methods.
3. **Need for synchronization:** Special handling in a multithreaded environment (locking) is required to avoid race conditions, which can complicate the code and affect performance on the first access.
4. **Masking bad design:** Using a Singleton can hide excessive coupling between program components that know too much about each other.
5. **Serialization issues:** Singleton instances, especially in distributed systems, are difficult to serialize/deserialize, which can lead to the creation of additional instances, violating the uniqueness guarantee.

---

# LLM Agent RuleSet: Singleton (Creational Pattern)

## 1. Recognition & Application Triggers

### 1.1. Problem Context
- A class must have exactly one instance, and it must be accessible to clients from a well-known access point.
- Need to control access to a shared resource (DB connection, config).

### 1.2. Triggers
- Use when there must be exactly one instance of a class, and it must be accessible to clients from a well-known access point.
- Use when the sole instance should be extensible by subclassing.

## 2. Implementation Guidelines

### 2.1. Structural Rules
1. **Private Constructor**: Prevent direct instantiation from outside.
2. **Static Instance Field**: Store the single instance.
3. **Public Static Getter**: Provide a global access point and implement lazy initialization.
4. **Thread Safety**: Use Double-Checked Locking or other mechanisms in multithreaded environments.

### 2.2. Java 21 & Coding Standards
- Use `interface` for abstractions and contracts.
- Use `record` for DTOs, Value Objects, and immutable messages.
- Use `var` for local variables where readability is preserved.
- **Strictly avoid `null`**: Use `Optional<T>` or empty collections.
- Use **Constructor Injection** exclusively; field injection is forbidden.
- Use **Switch Expressions** and **Pattern Matching** where applicable.
- Use **Text Blocks** (`"""`) for multi-line strings (SQL, etc.).

## 3. SOLID & GRASP Compliance

- High Cohesion: Singleton manages its own lifecycle.
- Pure Fabrication: Singleton is often used as a pure fabrication to manage global state.

## 4. Mandatory Constraints for LLM

1. **Testing Difficulty**: Singletons can make unit testing hard. Consider using Dependency Injection instead of direct global access.
2. **Violation of SRP**: Singleton often takes on two responsibilities (uniqueness and business logic).

## 5. Structural Template (Java)

```java
public final class Database {
    private static volatile Database instance;
    private Database() {}
    public static Database getInstance() {
        if (instance == null) {
            synchronized (Database.class) {
                if (instance == null) instance = new Database();
            }
        }
        return instance;
    }
}
```
