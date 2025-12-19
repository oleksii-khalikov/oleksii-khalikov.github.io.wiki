## Design Pattern Documentation: GoF Behavioral: Strategy | Policy

### 1. Pattern Name

**Strategy**. Also known as **Policy**.

The Strategy pattern is a behavioral GoF pattern that allows defining a family of algorithms, placing each of them in a separate class, and making their objects interchangeable. In professional communication, a reference to "Strategy" immediately indicates a mechanism where the behavior of a Context is determined by an object that encapsulates an algorithm.

### 2. Problem

**Typical problem:** How should an object behave differently depending on external conditions or a required algorithm, without turning into a "God Object"?

This problem becomes critical when:
1. **A "Bloated Class" and OCP Violation Emerge:** The main class (Context), which needs different execution variants of a certain operation (e.g., calculating a route: by road, on foot, by public transport), is forced to contain massive conditional operators (`if/else` or `switch`) that switch between these algorithms.
2. **High Maintenance Complexity:** Every change or addition of a new algorithm requires modification of an already existing, often huge, class. This violates the **Open/Closed Principle (OCP)** (open for extension, closed for modification) and increases the risk of introducing errors into working code.
3. **High Coupling:** The class directly depends on all concrete algorithm implementations, which makes reuse impossible and complicates the isolation of changes.

### 3. Solution

The key idea of the Strategy pattern is to **extract variable behavior** from the main class (Context) and encapsulate it in separate, interchangeable classes — **Strategies**.

1.  **Create Strategy Interface:** A common interface (Strategy Interface) is declared, which is common to all concrete algorithms. This interface declares a single method for running the algorithm.
2.  **Context Delegation:** The original class (Context) stores a reference to a Strategy object through its interface and delegates the execution of work to this object, instead of performing it itself.
3.  **Client Selection:** Client code (or another factory) creates a concrete Strategy object and passes it to the Context (via a constructor or setter), which allows changing the Context's behavior at runtime.

Thus, the Context becomes independent of concrete implementations, satisfying the **Dependency Inversion Principle (DIP)** (dependency on abstractions, not on concrete classes).

#### 3.1. UML Class Diagram (PlantUML)

The diagram illustrates the application of the Strategy for implementing different route-building algorithms.

```plantuml
@startuml
!pragma packageStyle rectangle
skinparam classAttributeIconSize 0

package Domain.Model {
  interface RoutingStrategy << Strategy >> {
    + calculateRoute(start: Location, end: Location): Route
  }
}

package Domain.ValueObjects {
  class Location << (V, #ADD1B2) record >> {
    + latitude: double
    + longitude: double
  }
  class Route << (V, #ADD1B2) record >> {
    + distanceKm: double
    + estimatedTime: Duration
  }
}

package Infrastructure.Routing {
  class RoadStrategy << ConcreteStrategy >> {
    + calculateRoute(start: Location, end: Location): Route
  }
  class WalkingStrategy << ConcreteStrategy >> {
    + calculateRoute(start: Location, end: Location): Route
  }
  RoutingStrategy <|.. RoadStrategy
  RoutingStrategy <|.. WalkingStrategy
}

package Application.Service {
  class NavigatorContext << Context >> {
    - strategy: RoutingStrategy
    --
    + NavigatorContext(strategy: RoutingStrategy)
    + executeRoutePlanning(start: Location, end: Location): Route
  }
}

' Relationships between layers
NavigatorContext *-- RoutingStrategy : << DIP: Composition >>
NavigatorContext ..> Route : returns
NavigatorContext ..> Location : uses
@enduml
```

#### 3.2. Pseudocode

The pseudocode demonstrates how the Context (NavigatorContext) delegates the execution of an operation to a Strategy object provided to it:

```
// 1. Strategy Interface
interface RoutingStrategy is
    method calculateRoute(start: Location, end: Location): Route

// 2. Concrete Strategy
class WalkingStrategy implements RoutingStrategy is
    method calculateRoute(start: Location, end: Location): Route is
        // Logic for walking route: slower, shorter distance
        distance = calculate_distance_through_parks(start, end)
        time = calculate_time_by_speed(distance, 5.0) // 5 km/h
        return new Route(distance, time)

// 3. Context
class NavigatorContext is
    private field strategy: RoutingStrategy

    constructor NavigatorContext(strategy: RoutingStrategy) is
        this.strategy = strategy // Dependency Injection (DIP)

    method setStrategy(strategy: RoutingStrategy) is
        this.strategy = strategy

    method executeRoutePlanning(start: Location, end: Location): Route is
        // Context delegates execution
        return this.strategy.calculateRoute(start, end)
        
// Client Code
method main() is
    startLocation = new Location(48.3, 31.2)
    endLocation = new Location(48.5, 31.4)

    // Create Context with a concrete Strategy
    roadPlanner = new NavigatorContext(new RoadStrategy()) 
    route1 = roadPlanner.executeRoutePlanning(startLocation, endLocation)
    
    // Change Strategy at runtime
    roadPlanner.setStrategy(new WalkingStrategy()) 
    route2 = roadPlanner.executeRoutePlanning(startLocation, endLocation)
```

