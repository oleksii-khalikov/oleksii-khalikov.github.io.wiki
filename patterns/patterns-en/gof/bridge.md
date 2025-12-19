## Design Pattern Documentation: GoF Structural: Bridge | Handle/Body

### 1. Pattern Name

**Bridge**. Also known as **Handle/Body**.

This is a structural design pattern whose purpose is to **separate a large class or a set of closely related classes into two separate hierarchies: Abstraction and Implementation**. This separation allows both hierarchies to be developed independently of each other.

The Bridge pattern is a critically important term in professional communication because it immediately signals a strategy of moving from inheritance to composition to solve the problem of multi-dimensional extension of functionality (orthogonal changes).

### 2. Problem

The problem solved by the Bridge pattern is known as **exponential growth of the class hierarchy** due to extension in several **orthogonal (independent) dimensions**.

**Typical problem:** When a class (e.g., a geometric shape `Shape`) has several functionality variants that can be extended independently (e.g., shape and color), using simple inheritance leads to geometric growth in the number of combination classes.

For example, if you have two shapes (`Circle`, `Square`) and two colors (`Red`, `Blue`), you need to create four concrete classes: `RedCircle`, `BlueCircle`, `RedSquare`, `BlueSquare`. Adding a new shape (`Triangle`) would require two more classes. Adding a new color (`Green`) would require creating an additional three classes (for each shape). This quickly makes the architecture monolithic, fragile, and difficult to maintain.

The criticality of this problem lies in the violation of **SRP (Single Responsibility Principle)** and **OCP (Open/Closed Principle)**:
* Each new class (e.g., `RedCircle`) is forced to take on responsibility for two independent axes of change (shape *and* color), violating SRP.
* Adding a new color requires changing the entire existing shape hierarchy.

### 3. Solution

The key idea of the Bridge pattern is to **move from inheritance to object composition** to separate orthogonal dimensions.

The pattern proposes to extract one of the dimensions (e.g., color or platform) into a separate class hierarchy, called the **Implementation**. The original class, which is now the **Abstraction**, contains a reference to the Implementation object. This reference acts as a **Bridge** between the two hierarchies.

**Mechanism:**
1.  **Abstraction** (`Shape`) is a high-level control layer. It delegates the execution of actual low-level work (e.g., color visualization) to the **Implementation** object (`Color`).
2.  Both hierarchies can evolve independently: adding a new implementation (e.g., `YellowColor`) does not require changing the Abstraction hierarchy (`Shape`), and vice versa.
3.  Client code works exclusively with the **Abstraction** and has no direct dependency on the concrete Implementation classes, ensuring low coupling.

#### 3.1. UML Class Diagram (PlantUML)

The diagram demonstrates the classic example of `Shape` (Abstraction) and `DrawingApi` (Implementation). Note the aggregation and dependency inversion (DIP) through interfaces.

```plantuml
@startuml Bridge_Pattern_Java_21
' Style settings
skinparam classAttributeIconSize 0
skinparam style strictuml

package Domain_Abstraction <<Rectangle>> {
abstract class Shape {
    # DrawingApi implementation
    + Shape(implementation: DrawingApi)
    + abstract draw()
    + abstract resize(factor: double)
}

class Circle extends Shape {
    - radius: double
    + Circle(r: double, impl: DrawingApi)
    + draw()
    + resize(factor: double)
}

class Square extends Shape {
    - side: double
    + Square(s: double, impl: DrawingApi)
    + draw()
    + resize(factor: double)
}
}

package Infrastructure_Implementation <<Rectangle>> {
interface DrawingApi {
    + drawShape(x: double, y: double, size: double)
}

class VectorApi implements DrawingApi {
    + drawShape(x: double, y: double, size: double)
}

class RasterApi implements DrawingApi {
    + drawShape(x: double, y: double, size: double)
}
}

' Relationships
' Abstraction contains a reference to Implementation (Bridge)
Shape o-- DrawingApi : "1" impl

' Client interacts with Abstraction
Client .> Shape
Client .> DrawingApi : creates / links

' Inheritance
Shape <|-- Circle : generalization
Shape <|-- Square : generalization

DrawingApi <|.. VectorApi : realization
DrawingApi <|.. RasterApi : realization

@enduml
```

