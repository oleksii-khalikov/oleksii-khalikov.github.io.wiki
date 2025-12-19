## Design Pattern Documentation: GoF Behavioral: Template Method

### 1. Pattern Name

**Template Method**.

The **Template Method** is a creational pattern that defines the skeleton of an algorithm in a superclass, allowing subclasses to change certain steps of this algorithm without changing its overall structure. It is also known as "Virtual Constructor".

Using the term "Template Method" in professional communication instantly communicates a strategy of fixing an **invariant sequence of actions (algorithm)** and delegating **variable logic (steps)** to subclasses. This is critically important for ensuring the **Open/Closed Principle (OCP)** at the class hierarchy level.

### 2. Problem

A typical problem solved by the Template Method arises when several classes have **almost identical algorithms**, but with some minor differences in the details of executing individual steps.

For example, imagine an application for analyzing corporate documents. The logic for opening and reading files (PDF, DOC, CSV) is unique for each format, but the subsequent steps, such as **data processing, analysis, and report generation**, are almost identical.

If we implement the entire algorithm in each subclass, this leads to:
1.  **Code Duplication (DRY violation):** Identical code (e.g., analysis logic) is repeated in all classes (PDFParser, CSVParser, DOCParser).
2.  **System Fragility (OCP violation):** Any change in the general logic (eg., in the analysis method) will require modification of each of the three classes, which increases the risk of errors.
3.  **Client Code Dependency:** Client code that uses these classes becomes overloaded with cumbersome conditional operators (`if`/`else` or `switch`) that choose the correct class for processing, which violates the principle of **Polymorphism** and **OCP**.

### 3. Solution

The **key idea** of the Template Method is to fix the structure of the entire algorithm in a single, unchangeable method (the Template Method), located in an **abstract superclass**.

The algorithm is broken down into a series of steps, which are implemented as separate methods. These steps can be of three types:
1.  **Abstract steps:** Must be implemented by each subclass (e.g., `extractData()`).
2.  **Optional steps:** Have a default implementation in the superclass but can be overridden (e.g., `filterData()`).
3.  **Hooks:** Optional steps with an empty body that subclasses can use to extend functionality before or after key steps (e.g., `beforeProcessing()`).

The Template Method (e.g., `processDocument()`) is **final** in the superclass to prevent its modification. Thus, subclasses can only change the details of the steps, not the overall execution flow.

#### 3.1. UML Class Diagram (PlantUML)

The diagram shows an abstract `DocumentProcessor` class (Abstract Class) containing the `processDocument()` Template Method and concrete subclasses that implement abstract steps (`extractRawData()`). This ensures the Open/Closed Principle (OCP), as adding a new format (e.g., DOC) does not require changing the existing `PDFProcessor`.

```plantuml
@startuml
skinparam ClassAttributeIconSize 0

abstract class DocumentProcessor {
  + {final} processDocument(documentPath: String): List<String>
  .. Abstract Steps ..
  # {abstract} extractRawData(documentPath: String): List<String>
  .. Common Steps ..
  # analyzeData(rawData: List<String>): List<String>
  .. Hooks ..
  # beforeProcessing(): void
}

class PDFProcessor {
  # extractRawData(documentPath: String): List<String>
}

class CSVProcessor {
  # extractRawData(documentPath: String): List<String>
}

Client --> DocumentProcessor : uses
PDFProcessor -up-|> DocumentProcessor
CSVProcessor -up-|> DocumentProcessor

note right of DocumentProcessor::processDocument
Template Method (final)
Defines the invariant algorithm:
1. beforeProcessing()
2. extractRawData()
3. analyzeData()
end note
@enduml
```

#### 3.2. Pseudocode

The pseudocode illustrates the structure of the Template Method, where the general logic is encapsulated and immutable.

