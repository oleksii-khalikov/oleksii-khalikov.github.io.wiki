Нижче — надійний спосіб згенерувати унікальний ID формату `ABCYYMMDDXXXXXXX` з денним лічильником без гонок (race condition) в Oracle. Рішення базується на **атомарному інкременті в БД** під блокуванням рядка, тож коректно працює під високим паралелізмом і в кластері.

# 1) Схема БД та PL/SQL (рекомендовано)

Ідея: зберігати лічильник на день у окремій таблиці з PK `(prefix, id_date)`. PL/SQL-функція робить:

* обчислює «сьогодні» в заданій TZ,
* пробує прочитати рядок `FOR UPDATE`,
* якщо є — інкрементує; якщо ні — вставляє `1`,
* формує фінальний ID і повертає його.
  Уся логіка **в одній транзакції на БД** → відсутні гонки.

```sql
-- Таблиця лічильників на день
CREATE TABLE id_counters (
  prefix   VARCHAR2(3)   NOT NULL,
  id_date  DATE          NOT NULL, -- дата без часу (trunc)
  counter  NUMBER(7)     NOT NULL,
  CONSTRAINT pk_id_counters PRIMARY KEY (prefix, id_date)
);

-- Опціонально: приберемо «старі» лічильники з часом
-- CREATE INDEX ix_id_counters_date ON id_counters(id_date);

-- Функція повертає вже готовий ID (узгодженість дати/лічильника гарантується)
CREATE OR REPLACE FUNCTION next_business_id(
  p_prefix IN VARCHAR2,                  -- наприклад, 'ABC'
  p_tz     IN VARCHAR2 DEFAULT 'Europe/Warsaw'
) RETURN VARCHAR2
IS
  v_today        DATE;
  v_counter      NUMBER(7);
  v_id           VARCHAR2(3 + 2 + 2 + 2 + 7);
BEGIN
  -- «Сьогодні» у потрібній TZ, обрізаємо час
  v_today := TRUNC(CAST(SYSTIMESTAMP AT TIME ZONE p_tz AS DATE));

  BEGIN
    -- Блокуємо рядок на поточний день
    SELECT counter
      INTO v_counter
      FROM id_counters
     WHERE prefix  = p_prefix
       AND id_date = v_today
     FOR UPDATE;

    v_counter := v_counter + 1;

    UPDATE id_counters
       SET counter = v_counter
     WHERE prefix  = p_prefix
       AND id_date = v_today;

  EXCEPTION
    WHEN NO_DATA_FOUND THEN
      -- Перший запис за день
      v_counter := 1;
      INSERT INTO id_counters(prefix, id_date, counter)
      VALUES (p_prefix, v_today, v_counter);
  END;

  -- Формуємо ID у БД, щоб уникнути розсинхрону дати між JVM та БД опівночі
  v_id :=
      p_prefix
    || TO_CHAR(v_today, 'RRMMDD')     -- RR = 2-значний рік
    || LPAD(TO_CHAR(v_counter), 7, '0');

  RETURN v_id;
END;
/
```

> Переваги: немає гонок, один простий PK, легко масштабувати; дата та лічильник формуються в одному місці (БД), отже нема проблем у «перехід опівночі».

---

# 2) Java (Spring) — виклик генератора та збереження сутності

**Сутність:**

```java
import jakarta.persistence.*;
import java.time.LocalDateTime;

@Entity
@Table(name = "my_entity")
public class MyEntity {

    @Id
    private String id;

    private String name;

    private LocalDateTime creationTimestamp;

    // getters/setters
}
```

**Репозиторій:**

```java
import org.springframework.data.jpa.repository.JpaRepository;

public interface MyEntityRepository extends JpaRepository<MyEntity, String> {
}
```

**Сервіс з транзакцією:**

> Важливо: виклик БД-функції та `save()` йдуть в **одній** транзакції (узгоджене збереження; якщо транзакція відкочується — ID не «виписується» у вашу таблицю, але лічильник може збільшитися — це OK з точки зору унікальності).

```java
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.stereotype.Component;
import org.springframework.transaction.annotation.Transactional;

import java.time.LocalDateTime;
import java.util.Objects;

@Component
public class MyEntityService {

    private static final String PREFIX = "ABC";
    private static final String TZ = "Europe/Warsaw";

    private final JdbcTemplate jdbcTemplate;
    private final MyEntityRepository repository;

    public MyEntityService(JdbcTemplate jdbcTemplate, MyEntityRepository repository) {
        this.jdbcTemplate = jdbcTemplate;
        this.repository = repository;
    }

    // Отримуємо ID з БД-функції
    private String nextId() {
        // Виклик: ? := next_business_id(?, ?)
        return Objects.requireNonNull(
            jdbcTemplate.query(con -> {
                var cs = con.prepareCall("{ ? = call next_business_id(?, ?) }");
                cs.registerOutParameter(1, java.sql.Types.VARCHAR);
                cs.setString(2, PREFIX);
                cs.setString(3, TZ);
                return cs;
            }, cs -> {
                cs.execute();
                return cs.getString(1);
            })
        );
    }

    @Transactional
    public MyEntity create(String name) {
        String id = nextId();  // у тій самій транзакції
        MyEntity e = new MyEntity();
        e.setId(id);
        e.setName(name);
        e.setCreationTimestamp(LocalDateTime.now()); // або з TZ, якщо треба
        return repository.save(e);
    }
}
```

---

# 3) Чому це безпечно від гонок

* `SELECT ... FOR UPDATE` блокує **один** рядок лічильника для `(prefix, today)`, тож інкремент відбувається послідовно навіть при десятках/сотнях конкурентних потоків.
* Уся операція — в **одній транзакції** на БД.
* Формування `YYMMDD` виконується **в БД під тією ж TZ**, отже немає «роз’їзду» дати між JVM та Oracle під час переходу доби.

---

# 4) Альтернатива без PL/SQL (якщо політика забороняє SP)

Можна використати **оптимістичне блокування** на таблиці `id_counters` з JPA:

* зберегти сутність `IdCounter(prefix, idDate, value, @Version version)`,
* читати/оновлювати її в циклі з **retry** при `OptimisticLockException`.
  Це працює, але під високим навантаженням буде більше ретраїв і складніший код. Варіант з PL/SQL простіший і стабільніший.

---

# 5) Дрібні практичні поради

* Перевірте, що `counter` не перевищить 7 знаків за добу (до 9 999 999 записів/добу).
* За потреби очищайте `id_counters` від старих дат (наприклад, job щотижня).
* Якщо префікс коливається (не завжди `ABC`) — тримайте його параметром у функції та в коді.

---

Нижче — **Java-реалізація генератора** (без збережених процедур і без JPA), що працює через **JDBC**, використовує **оптимістичне блокування + retry** і формує ID у форматі `ABCYYMMDDXXXXXXX`.

Ідея: тримаємо в БД таблицю лічильників із унікальним ключем `(prefix, id_date)` і полем `version`. Для кожного виклику:

1. читаємо поточний рядок (counter, version);
2. пробуємо `UPDATE ... WHERE version=?`;
3. якщо `updateCount==1` — успіх; якщо `0` — хтось оновив раніше → **retry**;
4. якщо рядка ще немає — робимо `INSERT` початкового значення; якщо впали на унікальному ключі — **retry**.

