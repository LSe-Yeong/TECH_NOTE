# 정확히 한 번은 왜 불가능한데 Kafka는 된다고 하는가 — exactly-once가 보장하는 범위

> 이 문서가 답할 질문: **"중복 메시지가 들어오면 안 됩니다"라는 요구에 exactly-once 설정을 켜는 것으로 답할 수 있는가?**
>
> 분류: 기술이해형(왜 존재하는가). 불가능하다고 알려진 보장을 제품들이 지원한다고 말하는 이유, 즉 **그 말의 범위**를 좁히는 데 집중합니다.
>
> 기준: Apache Kafka 4.4, Spring Boot 4.2, Spring for Apache Kafka 4.2, MySQL 8.4. 설정 기본값은 모두 해당 버전 공식 설정 문서에서 확인한 값입니다.

## 1. 핵심 개념 — "한 번만 전달"은 네트워크가 줄 수 없는 약속입니다

메시지를 보냈습니다. 응답(ack)이 오지 않습니다. 이때 일어난 일은 둘 중 하나입니다. **메시지가 안 갔거나, 갔는데 ack만 유실된 것입니다.** 보낸 쪽에서 둘을 구별할 방법은 없습니다. 구별할 수 없으니 선택지도 두 개뿐입니다. 다시 보내면 중복이 생길 수 있고, 안 보내면 유실될 수 있습니다.

이게 Two Generals 문제이고, 전달 횟수를 정확히 1로 만드는 메커니즘이 존재할 수 없다는 결론은 여기서 나옵니다. 그래서 전송 계층이 고를 수 있는 보장은 둘입니다. Kafka 설계 문서는 이렇게 정의합니다. at-most-once는 "Messages may be lost but are never redelivered", at-least-once는 "Messages are never lost but may be redelivered"입니다.

그런데 같은 문서가 세 번째 항목도 정의합니다. exactly-once는 "Each message is **processed** once and only once"입니다.

> 동사가 바뀐 걸 보셔야 합니다. 앞의 둘은 `delivered`이고 세 번째는 `processed`입니다. 즉 아무도 전달을 한 번으로 만들겠다고 하지 않습니다. **전달은 여러 번 하되, 결과가 한 번 적용된 것과 같게 만든다**는 약속으로 바꿔치기한 것입니다.
>
> 이 바꿔치기를 모르면 사고가 납니다. "중복이 들어오면 안 된다"는 요구에 "exactly-once 켜면 됩니다"라고 답하고, 설정을 켠 다음 정산 메일이 두 번 발송되는 걸 보게 됩니다. 설정은 정확히 동작했습니다. 다만 그 설정이 지켜주는 범위에 메일 발송이 들어 있지 않았을 뿐입니다.

그러니 질문을 바꿔야 합니다. "exactly-once를 쓸 수 있는가"가 아니라 **"이 제품의 exactly-once는 어디서부터 어디까지를 한 단위로 묶어주는가"**입니다.

### 1-1. 컨슈머 쪽 보장은 설정이 아니라 순서가 결정합니다

at-least-once가 기본값인 이유도 같은 문서에 있습니다. 컨슈머의 보장은 **처리와 오프셋 저장의 순서**로 갈립니다. 오프셋을 먼저 저장하고 처리하면 처리 도중 죽은 레코드가 사라져 at-most-once가 되고, 처리한 뒤 저장하면 저장 전에 죽은 레코드가 다시 와서 at-least-once가 됩니다. 두 동작은 원자적이지 않으니 중간은 없습니다.

그래서 아무 설정도 안 한 상태가 가장 애매합니다. `enable.auto.commit` 기본값은 `true`, `auto.commit.interval.ms`는 5000입니다. 처리 진행과 무관하게 5초마다 "여기까지 읽었다"가 저장되므로 유실과 중복이 둘 다 가능합니다. Spring for Apache Kafka는 2.3부터 리스너 컨테이너가 이 값을 명시하지 않으면 `false`로 내리고, 자체 `AckMode`(기본 `BATCH`)로 커밋을 관리합니다.

## 2. 구조 — Kafka의 exactly-once는 세 부품과 오프셋 한 줄로 만들어집니다

### 2-1. 멱등 프로듀서 — 재시도로 생기는 중복을 브로커가 거부합니다