#### 3.3. Code Example (Java Implementation)

```java
package com.architect.domain.vo;

import java.time.Duration;

// Using a Record for an immutable Value Object
public record Location(double latitude, double longitude) {}
```

```java
package com.architect.domain.vo;

import java.time.Duration;

// Using a Record for an immutable Value Object that is the result of the Strategy's work
public record Route(double distanceKm, Duration estimatedTime) {
    public Route {
        if (distanceKm <= 0 || estimatedTime.isNegative() || estimatedTime.isZero()) {
            throw new IllegalArgumentException("Route must have positive distance and time.");
        }
    }
}
```

```java
package com.architect.domain.strategy;

import com.architect.domain.vo.Location;
import com.architect.domain.vo.Route;

/**
 * Strategy Interface. Ensures polymorphic behavior (GRASP: Polymorphism).
 * This is a stable abstraction (GRASP: Protected Variations, SOLID: DIP).
 */
public interface RoutingStrategy {
    Route calculateRoute(Location start, Location end);
}
```

```java
package com.architect.infrastructure.routing;

import com.architect.domain.strategy.RoutingStrategy;
import com.architect.domain.vo.Location;
import com.architect.domain.vo.Route;
import java.time.Duration;

// Concrete Strategy: Route calculation for cars
public class RoadStrategy implements RoutingStrategy {
    
    @Override
    public Route calculateRoute(Location start, Location end) {
        // Assumed complex business logic for calculating a road route (including traffic, restrictions)
        final double distance = 15.5; // Longer route, but possibly faster
        final Duration time = Duration.ofMinutes(25);
        
        System.out.println("Calculating Road Route: " + distance + " km in " + time.toMinutes() + " mins.");
        
        return new Route(distance, time);
    }
}
```

```java
package com.architect.infrastructure.routing;

import com.architect.domain.strategy.RoutingStrategy;
import com.architect.domain.vo.Location;
import com.architect.domain.vo.Route;
import java.time.Duration;

// Concrete Strategy: Route calculation for pedestrians
public class WalkingStrategy implements RoutingStrategy {
    
    @Override
    public Route calculateRoute(Location start, Location end) {
        // Assumed logic for calculating a walking route (considers parks, straight lines)
        final double distance = 9.8; // Shorter distance
        // Speed 5 km/h
        final Duration time = Duration.ofMinutes((long) (distance / 5.0 * 60));
        
        System.out.println("Calculating Walking Route: " + distance + " km in " + time.toMinutes() + " mins.");

        return new Route(distance, time);
    }
}
```

```java
package com.architect.application.service;

import com.architect.domain.strategy.RoutingStrategy;
import com.architect.domain.vo.Location;
import com.architect.domain.vo.Route;

/**
 * Context - the class that uses the Strategy.
 * It depends on the abstraction (RoutingStrategy), adhering to DIP and OCP.
 */
public class NavigatorContext {
    
    private RoutingStrategy strategy;

    /**
     * Using constructor injection (DIP) to set the Strategy.
     */
    public NavigatorContext(RoutingStrategy strategy) {
        // Ensures aggregation of the strategy (GRASP: Creator)
        this.strategy = strategy;
    }

    // Method to change strategy at runtime
    public void setStrategy(RoutingStrategy strategy) {
        this.strategy = strategy;
    }

    /**
     * The main method that delegates work to the current Strategy.
     * The context does not contain calculation logic, only coordination.
     */
    public Route executeRoutePlanning(Location start, Location end) {
        // Delegation: Context delegates execution to the Strategy (GRASP: Information Expert)
        return this.strategy.calculateRoute(start, end);
    }

    public static void main(String[] args) {
        var start = new Location(48.3, 31.2);
        var end = new Location(48.5, 31.4);

        // 1. Create Context with RoadStrategy
        var navigator = new NavigatorContext(new RoadStrategy());
        Route roadRoute = navigator.executeRoutePlanning(start, end);
        System.out.println("Final Road Route: " + roadRoute);

        // 2. Change Strategy to WalkingStrategy (OCP: extension without changing context)
        navigator.setStrategy(new WalkingStrategy());
        Route walkingRoute = navigator.executeRoutePlanning(start, end);
        System.out.println("Final Walking Route: " + walkingRoute);
    }
}
```

