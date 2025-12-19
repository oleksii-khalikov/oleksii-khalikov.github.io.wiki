# GoF Patterns

Using GoF patterns allows you to rethink typical problems and find keys to their solutions, not just copy code.

Here is a classification and list of GoF patterns, according to sources:

### GoF (Gang of Four) Patterns Catalog

| Category (Classification) | Purpose | Patterns |
| :--- | :--- | :--- |
| **Creational** | Abstract the instantiation process. | Abstract Factory, Builder, Factory Method, Prototype, Singleton. |
| **Structural** | Concern how classes and objects are composed. | Adapter, Bridge, Composite, Decorator, Facade, Flyweight, Proxy. |
| **Behavioral** | Concern algorithms and the assignment of responsibilities between objects. | Chain of Responsibility, Command, Iterator, Mediator, Memento, Observer, State, Strategy, Template Method, Visitor. |

### Architectural Commentary on GoF and Principles

These patterns are key to ensuring the architectural integrity of your application:

1.  **Foundation of OOP:** None of the GoF patterns are possible without the use of inheritance (polymorphism). Polymorphism, in turn, is one of the three main principles of OOP, along with encapsulation and inheritance.
2.  **SOLID and GRASP:** GoF patterns help implement SOLID principles, particularly the Open/Closed Principle (OCP) and the Dependency Inversion Principle (DIP). For example, patterns like **Strategy** or **Command** are often used to replace conditional constructs (`if/else`) with polymorphic behavior, satisfying OCP.
3.  **Reuse:** GoF patterns are a mechanism for reusing not code, but architectural solutions. For example, the **Decorator** pattern allows dynamically adding new behavior to objects at runtime without changing their base code, which is an example of satisfying OCP.
4.  **Decomposition of Domain Logic:** Although GoF are system-wide patterns, they are closely related to the choice of domain logic patterns. For example, a *Rich Domain Model*, which is true OOP, allows for the easy use of all GoF patterns. In turn, enterprise patterns like **Command** (which is a GoF pattern) can be used to organize domain logic within the *Transaction Script* pattern.
