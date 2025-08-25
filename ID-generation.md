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
