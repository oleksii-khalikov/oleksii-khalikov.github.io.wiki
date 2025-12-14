# GoF Patterns

Використання GoF патернів дозволяє переосмислити типові проблеми та знайти ключі до їх вирішення, а не просто копіювати код.

Ось класифікація та список шаблонів GoF, згідно з джерелами:

### Каталог Шаблонів GoF (Gang of Four)

| Категорія (Classification) | Призначення | Шаблони (Patterns) |
| :--- | :--- | :--- |
| **Породжувальні (Creational)** | Абстрагують процес інстанціювання. | Abstract Factory, Builder, Factory Method, Prototype, Singleton. |
| **Структурні (Structural)** | Стосуються того, як класи та об'єкти компонуються. | Adapter, Bridge, Composite, Decorator, Facade, Flyweight, Proxy. |
| **Поведінкові (Behavioral)** | Стосуються алгоритмів та розподілу обов'язків між об'єктами. | Chain of Responsibility, Command, Iterator, Mediator, Memento, Observer, State, Strategy, Template Method, Visitor. |

### Архітектурний Коментар щодо GoF та Принципів

Ці шаблони є ключовими для забезпечення архітектурної цілісності вашого застосунку:

1.  **Основа ООП:** Жоден із шаблонів GoF неможливий без використання успадкування (поліморфізму). Поліморфізм, у свою чергу, є одним із трьох основних принципів ООП, поряд з інкапсуляцією та успадкуванням.
2.  **SOLID та GRASP:** Шаблони GoF допомагають втілювати принципи SOLID, зокрема Принцип Відкритості/Закритості (OCP) та Принцип Інверсії Залежностей (DIP). Наприклад, такі патерни, як **Strategy** або **Command**, часто використовуються, щоб замінити умовні конструкції (`if/else`) поліморфною поведінкою, задовольняючи OCP.
3.  **Reuse (Повторне використання):** GoF патерни є механізмом повторного використання не коду, а архітектурних рішень. Наприклад, патерн **Decorator** дозволяє динамічно додавати нову поведінку до об'єктів під час виконання (runtime) без зміни їхнього базового коду, що є прикладом задоволення OCP.
4.  **Декомпозиція доменної логіки:** Хоча GoF є загальносистемними патернами, вони тісно пов'язані з вибором патернів доменної логіки. Наприклад, багата доменна модель (*Rich Domain Model*), яка є справжнім ООП, дозволяє спокійно використовувати всі GoF патерни. У свою чергу, такі корпоративні патерни, як **Command** (який є GoF патерном), можуть бути використані для організації доменної логіки в рамках патерна *Transaction Script*.

---

## Документація Патерну Проектування: GoF Creational: Factory Method | Virtual Constructor

### 1. Ім'я Патерну (Pattern Name)

**Factory Method (Фабричний Метод)**. Також відомий як **Virtual Constructor (Віртуальний Конструктор)**.

Фабричний Метод є твірним патерном, який надає інтерфейс для створення об'єктів у суперкласі, але дозволяє підкласам змінювати тип об'єктів, які будуть створюватися.

Використання стандартизованих назв патернів, як-от "Factory Method", дозволяє розробникам, незалежно від мови чи проекту, говорити "однією мовою" (common terms), що значно полегшує читання та розуміння коду. Коли ви бачите, що застосовано патерн, ви одразу розумієте, які класи мають бути, які поля вони повинні мати, і які особливості функціональності очікуються, що зменшує зусилля на реверс-інжиніринг задуму автора.

### 2. Проблема (Problem)

Проблема виникає, коли код розробника, який використовує продукт, стає жорстко прив'язаним (coupled) до конкретних класів продукту.

Розглянемо логістичний додаток. Спочатку він підтримує лише перевезення вантажівками (клас `Truck`). Якщо згодом виникає необхідність додати морські перевезення (`Ship`), більшість коду вже прив'язана до класу `Truck`. Додавання `Ship` або будь-якого іншого нового типу транспорту вимагатиме внесення змін у всій кодовій базі. Як наслідок, виникає неприємний код, переповнений умовними операторами (`if`/`switch`), які змінюють поведінку залежно від класу транспортного об'єкта.

Ця жорстка залежність порушує принцип **OCP (Open/Closed Principle)**, згідно з яким клас має бути відкритий до розширення, але закритий до модифікації. При зміні вимог (наприклад, додавання нового виду транспорту) доводиться модифікувати існуючий клієнтський код (код, що використовує транспорт), що може призвести до помилок у вже працюючій логіці.

Крім того, пряме інстанціювання об'єктів через оператор `new` у клієнтському коді порушує принцип **SRP (Single Responsibility Principle)**, оскільки клас, який має основну бізнес-логіку (наприклад, логістика), також бере на себе відповідальність за створення допоміжних об'єктів (продуктів).

### 3. Рішення (Solution)

Ключова ідея Фабричного Методу полягає у заміні прямих викликів конструктора (з використанням `new`) викликами спеціального **фабричного методу**. Об'єкти все ще створюються через `new`, але цей оператор викликається всередині фабричного методу.

**Механізм:**

1.  Визначається **інтерфейс продукту (`Product`)**, який є спільним для всіх об'єктів, що можуть бути створені.
2.  Визначається **клас творця (`Creator`)**, який оголошує **фабричний метод (`factoryMethod()`)**. Повернений тип цього методу має відповідати інтерфейсу продукту.
3.  Фабричний метод у базовому класі-творці може бути оголошений як **абстрактний**, що змушує підкласи реалізовувати власні версії цього методу.
4.  **Конкретні творці (`Concrete Creators`)** успадковують базовий клас-творець і **перевизначають фабричний метод**, щоб він повертав різні типи конкретних продуктів (`Concrete Products`).

Клієнтський код (код, що використовує творця) працює лише з абстрактними типами (`Product` та `Creator`). Це дозволяє підкласам змінювати тип створюваних об'єктів, не ламаючи клієнтську логіку.

Рішення не є готовим кодом, а є шаблоном, який необхідно адаптувати. Наприклад, фабричний метод може не створювати нові екземпляри щоразу; він може повертати вже існуючі об'єкти з кешу, пулу об'єктів або іншого джерела.

#### 3.1. UML Діаграма Класів (PlantUML)

Діаграма відображає основні ролі:
*   `Product` (Інтерфейс Продукту).
*   `ConcreteProduct` (Конкретний Продукт).
*   `Creator` (Абстрактний Творець).
*   `ConcreteCreator` (Конкретний Творець).

```plantuml
@startuml
title Factory Method Pattern

interface Product {
    + operation(): String
}

class ConcreteProductA {
    + operation(): String
}

class ConcreteProductB {
    + operation(): String
}

abstract class Creator {
    + someOperation(): String
    --
    + {abstract} factoryMethod(): Product
}

class ConcreteCreatorA {
    + factoryMethod(): Product
}

class ConcreteCreatorB {
    + factoryMethod(): Product
}

' Зв'язки успадкування та реалізації
Product <|.. ConcreteProductA
Product <|.. ConcreteProductB

Creator <|-- ConcreteCreatorA
Creator <|-- ConcreteCreatorB

' Зв'язок залежності (Creator залежить від Product, створеного через factoryMethod)
Creator ..> Product : creates

' Creator викликає factoryMethod для створення Product
ConcreteCreatorA --> ConcreteProductA : creates >
ConcreteCreatorB --> ConcreteProductB : creates >
@enduml
```

#### 3.2. Псевдокод (Pseudocode)

Цей псевдокод демонструє, як клас `Creator` використовує абстрактний `factoryMethod` для реалізації своєї основної бізнес-логіки (`someOperation`), делегуючи створення продукту підкласам.

```pseudocode
// 1. Інтерфейс Product (Транспорт)
interface Transport is
    method deliver(): string // Спільна операція
    
// 2. Конкретні Продукти (Truck та Ship)
class Truck implements Transport is
    method deliver(): string is
        return "Delivering cargo by road."

class Ship implements Transport is
    method deliver(): string is
        return "Delivering cargo by sea."

// 3. Абстрактний Творець (Logistics)
abstract class Logistics is
    // Фабричний метод оголошено абстрактним, щоб змусити підкласи реалізувати його.
    abstract method createTransport(): Transport 

    // Основна бізнес-логіка, яка використовує продукт, 
    // але не залежить від його конкретного класу.
    method planDelivery(destination: string): string is
        // Виклик фабричного методу замість оператора 'new'.
        transport = this.createTransport()
        
        result = "Logistics planning for " + destination
        result = result + " using: " + transport.deliver()
        
        return result

// 4. Конкретні Творці (RoadLogistics та SeaLogistics)
class RoadLogistics extends Logistics is
    method createTransport(): Transport is
        return new Truck()

class SeaLogistics extends Logistics is
    method createTransport(): Transport is
        return new Ship()

// Клієнтський код
class Application is
    method main() is
        RoadLogistics roadLog = new RoadLogistics()
        SeaLogistics seaLog = new SeaLogistics()
        
        // Клієнт працює з абстракцією Logistics
        print roadLog.planDelivery("Kyiv") // Використовує Truck
        print seaLog.planDelivery("Odesa") // Використовує Ship
```

#### 3.3. Приклад Коду (Java Implementation)

Наведений приклад реалізує логістичну систему, де клієнтський код працює з абстракцією `Logistics`, делегуючи створення конкретного транспортного засобу (продукту) підкласам `RoadLogistics` та `SeaLogistics`.

```java
package com.architect.factorymethod.domain;

// 1. Product Interface (Інтерфейс Продукту)
public interface Transport {
    /** Визначає операцію доставки. */
    String deliver();
}

// 2. Concrete Product A
final class Truck implements Transport {
    @Override
    public String deliver() {
        return "Delivering cargo by road (Truck).";
    }
}

// 2. Concrete Product B
final class Ship implements Transport {
    @Override
    public String deliver() {
        return "Delivering cargo by sea (Ship).";
    }
}

// 3. Creator (Абстрактний Творець)
public abstract class Logistics {

    /** 
     * Фабричний метод, який підкласи мають перевизначити 
     * для створення конкретного об'єкта Transport.
     * @return Об'єкт, що реалізує Transport.
     */
    public abstract Transport createTransport();

    /** 
     * Основна бізнес-логіка, яка використовує продукт. 
     * Не залежить від конкретного класу продукту (SOLID: DIP).
     */
    public String planDelivery(String destination) {
        // Використовуємо фабричний метод для отримання продукту.
        final var transport = createTransport();
        
        // Бізнес-логіка, відкрита до розширення нових видів транспорту (SOLID: OCP).
        return String.format("Logistics plan to %s: %s", 
                             destination, 
                             transport.deliver());
    }
}

// 4. Concrete Creator A
final class RoadLogistics extends Logistics {
    @Override
    public Transport createTransport() {
        // Створюємо Concrete Product A
        return new Truck();
    }
}

// 4. Concrete Creator B
final class SeaLogistics extends Logistics {
    @Override
    public Transport createTransport() {
        // Створюємо Concrete Product B
        return new Ship();
    }
}

// Клієнтський код (Демонстрація)
class LogisticsApp {
    public static void main(String[] args) {
        // Використовуємо Constructor Injection для впровадження Concrete Creator
        Logistics roadLog = new RoadLogistics();
        System.out.println(roadLog.planDelivery("Kyiv Industrial Park")); // Road
        
        Logistics seaLog = new SeaLogistics();
        System.out.println(seaLog.planDelivery("Odesa Port")); // Sea
    }
}
```

#### 3.4. Покрокова Інструкція (How to Implement)

Створення патерну Фабричний Метод вимагає структурованого підходу для забезпечення відповідності принципам ООП.

1.  **Створення Інтерфейсу Продукту (`Product`):** Визначте спільний інтерфейс (або абстрактний клас), який оголошує методи, що мають бути реалізовані всіма варіантами продуктів. Наприклад, `Transport` з методом `deliver()`.
2.  **Створення Конкретних Продуктів (`Concrete Products`):** Створіть класи, що реалізують інтерфейс продукту. Наприклад, `Truck` та `Ship`.
3.  **Створення Абстрактного Творця (`Creator`):** Створіть абстрактний клас, який оголошує **абстрактний фабричний метод** (наприклад, `createTransport()`). Переконайтеся, що повернений тип цього методу – це інтерфейс продукту (`Product`).
4.  **Реалізація Основної Логіки Творця:** У класі `Creator` реалізуйте основну бізнес-логіку (наприклад, `planDelivery()`), де замість прямого виклику конструктора продукту використовується виклик абстрактного фабричного методу (`this.createTransport()`).
5.  **Створення Конкретних Творців (`Concrete Creators`):** Для кожного варіанту продукту створіть підклас (наприклад, `RoadLogistics`, `SeaLogistics`), який успадковує `Creator`.
6.  **Перевизначення Фабричного Методу:** У кожному `Concrete Creator` перевизначте фабричний метод (`createTransport()`), щоб він повертав відповідний `Concrete Product`.
7.  **Заміна Інстанціювання:** Проаналізуйте клієнтський код і замініть усі прямі виклики конструкторів продуктів (`new ConcreteProductA()`) на виклики фабричних методів через `Creator`. Клієнт тепер повинен працювати з `Creator` через його абстрактний інтерфейс.

### 4. Наслідки (Consequences)

Наслідки застосування патерну Фабричний Метод необхідно оцінювати з точки зору прагматичної архітектури, враховуючи як вигоди, так і потенційні ускладнення.

#### Переваги (Pros)