> Це дає коректну роботу під високим паралелізмом та між кількома інстансами сервісу.

---

# Схема таблиці (для розуміння; логіка — виключно в Java)

```sql
CREATE TABLE id_counters (
  prefix   VARCHAR2(3)  NOT NULL,
  id_date  DATE         NOT NULL,         -- зберігаємо день (без часу)
  counter  NUMBER(7)    NOT NULL,
  version  NUMBER(10)   NOT NULL,
  CONSTRAINT pk_id_counters PRIMARY KEY (prefix, id_date)
);
```

---

# Код генератора (JDBC + оптимістичне блокування)

```java
import javax.sql.DataSource;
import java.sql.*;
import java.time.*;
import java.time.format.DateTimeFormatter;
import java.util.Objects;
import java.util.Random;

public class BusinessIdGenerator {

    private static final DateTimeFormatter DAY_FMT = DateTimeFormatter.ofPattern("yyMMdd");
    private static final ZoneId ZONE = ZoneId.of("Europe/Warsaw");

    private final DataSource dataSource;
    private final String prefix;
    private final int maxRetries;
    private final Random random = new Random();

    public BusinessIdGenerator(DataSource dataSource, String prefix) {
        this(dataSource, prefix, 30);
    }

    public BusinessIdGenerator(DataSource dataSource, String prefix, int maxRetries) {
        if (prefix == null || prefix.length() != 3 || !prefix.chars().allMatch(Character::isLetter)) {
            throw new IllegalArgumentException("prefix must be exactly 3 letters, e.g. 'ABC'");
        }
        this.dataSource = Objects.requireNonNull(dataSource);
        this.prefix = prefix.toUpperCase();
        this.maxRetries = maxRetries;
    }

    /** Генерує унікальний ідентифікатор формату ABCYYMMDDXXXXXXX. */
    public String nextId() {
        final LocalDate today = LocalDate.now(ZONE); // день у цільовій TZ
        final String yymmdd = DAY_FMT.format(today);

        int attempt = 0;
        while (true) {
            try (Connection con = dataSource.getConnection()) {
                con.setAutoCommit(false);
                con.setTransactionIsolation(Connection.TRANSACTION_READ_COMMITTED);

                Row row = selectRow(con, prefix, today);

                if (row == null) {
                    // Спроба створити перший лічильник за день
                    boolean inserted = tryInsertInitial(con, prefix, today);
                    if (inserted) {
                        con.commit();
                        long counter = 1L;
                        return formatId(prefix, yymmdd, counter);
                    } else {
                        // Хтось інший встиг вставити — ретрай
                        con.rollback();
                        backoff(++attempt);
                        continue;
                    }
                } else {
                    long newCounter = row.counter + 1;
                    boolean updated = tryUpdateOptimistic(con, prefix, today, row.version, newCounter);
                    if (updated) {
                        con.commit();
                        return formatId(prefix, yymmdd, newCounter);
                    } else {
                        // Версія змінилась — ретрай
                        con.rollback();
                        backoff(++attempt);
                        continue;
                    }
                }
            } catch (SQLTransientException e) {
                // Тимчасові збої (мережа, блокування) — ретрай із бекофом
                backoff(++attempt);
            } catch (SQLException e) {
                // Якщо це унікальний конфлікт під час insert — теж ретрай,
                // інакше пробросимо виняток.
                if (isUniqueConstraintViolation(e)) {
                    backoff(++attempt);
                } else {
                    throw new RuntimeException("Failed to generate ID", e);
                }
            }

            if (attempt >= maxRetries) {
                throw new IllegalStateException("Cannot generate ID after " + maxRetries + " retries");
            }
        }
    }

    // ===== JDBC helpers =====

    private Row selectRow(Connection con, String prefix, LocalDate date) throws SQLException {
        final String sql = "SELECT counter, version FROM id_counters WHERE prefix = ? AND id_date = ?";
        try (PreparedStatement ps = con.prepareStatement(sql)) {
            ps.setString(1, prefix);
            ps.setDate(2, java.sql.Date.valueOf(date)); // передаємо лише дату
            try (ResultSet rs = ps.executeQuery()) {
                if (rs.next()) {
                    return new Row(rs.getLong(1), rs.getLong(2));
                }
                return null;
            }
        }
    }

    private boolean tryInsertInitial(Connection con, String prefix, LocalDate date) throws SQLException {
        final String sql = "INSERT INTO id_counters(prefix, id_date, counter, version) VALUES(?, ?, 1, 0)";
        try (PreparedStatement ps = con.prepareStatement(sql)) {
            ps.setString(1, prefix);
            ps.setDate(2, java.sql.Date.valueOf(date));
            int updated = ps.executeUpdate();
            return updated == 1;
        }
        // Якщо інший потік встиг вставити — отримаємо ORA-00001 (unique) і вище ми це перехопимо.
    }

    private boolean tryUpdateOptimistic(Connection con, String prefix, LocalDate date, long expectedVersion, long newCounter) throws SQLException {
        final String sql = "UPDATE id_counters " +
                "SET counter = ?, version = version + 1 " +
                "WHERE prefix = ? AND id_date = ? AND version = ?";
        try (PreparedStatement ps = con.prepareStatement(sql)) {
            ps.setLong(1, newCounter);
            ps.setString(2, prefix);
            ps.setDate(3, java.sql.Date.valueOf(date));
            ps.setLong(4, expectedVersion);
            int updated = ps.executeUpdate();
            return updated == 1;
        }
    }

    private boolean isUniqueConstraintViolation(SQLException e) {
        // Oracle: SQLState "23000", error code ORA-00001 -> 1
        // але краще перевіряти SQLState класу 23 (integrity constraint violation)
        String state = e.getSQLState();
        int code = e.getErrorCode();
        return (state != null && state.startsWith("23")) || code == 1;
    }

    private void backoff(int attempt) {
        // Експоненційний бекоф з джитером (1..(2^attempt) мс, обмежимо до 50мс)
        long base = Math.min(50, 1L << Math.min(attempt, 10));
        long sleep = 1 + random.nextInt((int) base);
        try {
            Thread.sleep(sleep);
        } catch (InterruptedException ie) {
            Thread.currentThread().interrupt();
            throw new RuntimeException("Interrupted during backoff", ie);
        }
    }

    private static String formatId(String prefix, String yymmdd, long counter) {
        return prefix + yymmdd + String.format("%07d", counter);
    }

    private record Row(long counter, long version) {}
}
```

## Пояснення ключових моментів

* **Оптимістичне блокування:** поле `version`. Оновлення відбувається через `UPDATE ... WHERE version=?`. Якщо інший потік змінив рядок раніше, `updateCount=0` → робимо **retry**.
* **Insert-race:** перший потік створює рядок `INSERT (..., counter=1, version=0)`. Якщо одночасно намагаються кілька потоків — у всіх, крім одного, буде **ORA-00001 (unique)** → **retry** із читанням уже наявного рядка.
* **Транзакція:** кожна спроба — в окремій короткій транзакції (autocommit=false). Ізоляція `READ_COMMITTED` достатня, бо узгодженість забезпечує умова `version=?`.
* **Дата:** беремо `LocalDate` в TZ `Europe/Warsaw`, передаємо як `java.sql.Date`. Формат `YYMMDD` будуємо на Java, лічильник — в одному рядку БД на день.
* **Продуктивність:** читання 1 рядка + 1 `UPDATE` або 1 `INSERT`. Ретрай спрацьовує лише при конфліктах. Бекоф зменшує контеншн.

