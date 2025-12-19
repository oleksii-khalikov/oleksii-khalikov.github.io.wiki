## Design Pattern Documentation: GoF Creational: Prototype | Clone

### 1. Pattern Name

**Prototype**. Also known as **Clone**.

This is a creational design pattern that allows creating copies of existing objects without tying the copying code to their concrete classes. In professional dialogue, using the term "Prototype" immediately indicates a mechanism where an object initiates its own copying (cloning), ensuring the client code's independence from its constructor details.

### 2. Problem

The problem is the need to create an exact copy of an object without exposing its internal structure and without creating excessive client code dependency on the specific class being cloned.

Typical difficulties include:

1.  **Violation of Encapsulation (Information Hiding):** Traditional copying ("from the outside") requires access to all fields of the original object, including private ones. This is not always possible, and if it is, it makes the class fragile and violates encapsulation.
2.  **High Coupling:** Client code that creates a copy must know the concrete class of the object to use the `new` operator. This makes it impossible to work with objects through a common interface if their concrete type is unknown in advance (e.g., when a method accepts an `Object` that only implements `Prototype`).
3.  **Subclassing Explosion:** When a complex object has dozens of fields and hundreds of possible configurations (e.g., complex trees or graphical structures), cloning pre-configured prototypes is a more flexible alternative than creating countless subclasses for each configuration.

### 3. Solution

The key idea is to **delegate the cloning process to the object itself** (the prototype). Each class to be cloned must implement a common `Prototype` interface (usually with a single `clone()` method). The cloning mechanism is implemented as follows:

1.  **Common Interface:** A `Prototype` interface is introduced (or, by Java tradition, `Cloneable` with an overridden `clone()`).
2.  **Prototype Constructor:** Each concrete prototype class defines a special constructor that accepts an instance of the same class as an argument. This constructor is responsible for copying the values of all fields (including private ones, which are accessible within the class).
3.  **`clone()` Method:** The `clone()` implementation calls the prototype constructor, passing `this` as an argument: `return new ConcretePrototype(this)`.

Thus, client code interacts exclusively with the `Prototype` interface, ensuring **Low Coupling** and adherence to the **Information Expert (GRASP)** principle, as the logic for copying state is located in the class that owns that state.

#### 3.1. UML Class Diagram (PlantUML)

The diagram shows the pattern's structure, where AbstractShape is the base prototype class defining cloning logic, and ShapeRegistry (often implemented as a Singleton) serves as an access point to pre-configured objects.

```plantuml
@startuml
!pragma layout smetana
skinparam classAttributeIconSize 0
skinparam defaultFontName "Arial"

interface ShapePrototype <<Component>> {
    + clone(): ShapePrototype
}

abstract class AbstractShape {
    # String id
    # Color color
    --
    + AbstractShape(source: AbstractShape)
    + AbstractShape(id: String, color: Color)
    + clone(): ShapePrototype
}

class Circle {
    - int radius
    --
    + Circle(source: Circle)
    + clone(): ShapePrototype
    + draw(): void
}

class Rectangle {
    - Dimensions dimensions
    --
    + Rectangle(source: Rectangle)
    + clone(): ShapePrototype
    + draw(): void
}

class ShapeRegistry << Singleton >> {
    - Map<String, ShapePrototype> prototypes
    --
    + get(key: String): ShapePrototype
    + add(key: String, prototype: ShapePrototype)
}

ShapePrototype <|.. AbstractShape : <<implements>>
AbstractShape <|-- Circle : <<extends>>
AbstractShape <|-- Rectangle : <<extends>>
ShapeRegistry o-- ShapePrototype : stores

Client --> ShapeRegistry : requests prototype

hide AbstractShape fields
hide AbstractShape methods
hide Circle fields
hide Rectangle fields
@enduml
```

#### 3.2. Pseudocode

The pseudocode demonstrates the key idea — implementing a copy constructor (for copying private fields) and a polymorphic `clone()` method.

```pseudocode
// 1. Prototype Interface
interface ShapePrototype is
    method clone(): ShapePrototype

// 2. Base Abstract Prototype
abstract class AbstractShape implements ShapePrototype is
    protected field id: UUID
    protected field color: String

    // Constructor: Initialization of new objects
    constructor AbstractShape(id: UUID, color: String) is
        this.id = id
        this.color = color

    // Prototype Constructor: Copying state
    constructor AbstractShape(source: AbstractShape) is
        this.id = new UUID() // Variation: New ID for the copy
        this.color = source.color

// 3. Concrete Prototype (e.g., Rectangle)
class Rectangle extends AbstractShape is
    private field width: int
    private field height: int

    // Prototype Constructor (calls parent constructor to copy base state)
    constructor Rectangle(source: Rectangle) is
        super(source) // Copies ID and color
        this.width = source.width
        this.height = source.height

    // Implementation of polymorphic cloning
    method clone(): ShapePrototype is
        return new Rectangle(this)

// 4. Client Code (Registry Management)
class ApplicationConfigurator is
    private field registry: ShapeRegistry

    method initializePrototypes() is
        // Create and register a pre-configured prototype
        prototype = new Rectangle(initialId, "Red", 100, 50)
        registry.add("LargeRedRectangle", prototype)

    method executeBusinessLogic() is
        // Client code gets a copy without knowing the concrete Rectangle class
        var clone = registry.get("LargeRedRectangle").clone()
        clone.resize(200, 100) // Change the copy without affecting the prototype in the registry
```