프로듀서는 프로듀서 ID(PID)와 파티션별 시퀀스 번호를 레코드에 붙여 보냅니다. 브로커는 파티션별로 마지막 시퀀스를 기억하고 있다가 이미 받은 번호가 다시 오면 쓰지 않고 성공으로 응답합니다. 재시도 때문에 생기는 중복은 여기서 끝납니다.

Kafka 4.4 기준 `enable.idempotence`의 기본값은 `true`이고, 문서는 켜는 조건을 명시합니다. `max.in.flight.requests.per.connection`이 5 이하, `retries`가 0보다 크고, `acks`가 `all`이어야 합니다. 충돌하는 설정을 명시적으로 주면 `ConfigException`이 납니다. 기본값이 각각 5, `2147483647`, `all`이라 그냥 쓰면 이미 켜져 있습니다.

범위를 기억해야 합니다. **한 프로듀서 세션 안에서, 파티션 단위로만** 중복을 막습니다.

### 2-2. 트랜잭션 프로듀서 — 세션을 넘고, 여러 파티션을 묶습니다

`transactional.id`를 설정하면 달라집니다. 공식 설명은 "This enables reliability semantics which span multiple producer sessions"이고, 설정하면 `enable.idempotence`가 함축됩니다. 같은 ID로 다시 올라온 프로듀서는 더 높은 epoch를 받고, 이전 세션의 프로듀서는 그 순간부터 쓰기를 거부당합니다. 좀비 인스턴스가 뒤늦게 쓰는 걸 막는 장치입니다.

그리고 여러 파티션에 대한 쓰기를 원자적으로 만듭니다. 기본값은 `null`이며, 문서는 트랜잭션에 기본적으로 브로커 3대 이상이 필요하다고 적어둡니다. 트랜잭션 상태 토픽의 `transaction.state.log.replication.factor` 기본값이 3이기 때문입니다.

### 2-3. read_committed 컨슈머 — 안 켜면 롤백된 메시지를 읽습니다

여기가 제일 많이 빠지는 함정입니다. `isolation.level`의 기본값은 `read_uncommitted`이고, 이 모드에서 `poll()`은 "even transactional messages which have been aborted", 즉 **중단된 트랜잭션의 레코드까지 돌려줍니다.** 프로듀서 쪽만 트랜잭션으로 맞춰놓고 컨슈머를 건드리지 않으면 보장이 성립하지 않습니다.

`read_committed`로 바꾸면 컨슈머는 LSO(Last Stable Offset, 열려 있는 첫 트랜잭션의 직전 오프셋)까지만 읽습니다. 그래서 진행 중인 트랜잭션 뒤에 놓인 레코드는 **그 자체가 트랜잭션과 무관한 레코드라도** 함께 보류됩니다. 열린 트랜잭션 하나가 뒤쪽 전부를 막습니다.

### 2-4. 오프셋도 트랜잭션에 넣습니다

마지막 한 줄이 핵심입니다. `sendOffsetsToTransaction()`으로 소비 오프셋을 출력과 같은 트랜잭션에 포함시킵니다. 트랜잭션이 중단되면 출력만 무효화되는 게 아니라 오프셋도 되돌아갑니다. "출력은 롤백됐는데 오프셋은 커밋돼서 입력이 사라지는" 어긋남이 이걸로 사라집니다.

### 2-5. Kafka Streams는 이 조립을 설정 한 줄로 대신합니다

네 부품을 직접 맞추는 대신 Kafka Streams는 `processing.guarantee` 하나로 전환합니다. Kafka 4.4 기준 유효값은 `at_least_once`(기본)와 `exactly_once_v2` 둘뿐이고, 후자는 브로커 2.5 이상을 요구합니다. Spring for Apache Kafka는 3.0부터 `EOSMode.V2`만 지원합니다. KIP-447로 `group.id`·토픽·파티션 조합마다 프로듀서를 따로 두지 않아도 되게 바뀐 버전입니다.

바뀌는 것은 보장의 범위가 아니라 조립의 수고입니다. Streams를 쓰든 직접 쓰든 "Kafka 안쪽"이라는 경계선은 그대로입니다.