## Приклад використання

```java
DataSource ds = /* ваш DataSource (HikariCP тощо) */;
BusinessIdGenerator generator = new BusinessIdGenerator(ds, "ABC");

// Де потрібно згенерувати ID:
String id = generator.nextId(); // наприклад, ABC2508250000123
```

## Поради/застереження

* Переконайтесь, що `counter` має достатню розрядність (7 знаків ⇒ до 9 999 999 записів/добу).
* Регулярно чистьте старі рядки з `id_counters` (job раз на тиждень/місяць).
* Якщо важливо, щоб дата бралась саме з годинника БД (а не JVM), без процедур це зробити складно; поточне рішення використовує час застосунку. У більшості кейсів це ок.
* За великого навантаження можна підвищити `maxRetries` або збільшити бекоф.

---

Компактний **міні-бенч + юніт-тест на конкурентність** для нашого `BusinessIdGenerator` (JDBC, оптимістичне блокування, ретраї).
Тест запускає N потоків, одночасно генерує багато ID, перевіряє **унікальність**, **правильний формат**, та що лічильник без прогалин (1..N) за поточну дату.

> Примітка: нижче я використовую **H2 у режимі Oracle** як легку тестову БД (без збережених процедур). Код не потребує JPA. Переконайся, що клас `BusinessIdGenerator` є на classpath без змін.

---

### 1) JUnit 5: конкурентний тест

```java
import com.zaxxer.hikari.HikariConfig;
import com.zaxxer.hikari.HikariDataSource;
import org.junit.jupiter.api.*;

import javax.sql.DataSource;
import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.SQLException;
import java.time.LocalDate;
import java.time.ZoneId;
import java.time.format.DateTimeFormatter;
import java.util.ArrayList;
import java.util.List;
import java.util.concurrent.*;
import java.util.concurrent.atomic.AtomicInteger;

import static org.junit.jupiter.api.Assertions.*;

public class BusinessIdGeneratorConcurrencyTest {

    private static DataSource dataSource;
    private static BusinessIdGenerator generator;
    private static final String PREFIX = "ABC";
    private static final ZoneId ZONE = ZoneId.of("Europe/Warsaw");
    private static final DateTimeFormatter YYMMDD = DateTimeFormatter.ofPattern("yyMMdd");

    @BeforeAll
    static void setupDb() throws SQLException {
        dataSource = createH2OracleMode();
        createSchema(dataSource);
        generator = new BusinessIdGenerator(dataSource, PREFIX, 200);
    }

    @AfterAll
    static void close() throws Exception {
        if (dataSource instanceof AutoCloseable ac) ac.close();
    }

    @Test
    void concurrentUniquenessAndNoGaps() throws Exception {
        final int threads = 16;
        final int total = 5000; // збільшуй за потреби (наприклад, 20_000)
        ExecutorService pool = Executors.newFixedThreadPool(threads);
        CountDownLatch start = new CountDownLatch(1);

        List<Future<String>> futures = new ArrayList<>(total);
        for (int i = 0; i < total; i++) {
            futures.add(pool.submit(() -> {
                start.await();
                return generator.nextId();
            }));
        }

        long t0 = System.nanoTime();
        start.countDown();

        // Збираємо результати
        var ids = new ConcurrentSkipListSet<String>();
        for (Future<String> f : futures) {
            ids.add(f.get(30, TimeUnit.SECONDS));
        }
        long tookMs = TimeUnit.NANOSECONDS.toMillis(System.nanoTime() - t0);
        pool.shutdownNow();

        // Перевірки
        assertEquals(total, ids.size(), "Усі ID мають бути унікальні");

        String today = LocalDate.now(ZONE).format(YYMMDD);
        for (String id : ids) {
            assertTrue(id.startsWith(PREFIX + today), "Формат префікса/дати порушено: " + id);
            String suffix = id.substring(id.length() - 7);
            assertEquals(7, suffix.length());
            assertTrue(suffix.chars().allMatch(Character::isDigit), "Суфікс не числовий: " + id);
        }

        // Переконаємось, що лічильник без прогалин: 1..total
        int[] counters = ids.stream().mapToInt(BusinessIdGeneratorConcurrencyTest::extractCounter).sorted().toArray();
        assertEquals(1, counters[0], "Перший лічильник має бути 1");
        assertEquals(total, counters[counters.length - 1], "Останній лічильник має дорівнювати кількості записів");
        for (int i = 1; i < counters.length; i++) {
            if (counters[i] != i + 1) {
                fail("Знайдено прогалину в лічильнику на позиції " + (i + 1) + ": " + counters[i]);
            }
        }

        System.out.println("Generated " + total + " IDs in " + tookMs + " ms (" +
                String.format("%.0f", total * 1000.0 / Math.max(1, tookMs)) + " ids/s)");
    }

    @Test
    void heavyContentionForcesRetriesButSucceeds() throws Exception {
        // Тест, що створює короткий "штучний" контеншн хвилями — має пройти без помилок
        final int threads = 32;
        final int bursts = 50;
        final int perBurst = 20;

        ExecutorService pool = Executors.newFixedThreadPool(threads);
        AtomicInteger generated = new AtomicInteger();

        for (int b = 0; b < bursts; b++) {
            CountDownLatch start = new CountDownLatch(1);
            List<Future<?>> fs = new ArrayList<>();
            for (int i = 0; i < perBurst; i++) {
                fs.add(pool.submit(() -> {
                    start.await();
                    generator.nextId();
                    generated.incrementAndGet();
                    return null;
                }));
            }
            start.countDown();
            for (Future<?> f : fs) f.get(30, TimeUnit.SECONDS);
            // Невелика пауза між хвилями, щоб змішати транзакції
            Thread.sleep(2);
        }

        pool.shutdown();
        assertTrue(pool.awaitTermination(5, TimeUnit.SECONDS));

        // Перевіримо максимальний лічильник за сьогоднішню дату
        String today = LocalDate.now(ZONE).format(YYMMDD);
        // Зчитуємо поточний counter з БД (опціонально можна використати select)
        // Але для простоти згенеруємо ще один ID і вирахуємо лічильник з нього:
        String lastId = generator.nextId();
        assertTrue(lastId.startsWith(PREFIX + today));
        int lastCounter = extractCounter(lastId);
        assertTrue(lastCounter >= generated.get(), "Оновлений лічильник має не менше згенерованих: " + lastCounter + " vs " + generated.get());
    }

    // ---- helpers ----

    private static int extractCounter(String id) {
        return Integer.parseInt(id.substring(id.length() - 7));
    }

    private static DataSource createH2OracleMode() {
        HikariConfig cfg = new HikariConfig();
        // H2 у режимі Oracle: дозволяє VARCHAR2/NUMBER/DATE, поведінка близька до Oracle
        cfg.setJdbcUrl("jdbc:h2:mem:ids;MODE=Oracle;DB_CLOSE_DELAY=-1;DATABASE_TO_UPPER=false");
        cfg.setUsername("sa");
        cfg.setPassword("sa");
        cfg.setMaximumPoolSize(20);
        cfg.setAutoCommit(false);
        return new HikariDataSource(cfg);
    }

    private static void createSchema(DataSource ds) throws SQLException {
        try (Connection c = ds.getConnection()) {
            c.setAutoCommit(true);
            try (PreparedStatement ps = c.prepareStatement(
                    "CREATE TABLE id_counters (" +
                            "prefix   VARCHAR2(3)  NOT NULL," +
                            "id_date  DATE         NOT NULL," +
                            "counter  NUMBER(7)    NOT NULL," +
                            "version  NUMBER(10)   NOT NULL," +
                            "PRIMARY KEY (prefix, id_date))"
            )) {
                ps.execute();
            }
        }
    }
}
```

