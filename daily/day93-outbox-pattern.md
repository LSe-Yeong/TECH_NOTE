# DB는 커밋됐는데 이벤트는 안 나갔다 — Outbox 패턴이 사는 보장과 사지 못하는 보장

## 1. 핵심 개념 — 두 시스템에 쓰는 순간 생기는 틈

주문을 저장하고 `OrderCreated`를 발행하는 코드는 보통 이렇게 생겼습니다.

```java
@Transactional
public void placeOrder(OrderCommand command) {
    Order order = orderRepository.save(Order.from(command));
    kafkaTemplate.send("order-events", new OrderCreated(order.getId()));
}
```

두 줄입니다. 그런데 이 두 줄은 서로 다른 시스템에 쓰고 있고, 둘을 함께 묶어줄 트랜잭션 관리자는 없습니다. 하나의 비즈니스 동작이 독립된 두 저장소를 갱신하는 이 상황을 **이중 쓰기(dual write)** 라고 부릅니다.

깨지는 방향이 두 개 있습니다.

1. **DB는 커밋됐는데 발행이 실패한다** — 주문 행은 존재하는데 배송·정산 서비스는 그 주문을 영원히 모릅니다.
2. **발행은 됐는데 DB가 롤백된다** — 소비자는 존재하지 않는 주문 번호로 결제를 시작합니다.

> 이 틈은 평소에 안 보입니다. 브로커가 느려지거나 인스턴스가 배포로 내려가는 순간에만 벌어지고, 그때 유실된 이벤트는 로그에도 안 남습니다. "주문은 있는데 배송이 안 걸린 건이 하루에 몇 건"이 월말 정산에서 발견되는 식으로 드러납니다.

Outbox 패턴은 이 문제를 해결하는 게 아니라 **문제를 옮깁니다.** 두 시스템에 쓰는 일을 한 시스템에 쓰는 일로 바꿔서, DB가 이미 공짜로 주고 있는 보장 하나(단일 트랜잭션의 원자성)만으로 버티게 만듭니다.

## 2. 왜 2PC가 답이 아닌가

"분산 트랜잭션 쓰면 되지 않나"가 먼저 떠오릅니다. 실무에서 안 쓰는 이유는 세 가지입니다.

- **참여할 수 없는 브로커가 있습니다.** Kafka는 자체 트랜잭션 API만 제공하고 XA 리소스로 참여하지 않습니다. DB와 한 트랜잭션에 묶을 방법이 애초에 없습니다.
- **가용성이 곱해집니다.** 2PC는 쓰기 한 번마다 두 시스템이 모두 살아 있어야 합니다. DB 99.9% × 브로커 99.9%는 99.9%보다 낮습니다.
- **코디네이터가 새 단일 장애점이 됩니다.** 준비 단계 후 코디네이터가 죽으면 양쪽 리소스에 락이 걸린 채 멈춥니다.

Outbox는 반대 방향입니다. 발행을 **포기하지 않고 미룹니다.** 지금 당장 브로커가 죽어 있어도 상관없는 구조로 만드는 쪽을 택합니다.

## 3. 구조

구성요소는 두 개뿐입니다.

### 3-1. Outbox 테이블

업무 데이터와 **같은 데이터베이스, 같은 트랜잭션**에 쓰이는 전용 테이블입니다. 발행할 메시지를 그대로 담습니다.

```sql
CREATE TABLE outbox_message (
    id            UUID         PRIMARY KEY,
    aggregate_type VARCHAR(255) NOT NULL,   -- 'Order' — 토픽 라우팅 키
    aggregate_id  VARCHAR(255) NOT NULL,   -- 주문 ID — 메시지 키(순서 보장 단위)
    event_type    VARCHAR(255) NOT NULL,   -- 'OrderCreated'
    payload       JSONB        NOT NULL,
    created_at    TIMESTAMPTZ  NOT NULL DEFAULT now()
);
```

