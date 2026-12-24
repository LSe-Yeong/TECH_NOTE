# "최종 일관성"이라는 한 칸은 없습니다 — 내 코드가 실제로 받는 보장을 읽는 법

## 1. 핵심 개념 — 일관성 모델은 "허용되는 역사"의 집합입니다

일관성 모델은 데이터베이스의 성능 등급이 아닙니다. **시스템이 내놓아도 되는 읽기·쓰기 순서의 집합**을 정의하는 안전성 속성입니다([Jepsen, Consistency](https://jepsen.io/consistency) — "A consistency model is a safety property which declares what a system can do"). 그래서 모델이 강해진다는 말은 빨라진다는 뜻이 아니라, **허용되는 역사가 줄어든다**는 뜻입니다. 모델 A가 모델 B를 함의하면 A가 허용하는 역사는 B의 부분집합입니다.

이 정의가 중요한 이유는 실무 대화가 거의 항상 두 칸으로만 진행되기 때문입니다. "강한 일관성이냐 최종 일관성이냐". 그런데 이 두 칸 사이에는 이름이 붙은 모델이 열 개 넘게 있고, 우리가 장애 때 실제로 필요한 것은 대부분 맨 위 칸이 아니라 중간 어딘가입니다.

> 읽기 복제본을 붙인 다음 날 CS가 들어옵니다. "주문을 넣었는데 주문 목록에 없어요. 새로고침하니까 나타났어요." 로그에는 에러가 없고, 복제 지연 그래프도 평온합니다. 이건 버그가 아니라 **방금 고른 일관성 모델이 허용하는 역사**입니다. 그리고 여기서 필요한 건 선형성(linearizability)이 아니라 "내가 쓴 건 내가 본다" 하나뿐인데, 이 둘을 구분할 어휘가 없으면 해법이 "복제본을 떼자"로 갑니다.

이 문서가 답하는 질문은 하나입니다 — **일관성 모델이라는 분류는 무엇을 구분하려고 존재하고, 내 코드는 그중 어디에 있는가.** 단일 객체에 대한 동시 갱신을 막는 쪽은 `day95-optimistic-pessimistic.md`, 객체 하나에 대한 보장이 어디서 끝나는지는 `day100-s3-consistency.md`에 있습니다.

### 1-1. CAP의 C는 ACID의 C가 아닙니다

용어 혼선의 출발점입니다. CAP에서 말하는 일관성은 Brewer 본인의 정의로 **"최신 데이터의 사본이 하나만 있는 것과 같은 상태"** 이고, 그는 이것이 ACID의 C와는 다르다고 명시했습니다. ACID의 C는 유니크 키 같은 데이터베이스 규칙이 유지된다는 뜻이고, CAP의 C는 그 **엄격한 부분집합**입니다([CAP Twelve Years Later](https://www.infoq.com/articles/cap-twelve-years-later-how-the-rules-have-changed/), 2012).

축이 둘이라는 점도 같이 알아야 합니다.

- **선형성(linearizability)** — 객체 하나에 대한 연산들이 실시간 순서를 지키는가
- **직렬성(serializability)** — 여러 객체를 묶은 트랜잭션들이 어떤 순차 실행과 같은가

직렬성은 순서를 "어떤 순서든 하나"로만 요구하므로, 방금 커밋한 트랜잭션을 못 보는 실행도 직렬적일 수 있습니다. 둘을 다 요구하는 것이 **엄격 직렬성(strict serializable)** 이고, 계층의 꼭대기입니다([Jepsen, Consistency models](https://jepsen.io/consistency/models)).

---

## 2. 계층 — 그리고 "파티션에서 살아남는 선"

Jepsen이 정리한 계층을 실무에 필요한 만큼만 줄이면 이렇습니다. 위가 강합니다.

```
strict serializable
  → linearizable (단일 객체 + 실시간 순서)
  → sequential
  → causal (인과관계가 있는 연산만 순서 보장)
  → PRAM
  → read your writes / monotonic reads / monotonic writes
```

여기에 **가용성 등급**을 겹쳐 놓으면 설계 판단에 바로 쓰입니다. Jepsen은 세 줄의 규칙으로 선을 긋습니다.

| 등급 | 해당 모델 | 뜻 |
|---|---|---|
| 전면 가용 불가 | sequential · cursor stability · snapshot isolation **이상** (linearizable · serializable 포함) | 비동기 네트워크에서 전면 가용할 수 없습니다 |
| 최대 sticky 가용 | **read your writes** · PRAM · causal | 클라이언트가 **같은 노드에 붙어 있어야** 보장됩니다 |
| 전면 가용 | monotonic reads · monotonic writes · writes follow reads · read committed | 파티션 중에도 모든 노드가 응답할 수 있습니다 |

두 번째 줄이 이 문서에서 가장 쓸모 있는 한 줄입니다. **"내가 쓴 걸 내가 읽는다"는 전면 가용성과 양립하지 않습니다.** 이론이 "sticky가 필요하다"고 말하는 지점이, 실무에서 로드밸런서 sticky session·"쓰기 직후 N초는 라이터로"·"세션 토큰에 복제 위치를 실어 보내기"로 나타나는 그 지점입니다. 즉 이런 장치들은 임시방편이 아니라, 그 보장을 사려면 반드시 지불해야 하는 비용입니다.

### 2-1. 격리 수준은 같은 지도 위의 다른 축입니다

Jepsen의 지도에는 트랜잭션 격리 수준(read committed · cursor stability · repeatable read · snapshot isolation · serializable)과 단일 객체 모델(monotonic reads · causal · linearizable)이 **한 장에 같이** 그려져 있습니다. 그래서 둘이 한 줄로 이어진 눈금처럼 보이는데, 문서는 모든 쌍이 비교 가능하지는 않다고 명시합니다. 서로 다른 동작을 허용하면서 어느 쪽도 다른 쪽을 포함하지 않는 조합이 있습니다.

실무에서 이 구분이 돈을 아껴 줍니다. **격리 수준을 올려도 복제본의 stale read는 고쳐지지 않습니다.** 격리는 "동시에 도는 트랜잭션끼리 서로를 어떻게 보는가"를 정하고, 복제 지연은 "어느 사본을 읽는가"의 문제입니다. 축이 다르므로 `SERIALIZABLE`로 올리는 비용을 내도 2절의 read-your-writes는 한 칸도 사 주지 못합니다.

반대 방향도 성립합니다. DynamoDB는 기본값인 최종 일관성 읽기에서도 read-committed 격리를 제공합니다 — 끝내 성공하지 못한 쓰기의 값이 읽히는 일은 없습니다. **최종 일관적이면서 동시에 read-committed인 것**이 모순이 아니라는 뜻이고, 이것이 두 축이 독립이라는 가장 간단한 증거입니다.

---

## 3. 깨지는 방식에는 이름이 붙어 있습니다

계층 맨 아래의 네 가지는 학술 용어처럼 보이지만, 실제로는 **화면이 이상해 보이는 네 가지 방식**에 붙인 이름입니다. 버그 리포트를 이 네 칸 중 하나로 분류할 수 있으면 필요한 보장이 바로 정해집니다.

**read your writes (내 쓰기를 내가 읽기)**
프로필 사진을 바꾸고 마이페이지로 돌아왔는데 옛 사진이 보입니다. 새로고침하면 바뀝니다. 쓰기는 라이터로, 직후 읽기는 복제본으로 갔습니다. 가장 흔하고, 가장 많이 "캐시 문제인가?"로 오진됩니다.

**monotonic reads (시간이 거꾸로 가지 않기)**
주문 상태가 `배송중`으로 보였다가, 새로고침하니 `결제완료`로 **되돌아갑니다**. 복제본이 두 대이고 라운드로빈으로 읽기 때문입니다. 첫 읽기는 따라잡은 복제본, 두 번째는 뒤처진 복제본을 탔습니다. 앞의 것보다 사용자 신뢰를 더 크게 깹니다 — "데이터가 좀 늦네"가 아니라 "시스템이 상태를 잃었네"로 읽힙니다.

**monotonic writes (내 쓰기들끼리의 순서)**
배송지를 A로 바꾸고 바로 B로 바꿨는데 최종 결과가 A입니다. 두 쓰기가 서로 다른 노드로 갔고, 적용 순서가 보장되지 않았습니다.

**writes follow reads (원인보다 결과가 먼저 보이지 않기)**
게시글에 달린 답글이 원글보다 먼저 보입니다. 답글은 원글을 **읽고 나서** 쓴 것이므로 인과관계가 있는데, 전파 경로가 달라 결과가 먼저 도착했습니다. 이 네 가지를 모두 묶은 것이 인과 일관성(causal consistency)입니다.

네 칸 중 어디에 속하는지가 정해지면 대응 범위가 좁아집니다. 첫 번째만 필요하면 "쓰기를 한 세션만" 고정하면 되고, 두 번째까지 필요하면 **읽기 세션 전체를 한 복제본에 고정**해야 합니다. 비용이 다릅니다.

> 반대로, 이 분류가 없으면 대응이 항상 과잉이 됩니다. read-your-writes 하나가 필요한 상황에서 `synchronous_commit = remote_apply`를 켜면, 모든 쓰기가 WAL 재생을 기다리는 비용을 내고 문제 하나를 고칩니다.

---

## 4. CAP은 선택지를 거의 좁혀주지 않습니다

"우리는 AP입니다"는 설계 결정처럼 들리지만 거의 아무것도 결정하지 않습니다. Brewer가 10년 뒤에 직접 쓴 정정이 그 이유를 가장 잘 설명합니다.

- **"셋 중 둘"은 오해를 낳았습니다.** 그는 이 표현이 속성 간 긴장을 지나치게 단순화했고, CAP이 제약하는 것은 설계 공간의 아주 작은 일부라고 썼습니다.
- **파티션은 드뭅니다.** 파티션이 없는 동안에는 C와 A를 동시에 가질 수 있습니다. 선택은 "시스템의 성격"이 아니라 **파티션이 났을 때의 동작**입니다.
- **파티션은 네트워크 상태가 아니라 타임아웃입니다.** 통신에 건 시간 제한이 파티션의 실체이고, 그래서 노드마다 파티션 여부에 대한 판단이 다를 수 있습니다. 타임아웃을 조이면 네트워크가 느리기만 해도 파티션 모드에 더 자주 들어갑니다.
- **무한 재시도는 C를 고른 것입니다.** 일관성을 지키려고 계속 기다리는 코드는 가용성을 포기한 코드입니다.

여기에 PACELC를 겹치면 평상시의 비용이 보입니다. Abadi는 "파티션(P)이면 A냐 C냐, **그 밖에는(E) 지연(L)이냐 C냐**"로 틀을 확장했고, 실제 설계에 더 큰 영향을 준 것은 후자라고 주장했습니다([Consistency Tradeoffs in Modern Distributed Database System Design](https://cs.umd.edu/~abadi/papers/abadi-pacelc.pdf), IEEE Computer 45(2), 2012).

실무 감각으로 옮기면 이렇습니다. 파티션은 몇 달에 한 번 올까 말까이지만, **일관성 값을 한 단계 올려서 생기는 지연은 매 요청 청구됩니다.** 그래서 설계 회의에서 CAP을 꺼내는 것보다 "이 읽기는 몇 ms까지 늦어도 되는가"를 묻는 쪽이 거의 항상 더 생산적입니다.

---

## 5. 코드 — 읽기 복제본 라우팅이 조용히 떨어뜨리는 보장

Spring에서 읽기/쓰기 분리는 보통 `AbstractRoutingDataSource`로 합니다. 문제는 이 라우팅이 **세션 보장을 잃는다는 사실을 어디에도 알려주지 않는다**는 점입니다.

```java
// ❌ 같은 요청 안에서 쓰고 바로 읽습니다 — 읽기가 복제본으로 갑니다
@Transactional
public Long placeOrder(OrderCommand command) {
    return orderRepository.save(command.toEntity()).getId();
}

@Transactional(readOnly = true)   // 복제본으로 라우팅됩니다
public List<OrderSummary> findMyOrders(Long memberId) {
    return orderRepository.findSummariesByMemberId(memberId);
}
```

컨트롤러가 `placeOrder()` 직후 `findMyOrders()`를 부르면, 두 번째 호출은 복제가 끝나기 전의 복제본을 읽습니다. 테스트에서는 단일 DB라 100% 통과하고, 스테이징에서도 트래픽이 없어 지연이 1ms라 통과합니다. 프로덕션에서만 재현됩니다.

고치는 방법은 "복제본을 떼는 것"이 아니라, **그 요청에만 read-your-writes를 사는 것**입니다.

```java
// ✔️ 쓰기를 포함한 흐름은 읽기까지 라이터에 고정합니다
@Transactional   // readOnly = false → 라이터로 라우팅
public OrderResult placeOrderAndSummarize(OrderCommand command) {
    Order saved = orderRepository.save(command.toEntity());
    // 같은 트랜잭션·같은 커넥션이므로 방금 쓴 것을 반드시 봅니다
    return OrderResult.of(saved, orderRepository.findSummariesByMemberId(command.memberId()));
}
```

트랜잭션을 합칠 수 없다면(예: 쓰기 응답 후 별도 조회 API) 세 가지 선택지가 있습니다.

1. **세션 고정** — 쓰기를 한 클라이언트는 일정 시간 라이터로 보냅니다. 이것이 2절의 "sticky 가용"을 코드로 옮긴 것입니다.
2. **복제 위치 대기** — MySQL은 `WAIT_FOR_EXECUTED_GTID_SET()`으로 특정 GTID 집합이 적용될 때까지 기다립니다. 모든 복제 채널과 클라이언트를 통해 들어온 트랜잭션을 추적하며, 채널의 기동 여부와 무관하게 동작합니다([MySQL 8.4 GTID 함수](https://dev.mysql.com/doc/refman/8.4/en/gtid-functions.html)). 반환값 0은 성공, 1은 타임아웃입니다.
3. **커밋 시점에 미리 지불** — PostgreSQL `synchronous_commit = remote_apply`는 동기 스탠바이가 커밋 레코드를 **적용해서 스탠바이의 쿼리에 보이게 될 때까지** 커밋을 대기시킵니다. 공식 문서는 이 값만 "standby query consistency"를 제공한다고 표로 구분하고, 동시에 "WAL 재생을 기다리므로 이전 설정들보다 커밋 지연이 훨씬 커진다"고 적습니다([PostgreSQL 19 문서](https://www.postgresql.org/docs/current/runtime-config-wal.html)).

3번이 PACELC의 E 축을 그대로 보여줍니다. 읽기 쪽의 복잡도를 없애는 대신 **모든 쓰기가 비용을 냅니다.** 쓰기보다 읽기가 압도적으로 많다면 합리적이고, 쓰기가 많은 테이블이면 손해입니다.


### 5-1. 2번을 코드로 옮기면

복제 위치 대기는 "라이터에서 커밋 지점을 받아, 복제본에서 그 지점까지 기다린 뒤 읽는" 구조입니다. MySQL이라면 이렇게 됩니다.

```java
@Service
@RequiredArgsConstructor
public class OrderQueryService {

    // ... SUMMARY_SQL, SUMMARY_MAPPER 정의 생략
    private final JdbcTemplate writerJdbc;   // 라이터
    private final JdbcTemplate replicaJdbc;  // 복제본

    /** 쓰기 직후 커밋 지점을 읽어 둡니다. */
    public String captureCommitPosition() {
        return writerJdbc.queryForObject("SELECT @@GLOBAL.gtid_executed", String.class);
    }

    /** 그 지점까지 적용된 뒤에 복제본에서 읽습니다. */
    public List<OrderSummary> findMyOrdersAfter(String gtidSet, Long memberId) {
        Integer result = replicaJdbc.queryForObject(
                "SELECT WAIT_FOR_EXECUTED_GTID_SET(?, 3)", Integer.class, gtidSet);

        if (result == null || result != 0) {          // 1이면 타임아웃
            throw new ReplicaNotCaughtUpException(gtidSet);
        }
        return replicaJdbc.query(SUMMARY_SQL, SUMMARY_MAPPER, memberId);
    }
}
```

두 가지를 같이 봐야 합니다. 첫째, 타임아웃(여기서는 3초)이 나면 **읽기를 실패시킬지 라이터로 폴백할지**를 반드시 정해야 합니다. 정하지 않으면 복제가 밀리는 순간 이 코드가 조용히 옛 데이터를 돌려주거나, 전체 조회가 3초씩 걸립니다. 둘째, `gtidSet`을 어딘가로 실어 날라야 합니다 — 응답 헤더나 쿠키에 담아 다음 요청이 들고 오게 하는 방식이 흔하고, 이것이 2절의 "세션 토큰에 복제 위치를 실어 보내기"의 실체입니다.

<!-- TODO: 확인 필요 — MySQL `session_track_gtids=OWN_GTID`로 OK 패킷의 세션 상태에서 GTID를 받아오면 위의 `SELECT @@GLOBAL.gtid_executed` 왕복을 없앨 수 있다고 알려져 있으나, 공식 문서로 동작과 Connector/J 지원 범위를 확정하지 못했습니다. -->

---

## 6. 제품마다 "강한 일관성"이 덮는 범위가 다릅니다

같은 단어라서 그대로 믿으면 안 됩니다. 범위를 문서에서 직접 확인한 세 가지입니다.

**DynamoDB** — 모든 읽기의 기본값이 최종 일관성입니다. `ConsistentRead=true`로 강한 읽기를 켤 수 있지만 **테이블과 LSI에서만** 가능하고, GSI와 Streams에서는 지원하지 않습니다. 비용도 다릅니다 — 최종 일관성 읽기는 강한 읽기의 절반 값입니다. 기본값으로도 read-committed 격리는 제공해서, 끝내 실패한 쓰기가 읽히는 일은 없습니다([DynamoDB read consistency](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.ReadConsistency.html)). 글로벌 테이블은 기본이 MREC(리전 간 최종 일관성, last-writer-wins)이고, MRSC는 **참여 리전 3개**(복제본 3개 또는 복제본 2개 + witness)를 요구하며 생성 후 모드 변경이 불가능합니다([global tables](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/V2globaltables_HowItWorks.html)).

**MongoDB**(9.0 기준) — 인과 일관성 세션을 열어도 그것만으로 끝이 아닙니다. 문서는 **읽기 `"majority"` + 쓰기 `"majority"` 조합만이 네 가지 인과 일관성 보장을 모두 보장한다**고 못박습니다. `읽기 local + 쓰기 w:1`은 넷 다 보장하지 않고, `읽기 local + 쓰기 majority`는 monotonic writes 하나만 남습니다([causal consistency and read/write concerns](https://www.mongodb.com/docs/manual/core/causal-consistency-read-write-concerns/)).

**PostgreSQL** — `synchronous_commit`은 스위치가 아니라 5단계(`off` · `local` · `remote_write` · `on` · `remote_apply`)이고 기본값은 `on`입니다. 그리고 `synchronous_standby_names`가 비어 있으면 `remote_apply`·`remote_write`·`local`이 전부 `on`과 같은 로컬 동기화로 동작합니다. 설정만 바꾸고 동기 스탠바이를 지정하지 않으면 아무 일도 일어나지 않습니다.

---

## 7. 함정

**복제 지연을 "지연"으로만 모니터링합니다**

- **증상**: 복제 지연 대시보드의 평균값은 평온한데, read-your-writes가 깨졌다는 CS만 하루 몇 건씩 들어옵니다.
- **원인**: 깨짐은 평균이 아니라 꼬리에서 일어납니다. 쓰기 직후 수십 ms 안에 읽는 요청만 영향을 받으므로, 지연이 p99에서만 튀어도 그 구간의 요청은 전부 틀린 값을 봅니다. 평균은 이 사건을 구조적으로 가립니다.
- **해법**: 지연 자체가 아니라 **"쓰기 후 X ms 이내의 읽기" 비율**을 재고, 그 경로만 라이터로 고정합니다. 전면 전환이 아니라 경로 한정 전환입니다.

**`@Transactional(readOnly = true)`로 라우팅했는데 전부 라이터로 갑니다**

- **증상**: 라우팅을 붙였는데 복제본 CPU가 올라가지 않습니다.
- **원인**: Spring은 라우팅 키를 평가하기 전에 이미 `DataSource.getConnection()`을 호출합니다. read-only 플래그가 설정되는 시점이 커넥션 획득 이후라, `determineCurrentLookupKey()`가 읽기 전용 트랜잭션에서도 쓰기용 키를 돌려줍니다.
- **해법**: `LazyConnectionDataSourceProxy`로 감싸 커넥션 획득을 실제 사용 시점까지 미룹니다. Spring Framework 6.1.2부터는 이 프록시 자체가 read-only DataSource를 직접 받아, 트랜잭션의 read-only 상태 기반 라우팅 DataSource를 대체할 수 있습니다([spring-framework#31785](https://github.com/spring-projects/spring-framework/issues/31785)).

**GSI에 강한 읽기를 걸어둔 줄 압니다**

- **증상**: DynamoDB에서 `ConsistentRead=true`를 전역 기본값으로 박아 두었는데, 특정 조회만 가끔 옛 데이터를 돌려줍니다.
- **원인**: 그 조회가 GSI를 탑니다. 공식 문서는 GSI와 Streams에서의 강한 일관성 읽기를 "지원하지 않는다"고 적습니다. 코드에 `ConsistentRead=true`가 적혀 있다는 사실이 보장을 만들지는 않습니다. <!-- TODO: 확인 필요 — GSI에 `ConsistentRead=true`를 넣었을 때 SDK/서비스가 검증 에러를 내는지, 조용히 무시하는지는 문서에서 확정하지 못했습니다. -->
- **해법**: 강한 읽기가 필요한 접근 패턴은 GSI가 아니라 테이블 또는 LSI로 설계합니다. 인덱스 설계 단계에서 결정되는 문제이지 쿼리 옵션으로 되돌릴 수 없습니다.

**캐시를 끼우면 모델이 한 단계 더 내려갑니다**

- **증상**: 강한 일관성 읽기로 바꿨는데도 일부 요청이 계속 옛 값을 돌려줍니다.
- **원인**: 읽기 경로 앞에 캐시가 있습니다. DynamoDB 글로벌 테이블의 경우 복제본에 대한 쓰기가 DAX를 우회해 DynamoDB를 직접 갱신하므로, 그 복제본에 붙은 DAX 캐시는 항목이 만료될 때까지 옛 값을 내놓습니다. 저장소의 보장을 올려도 **그 앞단을 통과하는 순간 다시 낮아집니다.**
- **해법**: 일관성 요구가 있는 읽기는 캐시를 우회하도록 경로를 분리하거나, 쓰기 시점에 해당 키를 무효화합니다. 보장은 저장소가 아니라 **요청이 지나는 경로 전체 중 가장 약한 구간**으로 정해집니다.

**타임아웃을 조여서 파티션을 만듭니다**

- **증상**: 응답 지연을 줄이려고 클러스터 간 타임아웃을 낮췄더니, 네트워크 장애가 없는데도 페일오버와 "파티션 감지" 로그가 늘어납니다.
- **원인**: 파티션의 실체는 통신에 건 시간 제한입니다. 타임아웃이 짧아지면 느리기만 한 네트워크도 파티션으로 판정됩니다.
- **해법**: 타임아웃은 지연 튜닝 노브가 아니라 **파티션 판정 기준**으로 다룹니다. 바꿀 때는 페일오버 빈도와 함께 봅니다.

**사후 보정을 설계하지 않습니다**

- **증상**: 파티션 중에도 주문을 받도록 가용성을 택해 놓고, 복구 후 어긋난 데이터를 수습할 경로가 없습니다.
- **원인**: Brewer가 말한 파티션 관리는 **감지 → 파티션 모드 진입 → 복구**의 3단계인데, 대개 앞의 둘만 구현합니다. 밖으로 나간 결과(발송된 메일, 승인된 결제)는 자동 수렴으로 되돌아오지 않습니다.
- **해법**: 불변식마다 "깨뜨리고 나중에 고칠 것인가, 막거나 지연시킬 것인가"를 미리 정합니다. ATM이 파티션 중 출금 한도를 걸고 초과분은 사후에 처리하는 방식이 전자의 전형입니다. 보상 트랜잭션 쪽은 `day99-saga.md`로 이어집니다.

---

## 8. 한 장 요약

| 묻는 것 | 답 |
|---|---|
| 일관성 모델은 무엇인가 | 성능 등급이 아니라 **허용되는 역사의 집합**. 강할수록 적게 허용합니다 |
| CAP의 C | 선형성에 가까운 것. ACID의 C의 엄격한 부분집합입니다 |
| "AP를 골랐다" | 거의 아무것도 결정하지 않습니다. 결정되는 건 파티션 중 동작뿐입니다 |
| 매일 내는 비용 | 파티션(P)이 아니라 평상시(E)의 지연(L) — PACELC |
| 대개 실제로 필요한 것 | 선형성이 아니라 read-your-writes·monotonic reads |
| 그 대가 | read-your-writes부터는 전면 가용이 불가능 — sticky가 필요합니다 |
| 제품 문서에서 확인할 것 | 보장이 덮는 **범위**(테이블/인덱스, 리전, 읽기·쓰기 concern 조합) |

판단 순서는 하나로 줄일 수 있습니다. **"강하게 할까"를 묻기 전에 "이 화면이 깨지는 방식은 무엇인가"를 묻습니다.** 깨지는 방식에 이름을 붙이면(내 쓰기가 안 보임 / 시간이 거꾸로 감 / 원인보다 결과가 먼저 보임) 필요한 모델이 계층 어디인지 정해지고, 거기서야 가격표를 볼 수 있습니다.

---

## 9. 참고자료

- [Jepsen — Consistency models](https://jepsen.io/consistency/models) — 모델 계층과 가용성 등급 분류
- [CAP Twelve Years Later: How the "Rules" Have Changed](https://www.infoq.com/articles/cap-twelve-years-later-how-the-rules-have-changed/) — Brewer 본인의 정정, 파티션 관리 3단계
- [Consistency Tradeoffs in Modern Distributed Database System Design](https://cs.umd.edu/~abadi/papers/abadi-pacelc.pdf) — PACELC 원문 (IEEE Computer, 2012)
- [DynamoDB read consistency](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.ReadConsistency.html) · [global tables](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/V2globaltables_HowItWorks.html)
- [MongoDB — Causal consistency and read/write concerns](https://www.mongodb.com/docs/manual/core/causal-consistency-read-write-concerns/)
- [PostgreSQL — synchronous_commit](https://www.postgresql.org/docs/current/runtime-config-wal.html) · [MySQL — GTID 함수](https://dev.mysql.com/doc/refman/8.4/en/gtid-functions.html)
- `day100-s3-consistency.md` — 보장의 단위가 "키 하나, 호출 한 번"인 사례
- `day95-optimistic-pessimistic.md` — 단일 객체 동시 갱신을 막는 쪽
- `day99-saga.md` — 원자성을 포기하고 사후 보상으로 수습하기
