## Design Pattern Documentation: GoF Structural: Facade

### 1. Pattern Name

**Facade**. Also known as **Wrapper**, though it works with an entire subsystem.

Facade is a structural design pattern whose purpose is to provide a **simplified interface** to a complex library, framework, or any other complex set of classes.

Using the term "Facade" in professional communication immediately signals that the class so named is an access point created to reduce complexity, not an object containing main business logic. It acts as a means of **Indirection (GRASP)**, which is a tactical manifestation of the Dependency Inversion Principle (DIP) and Low Coupling.

### 2. Problem

The problem solved by Facade arises when client code (e.g., Application/Service Layer) is forced to work directly with a large number of objects belonging to a complex subsystem (e.g., a 3rd-party library or Legacy code).

Typical consequences of this problem:

1.  **High Coupling:** The business logic of client classes becomes tightly coupled with the **implementation details** of the subsystem. This requires the client to know how to initialize dozens of objects, maintain dependencies, and call methods in the correct sequence.
2.  **Fragility and Maintenance Complexity:** Any update or change in the internal structure of the subsystem (e.g., changing method signatures or replacing a framework) causes a cascade of changes in the client code.
3.  **SRP Violation:** Business logic classes become overloaded with responsibilities of initializing and managing infrastructure components that are unrelated to their primary responsibility.

Facade decides how to provide a **limited, but straightforward** interface to a subsystem that has an excessive number of features, but the client needs only a small part of its capabilities.

### 3. Solution

The key idea is to create a **Facade** class that acts as a single, unified interface that hides the internal complexity of the subsystem.

The Facade takes responsibility for:
*   **Initializing** all necessary subsystem objects.
*   **Coordinating** method calls in the correct sequence.
*   **Converting** a complex set of functions into a simple set needed by the client (e.g., a single `encode(file)` function instead of a dozen calls to `BitrateReader`, `CodecFactory`, `AudioMixer`, etc.).

The Facade is an example of **Pure Fabrication (GRASP)**, as it is not a domain object, but created exclusively to achieve architectural advantages (Low Coupling and High Cohesion). Client code interacts with the subsystem only through this simplified interface, without knowing about the internal "moving parts".

#### 3.1. UML Class Diagram (PlantUML)

The diagram demonstrates how the Facade isolates the Client from a Complex Subsystem, encapsulating all direct dependencies.

```plantuml
@startuml
skinparam defaultfontname Arial
skinparam defaultfontsize 14

title GoF: Facade

package "Domain/Application Layer" {
    class Client
    interface SubsystemFacade <<Interface>> {
        + convertVideo(filename, format): ConversionResult
    }
}

package "Infrastructure Layer" {
    class VideoConverterFacadeImpl <<Facade>> implements SubsystemFacade
    class VideoFileParser
    class CodecFactory
    class AudioProcessingUnit
}

Client --> SubsystemFacade : depends on >

VideoConverterFacadeImpl .up.|> SubsystemFacade
VideoConverterFacadeImpl *--> VideoFileParser
VideoConverterFacadeImpl *--> CodecFactory
VideoConverterFacadeImpl *--> AudioProcessingUnit

note left of VideoConverterFacadeImpl
  Implements complex coordination logic.
  (Pure Fabrication, Low Coupling)
end note

note right of SubsystemFacade
  Stable interface for the client.
  (Protected Variations, DIP)
end note

@enduml
```

#### 3.2. Pseudocode

Using the example of video conversion. The Facade hides a complex multi-step process from the client.

```pseudocode
class ConversionResult record
class OggCompressionCodec
class MPEG4CompressionCodec

class VideoConverterFacade implements SubsystemFacade is
    // Subsystem dependencies, injected via constructor (DIP)
    private fileParser: VideoFileParser
    private codecFactory: CodecFactory
    private audioUnit: AudioProcessingUnit

    method convertVideo(filename, format): ConversionResult is
        // 1. Initialize and parse input file
        file = fileParser.read(filename)
        sourceCodec = codecFactory.extractCodec(file)

        // 2. Complex codec selection logic (Hidden from client)
        if (format == "mp4") then
            destinationCodec = new MPEG4CompressionCodec()
        else
            destinationCodec = new OggCompressionCodec()
        endif

        // 3. Subsystem work coordination
        buffer = file.readBitrate(sourceCodec)
        result = buffer.convertTo(destinationCodec)
        result = audioUnit.fixAudio(result)

        // 4. Return simplified result
        return new ConversionResult(result)
```