핵심은 이 테이블이 **큐**라는 점입니다. INSERT만 하고, 내용을 나중에 수정하지 않습니다. `aggregate_id`를 따로 두는 이유는 뒤에서 순서를 이야기할 때 나옵니다.

### 3-2. 릴레이(Relay)

커밋된 outbox 행을 읽어 브로커로 보내는 별도 프로세스입니다. 구현 방식이 두 갈래입니다.

1. **폴링 퍼블리셔** — 주기적으로 `SELECT`해서 보내고 지웁니다. 애플리케이션 코드로 끝나서 추가 인프라가 없습니다.
2. **로그 기반 CDC** — DB의 트랜잭션 로그(Postgres WAL, MySQL binlog)를 읽어서 보냅니다. Debezium이 이 방식이고, 테이블을 폴링하지 않으므로 DB 부하와 지연이 낮습니다.

AWS 설계 패턴 가이드도 이 두 가지를 선택지로 제시합니다([Transactional outbox pattern, AWS Prescriptive Guidance](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html)).

## 4. 코드로 보는 구성

### 4-1. 쓰기 — 두 INSERT를 한 트랜잭션에

```java
@Service
@RequiredArgsConstructor
public class OrderService {

    private final OrderRepository orderRepository;
    private final OutboxMessageRepository outboxRepository;
    private final ObjectMapper objectMapper;

    @Transactional
    public Long placeOrder(OrderCommand command) {
        Order order = orderRepository.save(Order.from(command));

        OutboxMessage message = OutboxMessage.builder()
                .id(UUID.randomUUID())
                .aggregateType("Order")
                .aggregateId(order.getId().toString())
                .eventType("OrderCreated")
                .payload(objectMapper.valueToTree(OrderCreated.from(order)))
                .build();
        outboxRepository.save(message);

        return order.getId();
    }
}
```

바뀐 것은 `kafkaTemplate.send()`가 `outboxRepository.save()`로 교체된 것뿐입니다. 이제 둘은 같은 커넥션, 같은 트랜잭션입니다. 주문 저장이 롤백되면 메시지도 같이 사라집니다. **발행할 메시지가 남아 있다는 사실 자체가 "업무 데이터가 커밋됐다"는 증거**가 됩니다.

### 4-2. 릴레이 — 폴링 퍼블리셔

```java
@Component
@RequiredArgsConstructor
public class OutboxRelay {

    private final OutboxMessageRepository outboxRepository;
    private final KafkaTemplate<String, String> kafkaTemplate;

    @Scheduled(fixedDelay = 500)
    @Transactional
    public void publish() {
        List<OutboxMessage> batch = outboxRepository.pollBatch(100);

        for (OutboxMessage message : batch) {
            kafkaTemplate.send(
                    "order-events",
                    message.getAggregateId(),          // 메시지 키 = 파티션 결정
                    message.getPayload().toString()
            ).join();                                   // 전송 확인까지 대기
            outboxRepository.delete(message);
        }
    }
}
```

```java
public interface OutboxMessageRepository extends JpaRepository<OutboxMessage, UUID> {

    @Query(value = """
            SELECT * FROM outbox_message
            ORDER BY created_at, id
            LIMIT :size
            FOR UPDATE SKIP LOCKED
            """, nativeQuery = true)
    List<OutboxMessage> pollBatch(@Param("size") int size);
}
```

`FOR UPDATE SKIP LOCKED`가 여기서 전부입니다. 이게 없으면 인스턴스 3대가 같은 행을 집어서 같은 메시지를 3번 보냅니다. 있으면 한 인스턴스가 잡은 행은 나머지가 건너뛰고 다음 행으로 갑니다. 락은 트랜잭션이 끝날 때까지 유지되므로, 전송 중 인스턴스가 죽어도 커밋이 안 됐으니 행은 그대로 남아 다음 라운드에 다시 집힙니다.

