# 데드락 로그에서 범인을 찾는 법 — `LATEST DETECTED DEADLOCK`을 읽는 순서

새벽 배치가 돌 때마다 하루 몇 건씩 이 에러가 올라옵니다.

```
ERROR 1213 (40001): Deadlock found when trying to get lock; try restarting transaction
```

재시도를 붙이면 사용자에게는 안 보입니다. 그래서 대부분 거기서 끝납니다. 그런데 한 달 뒤 트래픽이 두 배가 되면 재시도 3번이 전부 실패하기 시작합니다. 재시도는 빈도를 숨기는 장치이고, 빈도를 줄이는 건 다른 작업입니다.

이 문서는 질문 하나에 답합니다. **데드락 로그를 어떻게 읽고, 거기서 어떤 코드를 고쳐야 하는지 알아내는가.**

기준 버전은 MySQL 8.4(InnoDB), Spring Framework 6.2입니다. 락의 종류는 `daily/day83-lock-types.md`에서 다뤘으므로 전제로 둡니다.

---

## 1. 핵심 개념 — 로그는 사이클의 마지막 두 변만 보여줍니다

데드락은 서로가 쥔 락을 서로가 기다려서 아무도 전진하지 못하는 상태입니다. InnoDB는 락 테이블의 waits-for 그래프에서 순환을 찾아내고, 둘 중 하나를 골라 롤백해 순환을 끊습니다.

> 여기서 생기는 착각이 하나 있습니다. 로그에 찍힌 SQL 두 줄이 **범인 두 명**이라고 믿는 것입니다. 로그는 사이클을 닫은 마지막 순간의 단면입니다. 그 두 문장은 "충돌이 드러난 지점"이고, 원인은 그 앞에서 이미 락을 집어둔 문장들입니다. 로그만 보고 `UPDATE` 두 줄을 째려봐도 답이 안 나오는 이유입니다.

