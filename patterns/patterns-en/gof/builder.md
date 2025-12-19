## Design Pattern Documentation: GoF Creational: Builder

### 1. Pattern Name

**Builder**

The Builder pattern allows step-by-step construction of complex objects, while using the same construction code to create different types or representations of the final product. Using "Builder" as a common term instantly communicates that the product's initialization logic has been extracted from its main class, which is key to supporting **SRP** and **High Cohesion**.

### 2. Problem

**Problem:** How to construct complex objects that require laborious, step-by-step initialization of many fields and nested objects, while avoiding "telescopic constructors" (monstrous constructors with lots of parameters) and exponential growth of the class hierarchy?

If an object has, for example, ten optional parameters, the traditional approach requires creating a series of overloaded constructors, each calling the main constructor, passing default values for the omitted parameters.

**Critical consequences of this anti-pattern:**

1.  **Violation of OCP and SRP:** Each new parameter, or the need to change the initialization method, requires modification of all constructors, making the class fragile. Construction logic is mixed with the main business logic of the class.
2.  **Low Readability:** Calls to such constructors are cumbersome and "ugly," as most parameters remain unused, and client code is forced to pass `null` or default values, complicating the understanding of intent.

### 3. Solution

The solution is to **extract the object construction code** from its own class into separate objects called **builders**.

The Builder pattern organizes object construction into a set of sequential steps (e.g., `buildWalls()`, `buildDoor()`). To create a product, the client calls only the steps necessary to obtain the desired configuration.

**Key mechanisms:**

*   **Builder Interface:** Defines common construction steps that can be implemented in different ways (e.g., `WoodBuilder` and `StoneBuilder`).
*   **Product:** The object being constructed. Products created by different Builders do not necessarily have to have a common interface or belong to the same class hierarchy.
*   **Director (optional):** A class that defines the sequence of calling construction steps. It is useful for creating and reusing typical configurations (e.g., `constructSportsCar()` or `constructSUV()`). The client interacts with the Director to start the construction process and gets the result from the Builder.

Important: The builder does not allow other objects to access the product until its construction is complete.

#### 3.1. UML Class Diagram (PlantUML)

The diagram displays the classic structure of the Builder pattern, where the Director uses the Builder interface to create a complex Product.

```plantuml
@startuml
!pragma layout smetana
skinparam classAttributeIconSize 0

interface CarBuilder {
  + buildEngine(engine: Engine): CarBuilder
  + buildSeats(count: int): CarBuilder
  + getResult(): Car
}

class SportsCarBuilder implements CarBuilder {
  - car: Car
  + buildEngine(engine: Engine): CarBuilder
  + buildSeats(count: int): CarBuilder
  + getResult(): Car
}

class SuvBuilder implements CarBuilder {
  - car: Car
  + buildEngine(engine: Engine): CarBuilder
  + buildSeats(count: int): CarBuilder
  + getResult(): Car
}

class Car {
  - Engine engine
  - int seats
  + toString(): String
}

class Director {
  + constructSportsCar(builder: CarBuilder): void
  + constructSUV(builder: CarBuilder): void
}

Director --> CarBuilder : uses >
CarBuilder <|.. SportsCarBuilder
CarBuilder <|.. SuvBuilder

SportsCarBuilder *-- Car : creates
SuvBuilder *-- Car : creates

@enduml
```

#### 3.2. Pseudocode

Using the example of a Director constructing a sports car, it is demonstrated how the Builder isolates construction logic from client code and the Director.

```pseudocode
// Product Class (Car)
class Car is 
    field engine: Engine
    field seats: int

// Builder Interface
interface CarBuilder is
    method reset()
    method setEngine(engine: Engine): CarBuilder
    method setSeats(count: int): CarBuilder
    method getResult(): Car

// Concrete Builder
class SportsCarBuilder implements CarBuilder is
    private field car: Car // Product under construction

    method reset() is
        this.car = new Car()
    
    method setEngine(engine: Engine): CarBuilder is
        // Logic specific to SportsCar
        this.car.engine = engine 
        return this
    
    method getResult(): Car is
        product = this.car
        this.reset() // Reset for possible further use
        return product

// Director Class
class Director is
    // Defines sequence of steps
    method constructSportsCar(builder: CarBuilder) is
        builder.reset()
        builder.setSeats(2)
        builder.setEngine(new SportEngine())
        // ... other mandatory steps
        
// Client Code
class Application is
    method assemble() is
        director = new Director()
        sportBuilder = new SportsCarBuilder()
        
        // Client delegates construction to Director
        director.constructSportsCar(sportBuilder)
        
        // Get final product from Builder
        car = sportBuilder.getResult() 
```