#### 3.2. Pseudocode

Pseudocode for the `Shape` abstraction and `DrawingApi` implementation, demonstrating the delegation mechanism.

```pseudocode
interface DrawingApi is
    method drawShape(x, y, size)

interface Shape is
    protected field implementation: DrawingApi

    constructor Shape(implementation) is
        this.implementation = implementation

    method draw() is
        // Delegates execution of low-level operation
        implementation.drawShape(this.x, this.y, this.size)

    method resize(factor) is
        this.size = this.size * factor // Abstraction logic

class Circle implements Shape is
    method draw() is
        // Uses implementation method for drawing
        implementation.drawShape(this.x, this.y, this.radius)

class VectorApi implements DrawingApi is
    method drawShape(x, y, size) is
        // Logic for vector rendering (e.g., SVG)
        print("Drawing circle using vector API at (" + x + ", " + y + ") with radius " + size)
```

#### 3.3. Code Example (Java Implementation)

```java
// --- 1. Infrastructure Layer (Implementation Hierarchy) ---

package infrastructure.drawing;

/**
 * Implementation Interface (DrawingApi)
 * Defines a primitive interface for the platform/technology.
 */
public interface DrawingApi {
    void drawCircle(double x, double y, double radius);
    void drawSquare(double x, double y, double side);
}

/**
 * Concrete Implementation 1: Vector API
 */
class VectorApi implements DrawingApi {
    @Override
    public void drawCircle(double x, double y, double radius) {
        System.out.printf("Vector API: Drawing Circle at (%.1f, %.1f) R=%.1f\n", x, y, radius);
    }

    @Override
    public void drawSquare(double x, double y, double side) {
        System.out.printf("Vector API: Drawing Square at (%.1f, %.1f) S=%.1f\n", x, y, side);
    }
}

/**
 * Concrete Implementation 2: Raster API
 */
class RasterApi implements DrawingApi {
    @Override
    public void drawCircle(double x, double y, double radius) {
        System.out.printf("Raster API: Rendering Pixels for Circle at (%.1f, %.1f) R=%.1f\n", x, y, radius);
    }
    
    @Override
    public void drawSquare(double x, double y, double side) {
        System.out.printf("Raster API: Rendering Pixels for Square at (%.1f, %.1f) S=%.1f\n", x, y, side);
    }
}

// --- 2. Domain Layer (Abstraction Hierarchy) ---

package domain.shapes;

import infrastructure.drawing.DrawingApi;

/**
 * Abstraction (Shape)
 * Provides high-level business logic and contains the bridge (reference to DrawingApi).
 */
public abstract class Shape {
    protected final DrawingApi drawingApi;
    protected double x;
    protected double y;

    // Constructor injection to set the bridge (DIP)
    protected Shape(DrawingApi drawingApi, double x, double y) {
        this.drawingApi = drawingApi;
        this.x = x;
        this.y = y;
    }

    public abstract void draw();
    public abstract void resize(double factor);
}

/**
 * Refined Abstraction 1: Circle
 * Extends the Abstraction (Shape).
 */
class Circle extends Shape {
    private double radius;

    public Circle(double x, double y, double radius, DrawingApi drawingApi) {
        super(drawingApi, x, y);
        this.radius = radius;
    }

    @Override
    public void draw() {
        // Delegation to implementation
        drawingApi.drawCircle(x, y, radius);
    }

    @Override
    public void resize(double factor) {
        this.radius *= factor;
        System.out.println("Resizing circle. New radius: " + radius);
    }
}

/**
 * Refined Abstraction 2: Square
 */
class Square extends Shape {
    private double side;

    public Square(double x, double y, double side, DrawingApi drawingApi) {
        super(drawingApi, x, y);
        this.side = side;
    }

    @Override
    public void draw() {
        // Delegation to implementation
        drawingApi.drawSquare(x, y, side);
    }

    @Override
    public void resize(double factor) {
        this.side *= factor;
        System.out.println("Resizing square. New side: " + side);
    }
}


// --- 3. Client/Application Layer ---

package application;

import domain.shapes.Circle;
import domain.shapes.Shape;
import domain.shapes.Square;
import infrastructure.drawing.DrawingApi;
import infrastructure.drawing.RasterApi;
import infrastructure.drawing.VectorApi;

public class DrawingApplication {

    public static void main(String[] args) {
        // 1. Create concrete implementations (platforms)
        var vectorApi = new VectorApi(); // Vector Implementation
        var rasterApi = new RasterApi(); // Raster Implementation

        // 2. Create Abstractions and set the Bridge
        // Circle with VectorApi
        Shape vectorCircle = new Circle(10.0, 20.0, 5.0, vectorApi);
        
        // Square with RasterApi
        Shape rasterSquare = new Square(30.0, 40.0, 8.0, rasterApi);

        System.out.println("--- Vector Rendering ---");
        vectorCircle.draw();
        vectorCircle.resize(1.5);
        vectorCircle.draw();

        System.out.println("\n--- Raster Rendering ---");
        rasterSquare.draw();
        rasterSquare.resize(0.5);
        rasterSquare.draw();

        // 3. Change Implementation at runtime (optional)
        // In Bridge objects, Abstraction can have a setter,
        // but for immutable objects we create a new one:
        System.out.println("\n--- Switching Implementation ---");
        Shape rasterCircle = new Circle(50.0, 60.0, 10.0, rasterApi);
        rasterCircle.draw();
        // If Circle had a setter public void setDrawingApi(DrawingApi api), 
        // we would dynamically change the implementation without creating a new Circle.
    }
}
```