#### 3.3. Code Example (Java Implementation)

```java
package com.architect.domain.model;

import java.util.UUID;

// Value Object for color (Immutable)
record Color(int r, int g, int b) {}

// Value Object for dimensions (Immutable)
record Dimensions(int width, int height) {
    public Dimensions {
        if (width <= 0 || height <= 0) {
            throw new IllegalArgumentException("Dimensions must be positive.");
        }
    }
}

// =========================================================
// DOMAIN LAYER - PROTOTYPE INTERFACE
// =========================================================

public interface ShapePrototype {
    // Polymorphic clone method
    ShapePrototype clone();
    void draw(); // For behavior demonstration
}

// =========================================================
// DOMAIN LAYER - ABSTRACT PROTOTYPE
// =========================================================

abstract class AbstractShape implements ShapePrototype {
    // Private fields, accessible for copying only within the class/constructor
    private final UUID id;
    private Color color;

    // 1. Constructor for creating a new object
    protected AbstractShape(UUID id, Color color) {
        this.id = id;
        this.color = color;
    }

    // 2. PROTOTYPE CONSTRUCTOR: Accepts an existing object for copying
    protected AbstractShape(AbstractShape source) {
        // Copying private fields. Generate a new ID to avoid God Object / persistence errors
        this.id = UUID.randomUUID(); 
        this.color = source.color; // Shallow copy of immutable Value Object
    }

    // Getters to adhere to Rich Domain Model
    public UUID getId() { return id; }
    public Color getColor() { return color; }

    @Override
    public abstract void draw();
}

// =========================================================
// DOMAIN LAYER - CONCRETE PROTOTYPES
// =========================================================

final class Circle extends AbstractShape {
    private final int radius;

    // Normal constructor
    public Circle(UUID id, Color color, int radius) {
        super(id, color);
        this.radius = radius;
    }

    // Clone constructor
    private Circle(Circle source) {
        super(source); // Copy base fields
        this.radius = source.radius;
    }

    @Override
    public ShapePrototype clone() {
        // Delegate new object creation to the internal constructor
        return new Circle(this); 
    }

    @Override
    public void draw() {
        System.out.printf("Drawing Circle %s with radius %d and color %s.%n", 
            getId(), radius, getColor());
    }
}

final class Rectangle extends AbstractShape {
    private Dimensions dimensions;

    public Rectangle(UUID id, Color color, Dimensions dimensions) {
        super(id, color);
        this.dimensions = dimensions;
    }

    private Rectangle(Rectangle source) {
        super(source);
        // Deep copy for Dimensions if it's a mutable object. 
        // Since Dimensions is a record (immutable), shallow copy is sufficient.
        this.dimensions = source.dimensions; 
    }

    @Override
    public ShapePrototype clone() {
        return new Rectangle(this);
    }

    @Override
    public void draw() {
        System.out.printf("Drawing Rectangle %s (%s) with color %s.%n", 
            getId(), dimensions, getColor());
    }
}

// =========================================================
// APPLICATION LAYER - PROTOTYPE REGISTRY (OPTIONAL FACTORY/CACHE)
// =========================================================

final class ShapeRegistry {
    // Registry (Cache) for storing pre-configured prototypes
    private final Map<String, ShapePrototype> prototypes;

    public ShapeRegistry() {
        this.prototypes = new HashMap<>();
        // Initialize base prototypes on startup (setup)
        initializeDefaults();
    }

    private void initializeDefaults() {
        var red = new Color(255, 0, 0);
        var blue = new Color(0, 0, 255);

        prototypes.put("DefaultCircle", new Circle(UUID.randomUUID(), red, 10));
        prototypes.put("BlueSquare", 
            new Rectangle(UUID.randomUUID(), blue, new Dimensions(50, 50)));
    }

    public void add(String key, ShapePrototype prototype) {
        prototypes.put(key, prototype);
    }

    public ShapePrototype get(String key) {
        // Get the prototype and create its copy
        var prototype = prototypes.get(key);
        if (prototype == null) {
            throw new IllegalArgumentException("Prototype not found: " + key);
        }
        // KEY MOMENT: Always return a CLONE, not the prototype itself
        return prototype.clone(); 
    }
}

// =========================================================
// CLIENT CODE / APPLICATION ENTRY
// =========================================================
class ClientApplication {
    public static void main(String[] args) {
        var registry = new ShapeRegistry();
        
        // Client requests an object by key and gets its COPY.
        // Client does not depend on Circle or Rectangle classes.
        var blueSquare = registry.get("BlueSquare"); 
        var circleCopy = registry.get("DefaultCircle");

        // Changing the copy does not affect the prototype in the registry
        blueSquare.draw(); 
        
        // Demonstration of polymorphic cloning
        ShapePrototype anotherCopy = circleCopy.clone();
        anotherCopy.draw();
        
        // Check that they are different objects, not the same instance
        System.out.println("Are they the same object? " + (circleCopy == anotherCopy)); 
    }
}
```