#### 3.4. Step-by-Step Instructions (How to Implement)

Creating the Strategy pattern (e.g., for a conditional `Algorithm`):

1. **Define Strategy Interface:** Create an interface that declares a single method (`execute()`), which is common to all algorithm variations.
2. **Create Concrete Strategies:** Implement separate classes for each algorithm variation. Each class must implement the Strategy interface.
3. **Define Context Class:** Create a class that will use the algorithm. This class should contain a private field that references the Strategy interface.
4. **Implement Dependency Injection:** Provide a mechanism to pass a concrete Strategy to the Context, preferably via **Constructor Injection (DIP)**. Add a public method (`setStrategy`) to allow the client to change the Strategy at runtime.
5. **Delegate Execution:** Replace any conditional blocks (`if/switch`) in the Context with a call to the Strategy's method (`this.strategy.execute()`). The Context should not know which specific Strategy is being executed.
6. **Client Code:** The client must take responsibility for selecting the required Concrete Strategy and passing it to the Context.


### 4. Consequences

#### Pros

1.  **Adherence to OCP (Open/Closed Principle):** Adding new algorithms (new Strategies) does not require changing the Context's code, as it works with an abstraction.
2.  **Low Coupling:** The Context depends only on the Strategy interface (abstraction), not on many concrete algorithm classes.
3.  **Isolation of Algorithms (SRP):** The complex logic, data, and dependencies of each algorithm are isolated in separate Strategy classes, which increases their **High Cohesion**.
4.  **Behavior Change at Runtime:** Provides the ability to change the algorithm used by an object at runtime simply by replacing the Strategy object.
5.  **Elimination of Conditionals:** Eliminates large `if/else` or `switch` blocks in the Context, replacing them with polymorphic calls.

#### Cons/Trade-offs

1.  **Increased Complexity:** Implementing the pattern requires creating additional classes and interfaces (Strategy + Concrete Strategies), which can be *over-engineering* for very simple algorithms that rarely change.
2.  **Client's Responsibility for Selection:** Client code (or the Application Layer) must be aware of all available Strategies and know when to apply which Strategy to make the right choice.
3.  **Abstraction Overhead:** Although the impact is minimal in modern JVMs, each call passes through an additional level of indirection, which is a trade-off for flexibility.
4.  **Similarity to Command/State:** The structure of the Strategy pattern is similar to the State and Bridge patterns, which requires a clear understanding of the intentions behind the architectural decision. Unlike State, Strategies usually do not know about each other.

---

# LLM Agent RuleSet: Strategy (Behavioral Pattern)

## 1. Recognition & Application Triggers

### 1.1. Problem Context
- Many related classes differ only in their behavior.
- Need to use different versions of an algorithm.
- An algorithm uses data that clients shouldn't know about.
- A class defines many behaviors, which appear as multiple conditional statements in its operations.

### 1.2. Triggers
- Use when many related classes differ only in their behavior.
- Use when you need different variants of an algorithm.
- Use to avoid exposing complex, algorithm-specific data structures.

## 2. Implementation Guidelines

### 2.1. Structural Rules
1. **Define Strategy Interface**: Common for all supported algorithms.
2. **Implement Concrete Strategies**: Implement the algorithm using the Strategy interface.
3. **Define Context Class**: Configured with a Concrete Strategy object and maintains a reference to a Strategy object.

### 2.2. Java 21 & Coding Standards
- Use `interface` for abstractions and contracts.
- Use `record` for DTOs, Value Objects, and immutable messages.
- Use `var` for local variables where readability is preserved.
- **Strictly avoid `null`**: Use `Optional<T>` or empty collections.
- Use **Constructor Injection** exclusively; field injection is forbidden.
- Use **Switch Expressions** and **Pattern Matching** where applicable.
- Use **Text Blocks** (`"""`) for multi-line strings (SQL, etc.).

## 3. SOLID & GRASP Compliance

- Open/Closed Principle (OCP): Introduce new strategies without changing the context.
- Dependency Inversion Principle (DIP): Context depends on Strategy abstraction.
- High Cohesion: Each strategy encapsulates a single algorithm.

## 4. Mandatory Constraints for LLM

1. **Client must know about strategies**: The client usually chooses which strategy to use.
2. **Overhead**: Communication between Context and Strategy can sometimes add overhead.

## 5. Structural Template (Java)

```java
public interface Strategy {
    int execute(int a, int b);
}

public class ConcreteStrategyAdd implements Strategy {
    @Override public int execute(int a, int b) { return a + b; }
}

public class Context {
    private Strategy strategy;
    public void setStrategy(Strategy strategy) { this.strategy = strategy; }
    public int executeStrategy(int a, int b) { return strategy.execute(a, b); }
}
```