### 4-3. 실행 흐름

정상 경로:

```
요청 → [트랜잭션] order INSERT + outbox INSERT → 커밋
     → 릴레이 폴링 → Kafka 전송 ack → outbox DELETE 커밋
```

브로커가 죽어 있는 경우:

```
요청 → [트랜잭션] order INSERT + outbox INSERT → 커밋   ← 사용자는 성공 응답을 받습니다
     → 릴레이 전송 실패 → 롤백 → 행 그대로 남음
     → (브로커 복구) → 다음 폴링에서 전송 성공
```

릴레이가 전송 직후 DELETE 커밋 전에 죽은 경우:

```
     → Kafka 전송 ack → (프로세스 종료) → DELETE 미커밋
     → 재시작 후 같은 행을 다시 전송   ← 중복 발생
```

마지막 경로가 이 패턴의 본질을 보여줍니다. **유실을 중복으로 바꾼 것**입니다.

## 5. 이 패턴이 사는 것과 못 사는 것

### 5-1. 사는 것

커밋된 업무 데이터에 대응하는 메시지는 **언젠가는 반드시 한 번 이상** 브로커에 도달합니다. 브로커가 몇 시간 죽어 있어도 outbox 행은 DB에 남아 있습니다.

### 5-2. 못 사는 것 — 세 가지

- **중복 없음(exactly-once)** — 4-3의 마지막 경로 때문에 불가능합니다. 소비자가 멱등해야 합니다. AWS 가이드도 중복 메시지를 첫 번째 고려사항으로 적고 있습니다. `exactly-once`라는 단어가 실제로 보장하는 범위는 day87-exactly-once-myth.md에서 다뤘고, 멱등 소비자를 만드는 방법은 day21-idempotency.md에 있습니다.
- **전역 순서** — `SKIP LOCKED`로 병렬 처리를 사면 순서를 팝니다. 인스턴스 A가 1번 행을, B가 2번 행을 집으면 2번이 먼저 발행될 수 있습니다. 그래서 `aggregate_id`를 메시지 키로 씁니다. **같은 주문의 이벤트끼리만** 같은 파티션에서 순서가 보장되면 대부분의 업무는 성립합니다. 전역 순서가 정말 필요하면 릴레이를 한 대로 제한하는 것 말고는 방법이 없고, 그러면 처리량 상한이 생깁니다.
- **즉시성** — 폴링 주기만큼 지연이 더해집니다. 500ms 주기면 평균 250ms가 공짜로 붙습니다.

### 5-3. 언제 쓰지 않는가

- 이벤트를 놓쳐도 되는 경우. 조회수 집계용 이벤트에 outbox 테이블과 릴레이를 붙이는 건 과합니다.
- 업무 데이터와 메시지가 같은 DB에 있을 수 없는 경우. outbox의 전제는 "같은 트랜잭션"이고, 그게 안 되면 패턴 자체가 성립하지 않습니다.
- 여러 서비스의 DB를 함께 바꿔야 하는 경우. 그건 outbox가 아니라 Saga가 다루는 문제입니다. outbox는 "내 DB의 변경을 밖으로 알리는 일"까지만 책임집니다.

## 6. 흔한 가짜 Outbox

Spring에서 가장 자주 보는 잘못된 구현입니다.

```java
// ❌ 트랜잭션 이벤트 리스너에서 브로커로 직접 발행
@Transactional
public void placeOrder(OrderCommand command) {
    Order order = orderRepository.save(Order.from(command));
    eventPublisher.publishEvent(new OrderCreated(order.getId()));
}

@TransactionalEventListener   // 기본 phase = AFTER_COMMIT
public void on(OrderCreated event) {
    kafkaTemplate.send("order-events", event);   // 커밋 후에 실행됩니다
}
```