```pseudocode
abstract class DocumentProcessor is
    // Template Method - fixes the sequence, cannot be changed by subclasses.
    method processDocument(documentPath: string): List<string> is
        // 1. Hook: execute optional logic before starting.
        this.beforeProcessing() 

        // 2. Abstract step: variable logic, depending on document type.
        rawData = this.extractRawData(documentPath)
        
        // 3. Common step: immutable logic, inherited from superclass.
        analyzedData = this.analyzeData(rawData)
        
        // 4. Common step: finalization.
        return this.generateReport(analyzedData)

    // Abstract step: must be implemented by subclass.
    abstract method extractRawData(documentPath: string): List<string>

    // Common step: default implementation.
    method analyzeData(rawData: List<string>): List<string> is
        // Analysis logic, common to all documents
        return rawData.filter(item -> item.isRelevant())

    // Hook: default implementation is empty (can be overridden).
    method beforeProcessing(): void is
        // Do nothing by default (Hook)
end class
```

#### 3.3. Code Example (Java Implementation)

```java
package architecture.domain;

import java.util.List;
import java.util.stream.Collectors;

/**
 * An abstract class that defines the skeleton of an algorithm (Template Method).
 * Implements the Open/Closed Principle (OCP) and DRY.
 */
public abstract class DocumentProcessor {

    // Template Method. Fixes the invariant sequence of steps.
    // It must be final to prevent changing the algorithm's structure.
    public final List<String> processDocument(String documentPath) {
        // Step 1: Hook
        beforeProcessing();

        // Step 2: Abstract, variable step.
        var rawData = extractRawData(documentPath);

        // Step 3: Common, invariant step.
        var analyzedData = analyzeData(rawData);

        // Step 4: Finalization (could also be abstract or a hook)
        return generateReport(analyzedData);
    }

    // -- Abstract steps: must be implemented by subclasses --

    /**
     * Variable step: logic specific to the file format.
     * Must be implemented by subclasses.
     */
    protected abstract List<String> extractRawData(String documentPath);

    // -- Common steps: have a default implementation (DRY) --

    /**
     * Common step: analysis logic, common to all formats.
     * Moved here to avoid duplication (DRY).
     */
    protected List<String> analyzeData(List<String> rawData) {
        System.out.println("Executing common analysis...");
        // Example: filter out irrelevant records
        return rawData.stream()
                .filter(s -> !s.contains("SKIP"))
                .collect(Collectors.toList());
    }

    // -- Hooks: optional steps --

    /**
     * Hook: allows subclasses to add logic before starting,
     * but is not mandatory to implement.
     */
    protected void beforeProcessing() {
        // Empty default implementation
        System.out.println("Starting document processing...");
    }

    protected List<String> generateReport(List<String> results) {
        System.out.printf("Report generated. Found %d relevant entries.%n", results.size());
        return results;
    }
}

// Concrete implementation for PDF format
class PDFProcessor extends DocumentProcessor {
    @Override
    protected List<String> extractRawData(String documentPath) {
        System.out.println("Reading PDF-specific bytes from: " + documentPath);
        return List.of("PDF_Entry_1", "PDF_Entry_2", "SKIP_Entry_3");
    }

    // Overriding a hook for additional logging
    @Override
    protected void beforeProcessing() {
        super.beforeProcessing();
        System.out.println("Performing PDF format validation before extraction.");
    }
}

// Concrete implementation for CSV format
class CSVProcessor extends DocumentProcessor {
    @Override
    protected List<String> extractRawData(String documentPath) {
        System.out.println("Parsing CSV delimited structure from: " + documentPath);
        return List.of("CSV_Record_A", "CSV_Record_B");
    }
    // analyzeData() and generateReport() are inherited without change (DRY)
}
```

#### 3.4. Step-by-Step Instructions (How to Implement)

To implement the Template Method pattern, follow this sequence of steps:

1.  **Analyze Algorithm and Steps:** Identify the algorithm to be standardized. Divide it into sequential steps, identifying which are **common (invariant)** to all variations and which are **unique (variable)**.
2.  **Create Abstract Class:** Create an abstract base class (`DocumentProcessor` or `GameAI`) that will contain the algorithm's skeleton.
3.  **Define Template Method:** Create a public final method (e.g., `processDocument()`) in the base class. This method should contain an invariant sequence of calls to step-methods. It is recommended to use the `final` modifier to prevent subclasses from changing the control logic.
4.  **Create Abstract Steps:** For unique, variable steps that must be implemented in each subclass (e.g., `extractRawData()`), declare the corresponding methods as **abstract** in the base class.
5.  **Move Common Code (DRY):** Move all duplicated code that is common to all variations (e.g., `analyzeData()`) into the base class so that subclasses can reuse it.
6.  **Implement Hooks:** Declare optional hook methods (e.g., `beforeProcessing()`) with an empty or base implementation, so subclasses can override them to add additional functionality (e.g., logging).
7.  **Create Concrete Classes:** Create concrete subclasses (e.g., `PDFProcessor`) that inherit from the base abstract class and provide concrete implementations for all abstract steps.

### 4. Consequences

#### Pros

1. **OCP Compliance:** The client code (and the base class) is open for extension (adding new algorithm variations via subclasses) but closed for modification.
2. **DRY (Don't Repeat Yourself):** Common algorithm code is consolidated in a superclass, eliminating logic duplication in subclasses.
3. **Structure Control:** It is guaranteed that the algorithm always executes in a fixed, correct sequence, as the template method is immutable (`final`).
4. **High Cohesion:** Logic related to a specific step (e.g., parsing CSV) remains encapsulated in the corresponding subclass.

#### Cons/Trade-offs

1. **Skeleton Rigidity:** The provided algorithm skeleton is static (at the class level). If the client needs a different execution order of steps, the Template Method pattern is not suitable. In this case, the **Strategy** pattern, which allows switching behavior at runtime, should be used.
2. **LSP Violation (Risk):** If a subclass overrides an optional step (which has a default implementation) in a way that contradicts client expectations or leads to unexpected behavior, this may violate the Liskov Substitution Principle (LSP).
3. **Complexity with a Large Number of Steps:** If an algorithm has too many steps, the Template Method can become difficult to maintain, as all these steps are described in one class, increasing its size.
4. **Dependency on Inheritance:** The pattern is based on inheritance, which is a less flexible mechanism compared to composition, used, for example, by the Strategy pattern.

---

# LLM Agent RuleSet: Template Method (Behavioral Pattern)

## 1. Recognition & Application Triggers

### 1.1. Problem Context
- Need to implement the invariant parts of an algorithm once and leave it up to subclasses to implement the parts that can vary.
- Code duplication across subclasses that implement similar algorithms.

### 1.2. Triggers
- Use to implement the invariant parts of an algorithm once and leave it up to subclasses to implement the behavior that can vary.
- Use when common behavior among subclasses should be factored and localized in a common class to avoid code duplication.

## 2. Implementation Guidelines

### 2.1. Structural Rules
1. **Define Abstract Class**: Implements the template method defining the algorithm's skeleton.
2. **Template Method**: Calls primitive operations (abstract or default). It should usually be final.
3. **Implement Concrete Classes**: Override primitive operations to provide specific behavior.

### 2.2. Java 21 & Coding Standards
- Use `interface` for abstractions and contracts.
- Use `record` for DTOs, Value Objects, and immutable messages.
- Use `var` for local variables where readability is preserved.
- **Strictly avoid `null`**: Use `Optional<T>` or empty collections.
- Use **Constructor Injection** exclusively; field injection is forbidden.
- Use **Switch Expressions** and **Pattern Matching** where applicable.
- Use **Text Blocks** (`"""`) for multi-line strings (SQL, etc.).

## 3. SOLID & GRASP Compliance

- Hollywood Principle: 'Don't call us, we'll call you.' Base class calls operations of subclasses.
- OCP: Subclasses can extend algorithm steps without changing its structure.

## 4. Mandatory Constraints for LLM

1. **LSP Compliance**: Ensure subclasses don't break the invariants of the algorithm.
2. **Number of steps**: Too many abstract steps can make implementation difficult for subclasses.

## 5. Structural Template (Java)

```java
public abstract class DataMiner {
    public final void mine(String path) {
        openFile(path);
        extractData();
        parseData();
        closeFile();
    }
    protected abstract void extractData();
    protected abstract void parseData();
    protected void openFile(String path) { /* default */ }
    protected void closeFile() { /* default */ }
}
```