#### 3.4. Step-by-Step Instructions (How to Implement)

Implementing the Bridge pattern requires the following architectural steps:

1.  **Identify Orthogonal Dimensions:** Identify independent axes of change in your system (e.g., **Abstraction** / **Implementation**, or **Domain logic** / **Platform**). In the example, these were Shape (`Shape`) and Drawing Mechanism (`DrawingApi`).
2.  **Create Implementation Interface:** Declare an interface that contains only **primitive operations**, common to all platforms. This provides a stable contract for low-level functionality (e.g., `DrawingApi`).
3.  **Implement Concrete Implementations:** Create classes that implement the Implementation interface. These classes contain platform-specific or low-level code (e.g., `VectorApi`, `RasterApi`).
4.  **Create Abstraction Class:** Declare a high-level class (often abstract, e.g., `Shape`) that defines operations interesting to the client. In this class, add a private/protected field to store a reference to the Implementation object (`DrawingApi`).
5.  **Set the Bridge and Delegate:** Use **Constructor Injection (DIP)** to pass the Implementation object to the Abstraction. In the Abstraction's methods (e.g., `draw()`), delegate the call to the corresponding primitive methods of the Implementation object.
6.  **Create Refined Abstractions:** Create classes that inherit from the Abstraction (e.g., `Circle`, `Square`), adding necessary details and implementing higher-level logic. These classes also use the Bridge to access the Implementation.
7.  **Client Linking:** At the initialization level (Client Code), the client must create a concrete Implementation object and pass it to the Abstraction it wants to use. Subsequently, the client works only with the Abstraction.

### 4. Consequences

#### Pros

1.  **Open/Closed Principle (OCP):** The pattern allows extending functionality by adding new Abstractions or new Implementations **independently**, without modifying existing code in the other hierarchy. This eliminates the "exponential class growth" problem.
2.  **Low Coupling:** The Abstraction (high-level module) depends only on the Implementation interface, not on concrete platform classes. This promotes adherence to the **Dependency Inversion Principle (DIP)**.
3.  **Separation of Concerns (SRP):** High-level logic (WHAT to do, Abstraction) is separated from platform details (HOW to do it, Implementation). This makes classes more focused and increases **High Cohesion**.
4.  **Protected Variations (GRASP):** A stable interface is created around a predicted point of instability (platform, API, technology), protecting the main business logic.
5.  **Runtime Flexibility:** The implementation can be replaced at runtime simply by changing the reference to the Implementation object within the Abstraction.