공식 문서가 드는 전형적인 두 가지 발생 조건도 이 구조를 전제합니다. 여러 테이블의 행을 **반대 순서로** 잠그는 경우, 그리고 인덱스 레코드와 갭의 **범위**를 잠그면서 각자 일부만 얻는 경우입니다. ([InnoDB 데드락](https://dev.mysql.com/doc/refman/8.4/en/innodb-deadlocks.html))

전제가 하나 더 있습니다. 공식 문서는 격리 수준이 데드락 가능성 자체를 바꾸지 않는다고 적습니다. 격리 수준은 읽기 동작을 바꾸는 장치이고, 데드락은 쓰기 때문에 생기기 때문입니다(같은 문서). 격리 수준을 내려서 데드락이 줄었다면 **갭락과 락 읽기가 줄어든 것**입니다.

---

## 2. 로그를 켜는 게 먼저입니다

읽을 로그가 없으면 분석이 시작되지 않습니다. 그런데 기본 설정으로는 거의 항상 로그가 없습니다.

| 수단 | 기본값 | 무엇을 주는가 |
|---|---|---|
| `SHOW ENGINE INNODB STATUS` | — | **가장 최근 1건**만 |
| `innodb_print_all_deadlocks` | `OFF` | 모든 데드락을 에러 로그에 기록 |
| `INNODB_METRICS.lock_deadlocks` | — | 누적 발생 횟수 |

`innodb_print_all_deadlocks`를 켜지 않으면 마지막 데드락 정보만 볼 수 있습니다. ([innodb_print_all_deadlocks](https://dev.mysql.com/doc/refman/8.4/en/innodb-parameters.html)) 하루 10건이 나는 시스템에서 이건 치명적입니다. 조사하려고 접속한 순간 이미 다른 데드락이 그 자리를 덮었을 가능성이 높습니다.

```sql
-- 조사 기간 동안만 켭니다. 동적 변수라 재시작이 필요 없습니다.
SET GLOBAL innodb_print_all_deadlocks = ON;

-- 로그 파일 위치
SELECT @@log_error;

-- 누적 횟수 (추세 확인용)
SELECT NAME, COUNT FROM INFORMATION_SCHEMA.INNODB_METRICS
WHERE NAME = 'lock_deadlocks';
```

공식 문서도 디버깅이 끝나면 끄라고 명시합니다. ([데드락 최소화](https://dev.mysql.com/doc/refman/8.4/en/innodb-deadlocks-handling.html)) 데드락이 폭주할 때 켜져 있으면 에러 로그가 디스크를 먹습니다.

진행 중인 대기는 Performance Schema로 봅니다. 데드락이 난 **뒤**가 아니라 나기 **전**에 누가 누구를 막고 있는지 알려줍니다.

```sql
SELECT r.trx_query AS waiting_query, b.trx_query AS blocking_query
FROM performance_schema.data_lock_waits w
JOIN information_schema.innodb_trx r ON r.trx_id = w.requesting_engine_transaction_id
JOIN information_schema.innodb_trx b ON b.trx_id = w.blocking_engine_transaction_id;
```

---

## 3. 읽는 순서

아래는 포인트 이체 두 건이 맞붙은 상황을 가정해 재구성한 출력입니다. 실제 출력에는 `PHYSICAL RECORD` 16진수 덤프가 락마다 붙지만 분석에 거의 쓰이지 않아 생략했습니다.

```
------------------------
LATEST DETECTED DEADLOCK
------------------------
2026-12-02 03:14:07 0x7f4a1c0b5700
*** (1) TRANSACTION:
TRANSACTION 48213, ACTIVE 0 sec starting index read
mysql tables in use 1, locked 1
LOCK WAIT 4 lock struct(s), heap size 1136, 3 row lock(s), undo log entries 1
MySQL thread id 2841, query id 918342 10.0.3.21 shop_app updating
UPDATE member_point SET balance = balance - 500 WHERE member_id = 1007

*** (1) HOLDS THE LOCK(S):
RECORD LOCKS space id 214 page no 5 index PRIMARY of table `shop`.`member_point`
trx id 48213 lock_mode X locks rec but not gap
Record lock, heap no 9 PHYSICAL RECORD: n_fields 5; -- ... 덤프 생략

*** (1) WAITING FOR THIS LOCK TO BE GRANTED:
RECORD LOCKS space id 214 page no 5 index PRIMARY of table `shop`.`member_point`
trx id 48213 lock_mode X locks rec but not gap waiting

*** (2) TRANSACTION:
TRANSACTION 48214, ACTIVE 0 sec starting index read
mysql tables in use 1, locked 1
LOCK WAIT 4 lock struct(s), heap size 1136, 3 row lock(s), undo log entries 1
MySQL thread id 2847, query id 918351 10.0.3.22 shop_app updating
UPDATE member_point SET balance = balance + 500 WHERE member_id = 1002

*** (2) HOLDS THE LOCK(S):
-- ... 48214가 1007번 레코드에 건 lock_mode X locks rec but not gap

*** (2) WAITING FOR THIS LOCK TO BE GRANTED:
-- ... 48214가 1002번 레코드를 기다림: lock_mode X locks rec but not gap waiting

*** WE ROLL BACK TRANSACTION (1)
```

읽는 순서는 이렇습니다.

**1단계. 두 개의 SQL문을 먼저 뽑습니다.**
`(1)`은 1007번에게서 500을 빼려 하고, `(2)`는 1002번에게 500을 더하려 합니다. 둘 다 `member_point` 한 테이블입니다. "여러 테이블을 반대로 잠근 사례"가 아니라 **같은 테이블 안에서 두 행을 반대 순서로 잠근** 사례입니다.

**2단계. `index` 이름을 봅니다.** 분석의 절반이 여기서 끝납니다.
`index PRIMARY`면 PK로 정확히 한 행을 집은 것이고, 보조 인덱스 이름이면 그 인덱스 구간을 훑은 것입니다. 인덱스 이름이 예상과 다르면 그 쿼리가 의도한 인덱스를 못 탔다는 뜻입니다(`daily/day47-index-not-used.md`).

**3단계. `lock_mode` 수식어를 해독합니다.**

| 출력 | 의미 |
|---|---|
| `lock_mode X locks rec but not gap` | 그 레코드 하나만 잠금 |
| `lock_mode X` (수식어 없음) | 넥스트키락 — 레코드 + 앞쪽 갭 |
| `lock_mode X locks gap before rec` | 갭만 |
| `lock_mode X insert intention` | 삽입 의도락 |
| `lock mode S locks rec but not gap` | 공유락 — 보통 중복키 검사나 FK 검사 |
| 끝에 `waiting` | 아직 못 받고 대기 중 |

위 로그는 양쪽 다 `rec but not gap`입니다. 갭이 끼어 있지 않다는 건 **단순한 순서 뒤집힘**이라는 신호입니다. 반대로 `insert intention`이나 수식어 없는 `X`가 보이면 범위·갭 문제이고 조사 방향이 완전히 달라집니다.

**4단계. `WE ROLL BACK TRANSACTION (N)`은 범인이 아닙니다.**
InnoDB는 삽입·수정·삭제한 행 수를 기준으로 **작은 트랜잭션**을 롤백하려 합니다. ([데드락 탐지](https://dev.mysql.com/doc/refman/8.4/en/innodb-deadlock-detection.html)) 피해자 선정은 "누가 잘못했는가"와 아무 관계가 없습니다. 짧은 단건 API가 긴 배치 때문에 계속 희생되는 패턴이 여기서 나옵니다. 로그의 `(1)`, `(2)` 번호도 시간 순서가 아닙니다.

**5단계. 로그에 없는 것을 추정합니다.** 가장 중요한 단계입니다.
`(1)`은 `lock struct(s) 4`, `row lock(s) 3`을 들고 있는데 `HOLDS THE LOCK(S)`에는 락 하나만 찍혀 있습니다. 출력되는 건 사이클을 구성하는 락이고, 그 트랜잭션이 쥔 전부가 아닙니다. 공식 예제에서도 `4 lock struct(s), 2 row lock(s)`인 트랜잭션의 `HOLDS` 항목에 레코드락 하나만 나옵니다. ([데드락 예제](https://dev.mysql.com/doc/refman/8.4/en/innodb-deadlock-example.html))

즉 **직전에 실행된 문장은 로그에 안 나옵니다.** 복원하는 방법은 두 가지입니다.

1. `undo log entries`와 `row lock(s)` 숫자로 앞선 변경이 몇 건이었는지 가늠합니다.
2. 애플리케이션 로그에서 같은 시각·같은 trace id의 쿼리 목록을 꺼냅니다(`daily/day42-structured-log-trace-id.md`).

2번이 정답입니다. 데드락 분석은 DB 로그만으로 끝나지 않습니다. `ACTIVE 0 sec`은 트랜잭션이 막 시작했다는 뜻이고, `ACTIVE 180 sec`이면 트랜잭션이 너무 길다는 그 자체가 문제입니다.

---

## 4. 로그 생김새 → 원인 매핑

실무에서 보는 데드락은 몇 가지 모양으로 수렴합니다. 로그의 특징적인 단어로 분류하는 쪽이 빠릅니다.

### A. 양쪽 모두 `index PRIMARY` + `rec but not gap`

- **증상**: 같은 테이블의 서로 다른 PK 두 개를 서로 기다립니다.
- **원인**: 애플리케이션이 행을 잠그는 순서를 고정하지 않았습니다. 이체, 재고 상계, 상호 팔로우처럼 **두 행을 한 트랜잭션에서 건드리는 로직** 전부가 후보입니다.
- **해법**: 코드에서 잠금 순서를 PK 오름차순으로 고정합니다. 공식 문서의 권고와 같습니다 — 여러 테이블이나 같은 테이블의 다른 행 집합을 수정할 때는 **항상 같은 순서로** 수행하라.

### B. 한쪽에 `lock mode S locks rec but not gap`이 보이는 INSERT

- **증상**: `INSERT`만 하는 트랜잭션끼리 데드락이 납니다. 단건 삽입인데도 납니다.
- **원인**: 중복키 에러가 발생하면 InnoDB가 충돌한 인덱스 레코드에 **공유락**을 겁니다. 다른 세션이 그 행에 배타락을 쥐고 있다면(예: 그 행을 지우는 중) 공유락 요청들이 큐에 쌓이고, 배타락이 풀리는 순간 공유락이 동시에 허용되면서 서로 배타락으로 승격하지 못해 데드락이 됩니다. ([문장별 락 설정](https://dev.mysql.com/doc/refman/8.4/en/innodb-locks-set.html))
- **해법**: 유니크 충돌을 코드에서 선점하지 말고(`SELECT`로 먼저 확인하는 방식이 오히려 창을 넓힙니다) 중복키 예외를 받아 처리합니다. `DELETE` 후 재삽입 패턴은 `UPDATE`로 바꿉니다. 그리고 `INSERT ... ON DUPLICATE KEY UPDATE`는 완화책이 아닙니다 — 중복 유니크 키에 대해 **배타 넥스트키락**을 걸어서 범위가 더 넓어집니다(같은 문서).

### C. 수식어 없는 `lock_mode X` 또는 `insert intention waiting`

- **증상**: 겹치지 않는 값을 넣는데도 `INSERT`가 서로를 막습니다.
- **원인**: 넥스트키락과 갭락이 얽혔습니다. 삽입 의도락끼리는 같은 갭이라도 위치가 다르면 서로를 막지 않지만, 그 갭에 **갭락이나 넥스트키락이 이미 걸려 있으면** 기다립니다. ([InnoDB 락](https://dev.mysql.com/doc/refman/8.4/en/innodb-locking.html)) 범위 조건 `UPDATE`나 `SELECT ... FOR UPDATE`가 갭을 쥔 채로 삽입이 들어오는 조합입니다.
- **해법**: 범위 락의 폭을 줄입니다. 인덱스를 추가해 스캔 레코드 수를 줄이고, 락 읽기가 꼭 필요한지 재검토합니다.

### D. `index`가 PK도 아니고 의도한 인덱스도 아닌 경우

- **증상**: 단건 `UPDATE`인데 잠긴 범위가 넓고, 관계없는 행에서 충돌합니다.
- **원인**: `WHERE` 절 컬럼에 쓸 만한 인덱스가 없어 넓은 구간을 훑었습니다. 스캔 경로에 있던 행이 모두 잠깁니다.
- **해법**: `EXPLAIN`으로 확인하고 인덱스를 추가합니다. 공식 문서도 데드락 완화 수단으로 인덱스 추가를 명시합니다. 락 범위를 줄이는 수단은 코드가 아니라 인덱스입니다.

### E. 외래키가 있는 테이블의 자식 INSERT

- **증상**: 서로 다른 자식 행을 넣는데 데드락이 납니다.
- **원인**: FK 제약 검사가 부모 행에 공유락을 겁니다. `READ COMMITTED`로 내려도 FK 검사와 중복키 검사에서는 갭 락이 남습니다(같은 `InnoDB 락` 문서).
- **해법**: 부모 행을 미리 배타락으로 잡아 순서를 직렬화하거나, 핫한 부모 행을 쪼갭니다.

---

## 5. 코드로 보는 수정 — 패턴 A

가장 흔한 A 패턴을 실제로 고쳐봅니다. 포인트 이체입니다.

```java
// ❌ 호출마다 잠금 순서가 달라집니다 (생성자·필드 생략)
@Transactional
public void transfer(long senderId, long receiverId, long amount) {
    MemberPoint sender = lock(senderId);
    MemberPoint receiver = lock(receiverId);

    sender.withdraw(amount);
    receiver.deposit(amount);
}
```

1007 → 1002 이체와 1002 → 1007 이체가 동시에 들어오면 잠금 순서가 정확히 반대가 됩니다. 로그에 찍힌 그 상황입니다.

```java
// ✔️ 잠금 순서를 ID 오름차순으로 고정합니다
@Transactional
public void transfer(long senderId, long receiverId, long amount) {
    if (senderId == receiverId) {
        throw new IllegalArgumentException("same account");
    }

    long firstId = Math.min(senderId, receiverId);
    long secondId = Math.max(senderId, receiverId);

    // 잠금은 항상 작은 ID부터. 비즈니스 의미와 무관한 순서지만 그게 핵심입니다.
    MemberPoint first = lock(firstId);
    MemberPoint second = lock(secondId);

    MemberPoint sender = (senderId == firstId) ? first : second;
    MemberPoint receiver = (receiverId == firstId) ? first : second;

    sender.withdraw(amount);
    receiver.deposit(amount);
}

private MemberPoint lock(long memberId) {
    return repository.findByIdForUpdate(memberId)
            .orElseThrow(() -> new IllegalArgumentException("member not found: " + memberId));
}
```

```java
public interface MemberPointRepository extends JpaRepository<MemberPoint, Long> {

    @Lock(LockModeType.PESSIMISTIC_WRITE)
    @Query("select p from MemberPoint p where p.memberId = :memberId")
    Optional<MemberPoint> findByIdForUpdate(@Param("memberId") long memberId);
}
```

배치도 같은 원리입니다. `HashSet<Long>`을 그대로 순회하면 호출마다 순서가 달라지므로, `memberIds.stream().distinct().sorted().toList()`로 정렬한 뒤 처리합니다.

주의할 점이 하나 있습니다. 단일 `UPDATE ... WHERE id IN (...)`은 `IN` 절에 적은 순서대로 잠그지 않습니다. 옵티마이저가 정한 접근 순서를 따릅니다. 순서를 애플리케이션이 통제하려면 문장을 쪼개야 합니다. 쪼개면 왕복이 늘어나므로, 데드락 빈도와 지연 사이의 트레이드오프입니다.

---

## 6. 재시도 — Spring Boot 3.x에서 무엇을 잡는가

공식 문서는 분명하게 말합니다. 데드락은 위험하지 않고, 다시 시도하면 됩니다. 그러니 재시도는 선택이 아닙니다.

문제는 **무엇을 잡느냐**입니다. 여기서 틀리는 경우가 많습니다.

Spring Framework 6.0부터 JDBC 예외 변환의 기본 구현은 `SQLExceptionSubclassTranslator`입니다. 경로는 이렇습니다.

```
MySQL 1213  →  SQLSTATE 40001  →  SQLTransactionRollbackException
            →  CannotAcquireLockException
```

`SQLExceptionSubclassTranslator`는 `SQLTransactionRollbackException`을 받으면 SQLSTATE가 정확히 `"40001"`일 때 `CannotAcquireLockException`을, 그 밖에는 `PessimisticLockingFailureException`을 돌려줍니다. ([SQLStateSQLExceptionTranslator](https://github.com/spring-projects/spring-framework/blob/main/spring-jdbc/src/main/java/org/springframework/jdbc/support/SQLStateSQLExceptionTranslator.java))

그래서 **`DeadlockLoserDataAccessException`을 잡으면 안 걸립니다.** 그 예외는 레거시 `SQLErrorCodeSQLExceptionTranslator`(클래스패스 루트에 `sql-error-codes.xml`을 둬야 활성화) 경로에서만 나옵니다. 예전 블로그를 보고 그대로 쓰면 재시도가 조용히 동작하지 않습니다.

```java
// ❌ 재시도가 트랜잭션 안에 있습니다 — 이미 롤백된 트랜잭션 위에서 다시 시도합니다
@Transactional
@Retryable(retryFor = CannotAcquireLockException.class, maxAttempts = 3)
public void transfer(long senderId, long receiverId, long amount) { ... }
```

데드락이 나면 그 트랜잭션은 이미 롤백 상태입니다. 같은 트랜잭션 경계 안에서 재시도해도 커밋 시점에 터집니다. 재시도는 반드시 트랜잭션 **밖**에 있어야 합니다.

```java
// ✔️ 재시도 경계가 트랜잭션 경계보다 바깥입니다
@Service
public class PointTransferFacade {

    private final PointTransferService transferService; // @Transactional은 이쪽

    public PointTransferFacade(PointTransferService transferService) {
        this.transferService = transferService;
    }

    @Retryable(
            retryFor = CannotAcquireLockException.class,
            maxAttempts = 3,
            backoff = @Backoff(delay = 50, multiplier = 2.0, random = true)
    )
    public void transfer(long senderId, long receiverId, long amount) {
        transferService.transfer(senderId, receiverId, amount);
    }
}
```

`retryFor`는 Spring Retry 2.x의 속성입니다. `include`와 `value`는 `retryFor`로, `exclude`는 `noRetryFor`로 대체되어 deprecated 상태입니다. ([Retryable Javadoc](https://docs.spring.io/spring-retry/docs/2.0.11/apidocs/org/springframework/retry/annotation/Retryable.html))

`random = true`로 지터를 넣는 이유는 명확합니다. 지터가 없으면 두 트랜잭션이 똑같은 간격으로 깨어나 다시 충돌합니다.

재시도 횟수는 메트릭으로 내보냅니다(`daily/day54-golden-signals.md`). 숨긴 양을 재지 않으면 한계에 도달한 시점을 모릅니다.

---

## 7. 데드락과 락 대기 타임아웃은 다릅니다

둘 다 "락 때문에 실패"로 보이지만 복구 책임이 다릅니다.

| | 데드락 | 락 대기 타임아웃 |
|---|---|---|
| 에러 | 1213 | 1205 |
| SQLSTATE | `40001` | `HY000` |
| 탐지 | 즉시(사이클 발견 시) | `innodb_lock_wait_timeout` 경과 후(기본 50초) |
| 롤백 범위 | 트랜잭션 전체 | **직전 문장만** |
| Spring 예외 | `CannotAcquireLockException` | 매핑되지 않음 |

(에러 코드·SQLSTATE는 [서버 에러 레퍼런스](https://dev.mysql.com/doc/mysql-errors/8.4/en/server-error-reference.html), 타임아웃 기본값 50초와 문장 단위 롤백은 [innodb_lock_wait_timeout](https://dev.mysql.com/doc/refman/8.4/en/innodb-parameters.html))

1205에서 문장만 롤백된다는 점이 특히 위험합니다. 트랜잭션은 살아 있고 앞선 변경은 그대로 남습니다. 애플리케이션이 예외를 삼키고 커밋하면 **절반만 적용된 트랜잭션**이 커밋됩니다. 전체 롤백을 원하면 `--innodb-rollback-on-timeout`으로 서버를 띄워야 하고, 이 변수는 동적이 아니라 재시작이 필요합니다.

Spring의 `@Transactional`을 쓰면 예외가 올라가며 롤백 마크가 찍히니 보통은 안전합니다. 문제는 예외를 `try-catch`로 삼키는 코드입니다.

참고로 PostgreSQL은 접근이 다릅니다. 모든 대기에서 사이클을 찾지 않고, `deadlock_timeout`(기본 1초)만큼 기다린 **뒤에야** 검사합니다. 1초 안에 풀리는 대기는 검사 비용이 아예 들지 않습니다. ([런타임 설정 — 락](https://www.postgresql.org/docs/18/runtime-config-locks.html)) 대기 자체를 로그로 남기려면 `log_lock_waits`가 필요하고, PostgreSQL 18 기준 기본값은 `off`입니다. ([로깅 설정](https://www.postgresql.org/docs/18/runtime-config-logging.html)) 개발 버전 문서에서는 `on`으로 바뀌었습니다. ([devel](https://www.postgresql.org/docs/devel/runtime-config-logging.html))

---

## 8. 함정

**로그가 덮어씌워져 분석이 불가능합니다**

- **증상**: 데드락 알림을 받고 `SHOW ENGINE INNODB STATUS`를 쳤는데 전혀 다른 쿼리가 나옵니다.
- **원인**: 이 명령은 가장 최근 1건만 보여줍니다. 그 사이 다른 데드락이 났습니다.
- **해법**: `innodb_print_all_deadlocks`를 켜고 에러 로그를 수집 대상에 넣습니다. 조사 후 끕니다.

**재시도를 붙였는데 여전히 실패합니다**

- **증상**: `@Retryable`이 분명히 있는데 1213이 그대로 올라옵니다.
- **원인**: 둘 중 하나입니다. `@Transactional`과 `@Retryable`이 같은 메서드에 있거나, `DeadlockLoserDataAccessException`을 잡고 있습니다.
- **해법**: 재시도 경계를 별도 빈으로 빼고 `CannotAcquireLockException`을 잡습니다. 같은 클래스 내부 호출은 프록시를 거치지 않아 두 애너테이션 모두 무시된다는 점도 확인합니다(`daily/day44-proxy-aop.md`).

**데드락 탐지를 끄면 데드락이 사라진다고 생각합니다**

- **증상**: `innodb_deadlock_detect = OFF`로 바꾼 뒤 1213이 안 보입니다.
- **원인**: 사라진 게 아니라 1205로 바뀐 것입니다. 사이클은 `innodb_lock_wait_timeout`이 만료될 때까지 유지됩니다.
- **해법**: 기본값 `ON`을 유지합니다. 끄는 건 동시성이 매우 높아 탐지 자체가 병목일 때의 선택지이고, 그때는 타임아웃을 함께 크게 낮춰야 합니다. ([데드락 탐지](https://dev.mysql.com/doc/refman/8.4/en/innodb-deadlock-detection.html))

**`TOO DEEP OR LONG SEARCH IN THE LOCK TABLE WAITS-FOR GRAPH`가 찍힙니다**

- **증상**: 사이클이 없어 보이는데 롤백됩니다.
- **원인**: waits-for 리스트가 200개 트랜잭션에 도달했거나, 검사할 락이 100만 개를 넘었습니다. 둘 중 하나면 데드락으로 간주하고 검사하던 트랜잭션을 롤백합니다(같은 문서).
- **해법**: 개별 쿼리 튜닝이 아니라 한 행에 몰린 동시성 자체를 줄여야 합니다(`daily/day63-hot-key.md`).

**격리 수준을 낮춰서 "해결"했다고 보고합니다**

- **증상**: `READ COMMITTED`로 내리니 데드락이 줄었습니다.
- **원인**: 갭락과 넥스트키락이 사라져 락 범위가 좁아진 효과입니다. 격리 수준이 데드락 가능성 자체를 바꾸는 건 아닙니다(공식 문서는 명시적으로 그렇게 적습니다). 그리고 FK 검사와 중복키 검사에서는 갭락이 그대로 남습니다.
- **해법**: 효과가 있어도 원인(잠금 순서, 인덱스)은 그대로 남아 있다는 걸 기록합니다. 격리 수준 변경은 팬텀 읽기 같은 다른 이상현상을 데려옵니다(`daily/day71-isolation-anomaly.md`).

**단건 INSERT/DELETE만 하는데 데드락이 난다고 의심조차 안 합니다**

- **증상**: 트랜잭션에 문장이 하나뿐인데 1213이 납니다.
- **원인**: 중복키 검사의 공유락, FK 검사, 보조 인덱스의 넥스트키락 때문입니다. 공식 문서도 한 행만 삽입·삭제하는 트랜잭션에서 데드락이 날 수 있다고 적습니다.
- **해법**: 로그의 `index` 이름과 `lock_mode` 수식어로 4절의 B·C·E 패턴을 먼저 확인합니다.

---

## 9. 참고자료

- MySQL 8.4: [InnoDB 데드락](https://dev.mysql.com/doc/refman/8.4/en/innodb-deadlocks.html) · [예제](https://dev.mysql.com/doc/refman/8.4/en/innodb-deadlock-example.html) · [탐지](https://dev.mysql.com/doc/refman/8.4/en/innodb-deadlock-detection.html) · [최소화·처리](https://dev.mysql.com/doc/refman/8.4/en/innodb-deadlocks-handling.html) · [InnoDB 락](https://dev.mysql.com/doc/refman/8.4/en/innodb-locking.html) · [문장별 락 설정](https://dev.mysql.com/doc/refman/8.4/en/innodb-locks-set.html) · [설정 변수](https://dev.mysql.com/doc/refman/8.4/en/innodb-parameters.html) · [에러 레퍼런스](https://dev.mysql.com/doc/mysql-errors/8.4/en/server-error-reference.html)
- Spring: [`SQLStateSQLExceptionTranslator` 소스](https://github.com/spring-projects/spring-framework/blob/main/spring-jdbc/src/main/java/org/springframework/jdbc/support/SQLStateSQLExceptionTranslator.java) · [Spring Retry `@Retryable`](https://docs.spring.io/spring-retry/docs/2.0.11/apidocs/org/springframework/retry/annotation/Retryable.html)
- 관련 챕터: `daily/day83-lock-types.md`, `daily/day77-mvcc.md`, `daily/day71-isolation-anomaly.md`, `daily/day47-index-not-used.md`