| 부품 | 막아주는 중복 | 못 막는 것 |
|---|---|---|
| 멱등 프로듀서 | 재시도로 같은 레코드가 두 번 쓰이는 것 | 애플리케이션이 재시작 후 다시 보내는 것 |
| 트랜잭션 + `transactional.id` | 세션 교체·좀비 인스턴스의 쓰기 | Kafka 밖의 쓰기 |
| `read_committed` | 중단된 트랜잭션 레코드 소비 | 열린 트랜잭션으로 생기는 지연 |
| `sendOffsetsToTransaction` | 출력과 오프셋의 어긋남 | 리스너 로직의 재실행 |

## 3. 흐름

### 3-1. 코드로 보는 구성

Spring Boot에서는 `transaction-id-prefix` 하나로 `KafkaTransactionManager`가 구성되고 리스너 컨테이너에 연결됩니다.

```yaml
# application.yml
spring:
  kafka:
    bootstrap-servers: kafka.example.com:9092
    producer:
      # EOSMode.V2에서는 인스턴스마다 값이 달라야 합니다 (§7 함정 3)
      transaction-id-prefix: settlement-tx-${HOSTNAME:local}-
    consumer:
      group-id: settlement
      isolation-level: read-committed   # 기본값은 read-uncommitted
      enable-auto-commit: false
```

```java
@Component
class SettlementListener {

    private final KafkaTemplate<String, SettlementRequested> kafkaTemplate;

    SettlementListener(KafkaTemplate<String, SettlementRequested> kafkaTemplate) {
        this.kafkaTemplate = kafkaTemplate;
    }

    @KafkaListener(topics = "order.paid")
    public void onOrderPaid(OrderPaid event) {
        SettlementRequested requested =
                new SettlementRequested(event.orderId(), event.amount());
        // 컨테이너가 시작한 트랜잭션에 이 send가 참여합니다
        kafkaTemplate.send("settlement.requested", event.orderId(), requested);
    }
}
```

Spring 문서의 표현은 정확합니다. 컨테이너가 리스너 호출 전에 트랜잭션을 시작하고, `KafkaTemplate` 작업이 그 트랜잭션에 참여하며, 커밋 전에 오프셋을 트랜잭션으로 보냅니다. 예외가 나면 롤백하고 컨슈머 위치를 되돌려 다음 `poll()`에서 같은 레코드를 다시 받습니다.

### 3-2. 실행 흐름

1. `poll()`로 `order.paid` 레코드를 받습니다 — **이 단계는 at-least-once입니다**
2. 컨테이너가 `beginTransaction()`을 호출합니다
3. 리스너가 실행되고 `settlement.requested`에 레코드를 씁니다 — 로그에는 즉시 쓰이지만 `read_committed` 컨슈머에게는 아직 안 보입니다
4. `sendOffsetsToTransaction()` — 소비 오프셋을 같은 트랜잭션에 넣습니다
5. `commitTransaction()` — 커밋 마커가 쓰이고 LSO가 전진하면서 출력과 오프셋이 동시에 확정됩니다

3번과 5번 사이에서 프로세스가 죽으면 어떻게 될까요. 코디네이터가 `transaction.timeout.ms`(기본 60초, 브로커 상한 `transaction.max.timeout.ms` 기본 15분) 뒤에 트랜잭션을 중단합니다. 오프셋도 되돌아가므로 다른 인스턴스가 1번부터 다시 시작합니다. **즉 리스너 본문은 두 번 실행됩니다.** 출력 레코드가 두 개 남지 않을 뿐입니다.

## 4. 그래서 무엇이 보장되고 무엇이 안 되는가

### 4-1. 보장되는 것

`read → process → write`에서 **시퀀스 전체가 한 번 완료된 것으로 확정됩니다.** Spring 문서가 괄호로 덧붙인 문장이 이 챕터의 요약입니다. "The read and process have at least once semantics."

### 4-2. 보장되지 않는 것

읽기와 처리는 at-least-once입니다. 그러니 리스너 안에서 한 일 가운데 **Kafka 트랜잭션이 되돌릴 수 없는 것은 전부 중복 실행 대상입니다.** 외부 결제 API 호출, 메일·푸시 발송, S3 업로드, 다른 DB의 쓰기가 모두 여기 들어갑니다. Kafka 설계 문서도 외부 시스템까지 exactly-once를 확장하려면 그 시스템의 협력이 필요하다고 못 박습니다.

