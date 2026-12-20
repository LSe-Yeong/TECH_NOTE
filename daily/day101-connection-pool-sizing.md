# 풀 크기는 클수록 좋은가 — 상한은 DB가, 하한은 데드락이, 적정값은 점유 시간이 정합니다

> 이 문서가 답할 질문: **커넥션 풀 크기는 무엇을 보고 정하는가 — 어떤 숫자들이 이미 이 값을 제한하고 있는가?**

기준 버전: **HikariCP `dev` 브랜치 README·위키**, **MySQL 8.4**, **PostgreSQL 17**, **Amazon RDS 사용자 가이드** (2026년 12월 확인). 유형은 선택형입니다 — "크게 vs 작게"를 고르는 질문처럼 보이지만, 실제로는 고를 수 있는 범위가 양쪽에서 이미 좁혀져 있다는 것이 답입니다.

## 1. 핵심 개념 — 풀 크기 하나가 두 시스템을 동시에 설정합니다

`maximumPoolSize`는 애플리케이션 설정 파일에 있지만, 정하는 것은 두 가지입니다.

- **애플리케이션 쪽** — DB를 타는 요청의 동시 처리 한도. 이 숫자를 넘는 요청은 처리되는 게 아니라 **줄을 섭니다.**
- **DB 쪽** — 이 애플리케이션이 DB에 동시에 걸 수 있는 부하의 상한. 그리고 DB는 이 애플리케이션 하나만 상대하지 않습니다.

> 주문 API의 p99가 밀립니다. 로그에 `SQLTransientConnectionException: Connection is not available, request timed out after 30000ms`가 보입니다. 풀이 모자란 게 분명하니 `maximum-pool-size`를 10에서 100으로 올리고 파드 12대에 배포합니다. 몇 분 뒤 상황이 더 나빠집니다. RDS 대시보드의 `DatabaseConnections`가 천장을 치고, 애플리케이션 로그에는 `Too many connections`가 섞이기 시작합니다. 커넥션을 못 얻는 게 아니라 **DB가 새 커넥션을 거절**합니다. 같은 DB를 쓰던 배치와 어드민까지 함께 죽습니다. 100은 12를 곱해야 하는 숫자였는데 곱하지 않았습니다.

풀 크기는 "원하는 동시성"을 적는 칸이 아닙니다. **세 개의 서로 다른 제약이 교차하는 지점**입니다.

| 제약 | 무엇이 정하는가 | 방향 |
|---|---|---|
| 상한 | DB의 `max_connections` ÷ 인스턴스 수 | 이것보다 크면 **DB가 거절** |
| 하한 | 한 요청이 동시에 잡는 커넥션 수 | 이것보다 작으면 **데드락** |
| 적정값 | 초당 요청 × 커넥션 점유 시간 | 이것보다 크면 **대기열만 길어짐** |

요청 처리 스레드 풀과의 관계, 그리고 "스레드를 늘려도 처리량이 안 는다"는 쪽은 `day85-thread-pool-sizing.md`에서 다뤘습니다. 이 문서는 커넥션 풀 숫자 자체를 어떻게 뽑는지에 집중합니다.

---

## 2. 상한 — DB가 이미 정해놓은 숫자

### 2-1. `max_connections`는 생각보다 작습니다

기본값부터 확인합니다.

