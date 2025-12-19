## Design Pattern Documentation: GoF Structural: Flyweight | Cache

### 1. Pattern Name

**Flyweight**. Also known as **Cache**.

This pattern is a structural pattern that allows fitting more objects into available RAM by sharing common parts of state between multiple objects.

Using the term "Flyweight" in professional communication instantly signals an architectural decision aimed at **memory optimization** by separating the internal and external states of objects, which is key for resource management in Enterprise systems.

### 2. Problem

**Problem:** How to support a huge number of objects that barely fit into available RAM when these objects contain a lot of duplicated data?

A typical, recurring problem is a situation where an application creates a large number of similar objects (e.g., graphical particles, trees on a map, text characters). Each of these objects has:
1.  **Unique state (Extrinsic State):** Data that changes over time and is unique to each instance (e.g., X/Y coordinates, speed).
2.  **Duplicated state (Intrinsic State):** Large volumes of data that are identical for many objects of the same type (e.g., color, texture, model, sprite).

Storing this duplicated data in each object leads to **RAM exhaustion**. Without the Flyweight pattern, the program can crash due to insufficient RAM, especially on less powerful systems.

### 3. Solution

The key idea is to **stop storing the external (unique) state in the Flyweight object itself**. Instead, the external state is passed as a parameter to the Flyweight's methods, while the internal (shared) state remains inside the object, which can be reused.

Thus, the Flyweight pattern provides for:
1.  **State Separation:** Extracting immutable, shared data (Intrinsic State) into a small number of **Flyweight** objects, and moving unique, variable data (Extrinsic State) into **Context** classes.
2.  **Sharing:** Creating a **Flyweight Factory** that manages a pool of existing objects. When a client requests an object, the factory looks for it in the pool by its intrinsic state. If the object is found, it is returned; otherwise, a new one is created.
3.  **Encapsulation:** The Flyweight object should be **immutable** to ensure its safe sharing in different contexts.

The Flyweight Factory is an example of **Pure Fabrication**, created to manage the object pool and achieve low coupling in creation logic.

#### 3.1. UML Class Diagram (PlantUML)

The diagram displays the roles of Flyweight, ConcreteFlyweight, Context (stores Extrinsic State), and FlyweightFactory (Pure Fabrication), which manages the object pool.

```plantuml
@startuml
!pragma layout smetana

package "com.architect.domain.model" {
    // Intrinsic State (Shared data) - Immutable Value Object
    record TreeType << Value Object >> {
        + name: String
        + color: String
        + texture: String
    }

    interface TreeFlyweight {
        + draw(canvas: Canvas, x: int, y: int): void
    }

    class ActualTreeFlyweight implements TreeFlyweight {
        - type: TreeType // Intrinsic state
        + draw(canvas: Canvas, x: int, y: int): void
    }
    
    // Extrinsic State (Unique data) and reference to Flyweight
    class Tree << Context >> {
        - x: int
        - y: int
        - flyweight: TreeFlyweight
        + Tree(x, y, name, color, texture)
        + draw(canvas: Canvas): void
    }
    class Canvas
}

package "com.architect.infrastructure.factory" {
    class TreeFlyweightFactory << Pure Fabrication >> {
        - pool: Map<TreeType, TreeFlyweight> {static}
        + getTreeType(name, color, texture): TreeFlyweight {static}
    }
}

Tree --> TreeFlyweight : uses >

TreeFlyweightFactory ..> ActualTreeFlyweight : creates
TreeFlyweightFactory "1" *-- "many" TreeType : cache key
TreeFlyweightFactory .down.> TreeFlyweight : returns

@enduml
```

#### 3.2. Pseudocode

The pseudocode demonstrates the logic of creating and caching Flyweight objects in a factory.

