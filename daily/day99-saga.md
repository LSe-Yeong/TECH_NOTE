# 롤백이라는 단어를 쓸 수 없게 되는 순간 — Saga가 포기하는 것과 대신 지키는 것

## 1. 핵심 개념 — 분산 트랜잭션은 "어려운" 게 아니라 "없는" 것입니다

주문 한 건을 처리하는 데 결제·재고·배송 세 서비스가 참여하고, 셋이 각자의 DB를 가지고 있다고 해봅시다. 재고 차감에서 실패하면 결제를 되돌려야 합니다. 그런데 되돌릴 방법이 없습니다. 결제 서비스의 트랜잭션은 **이미 커밋됐기** 때문입니다.

`@Transactional`이 주던 원자성은 "커넥션 하나, DB 하나"라는 전제 위에 서 있었습니다. 그 전제를 깨는 순간 롤백은 프레임워크가 공짜로 주던 기능에서 **우리가 직접 설계해야 하는 업무 로직**으로 바뀝니다.

> 이 전환을 인정하지 않으면 코드는 이렇게 생깁니다. `try { 결제(); 재고차감(); } catch (Exception e) { log.error("주문 실패", e); }`. 결제는 됐고 재고는 안 빠졌고 고객은 돈만 냈는데, 로그에는 `주문 실패` 한 줄만 남습니다. 터지는 건 배포 당일이 아니라 월말 정산입니다.

Saga는 이 상황에서 **원자성을 포기하는 대신 "결국 수습된다"를 보장하는 설계**입니다. 하나의 업무를 각 서비스 안에서 독립적으로 커밋되는 로컬 트랜잭션의 **순서열**로 쪼개고, 중간에 실패하면 이미 끝난 단계들을 **업무적으로 상쇄하는 새 트랜잭션**(보상 트랜잭션)을 역순으로 실행합니다.

### 1-1. 원래 마이크로서비스 이야기가 아니었습니다