#### Cons/Trade-offs

1.  **Increased Code Complexity:** Introducing additional interfaces and classes (Abstractions, Implementations, Concrete classes) increases the total number of artifacts. This can be over-engineering for very simple, highly cohesive classes.
2.  **Initial Rigidity of Implementation Interface:** If the Implementation interface (`DrawingApi`) is defined incorrectly and requires changes, it will necessitate modification of all Concrete Implementations.
3.  **Need for a Common Abstraction:** The pattern is effective only when a common, albeit primitive, interface can be defined for all Implementation variants.

---

# LLM Agent RuleSet: Bridge (Structural Pattern)

## 1. Recognition & Application Triggers

### 1.1. Problem Context
- Exponential growth of class hierarchy due to extension in several orthogonal dimensions.
- Violation of SRP: Each class takes responsibility for multiple independent axes of change.
- Violation of OCP: Adding a new variant in one dimension requires changes across the entire hierarchy.

### 1.2. Triggers
- Use when you want to divide and organize a monolithic class that has several variants of some functionality.
- Use when you need to extend a class in several orthogonal (independent) dimensions.
- Use when you need to be able to switch implementations at runtime.

## 2. Implementation Guidelines

### 2.1. Structural Rules
1. **Identify Orthogonal Dimensions**: Separate high-level control (Abstraction) from low-level execution (Implementation).
2. **Define Implementation Interface**: Create a common interface for all concrete implementations.
3. **Create Refined Abstractions**: Extend the base abstraction for specific high-level variants.
4. **Implement Concrete Implementations**: Create classes that implement the Implementation interface.
5. **Bridge them**: The Abstraction must contain a reference to the Implementation, injected via constructor.

### 2.2. Java 21 & Coding Standards
- Use `interface` for abstractions and contracts.
- Use `record` for DTOs, Value Objects, and immutable messages.
- Use `var` for local variables where readability is preserved.
- **Strictly avoid `null`**: Use `Optional<T>` or empty collections.
- Use **Constructor Injection** exclusively; field injection is forbidden.
- Use **Switch Expressions** and **Pattern Matching** where applicable.
- Use **Text Blocks** (`"""`) for multi-line strings (SQL, etc.).

## 3. SOLID & GRASP Compliance

- Single Responsibility Principle (SRP): Each hierarchy focuses on only one dimension of change.
- Open/Closed Principle (OCP): New abstractions and implementations can be added independently.
- Dependency Inversion Principle (DIP): Abstraction depends on Implementation interface, not concrete classes.
- Indirection (GRASP): The bridge reference provides indirection between abstraction and implementation.

## 4. Mandatory Constraints for LLM

1. **No Tight Coupling**: Abstraction must not know concrete implementation classes.
2. **Constructor Injection**: The implementation must be injected into the abstraction.

## 5. Structural Template (Java)

```java
// 1. Implementation Interface
public interface DrawingApi {
    void drawCircle(double x, double y, double radius);
}

// 2. Abstraction
public abstract class Shape {
    protected final DrawingApi drawingApi;

    protected Shape(DrawingApi drawingApi) {
        this.drawingApi = Objects.requireNonNull(drawingApi);
    }

    public abstract void draw();
}

// 3. Refined Abstraction
public class Circle extends Shape {
    private final double x, y, radius;

    public Circle(double x, double y, double radius, DrawingApi drawingApi) {
        super(drawingApi);
        this.x = x; this.y = y; this.radius = radius;
    }

    @Override
    public void draw() {
        drawingApi.drawCircle(x, y, radius);
    }
}
```