### 4-3. 트레이드오프

- **읽기 지연이 커밋 주기에 묶입니다.** `read_committed` 컨슈머는 LSO까지만 읽으므로, 트랜잭션이 열려 있는 동안 뒤쪽 레코드는 전부 대기합니다. Kafka Streams가 `processing.guarantee=exactly_once_v2`일 때 `commit.interval.ms` 기본값을 30000에서 100으로 낮추는 이유가 이것입니다.
- **운영 부품이 늘어납니다.** 트랜잭션 상태 토픽, 코디네이터, epoch, `transactional.id` 관리가 추가됩니다. 브로커 3대 전제도 개발 환경에서 걸립니다.
- **적용 범위가 Kafka 안쪽입니다.** 파이프라인의 한쪽 끝이 외부 시스템이면 보장이 거기서 끊깁니다.

## 5. 예제 — 외부 시스템이 끼면 무엇이 깨지는가

### 5-1. 두 트랜잭션을 하나처럼 쓴 코드 ❌

```java
@KafkaListener(topics = "order.paid")
@Transactional  // DataSourceTransactionManager
public void onOrderPaid(OrderPaid event) {
    settlementRepository.save(Settlement.from(event));  // DB
    paymentGateway.capture(event.paymentId());          // 외부 API — 롤백 불가
    kafkaTemplate.send("settlement.done", event.orderId(), event.amount());
}
```

DB 트랜잭션과 Kafka 트랜잭션은 2단계 커밋으로 묶이지 않습니다. Spring 문서가 설명하는 동기화 동작은 "the database transaction will commit followed by the Kafka transaction"입니다. 순차 커밋이므로 **DB는 커밋됐는데 Kafka 커밋이 실패하는 창이 남습니다.** 2.8.0부터는 이 실패를 호출자에게 던지지만, 문서의 처방은 애플리케이션이 보상 조치를 하라는 것입니다. 그리고 `paymentGateway.capture()`는 어느 트랜잭션에도 속하지 않아 재처리 때마다 다시 호출됩니다.

### 5-2. 중복 실행을 전제로 쓴 코드 ✔️

```java
@KafkaListener(topics = "order.paid")
@Transactional
public void onOrderPaid(OrderPaid event) {
    // 1) 이벤트 ID로 멱등 쓰기 — 두 번째 도착은 0건으로 끝납니다
    int inserted = settlementRepository.insertIfAbsent(
            event.eventId(), event.orderId(), event.amount());
    if (inserted == 0) {
        return;  // 이미 처리된 이벤트
    }
    // 2) 외부 호출에는 키를 넘겨 상대가 중복을 흡수하게 합니다
    paymentGateway.capture(event.paymentId(), event.eventId());
}
```

```java
interface SettlementRepository extends JpaRepository<Settlement, Long> {

    // MySQL 8.4 — settlement.event_id에 UNIQUE 제약이 있어야 합니다
    @Modifying
    @Query(value = """
            INSERT IGNORE INTO settlement (event_id, order_id, amount, created_at)
            VALUES (:eventId, :orderId, :amount, NOW())
            """, nativeQuery = true)
    int insertIfAbsent(@Param("eventId") String eventId,
                       @Param("orderId") Long orderId,
                       @Param("amount") BigDecimal amount);
}
```

Kafka 설계 문서가 외부 시스템에 제시하는 두 경로가 정확히 이것입니다. 출력이 키를 가지면 멱등 쓰기로 중복을 흡수하고, 그게 안 되면 **오프셋을 출력과 같은 저장소에 함께 쓰는** 방식을 씁니다(Kafka Connect의 HDFS 커넥터가 그렇게 동작합니다).

중복 제거 키로 토픽·파티션·오프셋을 쓰려는 유혹이 있는데, 재처리된 레코드는 오프셋이 같지만 **프로듀서가 재시작한 뒤 다시 보낸 레코드는 오프셋이 다릅니다.** 키는 프로듀서가 생성 시점에 부여한 이벤트 ID나 비즈니스 키여야 합니다. 키 설계와 저장 전략은 `day21-idempotency.md`에서 다룹니다.

## 6. 관련 비교 — SQS FIFO의 "exactly-once processing"