1. **Зменшення зв'язності (Low Coupling):** Патерн дозволяє уникнути жорсткого зв'язування між творцем та конкретними класами продуктів. Клієнтський код працює з продуктами лише через їхній спільний інтерфейс (`Product`), що відповідає принципу **Dependency Inversion Principle (DIP)**.
2. **Принцип Відкритості/Закритості (OCP):** Можна вводити нові типи продуктів (наприклад, `AirTransport`), створюючи новий `Concrete Creator`, не змінюючи при цьому існуючий клієнтський код або базовий `Creator`. Це значно спрощує підтримку та розширення системи.
3. **Ізоляція коду створення:** Логіка створення продукту винесена в одне місце (фабричний метод), що полегшує підтримку та зміну цієї логіки.
4. **Гнучке повторне використання об'єктів:** Фабричний метод може бути використаний для повторного використання існуючих об'єктів (наприклад, з пулу об'єктів або кешу), замість створення нових, що важливо для ресурсомістких об'єктів, таких як з'єднання до бази даних.

#### Недоліки/Обмеження (Cons/Trade-offs)

1. **Збільшення складності коду:** Для реалізації патерну часто доводиться вводити багато нових класів і інтерфейсів, навіть якщо у вас лише декілька типів продуктів. Якщо ієрархія класів невелика, це може бути надмірним ускладненням (overkill).
2. **Розширена ієрархія класів:** У найгіршому випадку, для кожного нового типу продукту потрібен новий підклас `Creator`, що може призвести до "паралельних ієрархій успадкування" (Parallel Inheritance Hierarchies), які складно підтримувати.
3. **Поєднання обов'язків (SRP Trade-off):** Хоча патерн прагне до SRP, сам клас `Creator` містить як основну бізнес-логіку, так і логіку створення об'єктів. Однак, у порівнянні з іншими підходами, цей компроміс є прийнятним.

---

## Документація Патерну Проектування: GoF Creational: Abstract Factory

### 1. Ім'я Патерну (Pattern Name)

**Abstract Factory (Абстрактна Фабрика)**

Абстрактна Фабрика — це породжувальний (Creational) патерн проектування, який надає інтерфейс для створення сімейств **взаємопов'язаних або взаємозалежних продуктів**, не вказуючи їхніх конкретних класів.

Важливість цього патерну як спільного терміну ("speaking code") полягає в тому, що він одразу сигналізує архітекторам та розробникам про гарантовану сумісність продуктів, створених однією фабрикою. Це критично для забезпечення низької зв'язності (Low Coupling) і гнучкості системи, особливо на етапі ініціалізації.

### 2. Проблема (Problem)

Типова проблема виникає, коли застосунок повинен працювати з кількома **сімействами пов'язаних продуктів**, і необхідно забезпечити, щоб продукти в межах одного сімейства завжди були сумісними (наприклад, всі компоненти мають єдиний стиль: Modern, Victorian, ArtDeco).

**Критичні аспекти проблеми:**

1.  **Залежність від конкретних класів (High Coupling):** Якщо клієнтський код (наприклад, логіка, що будує набір меблів) напряму використовує оператор `new` для створення конкретних продуктів (наприклад, `new ModernChair()`, `new ModernSofa()`), він стає жорстко пов'язаним із цими класами.
2.  **Порушення OCP (Open/Closed Principle):** При додаванні нового сімейства продуктів (наприклад, меблів у стилі "Cyberpunk") довелося б змінювати значну частину клієнтського коду, що будує набори меблів, оскільки він повинен знати про нові конкретні класи.
3.  **Неузгодженість сімейств:** Якщо створення продуктів розподілене по різних частинах клієнтського коду, існує високий ризик випадкового поєднання несумісних продуктів (наприклад, стілець "Modern" і диван "Victorian").

Патерн вирішує, як створювати об'єкти з різних варіантів, не зв'язуючи клієнтський код з їхніми конкретними класами.

### 3. Рішення (Solution)

Ключова ідея Абстрактної Фабрики полягає у введенні шару абстракції — **інтерфейсу Фабрики**, який оголошує методи створення для **кожного типу продукту** (наприклад, `createChair()`, `createSofa()`). Кожна **Конкретна Фабрика** (наприклад, `ModernFurnitureFactory`) імплементує цей інтерфейс, забезпечуючи повернення продуктів, що належать до **одного сумісного варіанта**.

Клієнтський код взаємодіє виключно з цими абстрактними інтерфейсами, що дозволяє замінювати Конкретну Фабрику (змінювати стиль меблів) без зміни логіки клієнта (DIP). Фактичне створення конкретних об'єктів (оператор `new`) інкапсулюється всередині Конкретних Фабрик.

#### 3.1. UML Діаграма Класів (PlantUML)

Діаграма демонструє архітектуру Абстрактної Фабрики, використовуючи приклад створення сімейств меблів (Chair, Sofa) у різних стилях (Modern, Victorian).

```plantuml
@startuml
skinparam ClassAttributeIconSize 0
skinparam defaultFontName "Arial"

package Domain.Products <<Rectangle>> {
    interface Chair <<Abstract Product>> {
        + sitOn(): String
    }
    interface Sofa <<Abstract Product>> {
        + lieOn(): String
    }
    class ModernChair implements Chair
    class VictorianChair implements Chair
    class ModernSofa implements Sofa
    class VictorianSofa implements Sofa

    Chair <|.. ModernChair
    Chair <|.. VictorianChair
    Sofa <|.. ModernSofa
    Sofa <|.. VictorianSofa
}

package Domain.Factories <<Rectangle>> {
    interface FurnitureFactory <<Abstract Factory>> {
        + createChair(): Chair
        + createSofa(): Sofa
    }
    class ModernFurnitureFactory implements FurnitureFactory
    class VictorianFurnitureFactory implements FurnitureFactory
    
    FurnitureFactory <|.. ModernFurnitureFactory
    FurnitureFactory <|.. VictorianFurnitureFactory
}

package Application.Client {
    class FurnitureClient {
        - factory: FurnitureFactory
        + manufactureSet(): String
    }
}

' Зв'язки створення (залежність усередині Конкретних Фабрик)
ModernFurnitureFactory ..> ModernChair : <<creates>>
ModernFurnitureFactory ..> ModernSofa : <<creates>>
VictorianFurnitureFactory ..> VictorianChair : <<creates>>
VictorianFurnitureFactory ..> VictorianSofa : <<creates>>

' Залежність Клієнта від Абстракцій (DIP)
FurnitureClient o-- FurnitureFactory
FurnitureClient .> Chair
FurnitureClient .> Sofa

note right of FurnitureClient
Client depends only on
Factory interfaces (DIP).
end note

@enduml
```

#### 3.2. Псевдокод (Pseudocode)

Псевдокод демонструє, як клієнт (наприклад, модуль `OrderProcessor`) використовує Абстрактну Фабрику для створення сумісного набору продуктів, не знаючи їхніх конкретних класів.

```pseudocode
// 1. Абстрактні Продукти
interface Chair is
    method getStyle(): string
    method sitOn(): string

// 2. Абстрактна Фабрика
interface FurnitureFactory is
    method createChair(): Chair
    method createSofa(): Sofa

// 3. Конкретна Фабрика (Modern)
class ModernFurnitureFactory implements FurnitureFactory is
    method createChair(): Chair is
        return new ModernChair() // Instantiation of concrete product
    method createSofa(): Sofa is
        return new ModernSofa()

// 4. Клієнтський код
class OrderProcessor is
    private factory: FurnitureFactory // Залежність від Абстракції

    constructor OrderProcessor(factory: FurnitureFactory) is
        this.factory = factory // DIP: Введення залежності

    method assembleOrder() is
        chair = this.factory.createChair() // Створення продукту через фабрику
        sofa = this.factory.createSofa()

        // Клієнт працює тільки з інтерфейсами (Polymorphism)
        print("Created chair in style: " + chair.getStyle())
        print("Created sofa in style: " + sofa.getStyle())
        
        // Гарантія сумісності: style(chair) == style(sofa)
        if (chair.getStyle() == sofa.getStyle()) then
            print("Set is compatible and ready!")
        else
            print("ERROR: Incompatible set!")
```

#### 3.3. Приклад Коду (Java Implementation)

```java
import java.util.UUID;

// =========================================================
// 1. DOMAIN LAYER: Abstract Products (Interfaces)
// =========================================================

public interface Chair {
    String getStyle();
    String sitOn(); // Encapsulated business logic (Information Expert)
}

public interface Sofa {
    String getStyle();
    String lieOn();
}

// =========================================================
// 2. DOMAIN LAYER: Concrete Products
// =========================================================

class ModernChair implements Chair {
    @Override
    public String getStyle() {
        return "Modern";
    }

    @Override
    public String sitOn() {
        return "Sitting on a sleek modern chair. Very ergonomic.";
    }
}

class VictorianChair implements Chair {
    @Override
    public String getStyle() {
        return "Victorian";
    }

    @Override
    public String sitOn() {
        return "Sitting on a plush, ornate Victorian chair. Very formal.";
    }
}

// ... (Analogous implementations for ModernSofa and VictorianSofa)

class ModernSofa implements Sofa {
    @Override
    public String getStyle() {
        return "Modern";
    }

    @Override
    public String lieOn() {
        return "Lying on minimalist Modern sofa.";
    }
}

class VictorianSofa implements Sofa {
    @Override
    public String getStyle() {
        return "Victorian";
    }

    @Override
    public String lieOn() {
        return "Lying on luxurious Victorian chaise lounge.";
    }
}


// =========================================================
// 3. DOMAIN LAYER: Abstract Factory (Interface)
// =========================================================

public interface FurnitureFactory {
    Chair createChair();
    Sofa createSofa();
}

// =========================================================
// 4. INFRASTRUCTURE/FACTORY LAYER: Concrete Factories
// =========================================================

class ModernFurnitureFactory implements FurnitureFactory {
    @Override
    public Chair createChair() {
        return new ModernChair(); // Direct instantiation encapsulated here
    }

    @Override
    public Sofa createSofa() {
        return new ModernSofa();
    }
}

class VictorianFurnitureFactory implements FurnitureFactory {
    @Override
    public Chair createChair() {
        return new VictorianChair();
    }

    @Override
    public Sofa createSofa() {
        return new VictorianSofa();
    }
}

// =========================================================
// 5. APPLICATION LAYER: Client (The business logic consuming products)
// =========================================================

// Utility class for configuration (used in main application setup)
record FactoryConfig(String style) {}

public class FurnitureOrderService {
    private final FurnitureFactory factory; // DIP: Dependency on abstraction

    // DIP: Mandatory Constructor Injection
    public FurnitureOrderService(FurnitureFactory factory) {
        if (factory == null) {
            throw new IllegalArgumentException("Furniture Factory must not be null.");
        }
        this.factory = factory;
    }

    /**
     * Manufactures a complete, compatible set of furniture.
     * Logic relies only on abstract interfaces, ensuring Low Coupling.
     */
    public String manufactureSet() {
        // Factory guarantees compatibility within the set.
        var chair = factory.createChair(); 
        var sofa = factory.createSofa();

        if (!chair.getStyle().equals(sofa.getStyle())) {
            // This should ideally never happen if factories are implemented correctly.
            throw new IllegalStateException("Incompatible set produced by factory!");
        }

        return String.format(
            "Manufactured %s set: \n- Chair: %s\n- Sofa: %s\n",
            chair.getStyle(), 
            chair.sitOn(), 
            sofa.lieOn()
        );
    }
}

// =========================================================
// MAIN APPLICATION ENTRY POINT (Simulation/Client Setup)
// =========================================================

class ApplicationConfigurator {
    public static void main(String[] args) {
        // 1. Read configuration (often from environment/properties)
        var config = new FactoryConfig("Modern"); 

        // 2. Select Concrete Factory based on configuration
        FurnitureFactory factory;
        if ("Modern".equals(config.style())) {
            factory = new ModernFurnitureFactory();
        } else if ("Victorian".equals(config.style())) {
            factory = new VictorianFurnitureFactory();
        } else {
            throw new IllegalArgumentException("Unknown style specified.");
        }

        // 3. Instantiate Client/Service, injecting the chosen factory
        var service = new FurnitureOrderService(factory);
        
        // 4. Execute operation (Client code is decoupled and unaware of concrete styles)
        System.out.println(service.manufactureSet());

        // --- Demo OCP (changing style dynamically without changing service logic) ---
        var victorianFactory = new VictorianFurnitureFactory();
        var victorianService = new FurnitureOrderService(victorianFactory);
        System.out.println("\n--- Switching to Victorian Style (OCP) ---");
        System.out.println(victorianService.manufactureSet());
    }
}
```

#### 3.4. Покрокова Інструкція (How to Implement)

Імплементація патерну Абстрактна Фабрика вимагає чіткого структурування, що гарантує дотримання **OCP** та **DIP**.

1.  **Визначте Сімейство та Варіанти:** Створіть матрицю, що розділяє об'єкти за **типом продукту** (наприклад, Chair, Sofa) та **варіантом** (наприклад, Modern, Victorian).
2.  **Створіть Абстрактні Продукти (Interfaces):** Оголосіть інтерфейси для кожного типу продукту (`Chair`, `Sofa`). Вони повинні містити методи, необхідні клієнту (наприклад, `sitOn()`), що відповідає принципу **Поліморфізму**.
3.  **Створіть Конкретні Продукти:** Реалізуйте класи для кожного варіанту (`ModernChair`, `VictorianSofa`), які імплементують відповідні інтерфейси продуктів.
4.  **Створіть Абстрактну Фабрику (Interface):** Оголосіть інтерфейс Фабрики (`FurnitureFactory`), який містить один метод створення (наприклад, `createChair()`) для кожного типу Абстрактного Продукту. Усі методи повинні повертати Абстрактні Продукти.
5.  **Створіть Конкретні Фабрики:** Імплементуйте Абстрактну Фабрику для кожного Варіанта (`ModernFurnitureFactory`, `VictorianFurnitureFactory`). У цих класах інкапсулюйте логіку прямого створення конкретних об'єктів (використовуючи `new`), забезпечуючи, що всі створені продукти належать до одного сумісного сімейства.
6.  **Ініціалізація Фабрики:** Створіть логіку ініціалізації на етапі запуску програми, яка обирає потрібну Конкретну Фабрику (наприклад, на основі конфігурації або системних налаштувань) та інстанціює її.
7.  **Рефакторинг Клієнта (DIP):** Переконайтеся, що клієнтський код (де потрібні продукти) залежить лише від інтерфейсу Абстрактної Фабрики (через конструкторну ін'єкцію) та Абстрактних Продуктів. Замініть всі прямі виклики конструкторів (`new`) на виклики фабричних методів.

### 4. Наслідки (Consequences)

#### Переваги (Pros)

1.  **Гарантована Сумісність Продуктів:** Фабрика забезпечує, що продукти, створені в межах однієї Конкретної Фабрики, завжди сумісні.
2.  **Низька Зв'язність (Low Coupling):** Клієнтський код залежить лише від абстрактних інтерфейсів Фабрики та Продуктів (DIP), а не від конкретних класів. Це робить його стійким до змін у реалізаціях.
3.  **Дотримання OCP:** Легкість додавання нових варіантів сімейств (нових стилів меблів) без модифікації існуючого клієнтського коду, що відповідає Принципу Відкритості/Закритості.
4.  **Ізоляція Логіки Створення (SRP):** Логіка інстанціювання складних сімейств продуктів винесена в окремі класи-фабрики, що підвищує згуртованість (High Cohesion) клієнтського коду.

#### Недоліки/Обмеження (Cons/Trade-offs)

1.  **Збільшення Складності та Кількісті Коду:** Впровадження патерну вимагає створення багатьох нових класів та інтерфейсів, що може бути надмірним (over-engineering) для простих систем.
2.  **Складність Додавання Нового Типу Продукту:** Якщо необхідно додати новий **тип** продукту (наприклад, `Table`) до вже існуючого сімейства, доведеться змінювати **інтерфейс Абстрактної Фабрики** та всі її Конкретні Реалізації. Це частково порушує OCP на рівні Фабрик.
3.  **Початкова Жорсткість Абстракції:** Інтерфейс Абстрактної Фабрики визначає фіксований набір продуктів, які можуть бути створені. Якщо продукт не вписується в це сімейство, його не можна створити через цю Фабрику.

---

## Документація Патерну Проектування: GoF Creational: Builder

### 1. Ім'я Патерну (Pattern Name)

**Builder (Будівник)**

Патерн Builder дозволяє покроково конструювати складні об'єкти, при цьому використовуючи той самий код конструювання для створення різних типів або представлень кінцевого продукту. Використання "Builder" як спільного терміну миттєво комунікує про те, що логіка ініціалізації продукту була винесена з його основного класу, що є ключем до підтримки **SRP** та **Високої Згуртованості (High Cohesion)**.

### 2. Проблема (Problem)

**Проблема:** Як конструювати складні об'єкти, які вимагають трудомісткої, покрокової ініціалізації багатьох полів та вкладених об'єктів, уникаючи при цьому "телескопічних конструкторів" (monstrous constructor with lots of parameters) та експоненційного зростання ієрархії класів?.

Якщо об'єкт має, наприклад, десять необов'язкових (опціональних) параметрів, традиційний підхід вимагає створення серії перевантажених конструкторів, кожен з яких викликає основний конструктор, передаючи значення за замовчуванням для пропущених параметрів.

**Критичні наслідки цього антипатерну:**

1.  **Порушення OCP та SRP:** Кожен новий параметр, або необхідність змінити спосіб ініціалізації, вимагає модифікації всіх конструкторів, що робить клас крихким. Логіка конструювання змішується з основною бізнес-логікою класу.
2.  **Низька читабельність:** Виклики таких конструкторів є незручними та "потворними", оскільки більшість параметрів залишаються невикористаними, і клієнтський код вимушений передавати `null` або значення за замовчуванням, ускладнюючи розуміння намірів.

### 3. Рішення (Solution)

Рішення полягає у **винесенні коду конструювання об'єкта** з його власного класу в окремі об'єкти, які називаються **будівниками (builders)**.

Патерн Builder організовує конструювання об'єкта в набір послідовних кроків (наприклад, `buildWalls()`, `buildDoor()`). Для створення продукту клієнт викликає лише ті кроки, які необхідні для отримання бажаної конфігурації.

**Ключові механізми:**

*   **Builder Interface:** Визначає спільні кроки конструювання, які можуть бути реалізовані різними способами (наприклад, `WoodBuilder` та `StoneBuilder`).
*   **Product:** Об'єкт, що конструюється. Продукти, створені різними Будівниками, не обов'язково повинні мати спільний інтерфейс чи належати до однієї ієрархії класів.
*   **Director (Директор, необов'язковий):** Клас, який визначає послідовність виклику кроків конструювання. Він корисний для створення та повторного використання типових конфігурацій (наприклад, `constructSportsCar()` або `constructSUV()`). Клієнт взаємодіє з Директором, щоб запустити процес конструювання, і отримує результат від Будівника.

Важливо: Будівник не дозволяє іншим об'єктам отримати доступ до продукту, поки його конструювання не завершене.

#### 3.1. UML Діаграма Класів (PlantUML)

Діаграма відображає класичну структуру патерну Builder, де Директор використовує інтерфейс Будівника для створення складного Продукту.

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

#### 3.2. Псевдокод (Pseudocode)

На прикладі Директора, що конструює спортивний автомобіль, демонструється, як Будівник ізолює логіку конструювання від клієнтського коду та Директора.

```pseudocode
// Клас Продукту (Car)
class Car is 
    field engine: Engine
    field seats: int

// Інтерфейс Будівника
interface CarBuilder is
    method reset()
    method setEngine(engine: Engine): CarBuilder
    method setSeats(count: int): CarBuilder
    method getResult(): Car

// Конкретний Будівник
class SportsCarBuilder implements CarBuilder is
    private field car: Car // Продукт, що будується

    method reset() is
        this.car = new Car()
    
    method setEngine(engine: Engine): CarBuilder is
        // Логіка, специфічна для SportsCar
        this.car.engine = engine 
        return this
    
    method getResult(): Car is
        product = this.car
        this.reset() // Скидання для можливості подальшого використання
        return product

// Клас Директора
class Director is
    // Визначення послідовності кроків
    method constructSportsCar(builder: CarBuilder) is
        builder.reset()
        builder.setSeats(2)
        builder.setEngine(new SportEngine())
        // ... інші обов'язкові кроки
        
// Клієнтський Код
class Application is
    method assemble() is
        director = new Director()
        sportBuilder = new SportsCarBuilder()
        
        // Клієнт делегує конструювання Директору
        director.constructSportsCar(sportBuilder)
        
        // Отримання кінцевого продукту від Будівника
        car = sportBuilder.getResult() 
```

#### 3.3. Приклад Коду (Java Implementation)

```java
package com.architect.creational.builder;

import java.util.Objects;

// Value Object/Entity для вкладених компонентів
record Engine(String type, int power) {
    public Engine {
        Objects.requireNonNull(type, "Engine type cannot be null");
        if (power <= 0) {
            throw new IllegalArgumentException("Engine power must be positive.");
        }
    }
}

// Продукт, що конструюється (Car) — незмінна сутність
record Car(
    String chassisNumber, 
    Engine engine, 
    int seats, 
    boolean hasGps) 
{
    public Car {
        // Забезпечення інваріантів доменної моделі
        Objects.requireNonNull(chassisNumber, "Chassis number is mandatory.");
        Objects.requireNonNull(engine, "Engine is mandatory.");
        if (seats < 1) {
            throw new IllegalArgumentException("Car must have at least one seat.");
        }
    }
}

// -----------------------------------------------------------
// 1. Інтерфейс Будівника (Builder Interface)
// -----------------------------------------------------------

interface CarBuilder {
    CarBuilder setChassis(String chassisNumber);
    CarBuilder setEngine(Engine engine);
    CarBuilder setSeats(int count);
    CarBuilder setGps(boolean hasGps);
    
    /**
     * Завершує конструювання та повертає кінцевий продукт.
     * Після цього Будівник скидається (або створюється новий).
     */
    Car build();
}

// -----------------------------------------------------------
// 2. Конкретний Будівник (Concrete Builder)
// -----------------------------------------------------------

class SportsCarBuilder implements CarBuilder {
    private String chassisNumber;
    private Engine engine;
    private int seats = 2; // Значення за замовчуванням
    private boolean hasGps = true;

    // Скидання стану не потрібне, оскільки ми створюємо новий об'єкт Car
    // лише у методі build(), забезпечуючи його незмінність.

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
        // Виконуємо фінальні валідації перед створенням незмінного об'єкта
        if (engine == null) {
            throw new IllegalStateException("Cannot build car: Engine must be set.");
        }
        if (chassisNumber == null) {
             throw new IllegalStateException("Cannot build car: Chassis number must be set.");
        }
        
        // Створення незмінного об'єкта (record)
        return new Car(chassisNumber, engine, seats, hasGps);
    }
}

// -----------------------------------------------------------
// 3. Директор (Director) - для типових конфігурацій
// -----------------------------------------------------------

class CarDirector {
    
    // Метод, що конструює типовий Sports Car (рецепт)
    public Car constructSportsCar(CarBuilder builder, String chassis) {
        var sportEngine = new Engine("V8 Turbo", 550);
        
        return builder
            .setChassis(chassis)
            .setEngine(sportEngine)
            .setSeats(2)
            .setGps(true)
            .build();
    }
    
    // Метод, що конструює типовий Utility Vehicle
    public Car constructSUV(CarBuilder builder, String chassis) {
        var standardEngine = new Engine("V6 Standard", 250);
        
        return builder
            .setChassis(chassis)
            .setEngine(standardEngine)
            .setSeats(5)
            .setGps(false) // Економія на GPS
            .build();
    }
}

// -----------------------------------------------------------
// 4. Клієнтський Код (Application)
// -----------------------------------------------------------

class Application {
    public static void main(String[] args) {
        var director = new CarDirector();
        var builder = new SportsCarBuilder(); 
        
        // 1. Конструювання через Директора
        var ferrari = director.constructSportsCar(builder, "FERRARI-001");
        System.out.println("Constructed: " + ferrari);

        // 2. Конструювання безпосередньо через Будівника (для кастомних конфігурацій)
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

#### 3.4. Покрокова Інструкція (How to Implement)

Імплементація патерну Builder вимагає чіткої послідовності дій, спрямованих на ізоляцію логіки конструювання.

1.  **Визначити незалежні виміри:** Переконайтеся, що ви чітко можете визначити кроки конструювання, які є спільними для всіх представлень продукту (наприклад, встановлення двигуна, сидінь).
2.  **Декларувати інтерфейс продукту:** Якщо продукт має бути незмінним (`record` у Java 21), переконайтеся, що його кінцевий клас повністю інкапсулює стан.
3.  **Декларувати інтерфейс Будівника (`CarBuilder`):** Створіть інтерфейс, який декларує всі можливі кроки конструювання (наприклад, `setEngine()`, `setSeats()`). Методи повинні повертати сам об'єкт Будівника для підтримки ланцюгового (fluent) виклику.
4.  **Створити Конкретні Будівники:** Для кожного представлення продукту (наприклад, `SportsCarBuilder`) створіть клас, що реалізує інтерфейс `CarBuilder`. Усередині цих класів зберігайте робочий стан продукту (зазвичай у приватних полях).
5.  **Імплементувати метод `build()`:** Додайте метод, який повертає кінцевий, повністю сконфігурований об'єкт. Цей метод повинен виконувати фінальні перевірки, щоб гарантувати, що продукт є валідним перед поверненням.
6.  **Створити Директора (необов'язково):** Створіть клас `Director`, який інкапсулює типові послідовності кроків (рецепти) для побудови поширених конфігурацій продукту. Директор приймає `CarBuilder` через конструктор або метод, працюючи лише з інтерфейсом Будівника.
7.  **Замінити прямі виклики:** Замініть усі прямі виклики конструкторів продукту у клієнтському коді на виклики відповідних методів на об'єкті Будівника або Директора.

### 4. Наслідки (Consequences)

#### Переваги (Pros)

1.  **Покрокове конструювання:** Можливість створювати об'єкти крок за кроком, відкладати етапи конструювання або запускати кроки рекурсивно.
2.  **Слабка зв'язаність та SRP:** Ви ізолюєте складний код конструювання від основної бізнес-логіки продукту, що забезпечує чітке дотримання **Принципу Єдиної Відповідальності (SRP)**.
3.  **Повторне використання:** Той самий код конструювання (у Директорі) може бути використаний для побудови різних представлень продукту, шляхом підстановки різних Конкретних Будівників.
4.  **Уникнення телескопічних конструкторів:** Ви усуваєте необхідність у громіздких конструкторах з великою кількістю параметрів, що значно підвищує читабельність клієнтського коду.

#### Недоліки/Обмеження (Cons/Trade-offs)

1.  **Збільшення складності коду:** Патерн вимагає створення кількох нових класів та інтерфейсів (`Builder`, `ConcreteBuilder`, `Director`), що збільшує загальну складність структури, особливо для простих об'єктів.
2.  **Початковий оверхед:** Якщо об'єкт, який ви будуєте, має лише кілька параметрів і рідко змінюється, застосування Builder може бути надмірним (over-engineering).
3.  **Необхідність Директора:** Для реалізації типових "рецептів" конструювання потрібен клас Директора, що додає ще один рівень абстракції, хоча він є необов'язковим.

---

## Документація Патерну Проектування: GoF Creational: Prototype | Clone

### 1. Ім'я Патерну (Pattern Name)

**Prototype (Прототип)**. Також відомий як **Clone (Клон)**.

Це породжувальний (creational) патерн проектування, який дозволяє створювати копії існуючих об’єктів, не прив'язуючи код, що здійснює копіювання, до конкретних класів цих об'єктів,. У професійному діалозі використання терміну "Прототип" одразу вказує на механізм, де об'єкт сам ініціює своє копіювання (клонування), забезпечуючи незалежність клієнтського коду від деталей його конструктора,.

### 2. Проблема (Problem)

Проблема полягає у необхідності створення точної копії об'єкта, не розкриваючи при цьому його внутрішньої структури і не створюючи надмірної залежності клієнтського коду від конкретного класу, який клонується,.

Типові труднощі включають:

1.  **Порушення Інкапсуляції (Information Hiding):** Традиційне копіювання ("ззовні") вимагає доступу до всіх полів вихідного об'єкта, включаючи приватні. Це не завжди можливо, а якщо можливо, то робить клас крихким і порушує інкапсуляцію,.
2.  **Жорстка Зв'язаність (High Coupling):** Клієнтський код, який створює копію, повинен знати конкретний клас об'єкта для використання оператора `new`. Це унеможливлює роботу з об'єктами через загальний інтерфейс, якщо їхній конкретний тип невідомий заздалегідь (наприклад, коли метод приймає `Object`, що імплементує лише `Prototype`),.
3.  **Вибух Підкласів (Subclassing Explosion):** Коли складний об'єкт має десятки полів і сотні можливих конфігурацій (наприклад, складні дерева або графічні структури), клонування попередньо налаштованих прототипів є більш гнучкою альтернативою, ніж створення незліченної кількості підкласів для кожної конфігурації,.

### 3. Рішення (Solution)

Ключова ідея полягає у **делегуванні процесу клонування самому об’єкту** (прототипу). Кожен клас, який має бути клонований, повинен імплементувати спільний інтерфейс `Prototype` (зазвичай з єдиним методом `clone()`),.

Механізм клонування реалізується наступним чином:

1.  **Спільний Інтерфейс:** Вводиться інтерфейс `Prototype` (або, за традицією Java, `Cloneable` із перевизначеним `clone()`).
2.  **Конструктор Прототипу:** Кожен конкретний клас-прототип визначає спеціальний конструктор, який приймає як аргумент екземпляр того ж класу. Цей конструктор відповідає за копіювання значень усіх полів (включаючи приватні, які доступні всередині класу),.
3.  **Метод `clone()`:** В імплементації `clone()` викликається конструктор прототипу, передаючи `this` як аргумент: `return new ConcretePrototype(this)`.

Таким чином, клієнтський код взаємодіє виключно з інтерфейсом `Prototype`, забезпечуючи слабку зв'язаність (**Low Coupling**) та дотримання принципу **Information Expert (GRASP)**, оскільки логіка копіювання стану знаходиться в тому класі, який цим станом володіє.

#### 3.1. UML Діаграма Класів (PlantUML)

Діаграма відображає структуру патерну, де AbstractShape є базовим класом-прототипом, який визначає логіку клонування, а ShapeRegistry (який часто реалізується як Singleton) слугує точкою доступу до попередньо сконфігурованих об'єктів,.

```puml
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

#### 3.2. Псевдокод (Pseudocode)

Псевдокод демонструє ключову ідею — реалізацію конструктора для копіювання (для копіювання приватних полів) та поліморфний метод `clone()`,.

```pseudocode
// 1. Інтерфейс Прототипу
interface ShapePrototype is
    method clone(): ShapePrototype

// 2. Базовий Абстрактний Прототип
abstract class AbstractShape implements ShapePrototype is
    protected field id: UUID
    protected field color: String

    // Конструктор: Ініціалізація нових об'єктів
    constructor AbstractShape(id: UUID, color: String) is
        this.id = id
        this.color = color

    // Конструктор Прототипу: Копіювання стану
    constructor AbstractShape(source: AbstractShape) is
        this.id = new UUID() // Варіація: Новий ID для копії
        this.color = source.color

// 3. Конкретний Прототип (наприклад, Прямокутник)
class Rectangle extends AbstractShape is
    private field width: int
    private field height: int

    // Конструктор Прототипу (викликає батьківський конструктор для копіювання базового стану)
    constructor Rectangle(source: Rectangle) is
        super(source) // Копіює ID та color
        this.width = source.width
        this.height = source.height

    // Імплементація поліморфного клонування
    method clone(): ShapePrototype is
        return new Rectangle(this)

// 4. Клієнтський Код (Керування Реєстром)
class ApplicationConfigurator is
    private field registry: ShapeRegistry

    method initializePrototypes() is
        // Створюємо та реєструємо попередньо налаштований прототип
        prototype = new Rectangle(initialId, "Red", 100, 50)
        registry.add("LargeRedRectangle", prototype)

    method executeBusinessLogic() is
        // Клієнтський код отримує копію, не знаючи про конкретний клас Rectangle
        var clone = registry.get("LargeRedRectangle").clone()
        clone.resize(200, 100) // Змінюємо копію, не впливаючи на прототип у реєстрі
```

#### 3.3. Приклад Коду (Java Implementation)

```java
package com.architect.domain.model;

import java.util.UUID;

// Value Object для кольору (Immutable)
record Color(int r, int g, int b) {}

// Value Object для розмірів (Immutable)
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
    // Поліморфний метод клонування
    ShapePrototype clone();
    void draw(); // Для демонстрації поведінки
}

// =========================================================
// DOMAIN LAYER - ABSTRACT PROTOTYPE
// =========================================================

abstract class AbstractShape implements ShapePrototype {
    // Приватні поля, доступні для копіювання лише в межах класу/конструктора
    private final UUID id;
    private Color color;

    // 1. Конструктор для створення нового об'єкта
    protected AbstractShape(UUID id, Color color) {
        this.id = id;
        this.color = color;
    }

    // 2. КОНСТРУКТОР ПРОТОТИПУ: Приймає існуючий об'єкт для копіювання
    protected AbstractShape(AbstractShape source) {
        // Копіювання приватних полів. Генеруємо новий ID для уникнення God Object / помилок персистентності
        this.id = UUID.randomUUID(); 
        this.color = source.color; // Shallow copy of immutable Value Object
    }

    // Геттери, щоб дотримуватися Rich Domain Model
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

    // Звичайний конструктор
    public Circle(UUID id, Color color, int radius) {
        super(id, color);
        this.radius = radius;
    }

    // Конструктор клонування
    private Circle(Circle source) {
        super(source); // Копіюємо базові поля
        this.radius = source.radius;
    }

    @Override
    public ShapePrototype clone() {
        // Делегуємо створення нового об'єкта внутрішньому конструктору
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
        // Deep copy для Dimensions, якщо це mutable object. 
        // Оскільки Dimensions - record (immutable), достатньо shallow copy.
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
    // Реєстр (Cache) для зберігання попередньо сконфігурованих прототипів
    private final Map<String, ShapePrototype> prototypes;

    public ShapeRegistry() {
        this.prototypes = new HashMap<>();
        // Ініціалізація базових прототипів при старті (налаштування)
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
        // Отримуємо прототип та створюємо його копію
        var prototype = prototypes.get(key);
        if (prototype == null) {
            throw new IllegalArgumentException("Prototype not found: " + key);
        }
        // КЛЮЧОВИЙ МОМЕНТ: Завжди повертаємо КЛОН, а не сам прототип
        return prototype.clone(); 
    }
}

// =========================================================
// CLIENT CODE / APPLICATION ENTRY
// =========================================================
class ClientApplication {
    public static void main(String[] args) {
        var registry = new ShapeRegistry();
        
        // Клієнт просить об'єкт за ключем і отримує його КОПІЮ.
        // Клієнт не залежить від класів Circle або Rectangle.
        var blueSquare = registry.get("BlueSquare"); 
        var circleCopy = registry.get("DefaultCircle");

        // Зміна копії не впливає на прототип у реєстрі
        blueSquare.draw(); 
        
        // Демонстрація поліморфного клонування
        ShapePrototype anotherCopy = circleCopy.clone();
        anotherCopy.draw();
        
        // Перевірка, що це різні об'єкти, а не одна й та сама інстанція
        System.out.println("Are they the same object? " + (circleCopy == anotherCopy)); 
    }
}
```

#### 3.4. Покрокова Інструкція (How to Implement)

Патерн Прототип слід впроваджувати послідовно для забезпечення контрольованого клонування:

1.  **Визначення Інтерфейсу Прототипу:** Оголосіть публічний інтерфейс (`ShapePrototype`), який містить єдиний поліморфний метод `clone()`. Цей метод повинен повертати об'єкт того ж типу, що і сам інтерфейс,.
2.  **Створення Конструктора Копіювання (Prototype Constructor):** У базовому класі-прототипі (`AbstractShape`) та у всіх конкретних класах-прототипах (`Circle`, `Rectangle`) створіть захищений (private/protected) конструктор, який приймає як аргумент екземпляр власного типу. Цей конструктор відповідає за копіювання значень усіх полів (включаючи приватні), забезпечуючи інкапсуляцію,.
3.  **Імплементація Поліморфного `clone()`:** У кожному конкретному класі (`Circle`, `Rectangle`) реалізуйте метод `clone()` так, щоб він викликав конструктор копіювання з аргументом `this` (наприклад, `return new Circle(this)`). Це гарантує, що повертається коректний тип, і вся логіка копіювання інкапсульована,.
4.  **Створення Реєстру Прототипів (Prototype Registry) (опціонально, але рекомендовано):** Створіть клас-фабрику (`ShapeRegistry`), який буде зберігати часто використовувані, попередньо налаштовані об'єкти (`prototypes`) у внутрішній колекції (наприклад, `Map`),.
5.  **Заміна Прямої Ініціалізації:** У клієнтському коді знайдіть усі прямі виклики конструкторів (`new`) для створення складних об'єктів і замініть їх на виклики `registry.get(key).clone()`. Це забезпечує незалежність клієнта від конкретних класів прототипів,.

### 4. Наслідки (Consequences)

#### Переваги (Pros)

1.  **Уникнення Жорсткої Зв'язаності:** Клієнтський код залежить лише від інтерфейсу `Prototype`, а не від конкретних класів об'єктів, що підвищує гнучкість і робить код стійким до змін у реалізаціях,.
2.  **Дотримання OCP:** Додавання нових типів об'єктів, які можуть бути клоновані, не вимагає зміни клієнтського коду, що працює з інтерфейсом `Prototype`.
3.  **Усунення Надлишкової Ініціалізації:** Патерн дозволяє позбутися повторюваного коду ініціалізації, замість цього використовуючи клонування вже готових, попередньо налаштованих прототипів,.
4.  **Зручність Створення Складних Об'єктів:** Особливо ефективно для складних структур (наприклад, дерев Composite), які можна клонувати повністю, не будуючи їх з нуля.

#### Недоліки/Обмеження (Cons/Trade-offs)

1.  **Складність Клонування Складних Структур:** Реалізація глибокого копіювання (deep copy) для об'єктів зі складними внутрішніми залежностями або циклічними посиланнями може бути дуже складною і вимагати ретельної реалізації конструктора копіювання.
2.  **Збільшення Складності Структури:** Введення інтерфейсів та додаткових конструкторів може збільшити загальну кількість класів порівняно з простим використанням `new` для простих об'єктів.
3.  **Порушення OCP на Рівні Ієрархії Елементів:** Якщо ієрархія класів-прототипів є вже існуючою, додавання методу `clone()` до кожного класу вимагає модифікації цих класів, що може здаватися порушенням OCP.

---

## Документація Патерну Проектування: GoF Creational: Singleton

### 1. Ім'я Патерну (Pattern Name)

**Singleton (Одинак)**

Singleton — це креаційний патерн проектування, який гарантує, що клас має лише один екземпляр, забезпечуючи при цьому глобальну точку доступу до цього екземпляра. Як спільний термін, "Одинак" дозволяє розробникам швидко ідентифікувати компоненти, які керують доступом до shared resource (спільного ресурсу), такого як, наприклад, конфігурація або пул з'єднань до бази даних,.

### 2. Проблема (Problem)

Патерн Singleton вирішує дві пов'язані проблеми одночасно, що є причиною його суперечливості та порушення SRP,:

1.  **Гарантія єдиного екземпляра:** У системі часто виникає потреба в об'єктах, які повинні існувати в єдиному екземплярі, щоб контролювати доступ до обмежених ресурсів (наприклад, коннекція до БД, логер, або налаштування середовища),. Традиційний конструктор не може забезпечити цю гарантію, оскільки виклик `new` за визначенням завжди повертає новий об'єкт.
2.  **Безпечний глобальний доступ:** Необхідно надати зручну, глобальну точку доступу до цього єдиного екземпляра з будь-якої частини програми,. Якщо для цього використовувати прості глобальні змінні, існує ризик, що код може випадково перезаписати посилання на цей важливий об'єкт, що призведе до збою системи,.

### 3. Рішення (Solution)

Ключова ідея патерну Singleton полягає в тому, щоб **заборонити створення об'єкта ззовні** та **контролювати його інстанціювання зсередини**. Це досягається шляхом перетворення класу на самокеровану фабрику для свого єдиного екземпляра.

**Основні механізми:**

1.  **Приватний конструктор:** Конструктор класу робиться приватним, що унеможливлює використання оператора `new` клієнтським кодом,.
2.  **Статичний метод `getInstance()`:** Створюється публічний статичний метод, який є єдиною точкою доступу до об'єкта. Цей метод реалізує механізм **лінивої ініціалізації (Lazy Initialization)**: при першому виклику він створює єдиний екземпляр, зберігає його у статичному полі, а при всіх наступних викликах повертає вже збережений об'єкт,.

Для забезпечення коректної роботи в багатопотоковому середовищі (multithreaded environment) необхідна спеціальна обробка, щоб уникнути створення кількох екземплярів (race condition),.

#### 3.1. UML Діаграма Класів (PlantUML)

Діаграма відображає основні елементи патерну Singleton, де клас **DatabaseConnectionSingleton** виступає Одинаком, контролюючим доступ до shared resource.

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

#### 3.2. Псевдокод (Pseudocode)

Наведений псевдокод демонструє алгоритм лінивої ініціалізації із захистом від багатопотоковості (Double-Checked Locking, що відповідає вимогам джерела).

```pseudocode
class DatabaseConnectionSingleton is
    // Поле для зберігання єдиного екземпляра
    private static field instance: DatabaseConnectionSingleton

    // Приватний конструктор забороняє пряме створення
    private constructor DatabaseConnectionSingleton() is
        // Ініціалізація з'єднання з БД
    
    // Статичний метод для контрольованого доступу
    public static method getInstance(): DatabaseConnectionSingleton is
        if (DatabaseConnectionSingleton.instance == null) then
            // Захоплення блокування потоку
            acquireThreadLock()
            // Повторна перевірка на null, щоб уникнути race condition
            if (DatabaseConnectionSingleton.instance == null) then
                DatabaseConnectionSingleton.instance = new DatabaseConnectionSingleton()
        return DatabaseConnectionSingleton.instance
    
    public method query(sql) is
        // Логіка виконання бізнес-функції Одинака
```

#### 3.3. Приклад Коду (Java Implementation)

Хоча для безпеки в багатопотоковому середовищі часто застосовують DCL або Initialization-on-demand holder idiom, наведений приклад демонструє класичний механізм DCL, який відповідає концепції, описаній у джерелах, з використанням `volatile` для коректної публікації змін.

```java
package com.architect.infrastructure.database;

// Singleton повинен бути final, оскільки його логіка контролюється зсередини і не призначена для наслідування.
public final class DatabaseManager {
    
    // Використання volatile гарантує коректну публікацію об'єкта після ініціалізації
    private static volatile DatabaseManager instance;

    /**
     * Приватний конструктор, що забороняє інстанціювання ззовні.
     */
    private DatabaseManager() {
        // У цьому блоці відбувається ресурсомістке налаштування, 
        // яке має бути виконано лише один раз.
        if (instance != null) {
            // Захист від рефлексії (хоча є більш надійні методи)
            throw new IllegalStateException("Singleton already instantiated.");
        }
        System.out.println("LOG: Initializing permanent database connection pool...");
    }

    /**
     * Глобальна точка доступу до єдиного екземпляра.
     * Реалізує ліниву ініціалізацію та потокову безпеку (Double-Checked Locking).
     * @return єдиний екземпляр DatabaseManager.
     */
    public static DatabaseManager getInstance() {
        // Перша перевірка (без блокування) для швидкості.
        if (instance == null) {
            // Блокування лише при першому створенні.
            synchronized (DatabaseManager.class) {
                // Друга перевірка, щоб гарантувати, що інший потік не створив об'єкт,
                // поки поточний потік очікував на блокування.
                if (instance == null) {
                    instance = new DatabaseManager();
                }
            }
        }
        return instance;
    }

    /**
     * Приклад бізнес-функціоналу Одинака (контроль доступу до ресурсу).
     */
    public void executeQuery(String sql) {
        // Логіка використання єдиного з'єднання БД
        if (sql.isBlank()) {
            throw new IllegalArgumentException("SQL query cannot be blank.");
        }
        System.out.printf("DB LOG: Executed [%s] on shared resource.\n", sql);
    }
}
```

#### 3.4. Покрокова Інструкція (How to Implement)

Створення та використання патерну Singleton:

1.  **Додайте приватне статичне поле:** Додайте до класу приватне статичне поле для зберігання єдиного екземпляра Одинака.
2.  **Створіть публічний статичний метод:** Оголосіть публічний статичний метод, наприклад, `getInstance()`, який буде єдиним способом отримання екземпляра.
3.  **Імплементуйте ліниву ініціалізацію:** Усередині статичного методу реалізуйте "ліниву ініціалізацію" (Lazy Initialization): при першому виклику створіть новий об'єкт і збережіть його в статичному полі. При всіх наступних викликах повертайте кешований екземпляр.
4.  **Забезпечте потокову безпеку:** Якщо система є багатопотоковою, додайте механізм синхронізації (наприклад, `synchronized` блок або DCL), щоб запобігти створенню кількох екземплярів різними потоками,.
5.  **Приватізуйте конструктор:** Зробіть конструктор класу приватним, щоб заборонити клієнтському коду використовувати оператор `new`,.
6.  **Замініть виклики конструктора:** Перегляньте клієнтський код і замініть усі прямі виклики конструктора Одинака на виклики його статичного методу `getInstance()`.

### 4. Наслідки (Consequences)

#### Переваги (Pros)

1.  **Гарантія єдиного екземпляра:** Патерн гарантує, що існує лише один екземпляр класу.
2.  **Контрольований глобальний доступ:** Надає глобальну, але безпечну точку доступу до екземпляра, захищаючи його від несанкціонованого перезапису,.
3.  **Лінива ініціалізація:** Об'єкт створюється лише тоді, коли його вперше запитують, що економить системні ресурси на старті програми.
4.  **Слугує Фасадом:** Часто використовується для реалізації Фасаду до складної підсистеми, ховаючи механізм створення об'єктів,.

#### Недоліки/Обмеження (Cons/Trade-offs)

1.  **Порушення SRP:** Патерн порушує Принцип Єдиної Відповідальності (SRP), оскільки вирішує дві проблеми (гарантія єдиності та глобальний доступ), а не одну,.
2.  **Складність тестування:** Об'єкти-Одинаки вкрай важко тестувати, оскільки приватний конструктор і статичні методи ускладнюють створення тестових заглушок (mock objects). Багато фреймворків тестування покладаються на успадкування, що неможливо застосувати до класів із приватними конструкторами та статичними методами.
3.  **Потреба в синхронізації:** Потрібна спеціальна обробка в багатопотоковому середовищі (блокування) для уникнення race condition, що може ускладнити код та вплинути на продуктивність при першому зверненні,.
4.  **Маскування поганого дизайну:** Використання Одинака може приховувати надмірну зв'язність (coupling) між компонентами програми, які занадто багато знають один про одного.
5.  **Проблеми з серіалізацією:** Екземпляри Одинаків, особливо у розподілених системах, важко серіалізувати/десеріалізувати, що може призвести до створення додаткових екземплярів, порушуючи гарантію єдиності.

---

## Документація Патерну Проектування: GoF Structural: Adapter | Wrapper

### 1. Ім'я Патерну (Pattern Name)

**Adapter (Адаптер)**. Також відомий як **Wrapper (Обгортка)**.

**Призначення:** Адаптер — це структурний патерн, який дозволяє об'єктам з несумісними інтерфейсами співпрацювати.

Використання терміну "Адаптер" у професійному спілкуванні миттєво ідентифікує, що дана частина коду відповідає за перетворення інтерфейсу або формату даних одного об'єкта, щоб він став придатним для використання іншим об'єктом. Це є критично важливим для забезпечення єдиної мови (Speaking Code) в команді.

### 2. Проблема (Problem)

Типова проблема виникає, коли необхідно використати наявний клас (Службу/Service), але його інтерфейс (назви методів, типи даних, порядок параметрів) не сумісний з інтерфейсом, якого очікує ваш клієнтський код (Client Interface).

**Чому це критично:**
1.  **Неможливість Модифікації:** Часто Service є частиною зовнішньої 3rd-party бібліотеки, застарілого (Legacy) коду або має велику кількість залежностей, що унеможливлює або робить небажаною його пряму зміну.
2.  **Висока Зв'язаність:** Якщо клієнтський код починає містити логіку перетворення даних (наприклад, перетворення XML на DTO) або хардкодить виклики несумісних методів, він стає сильно залежним від деталей Service. Будь-яка зміна в Service (наприклад, зміна XML-формату) призводить до каскаду змін у клієнті.
3.  **Порушення SRP:** Логіка бізнесу клієнта змішується з логікою інтеграції та перетворення даних, порушуючи Принцип Єдиної Відповідальності (SRP).

### 3. Рішення (Solution)

Рішення полягає у створенні спеціального класу-посередника — **Адаптера**.

**Ключова ідея:** Адаптер (Adapter) повинен:
1.  Успадкувати або імплементувати інтерфейс, який очікує Клієнт (Client Interface).
2.  Містити посилання на об'єкт, який потрібно адаптувати (Service), використовуючи принцип композиції (Object Adapter).
3.  Перехоплювати виклики від Клієнта через Client Interface та транслювати їх у виклики методів Service у тому форматі та порядку, який Service очікує.

Таким чином, Адаптер виступає як проміжний об'єкт (Indirection), що зменшує пряму залежність між клієнтом та несумісною службою. Клієнтський код працює з Адаптером через абстрактний інтерфейс, не знаючи про конкретну реалізацію Service.

#### 3.1. UML Діаграма Класів (PlantUML)

Використовуємо підхід **Object Adapter (Адаптер об'єктів)**, який базується на композиції.

```plantuml
@startuml
!theme toy

title "GoF Pattern: Object Adapter"

interface ClientTarget << Target Interface >> {
    + processData(request: RequestDto): ResponseDto
}

class LegacyService << Service >> {
    + processXml(xmlInput: String): String
}

class LegacyToClientAdapter << Adapter >> {
    - service: LegacyService
    + processData(request: RequestDto): ResponseDto
    -- internal logic --
    - convertToXml(request: RequestDto): String
    - convertFromXml(xmlResponse: String): ResponseDto
}

class Client << Client >> {
    - target: ClientTarget
    + performOperation()
}

Client .> ClientTarget : depends on >

LegacyToClientAdapter .up.|> ClientTarget
LegacyToClientAdapter *-down- LegacyService : wraps (composition)

note right of LegacyToClientAdapter
    Performs data format conversion
    (e.g., DTO -> XML -> DTO)
end note

@enduml
```

#### 3.2. Псевдокод (Pseudocode)

Псевдокод демонструє логіку перетворення всередині класу `LegacyToClientAdapter`.

```pseudocode
// 1. Інтерфейс, який очікує клієнт
interface ClientTarget is
    method processData(request: RequestDto): ResponseDto

// 2. Клас, який треба адаптувати (Service)
class LegacyService is
    method processXml(xmlInput: String): String

// 3. Адаптер, який імплементує ClientTarget і використовує LegacyService
class LegacyToClientAdapter implements ClientTarget is
    private field service: LegacyService

    constructor LegacyToClientAdapter(service: LegacyService) is
        this.service = service

    method processData(request: RequestDto): ResponseDto is
        // Крок 1: Перетворити сучасний запит DTO у застарілий XML-формат
        xmlInput = convertToXml(request)
        
        // Крок 2: Викликати Service
        xmlResponse = service.processXml(xmlInput)
        
        // Крок 3: Перетворити відповідь XML назад у сучасний DTO-формат
        return convertFromXml(xmlResponse)

    // Приватні методи, які виконують перетворення даних
    method convertToXml(request: RequestDto): String is
        // ... Логіка перетворення DTO полів у XML-рядок
    
    method convertFromXml(xmlResponse: String): ResponseDto is
        // ... Логіка парсингу XML-рядка та створення ResponseDto
```

#### 3.3. Приклад Коду (Java Implementation)

Згідно з принципами **SRP** та **GRASP: Pure Fabrication**, ми відокремлюємо логіку перетворення формату, щоб не засмічувати бізнес-логіку клієнта інфраструктурними деталями.

```java
package com.architect.adapter.domain;

import java.math.BigDecimal;
import java.util.Objects;
import java.util.Optional;

// 1. Value Object / DTOs (Java 21 Records)
public record ModernRequest(String transactionId, BigDecimal amount) {}
public record ModernResponse(String transactionId, Optional<String> status) {}

// 2. Client Interface (Target) - Інтерфейс, який очікує Клієнт (DIP)
public interface ModernPaymentGateway {
    ModernResponse execute(ModernRequest request);
}

// 3. Legacy Service (Адаптований об'єкт)
// Уявімо, що це клас із закритої бібліотеки
class LegacyXmlService {
    // Еквівалент complexService.processXml(xmlInput: String): String
    public String sendRequest(String xmlPayload) {
        if (xmlPayload.contains("<amount>1000")) {
            return "<response><id>TXN-123</id><status>ACCEPTED</status></response>";
        } else {
            return "<response><id>TXN-400</id><status>FAILED</status></response>";
        }
    }
}
```

```java
package com.architect.adapter.integration;

import com.architect.adapter.domain.ModernPaymentGateway;
import com.architect.adapter.domain.ModernRequest;
import com.architect.adapter.domain.ModernResponse;
import com.architect.adapter.domain.LegacyXmlService;
import java.util.Optional;

// 4. Adapter (Адаптер) - реалізує ClientTarget та обгортає Service
// Відповідає за конвертацію, дотримуючись SRP
public class LegacyServiceAdapter implements ModernPaymentGateway {
    
    // Композиція: зберігаємо посилання на Legacy Service
    private final LegacyXmlService legacyService;

    // DIP: Використовуємо конструкторну ін'єкцію
    public LegacyServiceAdapter(LegacyXmlService legacyService) {
        this.legacyService = Objects.requireNonNull(legacyService, "Legacy service cannot be null.");
    }

    @Override
    public ModernResponse execute(ModernRequest request) {
        // Крок 1: Конвертація ModernRequest в XML (симуляція)
        var xmlPayload = convertToXml(request);
        
        // Крок 2: Делегування роботи несумісному сервісу
        var xmlResponse = legacyService.sendRequest(xmlPayload);
        
        // Крок 3: Конвертація відповіді XML у ModernResponse
        return convertFromXml(xmlResponse);
    }
    
    // --- Логіка перетворення даних (SRP) ---
    
    private String convertToXml(ModernRequest request) {
        // У реальному житті тут був би XML Marshalling (JAXB або інше)
        return String.format(
            "<request><id>%s</id><amount>%s</amount></request>",
            request.transactionId(), 
            request.amount()
        );
    }
    
    private ModernResponse convertFromXml(String xmlResponse) {
        // У реальному житті тут був би XML Parser (DOM/SAX або інше)
        
        // Дуже спрощений парсинг для демонстрації
        var id = xmlResponse.substring(xmlResponse.indexOf("<id>") + 4, xmlResponse.indexOf("</id>"));
        var status = xmlResponse.substring(xmlResponse.indexOf("<status>") + 8, xmlResponse.indexOf("</status>"));

        return new ModernResponse(id, Optional.of(status));
    }
}
```

#### 3.4. Покрокова Інструкція (How to Implement)

Послідовність впровадження патерну Адаптер (Object Adapter):

1.  **Ідентифікація Сумісних Компонентів:** Визначте два несумісні класи: корисний, але незмінний **Service** (який має несумісний інтерфейс) та один або кілька **Client** класів, які потребують його функціональності.
2.  **Декларування Клієнтського Інтерфейсу (Target):** Створіть інтерфейс (`ClientTarget`, або `ModernPaymentGateway`), який описує протокол, що його очікує ваш клієнтський код (ваш основний бізнес-логіка).
3.  **Створення Класу Адаптера:** Створіть клас `Adapter` (`LegacyServiceAdapter`), який імплементує цей **Client Target Interface**.
4.  **Композиція Service:** Додайте у клас `Adapter` поле для зберігання посилання на об'єкт **Service** (`LegacyXmlService`). Ініціалізуйте це поле через конструктор, дотримуючись Принципу Інверсії Залежностей (DIP).
5.  **Імплементація Методів:** Імплементуйте методи `ClientTarget` в Адаптері. Всередині цих методів Адаптер повинен:
    *   Перетворити вхідні дані Клієнта у формат, зрозумілий Service.
    *   Делегувати виклик Service.
    *   Перетворити відповідь Service назад у формат, зрозумілий Клієнту.
6.  **Використання Адаптера Клієнтом:** Налаштуйте Клієнтський код так, щоб він отримував екземпляр `Adapter` (через ін'єкцію або фабрику) і взаємодіяв з ним виключно через **Client Target Interface**.

### 4. Наслідки (Consequences)

#### Переваги (Pros)

1.  **Низька Зв'язаність (Low Coupling):** Клієнтський код не має прямої залежності від конкретної реалізації Service або його несумісного інтерфейсу. Залежність йде через Client Interface, що підвищує гнучкість.
2.  **Принцип Єдиної Відповідальності (SRP):** Адаптер ізолює логіку перетворення інтерфейсу та даних (DTO-XML-DTO) від основної бізнес-логіки Клієнта.
3.  **Принцип Відкритості/Закритості (OCP):** Ви можете додати нові типи адаптерів (наприклад, для іншого Legacy Service) без зміни існуючого клієнтського коду, оскільки він працює з абстракцією.
4.  **Повторне Використання:** Service можна повторно використовувати в різних частинах системи або проектах через різні адаптери, кожен з яких пропонує необхідний інтерфейс.

#### Недоліки/Обмеження (Cons/Trade-offs)

1.  **Збільшення Складності:** Введення додаткових класів та інтерфейсів (Adapter, Client Interface) збільшує загальну кодову базу та ускладнює початкове розуміння структури.
2.  **Потенційний Overkill:** Для дуже простих класів, які рідко змінюються, іноді простіше внести прямі зміни в Service, ніж створювати повноцінний Адаптер.
3.  **Додаткові Виклики:** Кожен виклик від Клієнта повинен пройти через Адаптер, який виконує перетворення даних. Це додає накладні витрати на виконання (хоча на сучасних JVM вони мінімальні).

---

## Документація Патерну Проектування: GoF Structural: Bridge | Handle/Body

### 1. Ім'я Патерну (Pattern Name)

**Bridge (Міст)**. Також відомий як **Handle/Body**.

Це структурний патерн проектування, метою якого є **розділення великого класу або набору тісно пов'язаних класів на дві окремі ієрархії: Абстракцію (Abstraction) та Імплементацію (Implementation)**. Це розділення дозволяє розвивати обидві ієрархії незалежно одна від одної.

Патерн Bridge є критично важливим терміном у професійному спілкуванні, оскільки він одразу сигналізує про стратегію переходу від успадкування до композиції для вирішення проблеми багатовимірного розширення функціональності (ортогональних змін).

### 2. Проблема (Problem)

Проблема, яку вирішує патерн Bridge, відома як **експоненційне зростання ієрархії класів** (class hierarchy explosion) через розширення в кількох **ортогональних (незалежних) вимірах**.

**Типова проблема:** Коли клас (наприклад, геометрична фігура `Shape`) має кілька варіантів функціональності, які можна розширювати незалежно (наприклад, форма та колір), використання простого успадкування призводить до геометричного зростання кількості класів-комбінацій.

Наприклад, якщо ви маєте дві форми (`Circle`, `Square`) і два кольори (`Red`, `Blue`), вам потрібно створити чотири конкретні класи: `RedCircle`, `BlueCircle`, `RedSquare`, `BlueSquare`. Додавання нової форми (`Triangle`) вимагатиме ще двох класів. Додавання нового кольору (`Green`) вимагатиме створення додаткових трьох класів (для кожної форми). Це швидко робить архітектуру монолітною, крихкою та складною для супроводу.

Критичність цієї проблеми полягає у порушенні принципів **SRP (Single Responsibility Principle)** та **OCP (Open/Closed Principle)**:
*   Кожен новий клас (наприклад, `RedCircle`) змушений брати на себе відповідальність за дві незалежні осі змін (форму *і* колір), порушуючи SRP.
*   Для додавання нового кольору необхідно змінювати всю існуючу ієрархію форм.

### 3. Рішення (Solution)

Ключова ідея патерну Bridge полягає у **переході від успадкування до об'єктної композиції (Composition)** для розділення ортогональних вимірів.

Патерн пропонує виділити один із вимірів (наприклад, колір або платформа) в окрему ієрархію класів, яка називається **Імплементація (Implementation)**. Оригінальний клас, який тепер є **Абстракцією (Abstraction)**, містить посилання на об'єкт Імплементації. Це посилання діє як **Міст (Bridge)** між двома ієрархіями.

**Механізм роботи:**
1.  **Абстракція** (`Shape`) є високорівневим шаром управління. Вона делегує виконання фактичної низькорівневої роботи (наприклад, візуалізацію кольору) об'єкту **Імплементації** (`Color`).
2.  Обидві ієрархії можуть розвиватися незалежно: додавання нової імплементації (наприклад, `YellowColor`) не вимагає зміни ієрархії Абстракції (`Shape`) і навпаки.
3.  Клієнтський код працює виключно з **Абстракцією** і не має прямої залежності від конкретних класів Імплементації, що забезпечує низьку зв'язаність (Low Coupling).

#### 3.1. UML Діаграма Класів (PlantUML)

Діаграма демонструє класичний приклад `Shape` (Абстракція) та `DrawingApi` (Імплементація). Зверніть увагу на агрегацію та інверсію залежностей (DIP) через інтерфейси.

```plantuml
@startuml Bridge_Pattern_Java_21
' Встановлення стилів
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

' Зв'язки
' Абстракція містить посилання на Імплементацію (Bridge)
Shape o-- DrawingApi : "1" impl

' Клієнт взаємодіє з Абстракцією
Client .> Shape
Client .> DrawingApi : creates / links

' Наслідування
Shape <|-- Circle : generalization
Shape <|-- Square : generalization

DrawingApi <|.. VectorApi : realization
DrawingApi <|.. RasterApi : realization

@enduml
```

#### 3.2. Псевдокод (Pseudocode)

Псевдокод для абстракції `Shape` та імплементації `DrawingApi`, що демонструє механізм делегування.

```pseudocode
interface DrawingApi is
    method drawShape(x, y, size) // Примітивна операція імплементації

interface Shape is
    protected field implementation: DrawingApi

    constructor Shape(implementation) is
        this.implementation = implementation

    method draw() is
        // Делегує виконання низькорівневої операції
        implementation.drawShape(this.x, this.y, this.size)

    method resize(factor) is
        this.size = this.size * factor // Логіка Абстракції

class Circle implements Shape is
    method draw() is
        // Використовує метод імплементації для малювання
        implementation.drawShape(this.x, this.y, this.radius)

class VectorApi implements DrawingApi is
    method drawShape(x, y, size) is
        // Логіка для векторного рендерингу (наприклад, SVG)
        print("Drawing circle using vector API at (" + x + ", " + y + ") with radius " + size)
```

#### 3.3. Приклад Коду (Java Implementation)

```java
// --- 1. Infrastructure Layer (Implementation Hierarchy) ---

package infrastructure.drawing;

/**
 * Implementation Interface (DrawingApi)
 * Визначає примітивний інтерфейс для платформи/технології.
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
        System.out.printf("Vector API: Drawing Circle at (%.1f, %.1f) R=%.1f%n", x, y, radius);
    }

    @Override
    public void drawSquare(double x, double y, double side) {
        System.out.printf("Vector API: Drawing Square at (%.1f, %.1f) S=%.1f%n", x, y, side);
    }
}

/**
 * Concrete Implementation 2: Raster API
 */
class RasterApi implements DrawingApi {
    @Override
    public void drawCircle(double x, double y, double radius) {
        System.out.printf("Raster API: Rendering Pixels for Circle at (%.1f, %.1f) R=%.1f%n", x, y, radius);
    }
    
    @Override
    public void drawSquare(double x, double y, double side) {
        System.out.printf("Raster API: Rendering Pixels for Square at (%.1f, %.1f) S=%.1f%n", x, y, side);
    }
}

// --- 2. Domain Layer (Abstraction Hierarchy) ---

package domain.shapes;

import infrastructure.drawing.DrawingApi;

/**
 * Abstraction (Shape)
 * Забезпечує високорівневу бізнес-логіку та містить міст (посилання на DrawingApi).
 */
public abstract class Shape {
    protected final DrawingApi drawingApi;
    protected double x;
    protected double y;

    // Конструкторна ін'єкція для встановлення мосту (DIP)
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
 * Розширює Абстракцію (Форма).
 */
class Circle extends Shape {
    private double radius;

    public Circle(double x, double y, double radius, DrawingApi drawingApi) {
        super(drawingApi, x, y);
        this.radius = radius;
    }

    @Override
    public void draw() {
        // Делегування до імплементації
        drawingApi.drawCircle(x, y, radius);
    }

    @Override
    public void resize(double factor) {
        this.radius *= factor; // Логіка Абстракції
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
        // Делегування до імплементації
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
        // 1. Створення конкретних імплементацій (платформ)
        var vectorApi = new VectorApi(); // Vector Implementation
        var rasterApi = new RasterApi(); // Raster Implementation

        // 2. Створення Абстракцій та встановлення Мосту
        // Circle з VectorApi
        Shape vectorCircle = new Circle(10.0, 20.0, 5.0, vectorApi);
        
        // Square з RasterApi
        Shape rasterSquare = new Square(30.0, 40.0, 8.0, rasterApi);

        System.out.println("--- Vector Rendering ---");
        vectorCircle.draw();
        vectorCircle.resize(1.5);
        vectorCircle.draw();

        System.out.println("\n--- Raster Rendering ---");
        rasterSquare.draw();
        rasterSquare.resize(0.5);
        rasterSquare.draw();

        // 3. Зміна Імплементації під час виконання (Runtime switching, опціонально)
        // В об'єктах Bridge, Abstraction може мати сеттер,
        // але для незмінних об'єктів ми створюємо новий:
        System.out.println("\n--- Switching Implementation ---");
        Shape rasterCircle = new Circle(50.0, 60.0, 10.0, rasterApi);
        rasterCircle.draw();
        
        // Якби Circle мав сеттер public void setDrawingApi(DrawingApi api),
        // ми б динамічно змінили імплементацію без створення нового Circle.
    }
}

```

#### 3.4. Покрокова Інструкція (How to Implement)

Імплементація патерну Bridge вимагає виконання наступних архітектурних кроків:

1.  **Ідентифікація Ортогональних Вимірів:** Визначте незалежні осі змін у вашій системі (наприклад, **Абстракція** / **Імплементація**, або **Доменна логіка** / **Платформа**). У прикладі це були Форма (`Shape`) та Механізм Малювання (`DrawingApi`).
2.  **Створення Інтерфейсу Імплементації (Implementation Interface):** Оголосіть інтерфейс, який містить лише **примітивні операції**, спільні для всіх платформ. Це забезпечує стабільний контракт для низькорівневого функціоналу (наприклад, `DrawingApi`).
3.  **Реалізація Конкретних Імплементацій (Concrete Implementations):** Створіть класи, які реалізують інтерфейс Імплементації. Ці класи містять платформно-специфічний або низькорівневий код (наприклад, `VectorApi`, `RasterApi`).
4.  **Створення Класу Абстракції (Abstraction):** Оголосіть високолевельний клас (часто абстрактний, наприклад, `Shape`), який визначає операції, цікаві клієнту. В цьому класі додайте приватне/захищене поле для зберігання посилання на об'єкт Імплементації (`DrawingApi`).
5.  **Встановлення Мосту та Делегування:** Використовуйте **Конструкторну Ін'єкцію (DIP)** для передачі об'єкта Імплементації в Абстракцію. У методах Абстракції (наприклад, `draw()`) делегуйте виклик відповідним примітивним методам об'єкта Імплементації.
6.  **Створення Уточнених Абстракцій (Refined Abstractions):** Створіть класи, що успадковують Абстракцію (наприклад, `Circle`, `Square`), додаючи необхідні деталі та реалізуючи логіку вищого рівня. Ці класи також використовують Мост для доступу до Імплементації.
7.  **Зв'язування Клієнтом (Client Linking):** На рівні ініціалізації (Client Code) клієнт повинен створити конкретний об'єкт Імплементації та передати його до Абстракції, яку він хоче використовувати. Згодом клієнт працює лише з Абстракцією.

### 4. Наслідки (Consequences)

#### Переваги (Pros)

1.  **Принцип Відкритості/Закритості (OCP):** Патерн дозволяє розширювати функціонал, додаючи нові Абстракції або нові Імплементації **незалежно**, не модифікуючи існуючий код у іншій ієрархії. Це усуває проблему "експоненційного зростання класів".
2.  **Низька Зв'язаність (Low Coupling):** Абстракція (високорівневий модуль) залежить тільки від інтерфейсу Імплементації, а не від конкретних класів платформи. Це сприяє дотриманню **Принципу Інверсії Залежностей (DIP)**.
3.  **Розділення Відповідальності (SRP):** Логіка високого рівня (ЩО робити, Abstraction) відокремлюється від деталей платформи (ЯК це робити, Implementation). Це робить класи більш сфокусованими та підвищує **Високу Згуртованість (High Cohesion)**.
4.  **Захист від Варіацій (Protected Variations, GRASP):** Створюється стабільний інтерфейс навколо передбачуваної точки нестабільності (платформа, API, технологія), захищаючи основну бізнес-логіку.
5.  **Гнучкість під час виконання (Runtime Flexibility):** Реалізацію можна замінити під час виконання, просто змінивши посилання на об'єкт Імплементації всередині Абстракції.

#### Недоліки/Обмеження (Cons/Trade-offs)

1.  **Збільшення Складності Коду (Complexity):** Введення додаткових інтерфейсів та класів (Абстракції, Імплементації, Конкретні класи) збільшує загальну кількість артефактів. Це може бути надлишковим (over-engineering) для дуже простих, високо згуртованих класів.
2.  **Початкова Жорсткість Інтерфейсу Імплементації:** Якщо інтерфейс Імплементації (`DrawingApi`) визначено неправильно і потребує змін, це спричинить необхідність модифікації всіх Конкретних Імплементацій.
3.  **Потреба у Спільній Абстракції:** Патерн ефективний лише тоді, коли для всіх варіацій Імплементації можна визначити спільний, хоча б примітивний, інтерфейс.

---

## Документація Патерну Проектування: GoF Structural: Composite | Object Tree

### 1. Ім'я Патерну (Pattern Name)

**Composite (Компонувальник)**. Також відомий як **Object Tree (Дерево Об'єктів)**.

Патерн Компонувальник є структурним патерном проектування, що дозволяє компонувати об'єкти у деревоподібні структури (об'єкти-контейнери, що містять інші об'єкти та/або інші контейнери), а потім працювати з цими структурами так, ніби вони є індивідуальними об'єктами. Використання назви "Composite" у професійному спілкуванні миттєво ідентифікує архітектурний намір — здатність системи рекурсивно обробляти складні та прості елементи однаково, забезпечуючи OCP.

### 2. Проблема (Problem)

Типова проблема виникає, коли основна модель застосунку може бути представлена у вигляді дерева (наприклад, замовлення, що складається з продуктів та коробок, які, у свою чергу, можуть містити інші продукти або менші коробки).

**Проблема:** Як визначити загальну вартість або виконати операцію над такою структурою, якщо клієнтський код не повинен залежати від конкретних класів компонентів, рівнів вкладеності чи їхніх типів (Лист чи Контейнер)?.

Спроба прямого підходу (розгортання всіх коробок, перебір усіх продуктів і ручний розрахунок) вимагає від клієнта знання усіх класів і деталей структури, що робить код громіздким, важким для підтримки та неможливим для розширення (порушення OCP).

### 3. Рішення (Solution)

Ключова ідея патерну Компонувальник полягає у визначенні **спільного інтерфейсу (Component)**, який повинен бути реалізований як простими об'єктами (**Leaf**, Лист), так і складними об'єктами (**Composite/Container**, Контейнер).

Таким чином, клієнтський код працює лише з інтерфейсом Component, не знаючи, чи обробляє він простий елемент, чи складний контейнер. Коли викликається операція на Контейнері, він рекурсивно делегує цю операцію своїм дочірнім елементам і підсумовує результати. Це дозволяє виконувати поведінку рекурсивно по всій структурі об'єктів.

#### 3.1. UML Діаграма Класів (PlantUML)

Діаграма відображає основні ролі:
*   `Component`: Спільний інтерфейс для всіх елементів.
*   `Leaf`: Простий елемент (наприклад, `Product`).
*   `Composite`: Складний елемент, що містить колекцію `Component`.

```plantuml
@startuml
skinparam ClassAttributeIconSize 0

interface PackageComponent <<Component>> {
    + calculateTotalCost(): BigDecimal
}

class Product <<Leaf>> {
    - name: String
    - unitPrice: BigDecimal
    - quantity: int
    + calculateTotalCost(): BigDecimal
}

class PackageComposite <<Composite>> {
    - children: List<PackageComponent>
    - packingFee: BigDecimal
    + addComponent(component: PackageComponent)
    + calculateTotalCost(): BigDecimal
}

PackageComponent <|.. Product
PackageComponent <|.. PackageComposite
PackageComposite "1" *-- "0..*" PackageComponent : contains
(Client) ..> PackageComponent
@enduml
```

#### 3.2. Псевдокод (Pseudocode)

Псевдокод ілюструє, як Контейнер (Box) делегує обчислення вартості своїм дочірнім елементам, демонструючи принцип поліморфізму:

```pseudocode
// 1. Component Interface
interface Component is
    method getPrice(): Decimal // Поліморфна операція
    
// 2. Leaf (Продукт)
class Product implements Component is
    field price: Decimal
    
    method getPrice() is
        return this.price // Повертає власну вартість

// 3. Container (Коробка)
class Box implements Component is
    field children: array of Component 
    field packagingCost: Decimal // Власна вартість контейнера

    method getPrice() is
        total = 0
        // Рекурсивне делегування: обхід всіх дітей
        foreach (child in children) do
            total += child.getPrice() 
        
        total += this.packagingCost // Додаємо вартість самої упаковки
        return total

// 4. Client
class OrderProcessor is
    method process(rootComponent: Component) is
        return rootComponent.getPrice() // Клієнт працює лише з Component
```

#### 3.3. Приклад Коду (Java Implementation)

Ми реалізуємо `Rich Domain Model`, де логіка розрахунку інкапсульована в об'єктах (`Information Expert`), використовуючи `records` для незмінних Value Objects та `BigDecimal` для фінансової точності.

```java
package com.architect.composite.domain.model;

import java.math.BigDecimal;
import java.util.ArrayList;
import java.util.List;
import java.util.Objects;

// =========================================================================
// DOMAIN LAYER
// =========================================================================

// 1. Component Interface (Common abstraction)
// Uses sealed interface to limit concrete implementations, enhancing safety (Java 21)
public sealed interface PackageComponent permits Product, PackageComposite {
    // Polymorphic operation
    BigDecimal calculateTotalCost();
}

// 2. Leaf (Simple Component - Product)
public record Product(
    String name,
    BigDecimal unitPrice,
    int quantity
) implements PackageComponent {
    
    public Product {
        // Enforcing invariants on creation
        Objects.requireNonNull(name, "Product name must not be null");
        if (quantity <= 0 || unitPrice.compareTo(BigDecimal.ZERO) < 0) {
             throw new IllegalArgumentException("Invalid price or quantity for " + name);
        }
    }
    
    // GRASP: Information Expert - Product knows its own cost calculation
    @Override
    public BigDecimal calculateTotalCost() {
        return unitPrice.multiply(BigDecimal.valueOf(quantity));
    }
}

// 3. Composite (Container - Package)
public final class PackageComposite implements PackageComponent {
    private final String name;
    private final List<PackageComponent> children;
    private final BigDecimal packingFee; 

    // DIP: Constructor Injection of immutable parts/data
    public PackageComposite(String name, BigDecimal packingFee) {
        this.name = Objects.requireNonNull(name, "Package name must not be null");
        this.packingFee = Objects.requireNonNull(packingFee, "Packing fee must not be null");
        this.children = new ArrayList<>();
    }

    // Management of children (Composition)
    // Note: Mutability is encapsulated here, the internal list is private.
    public void addComponent(PackageComponent component) {
        this.children.add(Objects.requireNonNull(component, "Component cannot be null"));
    }

    public List<PackageComponent> getChildren() {
        return List.copyOf(children); // Ensure external consumers cannot mutate the internal state
    }
    
    // Polymorphic operation: Aggregates children results + own cost
    @Override
    public BigDecimal calculateTotalCost() {
        // Start with own packing fee
        var totalCost = packingFee;
        
        // Recursively delegate and accumulate
        for (var component : children) {
            totalCost = totalCost.add(component.calculateTotalCost());
        }
        return totalCost;
    }
}

// =========================================================================
// APPLICATION LAYER (Client)
// =========================================================================

public class OrderProcessor {

    // The client works only with the abstraction, unaware of the concrete type (Leaf or Composite)
    // Satisfies OCP and Low Coupling
    public BigDecimal calculateOrderPrice(PackageComponent rootComponent) {
        // The implementation delegates the logic back to the expert component (Tell, Don't Ask)
        return rootComponent.calculateTotalCost();
    }
}
```

#### 3.4. Покрокова Інструкція (How to Implement)

1.  **Аналіз структури:** Ідентифікувати деревоподібну структуру в предметній області та розділити її на прості елементи (`Leaf`) і контейнери (`Composite`).
2.  **Створення Component:** Визначити спільний інтерфейс (`PackageComponent`), який оголошує всі операції, що повинні бути підтримані як Листами, так і Контейнерами (наприклад, `calculateTotalCost()`).
3.  **Імплементація Leaf:** Створити класи для простих елементів (`Product`), які реалізують інтерфейс Component і містять лише власну логіку (відповідно до **Information Expert**).
4.  **Створення Composite:** Створити клас Контейнера (`PackageComposite`), який також реалізує інтерфейс Component і містить внутрішню колекцію (`List<PackageComponent>`) для зберігання дочірніх елементів.
5.  **Додавання управління дітьми:** У класі Composite реалізувати методи для додавання/видалення дочірніх елементів (наприклад, `addComponent()`).
6.  **Реалізація рекурсії:** У методі Component класу Composite (наприклад, `calculateTotalCost()`) додати логіку, яка ітерує по внутрішній колекції, викликає той самий поліморфний метод на кожному дочірньому елементі та агрегує результат.
7.  **Клієнтська залежність:** Забезпечити, що клієнтський код (`OrderProcessor`) залежить виключно від інтерфейсу `PackageComponent`, що дозволяє йому обробляти будь-яку структуру без модифікації (Low Coupling, OCP).

### 4. Наслідки (Consequences)

#### Переваги (Pros)

1. **Уніфікована робота:** Дозволяє працювати як з окремими об'єктами, так і з групами об'єктів (структурами), використовуючи спільний інтерфейс.
2. **OCP (Open/Closed Principle):** Можливість додавати нові типи Листів або Контейнерів, не змінюючи клієнтський код, який обробляє структуру.
3. **Гнучкість та поліморфізм:** Спрощує роботу зі складними деревами, використовуючи переваги рекурсії та поліморфізму.

#### Недоліки/Обмеження (Cons/Trade-offs)

1. **Ускладнення структури:** Введення додаткового інтерфейсу та класів може бути надмірним для дуже простих, неієрархічних структур.
2. **Порушення ISP (Interface Segregation Principle):** Якщо методи управління дітьми (`add`, `remove`) розмістити у кореневому інтерфейсі `Component`, Листи (`Leaf`) отримають непотрібні для них методи, що є компромісом для уніфікації.
3. **Складність ініціалізації:** Побудова складних Composite-дерев може бути заплутаною, тому часто рекомендується використовувати патерн **Builder** для управління цим процесом.

---

## Документація Патерну Проектування: GoF Structural: Decorator | Wrapper

### 1. Ім'я Патерну (Pattern Name)

**Decorator (Декоратор)**. Також відомий як **Wrapper (Обгортка)**.

Декоратор — це структурний патерн проектування, який дозволяє динамічно додавати нову поведінку до об'єктів шляхом розміщення їх у спеціальних об'єктах-обгортках, що містять цю поведінку. Використання терміна "Декоратор" або "Wrapper" в комунікації розробників миттєво вказує на механізм розширення функціональності через **композицію** (Composition), а не статичне успадкування, що є критичним для створення гнучкої архітектури.

### 2. Проблема (Problem)

Типова проблема, яку вирішує Декоратор, полягає в необхідності **динамічного розширення функціоналу об'єкта під час виконання** та **комбінування декількох варіантів поведінки**.

Якщо для додавання нових функцій (наприклад, логування, кешування, шифрування) ми використовуємо традиційне **успадкування** (Inheritance), виникають дві критичні проблеми:

1. **Статичність успадкування:** Поведінка об'єкта фіксується під час компіляції. Ми не можемо змінити її під час виконання (Runtime).
2. **Комбінаторний вибух підкласів (Subclass Explosion):** Якщо потрібно підтримувати всі можливі комбінації функцій (наприклад, "Логування + Шифрування", "Шифрування + Стиснення", "Стиснення + Логування"), доводиться створювати величезну кількість підкласів, кожен з яких реалізує унікальну комбінацію. Це призводить до роздування коду (Code Bloat) і робить систему надзвичайно складною для підтримки.

Патерн вирішує, як прикріпити додаткові обов'язки до об'єктів, уникаючи крихкості та неефективності, спричинених жорстким успадкуванням.

### 3. Рішення (Solution)

Ключова ідея патерну Декоратор полягає в тому, щоб обгорнути об'єкт (який називається **Component**) в один або кілька об'єктів-обгорток (Декораторів), які імплементують той самий інтерфейс, що й оригінальний об'єкт.

Це досягається шляхом використання **Композиції/Агрегації** (Delegation/Composition) замість успадкування. Кожен Декоратор містить посилання на обгорнутий об'єкт (яке також має тип спільного інтерфейсу), що дозволяє створювати **рекурсивну композицію** або "стек обгорток".

Обгортка перехоплює виклик, виконує свою додаткову поведінку (наприклад, логування), а потім **делегує** виклик обгорнутому об'єкту. Завдяки спільному інтерфейсу клієнтський код може працювати як з "чистим" компонентом, так і з обгорнутим, не знаючи про те, скільки декораторів застосовано, що забезпечує **OCP**.

#### 3.1. UML Діаграма Класів (PlantUML)

Діаграма відображає основні ролі патерну: `Component` (інтерфейс), `ConcreteComponent` (базова реалізація), `BaseDecorator` (абстрактний клас-посередник) та `ConcreteDecorators` (конкретні обгортки).

```plantuml
@startuml
skinparam handwritten false
skinparam ClassAttributeIconSize 0

interface Component << (I,#ADD1B2) >> {
  + request(data: String): String
}

class ConcreteComponent << (C, YellowGreen) >> implements Component {
  + request(data: String): String
}

abstract class BaseDecorator << (A, RoyalBlue) >> implements Component {
  # wrappee: Component
  + BaseDecorator(wrappee: Component)
  + request(data: String): String
}

class EncryptionDecorator extends BaseDecorator {
  + request(data: String): String
}

class LoggingDecorator extends BaseDecorator {
  + request(data: String): String
}

' Зв'язок: BaseDecorator агрегує Component (делегація)
BaseDecorator "1" o--> "1" Component : wrappee

' Клієнт взаємодіє з абстракцією
Client ..> Component : uses

note left of EncryptionDecorator : Додає поведінку ПЕРЕД / ПІСЛЯ делегування
@enduml
```

#### 3.2. Псевдокод (Pseudocode)

На прикладі додавання функціоналу Шифрування та Логування до базового компонента Обробки Даних.

```pseudocode
// Компонентний інтерфейс, що представляє загальну функціональність
interface DataProcessor is
    method process(data: String): String

// Конкретний компонент (Базова функція)
class BasicProcessor implements DataProcessor is
    method process(data: String): String is
        // Виконує основну роботу (наприклад, стиснення)
        return "Processed(" + data + ")"

// Базовий Декоратор (Абстрактна обгортка для делегування)
abstract class ProcessorDecorator implements DataProcessor is
    protected field wrappee: DataProcessor

    constructor ProcessorDecorator(source: DataProcessor) is
        this.wrappee = source

    method process(data: String): String is
        // Делегування: викликає метод обгорнутого об'єкта
        return wrappee.process(data)

// Конкретний Декоратор: Логування
class LoggingDecorator extends ProcessorDecorator is
    method process(data: String): String is
        // Логіка ПЕРЕД
        log.info("Starting processing...")
        
        // Делегування
        result = super.process(data)
        
        // Логіка ПІСЛЯ
        log.info("Processing finished.")
        return result

// Конкретний Декоратор: Шифрування
class EncryptionDecorator extends ProcessorDecorator is
    method process(data: String): String is
        // Логіка ПЕРЕД: Шифрування
        encryptedData = encrypt(data)
        
        // Делегування
        result = super.process(encryptedData)
        
        // Логіка ПІСЛЯ
        return result // Можливо, тут потрібно дешифрування, залежно від вимог

// Клієнтський код: Динамічна композиція
class ClientApplication is
    method configureAndRun() is
        // 1. Базовий компонент
        var processor = new BasicProcessor()
        
        // 2. Створення стеку: Обгортаємо BasicProcessor в Logging, а потім в Encryption
        // (Стек: Encryption -> Logging -> BasicProcessor)
        var secureProcessor = new EncryptionDecorator(
                                new LoggingDecorator(
                                    processor
                                )
                              )
        
        secureProcessor.process("Secret message") 
        // Encryption викликає Logging, який викликає BasicProcessor
```

#### 3.3. Приклад Коду (Java Implementation)

```java
import java.util.Base64;

// Domain/Abstraction Layer
// 1. Component Interface
public interface DataProcessor {
    String process(String data);
}

// Concrete Component
public class BasicDataProcessor implements DataProcessor {
    @Override
    public String process(String data) {
        System.out.println("[CORE] Processing data: " + data.substring(0, Math.min(20, data.length())) + "...");
        // Імітація базової обробки
        return "PROCESSED(" + data.length() + ")";
    }
}

// Base Decorator
public abstract class ProcessorDecorator implements DataProcessor {
    // Агрегація: посилання на обгорнутий об'єкт
    private final DataProcessor wrappee; 

    // DIP: Конструкторна ін'єкція обов'язкова!
    protected ProcessorDecorator(DataProcessor wrappee) {
        this.wrappee = wrappee;
    }

    @Override
    public String process(String data) {
        // Делегування виконання
        return wrappee.process(data);
    }
}

// Concrete Decorator A: Додавання функціоналу Логування
public class LoggingDecorator extends ProcessorDecorator {
    public LoggingDecorator(DataProcessor wrappee) {
        super(wrappee);
    }

    @Override
    public String process(String data) {
        System.out.println("[LOG] Request received. Data size: " + data.length());
        
        // Делегування до наступного компонента в стеку
        var result = super.process(data);
        
        System.out.println("[LOG] Request completed. Result: " + result);
        return result;
    }
}

// Concrete Decorator B: Додавання функціоналу Шифрування
public class EncryptionDecorator extends ProcessorDecorator {
    public EncryptionDecorator(DataProcessor wrappee) {
        super(wrappee);
    }

    @Override
    public String process(String data) {
        // Додаткова логіка: Шифрування ПЕРЕД передачею
        System.out.println("[SECURITY] Encrypting payload...");
        var encryptedData = Base64.getEncoder().encodeToString(data.getBytes());
        
        // Делегування зашифрованого навантаження
        var result = super.process(encryptedData);
        
        System.out.println("[SECURITY] Encryption layer finished.");
        return result;
    }
}

// Client Code (Конфігурація)
public class DecoratorClient {
    public static void main(String[] args) {
        // 1. Базовий компонент
        DataProcessor baseProcessor = new BasicDataProcessor();
        
        // 2. Компонування стеку (Encryption -> Logging -> BasicDataProcessor)
        // Об'єкт secureProcessor імплементує DataProcessor, що задовольняє LSP/DIP.
        DataProcessor secureProcessor = new EncryptionDecorator(
                                        new LoggingDecorator(
                                            baseProcessor
                                        ));
        
        String sensitivePayload = "Account: 12345; Value: 999.99";
        
        System.out.println("--- Starting Secure Processing Stack ---");
        secureProcessor.process(sensitivePayload);
    }
}
```

#### 3.4. Покрокова Інструкція (How to Implement)

Патерн Декоратор реалізується через Композицію, що дозволяє досягти **Принципу Відкритості/Закритості (OCP)**.

1. **Визначте інтерфейс Компонента (`Component`)**: Створіть спільний інтерфейс або абстрактний клас, який оголошує операції, що мають виконуватися як базовим об'єктом, так і всіма декораторами. Це стабільний контракт, який не повинен змінюватись.
2. **Створіть Конкретний Компонент (`Concrete Component`)**: Реалізуйте клас, що містить основну, базову поведінку (наприклад, `BasicDataProcessor`).
3. **Створіть Базовий Декоратор (`Base Decorator`)**: Створіть абстрактний клас, який:
    *   Імплементує інтерфейс `Component`.
    *   Містить захищене поле-посилання на обгорнутий об'єкт (також типу `Component`).
    *   Впровадьте **Конструкторну Ін'єкцію** для ініціалізації цього посилання (`DIP` - Dependency Inversion Principle).
    *   Реалізуйте базові методи шляхом **делегування** викликів до обгорнутого об'єкта (`wrappee.process()`).
4. **Створіть Конкретні Декоратори (`Concrete Decorators`)**: Успадкуйте їх від `Base Decorator`. Кожен конкретний декоратор повинен перевизначати методи, додаючи свою унікальну логіку (наприклад, логування, перевірку прав, кешування) *до* або *після* виклику методу базового класу (делегування).
5. **Компонування Об'єктів**: Клієнтський код створює базовий об'єкт і обгортає його в необхідний стек декораторів, передаючи попередній декоратор у конструктор наступного, працюючи виключно через інтерфейс `Component`.

### 4. Наслідки (Consequences)

#### Переваги (Pros)

1. **Принцип Відкритості/Закритості (OCP):** Можна додавати нові обов'язки (декоратори) без модифікації існуючих класів (компонентів або інших декораторів).
2. **Динамічне розширення:** Поведінку об'єкта можна змінювати або комбінувати під час виконання (Runtime), чого неможливо досягти за допомогою успадкування.
3. **Висока Згуртованість (High Cohesion) та SRP:** Декоратор дозволяє винести допоміжну логіку (наприклад, логування або шифрування) з основного класу, залишаючи його сфокусованим на своїй ключовій бізнес-відповідальності (SRP).
4. **Гнучке комбінування:** Можливість поєднувати декілька функціональностей, створюючи "стек" обгорток (наприклад, `CompressionDecorator` над `EncryptionDecorator`), уникаючи комбінаторного вибуху підкласів.

#### Недоліки/Обмеження (Cons/Trade-offs)

1.  **Збільшення складності структури:** Введення багатьох нових класів (інтерфейс, базовий декоратор, конкретні декоратори) збільшує загальний обсяг коду (Codebase) та ускладнює початкове розуміння структури.
1.  **Складність конфігурації:** Код, відповідальний за ініціалізацію та компонування стека декораторів, може виглядати громіздким та незграбним.
1.  **Залежність від порядку:** Поведінка може залежати від порядку, в якому декоратори розміщені у стеку (наприклад, логування повинно бути зовнішнім по відношенню до шифрування), що ускладнює підтримку.
1.  **Складність видалення:** Видалення конкретної обгортки з уже скомпільованого стека може бути складним завданням.

---

## Документація Патерну Проектування: GoF Structural: Facade

### 1. Ім'я Патерну (Pattern Name)

**Facade (Фасад)**. Також відомий як **Wrapper**, хоча він працює з цілою підсистемою.

Фасад — це структурний патерн проектування, метою якого є надання **спрощеного інтерфейсу** до складної бібліотеки, фреймворку або будь-якого іншого складного набору класів.

Використання терміна "Фасад" у професійному спілкуванні миттєво сигналізує про те, що клас, який ним названий, є точкою доступу, створеною для зменшення складності, а не об'єктом, що містить основну бізнес-логіку. Він виступає як засіб **Непрямого Спрямування (Indirection)**, що є тактичним проявом Принципу Інверсії Залежностей (DIP) та Low Coupling.

### 2. Проблема (Problem)

Проблема, яку вирішує Фасад, виникає, коли клієнтський код (наприклад, Application/Service Layer) змушений працювати безпосередньо з великою кількістю об'єктів, що належать до складної підсистеми (наприклад, 3rd-party бібліотеки або Legacy-коду).

Типові наслідки цієї проблеми:

1.  **Висока Зв'язність (High Coupling):** Бізнес-логіка клієнтських класів стає тісно пов'язаною з **деталями реалізації** підсистеми. Це вимагає від клієнта знати, як ініціалізувати десятки об'єктів, підтримувати залежності та викликати методи у правильній послідовності.
2.  **Крихкість та Складність Супроводу:** Будь-яке оновлення або зміна у внутрішній структурі підсистеми (наприклад, зміна сигнатур методів або заміна фреймворку) спричиняє каскад змін у клієнтському коді.
3.  **Порушення SRP:** Класи бізнес-логіки перевантажуються обов'язками ініціалізації та управління інфраструктурними компонентами, що не мають відношення до їхньої основної відповідальності.

Фасад вирішує, як надати **обмежений, але прямолінійний** інтерфейс до підсистеми, яка має надмірну кількість функцій, але клієнту потрібна лише мала частина її можливостей.

### 3. Рішення (Solution)

Ключова ідея полягає у створенні класу **Фасаду**, який виступає єдиним, уніфікованим інтерфейсом, що приховує внутрішню складність підсистеми.

Фасад бере на себе відповідальність за:
*   **Ініціалізацію** всіх необхідних об'єктів підсистеми.
*   **Координацію** викликів методів у правильній послідовності.
*   **Перетворення** складного набору функцій на простий набір, який потрібен клієнту (наприклад, одна функція `encode(file)` замість десятка викликів `BitrateReader`, `CodecFactory`, `AudioMixer` тощо).

Фасад є прикладом **Чистої Вигадки (Pure Fabrication)**, оскільки він не є об'єктом предметної області, а створений виключно для досягнення архітектурних переваг (Low Coupling та High Cohesion). Клієнтський код взаємодіє з підсистемою тільки через цей спрощений інтерфейс, не знаючи про внутрішні "рухомі частини".

#### 3.1. UML Діаграма Класів (PlantUML)

Діаграма демонструє, як Фасад (Facade) ізолює Клієнта (Client) від складної Підсистеми (Complex Subsystem), інкапсулюючи всі прямі залежності.

```plantuml
@startuml
skinparam defaultfontname Arial
skinparam defaultfontsize 14

title GoF: Facade (Фасад)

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
  Реалізує складну логіку координації.
  (Pure Fabrication, Low Coupling)
end note

note right of SubsystemFacade
  Стабільний інтерфейс для клієнта.
  (Protected Variations, DIP)
end note

@enduml
```

#### 3.2. Псевдокод (Pseudocode)

На прикладі конвертації відео. Фасад приховує складний багатоетапний процес від клієнта.

```pseudocode
class ConversionResult record
class OggCompressionCodec
class MPEG4CompressionCodec

class VideoConverterFacade implements SubsystemFacade is
    // Залежності підсистеми, впроваджені через конструктор (DIP)
    private fileParser: VideoFileParser
    private codecFactory: CodecFactory
    private audioUnit: AudioProcessingUnit

    method convertVideo(filename, format): ConversionResult is
        // 1. Ініціалізація та розбір вхідного файлу
        file = fileParser.read(filename)
        sourceCodec = codecFactory.extractCodec(file)

        // 2. Складна логіка вибору кодека (Прихована від клієнта)
        if (format == "mp4") then
            destinationCodec = new MPEG4CompressionCodec()
        else
            destinationCodec = new OggCompressionCodec()
        endif

        // 3. Координація роботи підсистеми
        buffer = file.readBitrate(sourceCodec)
        result = buffer.convertTo(destinationCodec)
        result = audioUnit.fixAudio(result)

        // 4. Повернення спрощеного результату
        return new ConversionResult(result)

```

#### 3.3. Приклад Коду (Java Implementation)

```java
import java.util.Objects;
import java.util.UUID;

// --- 1. Subsystem Layer (Складна підсистема) ---

record RawData(UUID id, String content) {}
record EncodedData(UUID id, String encodingType, String compressedPayload) {}
record ConversionResult(UUID id, String finalData) {}

/**
 * Клас, що імітує складний об'єкт 3rd-party бібліотеки.
 */
class DataEncoder {
    public EncodedData encode(RawData data, String method) {
        // Симуляція складної логіки кодування
        if (data.content().length() > 1000) {
            return new EncodedData(data.id(), method, "COMPRESSED:" + data.content().substring(0, 10) + "...");
        }
        return new EncodedData(data.id(), method, "RAW:" + data.content());
    }
}

/**
 * Клас, що імітує складну обробку результатів.
 */
class ResultProcessor {
    public ConversionResult process(EncodedData data) {
        // Симуляція фінальної обробки
        if (Objects.equals(data.encodingType(), "LZMA")) {
            return new ConversionResult(data.id(), "FINAL_LZMA_OUTPUT");
        }
        return new ConversionResult(data.id(), "FINAL_DEFAULT_OUTPUT");
    }
}

// --- 2. Application Layer (Фасад та Абстракція) ---

/**
 * Інтерфейс Фасаду. Клієнт залежить тільки від цієї абстракції (DIP/OCP).
 */
interface DataConversionFacade {
    ConversionResult convert(RawData data, String compressionPreference);
}

/**
 * Конкретна реалізація Фасаду, яка інкапсулює складність підсистеми.
 * (Pure Fabrication, High Cohesion).
 */
class CompressionFacade implements DataConversionFacade {
    
    private final DataEncoder encoder;
    private final ResultProcessor processor;
    
    // DIP: Виключно конструкторна ін'єкція
    public CompressionFacade(DataEncoder encoder, ResultProcessor processor) {
        this.encoder = Objects.requireNonNull(encoder);
        this.processor = Objects.requireNonNull(processor);
    }

    @Override
    public ConversionResult convert(RawData data, String compressionPreference) {
        // Логіка координації, прихована від клієнта:
        // 1. Визначення методу кодування
        var encodingMethod = switch (compressionPreference.toLowerCase()) {
            case "high" -> "LZMA";
            case "low" -> "GZIP";
            default -> "NONE";
        };
        
        // 2. Виклик першого компонента підсистеми
        var encoded = encoder.encode(data, encodingMethod);
        
        // 3. Виклик другого компонента підсистеми
        return processor.process(encoded);
    }
}

// --- 3. Client (Клієнт) ---

class ClientApplication {
    private final DataConversionFacade facade;

    // DIP: Клієнт отримує Фасад через інтерфейс
    public ClientApplication(DataConversionFacade facade) {
        this.facade = facade;
    }

    public void runConversion(String content) {
        var rawData = new RawData(UUID.randomUUID(), content);
        
        // Клієнту не потрібно знати про DataEncoder чи ResultProcessor.
        // Він викликає простий метод Фасаду.
        var result = facade.convert(rawData, "high"); 
        
        System.out.println("Конверсія успішна. ID: " + result.id() + ", Результат: " + result.finalData());
    }
}
```

#### 3.4. Покрокова Інструкція (How to Implement)

Слідуйте цим крокам для впровадження Фасаду:

1.  **Ідентифікація Складності:** Визначте, які класи та залежності підсистеми створюють надмірну складність для клієнтського коду (часто це 3rd-party бібліотеки або Legacy-код, який не можна змінити).
2.  **Декларація Абстракції Фасаду:** Створіть інтерфейс (наприклад, `DataConversionFacade`), який надає обмежений та зрозумілий набір методів, необхідних клієнту. Це забезпечує DIP, дозволяючи клієнту працювати з абстракцією.
3.  **Створення Класу Фасаду:** Реалізуйте конкретний клас Фасаду (наприклад, `CompressionFacade`). Цей клас є **Чистою Вигадкою** (Pure Fabrication), створеною для управління координацією.
4.  **Впровадження Залежностей Підсистеми:** У Фасад додайте посилання на класи підсистеми (наприклад, `DataEncoder`, `ResultProcessor`). Впроваджуйте ці залежності через конструктор (Constructor Injection) для дотримання DIP.
5.  **Імплементація Логіки Координації:** У методах Фасаду реалізуйте послідовність викликів до об'єктів підсистеми, перехоплюючи та перетворюючи дані за потреби. Фасад відповідає за ініціалізацію та управління життєвим циклом об'єктів підсистеми.
6.  **Зміна Клієнтського Коду:** Замініть усі прямі виклики до конструкторів або методів підсистеми на виклики спрощеного інтерфейсу Фасаду. Клієнт повинен спілкуватися лише з Фасадом.
7.  **Рефакторинг (ОСP/SRP):** Переконайтеся, що бізнес-логіка в клієнтському коді тепер сфокусована (High Cohesion) на своїх основних обов'язках, а логіка інтеграції ізольована у Фасаді (SRP). Якщо виникає потреба замінити всю підсистему, змінюється лише реалізація Фасаду, що задовольняє OCP.

### 4. Наслідки (Consequences)

#### Переваги (Pros)

1.  **Ізоляція та Low Coupling:** Фасад **ізолює клієнтський код** від внутрішньої архітектури складної підсистеми, мінімізуючи залежність (Low Coupling). Це дозволяє легко замінювати підсистеми без зміни основної бізнес-логіки.
2.  **Спрощення Інтерфейсу:** Надає клієнту зручний, обмежений інтерфейс (Protected Variations), роблячи складні операції доступними через єдиний виклик.
3.  **Підтримка SRP:** Відокремлює логіку координації та управління інфраструктурою від основних обов'язків бізнес-логіки.
4.  **Стійкість до Змін (OCP):** Оскільки клієнт залежить від стабільного інтерфейсу Фасаду, введення нових типів у підсистему або зміна її внутрішньої роботи не вимагає модифікації клієнтського коду (Open/Closed Principle).
5.  **Організація Шарування:** Може використовуватися для структурування підсистеми на архітектурні шари, визначаючи точки входу для кожного рівня.

#### Недоліки/Обмеження (Cons/Trade-offs)

1.  **Збільшення Складності:** Введення додаткового шару абстракції (Фасаду та, можливо, його інтерфейсу) збільшує загальну кількість класів у системі.
2.  **Ризик God Object:** Якщо Фасад почне агрегувати занадто багато непов'язаних обов'язків, він може перетворитися на "Об'єкт-Бог" (God Object), який залежить від усіх класів програми, порушуючи SRP та High Cohesion.
3.  **Обмеження функціональності:** Фасад, як правило, надає лише обмежену функціональність підсистеми, що є компромісом на користь простоти. Якщо клієнту потрібен повний доступ до всіх можливостей, Фасад може не підійти.

---

## Документація Патерну Проектування: GoF Structural: Flyweight | Cache

### 1. Ім'я Патерну (Pattern Name)

**Flyweight (Зразок-легковаговик)**. Також відомий як **Cache (Кеш)**.

Цей патерн є структурним патерном, який дозволяє розмістити більше об'єктів у доступній оперативній пам'яті за рахунок спільного використання загальних частин стану між кількома об'єктами.

Використання терміну "Flyweight" у професійному спілкуванні миттєво сигналізує про архітектурне рішення, спрямоване на **оптимізацію пам'яті** через розділення внутрішнього та зовнішнього стану об'єктів, що є ключовим для керування ресурсами в Enterprise-системах.

### 2. Проблема (Problem)

**Проблема:** Як підтримати величезну кількість об'єктів, які ледве вміщуються в доступну оперативну пам'ять, коли ці об'єкти містять багато дубльованих даних?

Типовою, повторюваною проблемою є ситуація, коли додаток створює велику кількість схожих об'єктів (наприклад, графічні частинки, дерева на карті, символи тексту). Кожен з цих об'єктів має:
1.  **Унікальний стан (Extrinsic State):** Дані, які змінюються з часом і є унікальними для кожного екземпляра (наприклад, координати X/Y, швидкість).
2.  **Дубльований стан (Intrinsic State):** Великі обсяги даних, які є ідентичними для багатьох об'єктів одного типу (наприклад, колір, текстура, модель, спрайт).

Зберігання цих дубльованих даних у кожному об'єкті призводить до **виснаження оперативної пам'яті**. Без патерну Flyweight, програма може аварійно завершити роботу через недостатність RAM, особливо на менш потужних системах.

### 3. Рішення (Solution)

Ключова ідея полягає в тому, щоб **припинити зберігати зовнішній (унікальний) стан у самому об'єкті Flyweight**. Натомість, зовнішній стан передається як параметр до методів Flyweight, а внутрішній (спільний) стан залишається всередині об'єкта, який можна повторно використовувати.

Таким чином, патерн Flyweight передбачає:
1.  **Розділення стану:** Виділення незмінних, спільних даних (Intrinsic State) у невелику кількість об'єктів **Flyweight**, і винесення унікальних, змінних даних (Extrinsic State) у класи **Context**.
2.  **Спільне використання (Sharing):** Створення **Фабрики Flyweight (Flyweight Factory)**, яка керує пулом існуючих об'єктів. Коли клієнт запитує об'єкт, фабрика шукає його в пулі за внутрішнім станом. Якщо об'єкт знайдено, він повертається; інакше створюється новий.
3.  **Інкапсуляція:** Об'єкт Flyweight повинен бути **незмінним (Immutable)**, щоб гарантувати його безпечне спільне використання у різних контекстах.

Фабрика Flyweight є прикладом **Чистої Вигадки (Pure Fabrication)**, створеної для управління об'єктним пулом і досягнення низької зв'язаності (Low Coupling) у логіці створення.

#### 3.1. UML Діаграма Класів (PlantUML)

Діаграма відображає ролі Flyweight, ConcreteFlyweight, Context (зберігає Extrinsic State) та FlyweightFactory (Pure Fabrication), яка керує пулом об'єктів.

```plantuml
@startuml
!pragma layout smetana

package "com.architect.domain.model" {
    // Intrinsic State (Shared data) - Незмінний Value Object
    record TreeType << Value Object >> {
        + name: String
        + color: String
        + texture: String
    }

    interface TreeFlyweight {
        + draw(canvas: Canvas, x: int, y: int): void
    }

    class ActualTreeFlyweight implements TreeFlyweight {
        - type: TreeType // Внутрішній стан
        + draw(canvas: Canvas, x: int, y: int): void
    }
    
    // Extrinsic State (Unique data) та посилання на Flyweight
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

#### 3.2. Псевдокод (Pseudocode)

Псевдокод демонструє логіку створення та кешування Flyweight-об'єктів у фабриці.

```pseudocode
// Структура для зовнішнього стану (Extrinsic State)
// У Context: x, y, speed

// Об'єкт Flyweight містить лише внутрішній стан (Intrinsic State)
class ConcreteTreeFlyweight implements TreeFlyweight is
    private field type: TreeType

    constructor ConcreteTreeFlyweight(type: TreeType) is
        this.type = type

    // Операція, яка приймає унікальні дані (Extrinsic State)
    public method draw(canvas: Canvas, x: int, y: int) is
        // Використовуємо внутрішній (type) та зовнішній (x, y) стани
        print("Drawing " + type.name + " at (" + x + ", " + y + ")")

class TreeFlyweightFactory is
    // Використовуємо внутрішній стан (TreeType) як ключ кешування
    private static field pool: Map<TreeType, TreeFlyweight>

    // Статичний метод для контрольованого доступу до Flyweight об'єктів
    public static method getTreeType(name: String, color: String, texture: String): TreeFlyweight is
        var key = new TreeType(name, color, texture)
        
        // 1. Перевіряємо наявність у пулі
        if (pool.containsKey(key)) then
            return pool.get(key)
        else
            // 2. Якщо відсутній, створюємо і кешуємо
            var newFlyweight = new ConcreteTreeFlyweight(key)
            pool.put(key, newFlyweight)
            return newFlyweight
        endif
        
class TreeContext is
    // Унікальний зовнішній стан (Extrinsic State)
    private field x: int
    private field y: int

    // Посилання на спільний об'єкт (Intrinsic State)
    private field flyweight: TreeFlyweight

    constructor TreeContext(x: int, y: int, name: String, color: String, texture: String) is
        this.x = x
        this.y = y
        // Отримання Flyweight через Фабрику
        this.flyweight = TreeFlyweightFactory.getTreeType(name, color, texture)
    
    public method render(canvas: Canvas) is
        // Делегування роботи, передача зовнішнього стану
        this.flyweight.draw(canvas, this.x, this.y)
```

#### 3.3. Приклад Коду (Java Implementation)

```java
// ----------------------------------------------------------------------
// DOMAIN LAYER (Intrinsic State and Flyweight Interface)
// ----------------------------------------------------------------------
package com.architect.domain.model;

import java.util.Objects;

/**
 * TreeType (Intrinsic State) - Внутрішній Стан, спільний для багатьох об'єктів.
 * Використовуємо record для забезпечення незмінності.
 */
public record TreeType(String name, String color, String texture) {}

/**
 * TreeFlyweight Interface - Інтерфейс, який приймає зовнішній стан.
 */
public interface TreeFlyweight {
    // x та y - зовнішній стан (Extrinsic State)
    void draw(Canvas canvas, int x, int y); 
}

/**
 * ActualTreeFlyweight - Конкретний Легковаговик.
 */
class ActualTreeFlyweight implements TreeFlyweight {
    // Внутрішній стан зберігається і є незмінним.
    private final TreeType type;

    public ActualTreeFlyweight(TreeType type) {
        this.type = Objects.requireNonNull(type, "TreeType cannot be null.");
    }

    @Override
    public void draw(Canvas canvas, int x, int y) {
        // Використання внутрішнього стану (type) разом із зовнішнім (x, y)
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
 * TreeFlyweightFactory - Фабрика, що керує пулом Flyweight об'єктів.
 * Відповідає SRP: єдиний обов'язок – керування кешем та створенням Flyweight.
 */
public class TreeFlyweightFactory {
    private static final Map<TreeType, TreeFlyweight> pool = new ConcurrentHashMap<>();

    // Заборона інстанціювання, оскільки це статична фабрика
    private TreeFlyweightFactory() {}

    /**
     * Повертає спільний Flyweight, або створює новий.
     * Критерій пошуку – Intrinsic State (name, color, texture).
     */
    public static TreeFlyweight getTreeType(String name, String color, String texture) {
        var typeKey = new TreeType(
            Objects.requireNonNull(name), 
            Objects.requireNonNull(color), 
            Objects.requireNonNull(texture)
        );

        // Атомарна перевірка та створення.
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
 * Tree - Контекстний об'єкт (Context), який зберігає зовнішній стан (x, y) 
 * та посилання на спільний Flyweight.
 */
public class Tree {
    private final int x; // Extrinsic State
    private final int y; // Extrinsic State
    private final TreeFlyweight flyweight; // Intrinsic State Reference

    /**
     * Конструктор. Контекст отримує унікальні координати та ключі для 
     * отримання спільного Flyweight об'єкта.
     */
    public Tree(int x, int y, String name, String color, String texture) {
        this.x = x;
        this.y = y;
        
        // Отримання Flyweight з фабрики (DIP).
        this.flyweight = TreeFlyweightFactory.getTreeType(name, color, texture);
    }
    
    // Клас для полотна (POJO/Value Object)
    public record Canvas(String name) {}

    /**
     * Делегує операцію Flyweight, передаючи зовнішній стан (x, y).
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
        
        // Створення 1000 об'єктів Tree (Context), які розділять лише 2 Flyweight об'єкти
        for (int i = 0; i < 1000; i++) {
            if (i % 2 == 0) {
                // Внутрішній стан (Oak, Green) буде спільним
                forest.plantTree(i, i * 2, "Oak", "Green", "Rough");
            } else {
                // Внутрішній стан (Maple, Red) буде спільним
                forest.plantTree(i, i * 3, "Maple", "Red", "Smooth");
            }
        }
        
        System.out.println("\n--- Drawing trees (Only 2 Flyweights were created) ---");
        // Демонстрація лише перших 5 дерев
        forest.drawForest(); 
    }
    
    /**
     * TreeManager - Клієнт, який керує контекстними об'єктами.
     */
    static class TreeManager {
        private final Canvas canvas;
        private final List<Tree> trees = new ArrayList<>();

        public TreeManager(Canvas canvas) {
            this.canvas = canvas;
        }

        public void plantTree(int x, int y, String name, String color, String texture) {
            // Context (Tree) зберігає Extrinsic State (x, y)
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

#### 3.4. Покрокова Інструкція (How to Implement)

1.  **Аналіз Класу та Розділення Стану:** Визначте клас, який має бути оптимізований, та розділіть його поля на **внутрішній стан (Intrinsic State)** (спільні, незмінні дані) та **зовнішній стан (Extrinsic State)** (унікальні, змінні дані).
2.  **Створення Інтерфейсу Flyweight:** Оголосіть інтерфейс Flyweight, який міститиме методи, що залежать від обох типів стану. Ці методи повинні приймати зовнішній стан як параметр.
3.  **Створення Об'єкта Intrinsic State:** Створіть клас або `record` (як незмінний Value Object) для інкапсуляції внутрішнього стану. Це буде ключ для кешування.
4.  **Імплементація ConcreteFlyweight:** Створіть клас `ConcreteFlyweight`, який реалізує інтерфейс Flyweight та зберігає об'єкт внутрішнього стану. Переконайтеся, що об'єкт Flyweight є **незмінним** (immutable).
5.  **Створення Фабрики Flyweight (Pure Fabrication):** Створіть клас-фабрику, відповідальний за управління пулом (кешем) Flyweight об'єктів. Фабрика повинна перевіряти, чи існує Flyweight з потрібним внутрішнім станом, і лише за його відсутності створювати новий.
6.  **Створення Контексту (Context):** Створіть клас Context (у нашому прикладі `Tree`), який зберігатиме зовнішній стан як свої поля та посилання на спільний об'єкт Flyweight. Клас Context бере на себе роль клієнта Flyweight.
7.  **Ініціалізація Клієнта:** Змініть код клієнта так, щоб він більше не створював об'єкти безпосередньо. Натомість, клієнт повинен викликати Фабрику Flyweight, щоб отримати спільний об'єкт, і використовувати його для створення Context об'єктів.

### 4. Наслідки (Consequences)

#### Переваги (Pros)

1.  **Збереження RAM:** Основна перевага, оскільки значно зменшується кількість дубльованих даних у пам'яті за рахунок їхнього спільного використання.
2.  **Висока Згуртованість (High Cohesion) та SRP:** Патерн дозволяє відокремити логіку, пов'язану з керуванням станом та кешуванням, у спеціалізовані класи (Фабрика Flyweight), тоді як доменні об'єкти (Context) сфокусовані на своїх унікальних даних.
3.  **Слабка Зв'язаність (Low Coupling):** Клієнт взаємодіє з Flyweight через інтерфейс і не залежить від конкретної імплементації, а Flyweight не залежить від конкретних Context-класів, оскільки зовнішній стан передається параметрично.
4.  **Стійкість до Змін (OCP):** Зміна способу зберігання зовнішнього стану (наприклад, зміна координат) не вимагає модифікації Flyweight об'єктів.

#### Недоліки/Обмеження (Cons/Trade-offs)

1.  **Збільшення Складності Коду:** Введення Фабрики, Інтерфейсів та розподіл стану на внутрішній/зовнішній значно збільшує загальну кількість класів та ускладнює архітектуру. Це може бути надмірним (overkill) для простих додатків.
2.  **Обмін RAM на CPU:** Може відбуватися "торгівля" оперативною пам'яттю на цикли процесора, оскільки зовнішній стан повинен постійно обчислюватися або передаватися як аргументи методів.
3.  **Складність Розуміння:** Розділення стану однієї сутності на кілька класів (Flyweight + Context) ускладнює розуміння новому члену команди, чому стан об'єкта був відокремлений таким чином.
4.  **Обов'язкова Невразливість (Immutability):** Flyweight-об'єкти повинні бути незмінними (immutable). Якщо внутрішній стан помилково змінити, це порушить коректність усіх об'єктів Context, які використовують цей спільний Flyweight.

---

## Документація Патерну Проектування: GoF Structural: Proxy

### 1. Ім'я Патерну (Pattern Name)

**Proxy (Заступник / Проксі)**

**Суть:** Патерн **Proxy** надає об'єкт-замінник або місцезаповнювач (placeholder) для іншого об'єкта. Заступник контролює доступ до оригінального об'єкта, дозволяючи виконувати додаткові дії (наприклад, ліниву ініціалізацію, кешування або перевірку прав) до або після фактичного виклику.

У професійному діалозі використання терміну "Проксі" (Proxy) негайно комунікує про архітектурний намір: існує допоміжний шар, який перехоплює виклики до основного (часто важкого або віддаленого) об'єкта, щоб додати функціональність або оптимізувати використання ресурсів.

### 2. Проблема (Problem)

Проблема виникає, коли необхідно керувати доступом до об'єкта, який є:

1.  **Надмірно ресурсоємним (Heavyweight):** Об'єкт споживає значні ресурси (RAM, час на ініціалізацію, мережеві підключення) і необхідний лише час від часу. Його постійна присутність у пам'яті призводить до марної трати ресурсів, але пряма імплементація **Лінивої Ініціалізації (Lazy Initialization)** у клієнтському коді призводить до дублювання логіки.
2.  **Віддаленим (Remote):** Об'єкт розташований на іншому сервері. Потрібен механізм для управління мережевими деталями (Remote Proxy), при цьому клієнтський код повинен викликати його як локальний об'єкт.
3.  **Вразливим або вимагає контролю (Protection/Access Control):** Необхідно перевіряти права доступу клієнта перед виконанням операції, або забезпечувати аудит/логування викликів. Якщо цю логіку вбудувати безпосередньо в основний об'єкт, це порушить його **Принцип Єдиної Відповідальності (SRP)**.
4.  **Потребує оптимізації через кешування:** Для часто повторюваних запитів, які дають однаковий результат, необхідно кешувати відповідь (Caching Proxy), щоб уникнути повторного виконання дорогої операції (наприклад, запиту до бази даних).

Без патерну Proxy, клієнтський код стає сильно пов'язаним (High Coupling) з деталями інфраструктури (ініціалізація, мережа, безпека), що ускладнює підтримку та суперечить OCP.

### 3. Рішення (Solution)

Ключова ідея полягає у створенні класу **Заступника (`Proxy`)**, який реалізує той самий **Інтерфейс Сервісу (`Service Interface`)**, що й реальний об'єкт (`Service`). Це дозволяє Заступнику діяти як його повноцінний замінник для клієнтського коду.

Заступник містить посилання на реальний об'єкт (або логіку його створення). При отриманні запиту від клієнта Заступник виконує допоміжну логіку (наприклад, перевіряє права або ініціалізує реальний об'єкт, якщо він ще не існує) і лише потім **делегує** виклик.

Це рішення забезпечує **OCP**, оскільки можна додавати нову функціональність (кешування, безпека) шляхом створення нових класів-заступників без зміни існуючого `Service` або `Client`.

#### 3.1. UML Діаграма Класів (PlantUML)

Діаграма відображає структуру **Віртуального Заступника (Virtual Proxy)**, який забезпечує ліниву ініціалізацію ресурсоємного `RealService`.

```puml
@startuml
skinparam ClassAttributeIconSize 0
skinparam InterfaceBackgroundColor #LightYellow
skinparam ClassBackgroundColor White
skinparam class {
    ArrowColor #2A5D84
    BorderColor #2A5D84
}

interface HeavyweightService << Component >> {
    + executeExpensiveOperation(): String
}

class HeavyweightServiceImpl implements HeavyweightService {
    - initialized: boolean
    + HeavyweightServiceImpl()
    + executeExpensiveOperation(): String
}

class VirtualProxy implements HeavyweightService {
    - realService: HeavyweightService
    - needsInitialization: boolean
    
    + VirtualProxy(realService: HeavyweightService)
    + executeExpensiveOperation(): String
    - lazyInit(): void
}

Client ..> HeavyweightService : calls (DIP)

HeavyweightServiceImpl .up.|> HeavyweightService
VirtualProxy .up.|> HeavyweightService

VirtualProxy *-down-> "1" HeavyweightService : delegates/controls_access
@enduml
```

#### 3.2. Псевдокод (Pseudocode)

Псевдокод ілюструє механізм Віртуального Заступника, який контролює, чи потрібно створювати ресурсоємний `RealService` (лінива ініціалізація).

```pseudocode
// Компонентний інтерфейс, який має бути спільним
interface HeavyweightService {
    method executeExpensiveOperation(): string
}

// Конкретний об'єкт, який споживає багато ресурсів
class HeavyweightServiceImpl implements HeavyweightService {
    constructor() {
        // Симуляція ресурсоємної ініціалізації
        print("INFO: Creating Heavyweight Service...")
    }

    method executeExpensiveOperation(): string {
        return "Result from Real Service"
    }
}

// Віртуальний Заступник
class VirtualProxy implements HeavyweightService {
    // Поле для зберігання реального об'єкта (початково null)
    private HeavyweightService realService

    method executeExpensiveOperation(): string {
        // 1. Контроль доступу: Лінива ініціалізація
        if (this.realService == null) {
            this.realService = new HeavyweightServiceImpl()
        }

        // 2. Делегування виконання
        return this.realService.executeExpensiveOperation()
    }
}
```

#### 3.3. Приклад Коду (Java Implementation)

```java
import java.util.Optional;

// --- 1. Domain/Service Layer Abstraction (Component Interface) ---

/**
 * Service Interface: Визначає спільний контракт для реального сервісу та його Заступника.
 */
public interface HeavyweightService {
    String executeExpensiveOperation();
}

// --- 2. Infrastructure Layer (Real Subject) ---

/**
 * RealSubject: Реальний ресурсоємний сервіс.
 * Імітує довгу ініціалізацію, яка має виконуватися лише за потреби.
 */
class HeavyweightServiceImpl implements HeavyweightService {

    public HeavyweightServiceImpl() {
        // У реальному житті: підключення до бази, завантаження великих конфігів, тощо.
        try {
            System.out.println("LOG: HeavyweightServiceImpl is being initialized. This takes time...");
            Thread.sleep(2000); 
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
    }

    @Override
    public String executeExpensiveOperation() {
        return "Data processed by the Real Heavyweight Service.";
    }
}

// --- 3. Application/Infrastructure Layer (Proxy) ---

/**
 * VirtualProxy: Заступник, який контролює доступ до HeavyweightServiceImpl.
 * Використовує патерн Command/Strategy для інкапсуляції допоміжної логіки (Lazy Initialization).
 */
class VirtualProxy implements HeavyweightService {

    private Optional<HeavyweightService> realService = Optional.empty();

    // Зауваження Архітектора: Тут не використовується конструкторна ін'єкція RealService
    // для дотримання принципу Virtual Proxy, де Проксі сам контролює створення об'єкта.
    // Якщо був би Protection Proxy (Control Access), ми б інжектили його.
    
    // Для чистоти коду, створення реального об'єкта винесено у приватний метод.
    private HeavyweightService getRealService() {
        if (realService.isEmpty()) {
            System.out.println("LOG: Proxy triggers lazy initialization...");
            realService = Optional.of(new HeavyweightServiceImpl());
        }
        return realService.get();
    }

    @Override
    public String executeExpensiveOperation() {
        var service = getRealService(); // Lazy init happens here
        System.out.println("LOG: Proxy delegates request.");
        return service.executeExpensiveOperation();
    }
}

// --- 4. Client Code ---

public class ProxyClient {
    public static void main(String[] args) {
        // Клієнт використовує Заступника через спільний інтерфейс
        HeavyweightService proxy = new VirtualProxy();
        
        System.out.println("--- 1. App started. No service initialized yet. ---");
        
        // Перший виклик: ініціалізація відбувається (2 секунди затримки)
        System.out.println("Client calling service for the first time...");
        var result1 = proxy.executeExpensiveOperation();
        System.out.println("Result 1: " + result1);
        
        System.out.println("\n--- 2. Second call. Initialization skipped (caching behavior). ---");
        
        // Другий виклик: ініціалізація пропускається, використовується існуючий об'єкт
        System.out.println("Client calling service again...");
        var result2 = proxy.executeExpensiveOperation();
        System.out.println("Result 2: " + result2);
    }
}
```

#### 3.4. Покрокова Інструкція (How to Implement)

Слідування цим крокам є необхідним для створення архітектурно надійного Заступника:

1.  **Створення Компонентного Інтерфейсу (`Service Interface`):** Оголосіть спільний інтерфейс, який визначає контракт для основного функціоналу, який повинен виконуватися. Цей інтерфейс забезпечує DIP, дозволяючи клієнтам працювати з абстракцією.
2.  **Імплементація Реального Об'єкта (`RealService`):** Створіть клас, який містить основну, ресурсоємну або складну бізнес-логіку та реалізує `Service Interface`.
3.  **Створення Класу Заступника (`Proxy`):** Створіть клас, який також реалізує `Service Interface`.
4.  **Створення Приватного Посилання:** Вбудуйте у клас `Proxy` приватне поле-посилання на об'єкт типу `Service Interface` (або `RealService`). У випадку Віртуального Проксі це поле ініціалізується як `null` або `Optional.empty()`.
5.  **Контроль та Делегування:** У методах `Proxy`, які відповідають контракту, додайте логіку контролю:
    *   **Для Віртуального/Лінивого Проксі:** Перевірте, чи ініціалізований `RealService`. Якщо ні, створіть його.
    *   **Для Захисного Проксі:** Виконайте перевірку прав доступу або логування.
    *   **Для Кешуючого Проксі:** Перевірте, чи є результат у кеші.
    *   Після виконання контрольної логіки делегуйте основний виклик методу реальному об'єкту `RealService`.
6.  **Налагодження Клієнта:** Переконайтеся, що клієнтський код працює з об'єктом `Proxy` через спільний `Service Interface`. Це дозволяє замінювати `Proxy` на `RealService` і навпаки без зміни клієнтського коду, що відповідає OCP.

### 4. Наслідки (Consequences)

Застосування патерну Proxy — це завжди усвідомлений компроміс між гнучкістю та початковою складністю.

#### Переваги (Pros)

1.  **Контроль Доступу та Життєвого Циклу:** Дозволяє контролювати доступ до сервісу (Protection Proxy) та управляти його життєвим циклом (Virtual Proxy), відкладаючи ініціалізацію ресурсоємних об'єктів до моменту першого звернення.
2.  **Принцип Відкритості/Закритості (OCP):** Можна додавати нову функціональність (логінг, кешування, моніторинг) шляхом створення нового `Proxy` без зміни існуючого `RealService` або `Client`.
3.  **Розділення Відповідальності (SRP):** Основний сервіс залишається чистим (сфокусованим лише на бізнес-логіці), а допоміжні технічні обов'язки (мережева комунікація, безпека, кешування) виносяться в клас-заступник.
4.  **Робота з Віддаленими Об'єктами (Remote Proxy):** Приховує складність мережевої взаємодії від клієнта, дозволяючи віддалений виклик методів (`RMI`, `RPC`) виглядати як локальний.

#### Недоліки/Обмеження (Cons/Trade-offs)

1.  **Збільшення Складності Структури:** Введення додаткового шару (інтерфейс + клас-заступник) збільшує кількість артефактів, що може бути надмірним для простих класів.
2.  **Додаткова Затримка:** Кожен виклик тепер проходить через `Proxy`, який виконує додаткові перевірки (хоч і корисні), що може створювати невелику затримку.
3.  **Обмеження Інтерфейсу:** Заступник повинен мати той самий інтерфейс, що й реальний об'єкт. Це обмежує можливість додавання абсолютно нових методів, не передбачених початковим контрактом.
4.  **Ризик "Божественного Об'єкта":** Якщо `Proxy` починає збирати занадто багато непов'язаних обов'язків (і кешування, і безпеку, і логування), він може перетворитися на "God Object". Для уникнення цього варто використовувати **Decorator** (для комбінування функціональності) або створювати вузькоспеціалізовані `Proxy`.

---

## Документація Патерну Проектування: GoF Behavioral: Chain of Responsibility | Chain of Command

### 1. Ім'я Патерну (Pattern Name)

**Chain of Responsibility (Ланцюг Обов'язків)**. Також відомий як **Chain of Command** або **Transaction**.

Цей патерн є поведінковим патерном, який дозволяє перетворити запит у самостійний об'єкт. Назва "Ланцюг Обов'язків" слугує спільним терміном, що дозволяє розробникам швидко ідентифікувати механізм, де запити проходять через динамічний ланцюжок обробників, поки один із них не візьме на себе відповідальність.

### 2. Проблема (Problem)

Типова проблема виникає, коли необхідно, щоб запит (наприклад, системна подія, виклик API) пройшов серію послідовних перевірок або обробок, але точна послідовність або конкретні типи обробок заздалегідь невідомі або можуть змінюватися динамічно.

Якщо логіка обробки (наприклад, аутентифікація, валідація, кешування) реалізується безпосередньо в основному класі або з використанням масивних умовних операторів (`if`/`switch`), це призводить до:

1.  **Порушення OCP (Open/Closed Principle):** Кожне додавання нового кроку обробки (нової перевірки) вимагає модифікації центрального класу, що робить його крихким.
2.  **Низької згуртованості (Low Cohesion) та SRP:** Центральний клас накопичує непов'язану логіку, ускладнюючи його розуміння та повторне використання.
3.  **Дублювання коду (DRY):** При необхідності повторного використання деяких кроків в інших місцях системи, код обробки доводиться дублювати.

Патерн вирішує, як уникнути жорсткої залежності між відправником запиту та всіма потенційними отримувачами, зберігаючи при цьому порядок виконання.

### 3. Рішення (Solution)

Патерн CoR пропонує **трансформувати кожен етап обробки або перевірки у самостійний об'єкт-обробник (Handler)**. Ці обробники зв'язуються в послідовний ланцюжок за допомогою посилання на наступний обробник.

**Ключова ідея:** Коли обробник отримує запит, він вирішує:
1.  Чи може він обробити запит.
2.  Чи слід передати запит наступному обробнику в ланцюжку.

Всі обробники повинні імплементувати спільний інтерфейс (наприклад, `handle(Request)`). Це дозволяє клієнтському коду працювати з будь-яким обробником, не прив'язуючись до його конкретного типу, і **динамічно** змінювати ланцюжок обробки. Завдяки цій структурі, запит рухається вздовж ланцюга, доки не буде оброблений або не досягне кінця.

#### 3.1. UML Діаграма Класів (PlantUML)

Діаграма відображає основні ролі: `Handler` (інтерфейс), `BaseHandler` (абстрактна реалізація для механізму делегування) та `ConcreteHandler` (конкретна логіка).

```plantuml
@startuml
!theme toy

interface Request {
    + getContext(): String
    + isValid(): boolean
    + isAuthenticated(): boolean
}

interface Response {
    + getMessage(): String
}

interface Handler {
    + setNext(handler: Handler): Handler
    + handle(request: Request): Optional<Response>
}

abstract class BaseHandler implements Handler {
    # nextHandler: Handler
    + setNext(handler: Handler): Handler
    # handleNext(request: Request): Optional<Response>
}

class ValidationHandler extends BaseHandler {
    + handle(request: Request): Optional<Response>
}

class AuthenticationHandler extends BaseHandler {
    + handle(request: Request): Optional<Response>
}

class BusinessLogicHandler extends BaseHandler {
    + handle(request: Request): Optional<Response>
}

' Зв'язок агрегації: BaseHandler містить посилання на наступний Handler
BaseHandler "1" o--> "0..1" Handler : nextHandler
' Зв'язок використання
Client .up.> Handler : initiates
@enduml
```

#### 3.2. Псевдокод (Pseudocode)

Псевдокод демонструє логіку базового обробника, який містить шаблон для делегування, та приклад конкретного обробника, який приймає рішення про продовження ланцюга.

```pseudocode
// Абстракція Обробника
interface Handler is
    method setNext(handler: Handler): Handler
    method handle(request: Request): Optional<Response>

// Базовий Обробник (шаблон для делегування)
abstract class BaseHandler implements Handler is
    protected field nextHandler: Handler

    method setNext(handler: Handler): Handler is
        this.nextHandler = handler
        return handler

    method handleNext(request: Request): Optional<Response> is
        // Передає запит далі по ланцюгу
        if (this.nextHandler != null)
            return this.nextHandler.handle(request)
        else
            // Кінець ланцюга: запит успішно пройшов усі обробки
            return Optional.empty()

class AuthenticationHandler extends BaseHandler is
    method handle(request: Request): Optional<Response> is
        if (!request.isAuthenticated())
            // Обробник вирішив: запит невалідний, зупинити ланцюг
            return Optional.of(new ErrorResponse("401 Unauthorized: Access Denied"))
        
        // Аутентифікація успішна, передаємо далі
        print("Authentication OK. Passing to the next handler.")
        return super.handleNext(request) 

// Клієнтський код (створення ланцюга)
chain = new AuthenticationHandler()
chain.setNext(new ValidationHandler()) 
       .setNext(new BusinessLogicHandler()) 

// Запуск:
result = chain.handle(clientRequest) 
```

#### 3.3. Приклад Коду (Java Implementation)

```java
package com.architect.chainofresponsibility.domain;

import java.util.Optional;

// --- DTOs та Value Objects (Java Records) ---

/**
 * Запит, що несе дані для обробки. 
 * Використання record гарантує незмінність (Immutability).
 */
public record Request(
        String username,
        boolean isAuthenticated,
        boolean isValidated) {
    
    // Внутрішня логіка, що може використовуватись обробниками
    public static Request of(String username, boolean auth, boolean validated) {
        return new Request(username, auth, validated);
    }
}

/**
 * Відповідь, що може містити повідомлення про помилку або успіх.
 */
public record Response(
        int code,
        String message) {
    // Успішна відповідь
    public static Response success(String msg) {
        return new Response(200, msg);
    }
    // Відповідь з помилкою
    public static Response failure(String msg) {
        return new Response(400, msg);
    }
}

// --- Domain Interface (Handler) ---

public interface Handler {
    /** 
     * Встановлює наступний елемент у ланцюжку. 
     * Дозволяє динамічне складання ланцюга (Fluent Interface).
     */
    Handler setNext(Handler handler);

    /**
     * Обробляє запит. 
     * Повертає Optional<Response>, щоб уникнути повернення null.
     */
    Optional<Response> handle(Request request);
}

// --- Base Implementation (Abstract Handler) ---

public abstract class BaseHandler implements Handler {

    // Агрегація: посилання на наступний обробник (Low Coupling)
    private Handler nextHandler; 

    @Override
    public Handler setNext(Handler handler) {
        // Забезпечує OCP: нова логіка додається, існуюча не змінюється.
        this.nextHandler = handler;
        return handler;
    }

    /**
     * Метод-шаблон для делегування. 
     * Використовується, якщо поточний обробник вирішив пропустити запит далі.
     */
    protected Optional<Response> handleNext(Request request) {
        if (nextHandler != null) {
            return nextHandler.handle(request);
        }
        // Якщо досягнуто кінця ланцюга без помилок, вважаємо обробку успішною.
        return Optional.of(Response.success("Request processed fully."));
    }
}

// --- Concrete Handlers (SRP Compliance) ---

/**
 * Обробник аутентифікації. Його SRP: перевірка прав доступу.
 */
public class AuthenticationHandler extends BaseHandler {

    @Override
    public Optional<Response> handle(Request request) {
        if (!request.isAuthenticated()) {
            // Зупиняємо ланцюг, якщо аутентифікація не пройшла.
            System.out.println("[Auth] FAILURE: User " + request.username() + " is not authenticated.");
            return Optional.of(Response.failure("401 UNAUTHORIZED"));
        }
        System.out.println("[Auth] SUCCESS: Authenticated.");
        return handleNext(request);
    }
}

/**
 * Обробник валідації. Його SRP: перевірка вхідних даних.
 */
public class ValidationHandler extends BaseHandler {

    @Override
    public Optional<Response> handle(Request request) {
        if (!request.isValidated()) {
            // Зупиняємо ланцюг, якщо валідація не пройшла.
            System.out.println("[Validation] FAILURE: Data is invalid.");
            return Optional.of(Response.failure("400 BAD REQUEST: Validation failed."));
        }
        System.out.println("[Validation] SUCCESS: Data validated.");
        return handleNext(request);
    }
}

/**
 * Обробник бізнес-логіки (кінцева точка). Його SRP: виконання основної дії.
 */
public class BusinessLogicHandler extends BaseHandler {
    @Override
    public Optional<Response> handle(Request request) {
        // Фактична бізнес-логіка (наприклад, збереження у базу, виклик домену)
        System.out.println("[Business] SUCCESS: Executing core logic for " + request.username());
        
        // Завжди повертаємо успіх, оскільки це кінець ланцюга обробки
        return Optional.of(Response.success("Transaction Complete."));
    }
}

// --- Client / Composition Root ---

public class Application {
    public static void main(String[] args) {
        // Складання ланцюга обробки: порядок є критично важливим
        Handler chain = new AuthenticationHandler();
        chain.setNext(new ValidationHandler())
             .setNext(new BusinessLogicHandler());

        // 1. Успішний запит (пройде весь ланцюг)
        var validRequest = Request.of("Archie", true, true);
        System.out.println("\n--- RUNNING VALID REQUEST ---");
        chain.handle(validRequest).ifPresent(System.out::println);

        // 2. Запит без аутентифікації (зупиниться на 1-му обробнику)
        var unauthorizedRequest = Request.of("Guest", false, true);
        System.out.println("\n--- RUNNING UNAUTHORIZED REQUEST ---");
        chain.handle(unauthorizedRequest).ifPresent(System.out::println);
    }
}
```

#### 3.4. Покрокова Інструкція (How to Implement)

Імплементація патерну CoR повинна відбуватися відповідно до таких кроків, що забезпечують модульність та гнучкість:

1.  **Визначте інтерфейс обробника (`Handler`):** Створіть спільний інтерфейс, який описує єдиний метод обробки (`handle`) та метод для встановлення наступного обробника (`setNext`).
2.  **Створіть абстрактний базовий клас (`BaseHandler`):** Реалізуйте в ньому логіку зберігання посилання на наступний обробник (`nextHandler`) та уніфікований метод делегування (`handleNext`), що обробляє перехід до наступного елемента.
3.  **Створіть конкретні обробники (`ConcreteHandler`):** Для кожного типу перевірки (наприклад, `AuthenticationHandler`, `ValidationHandler`) створіть окремий клас, успадкувавши його від `BaseHandler`. Реалізуйте в ньому сфокусовану логіку обробки (SRP).
4.  **Визначте логіку рішення:** У кожному конкретному обробнику визначте, за яких умов запит повинен бути зупинений (оброблений) обробником, і за яких він має бути переданий далі через `handleNext(request)`.
5.  **Зберіть ланцюг (Клієнтський код):** У клієнтському коді або на рівні конфігурації (Application Layer/Composition Root) створіть екземпляри обробників та зв'яжіть їх у потрібній послідовності за допомогою методу `setNext`.
6.  **Ініціюйте запит:** Клієнтський код викликає лише перший елемент ланцюга, а решта обробки відбувається автоматично через делегування.

### 4. Наслідки (Consequences)

#### Переваги (Pros)

1.  **Дотримання OCP (Open/Closed Principle):** Ви можете додавати нові обробники, розширюючи функціональність (відкритість для розширення), без зміни коду існуючих класів обробників або клієнтського коду (закритість для модифікації).
2.  **Низька Зв'язаність (Low Coupling):** Об'єкти-відправники (Client) не залежать від конкретних класів об'єктів-отримувачів. Вони взаємодіють лише з абстракцією `Handler`.
3.  **Дотримання SRP (Single Responsibility Principle):** Кожен обробник має єдину, чітко визначену відповідальність (наприклад, лише валідація, лише аутентифікація), що підвищує згуртованість.
4.  **Гнучкість та динамічна зміна порядку:** Можливість змінювати порядок обробки або вставляти/видаляти обробники під час виконання програми.
5.  **Декомпозиція логіки:** Запобігає роздуванню центральних методів великими умовними конструкціями (`switch`/`if-else`).

#### Недоліки/Обмеження (Cons/Trade-offs)

1.  **Ризик необроблених запитів:** Якщо ланцюжок не сконфігурований належним чином або якщо жоден обробник не приймає рішення про обробку, запит може досягти кінця ланцюга та залишитися необробленим.
2.  **Збільшення складності:** Патерн вимагає введення кількох нових класів та інтерфейсів для реалізації, що може бути надлишковим (over-engineering) для дуже простих задач, де логіка не є варіативною.
3.  **Складність відстеження:** Ланцюг обробки може бути розтягнутим і динамічно складеним, що ускладнює відстеження потоку виконання для нових розробників порівняно з простим послідовним викликом.

---

## Документація Патерну Проектування: GoF Behavioral: Command | Action

### 1. Ім'я Патерну (Pattern Name)

**Command (Команда)**. Також відомий як **Action**, **Transaction**

Патерн Command — це поведінковий патерн проектування, який перетворює запит на самостійний об'єкт, що містить всю інформацію про цей запит. У професійному діалозі використання терміну "Команда" одразу вказує на намір відокремити об'єкт, який ініціює операцію (Sender/Invoker), від об'єкта, який її виконує (Receiver), створюючи шар **Непрямого Спрямування (Indirection, GRASP)**. Це значно полегшує читання та розуміння архітектури, дозволяючи посилатися на перевірене часом рішення.

### 2. Проблема (Problem)

**Проблема:** Як відокремити об'єкт, що викликає операцію, від об'єкта, що її виконує, якщо потрібно підтримувати гнучкість, черги, відкладене виконання або механізм скасування (Undo), не створюючи при цьому жорсткої зв'язності (High Coupling)?

Типово ця проблема виникає в системах з графічним інтерфейсом (GUI), де одна й та сама операція (наприклад, "Копіювати") може бути викликана з різних місць: кнопка на панелі інструментів, контекстне меню, або клавіатурна комбінація (shortcut).

Якщо реалізацію операції розміщувати безпосередньо в класах GUI або створювати для кожного виклику підкласи базових елементів, це призводить до:
1.  **Роздуття класів та дублювання коду:** Код операції дублюється або викликається неналежним чином, ускладнюючи підтримку.
2.  **Високої зв'язності:** Класи інтерфейсу користувача (Sender) стають жорстко залежними від конкретної бізнес-логіки (Receiver), порушуючи принцип **Low Coupling (GRASP)** та **Принцип Єдиної Відповідальності (SRP)**.

### 3. Рішення (Solution)

Патерн **Command** пропонує винести всі деталі запиту (об'єкт, який потрібно викликати, метод, параметри) в окремий об'єкт *Команди*. Команда виступає посередником між відправником (Sender/Invoker) і отримувачем (Receiver), інкапсулюючи дію.

**Ключові ідеї механізму:**

1.  **Абстракція запиту:** Створюється інтерфейс `Command`, який містить єдиний метод `execute()` (або подібний).
2.  **Конкретні команди:** Кожен клас, що реалізує `Command`, зберігає посилання на **Receiver** (об'єкт бізнес-логіки) та всі необхідні параметри (як поля).
3.  **Делегування:** Об'єкт-відправник викликає лише метод `execute()` команди, не знаючи, який саме Receiver і як виконає запит. Команда потім делегує фактичну роботу об'єкту Receiver.

Це дозволяє відправнику (наприклад, кнопці) працювати з будь-якою командою через спільний інтерфейс, забезпечуючи **Низьку Зв'язаність**. Оскільки Команда є об'єктом, її можна зберігати (наприклад, у стеку для Undo), передавати як аргумент або ставити в чергу.

#### 3.1. UML Діаграма Класів (PlantUML)

Діаграма відображає основні компоненти патерну **Command** у контексті текстового редактора з підтримкою історії операцій (Undo), де команда зберігає стан `Editor` (Receiver) перед виконанням.

```plantuml
@startuml
!theme toy
skinparam class {
    BackgroundColor White
    BorderColor #227744
}
skinparam interface {
    BackgroundColor #AAFFAA
    BorderColor #227744
}

package domain.editor {
    interface Command <<Command>> {
        + execute(): boolean
        + undo(): void
    }

    class EditorState <<ValueObject>> {
        - text: String
        + EditorState(text)
    }
    
    class Editor <<Receiver>> {
        - text: String
        - history: Stack<EditorState>
        + getText(): String
        + setText(text: String): void
        + getSelection(): String
        + deleteSelection(): void
        + replaceSelection(text: String): void
        + saveState(): EditorState
        + restoreState(state: EditorState): void
    }

    abstract class AbstractTextCommand {
        # editor: Editor
        # backup: EditorState
        + AbstractTextCommand(editor)
        + saveBackup(): void
    }

    class CutCommand
    class PasteCommand
    
    AbstractTextCommand <|-- CutCommand
    AbstractTextCommand <|-- PasteCommand
    
    Command <|-- AbstractTextCommand
    
    CutCommand -up-|> Command
    PasteCommand -up-|> Command

    EditorState *-right- Editor : restores >
    Editor "1" <-- "1" AbstractTextCommand : uses
    
    note right of Editor
      <<Information Expert>>
      Інкапсулює логіку
      редагування тексту.
    end note
}

package application.invoker {
    class Application <<Client/Invoker>> {
        - activeEditor: Editor
        - history: Stack<Command>
        + executeCommand(cmd: Command): void
        + undo(): void
    }
    
    Application *-left- Editor : owns
    Application "1" *-- "many" Command : stores in history
    
    note left of Application
      <<Controller/Pure Fabrication>>
      Координує виконання та 
      керує історією (Memento).
    end note
}
@enduml
```

#### 3.2. Псевдокод (Pseudocode)

Псевдокод ілюструє, як Команда (на прикладі `CutCommand`) використовує механізм резервного копіювання (`Memento`) для підтримки операції `undo()`, а `Application` керує чергою команд.

```pseudocode
// 1. Інтерфейс Команди
interface Command is
    method execute(): boolean  // True, якщо стан змінився
    method undo(): void

// 2. Отримувач (Receiver)
class Editor is
    field text: string
    method getSelection(): string
    method deleteSelection()
    method replaceSelection(text: string)
    // ...

// 3. Конкретна Команда
class CutCommand implements Command is
    private field editor: Editor
    private field backup: EditorState // Memento/Snapshot

    constructor CutCommand(editor) is
        this.editor = editor
    
    method saveBackup() is
        this.backup = editor.saveState() // EditorState (Memento)

    method execute() is
        // 1. Зберегти стан для Undo
        this.saveBackup()
        
        // 2. Делегувати роботу Receiver
        clipboard = editor.getSelection()
        editor.deleteSelection()
        
        return true // Зміна відбулася

    method undo() is
        if (backup != null)
            editor.restoreState(backup)

// 4. Відправник/Клієнт (Invoker/Client)
class Application is
    private field history: Stack<Command> // Історія команд

    method executeCommand(command: Command) is
        if (command.execute())
            history.push(command) // Додати в історію, якщо виконано

    method undo() is
        command = history.pop()
        if (command != null)
            command.undo()
```

#### 3.3. Приклад Коду (Java Implementation)

```java
import java.util.ArrayDeque;
import java.util.Deque;
import java.util.Objects;
import java.util.Optional;

// --- 1. Domain/Memento (Value Object) ---
// Використовуємо record для незмінності стану (EditorState як Memento)
record EditorState(String text) {
    public EditorState {
        Objects.requireNonNull(text);
    }
}

// --- 2. Receiver (Information Expert) ---
// Об'єкт, який володіє бізнес-логікою (редагуванням тексту)
class Editor {
    private String text;
    private String clipboard = "";

    public Editor(String initialText) {
        this.text = initialText;
    }
    
    // Бізнес-логіка:
    public String getSelection() {
        // У спрощеному прикладі виділяємо весь текст
        return text;
    }

    public void deleteSelection() {
        this.text = "";
    }

    public void replaceSelection(String newText) {
        this.text = newText;
    }
    
    // Memento: Створення знімка стану
    public EditorState saveState() {
        return new EditorState(this.text);
    }
    
    // Memento: Відновлення стану
    public void restoreState(EditorState state) {
        this.text = state.text();
    }
    
    // Геттери та Сеттери для клієнта
    public String getCurrentText() { return text; }
    public String getClipboard() { return clipboard; }
    public void setClipboard(String clipboard) { this.clipboard = clipboard; }
}

// --- 3. Command Interface ---
interface Command {
    /** Виконує команду. Повертає true, якщо відбулася зміна стану. */
    boolean execute();

    /** Скасовує команду, відновлюючи попередній стан. */
    void undo();
}

// --- 4. Concrete Commands ---

abstract class AbstractTextCommand implements Command {
    protected final Editor editor;
    protected Optional<EditorState> backup = Optional.empty();

    // DIP: Ін'єкція Receiver через конструктор
    protected AbstractTextCommand(Editor editor) {
        this.editor = editor;
    }

    // Зберігає стан редактора перед виконанням
    protected void saveBackup() {
        this.backup = Optional.of(editor.saveState());
    }

    @Override
    public void undo() {
        backup.ifPresent(editor::restoreState);
    }
}

class CutCommand extends AbstractTextCommand {
    public CutCommand(Editor editor) {
        super(editor);
    }

    @Override
    public boolean execute() {
        if (editor.getCurrentText().isEmpty()) {
            return false;
        }
        
        saveBackup(); // Memento для Undo
        
        // Делегування роботи Receiver
        String selection = editor.getSelection();
        editor.setClipboard(selection);
        editor.deleteSelection();
        
        return true;
    }
}

class PasteCommand extends AbstractTextCommand {
    public PasteCommand(Editor editor) {
        super(editor);
    }

    @Override
    public boolean execute() {
        if (editor.getClipboard().isEmpty()) {
            return false;
        }
        
        saveBackup(); // Memento для Undo
        
        // Делегування роботи Receiver
        editor.replaceSelection(editor.getClipboard());
        
        return true;
    }
}


// --- 5. Invoker/Client ---
// Керує виконанням команд та історією
class Application {
    private final Editor activeEditor;
    private final Deque<Command> history = new ArrayDeque<>(); // Стек для історії

    @SuppressWarnings("unused")
    public Application(Editor editor) {
        this.activeEditor = editor;
    }

    public void executeCommand(Command command) {
        if (command.execute()) {
            history.push(command); // Додавання до історії лише виконаних команд
        }
    }

    public void undo() {
        if (!history.isEmpty()) {
            var command = history.pop();
            command.undo();
            System.out.println("Undo: Text restored to: " + activeEditor.getCurrentText());
        } else {
            System.out.println("History is empty. Cannot undo.");
        }
    }
    
    public static void main(String[] args) {
        var editor = new Editor("Hello World!");
        var app = new Application(editor);
        
        // Виконання Cut
        app.executeCommand(new CutCommand(editor));
        System.out.println("After Cut: " + editor.getCurrentText()); // ""
        
        // Вставляємо щось інше
        editor.replaceSelection("New Text");
        System.out.println("After Paste (manual): " + editor.getCurrentText()); // "New Text"
        
        // Виконання Paste (команда)
        app.executeCommand(new PasteCommand(editor));
        System.out.println("After Paste (command): " + editor.getCurrentText()); // "Hello World!" (вставилося з буфера, який встановила CutCommand)

        // Undo CutCommand
        app.undo(); // Undo PasteCommand
        app.undo(); // Undo CutCommand
    }
}
```

#### 3.4. Покрокова Інструкція (How to Implement)

Для успішної реалізації патерну **Command**, дотримуйтесь наступної послідовності дій:

1.  **Оголосіть Інтерфейс Команди (`Command`)**: Створіть інтерфейс з єдиним методом виконання, наприклад, `execute()`, який може повертати `boolean` (вказуючи, чи відбулася зміна стану). Для підтримки **Undo** додайте метод `undo()`.
2.  **Визначте Отримувача (`Receiver`)**: Ідентифікуйте клас або класи, які містять необхідну бізнес-логіку (згідно з **Information Expert, GRASP**).
3.  **Створіть Конкретні Команди**: Для кожного запиту (операції) створіть окремий клас (наприклад, `CutCommand`). Ці класи повинні реалізувати інтерфейс `Command`.
4.  **Інкапсулюйте Запит та Receiver**: У кожній конкретній команді оголосіть поля для зберігання посилання на об'єкт `Receiver` та всіх необхідних параметрів запиту. **Використовуйте конструктор** для ініціалізації цих полів, забезпечуючи **DIP** та незмінність (для параметрів).
5.  **Реалізуйте Делегування**: У методі `execute()` конкретної команди виконайте логіку, що включає:
    *   Створення знімка стану (`Memento`) для операції `undo()` (якщо необхідно).
    *   Виклик відповідних методів на об'єкті `Receiver` (делегування фактичної роботи).
6.  **Визначте Відправника (`Sender/Invoker`)**: Ідентифікуйте клас, який буде ініціювати команди (наприклад, `Application` або контролер). Він повинен мати поле для зберігання посилання на об'єкт `Command` (або колекцію команд, якщо керує чергою/історією).
7.  **Зв'яжіть Компоненти**: У клієнтському коді (або конфігураторі) створіть об'єкти `Receiver`, потім створіть конкретні команди (передаючи їм `Receiver` та параметри) і, нарешті, призначте ці команди об'єкту `Sender`.

### 4. Наслідки (Consequences)

#### Переваги (Pros)

1.  **Низька Зв'язаність (Low Coupling) та SRP:** Відправник (Invoker) відокремлюється від отримувача (Receiver) і залежить лише від абстракції `Command`. Це мінімізує вплив змін у бізнес-логіці на клієнтський код (задовольняючи **SRP**).
2.  **Гнучкість та OCP:** Легко додавати нові команди (нові операції) без зміни існуючого коду відправника (Invoker) – дотримання **Принципу Відкритості/Закритості (OCP)**.
3.  **Механізми Управління Запитами:** Патерн дозволяє легко реалізувати черги операцій, логування, відкладене виконання (наприклад, для асинхронних завдань) або пересилання команд через мережу.
4.  **Підтримка Undo/Redo:** Оскільки команда є об'єктом, що містить усі деталі (включно зі знімком стану `Memento`), вона може самостійно виконати операцію скасування.
5.  **Композиція Команд:** Набір простих команд можна зібрати у складну метакоманду (макрос).

#### Недоліки/Обмеження (Cons/Trade-offs)

1.  **Збільшення Складності:** Патерн вимагає введення цілого шару нових класів (інтерфейс Command, конкретні команди) між відправником та отримувачем, що збільшує загальну кодову базу та ускладнює початкове розуміння.
2.  **Ризик "Роздутої Команди":** Якщо логіка виконання не делегується належним чином Receiver (згідно з Information Expert), а залишається в самій команді, команда може порушити SRP і стати "God Object".
3.  **Споживання Ресурсів:** Реалізація історії для Undo/Redo (з використанням `Memento`) може споживати значну кількість оперативної пам'яті, оскільки необхідно зберігати копії попередніх станів об'єктів.
4.  **Необхідність Обробки Параметрів:** Оскільки метод `execute()` часто не приймає параметрів, усі необхідні дані мають бути передані та збережені в полях команди через конструктор, що збільшує накладні витрати на ініціалізацію.

---

## Документація Патерну Проектування: GoF Behavioral: Iterator | Cursor

### 1. Ім'я Патерну (Pattern Name)

**Iterator (Ітератор)**. Також відомий як **Cursor**.

Цей патерн належить до поведінкових патернів (Behavioral Patterns) GoF. Його призначення — визначити механізм обходу елементів колекції, не розкриваючи клієнту її внутрішнього представлення (наприклад, чи це список, стек, дерево або граф). Використання терміна "Ітератор" у спілкуванні негайно сигналізує про виділення логіки обходу в окремий об'єкт, забезпечуючи високу гнучкість та дотримання принципів інкапсуляції.

### 2. Проблема (Problem)

Проблема, яку вирішує патерн Ітератор, полягає у **високій зв'язності** між клієнтським кодом і внутрішньою структурою колекцій.

1.  **Розмивання відповідальності (SRP Violation):** Колекції можуть мати складну внутрішню структуру (наприклад, дерева або графи). Якщо вбудовувати алгоритми обходу (наприклад, пошук у глибину чи ширину) безпосередньо в клас колекції, це розмиває її первинну відповідальність — ефективне зберігання даних.
2.  **Складність обходу варіативних структур:** Для складних структур даних (наприклад, дерева) може знадобитися кілька різних алгоритмів обходу, і додавання нових алгоритмів призводить до роздуття основного класу колекції (порушуючи OCP та SRP).
3.  **Висока зв'язаність клієнта:** Клієнтський код, який повинен працювати з різними колекціями, змушений бути прив'язаним до конкретних класів колекцій та їхніх унікальних методів доступу.

### 3. Рішення (Solution)

Ключова ідея полягає у **виокремленні поведінки обходу** (алгоритму) у незалежний об'єкт — **Ітератор**.

Ітератор є окремим об'єктом, який інкапсулює деталі обходу (наприклад, поточну позицію), дозволяючи кільком ітераторам одночасно і незалежно обходити одну й ту саму колекцію. Усі ітератори мають реалізовувати єдиний інтерфейс (наприклад, `hasNext()`, `getNext()`), що робить клієнтський код сумісним з будь-яким типом колекції або алгоритмом обходу.

Сама колекція повинна надавати **фабричний метод** (`createIterator()`), який повертає об'єкт Ітератора, сумісний з її структурою. Таким чином, клієнт працює лише з інтерфейсами `Collection` та `Iterator`, не знаючи про конкретні класи, що забезпечує низьку зв'язаність (Low Coupling).

#### 3.1. UML Діаграма Класів (PlantUML)

Діаграма відображає основні ролі: `Component` (інтерфейс, який об'єднує Колекцію), `ConcreteCollection`, `Iterator` (інтерфейс обходу), `ConcreteIterator`.

```puml
@startuml
!theme mars

interface Iterator<T> {
    + hasNext(): boolean
    + next(): T
}

interface CustomCollection<T> {
    + createIterator(): Iterator<T>
}

class ConcreteCollection<T> implements CustomCollection<T> {
    - elements: List<T>
    + getElements(): List<T>
    --
    + createIterator(): Iterator<T> 
}

class ListIterator<T> implements Iterator<T> {
    - collection: ConcreteCollection<T>
    - currentIndex: int
    --
    + ListIterator(collection: ConcreteCollection<T>)
    + hasNext(): boolean
    + next(): T
}

' Зв'язки
CustomCollection <|-- ConcreteCollection
Iterator <|-- ListIterator

' Колекція агрегує елементи та створює Ітератор
ConcreteCollection "1" o-- "*" T : stores
ConcreteCollection ..> Iterator : creates (Factory Method)
ListIterator "1" *-- "1" ConcreteCollection : uses (reference to aggregate)

note right of ListIterator: Інкапсулює логіку обходу та стан (currentIndex)
note top of ConcreteCollection: Імплементує Factory Method для створення ітератора
@enduml
```

#### 3.2. Псевдокод (Pseudocode)

Псевдокод демонструє, як Колекція (як Творець) створює конкретний Ітератор, і як Клієнт взаємодіє виключно з інтерфейсом Ітератора:

```pseudocode
// 1. Інтерфейс Ітератора
interface ProfileIterator is
    method getNext(): Profile
    method hasMore(): bool

// 2. Конкретний Ітератор (наприклад, для обходу друзів у Facebook)
class FacebookIterator implements ProfileIterator is
    private field network: Facebook
    private field cache: array of Profile
    private field currentPosition: int = 0
    
    constructor FacebookIterator(network: Facebook) is
        this.network = network
        // Ініціалізація або ледаче завантаження кешу
        this.cache = network.fetchProfiles("friends")
    
    method getNext() is
        if hasMore() then
            result = this.cache[currentPosition]
            currentPosition++
            return result
        else
            throw NoSuchElementException
        
    method hasMore() is
        return currentPosition < cache.length

// 3. Інтерфейс Колекції (Соціальна Мережа)
interface SocialNetwork is
    method createFriendsIterator(profileId): ProfileIterator

// 4. Клієнтський код (Spammer/Сервіс)
class NotificationService is
    method send(iterator: ProfileIterator, message: string) is
        while (iterator.hasMore()) do
            profile = iterator.getNext()
            System.sendEmail(profile.getEmail(), message)
```

#### 3.3. Приклад Коду (Java Implementation)

```java
package domain.model;

import java.util.List;
import java.util.Optional;

// 1. Абстрактний Продукт / Data Carrier
public record Profile(String id, String email, String name) {}

// 2. Інтерфейс Ітератора (Iterator Interface)
public interface ProfileIterator {
    // + hasNext(): boolean (перевіряє, чи є ще елементи)
    boolean hasNext();

    // + next(): T (повертає наступний елемент)
    Optional<Profile> next(); 
}

// 3. Інтерфейс Колекції (Collection Interface)
// Відповідає за надання фабричного методу
public interface ProfileCollection {
    ProfileIterator createIterator();
    ProfileIterator createCoworkersIterator(); // Приклад варіативного обходу
}

// 4. Конкретний Ітератор
// Інкапсулює логіку обходу та поточний стан
class FriendsIterator implements ProfileIterator {
    // Використовуємо List<Profile> для спрощення, але це може бути 
    // посилання на складну структуру (наприклад, дерево)
    private final List<Profile> profiles;
    private int position = 0;

    // DIP: Ітератор отримує дані, з якими працює, але не знає, як вони зберігалися
    public FriendsIterator(List<Profile> profiles) {
        this.profiles = profiles;
    }

    @Override
    public boolean hasNext() {
        return position < profiles.size();
    }

    @Override
    public Optional<Profile> next() {
        if (hasNext()) {
            var profile = profiles.get(position);
            position++;
            return Optional.of(profile);
        }
        return Optional.empty(); // Використання Optional для безпеки
    }
}

// 5. Конкретна Колекція (SocialNetwork - Контекст)
public class FacebookSocialNetwork implements ProfileCollection {
    // Внутрішня, прихована структура даних (Intrinsic State)
    private final List<Profile> allUsers;

    public FacebookSocialNetwork(List<Profile> allUsers) {
        this.allUsers = allUsers;
    }

    // Фабричний метод, який створює конкретну реалізацію обходу
    @Override
    public ProfileIterator createIterator() {
        // Логіка, що визначає порядок обходу (наприклад, тільки активні друзі)
        var friends = allUsers.stream()
                .filter(p -> p.email().endsWith("@example.com")) // Приклад фільтрації
                .toList();
        
        // Повертаємо новий, ізольований екземпляр ітератора
        return new FriendsIterator(friends);
    }
    
    @Override
    public ProfileIterator createCoworkersIterator() {
        // Приклад іншого алгоритму обходу (OCP)
        var coworkers = allUsers.stream()
                .filter(p -> p.email().startsWith("dev")) 
                .toList();
        return new FriendsIterator(coworkers); 
    }
}

// 6. Клієнт (Client)
// Клієнт залежить тільки від інтерфейсу ProfileIterator
public class ClientService {
    // Ін'єкція залежності через інтерфейс (DIP/Low Coupling)
    public void sendNotifications(ProfileCollection network, String message) {
        // Клієнт не знає, чи працює він з List, Tree чи Graph.
        // Він працює лише з контрактом Iterator.
        var iterator = network.createIterator();
        
        while (iterator.hasNext()) {
            iterator.next().ifPresent(profile -> 
                System.out.printf("Sending to %s: %s%n", profile.email(), message)
            );
        }
    }
}
```

#### 3.4. Покрокова Інструкція (How to Implement)

Для успішного впровадження патерну Ітератор дотримуйтесь наступних архітектурних кроків:

1.  **Декларуйте Інтерфейс Ітератора (`Iterator`):** Створіть спільний інтерфейс обходу (наприклад, `ProfileIterator`), який повинен містити мінімальний набір методів, необхідних для обходу, як-от `hasNext()` та `next()`.
2.  **Декларуйте Інтерфейс Колекції (`Collection`):** Визначте інтерфейс колекції (наприклад, `ProfileCollection`), який оголошує **фабричний метод** (`createIterator()`). Цей метод повинен повертати об'єкт типу `Iterator`.
3.  **Імплементуйте Конкретні Ітератори:** Створіть класи, що реалізують `Iterator` (наприклад, `FriendsIterator`). Кожен такий клас інкапсулює специфічний алгоритм обходу та зберігає внутрішній стан обходу (наприклад, поточну позицію або кеш), незалежно від інших ітераторів.
4.  **Імплементуйте Конкретну Колекцію:** Клас колекції (наприклад, `FacebookSocialNetwork`) повинен реалізувати інтерфейс `Collection` та його фабричний метод `createIterator()`. У цьому методі створюється та повертається новий екземпляр конкретного ітератора, і йому, зазвичай, передається посилання на саму колекцію або на її внутрішні дані.
5.  **Забезпечте Взаємодію через Інтерфейси:** Переконайтеся, що клієнтський код (наприклад, `ClientService`) працює з колекцією та ітератором **виключно через їхні інтерфейси** (`ProfileCollection` та `ProfileIterator`). Це розриває пряму залежність від конкретних класів, підтримуючи DIP.
6.  **Замініть Логіку Обходу:** Знайдіть у клієнтському коді всі місця, де раніше використовувалися прямі цикли або логіка обходу, і замініть їх на використання отриманих об'єктів Ітератора.

### 4. Наслідки (Consequences)

#### Переваги (Pros)

1.  **Принцип Єдиної Відповідальності (SRP):** Логіка обходу повністю відокремлена від логіки зберігання даних у колекції, що робить обидва класи більш сфокусованими та керованими.
2.  **Принцип Відкритості/Закритості (OCP):** Можна додавати нові типи обходів (нові `ConcreteIterator`) або нові типи колекцій без необхідності зміни існуючого клієнтського коду, який працює з інтерфейсами.
3.  **Низька Зв'язаність (Low Coupling):** Клієнтський код не залежить від внутрішніх деталей реалізації колекції.
4.  **Паралельний Обхід:** Оскільки кожен об'єкт Ітератора містить власний стан обходу, одну і ту саму колекцію можна обходити паралельно або переривати обхід і продовжувати його пізніше.

#### Недоліки/Обмеження (Cons/Trade-offs)

1.  **Збільшення Складності Коду:** Для простих колекцій (наприклад, `List` або `Array`) впровадження окремих класів `Iterator` та `Collection` може бути надмірним (overkill), оскільки це збільшує загальну кількість класів.
2.  **Ефективність:** У деяких спеціалізованих випадках прямий доступ до елементів колекції може бути менш ефективним, ніж використання об'єкта Ітератора.
3.  **Створення артефактів:** Впровадження патерну вимагає введення нових класів та інтерфейсів, що ускладнює початкову структуру проєкту.

---

## Документація Патерну Проектування: GoF Behavioral: Mediator | Controller

### 1. Ім'я Патерну (Pattern Name)

**Mediator (Посередник)**. Також відомий як **Intermediary** або **Controller**.

Патерн Посередник є спільною мовою для опису механізму, що усуває прямі залежності між взаємодіючими об'єктами (Компонентами), змушуючи їх комунікувати лише через єдиний об'єкт-посередник. Це тактичне застосування принципу **Непрямого Спрямування (Indirection)** (GRASP), що робить архітектуру зрозумілою та гнучкою.

### 2. Проблема (Problem)

Типовою та повторюваною проблемою, яку вирішує патерн Mediator, є виникнення **Хаотичних Залежностей (High Coupling)** між багатьма Компонентами (об'єктами) системи.

**Суть проблеми:**
У складних підсистемах, таких як форми користувацького інтерфейсу, елементи часто повинні реагувати на дії один одного (наприклад, натискання кнопки "Submit" вимагає валідації всіх полів). Якщо ця логіка реалізована безпосередньо в коді Компонентів:

1.  **Низька Повторне Використання:** Клас стає жорстко пов'язаним (coupled) з десятками інших класів-колег. Наприклад, прапорець неможливо використати в іншій формі, оскільки він має пряму залежність від текстового поля в поточному діалозі.
2.  **Складність Обслуговування (Shotgun Surgery):** Зміни у взаємодії між двома Компонентами вимагають модифікації коду в обох класах та, можливо, у всіх інших, які їх використовують.
3.  **Порушення SRP та Low Cohesion:** Логіка, яка повинна стосуватися *координації*, розмазується по класах Компонентів, порушуючи принцип єдиної відповідальності (SRP) та знижуючи їхню згуртованість.

### 3. Рішення (Solution)

**Ключова ідея** полягає у винесенні складної мережі взаємозв'язків між об'єктами в окремий клас **Посередника (Mediator)**. Компоненти припиняють пряму комунікацію між собою і звертаються лише до Посередника.

**Механізм роботи:**

1.  **Компоненти** містять посилання на інтерфейс Посередника (через агрегацію).
2.  Коли в Компоненті відбувається важлива подія (наприклад, натискання кнопки), він викликає метод `notify(sender, event)` у свого Посередника. Компонент не знає, хто отримає цей запит і як він буде оброблений.
3.  **Посередник** отримує сповіщення, ідентифікує відправника та подію.
4.  **Посередник** виконує координаційну логіку, викликаючи відповідні методи інших Компонентів для забезпечення послідовності дій.

Таким чином, замість того, щоб мати хаотичні зв'язки "багато-до-багатьох" між Компонентами, вони отримують залежність лише "багато-до-одного" (до Посередника), забезпечуючи **Низьку Зв'язаність**. Посередник часто виступає в ролі **Чистої Вигадки (Pure Fabrication)**, створеної для архітектурного контролю.

#### 3.1. UML Діаграма Класів (PlantUML)

Діаграма відображає основні ролі патерну: `Mediator` (інтерфейс), `Component` (базовий клас, що містить посилання на Посередника) та їхні конкретні реалізації.

```plantuml
@startuml
!theme plain
title GoF: Mediator Pattern Structure

interface Mediator << (I,#CCCCFF) Mediator >> {
  + notify(sender: Component, event: String)
}

abstract class Component << (A,#LightBlue) Abstract >> {
  # mediator: Mediator
  + Component(mediator: Mediator)
}

class ConcreteMediator implements Mediator {
  - componentA: ConcreteComponentA
  - componentB: ConcreteComponentB
  + ConcreteMediator(a: ComponentA, b: ComponentB)
  + notify(sender: Component, event: String) : void
}

class ConcreteComponentA extends Component {
  + requestChange() : void
  + updateStatus(status: String) : void
}

class ConcreteComponentB extends Component {
  + doBusinessLogic() : void
}

' Relations
Mediator <|.. ConcreteMediator : << implements >>
Component <|-- ConcreteComponentA
Component <|-- ConcreteComponentB

' Aggregation in Mediator (it manages components)
ConcreteMediator "1" *-- "1" ConcreteComponentA : manages
ConcreteMediator "1" *-- "1" ConcreteComponentB : manages

' Dependency: Components rely on Mediator interface
Component -up-> Mediator : uses (DIP)

@enduml
```

#### 3.2. Псевдокод (Pseudocode)

Псевдокод ілюструє, як Конкретний Компонент (`ConcreteComponentA`) ініціює дію, а `ConcreteMediator` координує виконання бізнес-логіки в іншому Компоненті (`ConcreteComponentB`).

```pseudocode
// 1. Інтерфейс Посередника
interface Mediator is
    method notify(sender: Component, event: string)

// 2. Базовий Клас Компонента
abstract class Component is
    protected field mediator: Mediator
    constructor Component(mediator: Mediator) is
        this.mediator = mediator
    
// 3. Конкретний Посередник (Координатор)
class ConcreteMediator implements Mediator is
    private field componentA: ConcreteComponentA
    private field componentB: ConcreteComponentB

    constructor ConcreteMediator(componentA, componentB) is
        this.componentA = componentA
        this.componentB = componentB
        // Зв'язуємо компоненти з цим посередником
        componentA.mediator = this
        componentB.mediator = this
    
    method notify(sender: Component, event: string) is
        if (sender == componentA and event == "A_CHANGED") then
            // Компонент А змінився. Посередник делегує дію Компоненту B.
            // ComponentA не знає про існування ComponentB.
            componentB.doBusinessLogic() 
        else if (sender == componentB and event == "B_FINISHED") then
            // Компонент B завершив роботу. Посередник сповіщає А.
            componentA.updateStatus("Ready")

// 4. Компонент, що ініціює запит
class ConcreteComponentA extends Component is
    method requestChange() is
        // ... Логіка Компонента А ...
        mediator.notify(this, "A_CHANGED")

// 5. Компонент, що виконує логіку
class ConcreteComponentB extends Component is
    method doBusinessLogic() is
        // ... Складна бізнес-логіка ...
        mediator.notify(this, "B_FINISHED")
```

#### 3.3. Приклад Коду (Java Implementation)

```java
package com.architect.mediator.app;

import java.util.Objects;

// ===================== 1. Domain/Infrastructure Definitions =====================
/** Value Object для передачі стану між шарами. */
record StatusUpdate(String status) {}

/** Інтерфейс Посередника. */
interface AppMediator {
    void notify(AppElement sender, String event);
}

/** Базовий Клас для всіх Компонентів, що взаємодіють. (DIP) */
abstract class AppElement {
    protected final AppMediator mediator;

    protected AppElement(AppMediator mediator) {
        this.mediator = Objects.requireNonNull(mediator);
    }
}

// ===================== 2. Concrete Components (Colleagues) =====================
/**
 * Компонент-Ініціатор.
 * Не знає про існування SaveButton, тільки про Посередника.
 */
class DataInputForm extends AppElement {
    private String data = "initial";

    public DataInputForm(AppMediator mediator) {
        super(mediator);
    }

    public void changeData(String newData) {
        this.data = newData;
        System.out.println("Form: Data updated to " + newData);
        // Сповіщаємо Посередника про внутрішню подію
        mediator.notify(this, "DATA_UPDATED");
    }

    public String getData() {
        return data;
    }
}

/**
 * Компонент-Ресивер.
 * Змінює свій стан відповідно до вказівок Посередника.
 */
class SaveButton extends AppElement {
    private boolean enabled = false;

    public SaveButton(AppMediator mediator) {
        super(mediator);
    }

    public void enable() {
        if (!enabled) {
            enabled = true;
            System.out.println("Button: ENABLED. Ready to save.");
        }
    }

    public void disable() {
        if (enabled) {
            enabled = false;
            System.out.println("Button: DISABLED. Data is fresh.");
        }
    }
    
    public void click() {
        if (enabled) {
            mediator.notify(this, "BUTTON_CLICKED");
        } else {
            System.out.println("Button: Cannot click, disabled.");
        }
    }
}

// ===================== 3. Concrete Mediator =====================
/**
 * Конкретний Посередник (ApplicationWorkflow).
 * Централізує логіку взаємодії (Pure Fabrication).
 */
class ApplicationWorkflow implements AppMediator {
    private final DataInputForm dataInput;
    private final SaveButton saveButton;

    // Конструкторна ін'єкція компонентів, якими він керує.
    public ApplicationWorkflow(DataInputForm dataInput, SaveButton saveButton) {
        this.dataInput = dataInput;
        this.saveButton = saveButton;
    }

    // Метод координації
    @Override
    public void notify(AppElement sender, String event) {
        if (sender == dataInput && "DATA_UPDATED".equals(event)) {
            // Коли форма оновлюється, ми повинні активувати кнопку збереження.
            System.out.println("Mediator: Notifying button to enable due to data change.");
            saveButton.enable();
            
        } else if (sender == saveButton && "BUTTON_CLICKED".equals(event)) {
            // Коли кнопка натиснута, виконуємо транзакційну логіку (наприклад, DAO виклик)
            System.out.println("Mediator: Executing save operation for data: " + dataInput.getData());
            // І після успішного збереження вимикаємо кнопку
            saveButton.disable(); 
        }
    }
}

// ===================== 4. Client/Demonstration =====================
public class MediatorDemo {
    public static void main(String[] args) {
        // 1. Створюємо Компоненти (які матимуть посилання на Посередника)
        // Нам потрібно спочатку створити заглушку Посередника для циклічних залежностей
        AppMediator mediatorStub = null;
        DataInputForm dataInput = new DataInputForm(mediatorStub);
        SaveButton saveButton = new SaveButton(mediatorStub);
        
        // 2. Створюємо Конкретного Посередника та ін'єктуємо Компоненти
        AppMediator mediator = new ApplicationWorkflow(dataInput, saveButton);
        
        // Встановлюємо реальні посилання на Посередника в Компонентах
        // (Це місце, де Dependency Injection Framework виконає ін'єкцію)
        AppElement dataInputReal = new DataInputForm(mediator);
        AppElement saveButtonReal = new SaveButton(mediator);

        // --- Демонстрація ---
        
        // Клієнт взаємодіє з DataInputForm
        // 1. Зміна даних -> Mediator сповіщає кнопку -> Кнопка ENABLED
        ((DataInputForm) dataInputReal).changeData("New Value for Save");
        
        // 2. Натискання кнопки -> Mediator виконує логіку збереження -> Кнопка DISABLED
        ((SaveButton) saveButtonReal).click();
        
        // 3. Спроба натиснути вимкнену кнопку
        ((SaveButton) saveButtonReal).click(); 
    }
}
```

#### 3.4. Покрокова Інструкція (How to Implement)

Послідовні кроки для впровадження патерну Mediator:

1.  **Ідентифікація Компонентів:** Визначте класи (наприклад, елементи UI або бізнес-об'єкти), які мають бути незалежними один від одного. Вони виконуватимуть роль **Компонентів (Colleagues)**.
2.  **Створення Інтерфейсу Посередника:** Оголосіть інтерфейс `Mediator` з єдиним методом сповіщення, наприклад, `notify(sender: Component, event: String)`. Це забезпечує **DIP** та **Low Coupling**.
3.  **Створення Базового Компонента:** Створіть абстрактний клас `Component`, який містить захищене поле для зберігання посилання на `Mediator`. Забезпечте, що це посилання ін'єктується через конструктор.
4.  **Створення Конкретних Компонентів:** Наслідуйте конкретні класи Компонентів від `Component`. Змініть їхню внутрішню логіку таким чином, щоб замість прямого виклику методів "колег" вони викликали `mediator.notify(this, "EventName")`.
5.  **Створення Конкретного Посередника:** Реалізуйте `ConcreteMediator` (наприклад, `ApplicationWorkflow`). Він повинен зберігати посилання на всі Компоненти, якими керує.
6.  **Централізація Координації:** Впровадьте логіку координації всередині `ConcreteMediator.notify()`. Тут Посередник приймає рішення, які методи яких Компонентів слід викликати у відповідь на подію.
7.  **Ініціалізація Клієнтом:** Клієнтський код (або DI-контейнер) повинен створювати Компоненти, Посередника та встановлювати зв'язки (наприклад, передаючи Посередника в конструктори Компонентів).

### 4. Наслідки (Consequences)

#### Переваги (Pros)

1.  **Низька Зв'язаність (Low Coupling):** Патерн значно зменшує залежність Компонентів один від одного, замінюючи зв'язки "багато-до-багатьох" на залежність від єдиного Посередника. Це підвищує гнучкість системи.
2.  **Розділення Відповідальності (SRP):** Виділяє логіку координації в окремий клас, дозволяючи Компонентам зосередитися на своїй основній бізнес-логіці.
3.  **Open/Closed Principle (OCP):** Можна створювати нових Посередників для нових сценаріїв взаємодії, не змінюючи при цьому класи Компонентів, якщо їхні інтерфейси залишаються стабільними.
4.  **Повторне Використання:** Компоненти стають більш ізольованими, і їх легше переносити та використовувати в інших частинах програми.

#### Недоліки/Обмеження (Cons/Trade-offs)

1.  **Ризик "Бога-Об'єкта" (God Object):** З часом Посередник може стати занадто складним, взявши на себе надмірну кількість непов'язаних обов'язків, що перетворює його на God Object і ускладнює підтримку. Необхідно, щоб Посередник займався лише *координацією*.
2.  **Збільшення Складності:** Введення додаткового рівня абстракції (інтерфейс Посередника та конкретний клас) збільшує загальну кількість артефактів та ускладнює початкове розуміння структури.
3.  **Непрямий Зв'язок:** Додатковий шар виклику може ускладнити відстеження повного потоку виконання.
4.  **Відмінність від Observer:** Хоча Посередник і Observer часто використовуються разом (наприклад, Посередник як Publisher), слід пам'ятати, що Observer створює динамічні односторонні залежності, а Посередник централізує взаємодію для усунення взаємних залежностей.

---

## Документація Патерну Проектування: GoF Behavioral: Memento | Snapshot

### 1. Ім'я Патерну (Pattern Name)

**Memento (Знімок)**. Також відомий як **Snapshot**.

Цей патерн є поведінковим патерном проектування, що дозволяє зберегти та відновити попередній стан об'єкта без розкриття деталей його реалізації. У професійному спілкуванні термін "Memento" одразу сигналізує про реалізацію механізму історії (history) або відкочування (rollback), зазвичай у поєднанні з патерном Command (Команда).

### 2. Проблема (Problem)

**Проблема:** Як створити повний знімок (копію) внутрішнього стану об'єкта, включно з його приватними полями, таким чином, щоб цей знімок можна було використовувати для відновлення попереднього стану, але **не порушуючи при цьому інкапсуляцію** об'єкта.

Типові наслідки наївного підходу (зовнішнє копіювання стану):

1.  **Порушення інкапсуляції:** Якщо зовнішній об'єкт (наприклад, менеджер історії) намагається скопіювати стан, він мусить отримати доступ до приватних полів Originator'а, що порушує приховування інформації. Це робить Originator крихким: будь-яка зміна у внутрішній структурі (наприклад, додавання/видалення поля) вимагає зміни всього коду, відповідального за копіювання, що знаходиться за межами класу.
2.  **Залежність від деталей реалізації:** Класи, які зберігають історію (Caretakers), стають залежними від внутрішніх деталей Originator'а, що збільшує зв'язність (Coupling).
3.  **Небезпека маніпуляцій:** Якщо знімок стану (Snapshot) має публічні поля, будь-який об'єкт може змінити збережений стан, скомпрометувавши цілісність історії.

### 3. Рішення (Solution)

Ключова ідея патерну **Memento** полягає у **делегуванні** створення та відновлення знімка стану самому об'єкту-власнику (**Originator**), оскільки лише він має повний доступ до свого приватного стану.

**Основні Ролі:**

1.  **Originator (Творець/Ініціатор):** Об'єкт, стан якого потрібно зберегти. Originator створює Memento, передаючи йому свій внутрішній стан (метод `createMemento()`), і може відновлювати свій стан із Memento (метод `restore()`).
2.  **Memento (Знімок):** Об'єкт, який зберігає знімок стану Originator'а. Це **незмінний (immutable) Value Object**. Його вміст **недоступний** жодному об'єкту, крім Originator'а, що його створив.
3.  **Caretaker (Опікун/Зберігач):** Об'єкт, який відповідає за зберігання історії Memento (наприклад, стек для функціоналу "undo"). Caretaker працює з Memento лише через **обмежений інтерфейс** (наприклад, `SnapshotMetadata`), який розкриває лише метадані (час створення, назва операції), але не сам збережений стан. Це гарантує, що Caretaker не може маніпулювати внутрішнім станом.

#### 3.1. UML Діаграма Класів (PlantUML)

Діаграма демонструє, як Originator делегує Caretaker'у зберігання Memento (Знімка), який, у свою чергу, обмежений у доступі до внутрішнього стану завдяки використанню абстракції `SnapshotMetadata`.

```plantuml
@startuml
skinparam ClassAttributeIconSize 0

interface SnapshotMetadata <<Metadata>> {
  + getTimestamp(): Instant
  + getOperationName(): String
}

class Originator <<Entity>> {
  - content: String
  - cursorPosition: int
  --
  + createMemento(name: String): SnapshotMetadata
  + restore(memento: SnapshotMetadata): void
  + type(text: String): void
}

record TextEditorMemento implements SnapshotMetadata {
  - content: String {private access}
  - cursorPosition: int {private access}
  -- Memento internals --
  + getSavedContent(): String
  + getSavedCursorPosition(): int
}

class Caretaker <<Pure Fabrication>> {
  - history: Stack<SnapshotMetadata>
  --
  + addMemento(m: SnapshotMetadata): void
  + getLatestMemento(): Optional<SnapshotMetadata>
}

Originator -up-> TextEditorMemento : creates (save)
Originator .right.> TextEditorMemento : restores (uses internal getters)

Caretaker *-- "history" SnapshotMetadata : stores
TextEditorMemento .up.|> SnapshotMetadata

note right of TextEditorMemento
  //TextEditorMemento є незмінним (record)
  //і містить закритий стан Originator'а.
  //Originator має повний доступ до всіх полів.//
end note

note left of Caretaker
  //Caretaker (як зберігач) бачить лише 
  //SnapshotMetadata, не маючи можливості 
  //читати або змінювати приватний стан.//
end note

@enduml
```

#### 3.2. Псевдокод (Pseudocode)

На прикладі текстового редактора (Originator), який зберігає знімки у CommandHistory (Caretaker).

```pseudocode
// Клас Originator (Текстовий Редактор)
class TextEditor is
    private field content: String
    private field cursorPosition: Integer

    // 1. Originator створює Memento, передаючи йому свій стан.
    method createMemento(operationName: String): Memento is
        return new TextEditorMemento(this.content, this.cursorPosition, operationName)

    // 2. Originator відновлює стан з Memento.
    // Originator знімає обмеження доступу, які були накладені Caretaker'ом.
    method restore(m: Memento) is
        this.content = m.getSavedContent()
        this.cursorPosition = m.getSavedCursorPosition()

    // Бізнес-логіка, яка змінює стан
    method insert(text: String) is
        // ... зміна content та cursorPosition
    
// Клас Memento (Незмінний Знімок Стану)
record TextEditorMemento implements SnapshotMetadata is
    private field savedContent: String
    private field savedCursorPosition: Integer
    private field name: String
    private field timestamp: Instant // Метадані

    // Геттери, доступні лише Originator (якщо це внутрішній клас)
    method getSavedContent(): String
    method getSavedCursorPosition(): Integer
    
    // Інтерфейс SnapshotMetadata, доступний Caretaker (для метаданих)
    method getName(): String
    method getTimestamp(): Instant

// Клас Caretaker (Зберігач Історії/Команд)
class CommandHistory is
    private field history: Stack<SnapshotMetadata> // Зберігає лише через обмежений інтерфейс

    method save(editor: TextEditor, operationName: String) is
        // Caretaker просить Originator створити Memento
        memento = editor.createMemento(operationName)
        this.history.push(memento) // Зберігає Memento
        
    method undo(editor: TextEditor) is
        if history.isNotEmpty() then
            // Caretaker витягує знімок
            lastMemento = history.pop()
            
            // Caretaker делегує Originator відновлення (Originator знає
            //, як працювати з конкретним типом Memento)
            editor.restore(lastMemento)
```

#### 3.3. Приклад Коду (Java Implementation)

```java
import java.time.Instant;
import java.util.Stack;
import java.util.Optional;

// --- 1. Domain/SnapshotMetadata.java: Обмежений інтерфейс для Caretaker (DIP) ---
// Caretaker бачить Memento лише через цю абстракцію
public interface SnapshotMetadata {
    Instant getTimestamp();
    String getOperationName();
}

// --- 2. Domain/TextEditor.java: Originator (Ініціатор) ---
public class TextEditor {
    private String content;
    private int cursorPosition;

    public TextEditor(String content) {
        if (content == null) throw new IllegalArgumentException("Content cannot be null");
        this.content = content;
        this.cursorPosition = content.length();
    }

    // Бізнес-логіка (Originator's core responsibility)
    public void type(String text) {
        // У Rich Domain Model, логіка знаходиться тут (Information Expert)
        this.content = content.substring(0, cursorPosition) + text + content.substring(cursorPosition);
        this.cursorPosition += text.length();
    }

    // Створює Memento (зберігає стан)
    public TextEditorMemento createMemento(String operationName) {
        // Originator передає свій внутрішній стан Memento
        return new TextEditorMemento(this.content, this.cursorPosition, operationName);
    }

    // Відновлює стан з Memento
    public void restore(SnapshotMetadata memento) {
        // Originator мусить знати конкретний тип Memento для відновлення внутрішнього стану
        if (!(memento instanceof TextEditorMemento concreteMemento)) {
            throw new IllegalArgumentException("Invalid Memento type provided.");
        }
        
        // Відновлення внутрішнього стану
        this.content = concreteMemento.content();
        this.cursorPosition = concreteMemento.cursorPosition();
        System.out.printf("Restored: operation '%s' at %s%n", concreteMemento.operationName(), concreteMemento.getTimestamp());
    }

    public String getContent() {
        return this.content;
    }

    // TextEditorMemento: Незмінний Value Object (Snapshot)
    // Originator має доступ до його приватних полів, Caretaker — лише до SnapshotMetadata
    public record TextEditorMemento(
            String content, 
            int cursorPosition, 
            String operationName) implements SnapshotMetadata {
        
        // Перевизначення для забезпечення незмінності та валідації
        public TextEditorMemento {
             if (content == null) throw new IllegalArgumentException("Content cannot be null");
        }
        
        @Override
        public Instant getTimestamp() {
            return Instant.now();
        }

        @Override
        public String getOperationName() {
            return operationName;
        }
    }
}

// --- 3. Infrastructure/CommandHistory.java: Caretaker (Опікун) ---
// Pure Fabrication, що відповідає за зберігання (SRP)
public class CommandHistory {
    private final Stack<SnapshotMetadata> history = new Stack<>();

    public void addMemento(SnapshotMetadata memento) {
        this.history.push(memento);
        System.out.printf("Caretaker: Saved snapshot '%s'.%n", memento.getOperationName());
    }

    public Optional<SnapshotMetadata> getLatestMemento() {
        if (history.isEmpty()) {
            return Optional.empty();
        }
        // Caretaker повертає обмежений інтерфейс
        return Optional.of(history.pop());
    }
}

// --- 4. Application/Demo.java: Клієнтський код ---
class MementoDemo {
    public static void main(String[] args) {
        var editor = new TextEditor("Start of the file.");
        var history = new CommandHistory();

        // 1. Операція А: Вставка тексту
        history.addMemento(editor.createMemento("Initial Save"));
        
        editor.type(" Java 21"); 
        history.addMemento(editor.createMemento("Insert Java 21"));

        System.out.println("State 2: " + editor.getContent());

        // 2. Операція Б: Додавання тексту
        editor.type(" Architecture");
        
        System.out.println("State 3: " + editor.getContent());
        
        // 3. Відкочування до State 2
        System.out.println("\n--- Performing UNDO ---");
        history.getLatestMemento().ifPresent(editor::restore);
        System.out.println("Current State (Undo 1): " + editor.getContent()); 
        
        // 4. Відкочування до State 1 (Initial Save)
        System.out.println("\n--- Performing UNDO ---");
        history.getLatestMemento().ifPresent(editor::restore);
        System.out.println("Current State (Undo 2): " + editor.getContent()); 
    }
}
```

#### 3.4. Покрокова Інструкція (How to Implement)

Патерн Memento реалізується, щоб забезпечити ізоляцію об'єкта Originator від механізму зберігання його стану:

1.  **Визначте Originator:** Визначте клас, який потребує можливості збереження та відновлення свого стану (наприклад, `TextEditor`). Якщо клас залежить від інших об'єктів або є частиною складної ієрархії, він повинен самостійно керувати процесом копіювання своїх залежностей.
2.  **Створіть Інтерфейс Memento (SnapshotMetadata):** Створіть обмежений інтерфейс, який містить лише методи, доступні Caretaker'у (наприклад, `getTimestamp()`, `getOperationName()`). Це забезпечує принцип інкапсуляції та дотримання DIP.
3.  **Створіть Клас Memento:** Створіть конкретний клас або запис (`record`) Memento (наприклад, `TextEditorMemento`), який імплементує `SnapshotMetadata`. Цей клас повинен містити приватні поля, що відображають весь стан Originator'а. Переконайтеся, що Memento є незмінним (immutable).
4.  **Додайте методи в Originator:** Додайте метод `createMemento()`, який інстанціює Memento, передаючи йому поточний внутрішній стан Originator'а (Originator має повний доступ до свого стану, включно з приватним). Додайте метод `restore(SnapshotMetadata memento)`, який приймає обмежений інтерфейс, але внутрішньо має знати, як витягти (через явне приведення типу) необхідний стан для відновлення.
5.  **Створіть Caretaker:** Створіть клас Caretaker (наприклад, `CommandHistory`), який відповідає за зберігання Memento (часто у вигляді `Stack`). Caretaker повинен працювати з Memento виключно через обмежений інтерфейс `SnapshotMetadata`.
6.  **Налаштуйте клієнта:** Клієнтський код (наприклад, Command Layer) повинен ініціювати збереження стану, викликаючи `Originator.createMemento()` перед виконанням операції, а потім передавати отриманий Memento Caretaker'у для зберігання.


### 4. Наслідки (Consequences)

#### Переваги (Pros)

1.  **Захист Інкапсуляції (Encapsulation):** Memento дозволяє створювати знімки внутрішнього стану об'єкта, включно з приватними даними, не порушуючи принцип приховування інформації. Це гарантує, що клієнти (Caretakers) не можуть випадково або навмисно змінити внутрішній стан Originator'а.
2.  **Низька Зв'язаність (Low Coupling):** Caretaker залежить лише від абстракції Memento (метаданих), а не від конкретних класів Originator'а або його внутрішніх деталей, що підвищує гнучкість.
3.  **Підтримка Відкочування (Undo/Redo):** Патерн є найбільш популярним механізмом для реалізації оборотних операцій та підтримки історії, особливо у поєднанні з патерном Command.
4.  **Спрощення Originator:** Код Originator'а стає чистішим, оскільки Caretaker бере на себе відповідальність за підтримку історії та управління життєвим циклом Memento.

#### Недоліки/Обмеження (Cons/Trade-offs)

1.  **Високе Споживання Пам'яті (RAM Consumption):** Якщо Originator має великий або складний стан, часте створення та зберігання Memento (особливо для великої історії) може призвести до надмірного використання оперативної пам'яті.
2.  **Складність Обробки Складених Об'єктів:** Клонування складних об'єктів із циклічними посиланнями або посиланнями на зовнішні ресурси може бути дуже складним у реалізації Memento.
3.  **Додаткова Складність:** Введення трьох основних класів та, принаймні, одного інтерфейсу (Originator, Memento, Caretaker, SnapshotMetadata) збільшує загальну складність кодової бази, що може бути надмірним для простих об'єктів.
4.  **Управління Життєвим Циклом:** Caretaker повинен відстежувати життєвий цикл Originator'а, щоб своєчасно знищувати застарілі Memento, які більше не потрібні для відновлення.

---

## Документація Патерну Проектування: GoF Behavioral: Observer | Event-Subscriber | Listener

### 1. Ім'я Патерну (Pattern Name)

**Observer (Спостерігач)**. Також відомий як **Event-Subscriber**, **Listener**.

Патерн Спостерігач є поведінковим патерном GoF, який визначає механізм підписки, що дозволяє одному об'єкту (**Publisher/Subject**) автоматично сповіщати про зміни свого стану групу залежних об'єктів (**Subscribers/Observers**). Використання цього терміну як спільної мови (Speaking Code) дозволяє розробникам миттєво ідентифікувати динамічну, односторонню залежність між компонентами, де зміна в одному об'єкті викликає каскад реакцій в інших.

### 2. Проблема (Problem)

Типова проблема виникає, коли зміна стану в одному об'єкті (Видавці) вимагає зміни або виконання дій в інших об'єктах (Підписниках), але точний набір цих залежних класів **невідомий заздалегідь або змінюється динамічно під час виконання** (runtime).

Якщо Видавець (Publisher) має пряму залежність від конкретних класів Підписників, це призводить до:

1.  **Високої зв'язаності (High Coupling):** Видавець стає залежним від конкретних реалізацій усіх об'єктів, які він повинен сповіщати. Будь-яка зміна в інтерфейсі чи логіці одного з Підписників вимагає модифікації коду Видавця.
2.  **Порушення OCP (Open/Closed Principle):** Додавання нового типу Підписника змушує змінювати існуючий код Видавця, щоб додати логіку його сповіщення. Код стає крихким і закритим для розширення.
3.  **Неефективне сповіщення:** Якщо Видавець сповіщає всіх підряд (наприклад, розсилає повідомлення усім користувачам, а не лише зацікавленим), це призводить до марної трати ресурсів.

### 3. Рішення (Solution)

Ключова ідея полягає у **введенні механізму підписки/відписки**, який відокремлює Видавця від його Спостерігачів за допомогою абстракції (інтерфейсу).

Видавець (**Publisher**) підтримує список посилань на об'єкти, які імплементують спільний інтерфейс Спостерігача (**Subscriber Interface**). Коли відбувається подія (зміна стану), Видавець перебирає цей список і викликає у кожного Спостерігача метод сповіщення (`update`).

Це забезпечує:

*   **Низьку зв'язаність:** Видавець взаємодіє лише з інтерфейсом `Subscriber`, що дозволяє легко додавати нові конкретні класи `Subscriber` без зміни коду Видавця.
*   **Динамічне керування:** Підписники можуть приєднуватися або від'єднуватися від списку спостереження під час виконання (runtime).

#### 3.1. UML Діаграма Класів (PlantUML)

Діаграма відображає основні ролі: `StockPublisher` (Subject), `StockSubscriber` (Observer) та їхні конкретні реалізації, а також `StockChangeRecord` (подія/контекст), використовуючи композиційну агрегацію для списку підписників.

```puml
@startuml
skinparam style strictuml
hide empty members

title GoF: Observer Pattern (Stock Update)

interface StockPublisher {
    + subscribe(s: StockSubscriber)
    + unsubscribe(s: StockSubscriber)
    + notifySubscribers(event: StockChangeRecord)
}

interface StockSubscriber {
    + update(event: StockChangeRecord)
}

class Product << (R,orchid) Record >> {
    + sku: String
    + name: String
    + price: BigDecimal
}

class StockChangeRecord << (R,yellow) DTO >> {
    + product: Product
    + oldQuantity: int
    + newQuantity: int
}

class WarehouseStock implements StockPublisher {
    - stock: Map<String, Integer>
    - subscribers: List<StockSubscriber>
    + changeStock(sku: String, quantity: int)
    - createEvent(sku: String, old: int, new: int): StockChangeRecord
}

class EmailNotifier implements StockSubscriber {
    + update(event: StockChangeRecord)
}

class Logger implements StockSubscriber {
    + update(event: StockChangeRecord)
}

StockPublisher <|.. WarehouseStock : realizes
StockSubscriber <|.. EmailNotifier : realizes
StockSubscriber <|.. Logger : realizes

WarehouseStock "1" o--> "many" StockSubscriber : has subscribers
WarehouseStock ..> StockChangeRecord : creates
StockChangeRecord --> Product : contains
@enduml
```

#### 3.2. Псевдокод (Pseudocode)

Псевдокод для ключового методу `changeStock` у Видавці, який ініціює сповіщення.

```pseudocode
// Клас Publisher (WarehouseStock)
class WarehouseStock implements StockPublisher is
    private field subscribers: List<StockSubscriber>
    private field stock: Map<String, Integer>

    method changeStock(sku: String, newQuantity: int) is
        oldQuantity = stock.get(sku)
        stock.put(sku, newQuantity)

        // 1. Створення події (Memento/Context)
        event = new StockChangeRecord(product, oldQuantity, newQuantity)

        // 2. Сповіщення всіх підписників
        notifySubscribers(event)

    method notifySubscribers(event: StockChangeRecord) is
        foreach (subscriber in subscribers) do
            // Поліморфний виклик: Видавець не знає, що саме робить Підписник
            subscriber.update(event)
        end
end

// Клас Subscriber (EmailNotifier)
class EmailNotifier implements StockSubscriber is
    method update(event: StockChangeRecord) is
        if (event.newQuantity < 10 AND event.oldQuantity >= 10) then
            // Логіка, специфічна для цього підписника: надіслати email
            sendEmail("Stock alert: " + event.product.name + " is running low.")
        end
end
```

#### 3.3. Приклад Коду (Java Implementation)

```java
import java.math.BigDecimal;
import java.util.ArrayList;
import java.util.List;
import java.util.Map;
import java.util.Optional;
import java.util.concurrent.ConcurrentHashMap;

// --- 1. Domain/Value Objects (Immutable Records) ---

record Product(String sku, String name, BigDecimal price) {
    public Product {
        if (sku == null || sku.isBlank()) throw new IllegalArgumentException("SKU cannot be null or empty.");
    }
}

// Data Transfer Object (Event Context/Memento)
record StockChangeRecord(
    Product product,
    int oldQuantity,
    int newQuantity
) {}

// --- 2. Subscriber Interface (Observer) ---
interface StockSubscriber {
    void update(StockChangeRecord event);
}

// --- 3. Publisher Interface (Subject) ---
interface StockPublisher {
    void subscribe(StockSubscriber subscriber);
    void unsubscribe(StockSubscriber subscriber);
    void changeStock(String sku, int quantity);
}

// --- 4. Concrete Subscribers (Reactions to the Event) ---

class EmailNotifier implements StockSubscriber {
    @Override
    public void update(StockChangeRecord event) {
        if (event.newQuantity() < 5 && event.oldQuantity() >= 5) {
            System.out.println("EMAIL ALERT: Product '" + event.product().name() + 
                               "' stock critically low (" + event.newQuantity() + ").");
        }
    }
}

class Logger implements StockSubscriber {
    @Override
    public void update(StockChangeRecord event) {
        System.out.println("LOG: Stock changed for SKU " + event.product().sku() + 
                           " from " + event.oldQuantity() + " to " + event.newQuantity());
    }
}

// --- 5. Concrete Publisher (Subject/Originator) ---

class WarehouseStock implements StockPublisher {
    // Використовуємо ConcurrentHashMap, оскільки зміна запасів може відбуватися в багатопотоковому середовищі
    private final Map<String, Integer> stock;
    private final Map<String, Product> productCatalog;
    
    // Агрегація підписників (core of Observer Pattern)
    private final List<StockSubscriber> subscribers; 

    public WarehouseStock(Map<String, Product> catalog) {
        this.stock = new ConcurrentHashMap<>();
        this.productCatalog = catalog;
        this.subscribers = new ArrayList<>();
    }

    @Override
    public void subscribe(StockSubscriber subscriber) {
        if (subscriber != null) {
            this.subscribers.add(subscriber);
        }
    }

    @Override
    public void unsubscribe(StockSubscriber subscriber) {
        this.subscribers.remove(subscriber);
    }

    @Override
    public void changeStock(String sku, int newQuantity) {
        var productOpt = Optional.ofNullable(productCatalog.get(sku));
        
        if (productOpt.isEmpty()) {
            throw new DomainException("Product with SKU " + sku + " not found.");
        }
        
        // --- 1. Capture State Change ---
        var oldQuantity = stock.getOrDefault(sku, 0);
        stock.put(sku, newQuantity);
        
        var event = new StockChangeRecord(productOpt.get(), oldQuantity, newQuantity);
        
        // --- 2. Notify (Decoupled execution) ---
        notifySubscribers(event);
    }

    private void notifySubscribers(StockChangeRecord event) {
        // Видавець перебирає список і викликає поліморфний метод update()
        for (var subscriber : subscribers) {
            subscriber.update(event);
        }
    }
}

// --- Domain Utility / Exception ---
class DomainException extends RuntimeException {
    public DomainException(String message) {
        super(message);
    }
}

// --- Client / Application Example ---
class Application {
    public static void main(String[] args) {
        // Ініціалізація Каталогу
        var laptop = new Product("LAP001", "Laptop Pro 21", new BigDecimal("1500.00"));
        var mouse = new Product("MOU005", "Wireless Mouse", new BigDecimal("50.00"));
        Map<String, Product> catalog = Map.of(laptop.sku(), laptop, mouse.sku(), mouse);

        // Створення Publisher (WarehouseStock)
        var warehouse = new WarehouseStock(catalog);

        // Створення Subscribers
        StockSubscriber emailAlert = new EmailNotifier();
        StockSubscriber logger = new Logger();

        // Підписка
        warehouse.subscribe(emailAlert);
        warehouse.subscribe(logger);
        
        System.out.println("--- 1. Initial Stock Update ---");
        warehouse.changeStock(laptop.sku(), 20); // Not critically low
        
        System.out.println("\n--- 2. Low Stock Change ---");
        warehouse.changeStock(laptop.sku(), 4); // Triggers email alert
        
        System.out.println("\n--- 3. Unsubscribing Email Notifier ---");
        warehouse.unsubscribe(emailAlert);
        
        System.out.println("\n--- 4. Stock Change After Unsubscribe ---");
        warehouse.changeStock(laptop.sku(), 1); // Only Logger reacts
    }
}
/*
--- 1. Initial Stock Update ---
LOG: Stock changed for SKU LAP001 from 0 to 20

--- 2. Low Stock Change ---
LOG: Stock changed for SKU LAP001 from 20 to 4
EMAIL ALERT: Product 'Laptop Pro 21' stock critically low (4).

--- 3. Unsubscribing Email Notifier ---

--- 4. Stock Change After Unsubscribe ---
LOG: Stock changed for SKU LAP001 from 4 to 1
*/
```

#### 3.4. Покрокова Інструкція (How to Implement)

Створення патерну **Observer** є прямою імплементацією Принципу Відкритості/Закритості (OCP) та Принципу Інверсії Залежностей (DIP).

1.  **Визначте інтерфейс Спостерігача (Subscriber Interface):** Оголосіть інтерфейс (наприклад, `StockSubscriber`) з єдиним поліморфним методом сповіщення (`update`). Цей метод повинен приймати об'єкт-контекст (DTO/Record), що містить інформацію про подію (наприклад, `StockChangeRecord`).
2.  **Визначте інтерфейс Видавця (Subject Interface):** Створіть інтерфейс (наприклад, `StockPublisher`), який оголошує методи керування підписниками (`subscribe`, `unsubscribe`).
3.  **Створіть Конкретних Спостерігачів (Concrete Subscribers):** Реалізуйте класи (`EmailNotifier`, `Logger`), які імплементують інтерфейс Спостерігача. Вони інкапсулюють специфічну логіку реакції на подію.
4.  **Реалізуйте Конкретного Видавця (Concrete Publisher):** Клас (`WarehouseStock`) повинен імплементувати інтерфейс Видавця. Додайте приватне поле (колекцію, наприклад, `List<StockSubscriber>`) для зберігання посилань на об'єкти Спостерігачів.
5.  **Імплементуйте Механізм Підписки/Відписки:** Реалізуйте методи `subscribe` і `unsubscribe`, які додають/видаляють об'єкти з колекції.
6.  **Імплементуйте Метод Сповіщення (`notifySubscribers`):** У цьому методі Видавець повинен перебрати колекцію підписників і викликати метод `update()` для кожного з них.
7.  **Інтегруйте Сповіщення в Бізнес-логіку:** У методі, що змінює стан Видавця (наприклад, `changeStock`), захопіть необхідний контекст зміни (створіть `StockChangeRecord`) і викличте `notifySubscribers(event)`.
8.  **Клієнтська Конфігурація:** Клієнтський код (або IoC-контейнер) повинен створити екземпляри Видавця і Спостерігачів та викликати метод `subscribe` для встановлення динамічних зв'язків.

### 4. Наслідки (Consequences)

#### Переваги (Pros)

1.  **Дотримання OCP:** Можна додавати нові класи Спостерігачів без внесення змін у код Видавця, оскільки Видавець залежить лише від абстракції `StockSubscriber`.
2.  **Низька Зв'язаність (Low Coupling):** Зв'язок між Видавцем та Спостерігачами мінімальний, оскільки Видавець не знає про конкретні класи Підписників. Це підвищує модульність.
3.  **Динамічні Зв'язки:** Зв'язки між компонентами встановлюються та змінюються під час виконання (runtime), що дозволяє гнучко адаптувати поведінку системи.
4.  **Розділення Відповідальності (SRP):** Логіка, що генерує події (зміна стану), відділена від логіки реакції на ці події, яка інкапсульована у відповідних Спостерігачах.

#### Недоліки/Обмеження (Cons/Trade-offs)

1.  **Невизначений Порядок Сповіщення:** Підписники, як правило, сповіщаються у випадковому порядку (якщо не вжито додаткових заходів), що може бути проблемою для логіки, залежної від послідовності.
2.  **Ризик Видалення:** Видалення конкретного Спостерігача зі стеку може бути ускладненим.
3.  **Ризик "Роздутого Видавця":** Якщо Видавець починає передавати занадто багато даних у метод `update`, не всі з яких потрібні кожному Спостерігачу, це може порушити Принцип Сегрегації Інтерфейсу (ISP) та ускладнити інтерфейс.
4.  **Складність Ініціалізації:** Початкова конфігурація та створення стека Спостерігачів можуть здаватися громіздкими, особливо для простих задач.
5.  **Проблеми з GC:** Якщо Видавець зберігає посилання на Спостерігачів, це може запобігти збору сміття (Garbage Collection) для об'єктів Спостерігачів, якщо вони не будуть явно відписані.

---

## Документація Патерну Проектування: GoF Behavioral: State | Finite-State Machine

### 1. Ім'я Патерну (Pattern Name)

**State (Патерн Стан)**. Також відомий як **Finite-State Machine, FSM**.

Патерн Стан належить до поведінкових патернів (Behavioral Design Pattern) і дозволяє об'єкту змінювати свою поведінку, коли змінюється його внутрішній стан, так що для зовнішнього спостерігача здається, що об'єкт змінив свій клас. Використання назви "State" у професійному діалозі миттєво комунікує архітектурне рішення, засноване на поліморфній диспетчеризації поведінки, залежної від контексту.

### 2. Проблема (Problem)

Типова, повторювана проблема, яку вирішує патерн State, виникає, коли об'єкт має кінцеву кількість станів, і його поведінка суттєво відрізняється в кожному з них.

**Проблема:** Як керувати логікою, залежною від стану, та переходами між станами, уникаючи при цьому порушення **Принципу Відкритості/Закритості (OCP)**.

Якщо логіка, залежна від стану, розміщується безпосередньо у класі Контексту (наприклад, `Document` або `Order`), це призводить до:

1.  **Роздуття умовних операторів (Massive Conditionals):** Кожен метод, який має різну логіку для різних станів, перетворюється на величезний блок `switch` або `if/else`, що перевіряє значення внутрішнього поля стану.
2.  **Крихкість та Порушення OCP:** Будь-яке додавання нового стану або зміна правила переходу вимагає модифікації коду у *всіх* методах, що містять умовні оператори. Це ускладнює розширення системи та призводить до "розстрілу" коду (Shotgun Surgery), коли одну зміну потрібно вносити в десятках місць.
3.  **Низька згуртованість (Low Cohesion) та Порушення SRP:** Клас Контексту бере на себе надто багато обов'язків: керування основною бізнес-логікою, зберігання даних і, водночас, керування всіма можливими транзиціями станів, що призводить до "Божественного Об'єкта" (God Object).

### 3. Рішення (Solution)

Патерн Стан пропонує **виділити логіку, специфічну для кожного стану, в окремий поліморфний об'єкт**.

**Ключова ідея:** Контекст (наприклад, `DocumentContext`) містить посилання на об'єкт, що представляє його поточний стан (типу `DocumentState`), і делегує йому виконання всіх операцій, які залежать від стану. Замість того, щоб Контекст сам вирішував, яку логіку виконати, він просто викликає поліморфний метод стану.

*   **Перехід стану (Transition):** Перехід до іншого стану здійснюється заміною об'єкта `State` всередині Контексту. Ці переходи можуть бути ініційовані самими об'єктами `ConcreteState`, оскільки вони містять логіку, яка визначає, чи є перехід допустимим.

Це архітектурне рішення є прямою імплементацією **GRASP: Protected Variations** та **Polymorphism**, що дозволяє клієнтському коду (Контексту) працювати зі стабільним інтерфейсом, захищаючи його від частих змін у логіці станів.

#### 3.1. UML Діаграма Класів (PlantUML)

Діаграма відображає структуру патерну Стан, де Контекст делегує операції об'єкту, що імплементує інтерфейс `DocumentState`.

```plantuml
@startuml
!theme toy
skinparam classAttributeIconSize 0

interface DocumentState {
  + publish(document: DocumentContext) : void
  + review(document: DocumentContext) : void
}

class DocumentContext <<Context>> {
  - state: DocumentState
  - isAdmin: boolean
  
  + DocumentContext(isAdmin: boolean, content: String)
  + changeState(newState: DocumentState) : void
  + publish() : void
  + review() : void
  + isAdmin() : boolean
}

class DraftState <<Concrete State>> {
  + publish(document: DocumentContext) : void
  + review(document: DocumentContext) : void
}

class InModerationState <<Concrete State>> {
  + publish(document: DocumentContext) : void
  + review(document: DocumentContext) : void
}

class PublishedState <<Concrete State>> {
  + publish(document: DocumentContext) : void
  + review(document: DocumentContext) : void
}

DocumentContext "1" *-- "1" DocumentState : current State
' DIP: Context залежить від абстракції
DocumentState <|.. DraftState
DocumentState <|.. InModerationState
DocumentState <|.. PublishedState

' Асоціація (перехід) між станами
DraftState .> InModerationState : transition
InModerationState .> PublishedState : transition
InModerationState .> DraftState : transition (revert)
@enduml
```

#### 3.2. Псевдокод (Pseudocode)

Псевдокод демонструє делегування в Контексті та логіку переходу в Конкретному Стані.

```pseudocode
// 1. Інтерфейс Стан
interface DocumentState is
    method publish(document: DocumentContext)
    method review(document: DocumentContext)

// 2. Контекст (DocumentContext)
class DocumentContext is
    private field state: DocumentState
    private field isAdmin: boolean

    constructor DocumentContext(isAdmin, content) is
        this.isAdmin = isAdmin
        this.state = new DraftState()
        
    method changeState(newState: DocumentState) is
        // Логіка для Контексту: просто заміна об'єкта
        this.state = newState
        
    // Делегування: У Контексті немає умовних перевірок
    method publish() is
        this.state.publish(this)
        
// 3. Конкретний Стан (InModerationState)
class InModerationState implements DocumentState is
    method publish(document: DocumentContext) is
        // Логіка: Стан знає, як виконати операцію та змінити Контекст (якщо потрібно)
        if (document.isAdmin()) then
            // Ініціація переходу
            document.changeState(new PublishedState())
        else
            print("Access denied.")
```

#### 3.3. Приклад Коду (Java Implementation)

Контекст `DocumentContext` делегує виконання поліморфному об'єкту `DocumentState`.

```java
package com.architect.domain.document;

import java.util.Objects;

// 1. Інтерфейс Стан (State Interface)
// Всі операції, що залежать від стану, декларуються тут.
interface DocumentState {
    void publish(DocumentContext document);
    void review(DocumentContext document);
}

// 2. Контекст (Context)
// Втілює принцип Protected Variations: захищений від змін логіки станів.
final class DocumentContext {
    private DocumentState state;
    private final boolean isAdmin;
    private final String content;

    // DIP: Залежність від абстракції (DocumentState)
    public DocumentContext(boolean isAdmin, String content) {
        this.isAdmin = isAdmin;
        this.content = Objects.requireNonNull(content, "Content cannot be null");
        // Початковий стан ініціалізується (Creator, Pure Fabrication)
        this.state = new DraftState();
        System.out.println("Document initialized in DraftState.");
    }

    // Метод зміни стану (використовується об'єктами State)
    public void changeState(DocumentState newState) {
        System.out.printf("STATE TRANSITION: %s -> %s\n", 
                          this.state.getClass().getSimpleName(), 
                          newState.getClass().getSimpleName());
        this.state = newState;
    }
    
    // Публічний інтерфейс - делегує роботу поточному стану.
    public void publish() {
        state.publish(this);
    }

    public void review() {
        state.review(this);
    }

    // Геттер для логіки станів (Information Expert)
    public boolean isAdmin() {
        return isAdmin;
    }
    
    public DocumentState getCurrentState() {
        return state;
    }
}

// 3. Конкретні Стани (Concrete States)
// Кожен клас відповідає за свою вузьку логіку (SRP, High Cohesion)

final class DraftState implements DocumentState {
    @Override
    public void publish(DocumentContext document) {
        System.out.println("DraftState: Document submitted for moderation.");
        // Ініціація переходу
        document.changeState(new InModerationState());
    }

    @Override
    public void review(DocumentContext document) {
        // Логіка, специфічна для цього стану
        System.out.println("DraftState: Review is only available from Moderation. Current state remains.");
    }
}

final class InModerationState implements DocumentState {
    @Override
    public void publish(DocumentContext document) {
        // Логіка переходу з перевіркою ролі (Information Expert)
        if (document.isAdmin()) {
            System.out.println("InModerationState: Admin approval received. Publishing.");
            document.changeState(new PublishedState());
        } else {
            System.out.println("InModerationState: Publication requires administrator privileges.");
        }
    }

    @Override
    public void review(DocumentContext document) {
        // Логіка повернення в попередній стан
        System.out.println("InModerationState: Reverting to Draft for content fixes.");
        document.changeState(new DraftState());
    }
}

final class PublishedState implements DocumentState {
    @Override
    public void publish(DocumentContext document) {
        // Поведінка: ігноруємо, оскільки кінцевий стан
        System.out.println("PublishedState: Already published. No action taken.");
    }

    @Override
    public void review(DocumentContext document) {
        System.out.println("PublishedState: Cannot review public content.");
    }
}
```

#### 3.4. Покрокова Інструкція (How to Implement)

1.  **Визначте Контекст (Context):** Оберіть клас, що керуватиме станом (наприклад, `DocumentContext`). Він повинен мати поле `state` типу інтерфейсу `State`.
2.  **Оголосіть Інтерфейс Стан (State Interface):** Створіть інтерфейс (`DocumentState`), який декларує всі операції, поведінка яких залежить від стану (наприклад, `publish(Context)`, `review(Context)`).
3.  **Створіть Конкретні Стани (Concrete States):** Для кожного стану (наприклад, Draft, Moderation, Published) створіть клас, що імплементує інтерфейс `State`.
4.  **Винесіть Логіку:** Перемістіть логіку, специфічну для кожного стану (яка раніше була в блоках `if/switch`), до відповідних методів у класах `ConcreteState`.
5.  **Налаштуйте Зворотне Посилання (Context Access):** Кожен метод стану приймає об'єкт Контексту як аргумент. Це дозволяє логіці стану отримувати дані (наприклад, `isAdmin()` для перевірки прав) та викликати метод `context.changeState(newState)` для ініціації переходу.
6.  **Делегуйте в Контексті:** У класі Контексту всі публічні методи (наприклад, `publish()`) повинні просто делегувати виклик поточному об'єкту стану, без жодних умовних перевірок: `state.publish(this)`.
7.  **Ініціалізація:** На етапі ініціалізації Контексту призначте йому початковий конкретний стан (наприклад, `new DraftState()`).

### 4. Наслідки (Consequences)

#### Переваги (Pros)

1.  **Дотримання OCP (Open/Closed Principle):** Додавання нових станів (наприклад, `ArchivedState`) вимагає лише створення нового класу, без зміни коду Контексту або існуючих станів. Це забезпечує відкритість для розширення та закритість для модифікації.
2.  **Дотримання SRP:** Кожен клас Стан сфокусований виключно на логіці, специфічній для його стану, що підвищує згуртованість (High Cohesion) і полегшує розуміння.
3.  **Усунення умовних операторів:** Складні та громіздкі `switch` або `if/else` блоки усуваються, замінюючись чистими поліморфними викликами, що спрощує код.
4.  **Стійкість до змін (Protected Variations):** Контекст залежить від стабільного інтерфейсу `State`, захищаючи основну бізнес-логіку від частих змін у логіці керування станами.

#### Недоліки/Обмеження (Cons/Trade-offs)

1.  **Збільшення кількості класів:** Навіть для простої логіки патерн вимагає створення мінімум трьох класів (інтерфейс + два конкретні стани), що може здаватися надмірним (over-engineering) для невеликих, рідко змінюваних систем.
2.  **Складність переходу:** Класифікація переходів між станами виноситься в окремі класи, що може ускладнити відстеження логіки переходу (порівняно з єдиним централізованим `switch`).
3.  **Ризик Over-engineering:** Якщо патерн застосовується там, де логіка не змінюється часто, це призводить до зайвої роботи зі створення додаткових абстракцій.
4.  **Тимчасове збільшення зв'язності (State-to-State):** Об'єкти `ConcreteState` часто знають про інші `ConcreteState` для ініціації переходів, що створює зв'язок між ними, хоча це вважається допустимим для FSM.

---

## Документація Патерну Проектування: GoF Behavioral: Strategy | Policy

### 1. Ім'я Патерну (Pattern Name)

**Strategy (Стратегія)**. Також відомий як **Policy (Політика)**.

Патерн Стратегія — це поведінковий патерн GoF, який дозволяє визначити сімейство алгоритмів, помістити кожен з них в окремий клас та зробити їх об'єкти взаємозамінними. У професійному спілкуванні, посилання на "Стратегію" одразу вказує на механізм, де поведінка Контексту (Context) визначається об'єктом, що інкапсулює алгоритм.

### 2. Проблема (Problem)

**Типова проблема:** Як об'єкт повинен поводитися по-різному залежно від зовнішніх умов або необхідного алгоритму, не перетворюючись на "Об'єкт-Бог" (God Object)?

Ця проблема стає критичною, коли:
1. **Виникає "Роздутий Клас" та Порушення OCP:** Основний клас (Контекст), який потребує різних варіантів виконання певної операції (наприклад, розрахунок маршруту: дорогами, пішки, громадським транспортом), змушений містити масивні умовні оператори (`if/else` або `switch`), які перемикаються між цими алгоритмами.
2. **Висока Складність Супроводу:** Кожна зміна чи додавання нового алгоритму вимагає модифікації вже існуючого, часто величезного, класу. Це порушує **Принцип Відкритості/Закритості (OCP)** (відкритий для розширення, закритий для зміни) і підвищує ризик внесення помилок у робочий код.
3. **Низька Зв'язаність (High Coupling):** Клас напряму залежить від усіх конкретних реалізацій алгоритмів, що унеможливлює повторне використання та ускладнює ізоляцію змін.

### 3. Рішення (Solution)

Ключова ідея патерну Стратегія полягає у **витягуванні варіативної поведінки** з основного класу (Контексту) та інкапсуляції її в окремі, взаємозамінні класи — **Стратегії**.

1.  **Створення Інтерфейсу Стратегії:** Оголошується загальний інтерфейс (Strategy Interface), який є спільним для всіх конкретних алгоритмів. Цей інтерфейс декларує єдиний метод для запуску алгоритму.
2.  **Делегування Контексту:** Оригінальний клас (Контекст) зберігає посилання на об'єкт Стратегії через її інтерфейс і делегує виконання роботи цьому об'єкту, замість того, щоб виконувати її самостійно.
3.  **Вибір Клієнтом:** Клієнтський код (або інша фабрика) створює конкретний об'єкт Стратегії та передає його Контексту (через конструктор або сеттер), що дозволяє змінювати поведінку Контексту під час виконання (at runtime).

Таким чином, Контекст стає незалежним від конкретних реалізацій, задовольняючи **Принцип Інверсії Залежностей (DIP)** (залежність від абстракцій, а не від конкретних класів).

#### 3.1. UML Діаграма Класів (PlantUML)

Діаграма ілюструє застосування Стратегії для реалізації різних алгоритмів побудови маршруту.

```puml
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

' Зв'язки між рівнями
NavigatorContext *-- RoutingStrategy : << DIP: Composition >>
NavigatorContext ..> Route : returns
NavigatorContext ..> Location : uses
@enduml
```

#### 3.2. Псевдокод (Pseudocode)

Псевдокод демонструє, як Контекст (NavigatorContext) делегує виконання операції Strategy-об'єкту, який було йому надано:

```
// 1. Інтерфейс Стратегії
interface RoutingStrategy is
    method calculateRoute(start: Location, end: Location): Route

// 2. Конкретна Стратегія
class WalkingStrategy implements RoutingStrategy is
    method calculateRoute(start: Location, end: Location): Route is
        // Логіка для пішохідного маршруту: повільніше, коротша дистанція
        distance = calculate_distance_through_parks(start, end)
        time = calculate_time_by_speed(distance, 5.0) // 5 km/h
        return new Route(distance, time)

// 3. Контекст (Context)
class NavigatorContext is
    private field strategy: RoutingStrategy

    constructor NavigatorContext(strategy: RoutingStrategy) is
        this.strategy = strategy // Введення залежності (DIP)

    method setStrategy(strategy: RoutingStrategy) is
        this.strategy = strategy

    method executeRoutePlanning(start: Location, end: Location): Route is
        // Контекст делегує виконання
        return this.strategy.calculateRoute(start, end)
        
// Клієнтський код
method main() is
    startLocation = new Location(48.3, 31.2)
    endLocation = new Location(48.5, 31.4)

    // Створення Контексту з конкретною Стратегією
    roadPlanner = new NavigatorContext(new RoadStrategy()) 
    route1 = roadPlanner.executeRoutePlanning(startLocation, endLocation)
    
    // Зміна Стратегії під час виконання
    roadPlanner.setStrategy(new WalkingStrategy()) 
    route2 = roadPlanner.executeRoutePlanning(startLocation, endLocation)
```

#### 3.3. Приклад Коду (Java Implementation)

```java
package com.architect.domain.vo;

import java.time.Duration;

// Використовуємо Record для незмінного Value Object
public record Location(double latitude, double longitude) {}
```

```java
package com.architect.domain.vo;

import java.time.Duration;

// Використовуємо Record для незмінного Value Object, що є результатом роботи Стратегії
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
 * Інтерфейс Стратегії. Забезпечує поліморфну поведінку (GRASP: Polymorphism).
 * Це є стабільною абстракцією (GRASP: Protected Variations, SOLID: DIP).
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

// Конкретна Стратегія: Розрахунок маршруту для автомобілів
public class RoadStrategy implements RoutingStrategy {
    
    @Override
    public Route calculateRoute(Location start, Location end) {
        // Припущена складна бізнес-логіка розрахунку дорожнього маршруту (включаючи трафік, обмеження)
        final double distance = 15.5; // Довший маршрут, але, можливо, швидший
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

// Конкретна Стратегія: Розрахунок маршруту для пішоходів
public class WalkingStrategy implements RoutingStrategy {
    
    @Override
    public Route calculateRoute(Location start, Location end) {
        // Припущена логіка розрахунку пішохідного маршруту (враховує парки, прямі лінії)
        final double distance = 9.8; // Коротша дистанція
        // Швидкість 5 км/год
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
 * Контекст (Context) - клас, який використовує Стратегію.
 * Він залежить від абстракції (RoutingStrategy), дотримуючись DIP та OCP.
 */
public class NavigatorContext {
    
    private RoutingStrategy strategy;

    /**
     * Використовуємо конструкторну ін'єкцію (DIP) для встановлення Стратегії.
     */
    public NavigatorContext(RoutingStrategy strategy) {
        // Забезпечуємо агрегацію стратегії (GRASP: Creator)
        this.strategy = strategy;
    }

    // Метод для зміни стратегії під час виконання
    public void setStrategy(RoutingStrategy strategy) {
        this.strategy = strategy;
    }

    /**
     * Основний метод, який делегує роботу поточній Стратегії.
     * Контекст не містить логіки розрахунку, лише координацію.
     */
    public Route executeRoutePlanning(Location start, Location end) {
        // Делегування: Context делегує виконання Стратегії (GRASP: Information Expert)
        return this.strategy.calculateRoute(start, end);
    }

    public static void main(String[] args) {
        var start = new Location(48.3, 31.2);
        var end = new Location(48.5, 31.4);

        // 1. Створюємо Контекст з RoadStrategy
        var navigator = new NavigatorContext(new RoadStrategy());
        Route roadRoute = navigator.executeRoutePlanning(start, end);
        System.out.println("Final Road Route: " + roadRoute);

        // 2. Змінюємо Стратегію на WalkingStrategy (OCP: розширення без зміни контексту)
        navigator.setStrategy(new WalkingStrategy());
        Route walkingRoute = navigator.executeRoutePlanning(start, end);
        System.out.println("Final Walking Route: " + walkingRoute);
    }
}
```

#### 3.4. Покрокова Інструкція (How to Implement)

Створення патерну Strategy (наприклад, для умовного алгоритму `Algorithm`):

1. **Визначте інтерфейс Стратегії (`Strategy Interface`):** Створіть інтерфейс, який декларує єдиний метод (`execute()`), що є спільним для всіх варіацій алгоритму.
2. **Створіть Конкретні Стратегії (`Concrete Strategies`):** Імплементуйте окремі класи для кожної варіації алгоритму. Кожен клас повинен реалізовувати інтерфейс Стратегії.
3. **Визначте Клас Контексту (`Context Class`):** Створіть клас, який буде використовувати алгоритм. Цей клас повинен містити приватне поле, що посилається на інтерфейс Стратегії.
4. **Реалізуйте Ін'єкцію Залежності:** Забезпечте механізм передачі конкретної Стратегії в Контекст, бажано через **Конструкторну Ін'єкцію (DIP)**. Додайте публічний метод (`setStrategy`), щоб дозволити клієнту змінювати Стратегію під час виконання.
5. **Делегуйте Виконання:** Замініть будь-які умовні блоки (`if/switch`) в Контексті на виклик методу Стратегії (`this.strategy.execute()`). Контекст не повинен знати, яка саме Стратегія виконується.
6. **Клієнтський Код:** Клієнт повинен взяти на себе відповідальність за вибір потрібної Конкретної Стратегії та передачу її Контексту.


### 4. Наслідки (Consequences)

#### Переваги (Pros)

1.  **Дотримання OCP (Open/Closed Principle):** Додавання нових алгоритмів (нових Стратегій) не вимагає зміни коду Контексту, оскільки він працює з абстракцією.
2.  **Низька Зв'язаність (Low Coupling):** Контекст залежить лише від інтерфейсу Стратегії (абстракції), а не від багатьох конкретних класів алгоритмів.
3.  **Ізоляція Алгоритмів (SRP):** Складна логіка, дані та залежності кожного алгоритму ізольовані в окремих класах Стратегій, що підвищує їхню **Високу Згуртованість (High Cohesion)**.
4.  **Зміна Поведінки в Раймтаймі:** Надає можливість змінювати алгоритм, який використовується об'єктом, під час виконання, просто замінюючи об'єкт Стратегії.
5.  **Усунення Умовних Виразів:** Усуває великі блоки `if/else` або `switch` у Контексті, замінюючи їх поліморфними викликами.

#### Недоліки/Обмеження (Cons/Trade-offs)

1.  **Збільшення Складності:** Введення патерну вимагає створення додаткових класів та інтерфейсів (Стратегія + Конкретні Стратегії), що може бути надлишковим (*over-engineering*) для дуже простих алгоритмів, які рідко змінюються.
2.  **Відповідальність Клієнта за Вибір:** Клієнтський код (або Application Layer) повинен бути обізнаний про всі доступні Стратегії та знати, коли яку Стратегію слід застосувати, щоб зробити правильний вибір.
3.  **Витрати на Абстракцію:** Хоча вплив мінімальний у сучасних JVM, кожен виклик проходить через додатковий рівень непрямого зв'язку, що є компромісом на користь гнучкості.
4.  **Схожість з Command/State:** Структура патерну Стратегія схожа на патерни State та Bridge, що вимагає чіткого розуміння намірів, які стоять за архітектурним рішенням. На відміну від State, Стратегії зазвичай не знають одна про одну.

---

## Документація Патерну Проектування: GoF Behavioral: Template Method

### 1. Ім'я Патерну (Pattern Name)

**Template Method (Шаблонний Метод)**.

**Шаблонний Метод** — це породжувальний патерн, що визначає скелет алгоритму в суперкласі, дозволяючи субкласам змінювати певні кроки цього алгоритму, не змінюючи його загальної структури. Він також відомий як «Віртуальний Конструктор» (Virtual Constructor).

Використання терміну «Шаблонний Метод» у професійному спілкуванні миттєво комунікує про стратегію фіксації **незмінної послідовності дій (алгоритму)** та делегування **варіативної логіки (кроків)** підкласам. Це критично важливо для забезпечення **Принципу Відкритості/Закритості (OCP)** на рівні ієрархії класів,,.

### 2. Проблема (Problem)

Типова проблема, яку вирішує Шаблонний Метод, виникає, коли кілька класів мають **майже ідентичні алгоритми**, але з деякими незначними відмінностями в деталях виконання окремих кроків.

Наприклад, уявіть собі додаток для аналізу корпоративних документів. Логіка відкриття та читання файлів (PDF, DOC, CSV) є унікальною для кожного формату, але подальші кроки, такі як **обробка даних, аналіз та створення звітів**, є майже однаковими.

Якщо ми імплементуємо весь алгоритм у кожному підкласі, це призводить до,:
1.  **Дублювання коду (порушення DRY):** Ідентичний код (наприклад, логіка аналізу) повторюється у всіх класах (PDFParser, CSVParser, DOCParser),.
2.  **Крихкість системи (порушення OCP):** Будь-яка зміна в загальній логіці (наприклад, у способі аналізу) вимагатиме модифікації кожного з трьох класів, що збільшує ризик помилок,.
3.  **Залежність клієнтського коду:** Клієнтський код, який використовує ці класи, виявляється перевантаженим громіздкими умовними операторами (`if`/`else` або `switch`), які обирають правильний клас для обробки, що порушує принцип **Поліморфізму** та **OCP**,.

### 3. Рішення (Solution)

**Ключова ідея** Шаблонного Методу полягає у фіксації структури всього алгоритму в одному, незмінному методі (Шаблонному Методі), розташованому в **абстрактному суперкласі**,.

Алгоритм розбивається на серію кроків, які реалізуються як окремі методи. Ці кроки можуть бути трьох типів,:
1.  **Абстрактні кроки (Abstract steps):** Мусять бути реалізовані кожним підкласом (наприклад, `extractData()`).
2.  **Необов'язкові кроки (Optional steps):** Мають реалізацію за замовчуванням у суперкласі, але можуть бути перевизначені (наприклад, `filterData()`).
3.  **Гачки (Hooks):** Необов'язкові кроки з порожнім тілом, які підкласи можуть використовувати для розширення функціональності перед або після ключових кроків (наприклад, `beforeProcessing()`).

Шаблонний Метод (наприклад, `processDocument()`) є **фінальним** (`final`) у суперкласі, щоб запобігти його модифікації,. Таким чином, підкласи можуть змінювати лише деталі кроків, а не загальний потік виконання.

#### 3.1. UML Діаграма Класів (PlantUML)

Діаграма демонструє абстрактний клас `DocumentProcessor` (Абстрактний клас), що містить Шаблонний Метод `processDocument()` та конкретні підкласи, які реалізують абстрактні кроки (`extractRawData()`). Це забезпечує Open/Closed Principle (OCP), оскільки додавання нового формату (наприклад, DOC) не вимагає зміни існуючого `PDFProcessor`.

```puml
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

#### 3.2. Псевдокод (Pseudocode)

Псевдокод ілюструє структуру Шаблонного Методу, де загальна логіка інкапсульована і незмінна.

```pseudocode
abstract class DocumentProcessor is
    // Шаблонний Метод - фіксує послідовність, не може бути змінений підкласами.
    method processDocument(documentPath: string): List<string> is
        // 1. Гачок: виконання опціональної логіки перед початком.
        this.beforeProcessing() 

        // 2. Абстрактний крок: варіативна логіка, що залежить від типу документа.
        rawData = this.extractRawData(documentPath)
        
        // 3. Загальний крок: незмінна логіка, успадкована від суперкласу.
        analyzedData = this.analyzeData(rawData)
        
        // 4. Загальний крок: завершення.
        return this.generateReport(analyzedData)

    // Абстрактний крок: повинен бути реалізований підкласом.
    abstract method extractRawData(documentPath: string): List<string>

    // Загальний крок: імплементація за замовчуванням.
    method analyzeData(rawData: List<string>): List<string> is
        // Логіка аналізу, спільна для всіх документів
        return rawData.filter(item -> item.isRelevant())

    // Гачок: імплементація за замовчуванням порожня (може бути перевизначена).
    method beforeProcessing(): void is
        // Do nothing by default (Hook)
end class
```

#### 3.3. Приклад Коду (Java Implementation)

```java
package architecture.domain;

import java.util.List;
import java.util.stream.Collectors;

/**
 * Абстрактний клас, що визначає скелет алгоритму (Шаблонний Метод).
 * Реалізує Принцип Відкритості/Закритості (OCP) та DRY.
 */
public abstract class DocumentProcessor {

    // Шаблонний Метод. Фіксує незмінну послідовність кроків.
    // Обов'язково робимо його final, щоб запобігти зміні структури алгоритму.
    public final List<String> processDocument(String documentPath) {
        // Крок 1: Гачок (Hook)
        beforeProcessing();

        // Крок 2: Абстрактний, варіативний крок.
        var rawData = extractRawData(documentPath);

        // Крок 3: Загальний, незмінний крок.
        var analyzedData = analyzeData(rawData);

        // Крок 4: Фіналізація (може бути також абстрактним або гачком)
        return generateReport(analyzedData);
    }

    // -- Абстрактні кроки: мають бути реалізовані підкласами --

    /**
     * Варіативний крок: логіка, специфічна для формату файлу.
     * Повинен бути реалізований підкласами.
     */
    protected abstract List<String> extractRawData(String documentPath);

    // -- Загальні кроки: мають реалізацію за замовчуванням (DRY) --

    /**
     * Загальний крок: логіка аналізу, спільна для всіх форматів.
     * Винесено сюди для уникнення дублювання (DRY).
     */
    protected List<String> analyzeData(List<String> rawData) {
        System.out.println("Executing common analysis...");
        // Приклад: фільтрація нерелевантних записів
        return rawData.stream()
                .filter(s -> !s.contains("SKIP"))
                .collect(Collectors.toList());
    }

    // -- Гачки (Hooks): опціональні кроки --

    /**
     * Гачок: дозволяє підкласам додати логіку перед початком,
     * але не є обов'язковим для імплементації.
     */
    protected void beforeProcessing() {
        // Порожня імплементація за замовчуванням
        System.out.println("Starting document processing...");
    }

    protected List<String> generateReport(List<String> results) {
        System.out.printf("Report generated. Found %d relevant entries.%n", results.size());
        return results;
    }
}

// Конкретна реалізація для формату PDF
class PDFProcessor extends DocumentProcessor {
    @Override
    protected List<String> extractRawData(String documentPath) {
        System.out.println("Reading PDF-specific bytes from: " + documentPath);
        return List.of("PDF_Entry_1", "PDF_Entry_2", "SKIP_Entry_3");
    }

    // Перевизначення гачка для додаткового логування
    @Override
    protected void beforeProcessing() {
        super.beforeProcessing();
        System.out.println("Performing PDF format validation before extraction.");
    }
}

// Конкретна реалізація для формату CSV
class CSVProcessor extends DocumentProcessor {
    @Override
    protected List<String> extractRawData(String documentPath) {
        System.out.println("Parsing CSV delimited structure from: " + documentPath);
        return List.of("CSV_Record_A", "CSV_Record_B");
    }
    // analyzeData() та generateReport() успадковуються без змін (DRY)
}
```

#### 3.4. Покрокова Інструкція (How to Implement)

Для впровадження патерну Шаблонний Метод слід дотримуватись наступної послідовності кроків,:

1.  **Аналіз Алгоритму та Кроків:** Визначте алгоритм, який необхідно стандартизувати. Розділіть його на послідовні кроки, ідентифікуючи, які з них є **спільними (незмінними)** для всіх варіацій, а які — **унікальними (варіативними)**.
2.  **Створення Абстрактного Класу:** Створіть абстрактний базовий клас (`DocumentProcessor` або `GameAI`), який буде містити скелет алгоритму,.
3.  **Визначення Шаблонного Методу:** Створіть публічний фінальний метод (наприклад, `processDocument()`) у базовому класі. Цей метод повинен містити незмінну послідовність викликів методів-кроків,. Рекомендовано використовувати модифікатор `final`, щоб підкласи не могли змінити логіку управління.
4.  **Створення Абстрактних Кроків:** Для унікальних, варіативних кроків, які повинні бути реалізовані в кожному підкласі (наприклад, `extractRawData()`), оголосіть відповідні методи як **абстрактні** в базовому класі,.
5.  **Перенесення Спільного Коду (DRY):** Перенесіть весь дубльований код, який є спільним для всіх варіацій (наприклад, `analyzeData()`), у базовий клас, щоб підкласи могли його перевикористовувати,.
6.  **Впровадження Гачків (Hooks):** Оголосіть опціональні методи-гачки (наприклад, `beforeProcessing()`) з порожньою або базовою реалізацією, щоб підкласи могли їх перевизначити для додавання додаткової функціональності (наприклад, логування),.
7.  **Створення Конкретних Класів:** Створіть конкретні підкласи (наприклад, `PDFProcessor`), які успадковуються від базового абстрактного класу і надають конкретні реалізації для всіх абстрактних кроків,.

### 4. Наслідки (Consequences)

#### Переваги (Pros)

1. **Відповідність OCP:** Клієнтський код (та базовий клас) відкритий для розширення (додавання нових варіацій алгоритму через підкласи), але закритий для модифікації,,.
2. **Уникнення Дублювання (DRY):** Спільний код алгоритму консолідується в суперкласі, усуваючи дублювання логіки в підкласах,.
3. **Контроль структури:** Гарантується, що алгоритм завжди виконується у фіксованій, правильній послідовності, оскільки шаблонний метод є незмінним (`final`).
4. **Висока Згуртованість (High Cohesion):** Логіка, що стосується конкретного кроку (наприклад, парсинг CSV), залишається інкапсульованою у відповідному підкласі.

#### Недоліки/Обмеження (Cons/Trade-offs)

1. **Жорсткість Скелета:** Забезпечений скелет алгоритму є статичним (на рівні класів). Якщо клієнту потрібен інший порядок виконання кроків, патерн Шаблонний Метод не підходить. У такому випадку варто використовувати патерн **Strategy** (Стратегія), який дозволяє перемикати поведінку під час виконання (runtime),.
2. **Порушення LSP (Ризик):** Якщо підклас перевизначає необов'язковий крок (який має реалізацію за замовчуванням) таким чином, що це суперечить очікуванням клієнта або призводить до несподіваної поведінки, це може порушити Принцип Підстановки Лісков (LSP),.
3. **Складність при великій кількості кроків:** Якщо алгоритм має занадто багато кроків, Шаблонний Метод може стати важким для підтримки, оскільки всі ці кроки описуються в одному класі, що збільшує його розмір.
4. **Залежність від Успадкування:** Патерн базується на успадкуванні, що є менш гнучким механізмом порівняно з композицією, яку використовує, наприклад, патерн Strategy.

---

## Документація Патерну Проектування: GoF Behavioral: Visitor

### 1. Ім'я Патерну (Pattern Name)

**Visitor (Відвідувач)**.

Патерн Відвідувач є **поведінковим** патерном проектування, що дозволяє відокремити алгоритми (поведінку) від об'єктів (даних), над якими вони оперують. У професійному спілкуванні, посилання на "Відвідувача" одразу вказує на стратегію, спрямовану на додавання нової функціональності до існуючої ієрархії без її модифікації, що критично важливо для підтримки архітектурної стійкості та слідування **Принципу Відкритості/Закритості (OCP)**.

### 2. Проблема (Problem)

Типова проблема виникає, коли необхідно розширити функціональність складної структури об'єктів (наприклад, ієрархії `Composite` або доменних сутностей) новою операцією (наприклад, експортом у JSON, аудитом, розрахунком специфічних метрик), але:

1.  **Порушується SRP/High Cohesion:** Нова логіка (наприклад, експорт) не пов'язана з основною відповідальністю класу (наприклад, геодані, фінансові інваріанти), що призводить до "забруднення" доменної моделі інфраструктурними чи допоміжними деталями.
2.  **Порушується OCP:** Якщо додавання нової поведінки вимагає модифікації існуючих класів елементів, система стає крихкою. Якщо ж спробувати обійти це, розмістивши логіку в клієнтському коді, виникає потреба в масивних умовних конструкціях (`if/else` або `switch`) для перевірки типу кожного елемента.
3.  **Складнощі розширення:** З додаванням нових типів елементів (`Concrete Element`) або нових операцій (наприклад, експорт у YAML, експорт у PDF), код, що містить перевірки типів, доводиться постійно змінювати, що призводить до антипатерну "Shotgun Surgery".

Патерн **Visitor** вирішує, як додати нову, незалежну поведінку, не змінюючи класи елементів, таким чином, щоб задовольнити **SRP** (розділяючи обов'язки) та **OCP** (закритість до модифікації).

### 3. Рішення (Solution)

Ключова ідея патерну полягає у винесенні операції, що варіюється залежно від типу, в окремий об'єкт-Відвідувач, який виступає як **Чиста Вигадка (Pure Fabrication)**. Це досягається завдяки механізму **подвійної диспетчеризації (Double Dispatch)**.

1.  **Елементи** (`Element`) стають "приймаючими" об'єктами, які лише знають, як прийняти Відвідувача через метод `accept(Visitor v)`.
2.  **Відвідувач** (`Visitor`) є інкапсуляцією нової поведінки, що має спеціалізований метод `visit()` для кожного конкретного типу елемента.
3.  Усередині методу `accept(this)` елемент викликає відповідний метод Відвідувача, передаючи себе як аргумент (`v.visitConcreteElement(this)`). Це дозволяє елементу (який знає свій конкретний тип) повідомити Відвідувачу, яку саме версію логіки необхідно виконати.

Таким чином, патерн дозволяє додавати нові алгоритми (**OCP**), групуючи їх у новий клас `Visitor`.

#### 3.1. UML Діаграма Класів (PlantUML)

Діаграма відображає основні ролі: `Element` (компонент, який приймає), `Visitor` (інтерфейс нової операції) та `Concrete Visitor` (конкретний алгоритм).

```plantuml
@startuml
' Налаштування стилю для кращої читабельності
skinparam classAttributeIconSize 0
skinparam genericDisplay old

package Domain_Elements <<Rectangle>> {
    interface Element << Component >> {
        + accept(visitor: Visitor)
    }

    class ConcreteBook implements Element {
        - price: BigDecimal
        + calculateRevenue(): BigDecimal
        + accept(visitor: Visitor)
    }
    
    class ConcreteSubscription implements Element {
        - monthlyFee: BigDecimal
        + calculateRevenue(): BigDecimal
        + accept(visitor: Visitor)
    }

    ConcreteBook --|> Element
    ConcreteSubscription --|> Element
    
    note right of Element : Класи Домену (закриті для модифікації)
}

package Application_Algorithms <<Rectangle>> {
    interface Visitor << Abstract Operation >> {
        + visit(book: ConcreteBook)
        + visit(subscription: ConcreteSubscription)
    }

    class JsonExportVisitor implements Visitor {
        - output: String
        + visit(book: ConcreteBook)
        + visit(subscription: ConcreteSubscription)
        + getExportResult(): String
    }
    
    note left of JsonExportVisitor : Чиста Вигадка (Pure Fabrication)\nдля реалізації зовнішньої логіки (SRP)
}

' Зв'язки
Element .> Visitor : «посилається на» (для accept)
ConcreteBook ..> Visitor : «викликає» (Double Dispatch)
ConcreteSubscription ..> Visitor : «викликає» (Double Dispatch)
Client --> Element : Працює з колекцією Element
Client -> JsonExportVisitor : Створює та запускає
@enduml
```

#### 3.2. Псевдокод (Pseudocode)

Псевдокод ілюструє ключові ролі та процес подвійної диспетчеризації.

```pseudocode
// 1. Інтерфейс Visitor (визначає нову поведінку)
interface ProductVisitor is
    method visit(book: ConcreteBook)
    method visit(subscription: ConcreteSubscription)

// 2. Інтерфейс Element (визначає, що об'єкт може бути відвіданий)
interface ProductElement is
    method accept(visitor: ProductVisitor)

// 3. Реалізація Element
class ConcreteBook implements ProductElement is
    field title: String
    field price: BigDecimal

    method accept(visitor: ProductVisitor) is
        // Крок подвійної диспетчеризації
        visitor.visit(this)
    
// 4. Реалізація Concrete Visitor
class JsonExportVisitor implements ProductVisitor is
    field accumulator: String = ""

    method visit(book: ConcreteBook) is
        // Логіка, специфічна для Book
        this.accumulator += "{" + book.title + ", price: " + book.price + "}"

    method visit(subscription: ConcreteSubscription) is
        // Логіка, специфічна для Subscription
        this.accumulator += "{" + subscription.name + ", monthlyFee: " + subscription.monthlyFee + "}"

    method getExportResult(): String is
        return this.accumulator

// 5. Клієнтський код, який обходить структуру
class CatalogProcessor is
    field elements: List<ProductElement>

    method process(visitor: ProductVisitor) is
        foreach (element in this.elements) do
            // Клієнт не знає конкретного типу, лише викликає accept
            element.accept(visitor)
```

#### 3.3. Приклад Коду (Java Implementation)

```java
package com.architect.visitor;

import java.math.BigDecimal;
import java.util.UUID;
import java.util.List;
import java.util.ArrayList;
import java.util.stream.Collectors;

// =======================================================
// DOMAIN LAYER (ELEMENTS)
// =======================================================

/** Element Interface: Компонент, який приймає відвідувача. */
public interface ProductElement {
    void accept(ProductVisitor visitor);
}

/** Concrete Element A: Книга. */
public record Book(
        UUID id,
        String title,
        BigDecimal price) implements ProductElement {

    @Override
    public void accept(ProductVisitor visitor) {
        // Подвійна диспетчеризація: викликаємо метод, специфічний для Book.
        visitor.visit(this);
    }
}

/** Concrete Element B: Підписка. */
public record Subscription(
        UUID id,
        String name,
        int durationMonths,
        BigDecimal monthlyFee) implements ProductElement {

    // Приклад доменної логіки (Information Expert)
    public BigDecimal calculateTotal() {
        return monthlyFee.multiply(BigDecimal.valueOf(durationMonths));
    }

    @Override
    public void accept(ProductVisitor visitor) {
        // Подвійна диспетчеризація: викликаємо метод, специфічний для Subscription.
        visitor.visit(this);
    }
}

// =======================================================
// INFRASTRUCTURE LAYER (VISITORS - PURE FABRICATION)
// =======================================================

/** Visitor Interface: Визначає API для кожної конкретної сутності. */
public interface ProductVisitor {
    void visit(Book book);
    void visit(Subscription subscription);
}

/** Concrete Visitor X: Логіка експорту в JSON. */
public class JsonExportVisitor implements ProductVisitor {

    private final List<String> exportedData = new ArrayList<>();

    // Це Pure Fabrication: відповідальність за експорт, не пов'язана з доменом.
    @Override
    public void visit(Book book) {
        var json = String.format("{\"type\": \"Book\", \"title\": \"%s\", \"price\": %s}",
                book.title(), book.price());
        exportedData.add(json);
    }

    @Override
    public void visit(Subscription subscription) {
        var json = String.format("{\"type\": \"Subscription\", \"name\": \"%s\", \"total_revenue\": %s}",
                subscription.name(), subscription.calculateTotal());
        exportedData.add(json);
    }

    public String getJsonOutput() {
        return exportedData.stream()
                .collect(Collectors.joining(",\n", "[\n", "\n]"));
    }
}

/** Concrete Visitor Y: Логіка розрахунку загальної вартості (може бути фінансовим аудитом). */
public class PriceAuditVisitor implements ProductVisitor {
    private BigDecimal totalRevenue = BigDecimal.ZERO;

    @Override
    public void visit(Book book) {
        totalRevenue = totalRevenue.add(book.price());
    }

    @Override
    public void visit(Subscription subscription) {
        totalRevenue = totalRevenue.add(subscription.calculateTotal());
    }

    public BigDecimal getTotalRevenue() {
        return totalRevenue;
    }
}

// =======================================================
// APPLICATION LAYER (CLIENT)
// =======================================================

/** Клієнт: обробляє колекцію елементів за допомогою інжектованого Відвідувача. */
public class ApplicationClient {

    private final List<ProductElement> catalog;

    // Використовуємо Constructor Injection для передачі залежностей
    public ApplicationClient(List<ProductElement> catalog) {
        this.catalog = catalog;
    }

    public void runExport() {
        var exporter = new JsonExportVisitor();
        
        // Обхід колекції, делегування (Indirection)
        for (var product : catalog) {
            product.accept(exporter);
        }

        System.out.println("--- Export Results ---");
        System.out.println(exporter.getJsonOutput());
    }

    public void runAudit() {
        var auditor = new PriceAuditVisitor();
        for (var product : catalog) {
            product.accept(auditor);
        }
        System.out.println("\n--- Audit Results ---");
        System.out.println("Total Revenue: " + auditor.getTotalRevenue());
    }

    public static void main(String[] args) {
        var book = new Book(UUID.randomUUID(), "Refactoring Guru", new BigDecimal("79.90"));
        var subscription = new Subscription(UUID.randomUUID(), "Monthly VIP", 3, new BigDecimal("15.00"));

        var products = List.of(book, subscription);
        var client = new ApplicationClient(products);

        client.runExport();
        client.runAudit();
    }
}
```

#### 3.4. Покрокова Інструкція (How to Implement)

1.  **Визначте точку варіації (Елементи):** Ідентифікуйте існуючу ієрархію класів (наприклад, `Book`, `Subscription`), до якої необхідно додати нові, незалежні операції.
2.  **Оголосіть Інтерфейс Відвідувача (`ProductVisitor`):** Створіть інтерфейс, що оголошує перевантажений метод `visit()` для кожного конкретного класу елемента, який може бути "відвіданий" (наприклад, `visit(Book)`, `visit(Subscription)`).
3.  **Оголосіть Інтерфейс Елемента (`ProductElement`):** Створіть базовий інтерфейс для всіх елементів, додавши до нього єдиний публічний метод `void accept(ProductVisitor visitor)`.
4.  **Реалізуйте `accept()`:** У кожному конкретному класі елемента (наприклад, `Book`) реалізуйте метод `accept()`. Усередині цього методу викличте відповідний спеціалізований метод на об'єкті Відвідувача, передаючи себе (`this`) як аргумент (`visitor.visit(this)`) — це і є **Подвійна Диспетчеризація**.
5.  **Створіть Конкретного Відвідувача (`JsonExportVisitor`):** Імплементуйте `ProductVisitor` як **Чисту Вигадку (Pure Fabrication)**. Розмістіть у ньому нову логіку (експорт, аудит), забезпечуючи високу згуртованість цього класу.
6.  **Використовуйте Відвідувача:** У клієнтському коді (наприклад, `ApplicationClient`) створіть необхідного `Visitor` та обійдіть структуру елементів, викликаючи `element.accept(visitor)` для кожного об'єкта, уникаючи `instanceof` та явних перевірок типів.
7.  **Ізолюйте залежності:** Переконайтеся, що всі залежності (наприклад, від репозиторіїв або DataSource) для обробки, якщо вони потрібні Відвідувачу, вводяться через його конструктор (DIP), а не хардкодяться.

### 4. Наслідки (Consequences)

#### Переваги (Pros)

1. **Слідування OCP:** Додавання нової поведінки (нового `Visitor`) не вимагає зміни існуючих класів елементів (`Element`), що робить систему відкритою до розширення та закритою для модифікації.
2. **Слідування SRP/High Cohesion:** Відокремлює алгоритми від структури даних, зберігаючи фокуси відповідальності кожного класу. Доменні об'єкти залишаються чистими (Rich Domain Model), а `Visitor` інкапсулює допоміжну логіку.
3. **Гнучке управління поведінкою:** Дозволяє групувати пов'язані операції (наприклад, усі види експорту) в одному класі (`Visitor`), замість того, щоб розмазувати їх по всій ієрархії елементів.
4. **Ефективний обхід структур:** Ідеально підходить для рекурсивної роботи зі складними структурами, такими як `Composite` дерева, дозволяючи `Visitor` накопичувати проміжний стан.

#### Недоліки/Обмеження (Cons/Trade-offs)

1. **Порушення OCP для Відвідувачів:** Якщо до ієрархії додається новий *тип* елемента (`New Element`), необхідно змінити інтерфейс `Visitor` та оновити *всі* його існуючі реалізації. Це є головним недоліком патерну.
2. **Збільшення складності структури:** Введення двох додаткових ієрархій (`Element` та `Visitor`) збільшує загальну кількість класів, що може бути надмірним для простих додатків.
3. **Проблеми з інкапсуляцією:** `Visitor` часто потребує доступу до внутрішнього стану елементів. Якщо поля є приватними, це може вимагати компромісів (наприклад, надання геттерів або використання вкладених класів), що може послабити інкапсуляцію.
4. **Жорсткість ієрархії Елементів:** Після впровадження `accept()` додати або видалити елемент стає складно, оскільки це спричиняє ланцюгові зміни у всіх `Visitor`.