```pseudocode
// Structure for extrinsic state
// In Context: x, y, speed

// Flyweight object contains only intrinsic state
class ConcreteTreeFlyweight implements TreeFlyweight is
    private field type: TreeType

    constructor ConcreteTreeFlyweight(type: TreeType) is
        this.type = type

    // Operation that accepts unique data (Extrinsic State)
    public method draw(canvas: Canvas, x: int, y: int) is
        // Use intrinsic (type) and extrinsic (x, y) states
        print("Drawing " + type.name + " at (" + x + ", " + y + ")")

class TreeFlyweightFactory is
    // Use intrinsic state (TreeType) as cache key
    private static field pool: Map<TreeType, TreeFlyweight>

    // Static method for controlled access to Flyweight objects
    public static method getTreeType(name: String, color: String, texture: String): TreeFlyweight is
        var key = new TreeType(name, color, texture)
        
        // 1. Check for presence in the pool
        if (pool.containsKey(key)) then
            return pool.get(key)
        else
            // 2. If absent, create and cache
            var newFlyweight = new ConcreteTreeFlyweight(key)
            pool.put(key, newFlyweight)
            return newFlyweight
        endif
        
class TreeContext is
    // Unique extrinsic state
    private field x: int
    private field y: int

    // Reference to shared object (Intrinsic State)
    private field flyweight: TreeFlyweight

    constructor TreeContext(x: int, y: int, name: String, color: String, texture: String) is
        this.x = x
        this.y = y
        // Get Flyweight via Factory
        this.flyweight = TreeFlyweightFactory.getTreeType(name, color, texture)
    
    public method render(canvas: Canvas) is
        // Delegate work, passing extrinsic state
        this.flyweight.draw(canvas, this.x, this.y)
```

#### 3.3. Code Example (Java Implementation)