#### 3.3. Code Example (Java Implementation)

```java
package com.architect.creational.builder;

import java.util.Objects;

// Value Object/Entity for nested components
record Engine(String type, int power) {
    public Engine {
        Objects.requireNonNull(type, "Engine type cannot be null");
        if (power <= 0) {
            throw new IllegalArgumentException("Engine power must be positive.");
        }
    }
}

// Product being constructed (Car) — immutable entity
record Car(
    String chassisNumber, 
    Engine engine, 
    int seats, 
    boolean hasGps) 
{
    public Car {
        // Enforcing domain model invariants
        Objects.requireNonNull(chassisNumber, "Chassis number is mandatory.");
        Objects.requireNonNull(engine, "Engine is mandatory.");
        if (seats < 1) {
            throw new IllegalArgumentException("Car must have at least one seat.");
        }
    }
}

// -----------------------------------------------------------
// 1. Builder Interface
// -----------------------------------------------------------

interface CarBuilder {
    CarBuilder setChassis(String chassisNumber);
    CarBuilder setEngine(Engine engine);
    CarBuilder setSeats(int count);
    CarBuilder setGps(boolean hasGps);
    
    /**
     * Finishes construction and returns the final product.
     * After this, the Builder is reset (or a new one is created).
     */
    Car build();
}

// -----------------------------------------------------------
// 2. Concrete Builder
// -----------------------------------------------------------

class SportsCarBuilder implements CarBuilder {
    private String chassisNumber;
    private Engine engine;
    private int seats = 2; // Default value
    private boolean hasGps = true;

    // Resetting state is not necessary as we create a new Car object
    // only in the build() method, ensuring its immutability.

    @Override
    public CarBuilder setChassis(String chassisNumber) {
        this.chassisNumber = chassisNumber;
        return this;
    }

    @Override
    public CarBuilder setEngine(Engine engine) {
        this.engine = engine;
        return this;
    }

    @Override
    public CarBuilder setSeats(int count) {
        this.seats = count;
        return this;
    }

    @Override
    public CarBuilder setGps(boolean hasGps) {
        this.hasGps = hasGps;
        return this;
    }

    @Override
    public Car build() {
        // Perform final validations before creating the immutable object
        if (engine == null) {
            throw new IllegalStateException("Cannot build car: Engine must be set.");
        }
        if (chassisNumber == null) {
             throw new IllegalStateException("Cannot build car: Chassis number must be set.");
        }
        
        // Create immutable object (record)
        return new Car(chassisNumber, engine, seats, hasGps);
    }
}

// -----------------------------------------------------------
// 3. Director - for typical configurations
// -----------------------------------------------------------

class CarDirector {
    
    // Method to construct a typical Sports Car (recipe)
    public Car constructSportsCar(CarBuilder builder, String chassis) {
        var sportEngine = new Engine("V8 Turbo", 550);
        
        return builder
            .setChassis(chassis)
            .setEngine(sportEngine)
            .setSeats(2)
            .setGps(true)
            .build();
    }
    
    // Method to construct a typical Utility Vehicle
    public Car constructSUV(CarBuilder builder, String chassis) {
        var standardEngine = new Engine("V6 Standard", 250);
        
        return builder
            .setChassis(chassis)
            .setEngine(standardEngine)
            .setSeats(5)
            .setGps(false) // Save on GPS
            .build();
    }
}

// -----------------------------------------------------------
// 4. Client Code (Application)
// -----------------------------------------------------------

class Application {
    public static void main(String[] args) {
        var director = new CarDirector();
        var builder = new SportsCarBuilder(); 
        
        // 1. Construction via Director
        var ferrari = director.constructSportsCar(builder, "FERRARI-001");
        System.out.println("Constructed: " + ferrari);

        // 2. Construction directly via Builder (for custom configurations)
        var customSedan = builder
            .setChassis("SEDAN-042")
            .setEngine(new Engine("I4 Eco", 150))
            .setSeats(4)
            .setGps(false)
            .build();
        System.out.println("Constructed: " + customSedan);
    }
}
```

#### 3.4. Step-by-Step Instructions (How to Implement)

Implementing the Builder pattern requires a clear sequence of actions aimed at isolating construction logic.

