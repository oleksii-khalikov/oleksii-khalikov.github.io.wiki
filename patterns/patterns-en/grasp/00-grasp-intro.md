# GRASP

Understanding **GRASP (General Responsibility Assignment Software Patterns/Principles)** is absolutely essential for any developer aiming to create robust and maintainable object-oriented systems. GRASP is a set of fundamental principles that helps in determining how to correctly assign responsibilities among collaborating objects.

These principles are a mental toolkit used for developing object-oriented software, and they are, in essence, a consequence of the three main principles of OOP, forming the basis for many of the GoF (Gang of Four) patterns.

There are nine fundamental GRASP patterns or principles:

### List of GRASP Patterns

| GRASP Principle | Purpose and Essence |
| :--- | :--- |
| **1. Information Expert** | Assigns responsibility to the class that has the information necessary to fulfill it. This prevents the creation of anemic domain models and ensures adherence to the **Information Hiding** principle. |
| **2. Creator** | Determines which class should be responsible for creating a new object. This is usually the class that aggregates, contains, closely uses, or has the initializing information for the object being created. |
| **3. Controller** | Assigns responsibility for handling system events (requests from the user interface or an external system) to a class representing the overall system or a use case scenario. The controller should coordinate activities but delegate the actual work to other objects. |
| **4. Low Coupling** | An evaluative pattern that aims to minimize the dependency of one element on others. Low coupling increases code reusability and reduces the impact of changes in one class on others. |
| **5. High Cohesion** | An evaluative pattern that aims for the responsibilities of elements to be strongly related and focused on a specific topic. High cohesion makes objects manageable and understandable, supporting low coupling. |
| **6. Polymorphism** | The responsibility for variations in behavior (actions) based on the object's type is assigned to that type itself. This allows for creating flexible and extensible components, avoiding explicit branching of logic (`if/else` or `switch`). |
| **7. Protected Variations** | Protects elements from predictable changes in other elements (systems, subsystems) by creating a stable interface around the point of instability and using polymorphism. |
| **8. Pure Fabrication** | An artificially created class that does not represent a concept in the domain but is introduced to achieve low coupling, high cohesion, and reusability. Examples include a `Service Layer` or database-related classes (e.g., `Mapper` or `DAO`) when they contain algorithms not related to domain data. |
| **9. Indirection** | Supports low coupling between two elements by assigning the responsibility of mediation to an intermediate object. This is often achieved through patterns like `Adapter` or `Facade`. |

Particularly noteworthy:

*   **Information Expert:** This is a principle that dictates the use of a **Rich Domain Model**, where business logic, validation, and invariants are encapsulated within the objects themselves, rather than being spread across services (avoiding an **Anemic Domain Model**). Logic should reside where the data it processes is located.
*   **Pure Fabrication:** Used when the logic (e.g., persistence or external APIs) does not make sense to be part of a domain object (e.g., a `Shape` class should not contain a `saveToDatabase()` method to maintain its high cohesion). This helps to avoid violating the Single Responsibility Principle (SRP), as a class like `DBStore` (a Pure Fabrication) will be highly cohesive and responsible only for database-related work.