```java
// ----------------------------------------------------------------------
// DOMAIN LAYER (Intrinsic State and Flyweight Interface)
// ----------------------------------------------------------------------
package com.architect.domain.model;

import java.util.Objects;

/**
 * TreeType (Intrinsic State) - Shared, immutable internal state.
 * Using a record to ensure immutability.
 */
public record TreeType(String name, String color, String texture) {}

/**
 * TreeFlyweight Interface - Accepts extrinsic state.
 */
public interface TreeFlyweight {
    // x and y are extrinsic state
    void draw(Canvas canvas, int x, int y); 
}

/**
 * ActualTreeFlyweight - Concrete Flyweight.
 */
class ActualTreeFlyweight implements TreeFlyweight {
    // Internal state is stored and immutable.
    private final TreeType type;

    public ActualTreeFlyweight(TreeType type) {
        this.type = Objects.requireNonNull(type, "TreeType cannot be null.");
    }

    @Override
    public void draw(Canvas canvas, int x, int y) {
        // Using intrinsic state (type) along with extrinsic (x, y)
        System.out.printf("Drawing %s tree (Color: %s) at (%d, %d) on %s\n", 
                          type.name(), type.color(), x, y, canvas.name());
    }
}

// ----------------------------------------------------------------------
// INFRASTRUCTURE LAYER (Flyweight Factory - Pure Fabrication)
// ----------------------------------------------------------------------
package com.architect.infrastructure.factory;

import com.architect.domain.model.ActualTreeFlyweight;
import com.architect.domain.model.TreeFlyweight;
import com.architect.domain.model.TreeType;

import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;
import java.util.Objects;

/**
 * TreeFlyweightFactory - A factory that manages a pool of Flyweight objects.
 * Adheres to SRP: single responsibility is to manage cache and create Flyweights.
 */
public class TreeFlyweightFactory {
    private static final Map<TreeType, TreeFlyweight> pool = new ConcurrentHashMap<>();

    // Prohibit instantiation as this is a static factory
    private TreeFlyweightFactory() {}

    /**
     * Returns a shared Flyweight, or creates a new one.
     * Search criterion is the Intrinsic State (name, color, texture).
     */
    public static TreeFlyweight getTreeType(String name, String color, String texture) {
        var typeKey = new TreeType(
            Objects.requireNonNull(name), 
            Objects.requireNonNull(color), 
            Objects.requireNonNull(texture)
        );

        // Atomic check and creation.
        return pool.computeIfAbsent(typeKey, ActualTreeFlyweight::new);
    }
}

// ----------------------------------------------------------------------
// APPLICATION/CONTEXT LAYER (Context - Aggregates Extrinsic State)
// ----------------------------------------------------------------------
package com.architect.application.context;

import com.architect.domain.model.TreeFlyweight;
import com.architect.infrastructure.factory.TreeFlyweightFactory;

/**
 * Tree - Context object that stores extrinsic state (x, y) 
 * and a reference to the shared Flyweight.
 */
public class Tree {
    private final int x; // Extrinsic State
    private final int y; // Extrinsic State
    private final TreeFlyweight flyweight; // Intrinsic State Reference

    /**
     * Constructor. The context receives unique coordinates and keys to 
     * obtain a shared Flyweight object.
     */
    public Tree(int x, int y, String name, String color, String texture) {
        this.x = x;
        this.y = y;
        
        // Getting Flyweight from factory (DIP).
        this.flyweight = TreeFlyweightFactory.getTreeType(name, color, texture);
    }
    
    // Canvas class (POJO/Value Object)
    public record Canvas(String name) {}

    /**
     * Delegates operation to Flyweight, passing extrinsic state (x, y).
     */
    public void draw(Canvas canvas) {
        flyweight.draw(canvas, x, y);
    }
}

// ----------------------------------------------------------------------
// APPLICATION RUNNER (Client)
// ----------------------------------------------------------------------
package com.architect;

import com.architect.application.context.Tree;
import com.architect.application.context.Tree.Canvas;

import java.util.ArrayList;
import java.util.List;

public class ApplicationRunner {
    public static void main(String[] args) {
        var forest = new TreeManager(new Canvas("Forest Simulation v1.0"));
        
        // Creating 1000 Tree (Context) objects that will share only 2 Flyweight objects
        for (int i = 0; i < 1000; i++) {
            if (i % 2 == 0) {
                // Intrinsic state (Oak, Green) will be shared
                forest.plantTree(i, i * 2, "Oak", "Green", "Rough");
            } else {
                // Intrinsic state (Maple, Red) will be shared
                forest.plantTree(i, i * 3, "Maple", "Red", "Smooth");
            }
        }
        
        System.out.println("\n--- Drawing trees (Only 2 Flyweights were created) ---");
        // Demonstrate only the first 5 trees
        forest.drawForest(); 
    }
    
    /**
     * TreeManager - A client that manages context objects.
     */
    static class TreeManager {
        private final Canvas canvas;
        private final List<Tree> trees = new ArrayList<>();

        public TreeManager(Canvas canvas) {
            this.canvas = canvas;
        }

        public void plantTree(int x, int y, String name, String color, String texture) {
            // Context (Tree) stores Extrinsic State (x, y)
            trees.add(new Tree(x, y, name, color, texture));
        }

        public void drawForest() {
            trees.stream() 
                 .limit(5)
                 .forEach(tree -> tree.draw(canvas));
        }
    }
}
```

#### 3.4. Step-by-Step Instructions (How to Implement)

1.  **Analyze Class and Separate State:** Identify the class to be optimized and divide its fields into **intrinsic state** (shared, immutable data) and **extrinsic state** (unique, variable data).
2.  **Create Flyweight Interface:** Declare a Flyweight interface containing methods that depend on both types of state. These methods must accept extrinsic state as parameters.
3.  **Create Intrinsic State Object:** Create a class or `record` (as an immutable Value Object) to encapsulate the intrinsic state. This will be the cache key.
4.  **Implement ConcreteFlyweight:** Create a `ConcreteFlyweight` class that implements the Flyweight interface and stores an intrinsic state object. Ensure the Flyweight object is **immutable**.
5.  **Create Flyweight Factory (Pure Fabrication):** Create a factory class responsible for managing a pool (cache) of Flyweight objects. The factory must check if a Flyweight with the required intrinsic state exists, and only create a new one if it doesn't.
6.  **Create Context:** Create a Context class (in our example, `Tree`) that will store the extrinsic state as its fields and a reference to the shared Flyweight object. The Context class takes on the role of a Flyweight client.
7.  **Initialize Client:** Change the client code so that it no longer creates objects directly. Instead, the client should call the Flyweight Factory to get a shared object and use it to create Context objects.