1.  **Define Independent Dimensions:** Make sure you can clearly define construction steps that are common to all product representations (e.g., setting the engine, seats).
2.  **Declare Product Interface:** If the product is to be immutable (`record` in Java 21), ensure its final class fully encapsulates state.
3.  **Declare Builder Interface (`CarBuilder`):** Create an interface that declares all possible construction steps (e.g., `setEngine()`, `setSeats()`). Methods should return the Builder object itself to support a fluent interface.
4.  **Create Concrete Builders:** For each product representation (e.g., `SportsCarBuilder`), create a class that implements the `CarBuilder` interface. Inside these classes, store the working state of the product (usually in private fields).
5.  **Implement `build()` method:** Add a method that returns the final, fully configured object. This method should perform final checks to ensure the product is valid before returning.
6.  **Create Director (optional):** Create a `Director` class that encapsulates typical sequences of steps (recipes) for building common product configurations. The Director accepts a `CarBuilder` via constructor or method, working only with the Builder interface.
7.  **Replace Direct Calls:** Replace all direct product constructor calls in client code with calls to corresponding methods on the Builder or Director object.

### 4. Consequences

#### Pros

1. **Step-by-step Construction:** Ability to create objects step by step, defer construction stages, or run steps recursively.
2. **Low Coupling and SRP:** You isolate complex construction code from the main business logic of the product, ensuring clear adherence to the **Single Responsibility Principle (SRP)**.
3. **Reuse:** The same construction code (in the Director) can be used to build different product representations by substituting different Concrete Builders.
4. **Avoidance of Telescopic Constructors:** You eliminate the need for cumbersome constructors with a large number of parameters, significantly increasing client code readability.

#### Cons/Trade-offs

1. **Increased Code Complexity:** The pattern requires creating several new classes and interfaces (`Builder`, `ConcreteBuilder`, `Director`), which increases the overall structural complexity, especially for simple objects.
2. **Initial Overhead:** If the object you are building has only a few parameters and rarely changes, applying Builder might be over-engineering.
3. **Director Necessity:** To implement typical construction "recipes," a Director class is needed, which adds another layer of abstraction, although it is optional.

---

# LLM Agent RuleSet: Builder (Creational Pattern)

## 1. Recognition & Application Triggers

### 1.1. Problem Context
- Complex objects requiring step-by-step initialization of many fields.
- Telescopic constructors (monstrous constructors with many parameters).
- Creation logic is mixed with main business logic (SRP violation).
- Client code becomes unreadable due to passing many nulls or default values.

### 1.2. Triggers
- Use to avoid 'telescopic constructors'.
- Use when you want your code to be able to create different representations of some product.
- Use when you need to construct complex objects where some parts are optional.

## 2. Implementation Guidelines

### 2.1. Structural Rules
1. **Define Builder Interface**: Declare all possible product construction steps.
2. **Implement Concrete Builders**: Implement the steps and provide a way to retrieve the final product.
3. **Define Product**: The complex object being built.
4. **Optional Director**: Create a class that defines the order in which to call construction steps.
5. **Fluent Interface**: Return 'this' from builder methods to allow chaining.

### 2.2. Java 21 & Coding Standards
- Use `interface` for abstractions and contracts.
- Use `record` for DTOs, Value Objects, and immutable messages.
- Use `var` for local variables where readability is preserved.
- **Strictly avoid `null`**: Use `Optional<T>` or empty collections.
- Use **Constructor Injection** exclusively; field injection is forbidden.
- Use **Switch Expressions** and **Pattern Matching** where applicable.
- Use **Text Blocks** (`"""`) for multi-line strings (SQL, etc.).

## 3. SOLID & GRASP Compliance

- Single Responsibility Principle (SRP): Isolate complex construction logic from the product's business logic.
- High Cohesion: Group related construction steps in the builder.
- Pure Fabrication: The Director and Builder are often pure fabrications to manage complexity.

## 4. Mandatory Constraints for LLM

1. **Immutability**: Consider making the final Product immutable (use Records if possible).
2. **Validation**: Validate the product's state in the build() method.

## 5. Structural Template (Java)

```java
public record Car(String engine, int seats, boolean gps) {}

public interface CarBuilder {
    CarBuilder reset();
    CarBuilder setEngine(String engine);
    CarBuilder setSeats(int seats);
    CarBuilder setGps(boolean gps);
    Car build();
}

public class SportsCarBuilder implements CarBuilder {
    private String engine;
    private int seats;
    private boolean gps;

    @Override public CarBuilder reset() { return this; }
    @Override public CarBuilder setEngine(String engine) { this.engine = engine; return this; }
    @Override public CarBuilder setSeats(int seats) { this.seats = seats; return this; }
    @Override public CarBuilder setGps(boolean gps) { this.gps = gps; return this; }

    @Override
    public Car build() {
        return new Car(engine, seats, gps);
    }
}
```