#### 3.3. Code Example (Java Implementation)

```java
import java.util.Objects;
import java.util.UUID;

// --- 1. Subsystem Layer (Complex subsystem) ---

record RawData(UUID id, String content) {}
record EncodedData(UUID id, String encodingType, String compressedPayload) {}
record ConversionResult(UUID id, String finalData) {}

/**
 * Class simulating a complex 3rd-party library object.
 */
class DataEncoder {
    public EncodedData encode(RawData data, String method) {
        // Simulation of complex encoding logic
        if (data.content().length() > 1000) {
            return new EncodedData(data.id(), method, "COMPRESSED:" + data.content().substring(0, 10) + "...");
        }
        return new EncodedData(data.id(), method, "RAW:" + data.content());
    }
}

/**
 * Class simulating complex result processing.
 */
class ResultProcessor {
    public ConversionResult process(EncodedData data) {
        // Simulation of final processing
        if (Objects.equals(data.encodingType(), "LZMA")) {
            return new ConversionResult(data.id(), "FINAL_LZMA_OUTPUT");
        }
        return new ConversionResult(data.id(), "FINAL_DEFAULT_OUTPUT");
    }
}

// --- 2. Application Layer (Facade and Abstraction) ---

/**
 * Facade Interface. Client depends only on this abstraction (DIP/OCP).
 */
interface DataConversionFacade {
    ConversionResult convert(RawData data, String compressionPreference);
}

/**
 * Concrete Facade implementation, encapsulating subsystem complexity.
 * (Pure Fabrication, High Cohesion).
 */
class CompressionFacade implements DataConversionFacade {
    
    private final DataEncoder encoder;
    private final ResultProcessor processor;
    
    // DIP: Exclusively constructor injection
    public CompressionFacade(DataEncoder encoder, ResultProcessor processor) {
        this.encoder = Objects.requireNonNull(encoder);
        this.processor = Objects.requireNonNull(processor);
    }

    @Override
    public ConversionResult convert(RawData data, String compressionPreference) {
        // Coordination logic, hidden from client:
        // 1. Determine encoding method
        var encodingMethod = switch (compressionPreference.toLowerCase()) {
            case "high" -> "LZMA";
            case "low" -> "GZIP";
            default -> "NONE";
        };
        
        // 2. Call first subsystem component
        var encoded = encoder.encode(data, encodingMethod);
        
        // 3. Call second subsystem component
        return processor.process(encoded);
    }
}

// --- 3. Client ---

class ClientApplication {
    private final DataConversionFacade facade;

    // DIP: Client receives Facade via interface
    public ClientApplication(DataConversionFacade facade) {
        this.facade = facade;
    }

    public void runConversion(String content) {
        var rawData = new RawData(UUID.randomUUID(), content);
        
        // Client doesn't need to know about DataEncoder or ResultProcessor.
        // It calls a simple Facade method.
        var result = facade.convert(rawData, "high"); 
        
        System.out.println("Conversion successful. ID: " + result.id() + ", Result: " + result.finalData());
    }
}
```

#### 3.4. Step-by-Step Instructions (How to Implement)

Follow these steps to implement a Facade:

1.  **Identify Complexity:** Determine which classes and dependencies of the subsystem create excessive complexity for client code (often 3rd-party libraries or legacy code that cannot be changed).
2.  **Declare Facade Abstraction:** Create an interface (e.g., `DataConversionFacade`) that provides a limited and understandable set of methods needed by the client. This ensures DIP, allowing the client to work with an abstraction.
3.  **Create Facade Class:** Implement a concrete Facade class (e.g., `CompressionFacade`). This class is a **Pure Fabrication**, created for coordination management.
4.  **Inject Subsystem Dependencies:** In the Facade, add references to the subsystem classes (e.g., `DataEncoder`, `ResultProcessor`). Inject these dependencies via the constructor (Constructor Injection) to adhere to DIP.
5.  **Implement Coordination Logic:** In the Facade's methods, implement the sequence of calls to subsystem objects, intercepting and converting data as needed. The Facade is responsible for initializing and managing the lifecycle of subsystem objects.
6.  **Change Client Code:** Replace all direct calls to subsystem constructors or methods with calls to the simplified Facade interface. The client should only communicate with the Facade.
7.  **Refactoring (OCP/SRP):** Ensure that the business logic in client code is now focused (High Cohesion) on its primary responsibilities, and integration logic is isolated in the Facade (SRP). If the entire subsystem needs to be replaced, only the Facade's implementation changes, satisfying OCP.