---

### 2) Маленький «мікро-бенч» без JUnit (опційно)

```java
import com.zaxxer.hikari.HikariConfig;
import com.zaxxer.hikari.HikariDataSource;

import javax.sql.DataSource;
import java.sql.Connection;
import java.sql.PreparedStatement;
import java.time.LocalDate;
import java.time.ZoneId;
import java.time.format.DateTimeFormatter;
import java.util.ArrayList;
import java.util.List;
import java.util.concurrent.*;

public class BusinessIdMicroBench {

    public static void main(String[] args) throws Exception {
        DataSource ds = createH2OracleMode();
        createSchema(ds);

        BusinessIdGenerator generator = new BusinessIdGenerator(ds, "ABC", 200);

        int threads = 24;
        int total = 10000;

        ExecutorService pool = Executors.newFixedThreadPool(threads);
        CountDownLatch start = new CountDownLatch(1);

        List<Future<String>> futures = new ArrayList<>(total);
        for (int i = 0; i < total; i++) {
            futures.add(pool.submit(() -> { start.await(); return generator.nextId(); }));
        }

        long t0 = System.nanoTime();
        start.countDown();
        int ok = 0;
        for (Future<String> f : futures) {
            f.get(30, TimeUnit.SECONDS);
            ok++;
        }
        long tookMs = TimeUnit.NANOSECONDS.toMillis(System.nanoTime() - t0);
        pool.shutdown();

        System.out.println("OK = " + ok + " in " + tookMs + " ms => " +
                String.format("%.0f", ok * 1000.0 / Math.max(1, tookMs)) + " ids/s");
    }

    private static DataSource createH2OracleMode() {
        HikariConfig cfg = new HikariConfig();
        cfg.setJdbcUrl("jdbc:h2:mem:bench;MODE=Oracle;DB_CLOSE_DELAY=-1;DATABASE_TO_UPPER=false");
        cfg.setUsername("sa");
        cfg.setPassword("sa");
        cfg.setMaximumPoolSize(30);
        cfg.setAutoCommit(false);
        return new HikariDataSource(cfg);
    }

    private static void createSchema(DataSource ds) throws Exception {
        try (Connection c = ds.getConnection()) {
            c.setAutoCommit(true);
            try (PreparedStatement ps = c.prepareStatement(
                    "CREATE TABLE id_counters (" +
                            "prefix   VARCHAR2(3)  NOT NULL," +
                            "id_date  DATE         NOT NULL," +
                            "counter  NUMBER(7)    NOT NULL," +
                            "version  NUMBER(10)   NOT NULL," +
                            "PRIMARY KEY (prefix, id_date))"
            )) {
                ps.execute();
            }
        }
    }
}
```

---

## Що саме перевіряє тест

* **Оптимістичне блокування + retry**: за високого контеншну `UPDATE ... WHERE version=?` інколи не спрацьовує → код робить ретрай.
* **Відсутність гонок**: отримані ID унікальні, лічильник іде 1..N **без прогалин**, що підтверджує коректність інкременту.
* **Продуктивність (мікро-бенч)**: друкується проста метрика ids/s, щоб прикидати навантаження.

---

Нижче — підбірка патернів, які добре «сідають» на ваш генератор (JDBC, без JPA/процедур), із короткими Java-скетчами. Я розділю на базові (те, що вже варто мати) та просунуті (для масштабування/спостережності).

# Базові патерни

## 1) Table Data Gateway (Fowler) / Repository

Інкапсулює SQL для таблиці `id_counters`. Дає чіткий API й полегшує тестування.

```java
public interface CounterRepository {
    Row find(String prefix, LocalDate date) throws SQLException;
    boolean insertInitial(String prefix, LocalDate date) throws SQLException;
    boolean updateOptimistic(String prefix, LocalDate date, long expectedVersion, long newCounter) throws SQLException;

    record Row(long counter, long version) {}
}
```

```java
public final class JdbcCounterRepository implements CounterRepository {
    private final javax.sql.DataSource ds;

    public JdbcCounterRepository(javax.sql.DataSource ds) { this.ds = ds; }

    @Override public Row find(String prefix, LocalDate date) throws SQLException {
        try (var con = ds.getConnection();
             var ps = con.prepareStatement(
                     "SELECT counter, version FROM id_counters WHERE prefix=? AND id_date=?")) {
            ps.setString(1, prefix);
            ps.setDate(2, java.sql.Date.valueOf(date));
            try (var rs = ps.executeQuery()) {
                return rs.next() ? new Row(rs.getLong(1), rs.getLong(2)) : null;
            }
        }
    }

    @Override public boolean insertInitial(String prefix, LocalDate date) throws SQLException {
        try (var con = ds.getConnection();
             var ps = con.prepareStatement(
                     "INSERT INTO id_counters(prefix,id_date,counter,version) VALUES(?,?,1,0)")) {
            ps.setString(1, prefix);
            ps.setDate(2, java.sql.Date.valueOf(date));
            return ps.executeUpdate() == 1;
        }
    }

    @Override public boolean updateOptimistic(String prefix, LocalDate date, long expectedVersion, long newCounter) throws SQLException {
        try (var con = ds.getConnection();
             var ps = con.prepareStatement(
                     "UPDATE id_counters SET counter=?, version=version+1 WHERE prefix=? AND id_date=? AND version=?")) {
            ps.setLong(1, newCounter);
            ps.setString(2, prefix);
            ps.setDate(3, java.sql.Date.valueOf(date));
            ps.setLong(4, expectedVersion);
            return ps.executeUpdate() == 1;
        }
    }
}
```

## 2) Strategy — для змінних аспектів

Виділяємо змінні частини як стратегії: джерело часу, форматування, бекоф/ретрай-політика.