#### 3.4. Step-by-Step Instructions (How to Implement)

The Prototype pattern should be implemented sequentially to ensure controlled cloning:

1.  **Define Prototype Interface:** Declare a public interface (`ShapePrototype`) containing a single polymorphic `clone()` method. This method should return an object of the same type as the interface itself.
2.  **Create Copy Constructor (Prototype Constructor):** In the base prototype class (`AbstractShape`) and in all concrete prototype classes (`Circle`, `Rectangle`), create a protected (private/protected) constructor that accepts an instance of its own type as an argument. This constructor is responsible for copying the values of all fields (including private ones), ensuring encapsulation.
3.  **Implement Polymorphic `clone()`:** In each concrete class (`Circle`, `Rectangle`), implement the `clone()` method to call the copy constructor with `this` as an argument (e.g., `return new Circle(this)`). This ensures the correct type is returned and all copying logic is encapsulated.
4.  **Create Prototype Registry (optional, but recommended):** Create a factory class (`ShapeRegistry`) that will store frequently used, pre-configured objects (`prototypes`) in an internal collection (e.g., `Map`).
5.  **Replace Direct Initialization:** In client code, find all direct constructor calls (`new`) for creating complex objects and replace them with calls to `registry.get(key).clone()`. This ensures client independence from concrete prototype classes.

### 4. Consequences

#### Pros

1. **Avoids Tight Coupling:** Client code depends only on the `Prototype` interface, not on concrete object classes, which increases flexibility and makes the code resilient to changes in implementations.
2. **Adherence to OCP:** Adding new types of clonable objects does not require changing client code that works with the `Prototype` interface.
3. **Eliminates Redundant Initialization:** The pattern allows getting rid of repetitive initialization code, instead using cloning of ready-made, pre-configured prototypes.
4. **Convenience of Creating Complex Objects:** Especially effective for complex structures (e.g., Composite trees) that can be fully cloned without building them from scratch.

#### Cons/Trade-offs

1. **Complexity of Cloning Complex Structures:** Implementing a deep copy for objects with complex internal dependencies or circular references can be very difficult and require careful implementation of the copy constructor.
2. **Increased Structural Complexity:** Introducing interfaces and additional constructors can increase the total number of classes compared to simply using `new` for simple objects.
3. **OCP Violation at the Element Hierarchy Level:** If the prototype class hierarchy already exists, adding a `clone()` method to each class requires modifying these classes, which may seem like a violation of OCP.

---

# LLM Agent RuleSet: Prototype (Creational Pattern)

## 1. Recognition & Application Triggers

### 1.1. Problem Context
- Need to create a copy of an object without exposing its internal structure.
- Creation of objects via 'new' is expensive or complex.
- Need to avoid a hierarchy of factories that parallels the hierarchy of products.

### 1.2. Triggers
- Use when the classes to instantiate are specified at run-time.
- Use to avoid building a class hierarchy of factories that parallels the class hierarchy of products.
- Use when instances of a class can have one of only a few different combinations of state.

## 2. Implementation Guidelines

### 2.1. Structural Rules
1. **Define Prototype Interface**: Declare a clone() method.
2. **Implement Concrete Prototypes**: Implement clone() by creating a new object and copying fields.
3. **Prototype Constructor**: A constructor that takes an instance of the same class to copy its state.
4. **Client**: Creates a new object by asking a prototype to clone itself.

### 2.2. Java 21 & Coding Standards
- Use `interface` for abstractions and contracts.
- Use `record` for DTOs, Value Objects, and immutable messages.
- Use `var` for local variables where readability is preserved.
- **Strictly avoid `null`**: Use `Optional<T>` or empty collections.
- Use **Constructor Injection** exclusively; field injection is forbidden.
- Use **Switch Expressions** and **Pattern Matching** where applicable.
- Use **Text Blocks** (`"""`) for multi-line strings (SQL, etc.).

## 3. SOLID & GRASP Compliance

- Information Expert: The object itself is the expert on how to clone its state.
- Low Coupling: Client doesn't need to know the concrete class of the object it clones.

## 4. Mandatory Constraints for LLM

1. **Deep vs Shallow Copy**: Be careful when cloning objects that contain references to other objects.
2. **Circular References**: Handling circular references during cloning can be tricky.

## 5. Structural Template (Java)

```java
public abstract class Shape {
    public int x, y;
    public String color;
    public Shape() {}
    public Shape(Shape source) {
        this.x = source.x; this.y = source.y; this.color = source.color;
    }
    public abstract Shape clone();
}

public class Circle extends Shape {
    public int radius;
    public Circle() {}
    public Circle(Circle source) { super(source); this.radius = source.radius; }
    @Override public Shape clone() { return new Circle(this); }
}
```