"커밋 후에 보내니까 롤백된 이벤트는 안 나간다"는 절반만 맞습니다. 두 번째 실패 모드는 막았지만 **첫 번째 실패 모드는 그대로**입니다. `AFTER_COMMIT` 시점에는 트랜잭션이 이미 끝났으므로, 여기서 `send()`가 실패하면 되돌릴 대상이 없습니다. 예외를 던져도 커밋은 취소되지 않고, 이벤트는 조용히 사라집니다. 재시도 큐도 없습니다.

```java
// ✔️ 커밋 전에, 같은 트랜잭션 안에서 DB에만 쓴다
@TransactionalEventListener(phase = TransactionPhase.BEFORE_COMMIT)
public void on(OrderCreated event) {
    outboxRepository.save(OutboxMessage.from(event));
}
```

리스너를 쓰더라도 리스너가 하는 일은 **DB 쓰기**여야 하고, 시점은 커밋 전이어야 합니다. 브로커 호출은 릴레이로 내보냅니다. 트랜잭션 경계가 정확히 어디서 끝나는지는 day50-transaction-propagation.md와 함께 보면 선명해집니다.

## 7. 폴링과 CDC, 무엇을 고르는가

| 기준 | 폴링 퍼블리셔 | 로그 기반 CDC (Debezium) |
|---|---|---|
| 추가 인프라 | 없음 | Kafka Connect 또는 임베디드 엔진 |
| 지연 | 폴링 주기에 비례 | 트랜잭션 로그 기록 직후 |
| DB 부하 | 주기적 쿼리 + DELETE로 인한 테이블 변동 | 읽기 쿼리 없음 |
| 순서 | 병렬 릴레이면 깨짐 | 로그 순서 그대로 |
| 운영 난이도 | 낮음 | 복제 슬롯·스키마 변경·커넥터 장애 관리 필요 |
| 적합한 상황 | 서비스 수가 적고 초 단위 지연 허용 | 지연이 중요하거나 테이블 수가 많음 |

**폴링으로 시작하는 쪽이 보통 맞습니다.** CDC는 지연이나 DB 부하가 실제로 측정된 문제가 된 다음에 도입합니다. 9절의 세 번째 함정이 CDC가 데려오는 운영 비용을 보여줍니다.

## 8. 실무에서 찾아보는 Outbox

### 8-1. Debezium Outbox Event Router (3.7 기준)

Debezium은 outbox 테이블을 읽어 토픽으로 라우팅하는 SMT(Single Message Transform)를 기본 제공합니다. 기대하는 컬럼 구조는 `id`(uuid), `aggregatetype`, `aggregateid`, `type`, `payload`입니다. `route.by.field` 기본값이 `aggregatetype`이라, 이 컬럼 값이 토픽 이름의 일부로 치환됩니다. `aggregateid`는 Kafka 메시지 키가 되어 같은 애그리거트의 이벤트가 한 파티션에 모입니다. `id`는 메시지 헤더로 실려 나가고, 문서는 이 값으로 중복을 제거할 수 있다고 안내합니다.