### 4. Consequences

#### Pros

1.  **RAM Savings:** The main advantage, as it significantly reduces the amount of duplicated data in memory through sharing.
2.  **High Cohesion and SRP:** The pattern allows separating logic related to state management and caching into specialized classes (Flyweight Factory), while domain objects (Context) focus on their unique data.
3.  **Low Coupling:** The client interacts with the Flyweight via an interface and does not depend on its concrete implementation, and the Flyweight does not depend on concrete Context classes, as extrinsic state is passed parametrically.
4.  **Resilience to Change (OCP):** Changing how extrinsic state is stored (e.g., changing coordinates) does not require modification of Flyweight objects.

#### Cons/Trade-offs

1.  **Increased Code Complexity:** Introducing a Factory, Interfaces, and separating state into intrinsic/extrinsic significantly increases the total number of classes and complicates the architecture. This can be over-engineering for simple applications.
2.  **RAM vs. CPU Trade-off:** There can be a trade-off of RAM for CPU cycles, as extrinsic state must be constantly computed or passed as method arguments.
3.  **Comprehension Complexity:** Separating the state of one entity into several classes (Flyweight + Context) complicates understanding for new team members why the object's state was separated in this way.
4.  **Mandatory Immutability:** Flyweight objects must be immutable. If the intrinsic state is mistakenly changed, it will corrupt all Context objects that use this shared Flyweight.

---

# LLM Agent RuleSet: Flyweight (Structural Pattern)

## 1. Recognition & Application Triggers

### 1.1. Problem Context
- Application needs to create a huge number of objects that consume too much RAM.
- Objects contain a lot of duplicated (intrinsic) data.
- Memory exhaustion on low-resource systems.

### 1.2. Triggers
- Use when an application uses a large number of objects.
- Use when storage costs are high because of the quantity of objects.
- Use when most object state can be made extrinsic.

## 2. Implementation Guidelines

### 2.1. Structural Rules
1. **Separate State**: Identify Intrinsic (shared, constant) and Extrinsic (unique, variable) state.
2. **Define Flyweight**: A class that stores the intrinsic state. It must be immutable.
3. **Create Flyweight Factory**: Manages a pool of Flyweight objects and ensures they are shared.
4. **Define Context**: Stores the extrinsic state and a reference to a Flyweight object.

### 2.2. Java 21 & Coding Standards
- Use `interface` for abstractions and contracts.
- Use `record` for DTOs, Value Objects, and immutable messages.
- Use `var` for local variables where readability is preserved.
- **Strictly avoid `null`**: Use `Optional<T>` or empty collections.
- Use **Constructor Injection** exclusively; field injection is forbidden.
- Use **Switch Expressions** and **Pattern Matching** where applicable.
- Use **Text Blocks** (`"""`) for multi-line strings (SQL, etc.).

## 3. SOLID & GRASP Compliance

- Pure Fabrication: Flyweight Factory is a pure fabrication for resource management.
- Immutability: Ensuring intrinsic state cannot be changed is critical for safe sharing.
- High Cohesion: Group related intrinsic state in the flyweight.

## 4. Mandatory Constraints for LLM

1. **Extrinsic State Management**: The client or a context object must provide extrinsic state to the flyweight.
2. **Thread Safety**: The flyweight factory and the flyweights themselves must be thread-safe if shared.

## 5. Structural Template (Java)

```java
public record TreeType(String name, String color, String texture) {}

public class TreeFlyweight {
    private final TreeType type;
    public TreeFlyweight(TreeType type) { this.type = type; }
    public void draw(Canvas canvas, int x, int y) { /* draw using type at x,y */ }
}

public class TreeFactory {
    private static final Map<TreeType, TreeFlyweight> treeTypes = new HashMap<>();
    public static TreeFlyweight getTreeType(String name, String color, String texture) {
        var type = new TreeType(name, color, texture);
        return treeTypes.computeIfAbsent(type, k -> new TreeFlyweight(k));
    }
}
```