```java
public interface ClockStrategy { LocalDate today(); }
public final class ZoneClock implements ClockStrategy {
    private final java.time.ZoneId zone;
    public ZoneClock(java.time.ZoneId zone) { this.zone = zone; }
    @Override public LocalDate today() { return LocalDate.now(zone); }
}

public interface IdFormatter { String format(String prefix, LocalDate date, long counter); }
public final class YyMmDd7Formatter implements IdFormatter {
    private static final java.time.format.DateTimeFormatter F = java.time.format.DateTimeFormatter.ofPattern("yyMMdd");
    @Override public String format(String prefix, LocalDate date, long counter) {
        return prefix + F.format(date) + String.format("%07d", counter);
    }
}

public interface BackoffStrategy { void backoff(int attempt) throws InterruptedException; }
public final class ExponentialJitterBackoff implements BackoffStrategy {
    private final java.util.Random rnd = new java.util.Random();
    private final int maxMs;
    public ExponentialJitterBackoff(int maxMs) { this.maxMs = maxMs; }
    @Override public void backoff(int attempt) throws InterruptedException {
        long cap = Math.min(maxMs, 1 << Math.min(attempt, 10)); // 1..1024
        Thread.sleep(1 + rnd.nextInt((int) cap));
    }
}

public interface RetryPolicy {
    boolean shouldRetry(int attempt, java.sql.SQLException e);
}
public final class DefaultRetryPolicy implements RetryPolicy {
    private final int maxAttempts;
    public DefaultRetryPolicy(int maxAttempts) { this.maxAttempts = maxAttempts; }
    @Override public boolean shouldRetry(int attempt, java.sql.SQLException e) {
        if (attempt >= maxAttempts) return false;
        String state = e.getSQLState();
        int code = e.getErrorCode();
        boolean integrity = state != null && state.startsWith("23"); // unique/conflict
        boolean transientErr = e instanceof java.sql.SQLTransientException;
        return integrity || transientErr;
    }
}
```

## 3) Template Method — «скелет» алгоритму генерації

Фіксує кроки: прочитати → вставити/оновити → форматувати, з гнучкими «гачками» стратегій.

```java
public interface IdGenerator { String nextId(); }

public abstract class AbstractIdGenerator implements IdGenerator {
    protected final String prefix;
    protected final CounterRepository repo;
    protected final ClockStrategy clock;
    protected final IdFormatter formatter;
    protected final BackoffStrategy backoff;
    protected final RetryPolicy retry;

    protected AbstractIdGenerator(String prefix, CounterRepository repo,
                                  ClockStrategy clock, IdFormatter formatter,
                                  BackoffStrategy backoff, RetryPolicy retry) {
        this.prefix = prefix; this.repo = repo; this.clock = clock;
        this.formatter = formatter; this.backoff = backoff; this.retry = retry;
    }

    @Override public String nextId() {
        LocalDate day = clock.today();
        int attempt = 0;
        while (true) {
            try {
                var row = repo.find(prefix, day);
                if (row == null) {
                    if (repo.insertInitial(prefix, day)) return formatter.format(prefix, day, 1);
                } else {
                    long next = row.counter() + 1;
                    if (repo.updateOptimistic(prefix, day, row.version(), next))
                        return formatter.format(prefix, day, next);
                }
                // якщо не пощастило — повтор
                attempt++;
                backoff.backoff(attempt);
            } catch (java.sql.SQLException e) {
                attempt++;
                if (!retry.shouldRetry(attempt, e)) throw new RuntimeException("ID generation failed", e);
                try { backoff.backoff(attempt); } catch (InterruptedException ie) {
                    Thread.currentThread().interrupt(); throw new RuntimeException(ie);
                }
            } catch (InterruptedException ie) {
                Thread.currentThread().interrupt(); throw new RuntimeException(ie);
            }
        }
    }
}
```

Конкретна реалізація просто підставляє стратегії:

```java
public final class OptimisticJdbcIdGenerator extends AbstractIdGenerator {
    public OptimisticJdbcIdGenerator(String prefix, CounterRepository repo, java.time.ZoneId zone, int maxRetries) {
        super(prefix, repo,
              new ZoneClock(zone),
              new YyMmDd7Formatter(),
              new ExponentialJitterBackoff(50),
              new DefaultRetryPolicy(maxRetries));
    }
}
```

## 4) Builder — зручна конфігурація

Щоб не множити конструктори, збираємо генератор по частинах.

```java
public final class IdGeneratorBuilder {
    private String prefix = "ABC";
    private CounterRepository repo;
    private ClockStrategy clock = new ZoneClock(java.time.ZoneId.of("Europe/Warsaw"));
    private IdFormatter formatter = new YyMmDd7Formatter();
    private BackoffStrategy backoff = new ExponentialJitterBackoff(50);
    private RetryPolicy retry = new DefaultRetryPolicy(200);

    public IdGeneratorBuilder prefix(String p){ this.prefix=p; return this; }
    public IdGeneratorBuilder repository(CounterRepository r){ this.repo=r; return this; }
    public IdGeneratorBuilder clock(ClockStrategy c){ this.clock=c; return this; }
    public IdGeneratorBuilder formatter(IdFormatter f){ this.formatter=f; return this; }
    public IdGeneratorBuilder backoff(BackoffStrategy b){ this.backoff=b; return this; }
    public IdGeneratorBuilder retry(RetryPolicy r){ this.retry=r; return this; }

    public IdGenerator build() {
        return new AbstractIdGenerator(prefix, repo, clock, formatter, backoff, retry) {};
    }
}
```

## 5) Decorator — метрики/логування/трейсінг

Обгортаємо будь-який `IdGenerator`, не торкаючись його логіки.

```java
public final class MeteredIdGenerator implements IdGenerator {
    private final IdGenerator delegate;
    public MeteredIdGenerator(IdGenerator delegate) { this.delegate = delegate; }
    @Override public String nextId() {
        long t0 = System.nanoTime();
        try { return delegate.nextId(); }
        finally {
            long took = System.nanoTime() - t0;
            // тут метрики: Micrometer/MetricsRegistry/logs/tracing
            System.out.println("id.gen.ms=" + took / 1_000_000.0);
        }
    }
}
```

# Просунуті патерни (коли навантаження росте)

## 6) Hi-Lo (пул ідентифікаторів)

Зменшує тиск на БД у 100–1000×. В таблиці зберігається «hi» (номер блоку). Раз на `blockSize` запитів ми оптимістично інкрементимо `hi` і локально роздаємо `lo` (0..blockSize-1).

**Суть:**

* Таблиця `id_counters_hi(prefix, id_date, hi, version)`.
* Отримуємо новий `hi` через `UPDATE ... WHERE version=?`.
* Локально видаємо `counter = hi*blockSize + lo`.

```java
public final class HiLoAllocator {
    private final CounterRepository repo; // або окрема таблиця під hi
    private final int blockSize;
    private long hi = -1;
    private int lo = Integer.MAX_VALUE;

    public HiLoAllocator(CounterRepository repo, int blockSize) {
        this.repo = repo; this.blockSize = blockSize;
    }

    public synchronized long nextCounter(String prefix, LocalDate day) throws SQLException, InterruptedException {
        if (lo >= blockSize) {
            // отримати новий hi через оптимістичне оновлення (аналог updateOptimistic для поля hi)
            // приклад опускаю для стислості — ідея та ж.
            hi = acquireNextHi(prefix, day); 
            lo = 0;
        }
        return hi * blockSize + (lo++);
    }

    private long acquireNextHi(String prefix, LocalDate day) throws SQLException, InterruptedException {
        // read -> insertInitialIfAbsent(hi=0) -> updateOptimistic(hi+1)
        // повернути новий hi
        return  fetchAndBumpHi(prefix, day);
    }
}
```

> Плюси: менше блокувань/ретраїв, краща латентність. Мінуси: можливі «дірки» в нумерації при рестарті (це зазвичай прийнятно для ID).

## 7) Partitioning / Sharding (Data Partition)