설계상 두 가지가 문서에 명시돼 있습니다. **outbox 테이블은 큐로 동작하므로 레코드 수정을 허용하지 않고, SMT는 outbox 테이블의 `DELETE` 작업을 자동으로 걸러냅니다.** 삭제가 토픽으로 새지 않으므로, 행을 지워서 테이블을 비우는 운영이 가능합니다([Outbox Event Router, Debezium 3.7](https://debezium.io/documentation/reference/stable/transformations/outbox-event-router.html)).

<!-- TODO: 확인 필요 — "INSERT 직후 같은 트랜잭션에서 DELETE해도 CDC가 INSERT를 잡는다"는 구현은 로그 기반이라는 성질상 성립하지만, Debezium 공식 문서가 권장 방식으로 명시한 문장은 찾지 못했습니다. 실제 도입 시 대상 DB·플러그인 조합으로 직접 검증이 필요합니다. -->

### 8-2. Spring Modulith Event Publication Registry (2.2 기준)

Spring Modulith는 같은 아이디어를 **애플리케이션 내부 이벤트**에 적용합니다. 이벤트가 발행되면 그걸 받을 트랜잭션 리스너를 찾아 **리스너별로 1건씩** 발행 로그를 원래 업무 트랜잭션 안에 기록합니다. 리스너가 성공하면 해당 항목을 완료 처리하고, 실패하면 남겨서 재시도 대상으로 둡니다.

`@ApplicationModuleListener`는 `@Async` + `@Transactional(propagation = REQUIRES_NEW)` + `@TransactionalEventListener`의 조합입니다. 즉 커밋 후 비동기로, 자기 트랜잭션에서 실행됩니다. 이 로그가 없으면 비동기 리스너 실패는 그대로 유실입니다.

운영에서 알아둘 설정이 셋 있습니다.

- `spring.modulith.events.completion-mode` (1.3부터) — `UPDATE`가 기본입니다. 완료된 항목을 지우지 않고 완료 시각만 기록하므로, **주기적으로 비우지 않으면 테이블이 무한히 커집니다.** `DELETE`는 완료 시 삭제하고, `ARCHIVE`는 별도 보관 테이블로 옮깁니다.
- `spring.modulith.events.republish-outstanding-events-on-restart` — 기본값은 `false`입니다. 문서는 다중 인스턴스 배포에서 켜는 것을 권하지 않습니다. 다른 인스턴스가 아직 처리 중일 수 있기 때문입니다.
- `spring.modulith.events.externalization.mode` — `outbox`로 두면 외부 outbox 구현에 위임합니다.

외부 브로커로 내보낼 때는 이벤트 타입에 `@Externalized`를 붙이고 `spring-modulith-events-kafka` 같은 모듈을 추가합니다. 발행 자체는 트랜잭션 이벤트 리스너로 구현돼 있고, 브로커 장애는 이 발행 로그가 막아줍니다([Working with Application Events, Spring Modulith 2.2](https://docs.spring.io/spring-modulith/reference/events.html)).

## 9. 함정

**(1) 릴레이의 배치 전송 결과를 확인하지 않는다**

- **증상**: 메시지 일부만 브로커에 도달했는데 outbox 테이블은 깨끗하게 비어 있습니다. 어떤 게 유실됐는지 추적할 근거가 사라집니다.
- **원인**: `sendMessageBatch` 류의 배치 API는 **부분 실패**를 반환합니다. 응답의 실패 목록을 보지 않고 배치 전체를 `deleteAllInBatch`로 지우면, 실패한 항목까지 성공으로 처리됩니다.
- **해법**: 배치 응답에서 성공한 ID만 모아 그 ID로만 삭제합니다. Kafka라면 `send()`의 `CompletableFuture`를 개별로 확인하고, 실패 건은 트랜잭션을 롤백해 행을 남깁니다.

**(2) `completion-mode` 기본값을 그대로 두고 잊는다**

- **증상**: 몇 달 뒤 `event_publication` 테이블이 수천만 행이 되고, 재시도 조회와 애플리케이션 기동이 느려집니다.
- **원인**: Spring Modulith 2.2 기준 기본 완료 모드가 `UPDATE`라서 완료된 항목이 테이블에 계속 쌓입니다.
- **해법**: 보관이 필요 없으면 `completion-mode: DELETE`로 둡니다. 감사 추적이 필요하면 `ARCHIVE`를 쓰고, 보관 테이블에도 별도 정리 작업을 붙입니다.

**(3) 조용한 outbox 테이블 + Postgres 복제 슬롯 = 디스크 full**

- **증상**: outbox에는 트래픽이 거의 없는데 DB 디스크 사용량이 계속 올라갑니다. 동시에 다른 테이블의 `VACUUM`이 죽은 튜플을 회수하지 못해 테이블이 부풀어 오릅니다.
- **원인**: Debezium은 자기가 캡처하는 테이블에 변경이 생길 때만 확인된 LSN을 전진시킵니다. outbox만 캡처하고 그 테이블이 한가하면 슬롯 위치가 멈추고, Postgres는 그 지점 이후의 WAL을 전부 보관합니다. Debezium 문서는 이 상황을 "캡처 대상 외 테이블의 변경량이 많은 경우"와 "한 인스턴스에 여러 DB가 있는 경우"로 나눠 설명합니다. 슬롯이 보관하는 WAL은 `VACUUM`의 회수 가능 지점도 함께 붙잡습니다.
- **해법**: `heartbeat.interval.ms`로 하트비트를 켭니다. 그래도 LSN이 안 움직이면 `heartbeat.action.query`로 캡처 대상 DB에 주기적 쓰기를 발생시킵니다. `pgoutput`을 쓰고 퍼블리케이션이 `FOR ALL TABLES`가 아니면 하트비트 테이블을 퍼블리케이션에 추가해야 합니다. 안전망으로 PostgreSQL 13 이상의 `max_slot_wal_keep_size`를 걸어둡니다 — 한도를 넘으면 디스크가 차는 대신 슬롯이 무효화되고, 대가로 재스냅샷이 필요합니다([PostgreSQL connector — WAL disk space consumption, Debezium 3.7](https://debezium.io/documentation/reference/stable/connectors/postgresql.html)).

**(4) 페이로드에 엔티티를 그대로 직렬화한다**

- **증상**: 내부 필드명을 리팩터링했을 뿐인데 다른 팀 소비자가 깨집니다. 지연 로딩 프록시 때문에 릴레이에서 직렬화 예외가 터지기도 합니다.
- **원인**: outbox 페이로드는 **외부 API**입니다. JPA 엔티티를 그대로 넣으면 내부 모델 변경이 그대로 계약 변경이 됩니다.
- **해법**: 발행 전용 DTO를 만들고 버전 필드를 넣습니다. 엔티티 ↔ 발행 모델을 분리하는 이유는 day14-dto-vs-entity.md의 논의와 같습니다.

**(5) outbox 테이블을 비우지 않거나, 반대로 바로 지워서 추적이 불가능해진다**

- **증상**: 테이블이 수억 행이 되어 `SELECT ... LIMIT 100`조차 느려집니다. 혹은 "이 이벤트 보냈나요?" 문의에 답할 근거가 없습니다.
- **원인**: 정리 정책을 정하지 않은 것입니다. 발행 즉시 DELETE하면 테이블은 작지만 이력이 없고, 안 지우면 이력은 있지만 테이블이 큐로 못 씁니다.
- **해법**: `published_at` 컬럼으로 상태를 표시하고, 발행 완료 후 N일이 지난 행을 배치로 삭제합니다. 삭제가 잦으면 인덱스·테이블 팽창이 생기므로 파티셔닝을 함께 검토합니다. 폴링 쿼리에는 `(published_at, created_at)` 같은 부분 인덱스를 둬야 미발행 행만 빠르게 집힙니다.

## 10. 참고자료

- [Transactional outbox pattern — AWS Prescriptive Guidance](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html)
- [Outbox Event Router — Debezium 3.7](https://debezium.io/documentation/reference/stable/transformations/outbox-event-router.html)
- [PostgreSQL connector — Debezium 3.7](https://debezium.io/documentation/reference/stable/connectors/postgresql.html)
- [Working with Application Events — Spring Modulith 2.2](https://docs.spring.io/spring-modulith/reference/events.html)
- [Pattern: Polling publisher — microservices.io](https://microservices.io/patterns/data/polling-publisher.html)
- 관련 노트: day75-event-driven-basics.md, day81-kafka-rabbitmq-sqs.md, day87-exactly-once-myth.md, day21-idempotency.md
