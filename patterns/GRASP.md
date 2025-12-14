# GRASP

Розуміння **GRASP (General Responsibility Assignment Software Patterns/Principles)** є абсолютно необхідним для будь-якого розробника, який прагне створювати надійні та підтримувані об'єктно-орієнтовані системи. GRASP — це набір фундаментальних принципів, який допомагає визначити, як правильно розподіляти відповідальність між об'єктами, що співпрацюють.

Ці принципи є розумовим інструментарієм, який використовується для розробки об'єктно-орієнтованого програмного забезпечення, і вони, по суті, є наслідком трьох основних принципів ООП, формуючи основу для багатьох патернів GoF (Gang of Four).

Існує дев'ять фундаментальних патернів або принципів GRASP:

### Перелік патернів GRASP

| Принцип GRASP | Призначення та Суть |
| :--- | :--- |
| **1. Information Expert (Інформаційний Експерт)** | Призначає відповідальність тому класу, який володіє необхідною інформацією для її виконання. Це запобігає створенню анемічних доменних моделей і забезпечує дотримання принципу **Information Hiding**. |
| **2. Creator (Створювач)** | Визначає, який клас повинен бути відповідальним за створення нового об'єкта. Зазвичай це клас, який агрегує, містить, тісно використовує або має ініціалізуючу інформацію для створюваного об'єкта. |
| **3. Controller (Контролер)** | Призначає відповідальність за обробку системних подій (запитів від користувацького інтерфейсу або зовнішньої системи) класу, що представляє загальну систему або сценарій використання. Контролер повинен координувати діяльність, але делегувати фактичну роботу іншим об'єктам. |
| **4. Low Coupling (Низька Зв'язаність)** | Оціночний патерн, який прагне мінімізувати залежність одного елемента від інших. Низька зв'язаність підвищує повторне використання коду та знижує вплив змін в одному класі на інші. |
| **5. High Cohesion (Висока Згуртованість)** | Оціночний патерн, який прагне, щоб відповідальність елементів була сильно пов'язана та сфокусована на конкретній темі. Висока згуртованість робить об'єкти керованими та зрозумілими, підтримуючи низьку зв'язаність. |
| **6. Polymorphism (Поліморфізм)** | Відповідальність за варіації поведінки (дії) на основі типу об'єкта призначається саме цьому типу. Це дозволяє створювати гнучкі та розширювані компоненти, уникаючи явного розгалуження логіки (`if/else` або `switch`). |
| **7. Protected Variations (Захищені Варіації)** | Захищає елементи від передбачуваних змін в інших елементах (системах, підсистемах) шляхом створення стабільного інтерфейсу навколо точки нестабільності та використання поліморфізму. |
| **8. Pure Fabrication (Чиста Вигадка)** | Штучно створений клас, який не представляє концепцію доменну області, але вводиться для досягнення низької зв'язаності, високої згуртованості та повторного використання. Прикладами є `Service Layer` або класи для роботи з базами даних (наприклад, `Mapper` або `DAO`), коли вони містять алгоритми, не пов'язані з доменними даними. |
| **9. Indirection (Непряме Звернення)** | Підтримує низьку зв'язаність між двома елементами, призначаючи відповідальність за посередництво проміжному об'єкту. Це часто досягається через такі патерни, як `Adapter` або `Facade`. |

Особливо варті уваги:

*   **Information Expert:** Це принцип, який диктує використання **Rich Domain Model (Багатої Доменної Моделі)**, де бізнес-логіка, валідація та інваріанти інкапсулюються в самих об'єктах, а не розмазуються по сервісах (уникаючи **Anemic Domain Model**). Логіка повинна перебувати там, де знаходяться дані, які вона обробляє.
*   **Pure Fabrication:** Використовується, коли логіка (наприклад, персистентність або зовнішні API) не має сенсу бути частиною доменного об'єкта (наприклад, клас `Shape` не повинен містити метод `saveToDatabase()`, щоб зберегти свою високу згуртованість). Це дозволяє уникнути порушення принципу єдиної відповідальності (SRP), оскільки клас, наприклад, `DBStore` (Pure Fabrication), буде високо згуртованим і відповідатиме лише за роботу з базою даних.

---

## Документація Патерну Проектування: GRASP: Information Expert

### 1. Ім'я Патерну (Pattern Name)

**Information Expert (Інформаційний Експерт)**.

Цей патерн є одним із дев'яти фундаментальних принципів **GRASP (General Responsibility Assignment Software Patterns)**, розроблених для керівництва у призначенні обов'язків об'єктам. Він відіграє критичну роль у професійному спілкуванні, дозволяючи архітекторам та розробникам посилатися на чітко визначений стандарт, що забезпечує узгодженість у декомпозиції системи. Використання патернів як спільних термінів значно полегшує читання та розуміння архітектури кодової бази, скорочуючи необхідність детального опису намірів автора.

### 2. Проблема (Problem)

Типова, повторювана проблема, яку вирішує цей патерн: **Як визначити основний принцип для призначення обов'язків (логіки, обчислень, правил валідації) об'єктам у системі?**.

Якщо логіка, що оперує даними, розміщена в зовнішньому класі (наприклад, у Service Layer), а не в об'єкті, який ці дані містить, виникають такі критичні архітектурні дефекти:

1. **Анемічна Доменна Модель (Anemic Domain Model):** Сутності перетворюються на прості структури даних (DTO/Entity) без поведінки, а вся бізнес-логіка зосереджується в Service Layer. Це порушує визначення об'єкта як сутності зі станом та поведінкою.
2. **Висока Зв'язаність (High Coupling) та Низька Згуртованість (Low Cohesion):** Зовнішній клас змушений отримувати доступ до внутрішнього стану об'єктів (часто через публічні гетери) для обробки даних, порушуючи інкапсуляцію. Це призводить до того, що класи мають непов'язані обов'язки.
3. **Порушення Принципу Єдиної Відповідальності (SRP):** Сервіси роздуваються ("Service bloat") і беруть на себе обов'язки, які повинні виконувати самі доменні об'єкти.

Для підтримки здоров'я Enterprise-системи, критично важливо, щоб логіка оброблялася там, де знаходяться дані, які вона використовує.

### 3. Рішення (Solution)

**Ключова ідея:** Призначайте обов'язок тому класу, який володіє необхідною інформацією для його виконання.

Це означає, що **бізнес-логіка** (наприклад, розрахунок загальної вартості, зміна статусу, застосування знижки, валідація) повинна бути інкапсульована в об'єкті, який зберігає дані, необхідні для цієї операції.

Таким чином, патерн Інформаційний Експерт сприяє створенню **Багатої Доменної Моделі** (Rich Domain Model) і забезпечує дотримання принципу **Tell, Don't Ask (TDA)**. Замість того, щоб зовнішній контролер "запитував" дані для обробки, він "каже" об'єкту-Експерту виконати дію.

Наприклад, якщо нам потрібно розрахувати загальну суму замовлення, об'єкт `Order` (який містить список `LineItem` та знає правила агрегації) є Експертом щодо цього обов'язку. Своєю чергою, `LineItem` є Експертом для розрахунку власної підсуми (ціна × кількість), оскільки він володіє цією інформацією.

#### 3.1. UML Діаграма Класів (PlantUML)

Діаграма демонструє, як обов'язок розрахунку загальної суми делегується від агрегату `Order` (Експерта) до його складових частин `LineItem` (суб-Експертів), що є основою Rich Domain Model.

```puml
@startuml
skinparam ClassAttributeIconSize 0

package "ua.architect.domain" {

    abstract class ValueObject <<(V, #00FF00) Value Object>>

    record Money extends ValueObject {
        - amount: BigDecimal
    }

    class Product <<Entity>> {
        - name: String
        - price: Money
    }

    class LineItem <<Entity>> {
        - product: Product
        - quantity: int
        -- Methods --
        + getSubtotal(): Money <<Information Expert>>
    }

    class Order <<Aggregate Root>> {
        - items: List<LineItem>
        - status: OrderStatus
        -- Methods --
        + calculateTotal(): Money <<Information Expert>>
        + markAsPaid(): void
    }
}

package "ua.architect.application" {
    class OrderService <<(S, #CCCCFF) Service Layer>> {
        + finalizeOrderTotal(orderId: String): Money
    }
}

package "ua.architect.infrastructure" {
    interface OrderRepository <<(R, #FFCC99) Repository>>
}

OrderService --> Order : delegates business flow
OrderService ..> OrderRepository : uses persistence

Order "1" *-- "many" LineItem : composition
LineItem --> Product : association

Order -> LineItem : calls getSubtotal()

note top of Order::calculateTotal
  Order is the primary Expert for the total sum
  (Aggregates all LineItem data).
end note

note right of LineItem::getSubtotal
  LineItem is the Expert for its subtotal
  (holds Price and Quantity).
end note
@enduml
```

#### 3.2. Псевдокод (Pseudocode)

Псевдокод ілюструє делегування обов'язку, де логіка розрахунку знаходиться безпосередньо в об'єктах, які володіють даними (`items`, `quantity`, `price`).

```pseudocode
// LineItem (суб-Експерт) знає, як розрахувати свою підсуму.
CLASS LineItem:
    FIELD product: Product
    FIELD quantity: Integer

    METHOD getSubtotal(): Money
        // Використовує локальні дані (product.price та quantity)
        RETURN product.price * self.quantity 

// Order (головний Експерт) агрегує результати.
CLASS Order:
    FIELD items: List<LineItem>
    
    METHOD calculateTotal(): Money
        VAR total = new Money(0)
        FOR item IN self.items:
            total = total + item.getSubtotal() // Делегування (Tell, Don't Ask)
        RETURN total

// Service Layer (Контролер) лише оркеструє процес, але не виконує розрахунок.
CLASS OrderService:
    METHOD finalizeOrder(orderId): Money
        VAR order = repository.findById(orderId)
        order.markAsProcessing()
        VAR total = order.calculateTotal() // Виклик Експерта
        RETURN total
```

#### 3.3. Приклад Коду (Java Implementation)

```java
package ua.architect.domain;

import java.math.BigDecimal;
import java.util.Collections;
import java.util.List;
import java.util.Optional;

// Value Object: Грошова сума (незмінний)
record Money(BigDecimal amount) {
    public Money {
        // Валідація інваріанта
        if (amount == null || amount.compareTo(BigDecimal.ZERO) < 0) {
            throw new IllegalArgumentException("Money amount cannot be null or negative.");
        }
    }

    public Money add(Money other) {
        return new Money(this.amount.add(other.amount()));
    }

    // Логіка, необхідна для розрахунку
    public Money multiply(int factor) {
        return new Money(this.amount.multiply(BigDecimal.valueOf(factor)));
    }
}

// Domain Entity / Value Object: Товар
record Product(String name, Money price) {}

/**
 * LineItem: Інформаційний Експерт для розрахунку підсумку своєї позиції.
 * Бізнес-логіка (розрахунок та валідація кількості) знаходиться тут.
 */
class LineItem {
    private final Product product;
    private final int quantity;

    public LineItem(Product product, int quantity) {
        // Валідація кількості - інваріант експерта
        if (quantity <= 0) {
            throw new IllegalArgumentException("Quantity must be positive.");
        }
        this.product = product;
        this.quantity = quantity;
    }

    // Information Expert: Логіка використовує локальні дані (ціна продукту та кількість)
    public Money getSubtotal() {
        return product.price().multiply(this.quantity);
    }
    
    // ... геттери ...
}

/**
 * Order: Агрегатний Корінь та Інформаційний Експерт для загального розрахунку замовлення.
 */
class Order {
    private final List<LineItem> items;
    private OrderStatus status;

    public Order(List<LineItem> items) {
        if (items == null || items.isEmpty()) {
            throw new IllegalArgumentException("Order must contain items.");
        }
        this.items = Collections.unmodifiableList(items);
        this.status = OrderStatus.NEW;
    }

    // Information Expert: Викликає суб-Експертів для агрегації результатів.
    public Money calculateTotal() {
        var total = new Money(BigDecimal.ZERO);
        for (var item : items) {
            // Tell, Don't Ask: Делегуємо розрахунок LineItem
            total = total.add(item.getSubtotal()); 
        }
        return total;
    }

    // Business Logic Method: Логіка переходу станів (Expert)
    public void markAsPaid() {
        if (this.status != OrderStatus.NEW) {
            throw new IllegalStateException("Cannot mark a non-NEW order as paid.");
        }
        this.status = OrderStatus.PAID;
    }
    
    // ... геттери ...
}

// --- Application Layer (Pure Fabrication / Controller) ---

// Мінімальний інтерфейс репозиторію для DIP
interface OrderRepository {
    Optional<Order> findById(String id);
    void save(Order order);
}

// Service Layer: Координатор, транзакційний кордон. 
class OrderService {
    // DIP: Ін'єкція залежності через конструктор (Low Coupling)
    private final OrderRepository repository;

    public OrderService(OrderRepository repository) { // Constructor Injection
        this.repository = repository;
    }

    public Money finalizeOrderTotal(String orderId) {
        // 1. Оркестрація: Отримання Експерта (Order)
        var order = repository.findById(orderId).orElseThrow(
            () -> new RuntimeException("Order not found: " + orderId)
        );

        // 2. Делегація: Викликаємо бізнес-правила на Експерті
        var total = order.calculateTotal(); 
        order.markAsPaid();
        
        // 3. Збереження стану через Pure Fabrication (Repository)
        repository.save(order);

        return total;
    }
}
```

#### 3.4. Покрокова Інструкція (How to Implement)

1. **Визначення Обов'язку та Даних:** Ідентифікуйте конкретний обов'язок (наприклад, розрахунок підсумку, зміна статусу, валідація) та дані (поля), необхідні для його виконання.
2. **Вибір Класу-Експерта:** Призначте обов'язок тому класу, який містить найбільшу кількість цих даних (Інформаційний Експерт). Наприклад, логіка, що оперує полем `quantity`, повинна бути в класі, що містить `quantity` (`LineItem` чи `Order`).
3. **Інкапсуляція Бізнес-Логіки:** Перемістіть усю core-бізнес-логіку, валідацію та інваріанти безпосередньо в клас-Експерт. Переконайтеся, що об'єкт інкапсулює як стан, так і поведінку (Rich Domain Model).
4. **Декомпозиція та Делегування:** Якщо основний Експерт (`Order`) потребує інформації або обчислень від своїх агрегованих чи асоційованих об'єктів (`LineItem`), він повинен делегувати їм виконання їхніх локальних обов'язків (виклик `item.getSubtotal()`), а не витягувати дані для обробки самостійно.
5. **Забезпечення TDA:** Для взаємодії зовнішніх шарів (Service Layer) з доменом використовуйте принцип **Tell, Don't Ask**. Зовнішній шар повинен викликати дієслово (`order.markAsPaid()`) на Експерті, а не запитувати дані для подальшої обробки (`order.getStatus()`, `if/else`, `order.setStatus()`).
6. **Ізоляція Інфраструктури:** Обов'язки, які не мають прямого відношення до домену (наприклад, робота з БД, логування, аудит), повинні бути винесені в класи **Чистої Вигадки (Pure Fabrication)**, такі як Репозиторії або Сервіси, щоб зберегти високу згуртованість Експерта.

### 4. Наслідки (Consequences)

#### Переваги (Pros)

1. **Висока Згуртованість (High Cohesion):** Логіка та дані знаходяться в одному класі, що робить об'єкти сфокусованими та спрощує їх розуміння.
2. **Низька Зв'язаність (Low Coupling):** Зменшується залежність інших класів (наприклад, Service Layer) від внутрішньої структури доменних об'єктів, оскільки вони викликають лише публічні методи.
3. **Слідування SRP/TDA:** Доменний об'єкт відповідає за логіку, пов'язану лише з його даними, запобігаючи "Сервісному Блоху".
4. **Ефективне використання ООП:** Підтримує Rich Domain Model, дозволяючи використовувати успадкування, поліморфізм та шаблони GoF для розширення системи.

#### Недоліки/Обмеження (Cons/Trade-offs)

1. **Ризик "God Object":** Якщо розробник неправильно застосовує делегування, один об'єкт може стати Експертом щодо занадто великої кількості непов'язаних обов'язків, порушуючи SRP.
2. **Початкова складність проектування:** Вимагає більшого часу та зусиль на початковому етапі для правильної декомпозиції та визначення інваріантів, порівняно з простим Transaction Script.
3. **Складнощі ORM-інтеграції:** Історично склалося, що фреймворки ORM (Data Mapper) часто надають кращу нативну підтримку для Anemic Domain Model, що може вимагати додаткових маперів або конфігурації для роботи з Rich Domain Model.
4. **Складність серіалізації:** Об'єкти з вбудованою поведінкою складніше серіалізувати, якщо їх потрібно передавати через мережу (наприклад, REST DTO), що може вимагати додаткового шару конверсії (Entity -> DTO).

---

## Документація Патерну Проектування: GRASP: Creator

### 1. Ім'я Патерну (Pattern Name)

**Creator (Творець)**

Патерн Creator є одним із дев'яти фундаментальних принципів призначення відповідальності в об'єктному проектуванні (GRASP — General Responsibility Assignment Software Patterns/Principles). Його основна мета — керувати тим, хто має створювати нові екземпляри класів.

Використання терміну "Творець" у професійному спілкуванні дозволяє швидко визначити, де має знаходитися логіка ініціалізації об'єктів. Це гарантує, що залежність створення об'єкта залишається в межах тісно пов'язаних класів, підтримуючи низьку зв'язаність та високу згуртованість.

### 2. Проблема (Problem)

Створення об'єктів є однією з найбільш поширених та критичних операцій у будь-якій об'єктно-орієнтованій системі.

**Типова проблема:** Кому слід призначити відповідальність за створення екземпляра класу $A$?.

Якщо відповідальність за створення об'єкта $A$ покласти на невідповідний клас (наприклад, на зовнішній сервіс або контролер, який не має прямого відношення до $A$), це призводить до критичних архітектурних дефектів:

1. **Висока Зв'язаність (High Coupling):** Клас, який створює $A$, стає жорстко залежним від конкретної реалізації конструктора $A$. Будь-які зміни в конструкторі $A$ або його залежностях вимагатимуть змін у класі-творцеві.
2. **Низька Згуртованість (Low Cohesion):** Класи-фабрики, які створюють багато непов'язаних об'єктів, можуть перетворитися на "Об'єкт-Бог" (God Object), оскільки вони збирають логіку ініціалізації великої кількості непов'язаних елементів, порушуючи принцип єдиної відповідальності (SRP).

### 3. Рішення (Solution)

**Ключова ідея** патерну Creator полягає в тому, щоб призначити відповідальність за створення екземпляра класу $A$ класу $B$, якщо клас $B$ має природні асоціації або дані, необхідні для цієї операції.

**Концептуальна основа (Умови Creator):** Призначте класу $B$ відповідальність за створення об'єкта $A$, якщо виконується (бажано, кілька) з наступних умов:

*   Екземпляри $B$ **містять (Contain)** або **композиційно агрегують** екземпляри $A$. Це найсильніша і найбільш бажана умова.
*   Екземпляри $B$ **тісно використовують (Closely Use)** екземпляри $A$.
*   Екземпляри $B$ мають **початкову інформацію (Initializing Information)** для створення $A$ і можуть передати її.

Це рішення гарантує, що залежність ініціалізації залишається в межах тісно пов'язаних класів, підтримуючи низьку зв'язаність та високу згуртованість.

#### 3.1. UML Діаграма Класів (PlantUML)

Діаграма ілюструє застосування патерну Creator у **Rich Domain Model** (на прикладі агрегату `Order`), де `Order` виступає Creator'ом для своїх залежних сутностей `OrderItem` (Композиційна Агрегація).

```plantuml
@startuml
!pragma layout smetana
hide circle

package "Domain Layer" {
    class Order << Aggregate Root, Creator >> {
        - id: UUID
        - items: List<OrderItem>
        - status: OrderStatus
        -- Methods --
        + addProduct(product: Product, quantity: int)
        + calculateTotal(): BigDecimal
    }

    class OrderItem << Entity, Created Object >> {
        - id: UUID
        - product: Product
        - quantity: int
        -- Constructor --
        ~ OrderItem(Product, int)
        + calculateSubtotal(): BigDecimal
    }

    record Product << Value Object >> {
        + name: String
        + price: BigDecimal
    }

    Order "1" *-- "0..*" OrderItem : aggregates / creates
    Order "1" --> "1..*" Product : uses (initial info)
    OrderItem "1" --> "1" Product : depends on (calculates subtotal)
}
@enduml
```

#### 3.2. Псевдокод (Pseudocode)

Псевдокод демонструє, що клас `Order` (Творець) бере на себе відповідальність за створення та коректну ініціалізацію `OrderItem` (Створений Об'єкт), використовуючи необхідні ініціалізуючі дані (`Product`, `Quantity`).

```pseudocode
// Клас-Творець (Creator): Order
class Order {
    List<OrderItem> items

    // Публічний метод для зовнішнього клієнта (наприклад, Service Layer)
    method addProduct(product: Product, quantity: int) {
        // 1. Перевірка доменних інваріантів перед створенням
        if (quantity <= 0) {
            throw DomainValidationException("Quantity must be positive.")
        }
        
        // 2. Order діє як Creator, використовуючи пакетний/приватний конструктор Item
        var newItem = new OrderItem(product, quantity) // GRASP: Creator
        
        // 3. Додавання до внутрішнього стану агрегату
        items.add(newItem)
    }
}

// Створений Об'єкт (Created Object): OrderItem
class OrderItem {
    Product product
    int quantity

    // Обмежений конструктор, доступний лише Creator'у
    constructor OrderItem(product: Product, quantity: int) {
        this.product = product
        this.quantity = quantity
    }
    
    // GRASP: Information Expert: Логіка знаходиться в об'єкті, який володіє даними
    method calculateSubtotal() {
        return product.price * quantity
    }
}
```

#### 3.3. Приклад Коду (Java Implementation)

```java
package com.principal.architect.domain.order;

import java.math.BigDecimal;
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;
import java.util.UUID;

// 1. Ініціалізуюча Інформація (Value Object)
public record Product(UUID id, String name, BigDecimal price) {
    public Product {
        if (price == null || price.compareTo(BigDecimal.ZERO) <= 0) {
            throw new IllegalArgumentException("Product price must be positive.");
        }
    }
}

// 2. Створений Об'єкт (Entity)
class OrderItem {
    private final UUID id;
    private final Product product;
    private final int quantity;

    // Обмежений конструктор для забезпечення того, що створення контролюється Creator'ом (Order)
    OrderItem(Product product, int quantity) { 
        if (quantity <= 0) {
            throw new IllegalArgumentException("Quantity must be greater than zero.");
        }
        this.id = UUID.randomUUID();
        this.product = product;
        this.quantity = quantity;
    }

    // GRASP: Information Expert
    public BigDecimal calculateSubtotal() {
        return product.price().multiply(BigDecimal.valueOf(quantity));
    }
    
    public UUID getId() { return id; }
    public int getQuantity() { return quantity; }
}

// 3. Клас-Творець (Aggregate Root / Creator)
public class Order {
    private final UUID id;
    private final List<OrderItem> items;

    public Order(UUID id) {
        this.id = id;
        this.items = new ArrayList<>();
    }

    /**
     * GRASP: Creator. 
     * Order бере на себе відповідальність за створення OrderItem,
     * оскільки він композиційно агрегує його та надає необхідні дані.
     */
    public void addProduct(Product product, int quantity) {
        // Тут може бути додаткова логіка: перевірка, чи можна змінити замовлення
        
        // Створення залежного об'єкта (OrderItem)
        var newItem = new OrderItem(product, quantity);
        
        this.items.add(newItem);
    }
    
    // GRASP: Information Expert: Розрахунок загальної суми
    public BigDecimal calculateTotal() {
        return items.stream()
                .map(OrderItem::calculateSubtotal)
                .reduce(BigDecimal.ZERO, BigDecimal::add);
    }

    public List<OrderItem> getItems() { 
        return Collections.unmodifiableList(items); 
    }
    public UUID getId() { return id; }
}
```

#### 3.4. Покрокова Інструкція (How to Implement)

Створення патерну Creator вимагає послідовності, спрямованої на інкапсуляцію логіки ініціалізації:

1. **Визначте Створений Об'єкт ($A$):** Ідентифікуйте клас, який буде компонентом іншого об'єкта (наприклад, `OrderItem`).
2. **Визначте Клас-Творець ($B$):** Оберіть клас, який має найбільш природний зв'язок із $A$, зазвичай агрегацію або композицію (наприклад, `Order` містить `OrderItem`).
3. **Обмежте Конструктор $A$:** Встановіть конструктор створюваного об'єкта ($A$) як `package-private` або `protected` (залежно від структури пакетів), щоб запобігти прямому інстанціюванню ззовні (наприклад, із Service Layer).
4. **Створіть Публічний Фабричний Метод у $B$:** У класі-Творцеві ($B$) створіть публічний метод (наприклад, `addProduct(Product, quantity)`), який прийматиме всі необхідні ініціалізуючі дані.
5. **Інкапсулюйте `new` у $B$:** Усередині цього публічного методу розмістіть виклик конструктора `new A(...)`, передаючи йому необхідні параметри. Це забезпечує, що вся логіка створення ізольована.
6. **Застосуйте Інваріанти:** Перед фактичним викликом `new` перевірте, чи відповідають ініціалізуючі дані доменним правилам та інваріантам. Це гарантує, що створений об'єкт завжди знаходиться у коректному стані.

### 4. Наслідки (Consequences)

#### Переваги (Pros)

1. **Низька Зв'язаність (Low Coupling):** Зовнішній клієнтський код (Service Layer) залежить лише від публічного методу Creator, а не від деталей конструктора створюваного об'єкта.
2. **Висока Згуртованість (High Cohesion):** Логіка, пов'язана з життєвим циклом агрегату, інкапсулюється в самому Creator'і, роблячи його сфокусованим.
3. **Енкапсуляція Інваріантів:** Creator контролює створення, забезпечуючи, що агрегат завжди валідний (наприклад, не можна створити `OrderItem` із нульовою кількістю).
4. **Слідування Information Expert:** Клас, який має ініціалізаційну інформацію, отримує відповідальність за створення.

#### Недоліки/Обмеження (Cons/Trade-offs)

1. **Ризик God Object:** Якщо клас починає створювати занадто багато різних, непов'язаних об'єктів (порушення SRP), він може перетворитися на "Об'єкт-Бог".
2. **Обмежена Гнучкість (OCP):** Creator створює пряму залежність через `new`. Якщо логіка створення є умовною і варіативною (потрібне додавання нових підкласів), необхідне використання фабричних патернів GoF (Factory Method, Abstract Factory) для дотримання OCP.
3. **Залежність від Конкретного Класу:** Створюється жорстка залежність від конкретного класу $A$, що є компромісом на користь простоти та домену.
4. **Початковий Оверхед:** Для простих об'єктів, які рідко змінюються, впровадження Creator може здатися надмірним ускладненням (over-engineering).

---

## Документація Патерну Проектування: GRASP: Controller

### 1. Ім'я Патерну (Pattern Name)

**Controller (Контролер)**

Назва патерну "Контролер" у термінах GRASP позначає об'єкт, який не відноситься до інтерфейсу користувача (UI) і відповідає за отримання та обробку системних подій, а також координацію відповіді застосунку.

**Важливість як спільного терміну:**

Використання стандартизованих назв, як-от "Контролер" (поряд із Command або Facade, з якими він має тісний зв'язок), є критично важливим для забезпечення спільної мови (Speaking Code) у команді. Це значно полегшує читання та розуміння архітектури, дозволяючи посилатися на перевірене часом рішення для декомпозиції шарів. Контролер є першим об'єктом поза шаром UI, що приймає та координує системну операцію.

### 2. Проблема (Problem)

**Проблема:** Як визначити, якому об'єкту слід призначити відповідальність за обробку вхідної системної події (наприклад, натискання кнопки, виклик API чи обробка повідомлення)?.

Типовою повторюваною проблемою є ризик **високої зв'язаності (High Coupling)** та **низької згуртованості (Low Cohesion)**, які виникають, якщо відповідальність за обробку події покладається безпосередньо на:

1. **Об'єкти Presentation Layer (UI):** Це призводить до порушення низької зв'язаності, оскільки UI-об'єкти отримують пряму залежність від детальної бізнес-логіки Доменного шару.
2. **Об'єкти Domain Layer (Entities):** Це порушує високу згуртованість, оскільки об'єкти Домену, які мають бути сфокусовані на інваріантах та бізнес-правилах (Information Expert), починають містити логіку координації Presentation-логіки.

**Критичні наслідки:** Якщо Контролер не делегує виконання **бізнес-правил та інваріантів** Доменним Об'єктам (згідно з принципом **Information Expert**), він перетворюється на **"Роздутий Контролер" (Bloated Controller)** або "Об'єкт-Бог" (God Object). Це є порушенням **SRP (Single Responsibility Principle)** та призводить до процедурного коду в межах об'єктно-орієнтованої архітектури, ускладнюючи підтримку.

### 3. Рішення (Solution)

**Ключова ідея:** Рішення полягає у введенні класу **Контролера** (який часто розміщується на рівні Application/Service Layer), що виступає посередником між Presentation та Domain шарами.

**Механізм роботи Контролера:**

1. **Прийом запиту:** Контролер є першим об'єктом поза шаром UI, що приймає системну подію (як правило, у формі DTO або запиту).
2. **Координація (Оркестрація):** Контролер ідентифікує необхідні Доменні об'єкти та ресурси (наприклад, Репозиторії), створює **межі транзакції (Transaction Boundary)** і управляє послідовністю дій.
3. **Делегування (Information Expert):** Контролер **делегує** виконання *бізнес-правил та інваріантів* відповідним Доменним об'єктам (Information Expert) та делегує *персистенцію* об'єктам Repository/Mapper (Pure Fabrication). Контролер сам не містить основних бізнес-правил.

**Контролер є "Чистою Вигадкою" (Pure Fabrication, GRASP)**, оскільки він не відображає концепцію предметної області, а створений штучно для підтримки архітектурних принципів Low Coupling та High Cohesion.

#### 3.1. UML Діаграма Класів (PlantUML)

Діаграма ілюструє структуру патерну Контролер, що працює як Service Layer, який використовує DIP для взаємодії з Repository (Infrastructure) та делегує логіку доменній сутності (Information Expert).

```plantuml
@startuml
!pragma layout smetana
skinparam defaultFontName Arial
skinparam shadowing false

package "1. Presentation Layer" {
  [Client Controller] << Web/API >>
}

package "2. Application Layer" {
  class OrderService << Controller (Pure Fabrication) >> {
    - repository: OrderRepository
    + processOrder(OrderRequest request)
  }
}

package "3. Domain Layer" {
  interface OrderRepository << Interface / DIP >>
  class Order << Entity (Information Expert) >> {
    - orderId: UUID {read only}
    - status: OrderStatus
    + applyDiscount(BigDecimal amount)
    + calculateTotal(): BigDecimal
    + updateStatus(OrderStatus newStatus)
  }
  enum OrderStatus
}

package "4. Infrastructure Layer" {
  class JpaOrderRepository << Persistence >> {
    + save(Order order)
  }
}

record OrderRequest << DTO / Command >> {
  + orderId: UUID
  + discountAmount: BigDecimal
}

[Client Controller] --> OrderService : processOrder(request)
OrderService .> OrderRequest : uses (DTO)
OrderService .up.|> OrderRepository : depends on (DIP)
OrderRepository <|.. JpaOrderRepository : implements

OrderService -> Order : delegates behavior (Tell, Don't Ask)
OrderService -> JpaOrderRepository : persistence (save)

note top of OrderService: Transaction Boundary
note right of Order: Encapsulates business logic
@enduml
```

#### 3.2. Псевдокод (Pseudocode)

Псевдокод демонструє роль Контролера як об'єкта, що *координує* роботу, делегуючи *бізнес-логіку* Доменному Об'єкту (Order) та *персистенцію* — Repository.

```pseudocode
// OrderService (Controller) - Оркестрація та Транзакційні межі
FUNCTION processOrder(request: OrderRequest)
BEGIN TRANSACTION
    // 1. Пошук експерта (Retrieval)
    order = orderRepository.findById(request.orderId)
    
    // 2. Делегування бізнес-логіки (Information Expert)
    // Контролер НЕ ВИКОНУЄ логіку, він лише делегує
    order.applyDiscount(request.discountAmount) 
    order.updateStatus(OrderStatus.PROCESSING)
    
    // 3. Збереження стану (Persistence, Pure Fabrication)
    orderRepository.save(order)
COMMIT TRANSACTION
RETURN order.calculateTotal()
```

#### 3.3. Приклад Коду (Java Implementation)

```java
import java.math.BigDecimal;
import java.util.Optional;
import java.util.UUID;
import java.util.List;

// --- 1. Domain Layer (Information Expert) ---

enum OrderStatus { DRAFT, PROCESSING, COMPLETED }

// Domain Entity (Rich Domain Model)
class Order {
    private final UUID orderId;
    private OrderStatus status;
    private final List<LineItem> items;
    
    // Private constructor enforces controlled creation (Creator pattern)
    private Order(UUID orderId, OrderStatus status, List<LineItem> items) {
        this.orderId = orderId;
        this.status = status;
        this.items = items;
    }

    public static Order create(UUID orderId, List<LineItem> items) {
        // Business Invariant: initial status is DRAFT
        return new Order(orderId, OrderStatus.DRAFT, items);
    }
    
    // Business Logic Method (Information Expert)
    public void applyDiscount(BigDecimal amount) {
        if (status != OrderStatus.DRAFT) {
            throw new IllegalStateException("Cannot modify non-draft order.");
        }
        // ... complex discount application logic ...
    }

    // Business Logic Method (Information Expert)
    public BigDecimal calculateTotal() {
        return items.stream()
                .map(LineItem::calculateSubtotal)
                .reduce(BigDecimal.ZERO, BigDecimal::add);
    }

    public void updateStatus(OrderStatus newStatus) {
        this.status = newStatus;
    }
    
    // Getters for necessary state access (controlled by Information Hiding)
    public UUID getOrderId() { return orderId; }
    public OrderStatus getStatus() { return status; }
}

// Value Object/Detail
record LineItem(BigDecimal unitPrice, int quantity) {
    public BigDecimal calculateSubtotal() {
        return unitPrice.multiply(BigDecimal.valueOf(quantity));
    }
}

// Domain Abstraction (DIP)
interface OrderRepository {
    Optional<Order> findById(UUID id);
    void save(Order order);
}

// --- 2. Application Layer (GRASP Controller / Service Layer) ---

record DiscountRequest(UUID orderId, BigDecimal discountAmount) {}

class OrderService {
    // Dependency Injection (DIP): Always inject abstractions via constructor
    private final OrderRepository repository;

    public OrderService(OrderRepository repository) {
        this.repository = repository;
    }
    
    // Controller Method: Coordinates Business Use Case
    // Assumes @Transactional handles transaction boundary (as Service Layer)
    public BigDecimal applyDiscountToOrder(DiscountRequest request) {
        
        // 1. Retrieval
        var order = repository.findById(request.orderId())
                .orElseThrow(() -> new IllegalArgumentException("Order not found"));

        // 2. Delegation of Business Logic (Tell, Don't Ask)
        // Logic resides in the Entity (Information Expert)
        order.applyDiscount(request.discountAmount());
        order.updateStatus(OrderStatus.PROCESSING);

        // 3. Persistence
        repository.save(order);
        
        return order.calculateTotal();
    }
}

// --- 3. Infrastructure Layer (Pure Fabrication Implementation) ---
// Note: In real life, this would use JPA/Hibernate/JDBC
class InMemoryOrderRepository implements OrderRepository {
    // Simplified implementation for demonstration
    @Override
    public Optional<Order> findById(UUID id) {
        // Assuming we fetch from "database"
        if (id.toString().equals("12345678-0000-0000-0000-000000000000")) {
            var items = List.of(new LineItem(new BigDecimal("100.00"), 2));
            return Optional.of(Order.create(id, items));
        }
        return Optional.empty();
    }

    @Override
    public void save(Order order) {
        System.out.println("Order " + order.getOrderId() + " saved with status: " + order.getStatus());
    }
}
```

#### 3.4. Покрокова Інструкція (How to Implement)

Реалізація патерну Контролер (Service Layer) повинна слідувати принципам **DIP**, **SRP** та **Information Expert**:

1. **Визначте Об'єкти Домену (Entities):** Ідентифікуйте основні сутності (наприклад, `Order`, `LineItem`) та інкапсулюйте в них усі пов'язані бізнес-правила та інваріанти (згідно з **Information Expert**).
2. **Створіть Інтерфейси Інфраструктури (DIP):** Для всіх зовнішніх залежностей (персистентність, зовнішні API) оголосіть інтерфейси (наприклад, `OrderRepository`) у **Доменному Шарі**.
3. **Створіть Контролер (Pure Fabrication):** Створіть клас Контролера (наприклад, `OrderService`) у **Application Layer**. Цей клас є **Чистою Вигадкою**, відповідальною виключно за координацію.
4. **Використовуйте Конструкторну Ін'єкцію (DIP):** Впровадьте усі залежності (наприклад, `OrderRepository`) у Контролер виключно через конструктор, працюючи з **абстракціями**, а не конкретними реалізаціями.
5. **Реалізуйте Метод Контролера:** Напишіть метод, що відповідає сценарію використання (наприклад, `applyDiscountToOrder`). У цьому методі:
    *   **Отримайте** необхідні Доменні Об'єкти (через Repository).
    *   **Делегуйте** виконання бізнес-логіки отриманому Доменному Об'єкту (викликайте `order.applyDiscount()`, а не реалізуйте логіку в Сервісі).
    *   **Збережіть** змінений стан (через Repository).
6. **Встановіть Транзакційні Межі:** Визначте, що метод Контролера є транзакційним кордоном (наприклад, використовуючи `@Transactional`), оскільки він оркеструє зміни, які мають бути атомарно зафіксовані (Unit of Work).

### 4. Наслідки (Consequences)

#### Переваги (Pros)

1. **Розділення відповідальності (SRP/SoC):** Чітко відокремлює Presentation, координацію (Controller) та бізнес-правила (Domain Entity), що підвищує сфокусованість кожного класу.
2. **Низька Зв'язаність (Low Coupling) та DIP:** Шар Presentation не залежить від складних деталей Домену. Контролер залежить лише від абстракцій, що підвищує гнучкість системи та ізоляцію змін.
3. **Висока Згуртованість (High Cohesion):** Контролер сфокусований виключно на координації сценарію (Use Case).
4. **Захист від Варіацій (Protected Variations):** Контролер створює стабільний інтерфейс для UI, захищаючи його від змін у внутрішній реалізації Домену.

#### Недоліки/Обмеження (Cons/Trade-offs)

1. **Ризик "Роздутого Контролера" (Bloated Controller):** Якщо розробники нехтують принципом Information Expert і розміщують бізнес-логіку в Контролері, він стає процедурним "God Object", зводячи нанівець переваги патерну.
2. **Збільшення абстракції:** Введення додаткового шару (Контролера) та DTO збільшує кількість класів і загальну складність структури, що може бути надмірним для простих систем (Transaction Script).
3. **Маппінг даних:** Необхідність постійно конвертувати дані між Request/DTO та Доменними об'єктами додає рутинної роботи.
4. **Складність транзакційних меж:** У Rich Domain Model виникають труднощі з визначенням того, де саме має починатися і закінчуватися транзакція (UoW). Контролер (як Service Layer) приймає на себе цю відповідальність.

---

## Документація Патерну Проектування: GRASP: Low Coupling

### 1. Ім'я Патерну (Pattern Name)

**Low Coupling (Низька Зв'язаність)**

Низька Зв'язаність (Low Coupling) — це **оцінювальний патерн (Evaluative Pattern)** із набору GRASP (General Responsibility Assignment Software Patterns/Principles), що використовується для оцінки якості призначення відповідальності.

Як спільний термін, "Низька Зв'язаність" (або "Слабка Зв'язаність") негайно вказує архітектору або розробнику на те, що елемент (клас, модуль, підсистема) повинен мати мінімальну залежність від інших елементів, їхньої внутрішньої структури чи конкретних реалізацій. Це є ключовим для реалізації принципів **DIP (Dependency Inversion Principle)** та **OCP (Open/Closed Principle)**.

### 2. Проблема (Problem)

Проблема, яку вирішує патерн Низька Зв'язаність, — це **Висока Зв'язаність (High Coupling)**. Висока зв'язаність виникає, коли один елемент має надмірне знання або надмірну опору на деталі іншого елемента.

Наслідки високої зв'язаності є критичними, особливо у великомасштабних корпоративних додатках:

1. **Каскад Змін (Shotgun Surgery):** Зміни в одному класі (наприклад, зміна сигнатури методу або додавання нового поля) викликають ланцюгову реакцію, вимагаючи модифікації у всіх залежних класах. Це робить систему крихкою та складною для супроводу. Якщо елемент залежить від іншого, зміни в залежному елементі впливають і на залежний.
2. **Низька Гнучкість та Повторне Використання:** Клас, жорстко прив'язаний до конкретних реалізацій, не може бути легко витягнутий і повторно використаний в іншому контексті або модулі, оскільки він тягне за собою всю свою існуючу ієрархію залежностей.
3. **Порушення OCP та DIP:** Пряма залежність від конкретних класів замість абстракцій (інтерфейсів) унеможливлює розширення системи без її модифікації, що прямо суперечить принципам SOLID.

### 3. Рішення (Solution)

Рішення полягає у **призначенні відповідальності таким чином, щоб зв'язність елементів залишалася низькою**.

Низька Зв'язаність досягається через тактичне використання принципів ООП та GRASP:

1. **Залежність від Абстракцій:** Використовуйте **інтерфейси** або абстрактні класи замість конкретних реалізацій. Це дозволяє легко замінювати компоненти, задовольняючи **Принцип Інверсії Залежностей (DIP)**.
2. **Непряме Спрямування (Indirection):** Введення проміжного об'єкта (наприклад, **Контролера/Сервісу**, який часто є **Чистою Вигадкою (Pure Fabrication)**) для посередництва між двома іншими об'єктами, щоб вони не були прямо пов'язані.
3. **Висока Згуртованість (High Cohesion):** Класи з високою когезією, які сфокусовані на одній темі, природно мають меншу кількість зовнішніх залежностей.

Впровадження шаблонів, таких як **Strategy**, **Adapter**, **Factory Method** або **Proxy**, є типовим способом досягнення Низької Зв'язаності, оскільки вони вимагають роботи з інтерфейсами.

#### 3.1. UML Діаграма Класів (PlantUML)

Діаграма демонструє, як `OrderService` (Клієнт) досягає Низької Зв'язаності, залежно лише від абстракції `TaxStrategy` (Стратегія), а не від конкретних реалізацій (наприклад, `VATTaxStrategy`).

```plantuml
@startuml
!pragma packageStyle rectangle

package Domain.Model {
    class Order {
        - id: OrderId
        - subtotal: Money
        + calculateFinalPrice(strategy: TaxStrategy): Money
    }
    
    interface TaxStrategy {
        + calculateTax(amount: Money): TaxResult
    }
    
    Order "1" *-- "1" TaxStrategy : uses >
}

package Application.Service <<Service Layer>> {
    class OrderService {
        - taxStrategy: TaxStrategy
        + OrderService(taxStrategy: TaxStrategy)
        + processOrder(request: OrderRequest): Order
    }
    
    OrderService "1" *-- "1" TaxStrategy : injects/uses >
}

package Infrastructure.Taxation {
    class VATTaxStrategy {
        + calculateTax(amount: Money): TaxResult
    }
    
    class NoTaxStrategy {
        + calculateTax(amount: Money): TaxResult
    }
    
    VATTaxStrategy .up.|> TaxStrategy
    NoTaxStrategy .up.|> TaxStrategy
}

OrderService ..> Order : uses (Information Expert)
OrderService ..> TaxStrategy : depends on (DIP/Low Coupling)

@enduml
```

#### 3.2. Псевдокод (Pseudocode)

Псевдокод ілюструє, як `OrderService` використовує ін'єктовану стратегію, не знаючи її конкретного типу, що забезпечує Низьку Зв'язаність.

```pseudocode
// Application Layer (Controller/Service)

class OrderService {
    // Dependency Inversion: залежність від абстракції
    private final TaxStrategy taxStrategy;

    constructor OrderService(TaxStrategy taxStrategy) {
        this.taxStrategy = taxStrategy;
    }

    method processOrder(OrderRequest request) {
        // 1. Створення або завантаження Доменного об'єкта
        var order = new Order(request.items, request.currency);

        // 2. Делегування: Логіка розрахунку податку делегується Strategy (Low Coupling)
        var taxResult = this.taxStrategy.calculateTax(order.getSubtotal());

        // 3. Бізнес-логіка: Фінальний розрахунок делегується Order (Information Expert)
        var finalOrder = order.calculateFinalPrice(taxResult.amount);

        // 4. Делегування: Збереження через Pure Fabrication (Repository)
        repository.save(finalOrder);
        
        return finalOrder;
    }
}
```

#### 3.3. Приклад Коду (Java Implementation)

```java
// --- 1. Domain Layer (Abstractions and Rich Model) ---

package com.example.domain;

import java.math.BigDecimal;
import java.util.Optional;

// Value Object for financial calculations (Immutability is mandatory)
public record Money(BigDecimal amount, String currency) {
    public Money {
        if (amount.compareTo(BigDecimal.ZERO) < 0) {
            throw new IllegalArgumentException("Amount cannot be negative.");
        }
    }
    
    public Money add(Money other) {
        if (!this.currency.equals(other.currency())) {
            throw new IllegalArgumentException("Currency mismatch.");
        }
        return new Money(this.amount.add(other.amount()), this.currency);
    }
}

// Abstraction (Stable Interface) - DIP/Protected Variations
public interface TaxStrategy {
    TaxResult calculateTax(Money amount);
}

public record TaxResult(Money taxAmount, String name) {}

// Entity (Information Expert)
public class Order {
    private final String id;
    private Money subtotal;
    private Money finalPrice;

    // Rich Domain Model: business logic resides here
    public Order(String id, Money subtotal) {
        this.id = id;
        this.subtotal = subtotal;
        this.finalPrice = subtotal; // Initial value
    }

    // Logic is encapsulated (Information Expert)
    public Money applyTax(TaxResult tax) {
        // Validation logic here...
        this.finalPrice = subtotal.add(tax.taxAmount());
        return this.finalPrice;
    }
    
    public Money getSubtotal() {
        return subtotal;
    }
    // ... other business methods (e.g., changeStatus())
}

// --- 2. Infrastructure Layer (Concrete Implementations) ---

package com.example.infrastructure;

import com.example.domain.Money;
import com.example.domain.TaxResult;
import com.example.domain.TaxStrategy;
import java.math.BigDecimal;

// Concrete Strategy (High Cohesion, implements the variation point)
public class VATTaxStrategy implements TaxStrategy {
    private static final BigDecimal VAT_RATE = new BigDecimal("0.20");

    @Override
    public TaxResult calculateTax(Money amount) {
        var taxAmount = amount.amount().multiply(VAT_RATE);
        return new TaxResult(new Money(taxAmount, amount.currency()), "VAT_20%");
    }
}

public class NoTaxStrategy implements TaxStrategy {
    @Override
    public TaxResult calculateTax(Money amount) {
        return new TaxResult(new Money(BigDecimal.ZERO, amount.currency()), "NO_TAX");
    }
}

// --- 3. Application Layer (Service/Controller) ---

package com.example.application;

import com.example.domain.*;
import com.example.infrastructure.VATTaxStrategy;

// Controller/Service (Pure Fabrication/Transaction Boundary)
public class OrderService {
    // DIP: Dependency on abstraction (TaxStrategy), NOT VATTaxStrategy
    private final TaxStrategy taxStrategy;
    
    // FORBIDDEN: Field Injection. Mandatory: Constructor Injection (DIP compliance)
    public OrderService(TaxStrategy taxStrategy) {
        this.taxStrategy = taxStrategy;
    }

    // This method is Low Coupled because it only works with the TaxStrategy interface.
    public Order createOrder(String orderId, Money basePrice) {
        // 1. Orchestration
        var order = new Order(orderId, basePrice);
        
        // 2. Delegation to the injected, abstract strategy
        var taxResult = taxStrategy.calculateTax(order.getSubtotal());
        
        // 3. Delegation to the Information Expert (Order entity)
        order.applyTax(taxResult); 
        
        System.out.println("Order " + orderId + " created with tax: " + taxResult.name());

        // 4. Save to Repository (omitted for brevity, typically another dependency)
        return order;
    }
}

// Example usage
class Client {
    public static void main(String[] args) {
        // Client/Composition Root selects the concrete strategy
        TaxStrategy vatStrategy = new VATTaxStrategy(); 
        
        // OrderService is unaware if it is using VAT or NoTax strategy (Low Coupling)
        var service = new OrderService(vatStrategy); 
        
        var basePrice = new Money(new BigDecimal("100.00"), "USD");
        service.createOrder("ORD-001", basePrice);
    }
}
```

#### 3.4. Покрокова Інструкція (How to Implement)

Патерн Низька Зв'язаність — це керівний принцип, який слід впроваджувати через тактичні шаблони, як-от Стратегія (Strategy) або Непряме Спрямування (Indirection).

1. **Ідентифікуйте Змінну Частину:** Визначте елемент або логіку, яка є найбільш нестабільною або схильною до змін (наприклад, алгоритми розрахунку податків, зовнішні API).
2. **Створіть Абстракцію (Інтерфейс):** Декларуйте стабільний інтерфейс (наприклад, `TaxStrategy`), який буде представляти контракт для змінної поведінки. Цей інтерфейс повинен бути розміщений у Domain Layer, щоб високолевельний код (Service) міг на нього покладатися (DIP).
3. **Створіть Конкретні Реалізації:** Імплементуйте необхідні варіації (наприклад, `VATTaxStrategy`, `NoTaxStrategy`) у Infrastructure Layer. Ці класи повинні залежати від абстракції, а не навпаки.
4. **Визначте Клієнта:** Ідентифікуйте клас (наприклад, `OrderService` або `Order` Entity), який потребує використання цієї змінної функціональності. Клієнт стає високолевельним модулем.
5. **Впровадьте Непряме Спрямування (DIP):** Забезпечте, що Клієнт (наприклад, `OrderService`) отримує залежність (конкретну Стратегію) **виключно через інтерфейс** (`TaxStrategy`), використовуючи **Конструкторну Ін'єкцію**. Пряме використання оператора `new` для конкретних стратегій у сервісі **заборонено**.
6. **Делегуйте Роботу:** У високолевельному модулі (`OrderService`) замініть усі умовні конструкції (`if`/`switch`), які раніше керували логікою, на поліморфний виклик ін'єктованого інтерфейсу (`taxStrategy.calculateTax(...)`).

### 4. Наслідки (Consequences)

#### Переваги (Pros)

1. **Висока Гнучкість (Flexibility):** Елементи стають незалежними, дозволяючи легко замінювати залежні компоненти (наприклад, перехід на нову базу даних або зміна алгоритму).
2. **Ізоляція Змін (OCP):** Зміна внутрішньої логіки конкретної реалізації (наприклад, `VATTaxStrategy`) не впливає на клієнтський код (`OrderService`), оскільки він працює з абстракцією. Код відкритий для розширення, але закритий для модифікації.
3. **Повторне Використання:** Клас із низькою зв'язаністю легше витягти та повторно використати в іншому контексті або модулі.
4. **Спрощення Тестування:** Компоненти, що залежать від абстракцій, можуть бути легко протестовані шляхом впровадження заглушок (Mocks або Stubs) для цих абстракцій.
5. **Висока Згуртованість (High Cohesion):** Підтримується висока згуртованість, оскільки клас не бере на себе непов'язаних обов'язків, які належать його залежностям.

#### Недоліки/Обмеження (Cons/Trade-offs)

1. **Збільшення Складності Структури:** Введення абстракції (інтерфейсу) та проміжного об'єкта (Controller/Service) збільшує загальну кількість класів, що ускладнює початкову конфігурацію.
2. **Додатковий Рівень Непрямого Зв'язку (Indirection):** Надмірна кількість рівнів абстракції, використаних для досягнення Low Coupling, може ускладнити відстеження потоку виконання коду.
3. **Ризик Over-engineering:** Для надзвичайно простих задач, де логіка гарантовано не змінюється, надмірне використання абстракцій може бути надлишковим ускладненням.

---

## Документація Патерну Проектування: GRASP: High Cohesion

### 1. Ім'я Патерну (Pattern Name)

**High Cohesion (Висока Згуртованість)**

Висока Згуртованість (High Cohesion) — це оцінювальний (evaluative) патерн GRASP (General Responsibility Assignment Software Patterns/Principles). Його основна мета — забезпечити, щоб обов'язки, присвоєні певному елементу (класу, модулю), були сильно пов'язані та високо сфокусовані на конкретній темі.

Використання терміну "Висока Згуртованість" у професійному діалозі миттєво вказує на необхідність рефакторингу або проектування класів таким чином, щоб вони були керованими та зрозумілими. Цей принцип є необхідним для підтримки **Низької Зв'язаності (Low Coupling)**.

### 2. Проблема (Problem)

Типова проблема, яку вирішує High Cohesion, полягає у виникненні **Низької Зв'язаності (Low Cohesion)**. Низька зв'язаність виникає, коли елемент має занадто багато непов'язаних обов'язків, що призводить до "God Object" або "Сервісного Блоху" (Service bloat).

Критичні наслідки низької зв'язаності:

1. **Порушення Принципу Єдиної Відповідальності (SRP):** Клас перевантажується непов'язаними функціями, що робить його важким для розуміння та підтримки.
2. **Анемічна Доменна Модель (Anemic Domain Model):** Об'єкти лише зберігають дані (DTO/Entity), а вся бізнес-логіка розмазується по зовнішніх сервісах (Service Layer). Це порушує визначення об'єкта як сутності зі станом та поведінкою.
3. **Низька повторюваність:** Класи з низькою згуртованістю важко ізолювати та повторно використовувати.

### 3. Рішення (Solution)

Рішення полягає у призначенні обов'язків таким чином, щоб забезпечити, що відповідальності всередині класу **сильно пов'язані та сфокусовані** на одній темі. Цей принцип застосовується разом із принципом **Інформаційний Експерт (Information Expert)** (GRASP). Логіка повинна бути розміщена в класі, який володіє інформацією, необхідною для виконання цього обов'язку.

Використовуючи стратегію **Rich Domain Model (Багатої Доменної Моделі)**, ми гарантуємо, що доменний об'єкт інкапсулює як стан (дані), так і поведінку (бізнес-правила), забезпечуючи сфокусованість та керованість.

#### 3.1. UML Діаграма Класів (PlantUML)

Діаграма демонструє високо згуртовану сутність `Order` (як Expert), яка інкапсулює логіку розрахунку, делегуючи її `OrderLine`. Зовнішній шар `OrderService` (Pure Fabrication/Controller) лише оркеструє процес, не містить бізнес-логіки.

```plantuml
@startuml
skinparam ClassAttributeIconSize 0
skinparam defaultFontName Courier
hide circle

package Domain.Model <<Rectangle>> {
    class Order << Aggregate Root / High Cohesion >> {
        - id: UUID
        - status: OrderStatus
        - items: List<OrderLine>
        -- Business Logic --
        + calculateTotal(): BigDecimal
        + applyDiscount(percent): void
        + validateStatusTransition(newStatus): boolean
    }

    class OrderLine << Value Object / Expert >> {
        - product: Product
        - quantity: int
        -- Business Logic --
        + calculateSubtotal(): BigDecimal
    }

    record Product {
        - name: String
        - price: BigDecimal
    }
}

package Application.Service << Rectangle >> {
    class OrderService << Controller / Pure Fabrication >> {
        + orderRepository: OrderRepository
        -- Orchestration / Transaction --
        + finalizeOrder(orderId): BigDecimal
    }
}

package Infrastructure.Persistence << Rectangle >> {
    interface OrderRepository
    class JpaOrderRepository implements OrderRepository
}

' Зв'язки GRASP
Order "1" *-- "many" OrderLine : містить
OrderLine "many" *-- "1" Product : посилається
OrderService --> OrderRepository : використовує
OrderService ..> Order : керує

note bottom of Order
[[Information Expert]]
Володіє даними для calculateTotal()
end note

note top of OrderService
[[Service Layer / Transaction Boundary]]
Делегує бізнес-логіку домену
end note
@endumll
```

#### 3.2. Псевдокод (Pseudocode)

Псевдокод ілюструє, як `Order` (High Cohesion/Expert) виконує складний обов'язок, делегуючи його локальним об'єктам.

```pseudocode
// OrderService (Controller/Pure Fabrication) - Low Cohesion
FUNCTION finalizeOrder(orderId):
    // 1. Transaction Boundary
    BEGIN TRANSACTION
    
    // 2. Orchestration
    order = OrderRepository.findById(orderId)
    
    // 3. Delegation (Core logic is inside the entity)
    total = order.calculateTotal() 
    order.changeStatus(COMPLETED)
    
    OrderRepository.save(order)
    
    COMMIT TRANSACTION
    RETURN total

// Order (Rich Entity / High Cohesion) - Expert for total
FUNCTION calculateTotal():
    total = BigDecimal.ZERO
    
    FOR EACH item IN this.items:
        // Delegation to nested Expert
        subtotal = item.calculateSubtotal() 
        total = total.add(subtotal)
    
    // Apply internal rules (e.g., global VAT, discount)
    RETURN total.applyVAT()

// OrderLine (Rich Entity / High Cohesion) - Expert for subtotal
FUNCTION calculateSubtotal():
    // Logic is focused on its own data (Product price and Quantity)
    RETURN this.product.price.multiply(this.quantity)
```

#### 3.3. Приклад Коду (Java Implementation)

```java
package com.architect.domain.model;

import java.math.BigDecimal;
import java.util.List;
import java.util.Optional;
import java.util.UUID;

// 1. Value Object (Product)
public record Product(String name, BigDecimal price) {}

// 2. Rich Entity / Value Object (OrderLine) - High Cohesion / Expert
public record OrderLine(Product product, int quantity) {
    
    // Core logic resides where the data is (Information Expert)
    public BigDecimal calculateSubtotal() {
        if (quantity <= 0) {
            throw new IllegalArgumentException("Quantity must be positive.");
        }
        // Logic highly cohesive with its own data
        return product.price().multiply(new BigDecimal(quantity));
    }
}

// 3. Rich Entity / Aggregate Root (Order) - High Cohesion / Expert
public class Order {
    private final UUID id;
    private final List<OrderLine> items;
    private OrderStatus status;

    public Order(UUID id, List<OrderLine> items, OrderStatus status) {
        this.id = id;
        this.items = items;
        this.status = status;
        if (items.isEmpty()) {
            throw new IllegalArgumentException("Order must contain items.");
        }
    }
    
    // Core domain logic highly cohesive with Order state
    public BigDecimal calculateTotal() {
        // High Cohesion: Orchestrates the calculation using its nested experts (OrderLine)
        var total = items.stream()
            .map(OrderLine::calculateSubtotal)
            .reduce(BigDecimal.ZERO, BigDecimal::add);
        
        // Apply complex domain invariant (e.g., 5% tax)
        return total.multiply(new BigDecimal("1.05"));
    }

    public void changeStatus(OrderStatus newStatus) {
        // Example of internal validation logic (High Cohesion)
        if (this.status.equals(OrderStatus.COMPLETED) && newStatus.equals(OrderStatus.CANCELED)) {
            throw new IllegalStateException("Completed order cannot be cancelled.");
        }
        this.status = newStatus;
    }
    
    // Getters for Service Layer (for persistence/DTO mapping)
    public UUID getId() { return id; }
    public List<OrderLine> getItems() { return items; }
    public OrderStatus getStatus() { return status; }
}

// Enums and Interfaces (Simplified for demonstration)
enum OrderStatus { CREATED, COMPLETED, CANCELED }

interface OrderRepository {
    Optional<Order> findById(UUID id);
    void save(Order order);
}
```

#### 3.4. Покрокова Інструкція (How to Implement)

Впровадження Високої Згуртованості вимагає початкової декомпозиції, спрямованої на створення **Rich Domain Model**.

1. **Ідентифікація Експерта:** Визначте, які дані необхідні для виконання кожного бізнес-обов'язку (наприклад, для `calculateTotal()` потрібен список `items`). Призначте обов'язок класу, який володіє цими даними (принцип Information Expert).
2. **Інтеграція Поведінки:** Інтегруйте методи, які маніпулюють станом або обчислюють інваріанти (`calculateTotal()`, `changeStatus()`), безпосередньо в клас доменного об'єкта (`Order`).
3. **Визначення Меж Згуртованості:** Для складних обов'язків (які можуть порушити SRP), делегуйте частину роботи вкладеним об'єктам (наприклад, `Order` делегує розрахунок вартості окремої позиції до `OrderLine`).
4. **Створення Чистих Вигадок (Pure Fabrications):** Винесіть інфраструктурні обов'язки (робота з БД, мережева комунікація) у класи, які не є частиною домену (`OrderRepository`, `OrderService`), щоб зберегти високу згуртованість доменних об'єктів.
5. **Налаштування Сервісного Шару:** Переконайтеся, що Service Layer (`OrderService`) виконує лише оркестрацію, виступаючи транзакційним кордоном, і не містить бізнес-логіки. Він повинен викликати публічні методи на доменному об'єкті (наприклад, `order.calculateTotal()`), дотримуючись принципу **Tell, Don't Ask (TDA)**.

### 4. Наслідки (Consequences)

#### Переваги (Pros)

1. **Висока Згуртованість:** Логіка та дані, які вона використовує, знаходяться в одному класі, що робить об'єкти сфокусованими, керованими та зрозумілими.
2. **Дотримання SRP:** Чітке розміщення логіки запобігає роздуванню сервісів (Service bloat), оскільки кожен клас має єдину, чітко визначену відповідальність.
3. **Низька Зв'язаність (Low Coupling):** Зменшується залежність інших класів від внутрішньої структури об'єктів. Зовнішні класи викликають лише публічні методи, а не "витягують" дані для обробки, що знижує вплив змін.
4. **Ефективне Використання ООП:** Патерн підтримує Rich Domain Model, дозволяючи використовувати усю потужність ООП, включаючи поліморфізм та шаблони GoF (наприклад, Strategy).

#### Недоліки/Обмеження (Cons/Trade-offs)

1. **Складність Інтеграції з ORM:** Якщо обрано Rich Domain Model (для High Cohesion), виникає складність мапінгу на реляційну базу даних. Цей підхід **вимагає** використання патерну **Data Mapper** (ORM, наприклад, Hibernate), оскільки простіші підходи (Active Record) не підтримують таку багату логіку.
2. **Початковий Оверхед Проектування:** Вимагає більшого часу та зусиль на початковому етапі декомпозиції, щоб правильно визначити експертів.
3. **Ризик "God Object":** Якщо один об'єкт накопичує занадто багато непов'язаної інформації та обов'язків, він може перетворитися на "Об'єкт-Бог", що нівелює переваги згуртованості.
4. **Складність Серіалізації:** Об'єкти з вбудованою бізнес-логікою та залежностями складніше серіалізувати та передавати по мережі, ніж прості DTO.

---

## Документація Патерну Проектування: GRASP: Polymorphism

### 1. Ім'я Патерну (Pattern Name)

**Polymorphism (Поліморфізм)**

Патерн Поліморфізм є оцінювальним (evaluative) принципом GRASP, який визначає, як обробляти пов'язані, але варіативні елементи на основі їхнього типу. Це один із трьох основних принципів ООП, поряд з інкапсуляцією та успадкуванням.

Використання терміна **"Поліморфізм"** у професійному діалозі миттєво комунікує про архітектурний намір: усунути явне розгалуження логіки (`if/else` або `switch`) та замінити його чистим поліморфним викликом, що значно підвищує читабельність коду та підтримує OCP. Фактично, кожен Enterprise-патерн, що використовується в курсі, реалізується через поліморфну поведінку.

### 2. Проблема (Problem)

**Проблема:** Як впоратися з альтернативними варіантами поведінки, які залежать від типу об'єкта, та як створити компоненти, які легко підключати (pluggable software components).

Ця проблема виникає, коли в системі необхідна певна операція (наприклад, розрахунок ціни, застосування комісії, обробка даних), але логіка її виконання суттєво варіюється залежно від конкретного типу даних або зовнішньої умови (наприклад, тип клієнта, тип продукту, країна оподаткування).

Традиційний процедурний підхід, який покладається на явне розгалуження (Explicit Branching) — масивні конструкції `if/else` або `switch` — призводить до критичних архітектурних порушень:

1. **Порушення OCP (Open/Closed Principle):** При додаванні нового типу або варіанту поведінки (наприклад, нового податкового правила) доводиться змінювати центральний метод, де знаходиться `switch`. Код стає крихким і закритим для розширення.
2. **Низька повторюваність (DRY):** Логіка перевірки типів та обробки дублюється в різних частинах системи, що ускладнює підтримку.
3. **Порушення Information Expert (GRASP):** Логіка обробки (наприклад, розрахунок площі фігури) виноситься в зовнішній сервіс, а не знаходиться в об'єкті, який володіє даними (`Shape`), спричиняючи "роздуття сервісів" (Service bloat).

### 3. Рішення (Solution)

**Ключова ідея:** Призначте відповідальність за визначення варіації поведінки тому типу (класу), для якого ця варіація відбувається, використовуючи поліморфні операції.

Замість того, щоб зовнішній клас (Клієнт) перевіряв тип і вирішував, яку процедуру викликати, Клієнт взаємодіє з абстракцією (інтерфейсом). Об'єкт-отримувач, завдяки механізму пізнього зв'язування, виконує свою унікальну реалізацію. Це досягається за допомогою **Strategy Pattern** (Стратегія), який дозволяє інкапсулювати кожен варіативний алгоритм в окремому класі та зробити ці класи взаємозамінними.

**Концептуальна основа:** Клієнт (наприклад, `PricingService`) залежить від інтерфейсу (`TaxCalculationStrategy`), а не від конкретних реалізацій (наприклад, `DomesticTaxStrategy` або `InternationalTaxStrategy`).

#### 3.1. UML Діаграма Класів (PlantUML)

Діаграма демонструє, як патерн Стратегія, реалізований через Поліморфізм, усуває необхідність умовного розгалуження логіки оподаткування в `PricingService`.

```puml
@startuml
!pragma layout smetana
hide circle

interface TaxCalculationStrategy {
    + BigDecimal calculateTax(BigDecimal price)
}

class PricingService {
    - TaxCalculationStrategy strategy
    + PricingService(strategy: TaxCalculationStrategy)
    + calculateFinalPrice(price: BigDecimal): TaxedItem
}

class DomesticTaxStrategy {
    + BigDecimal calculateTax(BigDecimal price)
}

class InternationalTaxStrategy {
    + BigDecimal calculateTax(BigDecimal price)
}

record TaxedItem {
    + BigDecimal price()
    + BigDecimal taxAmount()
    + BigDecimal finalPrice()
}

' Зв'язки
' 1. Імплементація: Конкретні стратегії реалізують інтерфейс
DomesticTaxStrategy <|.. TaxCalculationStrategy
InternationalTaxStrategy <|.. TaxCalculationStrategy

' 2. Композиція/Агрегація: Сервіс (Контекст) містить посилання на Стратегію (DIP)
PricingService *-- TaxCalculationStrategy : uses >

' 3. Залежність: Результат
PricingService .right.> TaxedItem : creates >

' Коментарі
note top of TaxCalculationStrategy: Stable Interface (DIP, Protected Variations)
note right of PricingService: Context (GRASP: Controller/Service Layer)\nDelegates variable behavior to Strategy

@enduml
```

#### 3.2. Псевдокод (Pseudocode)

Псевдокод ілюструє, як `PricingService` делегує виконання варіативного алгоритму розрахунку податку ін'єктованому об'єкту `Strategy`, використовуючи поліморфний метод `calculateTax`.

```
// Контекст (PricingService)
class PricingService
    private Strategy: TaxCalculationStrategy // Залежність через інтерфейс

    method calculateFinalPrice(basePrice: BigDecimal): TaxedItem
        // Жодного if/else або switch, лише поліморфний виклик
        tax = Strategy.calculateTax(basePrice)
        finalPrice = basePrice + tax
        return new TaxedItem(basePrice, tax, finalPrice)
    end method
end class

// Стратегія (TaxCalculationStrategy)
interface TaxCalculationStrategy
    method calculateTax(price: BigDecimal): BigDecimal
end interface

// Конкретна реалізація (DomesticTaxStrategy)
class DomesticTaxStrategy implements TaxCalculationStrategy
    method calculateTax(price: BigDecimal): BigDecimal
        return price * 0.20 // 20%
    end method
end class
```

#### 3.3. Приклад Коду (Java Implementation)

```java
import java.math.BigDecimal;
import java.util.Objects;

// 1. Domain/Abstraction Layer (DIP & OCP)
// Абстракція для поліморфної поведінки
public interface TaxCalculationStrategy {
    BigDecimal calculateTax(BigDecimal price);
}

// Value Object (Java 21 Record for Immutability)
public record TaxedItem(
        BigDecimal price,
        BigDecimal taxAmount,
        BigDecimal finalPrice
) {
    public TaxedItem {
        Objects.requireNonNull(price);
        Objects.requireNonNull(taxAmount);
        Objects.requireNonNull(finalPrice);
    }
}

// 2. Concrete Strategy Implementations
public class DomesticTaxStrategy implements TaxCalculationStrategy {
    private static final BigDecimal DOMESTIC_RATE = new BigDecimal("0.20"); // 20%

    @Override
    public BigDecimal calculateTax(BigDecimal price) {
        // Логіка, специфічна для цього типу (Information Expert)
        return price.multiply(DOMESTIC_RATE);
    }
}

public class InternationalTaxStrategy implements TaxCalculationStrategy {
    private static final BigDecimal INTERNATIONAL_RATE = new BigDecimal("0.05"); // 5%

    @Override
    public BigDecimal calculateTax(BigDecimal price) {
        return price.multiply(INTERNATIONAL_RATE);
    }
}

// 3. Application/Service Layer (Context/Controller)
// Залежить від абстракції (TaxCalculationStrategy)
public class PricingService {
    private final TaxCalculationStrategy strategy; // DIP: Конструкторна ін'єкція

    // Конструкторна ін'єкція — обов'язкова вимога DIP
    public PricingService(TaxCalculationStrategy strategy) {
        this.strategy = strategy;
    }

    // Метод, який делегує варіативну поведінку
    public TaxedItem calculateFinalPrice(BigDecimal basePrice) {
        // Жодного 'if/else' чи 'switch'
        var tax = strategy.calculateTax(basePrice);
        var finalPrice = basePrice.add(tax);

        return new TaxedItem(basePrice, tax, finalPrice);
    }
}
```

#### 3.4. Покрокова Інструкція (How to Implement)

1. **Визначити Інтерфейс (Абстракцію):** Створіть спільний інтерфейс (наприклад, `TaxCalculationStrategy`), який оголошує єдиний поліморфний метод (наприклад, `calculateTax()`). Цей інтерфейс повинен бути максимально стабільним (Protected Variations).
2. **Створити Конкретні Класи Стратегій:** Для кожного варіанту поведінки (наприклад, `DomesticTaxStrategy`, `InternationalTaxStrategy`) створіть окремий клас, який реалізує інтерфейс Стратегії. У цих класах інкапсулюйте логіку, специфічну для цього типу (Information Expert).
3. **Визначити Контекст (Клієнт):** Визначте клас, який буде використовувати варіативний алгоритм (наприклад, `PricingService`). Цей клас є Контекстом, він залежить від абстракції Стратегії.
4. **Впровадити DIP:** Використовуйте **Конструкторну Ін'єкцію** для передачі об'єкта Стратегії в Контекст. Це гарантує, що Контекст залежить лише від інтерфейсу, а не від конкретної реалізації (Low Coupling).
5. **Делегувати Виконання:** Замініть усі умовні блоки (`if/else` або `switch`) у Контексті на прямий виклик поліморфного методу через об'єкт Стратегії (`strategy.calculateTax(...)`).
6. **Управління Об'єктами:** На рівні Composition Root (зазвичай, в Application Layer) створіть та оберіть потрібну конкретну Стратегію, а потім ін'єктуйте її в Контекст.

### 4. Наслідки (Consequences)

#### Переваги (Pros)

1. **Стійкість до змін (OCP):** Можливість додавати нові варіанти поведінки (нові податкові стратегії) без модифікації існуючого клієнтського коду (`PricingService`). Код відкритий для розширення, але закритий для модифікації.
2. **Низька зв'язаність (Low Coupling):** Клієнтський код залежить лише від абстракції Стратегії, а не від її конкретних класів, що підвищує модульність та повторне використання.
3. **Висока згуртованість (High Cohesion):** Логіка, що змінюється залежно від типу (алгоритму), інкапсульована в самому типі (класі Стратегії), відповідно до принципу Information Expert.
4. **Усунення умовних виразів:** Заміна громіздких `if/else` або `switch` на чистий поліморфний виклик значно підвищує читабельність.

#### Недоліки/Обмеження (Cons/Trade-offs)

1. **Збільшення складності структури:** Впровадження ієрархії Стратегій та інтерфейсу вимагає створення більшої кількості класів, що може здаватися надлишковим (over-engineering) для дуже простих, рідко змінюваних задач.
2. **Потреба у гнучкій ініціалізації:** Клієнтський код (або IoC-контейнер) повинен мати логіку для вибору та інстанціювання правильного об'єкта Стратегії, що переносить відповідальність за вибір алгоритму на Context.
3. **Залежність від успадкування/імплементації:** Патерн вимагає створення ієрархії, яка, якщо її неправильно спроектувати, може призвести до порушення Принципу Підстановки Лісков (LSP).

---

## Документація Патерну Проектування: GRASP: Protected Variations

### 1. Ім'я Патерну (Pattern Name)

**Protected Variations (Захист від Варіацій)**

Цей патерн є фундаментальним принципом **GRASP (General Responsibility Assignment Software Patterns/Principles)**. У професійному діалозі використання цього терміну миттєво вказує на стратегію ізоляції коду від нестабільності, створюючи стабільний інтерфейс навколо передбачуваних точок змін (наприклад, інтеграції, платформи, алгоритму). Його застосування є тактичною реалізацією **Принципу Відкритості/Закритості (OCP)** та **Принципу Інверсії Залежностей (DIP)**.

### 2. Проблема (Problem)

Проблема виникає, коли частини системи, які є передбачувано **нестабільними** (наприклад, зовнішні платіжні API, різні алгоритми оподаткування або залежності від конкретної хмарної платформи), викликаються високоабстрактними модулями (наприклад, основним сервісом бізнес-логіки) безпосередньо.

Якщо високоабстрактний модуль має пряму залежність від конкретного, нестабільного компонента, це призводить до:

1. **Високої Зв'язаності (High Coupling):** Будь-яке оновлення або зміна в нестабільному компоненті (наприклад, зміна сигнатури зовнішнього API) вимагає модифікації високолевельних класів, які від нього залежать.
2. **Порушення OCP:** Основна бізнес-логіка (що має бути закритою для модифікації) стає "відкритою для модифікації" кожного разу, коли додається нова варіація (наприклад, новий спосіб оплати або новий податковий розрахунок), що призводить до крихкості системи.

Критична проблема, яку вирішує патерн: **Як спроектувати об'єкти та підсистеми таким чином, щоб варіації або нестабільність в одних елементах не чинили небажаного впливу на інші елементи системи?**.

### 3. Рішення (Solution)

Ключова ідея полягає у **визначенні точок передбачуваної нестабільності** та **створенні навколо них стабільного інтерфейсу (абстракції)**. Високорівневий компонент (клієнт) повинен мати залежність виключно від цієї стабільної абстракції, а не від її конкретних реалізацій.

Це досягається шляхом:

1. **Створення стабільного інтерфейсу:** Визначення спільного інтерфейсу (наприклад, `PaymentStrategy`), який представляє єдиний, незмінний контракт для всіх варіацій.
2. **Використання Поліморфізму:** Створення конкретних класів (`CreditCardStrategy`, `PayPalStrategy`), які реалізують цей інтерфейс, інкапсулюючи унікальну логіку варіації.
3. **Інверсія Залежностей (DIP):** Клієнтський клас (`PaymentService`) отримує залежність через конструкторну ін'єкцію, працюючи лише з інтерфейсом `PaymentStrategy`.

Це гарантує, що додавання нової варіації (наприклад, `AlipayStrategy`) не вимагає жодних змін у клієнтському коді, задовольняючи OCP.

#### 3.1. UML Діаграма Класів (PlantUML)

Діаграма ілюструє, як `PaymentService` (захищений елемент) ізолюється від конкретних механізмів оплати (точки варіації) за допомогою інтерфейсу `PaymentStrategy`.

```plantuml
@startuml
skinparam ClassAttributeIconSize 0
skinparam packageStyle rectangle

!define Interface interface
!define Record record
!define Class class

package "1. Application Layer (Client)" {
    Class PaymentService {
        - paymentStrategy: PaymentStrategy
        + PaymentService(strategy: PaymentStrategy)
        + handlePayment(amount: BigDecimal): PaymentResult
    }
}

package "2. Domain Layer (Abstraction)" {
    Interface PaymentStrategy << Stable Interface >> {
        + process(amount: BigDecimal): PaymentResult
    }
    Record PaymentResult << Value Object >>
    
    PaymentService "1" *-- "1" PaymentStrategy : depends on (DIP)
}

package "3. Infrastructure Layer (Instability / Variations)" {
    Class CreditCardStrategy {
        + process(amount: BigDecimal): PaymentResult
    }
    Class PayPalStrategy {
        + process(amount: BigDecimal): PaymentResult
    }
    
    CreditCardStrategy .up.|> PaymentStrategy
    PayPalStrategy .up.|> PaymentStrategy
}

note left of PaymentService
  **Protected Element**
  //Захищений від змін у стратегіях (OCP)//
end note

note right of PaymentStrategy
  **Point of Protection**
  //Стабільний контракт//
end note
@enduml
```

#### 3.2. Псевдокод (Pseudocode)

Псевдокод демонструє, що `PaymentService` не містить умовних операторів для вибору алгоритму, а делегує виконання поліморфному об'єкту `PaymentStrategy`.

```
КЛАС PaymentService:
    // Залежність впроваджується через конструктор (DIP)
    ПОЛЕ strategy: PaymentStrategy 
    
    МЕТОД handlePayment(amount: BigDecimal): PaymentResult
        // 1. Core Logic (Валідація)
        ЯКЩО amount < 0 ТО
            КИДАТИ NewDomainException("Amount is negative")
        КІНЕЦЬ ЯКЩО
        
        // 2. Делегування: Виклик на стабільному інтерфейсі
        result = this.strategy.process(amount)
        
        // 3. Повернення результату
        ПОВЕРНУТИ result
    КІНЕЦЬ МЕТОДУ
КІНЕЦЬ КЛАСУ

ІНТЕРФЕЙС PaymentStrategy:
    // Спільний інтерфейс для всіх варіацій
    МЕТОД process(amount: BigDecimal): PaymentResult
КІНЕЦЬ ІНТЕРФЕЙСУ
```

#### 3.3. Приклад Коду (Java Implementation)

```java
import java.math.BigDecimal;

// 1. Domain Layer (Abstraction & Value Objects)

public record PaymentResult(String status, String transactionId) {
    public boolean isSuccessful() {
        return "SUCCESS".equals(status);
    }
}

public interface PaymentStrategy {
    PaymentResult process(BigDecimal amount);
}

// 2. Infrastructure Layer (Variations)

public class CreditCardStrategy implements PaymentStrategy {
    @Override
    public PaymentResult process(BigDecimal amount) {
        // Логіка, специфічна для зовнішнього Credit Card API (точка нестабільності)
        System.out.printf("Processing Credit Card payment for: %.2f%n", amount);
        // Інкапсуляція складності
        return new PaymentResult("SUCCESS", "CC_" + System.currentTimeMillis());
    }
}

public class PayPalStrategy implements PaymentStrategy {
    @Override
    public PaymentResult process(BigDecimal amount) {
        // Логіка, специфічна для PayPal API
        if (amount.compareTo(new BigDecimal("1000")) > 0) {
            return new PaymentResult("DECLINED", "MAX_LIMIT");
        }
        System.out.printf("Processing PayPal payment for: %.2f%n", amount);
        return new PaymentResult("SUCCESS", "PP_" + System.currentTimeMillis());
    }
}

// 3. Application Layer (Protected Element / Client)

public class PaymentService {
    // Жорстка залежність (DIP) лише від абстракції, а не від конкретного класу
    private final PaymentStrategy paymentStrategy; 

    // Конструкторна Ін'єкція (DIP Mandatory)
    public PaymentService(PaymentStrategy paymentStrategy) {
        this.paymentStrategy = paymentStrategy;
    }

    // Метод залишається СТАБІЛЬНИМ (OCP), незалежно від додавання нових стратегій
    public PaymentResult handlePayment(BigDecimal amount) {
        if (amount.compareTo(BigDecimal.ZERO) < 0) {
            throw new IllegalArgumentException("Amount cannot be negative.");
        }
        
        // Делегування до стабільного інтерфейсу PaymentStrategy
        return paymentStrategy.process(amount); 
    }
    
    // Приклад використання в клієнтському коді:
    public static void main(String[] args) {
        // Клієнт обирає конкретну стратегію
        PaymentService creditCardService = new PaymentService(new CreditCardStrategy());
        System.out.println(creditCardService.handlePayment(new BigDecimal("50.00")));
        
        PaymentService paypalService = new PaymentService(new PayPalStrategy());
        System.out.println(paypalService.handlePayment(new BigDecimal("1500.00"))); // Declined due to internal logic
    }
}
```

#### 3.4. Покрокова Інструкція (How to Implement)

Для успішного впровадження патерну Protected Variations, використовуючи Стратегію як тактичний інструмент, слід виконати наступні кроки:

1. **Ідентифікація Варіації:** Чітко визначте ту частину системи, яка є нестабільною або схильною до частих змін (наприклад, логіка виклику різних зовнішніх API).
2. **Створення Інтерфейсу Абстракції (Strategy Interface):** Оголосіть стабільний інтерфейс (наприклад, `PaymentStrategy`), який декларує єдиний контракт, необхідний клієнту.
3. **Імплементація Конкретних Варіацій:** Створіть окремі класи для кожної можливої варіації (наприклад, `CreditCardStrategy`, `PayPalStrategy`), які реалізують цей інтерфейс, інкапсулюючи унікальну низькоррівневу логіку.
4. **Створення Захищеного Клієнта (Context):** Створіть клас, який є клієнтом (наприклад, `PaymentService`) і містить основну, стабільну бізнес-логіку.
5. **Впровадження Залежностей (DIP):** У класі-клієнті використовуйте **Конструкторну Ін'єкцію** для отримання залежності `PaymentStrategy`. Це гарантує, що клієнт залежить від абстракції, а не від конкретної реалізації.
6. **Делегування:** Замініть у клієнтському коді всі умовні оператори (if/switch), які раніше перевіряли тип або обирали алгоритм, на прямий поліморфний виклик методу через об'єкт-абстракцію (`strategy.process(amount)`).

### 4. Наслідки (Consequences)

#### Переваги (Pros)

1. **Стійкість до змін (OCP):** Основна бізнес-логіка (`PaymentService`) не потребує модифікації, коли додаються нові варіації (нові платіжні системи), оскільки вона залежить від стабільного інтерфейсу. Код відкритий для розширення, але закритий для модифікації.
2. **Низька Зв'язаність (Low Coupling):** Модулі залежать від абстракцій (інтерфейсів), а не від конкретних класів, що значно підвищує гнучкість системи та спрощує рефакторинг.
3. **Розділення Відповідальності (SRP/High Cohesion):** Логіка високого рівня відокремлюється від деталей низькорівневої платформи. Класи, що реалізують конкретні механізми (стратегії), сфокусовані на своїх вузьких завданнях.
4. **Спрощення Тестування:** Завдяки стабільному інтерфейсу, залежності можна легко підміняти заглушками (Mocks або Stubs) у юніт-тестах, ізолюючи тестування бізнес-логіки від інфраструктурних викликів.

#### Недоліки/Обмеження (Cons/Trade-offs)

1. **Збільшення Складності Структури:** Введення додаткових інтерфейсів, абстрактних класів та конкретних реалізацій збільшує загальну кількість артефактів. Для дуже простих, статичних задач це може бути **надмірним ускладненням (over-engineering)**.
2. **Жорсткість Абстракції:** Якщо сам інтерфейс, який захищає систему, потребує зміни (наприклад, додавання обов'язкового параметра до `process`), доведеться модифікувати всі його конкретні реалізації, що частково порушує OCP на цьому рівні. Тому абстракції мають бути максимально стабільними.
3. **Додатковий Рівень Непрямого Зв'язку (Indirection):** Кожен виклик проходить через додатковий об'єкт (стратегію), що трохи ускладнює відстеження потоку виконання.

---

## Документація Патерну Проектування: GRASP: Pure Fabrication

### 1. Ім'я Патерну (Pattern Name)

**Pure Fabrication (Чиста Вигадка)**

Патерн "Чиста Вигадка" — це один із дев'яти фундаментальних принципів GRASP (General Responsibility Assignment Software Patterns/Principles). Його назва слугує спільним терміном у професійному діалозі, дозволяючи архітекторам швидко ідентифікувати класи, які були **штучно створені** для виконання певного набору обов'язків, не пов'язаних безпосередньо з об'єктами предметної області.

Використання терміна "Чиста Вигадка" (наприклад, для Репозиторіїв або Сервісних Шахр) одразу комунікує про архітектурний намір: виділити технічну або допоміжну логіку в окремий клас, щоб зберегти **Високу Згуртованість (High Cohesion)** та **Низьку Зв'язаність (Low Coupling)** в основній Доменній Моделі.

### 2. Проблема (Problem)

Основна проблема, яку вирішує патерн, виникає, коли обов'язки не можуть бути логічно призначені жодному об'єкту Доменного шару згідно з принципом **Інформаційний Експерт (Information Expert)**.

Наприклад, обов'язки, пов'язані з **персистентністю (Persistence)**, логуванням, безпекою чи викликом зовнішніх API, не мають сенсу бути частиною доменного об'єкта `Order` (Замовлення). Якщо ми призначимо такі "чужорідні" обов'язки існуючому доменному об'єкту (наприклад, додамо метод `Order.saveToDatabase()`), це призведе до:

1. **Порушення Принципу Єдиної Відповідальності (SRP) / Низької Згуртованості (Low Cohesion):** Доменний об'єкт буде перевантажений не пов'язаними між собою обов'язками (бізнес-правила + логіка персистентності), що робить його важким для розуміння та підтримки.
2. **Високої Зв'язаності (High Coupling):** Доменний об'єкт почне залежати від інфраструктурних деталей (SQL, JDBC, ORM, Connection Pool), що ускладнює тестування, ізоляцію та зміну бази даних.

Патерн вирішує, куди призначити відповідальність, щоб уникнути цих критичних порушень, коли Принцип Інформаційного Експерта не може бути застосований.

### 3. Рішення (Solution)

Рішення полягає у створенні **штучного класу (Pure Fabrication)**, який не представляє концепцію предметної області, але якому призначається набір високо згуртованих обов'язків.

Цей клас-вигадка діє як посередник або спеціалізований механізм для виконання технічних операцій. У контексті корпоративних додатків, Чиста Вигадка часто реалізується як:

*   **Репозиторій (Repository):** Інкапсулює логіку доступу до даних, ізолюючи Домен від SQL/ORM.
*   **Сервісний Шар (Service Layer / Controller):** Оркеструє роботу Доменних Об'єктів та Репозиторіїв, виступаючи транзакційним кордоном, а не місцем для зберігання бізнес-логіки.
*   **Фабрики або Логери (Factory, Logger):** Класи, створені для підтримки інкапсульованої допоміжної функціональності.

Застосування Pure Fabrication дозволяє підтримувати **Rich Domain Model (Багату Доменну Модель)**, де бізнес-логіка (наприклад, `Order.calculateTotal()`) залишається в сутності (Information Expert), а інфраструктурна логіка (`save()`) винесена у Вигадку. Цей механізм також підтримує **Непряме Спрямування (Indirection)** та **Принцип Інверсії Залежностей (DIP)**.

#### 3.1. UML Діаграма Класів (PlantUML)

Наведена UML-діаграма ілюструє використання патерну Pure Fabrication у ролі Репозиторію (`JdbcOrderRepository`) для ізоляції доменного об’єкта `Order` від деталей бази даних.

```plantuml
@startuml
!pragma layout smetana
title GRASP: Pure Fabrication (Repository Pattern)

interface OrderRepository {
    + findById(id: UUID): Optional<Order>
    + save(order: Order)
}

class Order << (E, #AAFFAA) Entity >> {
    - id: UUID
    - status: Status
    - items: List<LineItem>
    + calculateTotal(): BigDecimal
    + ship()
}

class JdbcOrderRepository << (F,#FFCCAA) Pure Fabrication >> {
    - dataSource: DataSource
    + findById(id: UUID): Optional<Order>
    + save(order: Order)
}

class OrderService << (C,#ADD1B2) Controller >> {
    - repository: OrderRepository
    - log: Logger
    + placeOrder(dto: OrderRequest)
}

OrderService --> OrderRepository : uses (DIP)
OrderService -> Order : delegates business logic (IE)
OrderRepository <|.. JdbcOrderRepository : "implements"
JdbcOrderRepository --> Order : "maps data to/from"

note bottom of Order #lightgreen
  **Information Expert (Domain Logic):**
  - calculateTotal()
  - ship()
end note

note right of JdbcOrderRepository #pink
  **Pure Fabrication (Infrastructure):**
  Isolates persistence/SQL logic.
  Focuses exclusively on I/O (High Cohesion).
end note

@enduml
```

#### 3.2. Псевдокод (Pseudocode)

Псевдокод демонструє, як **Контролер (OrderService)** делегує бізнес-логіку **Експерту (Order)**, а Pure Fabrication (**JdbcOrderRepository**) виконує технічну функцію збереження.

```pseudocode
// 1. Domain Entity (Information Expert)
class Order {
    field Status status;
    field List<LineItem> items;

    method calculateTotal() {
        // Business Rule: Logic stays here
        return items.sum(item.getPrice() * item.getAmount());
    }
}

// 2. Pure Fabrication (Repository Implementation)
class JdbcOrderRepository implements OrderRepository {
    // Highly cohesive persistence logic, violates domain rules.
    
    method save(Order order) {
        // 1. Map Order object to SQL/parameters.
        // 2. Execute UPDATE or INSERT query on Database.
        // This is necessary infrastructure work.
    }
}

// 3. Service Layer (Controller)
class OrderService {
    field OrderRepository repository; // DIP via Interface

    method processShipment(UUID orderId) {
        Order order = repository.findById(orderId);
        
        // Coordination / Orchestration
        if (order.isPresent()) {
            order.get().ship(); // Delegation of core logic to IE
            repository.save(order.get()); // Delegation of persistence to Pure Fabrication
        }
    }
}
```

#### 3.3. Приклад Коду (Java Implementation)

```java
package com.architect.domain.model;

import java.math.BigDecimal;
import java.util.List;
import java.util.UUID;
import java.util.Optional;
import java.util.Collections;

// Domain Entity (Information Expert)
// Contains state and business behavior (Rich Domain Model)
public class Order {
    private final UUID id;
    private OrderStatus status;
    private final List<LineItem> items;

    // Factory method (Creator pattern) or Constructor Injection
    public Order(UUID id, OrderStatus status, List<LineItem> items) {
        this.id = id;
        this.status = status;
        this.items = Collections.unmodifiableList(items);
    }

    // Business Logic Method (Information Expert Principle)
    public BigDecimal calculateTotal() {
        // Logic should reside in the class that holds the data.
        return items.stream()
                .map(LineItem::getSubtotal)
                .reduce(BigDecimal.ZERO, BigDecimal::add);
    }

    // Business Logic to change state
    public void markAsShipped() {
        if (this.status != OrderStatus.READY_FOR_SHIPMENT) {
            throw new IllegalStateException("Order must be READY_FOR_SHIPMENT to ship.");
        }
        this.status = OrderStatus.SHIPPED;
    }

    // Getters for external access (minimal exposure)
    public UUID getId() { return id; }
    public OrderStatus getStatus() { return status; }
    // ...
}

// Value Object (Immutable Data Carrier)
record LineItem(Product product, int quantity) {
    public BigDecimal getSubtotal() {
        return product.price().multiply(new BigDecimal(quantity));
    }
}

// Domain Abstraction (Interface)
// Defined in the Domain Layer (DIP)
public interface OrderRepository {
    Optional<Order> findById(UUID id);
    void save(Order order);
}

// -----------------------------------------------------------
// Infrastructure Layer (Pure Fabrication Implementation)
// -----------------------------------------------------------

package com.architect.infrastructure.persistence;

import com.architect.domain.model.Order;
import com.architect.domain.repository.OrderRepository;
import java.util.Optional;
import java.util.UUID;
import javax.sql.DataSource; // Dependency on Infrastructure

// Pure Fabrication (JdbcOrderRepository): Created artificially to handle Persistence I/O.
// Violates SRP in abstract terms, but achieves High Cohesion for I/O logic.
public class JdbcOrderRepository implements OrderRepository {

    private final DataSource dataSource; // Constructor Injection (DIP)

    // DIP: Injected Infrastructure dependency
    public JdbcOrderRepository(DataSource dataSource) {
        this.dataSource = dataSource;
    }

    @Override
    public Optional<Order> findById(UUID id) {
        // SQL code goes here, converting ResultSet -> Order
        return Optional.empty(); // Stub
    }

    @Override
    public void save(Order order) {
        // Logic to map Order fields to INSERT/UPDATE SQL statement
        // Example: preparedStatement.executeUpdate("UPDATE ORDERS SET status = ? WHERE id = ?");
        System.out.printf("PERSISTENCE: Saving Order %s with status %s%n", order.getId(), order.getStatus());
    }
}
```

#### 3.4. Покрокова Інструкція (How to Implement)

Для успішного впровадження патерну **Чиста Вигадка** у ролі **Репозиторію**, дотримуйтесь наступної архітектурної послідовності:

1. **Визначте Основні Доменні Обов'язки (IE/Rich Domain Model):** Ідентифікуйте класи, які є Інформаційними Експертами (наприклад, `Order`, `LineItem`). Переконайтеся, що вся бізнес-логіка, валідація та інваріанти інкапсульовані в цих об'єктах.
2. **Виокремте Чужорідні Обов'язки:** Визначте операції, які не є частиною домену (Persistence, API Access, I/O). Ці обов'язки потребують Pure Fabrication.
3. **Створіть Абстракцію (Інтерфейс):** Оголосіть інтерфейс для Pure Fabrication в Доменному шарі (наприклад, `OrderRepository`). Цей інтерфейс представляє стабільний контракт для інфраструктури, що забезпечує **DIP**.
4. **Створіть Клас-Вигадку (Pure Fabrication Class):** Реалізуйте конкретний клас (наприклад, `JdbcOrderRepository`), який імплементує цей інтерфейс. Цей клас повинен містити виключно логіку, пов'язану з його сфокусованою технічною відповідальністю (High Cohesion).
5. **Розрив Зв'язків (Low Coupling):** Переконайтеся, що клас-Вигадка залежить від низькорівневих інфраструктурних компонентів (наприклад, `DataSource`), але Доменний шар і Сервісний шар залежать лише від абстракції (`OrderRepository`).
6. **Впровадьте Контролер (Service Layer):** Створіть `OrderService`, який приймає `OrderRepository` через конструкторну ін'єкцію. Цей Контролер повинен **оркеструвати** виклики: він викликає `OrderRepository.findById()`, делегує бізнес-правила доменному об'єкту (`order.markAsShipped()`), а потім викликає `OrderRepository.save()`.

### 4. Наслідки (Consequences)

#### Переваги (Pros)

1. **Дотримання SRP та Висока Згуртованість (High Cohesion):** Класи домену залишаються сфокусованими виключно на бізнес-правилах, а інфраструктурні деталі винесені в спеціалізований клас-Вигадку, що відповідає Принципу Єдиної Відповідальності.
2. **Низька Зв'язаність (Low Coupling) та DIP:** Доменний шар ізольований від інфраструктури (SQL, JDBC). Завдяки DIP (використання інтерфейсу Репозиторію), можна легко підміняти реалізацію сховища (наприклад, з SQL на NoSQL або In-Memory для тестування) без зміни основної бізнес-логіки.
3. **Підтримка Rich Domain Model:** Патерн дозволяє повноцінно використовувати об'єктно-орієнтовані принципи, інкапсулюючи поведінку в об'єктах (Information Expert), замість того, щоб створювати "анемічні доменні моделі".
4. **Повторне Використання:** Класи-Вигадки (як-от логери або фабрики) можуть бути легко повторно використані в різних модулях, оскільки вони мають чітко визначену, високо згуртовану мету.

#### Недоліки/Обмеження (Cons/Trade-offs)

1. **Збільшення Складності Структури:** Введення додаткових класів (інтерфейс + конкретна реалізація) збільшує загальну кількість артефактів у системі, що може бути надмірним (over-engineering) для дуже простих задач.
2. **Потреба у Маппінгу:** Клас-Вигадка, що функціонує як Data Mapper, повинен містити логіку перетворення (мапінгу) даних між об'єктами домену та форматом сховища (наприклад, перетворення `Order` на `ResultSet` і навпаки).
3. **Необхідність Узгодження:** Зміни в Доменній Моделі (наприклад, додавання нового поля) вимагатимуть синхронної модифікації коду в класі-Вигадці (Репозиторії), щоб забезпечити коректне збереження.
4. **Обмеження для Simple Domain Model:** Якщо система використовує Simple Domain Model (Entity без поведінки) та Service Layer, виділення окремої Pure Fabrication (Repository) вже не є настільки драматичним, але для Rich Domain Model це необхідність.

---

## Документація Патерну Проектування: GRASP: Indirection

### 1. Ім'я Патерну (Pattern Name)

**Indirection (Непряме Спрямування або Посередництво)**.

Патерн Непрямого Спрямування є тактичним засобом для зменшення залежностей між елементами шляхом введення посередника (інтермедіату). У контексті Enterprise-архітектури, це ім'я слугує спільним терміном для опису механізмів, які відокремлюють клієнта від прямої взаємодії з виконавцем, зокрема це стосується використання інтерфейсів (**DIP**) та архітектурних шарів (**Layers**). Використання стандартизованих назв патернів, як-от "Непряме Спрямування", забезпечує спільну мову (Speaking Code) в команді, що критично важливо для розуміння намірів архітектора.

### 2. Проблема (Problem)

Проблема, яку вирішує Непряме Спрямування, полягає у **високій зв'язності (High Coupling)** між двома або більше елементами системи.

Якщо об'єкт A (Клієнт) викликає методи об'єкта B (Виконавець) безпосередньо, об'єкт A стає сильно залежним від конкретної реалізації об'єкта B. Ця пряма залежність призводить до наступних негативних наслідків, які ми, як архітектори, повинні рішуче усувати:

1. **Крихкість системи:** Будь-яка зміна в реалізації об'єкта B (наприклад, зміна сигнатури методу, додавання або видалення залежностей) вимагає зміни в коді об'єкта A (Клієнта).
2. **Неможливість повторного використання:** Об'єкт A не може бути легко використаний з іншим виконавцем без його модифікації.
3. **Порушення OCP та DIP:** Пряма залежність від конкретних класів порушує Принцип Відкритості/Закритості (OCP) та Принцип Інверсії Залежностей (DIP), оскільки залежність іде від конкретики.

Патерн вирішує, **як уникнути прямої зв'язаності** між елементами, щоб мінімізувати вплив змін у залежних компонентах.

### 3. Рішення (Solution)

Рішення полягає у призначенні відповідальності за посередництво (mediation) між об'єктами A та B **проміжному об'єкту (Mediator)**.

Проміжний об'єкт бере на себе відповідальність за отримання запиту від клієнта і його делегування кінцевому виконавцю. Це забезпечується через використання абстракцій (інтерфейсів), таким чином, що Клієнт (A) взаємодіє лише з інтерфейсом Посередника, а Посередник делегує роботу, мінімізуючи пряму зв'язаність. Це є тактичним проявом DIP: ми залежимо від абстракцій, а не від конкретних реалізацій.

Типові GoF патерни, що використовують Непряме Спрямування: **Decorator**, **Proxy**, **Adapter**, **Facade**, **Command**.

#### 3.1. UML Діаграма Класів (PlantUML)

Наступна діаграма демонструє, як об'єкт-посередник (NotificationMediator) використовується для відокремлення клієнтського контролера (ClientController) від конкретних служб сповіщень (EmailServiceImpl), залежність від яких інвертована через інтерфейс `NotificationService`.

```plantuml
@startuml
skinparam classAttributeIconSize 0

package Domain.Abstractions <<Rectangle>> {
    interface NotificationService {
        + send(event: NotificationEvent): void
    }
    record NotificationEvent {
        + recipient: String
        + message: String
    }
}

package Infrastructure.Persistence <<Database>> {
    class AuditServiceImpl implements AuditService {
        + log(event: NotificationEvent): void
    }
    class EmailServiceImpl implements NotificationService {
        + send(event: NotificationEvent): void
    }
}

package Application.Services <<Rectangle>> {
    class NotificationMediator << (F, #FF7700) Pure Fabrication >> {
        - service: NotificationService
        - auditService: AuditService
        + sendNotification(event: NotificationEvent): void
    }
    class ClientController {
        - mediator: NotificationMediator
        + handleUserAction(data: String): void
    }
}

ClientController -> NotificationMediator : uses (Indirection)
NotificationMediator --> NotificationService : delegates (DIP)
NotificationMediator --> AuditService : delegates

NotificationService <|.. EmailServiceImpl
AuditService <|.. AuditServiceImpl
@enduml
```

#### 3.2. Псевдокод (Pseudocode)

Псевдокод ілюструє, як **NotificationMediator** (Посередник) приймає запит, виконує допоміжну логіку (аудит), а потім делегує основну роботу виконавцю через абстрактний інтерфейс.

```pseudocode
// Компонент, який інкапсулює допоміжну логіку (Pure Fabrication)
CLASS NotificationMediator {
    PRIVATE service: NotificationService;
    PRIVATE audit: AuditService;

    // Інжекція залежностей через конструктор (DIP)
    CONSTRUCTOR(service, audit) {
        THIS.service = service;
        THIS.audit = audit;
    }

    // Метод, який використовує клієнт (Controller)
    PUBLIC METHOD sendNotification(event: NotificationEvent): VOID {
        // 1. Допоміжна логіка (Pure Fabrication, High Cohesion)
        THIS.audit.log(event);

        IF (event.recipient IS VALID) {
            // 2. Делегування до виконавця через інтерфейс (Indirection, Low Coupling)
            THIS.service.send(event);
        } ELSE {
            THROW new DomainException("Invalid recipient");
        }
    }
}

// Клієнт (Controller) залежить лише від Посередника
CLASS ClientController {
    PRIVATE mediator: NotificationMediator;

    PUBLIC METHOD handleUserAction(data: String): VOID {
        event = new NotificationEvent(data);
        
        // Виклик через Посередника (Indirection)
        THIS.mediator.sendNotification(event);
    }
}
```

#### 3.3. Приклад Коду (Java Implementation)

```java
// --- 1. Domain/Abstraction Layer ---
package domain.abstractions;

import java.util.Optional;

public record NotificationEvent(String recipient, String message) {
    public NotificationEvent {
        // Business logic/validation for Immutability and State
        if (recipient == null || recipient.isBlank() || message == null || message.isBlank()) {
            throw new IllegalArgumentException("Notification details must not be empty.");
        }
    }
}

public interface NotificationService {
    void send(NotificationEvent event);
}

public interface AuditService {
    void log(NotificationEvent event);
}

// --- 2. Infrastructure Layer (Concrete Implementations) ---
package infrastructure;

import domain.abstractions.AuditService;
import domain.abstractions.NotificationEvent;
import domain.abstractions.NotificationService;

// Чиста Вигадка для роботи з інфраструктурою (Persistence/I/O)
public class EmailServiceImpl implements NotificationService {
    @Override
    public void send(NotificationEvent event) {
        // Implementation logic for sending email (e.g., using JavaMailSender)
        System.out.printf("LOG: Sending email to %s: %s%n", event.recipient(), event.message());
    }
}

public class ConsoleAuditService implements AuditService {
    @Override
    public void log(NotificationEvent event) {
        // Separated concern: logging/auditing logic
        System.out.printf("AUDIT: Notification attempted for %s%n", event.recipient());
    }
}

// --- 3. Application/Service Layer (Indirection/Mediator) ---
package application.services;

import domain.abstractions.AuditService;
import domain.abstractions.NotificationEvent;
import domain.abstractions.NotificationService;

public class NotificationMediator {

    // DIP: Залежність від абстракцій (інтерфейсів)
    private final NotificationService service;
    private final AuditService auditService;

    // Конструкторна ін'єкція (DIP)
    public NotificationMediator(NotificationService service, AuditService auditService) {
        this.service = service;
        this.auditService = auditService;
    }

    public void sendNotification(NotificationEvent event) {
        // 1. Допоміжна логіка Посередника (Indirection logic)
        this.auditService.log(event);

        // 2. Делегування основної роботи (Indirection)
        this.service.send(event);
    }
}

// --- 4. Presentation Layer (Client) ---
package presentation;

import application.services.NotificationMediator;
import domain.abstractions.NotificationEvent;

public class ClientController {
    
    private final NotificationMediator mediator;

    // Конструкторна ін'єкція (DIP)
    public ClientController(NotificationMediator mediator) {
        this.mediator = mediator;
    }

    public void handleUserAction(String user, String content) {
        var event = new NotificationEvent(user, content);
        
        // Клієнт не знає, як саме буде відправлене повідомлення
        // або чи буде воно залоговане. Це приховано Посередником.
        this.mediator.sendNotification(event);
    }
}
```

#### 3.4. Покрокова Інструкція (How to Implement)

Імплементація Непрямого Спрямування (Indirection) через об'єкт-Посередник вимагає наступних кроків, щоб забезпечити **Low Coupling** та **DIP**:

1. **Визначте Точку Змін та Інтерфейс Виконавця:** Ідентифікуйте елемент, який є змінним або нестабільним (наприклад, служба Email). Створіть стабільний інтерфейс для нього (`NotificationService`), який буде контрактом для клієнтів.
2. **Створіть Інтерфейс Посередника:** Оголосіть інтерфейс або клас Посередника (`NotificationMediator`), який буде єдиною точкою входу для Клієнта.
3. **Імплементуйте Виконавця:** Створіть конкретну реалізацію (`EmailServiceImpl`), яка реалізує інтерфейс Виконавця (`NotificationService`). Цей клас належить до інфраструктурного шару (Persistence/I/O).
4. **Створіть Посередника (Pure Fabrication):** Реалізуйте клас `NotificationMediator` як **Чисту Вигадку**, яка не є частиною домену, а створена для архітектурних цілей.
5. **Впровадьте Залежності Посередника (DIP):** У `NotificationMediator` використовуйте **Конструкторну Ін'єкцію** для отримання посилань на всі необхідні абстракції (`NotificationService`, `AuditService`), забезпечуючи, що Посередник залежить від абстракцій, а не від конкретних класів.
6. **Централізуйте Логіку Посередництва:** У методах `NotificationMediator` розмістіть логіку координації (наприклад, виклик `AuditService.log()`) і делегуйте основну роботу виконавцю (`service.send()`), усуваючи пряму залежність між Клієнтом та Виконавцем.
7. **Налаштуйте Клієнта:** Переконайтеся, що Клієнтський код (наприклад, `ClientController`) залежить **виключно** від Посередника (`NotificationMediator`), а не від кінцевого виконавця, розриваючи пряму зв'язаність.

### 4. Наслідки (Consequences)

#### Переваги (Pros)

1. **Низька Зв'язаність (Low Coupling):** Патерн значно зменшує пряму залежність між кінцевими елементами. Клієнт (Controller) залежить лише від Посередника, а Посередник — від абстракцій, що мінімізує вплив змін.
2. **Підтримка DIP та OCP:** Введення інтерфейсів (абстракцій) як посередників є прямою імплементацією Принципу Інверсії Залежностей. Це забезпечує **OCP** (відкритість до розширення новим виконавцем, закритість до модифікації Клієнта).
3. **Висока Згуртованість (High Cohesion):** Дозволяє відокремити технічну логіку (аудит, перевірка контексту) у спеціалізований клас-посередник, дозволяючи основним компонентам зосередитися на своїй ключовій відповідальності.
4. **Захист від Варіацій (Protected Variations):** Посередник створює стабільний інтерфейс навколо точок нестабільності (наприклад, зовнішніх API).

#### Недоліки/Обмеження (Cons/Trade-offs)

1. **Збільшення Складності Структури:** Введення додаткового шару (Посередника та його інтерфейсу) збільшує загальну кількість класів, що може ускладнити початкове розуміння структури.
2. **Додатковий Рівень Виклику:** Кожен запит повинен пройти через додатковий об'єкт, що створює невеликі накладні витрати (хоча у сучасних JVM вплив мінімальний).
3. **Ризик "Роздутого Посередника" (God Object):** Існує ризик, що розробники почнуть розміщувати всю бізнес-логіку у Посереднику, перетворюючи його на God Object, який порушує SRP та High Cohesion. Посередник повинен займатися **координацією**, а не основною бізнес-логікою.