* **Розділення таблиці за датою/префіксом** (range/list partitioning у Oracle) — зменшує гарячі сторінки.
* Або **кілька рядків-шард** для одного дня (наприклад, `(prefix, id_date, shard_id)`), де `shard_id=hash(nodeId)%K`. Тоді суфікс = `shardId` + локальний лічильник у межах шарда.

## 8) Resilience patterns: Retry, Circuit Breaker, Timeout

* Ми вже застосували **Retry+Backoff** як стратегії.
* Можна додати **Circuit Breaker** (через Decorator), щоб тимчасово відмовляти нові запити, якщо БД деградує.

```java
public final class CircuitBreakerIdGenerator implements IdGenerator {
    private final IdGenerator delegate;
    private volatile boolean open;
    // ... логику відкриття/закриття/напіввідкритого стану опускаю для стислості
    @Override public String nextId() {
        if (open) throw new IllegalStateException("ID service unavailable");
        try { return delegate.nextId(); }
        catch (RuntimeException ex) { /* оновити стан брекера */ throw ex; }
    }
}
```

# Як це скласти разом (приклад конфігурації)

```java
javax.sql.DataSource ds = /* HikariCP ... */;
CounterRepository repo = new JdbcCounterRepository(ds);

IdGenerator base = new OptimisticJdbcIdGenerator(
        "ABC", repo, java.time.ZoneId.of("Europe/Warsaw"), 200);

// за потреби — HiLo поверх бази:
IdGenerator hiLoGen = new MeteredIdGenerator(base); // або власна реалізація з HiLoAllocator

IdGenerator gen = new MeteredIdGenerator(base); // Decorator з метриками

String id = gen.nextId();
```

---

## Підсумок

* **Table Data Gateway/Repository** — чистий SQL-шар.
* **Strategy** — час/формат/бекоф/ретрай → гнучка підміна без переписування.
* **Template Method** — фіксує алгоритм генерації.
* **Builder** — зручна конфігурація.
* **Decorator** — метрики/логування/брекер.
* **Hi-Lo** — масштабування при високому RPS (з невеликими «дірками» прийнятними для ID).

---

Нижче — готові **HiLoCounterRepository** (JDBC) та робоча **`acquireNextHi(...)`** з оптимістичним оновленням під Oracle. Плюс — компактний `HiLoAllocator` і генератор, щоб одразу можна було підключити в сервіс.

---

## 1) Репозиторій `HiLoCounterRepository` (Table Data Gateway)

```java
import javax.sql.DataSource;
import java.sql.*;
import java.time.LocalDate;

public interface HiLoCounterRepository {
    Row find(String prefix, LocalDate day) throws SQLException;
    boolean insertInitial(String prefix, LocalDate day, long initialHi) throws SQLException;
    boolean updateOptimistic(String prefix, LocalDate day, long expectedVersion, long newHi) throws SQLException;

    record Row(long hi, long version) {}

    static boolean isUniqueConstraint(SQLException e) {
        // ORA-00001 (errorCode=1), SQLState "23000" -> integrity violation
        return e.getErrorCode() == 1 || (e.getSQLState() != null && e.getSQLState().startsWith("23"));
    }
}

/** JDBC-імплементація для Oracle (працює і на H2 у MODE=Oracle). */
final class JdbcHiLoCounterRepository implements HiLoCounterRepository {
    private final DataSource ds;

    public JdbcHiLoCounterRepository(DataSource ds) { this.ds = ds; }

    @Override
    public Row find(String prefix, LocalDate day) throws SQLException {
        try (Connection c = ds.getConnection();
             PreparedStatement ps = c.prepareStatement(
                     "SELECT hi, version FROM id_counters_hi WHERE prefix=? AND id_date=?")) {
            ps.setString(1, prefix);
            ps.setDate(2, Date.valueOf(day));
            try (ResultSet rs = ps.executeQuery()) {
                return rs.next() ? new Row(rs.getLong(1), rs.getLong(2)) : null;
            }
        }
    }

    @Override
    public boolean insertInitial(String prefix, LocalDate day, long initialHi) throws SQLException {
        try (Connection c = ds.getConnection();
             PreparedStatement ps = c.prepareStatement(
                     "INSERT INTO id_counters_hi(prefix, id_date, hi, version) VALUES(?, ?, ?, 0)")) {
            c.setAutoCommit(true); // коротка, окрема транзакція OK
            ps.setString(1, prefix);
            ps.setDate(2, Date.valueOf(day));
            ps.setLong(3, initialHi);
            return ps.executeUpdate() == 1;
        }
    }

    @Override
    public boolean updateOptimistic(String prefix, LocalDate day, long expectedVersion, long newHi) throws SQLException {
        try (Connection c = ds.getConnection();
             PreparedStatement ps = c.prepareStatement(
                     "UPDATE id_counters_hi " +
                             "SET hi=?, version=version+1 " +
                             "WHERE prefix=? AND id_date=? AND version=?")) {
            c.setAutoCommit(true);
            ps.setLong(1, newHi);
            ps.setString(2, prefix);
            ps.setDate(3, Date.valueOf(day));
            ps.setLong(4, expectedVersion);
            return ps.executeUpdate() == 1;
        }
    }
}
```

> Таблиця для цього репозиторію має вигляд (DDL як коментар у Java):
> `id_counters_hi(prefix VARCHAR2(3), id_date DATE, hi NUMBER(20), version NUMBER(10), PRIMARY KEY(prefix, id_date))`.

---

## 2) `HiLoAllocator` з робочою `acquireNextHi(...)`

```java
import java.sql.SQLException;
import java.time.LocalDate;
import java.util.Random;

/**
 * Виділяє блоки (hi) з БД оптимістично, а всередині блоку роздає lo локально.
 * Перший лічильник дня = 1 (тобто формула counter = hi*block + lo + 1).
 */
public final class HiLoAllocator {

    private final String prefix;
    private final HiLoCounterRepository repo;
    private final int blockSize;
    private final int maxRetries;
    private final Random rnd = new Random();

    // локальний стан
    private LocalDate currentDay;
    private long currentHi = -1;
    private int nextLo = Integer.MAX_VALUE; // форс виділення при старті

    public HiLoAllocator(String prefix, HiLoCounterRepository repo, int blockSize, int maxRetries) {
        if (blockSize <= 0) throw new IllegalArgumentException("blockSize must be > 0");
        this.prefix = prefix;
        this.repo = repo;
        this.blockSize = blockSize;
        this.maxRetries = Math.max(10, maxRetries);
    }

    /** Повертає глобальний лічильник для (prefix, day). Thread-safe. */
    public synchronized long nextCounter(LocalDate day) {
        // Перехід на новий день — обнуляємо локальний пул
        if (currentDay == null || !currentDay.equals(day)) {
            currentDay = day;
            currentHi = -1;
            nextLo = Integer.MAX_VALUE;
        }

        if (nextLo >= blockSize) {
            currentHi = acquireNextHi(prefix, day); // <-- робоча імплементація нижче
            nextLo = 0;
        }
        long counter = currentHi * blockSize + (nextLo++) + 1; // +1 щоб починати з 1
        return counter;
    }

    /**
     * Виділяє наступний hi-блок із БД:
     * - якщо рядка немає, робить INSERT(hi=0, version=0) -> повертає 0
     * - якщо є, робить UPDATE hi=hi+1 WHERE version=? -> повертає нове hi
     * Retry з експоненційним бекофом при гонках/конфліктах.
     */
    public long acquireNextHi(String prefix, LocalDate day) {
        int attempt = 0;
        while (true) {
            try {
                HiLoCounterRepository.Row row = repo.find(prefix, day);
                if (row == null) {
                    // Спроба створити перший hi за день (0)
                    try {
                        if (repo.insertInitial(prefix, day, 0L)) {
                            return 0L;
                        }
                        // хтось інший встиг вставити — впадемо в retry
                    } catch (SQLException e) {
                        if (!HiLoCounterRepository.isUniqueConstraint(e)) throw e;
                        // унікальний конфлікт — йдемо в retry
                    }
                } else {
                    long newHi = row.hi() + 1;
                    if (repo.updateOptimistic(prefix, day, row.version(), newHi)) {
                        return newHi;
                    }
                    // version не співпала — retry
                }
                backoff(++attempt);
            } catch (SQLException e) {
                if (++attempt > maxRetries) {
                    throw new RuntimeException("acquireNextHi failed after " + maxRetries + " retries", e);
                }
                backoff(attempt);
            }
        }
    }

    private void backoff(int attempt) {
        // експоненційний джитер: до ~50мс
        long cap = Math.min(50, 1L << Math.min(attempt, 10));
        long sleep = 1 + rnd.nextInt((int) cap);
        try { Thread.sleep(sleep); }
        catch (InterruptedException ie) {
            Thread.currentThread().interrupt();
            throw new RuntimeException(ie);
        }
    }
}
```