AWS도 FIFO 큐를 exactly-once processing으로 설명합니다. 실제 내용은 **5분짜리 중복 제거 구간**입니다. 문서의 표현은 "If you retry the `SendMessage` action within the 5-minute deduplication interval, Amazon SQS doesn't introduce any duplicates into the queue"입니다. 중복 제거 ID를 직접 주거나, 본문의 SHA-256 해시를 쓰는 content-based deduplication을 켜야 동작합니다.

읽어야 할 조건은 두 개입니다. **프로듀서 측 중복만 다루고, 5분을 넘긴 재전송은 다른 메시지로 취급합니다.** 컨슈머가 처리하고 삭제하기 전에 가시성 타임아웃이 지나면 메시지는 다시 전달됩니다.

RabbitMQ는 아예 그 단어를 쓰지 않습니다. 공식 신뢰성 문서는 ack을 쓰면 at-least-once, 안 쓰면 at-most-once라고만 말하고, 발행자 재전송으로 중복이 생길 수 있음을 인정한 뒤 처방을 수신 측에 넘깁니다. "consumer applications will need to perform deduplication or handle incoming messages in an idempotent manner"입니다. 제품별 차이는 §2의 부품을 누가 제공하는지이고, 이 문장이 요구하는 작업은 어느 제품에서도 사라지지 않습니다.

| | 묶이는 범위 | 남는 중복 |
|---|---|---|
| Kafka EOS | Kafka 입력 → Kafka 출력 + 오프셋 | 리스너 로직의 재실행, 외부 시스템 쓰기 |
| SQS FIFO | 5분 내 `SendMessage` 재시도 | 5분 초과 재전송, 컨슈머 재전달 |
| 애플리케이션 멱등성 | 키 단위 효과 1회 적용 | 키를 못 잡는 작업(알림 발송 등) |

세 줄이 모두 같은 말을 합니다. **전달을 1회로 만든 제품은 없고, 효과를 1회로 만드는 지점이 어디냐가 다를 뿐입니다.**

### 6-1. 그래서 설계할 때 묻는 세 가지

제품 이름이 아니라 작업의 성질로 판단합니다.

1. **출력이 Kafka 안에서 끝나는가** — 그렇다면 트랜잭션 + `read_committed` + 오프셋 포함으로 시퀀스를 묶습니다. 여기까지는 설정 작업입니다.
2. **출력에 중복 제거 키를 붙일 수 있는가** — 외부 DB·API가 섞이면 보장이 끊기므로, 이벤트 ID로 멱등 쓰기를 만듭니다. 키가 없으면 오프셋을 출력과 같은 저장소에 함께 씁니다.
3. **되돌릴 수 없는 효과가 있는가** — 메일·푸시·결제 승인은 재실행 대상입니다. "이미 보냈는지" 기록을 효과 발생 **전에** 남기고, 그 기록을 조건으로 실행합니다.

1번만 해두고 끝내면 §7의 2번 함정으로 돌아옵니다. 대부분의 사고는 설정을 안 켜서가 아니라 2·3번을 설정이 해준다고 믿어서 납니다.

## 7. 함정

**1) 프로듀서만 트랜잭션으로 맞췄습니다**
- **증상**: 롤백된 트랜잭션의 메시지가 소비되어, 취소된 주문이 정산됩니다.
- **원인**: `isolation.level` 기본값이 `read_uncommitted`입니다. Spring Boot의 `spring.kafka.consumer.isolation-level` 기본값도 `read-uncommitted`입니다.
- **해법**: 컨슈머에 `read-committed`를 명시합니다. 프로듀서 설정만으로는 성립하지 않습니다.

**2) EOS를 켰는데 메일이 두 번 발송됩니다**
- **증상**: 출력 토픽에는 레코드가 하나인데 사용자는 알림을 두 번 받습니다.
- **원인**: 읽기·처리는 at-least-once입니다. 커밋 직전에 죽으면 리스너 본문이 다시 실행됩니다.
- **해법**: 외부 효과는 트랜잭션 밖의 일로 보고 이벤트 ID 기반 멱등 처리를 따로 만듭니다.

