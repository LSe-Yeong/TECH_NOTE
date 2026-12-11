# 충돌을 막을 것인가, 감지하고 되돌릴 것인가 — 낙관적 락과 비관적 락

## 1. 핵심 개념 — 낙관적 락은 락이 아닙니다

재고 10개짜리 상품을 두 요청이 동시에 1개씩 차감합니다.

```java
InventoryItem item = repository.findById(itemId).orElseThrow();
item.setStock(item.getStock() - quantity);   // 둘 다 10을 읽고 9를 씁니다
```

2개가 팔렸는데 재고는 9입니다. **잃어버린 갱신(Lost Update)** 입니다. 예외도, 에러 로그도, 실패한 요청도 없습니다. 재고 실사를 할 때까지 아무도 모릅니다.

막는 접근은 두 가지입니다. **쓰기 전에 줄을 세우는 것**(비관적 락), 그리고 **쓴 뒤에 "내가 읽은 값이 아직 그대로인가"를 확인하는 것**(낙관적 락)입니다.

> 이름이 둘 다 "락"이라서 강도 차이로 오해하기 쉽지만, 낙관적 락은 DB에 락을 **하나도** 걸지 않습니다. `UPDATE` 문의 `WHERE`에 조건을 하나 더 붙이는 것이 전부입니다. 그래서 낙관적 락을 켜는 것은 문제를 해결하는 게 아니라 **조용한 덮어쓰기를 시끄러운 예외로 환전하는 것**입니다. 그 예외를 누가 어디서 받아 무엇을 할지 정해두지 않으면, 재고 숫자가 틀리는 장애가 500 응답으로 바뀌기만 합니다.

이 문서가 답하는 질문은 하나입니다. **같은 행을 동시에 고칠 때 둘 중 무엇을 고르고, 그 선택으로 무엇을 대신 떠안는가.**

기준 버전은 Spring Boot 4.1.3(Hibernate ORM 7.4.15 / Jakarta Persistence 3.2.0 / Spring Framework 7.0), MySQL 8.4, PostgreSQL 17입니다.

---

## 2. 두 전략이 실제로 만드는 SQL

### 2-1. 낙관적 락 — `WHERE`에 열 하나를 더 붙이는 것

```java
@Entity
public class InventoryItem {

    @Id @GeneratedValue
    private Long id;

    private int stock;

    @Version
    private Long version;   // 애플리케이션 코드가 직접 건드리지 않습니다
}
```

`stock`을 고치고 flush하면 SQL이 이렇게 바뀝니다.

```sql
UPDATE inventory_item SET stock = ?, version = ? WHERE id = ? AND version = ?
```