---

## 3) Приклад генератора ID на базі HiLo

```java
import java.time.LocalDate;
import java.time.ZoneId;
import java.time.format.DateTimeFormatter;

public final class HiLoIdGenerator {

    private static final DateTimeFormatter DAY_FMT = DateTimeFormatter.ofPattern("yyMMdd");

    private final String prefix;
    private final ZoneId zone;
    private final HiLoAllocator allocator;

    public HiLoIdGenerator(String prefix, ZoneId zone, HiLoAllocator allocator) {
        if (prefix == null || prefix.length() != 3) throw new IllegalArgumentException("prefix must be 3 letters");
        this.prefix = prefix.toUpperCase();
        this.zone = zone;
        this.allocator = allocator;
    }

    public String nextId() {
        LocalDate day = LocalDate.now(zone);
        long counter = allocator.nextCounter(day);
        return prefix + DAY_FMT.format(day) + String.format("%07d", counter);
    }
}
```

---

## 4) Як зібрати все разом

```java
import com.zaxxer.hikari.HikariConfig;
import com.zaxxer.hikari.HikariDataSource;
import javax.sql.DataSource;
import java.time.ZoneId;

public class WiringExample {
    public static void main(String[] args) throws Exception {
        DataSource ds = hikari(); // ваш DataSource
        HiLoCounterRepository repo = new JdbcHiLoCounterRepository(ds);

        int blockSize = 1000; // розмір локального пулу (налаштовується)
        int maxRetries = 200;
        HiLoAllocator allocator = new HiLoAllocator("ABC", repo, blockSize, maxRetries);

        HiLoIdGenerator generator = new HiLoIdGenerator("ABC", ZoneId.of("Europe/Warsaw"), allocator);

        // Використання:
        String id = generator.nextId();
        System.out.println(id);
    }

    private static DataSource hikari() {
        HikariConfig cfg = new HikariConfig();
        cfg.setJdbcUrl("jdbc:h2:mem:ids;MODE=Oracle;DB_CLOSE_DELAY=-1;DATABASE_TO_UPPER=false"); // приклад
        cfg.setUsername("sa");
        cfg.setPassword("sa");
        cfg.setMaximumPoolSize(10);
        return new HikariDataSource(cfg);
    }
}
```

---

### Нотатки та кращі практики

* **Гарантії:** глобальна унікальність забезпечується тим, що `hi` виділяється атомарно в БД (optimistic update), а `lo` — локально в процесі.
* **Старт із 1:** формула `counter = hi*blockSize + lo + 1` гарантує, що перший запис дня має `0000001`.
* **Прогалини:** при рестарті сервісу «незавершені» `lo` втрачаються → це нормально для Hi-Lo (уникальні ID зберігаються).
* **Схема БД:** індекс/PK `(prefix, id_date)` — «гаряча» точка лише при виділенні нового блоку, а не кожного ID.
* **TZ:** дата йде від JVM. Якщо обов’язково брати час БД — без процедур доведеться робити додатковий SQL (`SELECT CAST(SYSTIMESTAMP AT TIME ZONE ?) FROM dual`) і парсити дату в Java перед `nextCounter(...)`.

---

Ось готовий **JUnit 5 міні-бенч** для Hi-Lo проти «один-за-одним» (optimistic update на кожен ID).
Тест міряє час, пропускну здатність (ids/s), перевіряє унікальність і формат, та показує **скільки разів БД оновлювалась** у Hi-Lo (вставки/оновлення). Для базового генератора кількість записів в БД ≈ кількості згенерованих ID.

> Передумова: у проєкті вже є класи з попередніх відповідей:
> `BusinessIdGenerator` (per-increment), `HiLoIdGenerator`, `HiLoAllocator`, `JdbcHiLoCounterRepository`.

---