### 4. Consequences

#### Pros

1.  **Isolation and Low Coupling:** The Facade **isolates client code** from the internal architecture of a complex subsystem, minimizing dependency (Low Coupling). This allows easy replacement of subsystems without changing the main business logic.
2.  **Simplified Interface:** Provides the client with a convenient, limited interface (Protected Variations), making complex operations accessible through a single call.
3.  **SRP Support:** Separates coordination and infrastructure management logic from the main responsibilities of business logic.
4.  **Resilience to Change (OCP):** Since the client depends on a stable Facade interface, introducing new types into the subsystem or changing its internal workings does not require modification of client code (Open/Closed Principle).
5.  **Layering Organization:** Can be used to structure a subsystem into architectural layers, defining entry points for each level.

#### Cons/Trade-offs

1.  **Increased Complexity:** Introducing an additional abstraction layer (Facade and, possibly, its interface) increases the total number of classes in the system.
2.  **God Object Risk:** If the Facade starts aggregating too many unrelated responsibilities, it can turn into a "God Object" that depends on all program classes, violating SRP and High Cohesion.
3.  **Functionality Limitation:** A Facade typically provides only limited functionality of the subsystem, which is a trade-off for simplicity. If the client needs full access to all capabilities, a Facade might not be suitable.

---

# LLM Agent RuleSet: Facade (Structural Pattern)

## 1. Recognition & Application Triggers

### 1.1. Problem Context
- A system is very complex or depends on many libraries/classes.
- Client code is tightly coupled to the internal structure of a subsystem.
- Need to provide a simple entry point to a complex subsystem.

### 1.2. Triggers
- Use when you want to provide a simple interface to a complex subsystem.
- Use when there are many dependencies between clients and the implementation classes of an abstraction.
- Use when you want to layer your subsystems.

## 2. Implementation Guidelines

### 2.1. Structural Rules
1. **Define Facade Interface/Class**: Create a class that provides a simplified API.
2. **Identify Subsystem Classes**: The complex classes that perform the actual work.
3. **Implement Delegation**: The Facade delegates client requests to the appropriate subsystem objects.
4. **Encapsulation**: Hide the complexity of the subsystem from the client.

### 2.2. Java 21 & Coding Standards
- Use `interface` for abstractions and contracts.
- Use `record` for DTOs, Value Objects, and immutable messages.
- Use `var` for local variables where readability is preserved.
- **Strictly avoid `null`**: Use `Optional<T>` or empty collections.
- Use **Constructor Injection** exclusively; field injection is forbidden.
- Use **Switch Expressions** and **Pattern Matching** where applicable.
- Use **Text Blocks** (`"""`) for multi-line strings (SQL, etc.).

## 3. SOLID & GRASP Compliance

- Low Coupling: Client depends only on the Facade.
- Indirection (GRASP): Facade provides a layer of indirection.
- Pure Fabrication: Facade is often a pure fabrication to manage complexity.

## 4. Mandatory Constraints for LLM

1. **Don't turn Facade into a God Object**: If the Facade becomes too complex, consider splitting it.
2. **Client can still access subsystem**: Facade provides a simplified view, but doesn't necessarily block access to underlying classes.

## 5. Structural Template (Java)

```java
public class VideoConverterFacade {
    public File convert(String filename, String format) {
        VideoFile file = new VideoFile(filename);
        Codec sourceCodec = CodecFactory.extract(file);
        Codec destinationCodec = (format.equals("mp4")) ? new MPEG4Codec() : new OggCodec();
        VideoFile buffer = BitrateReader.read(file, sourceCodec);
        VideoFile result = BitrateReader.convert(buffer, destinationCodec);
        return new AudioMixer().fix(result);
    }
}
```