영향 행 수가 `1`이면 성공, `0`이면 내가 읽은 버전이 이미 바뀐 것입니다. Hibernate는 이때 `StaleObjectStateException`을 던집니다. 버전 값은 새 엔티티에 `0`으로 심기고 변경마다 `+1`씩 올라갑니다 ([`IntegerJavaType`](https://github.com/hibernate/hibernate-orm/blob/main/hibernate-core/src/main/java/org/hibernate/type/descriptor/java/IntegerJavaType.java)).

쓸 수 있는 타입은 `int`/`Integer`, `short`/`Short`, `long`/`Long`, `java.sql.Timestamp`, 그리고 Jakarta Persistence 3.2에서 추가된 `Instant`, `LocalDateTime`입니다 ([Version javadoc](https://jakarta.ee/specifications/webprofile/11/apidocs/jakarta/persistence/version)). 스펙은 못을 하나 박아둡니다 — "4.11절의 예외를 제외하면, 엔티티 버전을 설정하거나 갱신하는 것은 영속성 프로바이더만 허용된다" ([§2.5](https://jakarta.ee/specifications/persistence/3.2/jakarta-persistence-spec-3.2)).

### 2-2. 비관적 락 — DB 락 매니저에 줄을 세우는 것

```sql
SELECT * FROM inventory_item WHERE id = ? FOR UPDATE
```

InnoDB는 이 조회가 지나간 행과 인덱스 레코드에 `UPDATE`를 실행한 것과 같은 락을 걸고 커밋이나 롤백까지 들고 있습니다. 더 중요한 건 읽는 값입니다. **`FOR UPDATE`는 트랜잭션 스냅샷을 보지 않고 "가장 최신 데이터"를 읽습니다** ([MySQL 8.4 — Locking Reads](https://dev.mysql.com/doc/refman/8.4/en/innodb-locking-reads.html)). MVCC 일반 조회가 과거를 보는 것과 반대입니다(day77-mvcc.md).

기다리지 않는 두 가지 변형도 있습니다.

- `FOR UPDATE NOWAIT` — 락을 못 잡으면 즉시 실패합니다. `ERROR 3572 (HY000): Do not wait for lock.`
- `FOR UPDATE SKIP LOCKED` — 잠긴 행을 결과에서 빼고 돌려줍니다. 에러가 없습니다. MySQL 문서는 이 결과를 일관되지 않은 데이터 뷰라고 명시하며 큐 성격 테이블용이라고 선을 긋습니다.

그냥 쓰면 기다립니다. 얼마나 기다리는지는 DB 설정입니다.

| | 기본값 | 넘으면 |
|---|---|---|
| MySQL `innodb_lock_wait_timeout` | **50초** | `ERROR 1205 Lock wait timeout exceeded` |
| PostgreSQL `lock_timeout` | **0 = 비활성(무한 대기)** | (기본적으로 타임아웃 없음) |

출처: [MySQL 8.4 InnoDB 파라미터](https://dev.mysql.com/doc/refman/8.4/en/innodb-parameters.html), [PostgreSQL 17 `lock_timeout`](https://www.postgresql.org/docs/17/runtime-config-client.html). PostgreSQL 쪽 기본값은 기억해 둘 값입니다. **설정하지 않으면 영원히 기다립니다.**

### 2-3. JPA의 `LockModeType` 여섯 가지

| 모드 | 하는 일 | `@Version` | Hibernate 7.4의 수단 |
|---|---|---|---|
| (미지정 + `@Version`) | flush 시점에 버전 비교 | 필요 | `UPDATE ... WHERE version = ?` |
| `OPTIMISTIC` | 트랜잭션 끝 무렵 버전 재확인 | 필요 | 버전 확인 |
| `OPTIMISTIC_FORCE_INCREMENT` | 끝 무렵 확인 + 버전 강제 증가 | 필요 | 버전 증가 `UPDATE` |
| `PESSIMISTIC_READ` | 남의 쓰기만 차단 | 불필요 | `FOR SHARE`, 미지원이면 `FOR UPDATE` |
| `PESSIMISTIC_WRITE` | 남의 읽기·쓰기 차단 | 불필요 | `FOR UPDATE` |
| `PESSIMISTIC_FORCE_INCREMENT` | 즉시 배타 락 + 즉시 버전 증가 | 필요 | 즉시 `UPDATE` 실행 |

출처: [Hibernate `LockMode` javadoc](https://docs.hibernate.org/orm/current/javadocs/org/hibernate/LockMode.html), 스펙 §3.5.4. 획득 시점은 스펙이 못 박았습니다 — "그런 락은 즉시 획득되어야 하고 트랜잭션이 끝날 때까지 유지되어야 한다."

Spring Data JPA에서는 `@Lock`으로 지정합니다. 쿼리 메서드뿐 아니라 **CRUD 메서드를 재선언해서도** 됩니다 ([Spring Data JPA — Locking](https://docs.spring.io/spring-data/jpa/reference/jpa/locking.html)).

```java
public interface InventoryItemRepository extends JpaRepository<InventoryItem, Long> {

    @Lock(LockModeType.PESSIMISTIC_WRITE)
    @QueryHints(@QueryHint(name = "jakarta.persistence.lock.timeout", value = "0"))  // NOWAIT
    Optional<InventoryItem> findWithLockById(Long id);
}
```

`jakarta.persistence.lock.timeout`은 밀리초이고, Hibernate는 세 값을 특수 처리합니다 — `0`은 `NOWAIT`, `-1`은 무한 대기, `-2`는 `SKIP LOCKED`입니다 ([`Timeouts`](https://github.com/hibernate/hibernate-orm/blob/main/hibernate-core/src/main/java/org/hibernate/Timeouts.java)).

세 값이 아닌 **`3000` 같은 임의의 대기 시간은 DB에 따라 무시됩니다.** Hibernate 7.4의 Dialect별 `LockingSupport`에 답이 있습니다.

- **MySQL 8.4 — 무시됩니다.** [`MySQLLockingSupport`](https://github.com/hibernate/hibernate-orm/blob/main/hibernate-core/src/main/java/org/hibernate/dialect/lock/internal/MySQLLockingSupport.java)의 `supportsWait()`이 `false`이고, "실제 락 타임아웃은 커넥션에 적용해야 한다"는 주석과 미연결 TODO를 남긴 채 `LockTimeoutType.NONE`을 반환합니다. 대기 시간을 줄이려면 세션 변수 `innodb_lock_wait_timeout`을 내립니다(Global·Session 양쪽 스코프).
- **PostgreSQL — 적용됩니다.** `PostgreSQLLockingSupport`가 `LockTimeoutType.CONNECTION`으로 `set local lock_timeout`을 실행합니다.

`0`과 `-2`는 양쪽 모두 SQL 절로 붙습니다(MySQL은 8 이상). 스펙도 "이식성 있는 애플리케이션은 이 힌트에 의존해서는 안 된다"고 적어두었습니다.

---

## 3. 예외가 어디서, 어떤 타입으로 올라오는가

낙관적 충돌은 **flush 시점**에 발견되고, `FlushModeType.AUTO`(기본값)에서 flush는 커밋 직전에 일어납니다. 즉 `@Transactional` 메서드의 **본문이 이미 끝난 뒤**입니다. 메서드 안에 `try/catch`를 둬도 잡히지 않습니다. 경로를 따라가 보면 이렇습니다.

1. `UPDATE`의 영향 행 수가 0 → Hibernate `StaleObjectStateException`
2. Hibernate [`ExceptionConverterImpl`](https://github.com/hibernate/hibernate-orm/blob/main/hibernate-core/src/main/java/org/hibernate/internal/ExceptionConverterImpl.java)이 `jakarta.persistence.OptimisticLockException`으로 변환하고, 커밋 중이면 `convertCommitException`이 `RollbackException`으로 한 번 더 감쌉니다
3. Spring `JpaTransactionManager.doCommit`이 `RollbackException`을 잡아 **원인(cause)** 을 꺼내 번역합니다
4. [`HibernateExceptionTranslator`](https://github.com/spring-projects/spring-framework/blob/main/spring-orm/src/main/java/org/springframework/orm/jpa/hibernate/HibernateExceptionTranslator.java)(Spring Framework 7.0)가 최종 타입을 정합니다

마지막 단계의 매핑 표입니다.

| 상황 | Hibernate 예외 | Spring 예외 |
|---|---|---|
| 버전 불일치 | `StaleObjectStateException` | `ObjectOptimisticLockingFailureException` |
| MySQL 1205 (락 대기 타임아웃) | `exception.LockTimeoutException` | `CannotAcquireLockException` |
| MySQL 1213 / SQLState 40001 (데드락) | `LockAcquisitionException` | `CannotAcquireLockException` |
| MySQL 3572 (`NOWAIT` 실패) | `LockAcquisitionException` | `CannotAcquireLockException` |

`exception.LockTimeoutException`은 `LockAcquisitionException`의 하위 타입이고 번역기가 이쪽을 먼저 검사합니다. 그래서 **비관적 락의 실패는 원인이 타임아웃이든 데드락이든 전부 `CannotAcquireLockException`** 으로 모입니다.

두 계열은 공통 조상을 공유합니다.

```text
ConcurrencyFailureException
├── OptimisticLockingFailureException → ObjectOptimisticLockingFailureException
└── PessimisticLockingFailureException → CannotAcquireLockException
```

재시도 코드를 한 번만 쓰고 싶다면 `ConcurrencyFailureException`을 잡습니다. 두 전략을 바꿔 끼워도 재시도 코드는 그대로입니다.

---

## 4. 선택 기준

### 4-1. 판단 표

| | 낙관적 락 | 비관적 락 |
|---|---|---|
| 충돌이 드물 때 | 대기 비용 0 | 매 조회가 락 획득 비용 |
| 충돌이 잦을 때 | 재시도 폭풍, 작업 전체 재실행 | 순차 처리로 수렴 |
| 트랜잭션이 길 때 | 끝에서 터져 전부 버립니다 | 락을 그만큼 오래 듭니다 |
| 화면 수정(detached) | 가능 — 버전을 클라이언트에 왕복 | 불가능 — 락이 트랜잭션을 못 넘음 |
| 커넥션 점유 | 짧음 | 락을 든 동안 계속 |

### 4-2. 낙관적 락이 지불하는 것

**재시도 책임이 애플리케이션으로 넘어옵니다.** 그리고 그 재시도는 아무 데서나 할 수 없습니다. 충돌이 커밋 시점에 나므로 재시도는 **트랜잭션 밖**에서, **새 트랜잭션으로** 해야 합니다. 같은 트랜잭션 안에서 다시 읽어봐야 MySQL `REPEATABLE READ`는 같은 스냅샷을 다시 줍니다. 영속성 컨텍스트에도 낡은 엔티티가 그대로 남아 있습니다.

Spring Retry를 쓴다면 중첩 순서는 기본값이 잡아줍니다. `@EnableRetry`의 `order` 기본값이 `Ordered.LOWEST_PRECEDENCE - 1`이고, 주석이 이유를 밝혀둡니다 — "`@Transactional` 동작을 담당하는 advice처럼 `LOWEST_PRECEDENCE` 순서를 갖는 다른 advice보다 **먼저** 적용되도록" ([`EnableRetry`](https://github.com/spring-projects/spring-retry/blob/main/src/main/java/org/springframework/retry/annotation/EnableRetry.java)). 즉 재시도가 트랜잭션을 감쌉니다.

### 4-3. 비관적 락이 지불하는 것

**DB 커넥션을 락 보유 시간만큼 점유합니다.** 여기서 기본값 조합 하나가 문제를 만듭니다.

- HikariCP `connectionTimeout` 기본값 **30초**, `maximumPoolSize` 기본값 **10** ([`HikariConfig`](https://github.com/brettwooldridge/HikariCP/blob/dev/src/main/java/com/zaxxer/hikari/HikariConfig.java))
- MySQL `innodb_lock_wait_timeout` 기본값 **50초**

같은 행에 11개 요청이 몰리면 10개가 커넥션을 쥔 채 락을 기다리고, 11번째부터는 커넥션을 못 받습니다. 락 대기는 50초까지 버티는데 커넥션 대기는 30초에 끊깁니다. **락 때문에 느려진 한 행이 서비스 전체의 커넥션 풀을 마르게 합니다.** 증상은 "재고 API 느림"이 아니라 "전체 API 타임아웃"으로 보입니다.

비관적 락을 쓰기로 했으면 **락 타임아웃을 커넥션 타임아웃보다 짧게** 내려야 합니다. MySQL이라면 2-3에서 본 대로 힌트가 아니라 세션 변수로 내립니다.

---

## 5. 예제 — 재고 차감

### 5-1. 클린하지 않은 코드 ❌

```java
@Service
@RequiredArgsConstructor
public class InventoryService {

    private final InventoryItemRepository repository;

    @Transactional
    public void decrease(Long itemId, int quantity) {
        InventoryItem item = repository.findById(itemId).orElseThrow();
        if (item.getStock() < quantity) {
            throw new OutOfStockException(itemId);
        }
        item.setStock(item.getStock() - quantity);
        // @Version 을 붙여뒀으니 안전하다고 생각합니다
    }
}
```

`@Version`이 붙어 있으니 재고가 틀리지는 않습니다. 대신 **동시 요청 중 하나는 500을 받습니다.** 호출한 쪽에서 `try/catch`로 감싸도 못 잡습니다 — 예외는 메서드가 끝난 뒤 커밋에서 나옵니다. 잃어버린 갱신을 고치고 그 자리에 간헐적 500을 놓은 것입니다.

### 5-2. 개선한 코드 ✔️

재시도를 트랜잭션 밖으로 빼고, 매 시도를 새 트랜잭션으로 만듭니다.

```java
@Service
@RequiredArgsConstructor
public class InventoryFacade {

    private static final int MAX_ATTEMPTS = 3;

    private final InventoryService inventoryService;   // 프록시 경유 — 자기 호출 금지

    public void decrease(Long itemId, int quantity) {
        for (int attempt = 1; ; attempt++) {
            try {
                inventoryService.decrease(itemId, quantity);
                return;
            }
            catch (ConcurrencyFailureException e) {   // 낙관적·비관적 실패를 함께 받습니다
                if (attempt >= MAX_ATTEMPTS) {
                    throw new InventoryBusyException(itemId, e);
                }
                sleepWithJitter(attempt);
            }
        }
    }

    private void sleepWithJitter(int attempt) {
        long base = 20L * attempt;
        try {
            Thread.sleep(base + ThreadLocalRandom.current().nextLong(base));
        }
        catch (InterruptedException ie) {
            Thread.currentThread().interrupt();
            throw new IllegalStateException(ie);
        }
    }
}
```

지터를 넣는 이유는 day89-deadlock.md와 같습니다. 고정 간격이면 충돌한 요청들이 다시 같은 순간에 모입니다.

### 5-3. 그런데 재고 차감에는 세 번째 답이 있습니다

위 두 전략은 "읽고 → 계산하고 → 쓴다"를 전제합니다. 차감은 그럴 필요가 없습니다.

```java
public interface InventoryItemRepository extends JpaRepository<InventoryItem, Long> {

    @Modifying(clearAutomatically = true, flushAutomatically = true)
    @Query("""
            UPDATE InventoryItem i
               SET i.stock = i.stock - :quantity
             WHERE i.id = :id
               AND i.stock >= :quantity
            """)
    int decreaseStock(@Param("id") Long id, @Param("quantity") int quantity);
}
```

영향 행 수가 `0`이면 재고가 부족했던 것이고, `1`이면 차감된 것입니다. 읽기와 쓰기가 한 문장이므로 충돌 구간이 없고, 재시도도 필요 없습니다.

```java
@Transactional
public void decrease(Long itemId, int quantity) {
    if (repository.decreaseStock(itemId, quantity) == 0) {
        throw new OutOfStockException(itemId);
    }
}
```

**락 전략을 고르기 전에 읽고-쓰는 왕복이 꼭 필요한지 먼저 봅니다.** 다만 공짜가 아닙니다. 스펙 §4.11이 직접 적어둔 내용입니다 — 벌크 갱신은 "데이터베이스 갱신 연산에 직접 매핑되며, **낙관적 락 검사를 우회한다**. 이식성 있는 애플리케이션은 필요하다면 버전 열의 값을 직접 갱신해야 한다." 그리고 "영속성 컨텍스트는 벌크 갱신·삭제의 결과와 동기화되지 않는다." `clearAutomatically = true`가 두 번째 문제를 막아줍니다.

---

## 6. 낙관적 락이 못 막는 것

버전 비교는 **그 행을 `UPDATE`할 때만** 일어납니다. 그래서 네 가지가 새어 나갑니다.

**① 읽기만 하고 다른 행을 쓰는 트랜잭션** — 재고를 읽어 주문 행을 만드는 트랜잭션은 재고 행을 `UPDATE`하지 않으므로 버전 비교가 실행되지 않습니다. 이때 쓰는 것이 `LockModeType.OPTIMISTIC`이고, 스펙은 이 모드가 "P1(Dirty read)과 P2(Non-repeatable read) 현상을 항상 막아야 한다"고 규정합니다.

**② 자식 컬렉션만 바뀌는 집계(aggregate)** — 주문에 항목을 추가해도 `orders` 행 자체의 열은 하나도 바뀌지 않습니다. 주문 총액 같은 불변식을 지켜야 한다면 부모 버전을 강제로 올립니다.

```java
// orders 행의 열은 그대로지만 version이 오릅니다
Order order = entityManager.find(Order.class, orderId,
        LockModeType.OPTIMISTIC_FORCE_INCREMENT);
order.addLine(new OrderLine(productId, quantity));
```

**③ 벌크 JPQL `UPDATE`** — 5-3에서 본 그대로, 버전을 우회합니다.

**④ 중복 `INSERT`** — 존재하지 않는 행에는 버전이 없습니다. "같은 쿠폰을 두 번 발급받는" 문제는 락이 아니라 유니크 제약으로 막습니다(day83-lock-types.md).

---

## 7. 함정

### 7-1. `@Version` 필드를 원시 타입으로 선언하면 `save()`가 `INSERT`를 냅니다

- **증상**: 분리된 엔티티를 `repository.save()`로 저장할 때 간헐적으로 PK 중복 오류가 납니다.
- **원인**: Spring Data는 `Persistable`을 구현하지 않은 엔티티에 `@Version` 속성이 있으면 ID가 아니라 **버전으로** 신규 여부를 판정합니다. 값이 `null`이면 신규, 원시 타입이고 `0`이면 신규로 봅니다 ([`PersistentEntityIsNewStrategy`](https://github.com/spring-projects/spring-data-commons/blob/main/src/main/java/org/springframework/data/mapping/model/PersistentEntityIsNewStrategy.java)). 그런데 Hibernate의 초기 버전 값이 `0`입니다. 즉 **한 번도 수정된 적 없는 기존 행**은 `long version = 0`이라 신규로 판정되고 `persist()` → `INSERT`가 나갑니다.
- **해법**: `@Version`은 래퍼 타입(`Long`, `Integer`)으로 선언합니다. `null`/`not null`로 신규 여부가 정확히 갈립니다.

### 7-2. 비관적 락이 걸리지 않고 조용히 넘어갑니다

- **증상**: `@Lock(PESSIMISTIC_WRITE)`를 붙였는데 로그에 `for update`가 안 보이고 잃어버린 갱신이 계속 납니다.
- **원인**: 트랜잭션이 없습니다. 비관적 락은 활성 트랜잭션을 요구하고, MySQL은 **autocommit이 꺼져 있을 때만** 잠금 조회가 동작합니다. 또는 `@Lock`을 네이티브 쿼리(`nativeQuery = true`)에 붙여 Hibernate가 락 모드를 적용할 자리가 없는 경우입니다.
- **해법**: 호출 경로에 `@Transactional`이 있는지 확인하고, 네이티브 쿼리라면 SQL에 `FOR UPDATE`를 직접 씁니다.

### 7-3. 인덱스 없는 조건에 `FOR UPDATE`를 걸어 테이블이 멈춥니다

- **증상**: 특정 배치가 돌 때만 무관한 API들이 1205 오류를 받습니다.
- **원인**: InnoDB의 락은 행이 아니라 **인덱스 레코드**에 걸립니다. `WHERE`가 인덱스를 못 타면 스캔한 모든 레코드가 잠깁니다(day83-lock-types.md).
- **해법**: `FOR UPDATE` 조회는 PK나 유니크 인덱스 단건으로 제한하고, `EXPLAIN`으로 확인한 뒤 붙입니다.

### 7-4. 락 타임아웃이 커넥션 타임아웃보다 길어 풀이 마릅니다

- **증상**: 한 상품에 트래픽이 몰린 순간 그 API가 아니라 **전체 API**가 타임아웃됩니다. PostgreSQL이면 1205 같은 오류조차 없이 요청이 영원히 매달립니다.
- **원인**: 4-3의 기본값 조합입니다. 락 대기 50초 > 커넥션 대기 30초. PostgreSQL은 `lock_timeout` 기본값이 `0`이라 안전망이 아예 없습니다.
- **해법**: 대기 상한을 커넥션 타임아웃보다 짧게 내리고 `CannotAcquireLockException`을 재시도 안내로 바꿉니다. 내리는 방법이 DB마다 다릅니다(2-3). PostgreSQL은 `SET LOCAL lock_timeout`을 씁니다 — 공식 문서가 `postgresql.conf` 전역 설정은 권하지 않습니다.

### 7-5. 재시도했는데 같은 값만 다시 읽습니다

- **증상**: 재시도 3회가 모두 같은 `ObjectOptimisticLockingFailureException`으로 끝납니다.
- **원인**: 재시도가 트랜잭션 안에 있습니다. `REPEATABLE READ`에서 재조회는 같은 스냅샷을 돌려주고, 영속성 컨텍스트에도 낡은 엔티티가 그대로입니다.
- **해법**: 재시도 루프를 트랜잭션 경계 **바깥**에 둡니다(5-2). Spring Retry를 쓴다면 `@Retryable`과 `@Transactional`을 다른 빈으로 분리합니다.

### 7-6. `PESSIMISTIC_READ`가 배타 락으로 동작합니다

- **증상**: 공유 락을 의도했는데 읽기끼리도 서로를 막습니다.
- **원인**: `FOR SHARE`를 지원하지 않는 DB에서 Hibernate가 `FOR UPDATE`로 대체합니다. 스펙도 이 치환을 허용합니다.
- **해법**: 실제 SQL을 로그로 검증합니다. 양쪽이 공유 락을 잡고 승격을 기다리면 그대로 데드락입니다.

### 7-7. 버전 열을 애플리케이션이 직접 건드립니다

- **증상**: 충돌이 감지되지 않거나, 반대로 멀쩡한 갱신이 실패합니다.
- **원인**: `item.setVersion(...)`을 직접 호출했거나, DTO 매핑 라이브러리가 버전 필드까지 복사했습니다. 스펙은 프로바이더만 버전을 설정하도록 규정합니다(§2.5).
- **해법**: `@Version` 필드에 setter를 만들지 않습니다. 화면에서 올라온 버전은 새로 조회한 엔티티에 대입하는 게 아니라 **조회한 버전과 비교해 직접 409를 반환**합니다.

---

## 8. 정리

1. 둘의 차이는 강도가 아니라 **시점**입니다. 비관적 락은 쓰기 전에, 낙관적 락은 쓴 뒤에 처리합니다.
2. 낙관적 락은 DB에 락을 걸지 않습니다. **유실을 예외로 환전**하는 것이고, 그 예외의 처리 코드가 설계의 절반입니다.
3. 낙관적 충돌은 커밋 시점에 터지므로 재시도는 트랜잭션 **밖**, **새 트랜잭션**으로 합니다.
4. `ConcurrencyFailureException` 하나로 두 전략의 실패를 함께 받습니다.
5. 비관적 락은 대기 상한을 **커넥션 타임아웃보다 짧게** 내립니다. 내리는 방법이 DB마다 다릅니다.
6. 단일 열 증감이라면 조건부 원자적 `UPDATE`를 먼저 검토합니다.

---

## 9. 참고자료

- [Jakarta Persistence 3.2 명세](https://jakarta.ee/specifications/persistence/3.2/jakarta-persistence-spec-3.2) — §2.5 엔티티 버전, §3.5 락과 동시성, §4.11 벌크 갱신·삭제
- [`jakarta.persistence.Version` javadoc](https://jakarta.ee/specifications/webprofile/11/apidocs/jakarta/persistence/version)
- [Hibernate `LockMode` javadoc](https://docs.hibernate.org/orm/current/javadocs/org/hibernate/LockMode.html)
- [Spring Data JPA — Locking](https://docs.spring.io/spring-data/jpa/reference/jpa/locking.html)
- [MySQL 8.4 — Locking Reads](https://dev.mysql.com/doc/refman/8.4/en/innodb-locking-reads.html) / [InnoDB 파라미터](https://dev.mysql.com/doc/refman/8.4/en/innodb-parameters.html)
- [PostgreSQL 17 — `lock_timeout`](https://www.postgresql.org/docs/17/runtime-config-client.html)
- 관련 챕터: day77-mvcc.md, day83-lock-types.md, day89-deadlock.md