| DB | 기본 `max_connections` | 출처 |
|---|---|---|
| MySQL 8.4 (직접 설치) | **151** | [MySQL 8.4 서버 시스템 변수](https://dev.mysql.com/doc/refman/8.4/en/server-system-variables.html) |
| PostgreSQL 17 (직접 설치) | **대개 100** (커널 설정이 못 받치면 더 작게 `initdb` 시점에 결정) | [PostgreSQL 17 연결 설정](https://www.postgresql.org/docs/17/runtime-config-connection.html) |
| RDS for MySQL | `{DBInstanceClassMemory/12582880}` — 사실상 `MB/12`, 16,000 상한 | [Amazon RDS 할당량과 제한](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_Limits.html) |
| RDS for PostgreSQL | `LEAST({DBInstanceClassMemory/9531392}, 5000)` | 같은 문서 |

RDS 공식은 인스턴스 크기에 연동되므로, 개발 환경과 운영 환경의 숫자가 다릅니다. 같은 문서가 드는 예시가 둘 있습니다. 메모리 8GiB짜리(`db.m7g.large`) MySQL 인스턴스의 `max_connections`는 **약 630**이고, `db.t3.micro`는 **약 60**입니다. 공식에 총 메모리를 그대로 넣으면 683이 나오지만 `DBInstanceClassMemory`는 OS와 RDS 관리 프로세스 몫을 먼저 빼고 계산하기 때문에 실제 값은 그보다 작습니다.

여기서 바로 나오는 결론 하나. **개발용 `db.t3.micro`에서 `maximum-pool-size: 100`은 설정 자체가 성립하지 않습니다.** 파드 한 대만 띄워도 DB 상한을 넘습니다.

### 2-2. 그 숫자가 전부 내 것은 아닙니다

`max_connections`에서 빼야 할 것들이 있습니다.

- **관리자 예비분** — PostgreSQL의 `superuser_reserved_connections` 기본값은 **3**이고, `reserved_connections` 기본값은 **0**입니다. 빈 슬롯이 3개 이하로 떨어지면 수퍼유저만 접속할 수 있습니다. MySQL은 반대로 `max_connections + 1`을 허용하고, 그 한 자리를 `CONNECTION_ADMIN` 권한 계정에 예약합니다 — 한도가 꽉 찼을 때도 관리자가 들어와 `SHOW PROCESSLIST`를 볼 수 있게 하기 위한 자리입니다([MySQL 연결 인터페이스](https://dev.mysql.com/doc/refman/8.4/en/connection-interfaces.html)).
- **같은 DB를 쓰는 다른 것들** — 배치 잡, 어드민 서버, 마이그레이션 툴(Flyway/Liquibase), BI·데이터 파이프라인, 모니터링 익스포터, 그리고 사람이 접속한 DBeaver 세션.
- **장애 중에 필요한 여유** — 커넥션이 꽉 찬 순간이 바로 들어가서 봐야 하는 순간입니다. 여유분이 0이면 진단 자체를 못 합니다.

### 2-3. 곱셈을 빠뜨리지 않습니다

커넥션 풀은 **JVM 프로세스마다 하나씩** 생깁니다. DB가 보는 숫자는 이렇게 계산됩니다.

```
DB가 보는 커넥션 수 = 풀 크기 × 인스턴스 수 × (배포 중 겹침 배수)
```

세 번째 항을 자주 빠뜨립니다. 롤링 배포 중에는 구버전과 신버전 파드가 동시에 떠 있고, Kubernetes `RollingUpdate` 전략의 `maxSurge` 기본값은 25%입니다([Kubernetes Deployment 문서](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/#max-surge)). 블루/그린이라면 잠시 **2배**입니다. 오토스케일링이 붙어 있으면 기준은 평상시 파드 수가 아니라 **HPA의 `maxReplicas`** 입니다.

실제로 계산해보면 숫자가 금방 찹니다.

| 구성 | 계산 | DB 커넥션 |
|---|---|---|
| 풀 20 × 파드 12 | 240 | 240 |
| 여기에 블루/그린 배포 순간 | 240 × 2 | **480** |
| 배치 서버 풀 10 + 어드민 풀 5 | +15 | **495** |

`db.m7g.large`의 약 630에서 495를 쓰고 있는 상태입니다. HPA가 파드를 16으로 늘리는 순간 넘습니다. **풀 크기를 정할 때 실제로 정해야 하는 것은 "애플리케이션 전체가 쓸 총량"이고, 파일에 쓰는 숫자는 그걸 인스턴스 수로 나눈 몫입니다.**

> 참고로 커넥션 수가 아주 많아야 하는 구조(서버리스 함수 수백 개가 각자 접속하는 경우)라면 풀 크기로 풀 문제가 아닙니다. RDS 문서는 이럴 때 애플리케이션과 DB 사이에 커넥션을 공유하는 Amazon RDS Proxy를 권합니다. PostgreSQL 쪽이라면 PgBouncer가 같은 역할을 합니다.

---

## 3. 적정값 — 점유 시간으로 역산합니다

### 3-1. 필요한 커넥션 수는 계산되는 값입니다

리틀의 법칙을 커넥션에 그대로 적용하면 됩니다.

```
필요 커넥션 수 = 초당 DB 작업 수 × 작업당 커넥션 점유 시간(초)
```

초당 200건, 점유 시간 20ms면 `200 × 0.02 = 4`입니다. 네 개면 됩니다. 여기서 중요한 건 **점유 시간이 쿼리 실행 시간이 아니라는 점**입니다. 스프링의 트랜잭션 매니저는 트랜잭션이 시작될 때 잡은 커넥션을 그 트랜잭션이 끝날 때까지 스레드에 묶어둡니다. 그러니 점유 시간은 이렇게 늘어납니다.

```
트랜잭션 시작 → 쿼리 3ms → 외부 결제 API 400ms → 쿼리 5ms → 커밋
                ↑──────────── 커넥션 점유 408ms ────────────↑
```

쿼리는 8ms인데 커넥션은 408ms를 잡고 있습니다. 같은 초당 200건이면 필요 커넥션이 4개에서 **82개**로 뜁니다. 즉 **풀을 20배 키워야 하는 이유가 트래픽이 아니라 트랜잭션 안에 들어간 HTTP 호출 한 줄**인 경우가 흔합니다.

### 3-2. 출발점 공식

HikariCP 위키의 풀 사이징 문서는 PostgreSQL 프로젝트에서 온 공식을 출발점으로 제시합니다([About Pool Sizing](https://github.com/brettwooldridge/HikariCP/wiki/About-Pool-Sizing)).

```
connections = ((core_count * 2) + effective_spindle_count)
```

`core_count`는 하이퍼스레드를 뺀 **DB 서버의** 물리 코어 수이고, `effective_spindle_count`는 데이터가 전부 캐시에 올라가 있다면 0입니다. 같은 문서의 요약은 직설적입니다 — "커넥션을 기다리는 스레드로 포화된 작은 풀을 원해야 합니다." 사용자 1만 명이면 풀은 기껏해야 수십 개면 되고, 나머지 애플리케이션 스레드는 커넥션을 기다리며 블로킹되는 게 정상이라고 적습니다.

이 공식과 3-1의 계산이 어긋나면, **공식을 믿고 점유 시간을 의심하는 쪽이 대체로 맞습니다.** 커넥션 풀 크기만 2048에서 96으로 줄여 응답 시간이 약 100ms에서 약 2ms로 떨어진 Oracle Real-World Performance 사례가 같은 위키에 인용돼 있습니다.

### 3-3. 추정하지 말고 측정합니다

HikariCP는 Micrometer로 점유 시간을 직접 내보냅니다. 소스의 메트릭 이름은 다음과 같습니다([`MicrometerMetricsTracker`](https://github.com/brettwooldridge/HikariCP/blob/dev/src/main/java/com/zaxxer/hikari/metrics/micrometer/MicrometerMetricsTracker.java)).

| 메트릭 | 의미 | 사이징에서 보는 법 |
|---|---|---|
| `hikaricp.connections.usage` | 커넥션을 빌려서 반납할 때까지의 시간 | 3-1 공식의 W. 이 값이 쿼리 시간보다 훨씬 크면 풀이 아니라 코드 문제 |
| `hikaricp.connections.acquire` | 커넥션을 얻으려고 기다린 시간 | 0에 가까워야 정상. 커지면 풀 부족 |
| `hikaricp.connections.pending` | 지금 커넥션을 기다리는 스레드 수 | **지속적으로 0보다 크면** 증설 신호 |
| `hikaricp.connections.active` | 사용 중인 커넥션 수 | `hikaricp.connections.max`와 붙어 있으면 포화 |
| `hikaricp.connections.timeout` | 획득 타임아웃 누적 횟수 | 0이 아니면 이미 요청이 실패하는 중 |

판단 기준은 하나입니다. **`pending`이 0이면 풀을 키울 이유가 없습니다.** `active`가 max에 붙어 있어도 `pending`이 0이면 풀은 정확히 포화 상태로 잘 쓰이고 있는 겁니다.

---

## 4. 하한 — 데드락을 피하는 최소값

여기가 풀 사이징에서 가장 안 알려진 부분입니다. 풀이 작으면 느려지는 게 아니라 **영구히 멈출 수 있습니다.**

한 스레드가 커넥션 A를 들고 있는 상태에서 두 번째 커넥션을 요청하는데, 다른 모든 스레드도 똑같이 하나씩 들고 두 번째를 기다린다면, 아무도 반납하지 않으므로 아무도 못 받습니다. `connectionTimeout`이 지나야 풀립니다. 같은 HikariCP 위키가 이걸 피하는 최소 크기를 공식으로 줍니다.

```
pool size = Tn x (Cm - 1) + 1
```

`Tn`은 최대 스레드 수, `Cm`은 **한 스레드가 동시에 들고 있는 커넥션의 최대 개수**입니다. 위키의 예시는 스레드 3개가 각 4개를 쓰면 10, 스레드 8개가 각 3개를 쓰면 17입니다. 이건 최적값이 아니라 **데드락을 피하는 최소값**이라고 명시돼 있습니다.

핵심은 `Cm`이 1보다 커지는 지점을 아는 것입니다. 스프링 애플리케이션에서 대표적인 경우는 셋입니다.

1. **`Propagation.REQUIRES_NEW`** — 바깥 트랜잭션의 커넥션을 **반납하지 않고 보류한 채** 새 커넥션으로 안쪽 트랜잭션을 엽니다. 한 요청이 커넥션 2개를 동시에 점유합니다. 전파 속성의 동작은 `day50-transaction-propagation.md`에 있습니다.
2. **`DataSource`가 둘 이상** — 주 DB와 리드 레플리카, 또는 샤드 두 개를 한 요청에서 함께 건드리는 경우.
3. **트랜잭션 안에서 다른 커넥션을 직접 여는 코드** — 감사 로그를 별도 커넥션으로 남기는 식.

```java
// ❌ 한 요청이 커넥션 2개를 동시에 점유합니다. 풀이 10이고 스레드가 10이면 전원 교착.
@Transactional
public void placeOrder(Long memberId, List<OrderLineRequest> lines) {
    Order order = orderRepository.save(Order.create(memberId, lines));
    auditService.recordInNewTransaction(order.getId());  // REQUIRES_NEW — 두 번째 커넥션
}

@Transactional(propagation = Propagation.REQUIRES_NEW)
public void recordInNewTransaction(Long orderId) { ... }
```

```java
// ✔️ 감사 로그는 커밋 이후로 미룹니다. 바깥 트랜잭션의 커넥션이 반납된 뒤 실행됩니다.
@Transactional
public void placeOrder(Long memberId, List<OrderLineRequest> lines) {
    Order order = orderRepository.save(Order.create(memberId, lines));
    events.publishEvent(new OrderPlacedEvent(order.getId()));
}

@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
@Transactional(propagation = Propagation.REQUIRES_NEW)
public void recordAudit(OrderPlacedEvent event) { ... }
```

두 번째 코드도 `REQUIRES_NEW`를 쓰지만 **동시에 두 개를 들고 있지 않다는 점**이 다릅니다. `Cm`이 2에서 1로 떨어지고, 하한 공식의 결과도 함께 떨어집니다. `AFTER_COMMIT`의 보장 범위와 한계는 `day93-outbox-pattern.md`에 있습니다.

---

## 5. 설정 대비

### 5-1. 숫자만 키운 설정 ❌

```yaml
# ❌ 근거 없는 100. 파드 수를 곱하지 않았고, 고갈되면 스레드가 30초씩 묶입니다
spring:
  datasource:
    hikari:
      maximum-pool-size: 100
      minimum-idle: 5
```

`minimum-idle: 5`가 특히 함정입니다. 평상시 5개만 유지하다가 트래픽이 뛰면 나머지 95개를 그 순간에 새로 맺어야 합니다. TLS 핸드셰이크까지 포함된 커넥션 생성은 가장 바쁜 순간에 가장 하고 싶지 않은 일입니다. HikariCP README는 이 값을 **설정하지 말고 고정 크기 풀로 동작하게 두라고 권고합니다** — 그쪽이 성능과 스파이크 대응 모두에서 낫다는 이유입니다([HikariCP README](https://github.com/brettwooldridge/HikariCP#gear-configuration-knobs-baby)).

### 5-2. 계산해서 나온 설정 ✔️

```yaml
# ✔️ DB 코어 4개 기준. 총량 20 × 파드 12 = 240, 블루/그린 배포 순간 480 < 약 630
spring:
  datasource:
    hikari:
      maximum-pool-size: 20        # (4 * 2) + 2 를 출발점으로 부하 테스트 후 조정
      # minimum-idle 미설정 — maximumPoolSize와 같아져 고정 크기 풀이 됩니다
      connection-timeout: 3000     # 기본 30초는 장애를 30초간 끌고 갑니다
      validation-timeout: 1000     # connectionTimeout보다 작아야 합니다
      max-lifetime: 600000         # DB의 wait_timeout보다 넉넉히 짧게
      keepalive-time: 120000       # maxLifetime보다 작아야 합니다
      leak-detection-threshold: 5000   # 5초 넘게 안 돌아오면 스택트레이스를 남깁니다
```

각 값의 기본값과 제약은 README에 정리돼 있습니다. `maximumPoolSize` 10, `connectionTimeout` 30000ms(최소 250ms), `maxLifetime` 1800000ms(최소 30000ms), `keepaliveTime` 120000ms(최소 30000ms, `maxLifetime`보다 작아야 함), `validationTimeout` 5000ms(`connectionTimeout`보다 작아야 함), `leakDetectionThreshold` 0(비활성, 켜려면 최소 2000ms), `idleTimeout` 600000ms이며 **`minimumIdle`이 `maximumPoolSize`보다 작을 때만 적용**됩니다.

`connection-timeout`을 3초로 줄이는 것이 직관에 반해 보일 수 있습니다. 하지만 30초를 기다려 받는 커넥션은 이미 사용자가 떠난 뒤입니다. 빨리 실패해야 스레드가 풀려나고, 상류에서 서킷 브레이커가 동작할 수 있습니다.

---

## 6. 숫자를 올리기 전에 점유 시간부터 줄입니다

3-1에서 봤듯 필요 커넥션 수는 점유 시간에 정비례합니다. 점유 시간을 반으로 줄이면 풀 크기도 반이면 됩니다. 순서가 중요합니다 — **점유 시간을 먼저 줄이고, 그래도 모자라면 그때 키웁니다.**

```java
// ❌ 외부 API 왕복 시간 동안 커넥션을 쥐고 있습니다
@Transactional
public void confirmPayment(Long orderId, String paymentKey) {
    Order order = orderRepository.findById(orderId).orElseThrow();
    PaymentResult result = paymentGateway.confirm(paymentKey, order.getAmount()); // 수백 ms
    order.markPaid(result.getApprovalNo());
}
```

```java
// ✔️ 외부 호출을 트랜잭션 밖으로 빼고, DB 작업만 트랜잭션으로 감쌉니다
public void confirmPayment(Long orderId, String paymentKey) {
    OrderAmount amount = orderQueryService.getAmount(orderId);           // 짧은 트랜잭션
    PaymentResult result = paymentGateway.confirm(paymentKey, amount);   // 트랜잭션 밖
    orderUpdateService.markPaid(orderId, result.getApprovalNo());        // 짧은 트랜잭션
}
```

트랜잭션을 둘로 쪼갰으니 그 사이의 원자성은 사라집니다. 결제는 승인됐는데 주문 갱신이 실패하는 상태가 생길 수 있고, 그래서 멱등 처리와 보정이 따라옵니다. 공짜가 아닙니다. 보상 설계는 `day99-saga.md`에 있습니다. 다만 **원자성을 지키려고 커넥션을 400ms씩 쥐는 선택은 전체 처리량을 담보로 잡는 거래**라는 점은 분명히 해둬야 합니다.

JPA를 쓴다면 확인할 설정이 하나 더 있습니다. `spring.jpa.open-in-view`는 Spring Boot에서 **기본으로 켜져 있고**, 값을 명시하지 않으면 뷰 렌더링 중에 쿼리가 나갈 수 있다는 경고 로그가 뜹니다. Spring Boot 4.0에서 기본값을 끄자는 제안([spring-boot#47547](https://github.com/spring-projects/spring-boot/issues/47547))은 RC1 직전이라는 이유로 거절됐으므로, 기본값은 그대로입니다. 영속성 컨텍스트가 요청 끝까지 열려 있으면 뷰 계층의 지연 로딩이 트랜잭션 밖에서 DB를 다시 때립니다. <!-- TODO: 확인 필요 — OSIV 활성 시 커밋 이후 물리 커넥션이 실제로 언제 반납되는지는 Hibernate의 `hibernate.connection.handling_mode` 기본값에 따라 달라집니다. 공식 문서로 확정하지 못해 "커넥션을 요청 끝까지 붙잡는다"고 단정하지 않았습니다. -->

---

## 7. 함정

### 7-1. `maxLifetime`이 DB의 타임아웃보다 깁니다

- **증상**: 트래픽이 적은 새벽에만 간헐적으로 `Communications link failure`나 "연결이 이미 닫혔다"는 예외가 뜹니다. 재시도하면 성공하고, 부하 테스트에서는 재현되지 않습니다.
- **원인**: DB가 유휴 커넥션을 먼저 끊었는데 풀은 그걸 모르고 들고 있다가 건네줍니다. MySQL 8.4의 `wait_timeout` 기본값은 **28800초(8시간)** 이고, 비대화형 커넥션이 그 시간 동안 활동이 없으면 서버가 닫습니다. 문제는 DB만이 아닙니다. 중간의 NLB·NAT Gateway·방화벽에도 유휴 타임아웃이 있고, 이쪽이 훨씬 짧습니다.
- **해법**: `maxLifetime`을 경로상의 **가장 짧은 타임아웃보다 몇 초 이상 짧게** 잡습니다. README도 "이 값을 반드시 설정하되 DB나 인프라가 강제하는 커넥션 시간 제한보다 몇 초 짧아야 한다"고 권고합니다. 유휴 커넥션을 주기적으로 핑해 끊김을 막는 `keepaliveTime`(기본 120000ms)도 함께 켭니다.

### 7-2. 고갈 로그를 숫자 없이 읽습니다

- **증상**: `Connection is not available, request timed out after 30000ms`만 보고 풀 크기를 올립니다.
- **원인**: 이 예외 메시지 뒤에는 괄호가 붙습니다. HikariCP는 `(total=…, active=…, idle=…, waiting=…)` 형태로 당시 풀 상태를 함께 찍습니다. 같은 메시지라도 숫자 조합에 따라 원인이 완전히 다릅니다.
- **해법**: 네 숫자로 분기합니다.

| 상태 | 읽는 법 | 할 일 |
|---|---|---|
| `active=total`, `waiting>0` | 진짜 고갈 | 점유 시간(§6) 먼저, 그다음 증설 |
| `active≈total`, `waiting=0` | 정상 포화 | 아무것도 안 함 |
| `idle>0`인데 타임아웃 | 커넥션을 반납 안 하는 코드 | `leakDetectionThreshold`로 스택 확인 |
| `total<max`, `waiting>0` | 커넥션 생성이 실패하거나 느림 | DB 접속·DNS·TLS·`max_connections` 확인 |

### 7-3. DB 쪽 상한을 올려서 해결합니다

- **증상**: `Too many connections`가 떠서 파라미터 그룹의 `max_connections`를 올립니다. 잠시 괜찮다가 DB 전체가 느려지거나, RDS 인스턴스가 `incompatible-parameters` 상태로 빠집니다.
- **원인**: 커넥션은 공짜가 아닙니다. PostgreSQL 문서는 "`max_connections` 값에 직접 비례해 일부 자원 크기가 정해지며, 값을 올리면 공유 메모리를 포함한 자원 할당이 늘어난다"고 적습니다. RDS 문서는 더 직접적입니다 — 이 파라미터를 너무 높게 잡으면 메모리 부족 상태가 되어 DB 인스턴스가 `incompatible-parameters` 상태에 놓일 수 있다고 경고합니다.
- **해법**: 상한을 올리는 것은 애플리케이션 쪽 총량 계산(§2-3)을 끝낸 뒤 마지막에 하는 일입니다. 보통은 올릴 게 아니라 **각 애플리케이션의 풀을 줄여야** 합니다. 커넥션 수 자체가 구조적으로 많아야 한다면 RDS Proxy나 PgBouncer처럼 커넥션을 공유하는 계층을 넣습니다.

### 7-4. 개발 환경 값을 그대로 운영에 올립니다

- **증상**: 로컬에서 멀쩡하던 설정이 운영 배포 직후 커넥션 거절을 냅니다.
- **원인**: 로컬 MySQL의 `max_connections`는 151이고 파드는 1대입니다. 운영은 `db.t3.micro`에서 약 60인데 파드는 6대입니다. 같은 `maximum-pool-size: 20`이 로컬에서는 20, 운영에서는 120을 요구합니다.
- **해법**: 풀 크기는 환경별 프로파일로 분리하고, 기준을 "풀 크기"가 아니라 **"총 커넥션 ÷ 운영 DB의 실측 `max_connections`"** 로 적어둡니다. 실측은 MySQL이면 `SHOW GLOBAL VARIABLES LIKE 'max_connections';`, PostgreSQL이면 `SHOW max_connections;`로 확인합니다. 프로파일 분리 자체는 `day86-profile-config-order.md`를 참고합니다.

---

## 8. 정리

"풀 크기는 클수록 좋은가"의 답은 "아니오"지만, 이유가 중요합니다. 풀을 키워서 나빠지는 이유는 **커넥션이 공짜가 아니기 때문**이고, 작게 둬서 나빠지는 이유는 **대기가 생기기 때문**입니다. 그래서 숫자는 취향이 아니라 계산의 결과여야 합니다.

정할 때 보는 순서는 이렇습니다.

1. **총량의 상한부터 긋습니다** — 운영 DB의 실측 `max_connections`에서 다른 접속자와 장애 대응 여유를 뺍니다.
2. **인스턴스 수로 나눕니다** — 롤링·블루/그린 배포 중 겹침과 HPA 최대치를 포함합니다.
3. **필요량을 역산합니다** — 초당 작업 수 × `hikaricp.connections.usage` 실측값.
4. **2와 3이 충돌하면 3을 줄입니다** — 트랜잭션 안의 외부 호출부터 꺼냅니다.
5. **데드락 하한을 확인합니다** — 한 요청이 동시에 잡는 커넥션이 2개 이상이면 `Tn x (Cm - 1) + 1`을 넘는지 봅니다.
6. **`minimum-idle`은 건드리지 않습니다** — 고정 크기 풀로 둡니다.

마지막으로, 풀 크기를 조정하기 전에 `hikaricp.connections.pending`을 먼저 봅니다. 이 값이 0이라면 커넥션 풀은 범인이 아닙니다.

---

## 9. 참고자료

- [HikariCP — About Pool Sizing](https://github.com/brettwooldridge/HikariCP/wiki/About-Pool-Sizing)
- [HikariCP README — 설정 기본값](https://github.com/brettwooldridge/HikariCP#gear-configuration-knobs-baby)
- [HikariCP `MicrometerMetricsTracker` 소스](https://github.com/brettwooldridge/HikariCP/blob/dev/src/main/java/com/zaxxer/hikari/metrics/micrometer/MicrometerMetricsTracker.java)
- [Amazon RDS 할당량과 제한 — 최대 DB 커넥션 수](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_Limits.html)
- [PostgreSQL 17 — 연결과 인증 설정](https://www.postgresql.org/docs/17/runtime-config-connection.html)
- [MySQL 8.4 — 서버 시스템 변수](https://dev.mysql.com/doc/refman/8.4/en/server-system-variables.html)
- [MySQL 8.4 — 연결 인터페이스](https://dev.mysql.com/doc/refman/8.4/en/connection-interfaces.html)
- `day85-thread-pool-sizing.md` — 요청 처리 스레드 풀과 커넥션 풀의 관계
- `day50-transaction-propagation.md` — `REQUIRES_NEW`가 커넥션을 두 개 잡는 이유