Saga라는 이름은 1987년 Garcia-Molina와 Salem의 논문에서 나왔습니다. 당시 문제의식은 분산이 아니라 **락 보유 시간**이었습니다. 논문 초록은 "장기 트랜잭션(LLT)이 DB 자원을 오래 붙잡고 있어서 더 짧고 흔한 트랜잭션의 종료를 심각하게 지연시킨다"는 문장으로 시작합니다. ([Princeton TR-070-87](https://www.cs.princeton.edu/research/techreps/598))

즉 원래 saga는 **단일 DBMS 안에서** 배치성 장기 트랜잭션을 잘게 쪼개 다른 트랜잭션이 끼어들 수 있게 만드는 기법이었습니다. 그리고 "쪼갠 조각들이 전부 성공하거나, 아니면 보상 트랜잭션이 돌아간다"를 DBMS가 보장해주는 그림이었습니다.

이 역사를 알면 saga의 성격이 분명해집니다. **saga는 분산 트랜잭션의 대체재가 아니라, 애초에 격리를 포기하고 성능을 사는 거래였습니다.** 마이크로서비스는 "포기할 수밖에 없는" 쪽이 하나 늘었을 뿐이고(DBMS의 보장도 사라졌습니다), 포기하는 항목 자체는 40년 전과 같습니다.

## 2. 2PC를 왜 안 쓰는가

"2단계 커밋(2PC) 쓰면 되지 않나"가 먼저 떠오릅니다. 쓰지 않는 이유는 세 가지입니다.

1. **참여할 수 없는 리소스가 많습니다.** Kafka는 자체 트랜잭션 API만 제공하고 XA 리소스로 참여하지 않습니다. 외부 PG사 API는 애초에 "준비" 단계라는 개념이 없습니다.
2. **가용성이 곱해집니다.** 쓰기 한 번마다 참여자 전원이 동시에 살아 있어야 합니다. 99.9%짜리 셋을 묶으면 99.9%보다 낮아집니다.
3. **코디네이터가 새 단일 장애점이 됩니다.** 준비 단계 후 코디네이터가 죽으면 양쪽 리소스가 락을 쥔 채 멈춥니다(in-doubt).

Microsoft의 아키텍처 센터도 "프로세스 간 통신이나 2PC 같은 전통적 트랜잭션 모델에 의존하는 아키텍처에는 saga 패턴이 더 적합한 경우가 많다"는 쪽으로 정리합니다. ([Azure Architecture Center — Saga](https://learn.microsoft.com/en-us/azure/architecture/patterns/saga))

방향이 정반대입니다. 2PC는 **모두가 동시에 살아 있어야** 하고, saga는 **각자 자기 차례에만 살아 있으면** 됩니다.

## 3. 구조 — 모든 단계가 같은 성격이 아닙니다

Saga 설계의 핵심은 단계를 세 종류로 분류하는 것입니다. Azure 문서가 쓰는 용어를 그대로 따릅니다.

| 분류 | 성격 | 실패하면 |
|---|---|---|
| 보상 가능(compensable) | 되돌릴 수 있는 단계 | 앞 단계들을 역순으로 보상 |
| 피벗(pivot) | 되돌릴 수 없는 지점 — 돌아올 수 없는 다리 | 여기까지가 보상의 경계 |
| 재시도 가능(retryable) | 피벗 이후, 멱등하고 반드시 성공해야 하는 단계 | 성공할 때까지 재시도 |

피벗을 기준으로 saga는 **뒤로 가는 구간**과 **앞으로만 가는 구간**으로 나뉩니다. 피벗 이전에 실패하면 전부 취소하고, 피벗 이후에 실패하면 **취소가 아니라 완주**가 답입니다.

```
보상 가능 ────────────▶ 피벗 ────────────▶ 재시도 가능
  주문 생성             결제 승인            배송 요청
  재고 예약                                 알림 발송
  ◀── 실패 시 보상 ──┘                      └── 실패 시 재시도 ──▶
```

이 분류의 실질적 쓸모는 **설계 단계에서 순서를 다시 짜게 만든다**는 점입니다. 되돌릴 수 없는 단계(메일 발송, 외부 PG 승인, 쿠폰 소멸)를 앞쪽에 배치하면 보상 가능 구간이 사라집니다. 그래서 "되돌릴 수 없는 일은 최대한 뒤로 민다"가 saga 설계의 첫 번째 규칙입니다.

## 4. 조정 방식 — 코레오그래피와 오케스트레이션

단계들을 누가 이어붙이느냐에 따라 두 갈래로 나뉩니다.

**코레오그래피(choreography)** — 중앙 조정자가 없습니다. 각 서비스가 자기 로컬 트랜잭션을 커밋하고 도메인 이벤트를 발행하면, 그 이벤트를 구독한 다음 서비스가 자기 차례를 실행합니다.

```
주문서비스 ─OrderCreated▶ 결제서비스 ─PaymentCompleted▶ 재고서비스 ─StockReserved▶ 주문서비스
```

**오케스트레이션(orchestration)** — 조정자가 커맨드를 보내고 응답을 받아 다음 단계를 결정합니다. 흐름 전체가 한 군데에 코드로 적혀 있습니다.

```
오케스트레이터 ─ReservePayment▶ 결제서비스
오케스트레이터 ◀PaymentCompleted─ 결제서비스
오케스트레이터 ─ReserveStock▶ 재고서비스
```

Azure 문서가 정리한 트레이드오프입니다.

| 기준 | 코레오그래피 | 오케스트레이션 |
|---|---|---|
| 적합한 범위 | 서비스 수가 적고 조정 로직이 필요 없는 단순 흐름 | 복잡한 흐름, 서비스가 계속 추가되는 경우 |
| 단일 장애점 | 없음 — 책임이 참여자에게 분산 | 조정자가 전체 흐름을 쥔 지점이 됨 |
| 순환 의존 | 서로의 이벤트를 소비해야 해서 발생 위험 | 조정자가 흐름을 쥐므로 회피 |
| 단계 추가 | 어떤 커맨드에 누가 반응하는지 추적이 어려워짐 | 조정 로직 구현 부담이 추가됨 |
| 통합 테스트 | 모든 서비스를 띄워야 재현 가능 | 조정자 단위로 상태 전이 검증 가능 |

실무 판단 기준은 **단계 수**가 아니라 **"흐름을 읽어야 하는 사람이 있는가"**입니다. 장애 대응 중에 "이 주문이 지금 어디까지 갔나"를 답해야 한다면 오케스트레이션이 낫습니다. 코레오그래피에서는 그 답이 어느 서비스에도 없고, 여섯 개 서비스의 로그를 시간순으로 맞춰봐야 나옵니다.

AWS도 코레오그래피의 단점으로 전역 타임아웃·재시도 적용의 어려움과 종단간 모니터링의 어려움을 듭니다. ([AWS Prescriptive Guidance — Saga choreography](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/saga-choreography.html))

## 5. 코드로 보는 구성

오케스트레이션 방식입니다. 조정자가 가진 것은 **상태 하나**뿐입니다.

```sql
CREATE TABLE order_saga (
    saga_id    UUID        PRIMARY KEY,
    order_id   BIGINT      NOT NULL UNIQUE,
    step       VARCHAR(32) NOT NULL,
    payment_id VARCHAR(64),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

```java
public enum SagaStep {
    PAYMENT_REQUESTED,   // 보상 가능 구간
    STOCK_REQUESTED,
    SHIPMENT_REQUESTED,  // 피벗 이후 — 재시도 구간
    COMPLETED,
    COMPENSATING,
    CANCELLED
}
```

조정자는 "응답 하나를 받아 상태를 한 칸 옮기고 다음 커맨드를 outbox에 넣는다"만 반복합니다. DB 갱신과 커맨드 발행을 한 트랜잭션에 묶기 위해 outbox를 씁니다(`daily/day93-outbox-pattern.md`).

```java
@Service
@RequiredArgsConstructor
public class OrderSagaOrchestrator {

    private final OrderSagaRepository sagaRepository;
    private final OutboxPublisher outbox;

    @Transactional
    public void on(PaymentCompleted event) {
        OrderSaga saga = sagaRepository.findByOrderIdForUpdate(event.orderId());

        // 중복 수신 방어 — 이미 지나간 단계면 아무것도 하지 않습니다
        if (saga.getStep() != SagaStep.PAYMENT_REQUESTED) {
            return;
        }

        saga.recordPayment(event.paymentId());
        saga.moveTo(SagaStep.STOCK_REQUESTED);
        outbox.publish(new ReserveStock(saga.getOrderId(), event.paymentId()));
    }

    @Transactional
    public void on(StockReservationFailed event) {
        OrderSaga saga = sagaRepository.findByOrderIdForUpdate(event.orderId());
        if (saga.getStep() != SagaStep.STOCK_REQUESTED) {
            return;
        }

        saga.moveTo(SagaStep.COMPENSATING);
        // 보상은 역순 — 재고는 잡힌 적이 없으므로 결제만 되돌립니다
        outbox.publish(new RefundPayment(saga.getPaymentId(), "OUT_OF_STOCK"));
    }
}
```

여기서 중요한 건 `findByOrderIdForUpdate`와 단계 검사 두 줄입니다. 메시지는 중복으로 오고, 같은 saga에 대한 두 응답이 동시에 도착할 수 있습니다. **saga 상태 행 자체가 동시성 제어 지점**입니다.

## 6. 보상은 롤백이 아닙니다

가장 흔한 오해이자 가장 비싼 오해입니다.

### 6-1. 롤백처럼 구현한 보상 ❌

```java
// ❌ 결제 행을 삭제해서 "되돌린다"
@Transactional
public void on(RefundPayment command) {
    paymentRepository.deleteById(command.paymentId());
}
```

문제가 셋입니다.

- **이력이 사라집니다.** PG사에는 승인과 취소가 둘 다 남는데 우리 DB에는 아무것도 없습니다. 대사(reconciliation)에서 원인 불명 차액이 됩니다.
- **멱등하지 않습니다.** 같은 보상 커맨드가 두 번 오면 두 번째는 "없는 결제"로 예외가 납니다.
- **고객이 이미 봤습니다.** 결제 완료 화면과 문자를 받은 뒤라서, 없던 일로 만들면 문의가 들어옵니다.

### 6-2. 상태 전이로 구현한 보상 ✔️

```java
// ✔️ 취소를 '새로운 사실'로 기록합니다
@Transactional
public void on(RefundPayment command) {
    Payment payment = paymentRepository.findByIdForUpdate(command.paymentId());

    if (payment.getStatus() == PaymentStatus.REFUNDED) {
        return;  // 이미 보상됨 — 멱등
    }

    String refundId = pgClient.cancel(payment.getPgApprovalNo(), command.reason());
    payment.refund(refundId, command.reason());  // APPROVED -> REFUNDED
}
```

차이는 철학입니다. 롤백은 "일어나지 않은 일로 만드는 것"이고, 보상은 **"반대 방향의 일을 추가로 하는 것"**입니다. 그래서 saga를 쓰는 시스템의 데이터에는 취소·환불·반품 흔적이 남습니다. 이건 버그가 아니라 이 패턴의 정상 동작입니다.

## 7. 포기한 것의 이름 — 격리(Isolation)

ACID 중 saga가 내려놓는 건 I입니다. 각 단계가 커밋되는 즉시 다른 saga와 조회 요청에 보입니다. Azure 문서가 정리한 이상 현상은 셋입니다.

- **소실된 갱신(lost update)** — 다른 saga의 변경을 모르고 덮어씁니다.
- **더티 리드(dirty read)** — 아직 끝나지 않은(그리고 곧 보상될) saga의 중간 상태를 읽습니다.
- **반복 불가능한 읽기(fuzzy read)** — 같은 saga의 두 단계가 서로 다른 값을 읽습니다.

실무에서 제일 아프게 오는 건 더티 리드입니다. 재고 예약 단계까지 간 주문이 "결제 완료"로 보이고, 고객센터가 그걸 보고 고객에게 확정을 안내한 뒤, 3초 뒤 보상이 돌아 취소되는 식입니다.

### 7-1. 대응책

Azure 문서가 제시하는 여섯 가지입니다. 공짜가 아니라 **각각 다른 걸 지불합니다.**

| 대응책 | 하는 일 | 지불하는 것 |
|---|---|---|
| 시맨틱 락(semantic lock) | `PENDING` 같은 애플리케이션 레벨 플래그로 "작업 중"을 표시 | 플래그를 해석할 책임이 모든 조회 코드로 번짐 |
| 교환 가능 갱신(commutative update) | 순서가 바뀌어도 결과가 같게 설계(`+= 1` 형태) | `set` 대신 `delta`만 쓸 수 있음 |
| 비관적 관점(pessimistic view) | 더티 리드가 치명적인 갱신을 피벗 이후 재시도 구간으로 미룸 | 업무 순서가 기술 제약에 끌려감 |
| 값 재확인(reread value) | 갱신 직전 값이 그대로인지 확인하고, 바뀌었으면 중단 | 낙관적 락과 같은 재시도 비용 |
| 버전 파일(version file) | 레코드에 가해진 연산을 기록하고 올바른 순서로 적용 | 상태가 아니라 연산 로그를 들고 살아야 함 |
| 값 기반 동시성 | 위험도에 따라 saga와 분산 트랜잭션을 나눠 적용 | 두 가지 메커니즘을 동시에 유지 |

가장 자주 쓰는 건 시맨틱 락입니다. 주문 상태에 `PENDING`을 두고, 그 상태에서는 수정·취소를 막고, 외부에는 "처리 중"으로 보여줍니다. **더티 리드를 막는 게 아니라, 더티라는 사실을 읽는 쪽에 알려주는 방식**입니다.

## 8. 실무에서 찾아보는 saga

- **Temporal Java SDK** — `io.temporal.workflow.Saga` 클래스가 `addCompensation()`으로 보상을 쌓고 `compensate()`로 역순 실행합니다. 보상을 **선언 시점이 아니라 단계 성공 직후에 등록**하는 구조라, 성공한 단계만 정확히 보상됩니다. ([sdk-java `Saga.java`](https://github.com/temporalio/sdk-java/blob/master/temporal-sdk/src/main/java/io/temporal/workflow/Saga.java))
- **Axon Framework** — `@StartSaga` / `@SagaEventHandler(associationProperty = "orderId")` / `@EndSaga`로 상태를 관리합니다. 단, 자동으로 등록되는 연관은 `@StartSaga` 핸들러가 지정한 속성 하나뿐이고, 나머지는 `SagaLifecycle.associateWith(...)`로 직접 등록해야 합니다 — 결제 ID로 오는 응답 이벤트를 받으려면 그 연관을 손으로 걸어야 합니다. ([Saga associations](https://docs.axoniq.io/axon-framework-reference/5.0/sagas/associations/)) 그리고 5.0 레퍼런스 문서는 "Axon Framework 5에는 아직 Saga의 대체재가 없다"고 명시하고 있으므로, 신규 채택 전에 로드맵을 확인해야 합니다. ([Axon 5.0 Sagas](https://docs.axoniq.io/axon-framework-reference/5.0/sagas/implementation/))
- **AWS Step Functions** — 상태 머신의 `Catch`로 보상 브랜치를 분기합니다. AWS 자신은 "관리형 서비스라서 조정자가 단일 장애점이 되는 문제를 완화한다"는 점을 선택 근거로 듭니다. ([AWS Prescriptive Guidance — Saga orchestration](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/saga-orchestration.html))

## 9. 함정

### 9-1. 보상 트랜잭션이 실패합니다

- **증상**: 주문은 취소 처리됐는데 결제는 승인 상태로 남습니다. 로그에 보상 커맨드 전송까지는 찍혀 있습니다.
- **원인**: 보상도 네트워크 너머의 호출입니다. PG사 점검 시간, 결제 건당 취소 가능 기한 만료, 이미 정산이 끝난 건 등으로 실패합니다. Azure 문서도 "보상 트랜잭션이 항상 성공하지는 않으며, 그 결과 시스템이 불일치 상태로 남을 수 있다"고 적습니다. 더 조용한 변형도 있습니다 — Temporal Java SDK 1.40 기준 `Saga`의 `continueWithError` 기본값은 `false`라서, 순차 보상 중 하나가 예외를 던지면 **남은 보상이 아예 실행되지 않고** 중단됩니다.
- **해법**: 보상을 "성공하는 호출"이 아니라 **무한 재시도 대상**으로 다룹니다. 재시도 한도를 넘기면 DLQ가 아니라 **사람이 처리하는 작업 큐**로 보내고, 그 큐의 적재량을 알림으로 겁니다. 보상 실패는 자동 복구 대상이 아니라 운영 업무입니다.

### 9-2. 타임아웃으로 보상을 돌린 뒤 성공 응답이 도착합니다

- **증상**: 재고가 이중으로 빠집니다. 예약 해제 로그와 예약 성공 로그가 2초 간격으로 찍혀 있습니다.
- **원인**: 응답이 안 와서 타임아웃으로 보상을 실행했는데, 느렸을 뿐 실제로는 성공한 요청이었습니다. 타임아웃은 "실패"가 아니라 **"결과를 모름"**입니다.
- **해법**: 보상 완료 후 도착한 성공 응답을 받아줄 상태(`CANCELLED`)를 상태 머신에 명시하고, 그 상태에서 성공 응답이 오면 **보상을 한 번 더** 실행합니다(멱등하므로 안전). 5절 코드의 단계 검사를 `return`으로만 끝내면 이 경우를 놓칩니다.

### 9-3. saga 상태가 재시작과 함께 사라집니다

- **증상**: 배포 후 진행 중이던 주문 수십 건이 `PENDING`에서 영원히 멈춥니다.
- **원인**: 조정자의 상태를 메모리에 들고 있었습니다. Axon의 경우 저장소를 명시하지 않으면 `InMemorySagaStore`가 기본값이고, 이건 종료 시 saga를 보존하지 않습니다.
- **해법**: saga 상태는 반드시 DB에 영속화합니다(`JpaSagaStore` / `JdbcSagaStore`, 또는 5절처럼 직접 테이블). 그리고 **일정 시간 이상 중간 단계에 머문 saga를 찾아내는 스위퍼**를 둡니다. `WHERE step NOT IN ('COMPLETED','CANCELLED') AND updated_at < now() - interval '10 minutes'` 한 줄이면 됩니다. 멈춘 saga는 알림이 없으면 영원히 안 보입니다.

### 9-4. 코레오그래피가 순환 의존으로 굳습니다

- **증상**: 재고 서비스를 단독 배포할 수 없습니다. 통합 테스트가 여섯 개 서비스를 전부 띄워야 돌아갑니다.
- **원인**: 참여자들이 서로의 이벤트를 소비하면서 양방향 의존이 생겼습니다. Azure 문서가 코레오그래피의 단점으로 "참여자 간 순환 의존 위험"과 "모든 서비스를 띄워야 하는 통합 테스트"를 꼽는 지점입니다.
- **해법**: 단계가 셋을 넘어가면 오케스트레이션으로 바꿉니다. 중간 단계로는 "조정자만 커맨드를 보내고 참여자는 응답 이벤트만 발행한다"는 **단방향 규칙**을 강제하는 것으로도 순환은 끊어집니다.

### 9-5. 피벗 이후에 보상을 시도합니다

- **증상**: "배송 요청 실패"로 주문 전체가 취소되는데, 그 사이 상품은 이미 출고됐습니다.
- **원인**: 모든 단계를 보상 가능하다고 가정하고 실패 처리를 하나로 묶었습니다.
- **해법**: 3절의 분류를 실제 코드의 상태 enum에 반영합니다. 피벗 이후 단계의 실패 핸들러에는 보상 분기를 아예 만들지 않고 재시도만 둡니다. 이 구간에서는 **취소보다 완주가 싸다**는 게 설계 전제입니다.

## 10. 언제 쓰지 않는가

- 참여 서비스가 둘이고 둘 다 같은 DB를 쓴다면 saga가 아니라 트랜잭션 하나로 끝납니다. 모놀리스 안에서 "미리 MSA 대비"로 saga를 넣는 건 비용만 선지불하는 선택입니다.
- 중간 상태가 외부에 보이면 안 되는 업무(실시간 잔액 이체 등)는 더티 리드 대응 비용이 saga의 이득을 넘어설 수 있습니다. Azure 문서가 "값 기반 동시성"으로 고위험 갱신에는 분산 트랜잭션을 남겨두라고 적는 이유입니다.
- 흐름을 설계할 때 **보상 트랜잭션을 한 문장으로 쓸 수 없는 단계**가 있다면, 그 단계는 피벗이거나 애초에 saga에 들어오면 안 되는 단계입니다.

## 11. 참고자료

- [SAGAS — Garcia-Molina & Salem, Princeton TR-070-87 (1987)](https://www.cs.princeton.edu/research/techreps/598)
- [Saga design pattern — Azure Architecture Center](https://learn.microsoft.com/en-us/azure/architecture/patterns/saga)
- [Pattern: Saga — microservices.io](https://microservices.io/patterns/data/saga.html)
- [Saga orchestration pattern — AWS Prescriptive Guidance](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/saga-orchestration.html)
- [Saga choreography pattern — AWS Prescriptive Guidance](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/saga-choreography.html)
- [Sagas — Axon Framework 5.0 Reference](https://docs.axoniq.io/axon-framework-reference/5.0/sagas/implementation/)
- [`Saga.java` — Temporal Java SDK](https://github.com/temporalio/sdk-java/blob/master/temporal-sdk/src/main/java/io/temporal/workflow/Saga.java)
- `daily/day93-outbox-pattern.md` — 로컬 트랜잭션과 커맨드 발행을 함께 커밋하는 법
- `daily/day87-exactly-once-myth.md` — 보상이 중복 실행된다는 전제가 어디서 오는가
- `daily/day95-optimistic-pessimistic.md` — 값 재확인 대응책의 단일 DB 버전