**3) `transactional.id` 접두어를 인스턴스가 공유합니다**
- **증상**: 배포 후 인스턴스들이 번갈아 `ProducerFencedException`으로 죽습니다.
- **원인**: Spring 문서는 `EOSMode.V2`에서 `transactionIdPrefix`가 인스턴스마다 달라야 한다고 명시합니다. 같으면 서로를 좀비로 보고 펜싱합니다.
- **해법**: 접두어에 호스트명·파드명을 넣습니다. 설정 파일에 상수로 박아두면 안 됩니다.

**4) 처리가 길어 트랜잭션이 중단됩니다**
- **증상**: 커밋 시점에 예외가 나고 같은 레코드가 무한 재처리됩니다.
- **원인**: `transaction.timeout.ms` 기본값이 60초입니다. 코디네이터가 그 시간이 지나면 선제적으로 중단합니다.
- **해법**: 긴 작업을 리스너 밖으로 빼거나, 브로커 상한(`transaction.max.timeout.ms` 기본 15분) 안에서 타임아웃을 올립니다.

**5) 컨슈머 랙이 계단식으로 멈춰 있습니다**
- **증상**: 메시지는 쌓이는데 `read_committed` 컨슈머의 랙이 줄지 않습니다.
- **원인**: LSO 뒤의 레코드는 열린 트랜잭션이 끝날 때까지 보류됩니다. 커밋 주기가 길거나 트랜잭션이 매달려 있으면 그만큼 지연됩니다.
- **해법**: 커밋 주기를 줄이고, 지연이 계속되면 열려 있는 트랜잭션을 먼저 찾습니다.

**6) 멱등 프로듀서를 켰는데 재배포 때 중복이 생깁니다**
- **증상**: 평소에는 중복이 없는데 배포·재시작 직후에만 같은 레코드가 둘 보입니다.
- **원인**: `transactional.id` 없이 멱등성만 켜면 보장이 한 세션 안에서 끝납니다. 재시작하면 새 PID를 받습니다. 브로커 측 상태도 `producer.id.expiration.ms`(기본 1일) 뒤 만료됩니다.
- **해법**: 세션을 넘겨야 하면 `transactional.id`를 설정하고, 그래도 수신 측 멱등성은 남겨둡니다.

**7) 개발 환경에서 트랜잭션이 아예 시작되지 않습니다**
- **증상**: 로컬 브로커 1대에서 트랜잭션을 켜자 프로듀서 초기화 단계에서 진행이 멈춥니다. <!-- TODO: 실제로 올라오는 예외·에러 코드가 환경에 따라 달라, 특정 예외 이름은 확인 전까지 적지 않았습니다 -->
- **원인**: 트랜잭션 상태 토픽의 `transaction.state.log.replication.factor` 기본값이 3, `transaction.state.log.min.isr`이 2입니다. 문서는 클러스터가 이 요건을 충족할 때까지 내부 토픽 생성이 실패한다고 적습니다.
- **해법**: 로컬·테스트 브로커에서는 두 값을 1로 내립니다. 운영 설정에 그 값이 흘러 들어가지 않게 프로필을 분리합니다(`day86-profile-config-order.md`).

## 8. 참고자료

- [Kafka Design — Message Delivery Semantics](https://kafka.apache.org/44/design/design/#message-delivery-semantics)
- [Kafka Producer Configs](https://kafka.apache.org/44/generated/producer_config.html) · [Consumer Configs](https://kafka.apache.org/44/generated/consumer_config.html) · [Broker Configs](https://kafka.apache.org/44/generated/kafka_config.html) · [Streams Configs](https://kafka.apache.org/44/generated/streams_config.html)
- [Spring for Apache Kafka — Exactly Once Semantics](https://docs.spring.io/spring-kafka/reference/kafka/exactly-once.html) · [Transactions](https://docs.spring.io/spring-kafka/reference/kafka/transactions.html)
- [Amazon SQS — Exactly-once processing](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/FIFO-queues-exactly-once-processing.html)
- [RabbitMQ — Reliability Guide](https://www.rabbitmq.com/docs/reliability)
- [You Cannot Have Exactly-Once Delivery](https://bravenewgeek.com/you-cannot-have-exactly-once-delivery/)
- 관련 문서: `day21-idempotency.md`, `day81-kafka-rabbitmq-sqs.md`, `day75-event-driven-basics.md`