```java
import com.zaxxer.hikari.HikariConfig;
import com.zaxxer.hikari.HikariDataSource;
import org.junit.jupiter.api.*;

import javax.sql.DataSource;
import java.sql.*;
import java.time.LocalDate;
import java.time.ZoneId;
import java.time.format.DateTimeFormatter;
import java.util.ArrayList;
import java.util.List;
import java.util.concurrent.*;
import java.util.concurrent.atomic.AtomicInteger;

import static org.junit.jupiter.api.Assertions.*;

/**
 * Порівняльний міні-бенч: Hi-Lo vs per-increment (optimistic update на кожен ID).
 * БД: H2 у MODE=Oracle (підходить для локального тесту без Oracle).
 */
public class HiLoVsPerIncrementBenchmarkTest {

    private static final String PREFIX = "ABC";
    private static final ZoneId ZONE = ZoneId.of("Europe/Warsaw");
    private static final DateTimeFormatter YYMMDD = DateTimeFormatter.ofPattern("yyMMdd");

    private DataSource ds;

    @BeforeEach
    void init() throws Exception {
        ds = createH2OracleMode("jdbc:h2:mem:bench;MODE=Oracle;DB_CLOSE_DELAY=-1;DATABASE_TO_UPPER=false");
    }

    @AfterEach
    void close() throws Exception {
        if (ds instanceof AutoCloseable ac) ac.close();
    }

    @Test
    void compareHiLoAgainstPerIncrement() throws Exception {
        final int threads = 24;
        final int total = 10_000;     // збільшуй для «жирнішого» бенчу
        final int blockSize = 1000;   // Hi-Lo блок (налаштовується)

        // ---------- Базовий генератор (кожен ID = 1 UPDATE) ----------
        createSchemaPerIncrement(ds);
        BusinessIdGenerator perIncGen = new BusinessIdGenerator(ds, PREFIX, 200);

        BenchResult perInc = runConcurrent(perIncGen::nextId, threads, total);
        checkIds(perInc.ids);

        // ---------- Hi-Lo генератор (1 INSERT + ~N/blockSize UPDATE) ----------
        createSchemaHiLo(ds);
        CountingHiLoRepo repo = new CountingHiLoRepo(ds);
        HiLoAllocator allocator = new HiLoAllocator(PREFIX, repo, blockSize, 200);
        HiLoIdGenerator hiLoGen = new HiLoIdGenerator(PREFIX, ZONE, allocator);

        BenchResult hiLo = runConcurrent(hiLoGen::nextId, threads, total);
        checkIds(hiLo.ids);

        // ---------- Репорт ----------
        System.out.println("== Per-increment ==");
        System.out.println("timeMs=" + perInc.timeMs + ", ids/s=" + rate(perInc));
        System.out.println("~dbWrites ≈ " + total + " (1 UPDATE на ID)");

        System.out.println("== Hi-Lo ==");
        System.out.println("timeMs=" + hiLo.timeMs + ", ids/s=" + rate(hiLo));
        System.out.println("dbWrites(insert+update)=" + repo.totalWrites()
                + " [inserts=" + repo.inserts.get() + ", updates=" + repo.updates.get() + "]");
        System.out.println("expected dbWrites ≈ " + (1 + (total + blockSize - 1) / blockSize)
                + " (1 INSERT + ceil(N/blockSize) UPDATE)");

        // Додаткові sanity-check'и
        assertEquals(total, perInc.ids.size());
        assertEquals(total, hiLo.ids.size());

        // Hi-Lo має робити значно менше записів у БД, ніж per-increment
        assertTrue(repo.totalWrites() < total / Math.max(2, blockSize / 2),
                "Hi-Lo має різко зменшувати кількість записів у БД");

        // Перевірка, що обидва дають валідний формат
        String today = LocalDate.now(ZONE).format(YYMMDD);
        assertTrue(perInc.ids.stream().allMatch(id -> id.startsWith(PREFIX + today)));
        assertTrue(hiLo.ids.stream().allMatch(id -> id.startsWith(PREFIX + today)));
    }

    // ===== helpers =====

    private void checkIds(List<String> ids) {
        // Унікальність
        assertEquals(ids.size(), ids.stream().distinct().count(), "ID мають бути унікальні");

        // Формат суфікса
        for (String id : ids) {
            String suffix = id.substring(id.length() - 7);
            assertEquals(7, suffix.length());
            assertTrue(suffix.chars().allMatch(Character::isDigit), "Суфікс не числовий: " + id);
        }

        // Без прогалин за одну сесію генератора
        int[] counters = ids.stream().mapToInt(this::extractCounter).sorted().toArray();
        assertEquals(1, counters[0], "Перший лічильник має бути 1");
        assertEquals(ids.size(), counters[counters.length - 1],
                "Останній лічильник має дорівнювати кількості згенерованих");
        for (int i = 1; i < counters.length; i++) {
            if (counters[i] != i + 1) {
                fail("Знайдена прогалина на позиції " + (i + 1) + ": " + counters[i]);
            }
        }
    }

    private int extractCounter(String id) {
        return Integer.parseInt(id.substring(id.length() - 7));
    }

    private static long rate(BenchResult r) {
        return Math.round(r.ids.size() * 1000.0 / Math.max(1, r.timeMs));
    }

    private BenchResult runConcurrent(Callable<String> task, int threads, int total) throws Exception {
        ExecutorService pool = Executors.newFixedThreadPool(threads);
        CountDownLatch start = new CountDownLatch(1);
        List<Future<String>> futures = new ArrayList<>(total);

        for (int i = 0; i < total; i++) {
            futures.add(pool.submit(() -> { start.await(); return task.call(); }));
        }

        long t0 = System.nanoTime();
        start.countDown();

        List<String> ids = new CopyOnWriteArrayList<>();
        for (Future<String> f : futures) {
            ids.add(f.get(60, TimeUnit.SECONDS));
        }
        long timeMs = TimeUnit.NANOSECONDS.toMillis(System.nanoTime() - t0);

        pool.shutdownNow();
        return new BenchResult(ids, timeMs);
    }

    private record BenchResult(List<String> ids, long timeMs) {}

    // ---------- DDL ----------

    private static void createSchemaPerIncrement(DataSource ds) throws SQLException {
        try (Connection c = ds.getConnection()) {
            c.setAutoCommit(true);
            try (Statement st = c.createStatement()) {
                st.execute("DROP TABLE IF EXISTS id_counters");
                st.execute("CREATE TABLE id_counters (" +
                        "prefix   VARCHAR2(3)  NOT NULL," +
                        "id_date  DATE         NOT NULL," +
                        "counter  NUMBER(7)    NOT NULL," +
                        "version  NUMBER(10)   NOT NULL," +
                        "PRIMARY KEY (prefix, id_date))");
            }
        }
    }

    private static void createSchemaHiLo(DataSource ds) throws SQLException {
        try (Connection c = ds.getConnection()) {
            c.setAutoCommit(true);
            try (Statement st = c.createStatement()) {
                st.execute("DROP TABLE IF EXISTS id_counters_hi");
                st.execute("CREATE TABLE id_counters_hi (" +
                        "prefix   VARCHAR2(3)  NOT NULL," +
                        "id_date  DATE         NOT NULL," +
                        "hi       NUMBER(20)   NOT NULL," +
                        "version  NUMBER(10)   NOT NULL," +
                        "PRIMARY KEY (prefix, id_date))");
            }
        }
    }

    // ---------- DataSource ----------

    private static DataSource createH2OracleMode(String url) {
        HikariConfig cfg = new HikariConfig();
        cfg.setJdbcUrl(url);
        cfg.setUsername("sa");
        cfg.setPassword("sa");
        cfg.setMaximumPoolSize(30);
        cfg.setAutoCommit(false);
        return new HikariDataSource(cfg);
    }

    // ---------- Лічильник звернень до БД для Hi-Lo ----------

    static final class CountingHiLoRepo extends JdbcHiLoCounterRepository {
        final AtomicInteger finds = new AtomicInteger();
        final AtomicInteger inserts = new AtomicInteger();
        final AtomicInteger updates = new AtomicInteger();

        CountingHiLoRepo(DataSource ds) { super(ds); }

        @Override
        public Row find(String prefix, LocalDate day) throws SQLException {
            finds.incrementAndGet();
            return super.find(prefix, day);
        }

        @Override
        public boolean insertInitial(String prefix, LocalDate day, long initialHi) throws SQLException {
            boolean r = super.insertInitial(prefix, day, initialHi);
            if (r) inserts.incrementAndGet();
            return r;
        }

        @Override
        public boolean updateOptimistic(String prefix, LocalDate day, long expectedVersion, long newHi) throws SQLException {
            boolean r = super.updateOptimistic(prefix, day, expectedVersion, newHi);
            if (r) updates.incrementAndGet();
            return r;
        }

        int totalWrites() { return inserts.get() + updates.get(); }
    }
}
```

### Як інтерпретувати результати

* **Per-increment**: \~`N` записів у БД (кожен ID = 1 `UPDATE`), вища латентність, більше конфліктів при великій конкуренції.
* **Hi-Lo**: \~`1 + ceil(N/blockSize)` записів у БД (1 `INSERT` + інкременти `hi` раз на блок), **значно менший контеншн**, вища пропускна здатність.

