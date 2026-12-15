# `ConcurrentHashMap`이 하는 일 — 그리고 하지 않는 일

> 이 문서가 답할 질문: **`ConcurrentHashMap`은 정확히 어디까지를 원자적으로 보장하고, 어디서부터는 보장하지 않는가?**
>
> 분류: 기술이해형(왜 존재하는가). 여러 출처가 공통으로 드는 설명은 "`HashMap`이 깨지니까 쓴다"인데, 그 문장만 가져오면 **무엇이 안 깨지게 됐는지**를 모르는 채로 쓰게 됩니다. 그래서 "원래 어떤 문제를 풀려 했는가"를 보장의 경계로 환원하는 관점으로 조사했습니다.
>
> 기준: Java SE 25 API 명세와 OpenJDK 25의 `ConcurrentHashMap` 소스 주석을 기준으로 서술합니다. 본문의 측정값은 Temurin JDK 25.0.5.1+2 / Linux x64에서 직접 재현했고, 재현 코드를 함께 싣습니다.

## 1. 핵심 개념 — "thread-safe"가 뜻하는 범위가 전부입니다

> 주문 건수를 세는 코드를 `HashMap`에 올렸다가 데이터가 사라지는 걸 봅니다. 스레드 4개가 각각 1만 건씩 `put`했는데 `size()`가 40000이 아니라 38351입니다(직접 재현, 값은 실행마다 다릅니다). 그래서 `ConcurrentHashMap`으로 바꿉니다. `size()`는 40000이 됩니다. 여기까지는 누구나 합니다. 그런데 같은 코드베이스의 조회수 카운터는 `ConcurrentHashMap`인데도 여전히 값이 모자랍니다. 8개 스레드가 2만 번씩 올렸으니 160000이어야 하는데 38293이 나옵니다. **타입을 바꿨는데 왜 어떤 버그는 고쳐지고 어떤 버그는 그대로인가** — 이 질문에 답하지 못하면 `ConcurrentHashMap`은 "동시성 문제에 바르는 연고"가 됩니다.

답은 한 줄입니다. `ConcurrentHashMap`이 원자적으로 보장하는 단위는 **맵 메서드 호출 한 번**입니다. 그보다 크면 보장하지 않습니다.

```java
// ❌ put 하나, get 하나는 각각 원자적입니다. 그런데 둘을 합친 건 아닙니다.
Integer cur = counter.get("order:2026-12-15");   // ① 읽고
counter.put("order:2026-12-15", cur == null ? 1 : cur + 1);  // ② 쓴다
```

①과 ② 사이에 다른 스레드가 통째로 들어옵니다. 두 스레드가 같은 `cur`을 읽고 같은 값을 쓰면 증가 한 번이 사라집니다. 이건 `count++`가 `volatile`로 고쳐지지 않는 것과 **정확히 같은 모양의 버그**입니다(daily/day91-synchronized-volatile-atomic.md). 컬렉션으로 자리만 옮긴 겁니다.

그래서 `ConcurrentHashMap`을 이해한다는 건 메서드 목록을 외우는 게 아니라, **어떤 호출이 한 덩어리로 묶이는지**를 아는 것입니다.

---

## 2. 보장의 경계 — 한 호출, 한 키

### 2-1. 한 덩어리로 묶이는 것

`Map` 인터페이스가 제공하는 아래 메서드들은 `ConcurrentHashMap`에서 "읽고 → 판단하고 → 쓰는" 과정을 하나로 수행합니다. `computeIfAbsent`의 명세는 **"전체 메서드 호출이 원자적으로 수행된다(The entire method invocation is performed atomically)"**고 직접 못 박습니다([Java SE 25, ConcurrentHashMap](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/ConcurrentHashMap.html)).

| 하고 싶은 것 | 쓸 메서드 |
|---|---|
| 없을 때만 넣기 | `putIfAbsent(k, v)` |
| 없을 때만 계산해서 넣기 | `computeIfAbsent(k, f)` |
| 값이 있을 때만 갱신 | `computeIfPresent(k, f)` |
| 있든 없든 현재 값으로 갱신 | `compute(k, f)` |
| 초기값 or 누적 | `merge(k, init, f)` |
| 값까지 일치할 때만 삭제 | `remove(k, v)` |
| 값까지 일치할 때만 교체 | `replace(k, old, new)` |

앞의 카운터는 `merge` 한 줄로 끝납니다. 같은 조건에서 160000이 정확히 나옵니다(직접 재현).

```java
counter.merge("order:2026-12-15", 1, Integer::sum);
```

### 2-2. 묶이지 않는 것

- **호출 두 개를 이어 붙인 것.** `get` 후 `put`, `containsKey` 후 `put`은 전부 check-then-act입니다.
- **키 두 개에 걸친 불변식.** "A에서 빼고 B에 더한다"는 `ConcurrentHashMap`이 보장할 수 없습니다. 명세가 **"전체 테이블을 잠가 모든 접근을 막는 방법은 지원하지 않는다"**고 명시하기 때문입니다. 보장의 단위는 키이고, 여러 키를 묶으려면 맵 바깥에서 락을 잡거나 DB 트랜잭션으로 내려야 합니다.
- **순회 전체.** `forEach`나 `entrySet()` 순회는 시작과 끝 사이의 변경을 막지 않습니다.

---

## 3. 구조 — 테이블 전체 락이 없다는 것

### 3-1. 락이 걸리는 범위는 bin 하나입니다

Java 7까지는 테이블을 segment 여러 개로 쪼개고 segment마다 락을 걸었습니다. Java 8부터는 segment가 사라지고 **버킷(bin) 단위**가 됐습니다. OpenJDK 25 소스 주석이 설계를 그대로 설명합니다. 빈 bin에 첫 노드를 넣는 건 CAS 한 번으로 끝내고, 그 외의 갱신은 락을 잡되 **bin마다 별도 락 객체를 두는 공간 낭비를 피하려고 bin 리스트의 첫 노드 자체를 락으로 쓴다**고요([OpenJDK 25, ConcurrentHashMap.java](https://github.com/openjdk/jdk/blob/jdk-25-ga/src/java.base/share/classes/java/util/concurrent/ConcurrentHashMap.java)).

```
put(key) → hash로 bin 위치 계산
         → bin이 비었나? → 예: CAS로 첫 노드 삽입 (락 없음)
                         → 아니오: 첫 노드에 synchronized → 리스트/트리 탐색 후 삽입
```

bin 하나당 노드 수는 보통 0개 아니면 1개입니다. 소스 주석은 로드 팩터 0.75에서 bin 리스트 길이가 평균 파라미터 0.5의 푸아송 분포를 따른다고 적고, 길이 0이 약 0.607, 길이 1이 약 0.303이라는 값을 나열합니다. **대부분의 `put`은 서로 다른 bin으로 흩어지므로 경합 자체가 일어나지 않습니다.** 이게 "전체 락 없음"이 성립하는 근거입니다.

리스트가 길어지면 트리로 바꿉니다. JDK 25 기준 상수는 `TREEIFY_THRESHOLD = 8`, `MIN_TREEIFY_CAPACITY = 64`, `UNTREEIFY_THRESHOLD = 6`입니다. 테이블이 64보다 작으면 트리화 대신 리사이즈합니다. 여기서 중요한 건 숫자가 아니라, **`hashCode()`가 쏠리면 bin 하나에 노드가 몰려 그 bin의 락이 사실상 전역 락이 된다**는 점입니다(daily/day37-equals-hashcode.md).

이 락이 `synchronized` 모니터라는 점은 가상 스레드와 함께 쓸 때 한때 문제였지만, JDK 24의 JEP 491 이후 `synchronized`는 더 이상 캐리어 스레드를 pinning하지 않습니다.

### 3-2. 조회는 락을 잡지 않습니다

명세의 문장은 이렇습니다. **"모든 연산이 thread-safe하지만, 조회 연산은 락을 수반하지 않는다"**, 그리고 **"`get`을 포함한 조회 연산은 일반적으로 블로킹하지 않으므로 `put`·`remove` 같은 갱신 연산과 겹칠 수 있다"**.

겹쳐도 되는 이유는 가시성이 따로 보장되기 때문입니다. 명세는 **"어떤 키에 대한 갱신 연산은, 갱신된 값을 보고하는 그 키에 대한 (null이 아닌) 모든 조회와 happens-before 관계를 갖는다"**고 규정합니다. 즉 `get`이 새 값을 돌려줬다면, 그 값을 만든 스레드가 그 전에 한 쓰기는 전부 보입니다. 맵에 넣는 객체를 안전하게 공개하는 통로가 이 문장입니다.

---

## 4. 조회가 락을 안 잡는 값 — 약한 일관성

공짜가 아닙니다. 테이블 전체를 멈추지 않으므로 **"어느 한 시점의 맵 전체"라는 스냅샷이 존재하지 않습니다.**

**① 집계 메서드는 제어용이 아닙니다.** 명세는 `size`, `isEmpty`, `containsValue`의 결과가 동시 갱신 중에는 **"모니터링이나 추정 목적으로는 충분할 수 있지만 프로그램 제어용으로는 적합하지 않은 과도기 상태를 반영한다"**고 적습니다. `if (map.size() < 100) map.put(...)` 같은 코드는 상한을 지키지 못합니다.

`size()`는 `int`라 표현 범위를 넘을 수 있어, 명세는 **`mappingCount()`를 대신 쓰라**고 안내합니다. 다만 이쪽도 "값은 추정치"라고 함께 적습니다. 정확도가 올라가는 게 아니라 자료형만 `long`이 됩니다.

**② 이터레이터는 약한 일관성(weakly consistent)입니다.** 명세는 이터레이터가 **"생성 시점 또는 그 이후 어느 시점의 상태를 반영"**하며 **`ConcurrentModificationException`을 던지지 않는다**고 적습니다. 순회 중에 추가된 항목은 보일 수도, 안 보일 수도 있습니다. 예외가 안 난다는 건 안전하다는 뜻이 아니라 **틀려도 조용하다**는 뜻입니다.

---

## 5. 예제 — 재고 차감

### 5-1. 클린하지 않은 코드 ❌

```java
@Service
public class StockCache {

    private final Map<Long, Integer> stock = new ConcurrentHashMap<>();

    public boolean deduct(Long productId, int quantity) {
        Integer current = stock.get(productId);          // ① 읽고
        if (current == null || current < quantity) {
            return false;                                // ② 판단하고
        }
        stock.put(productId, current - quantity);        // ③ 쓴다
        return true;
    }
}
```

`ConcurrentHashMap`이니 괜찮아 보입니다. 아닙니다. 재고 1개를 두 스레드가 동시에 ①에서 읽으면 둘 다 ②를 통과하고 둘 다 ③을 씁니다. 재고는 0이 되고 주문은 2건 나갑니다. **증상이 예외가 아니라 "재고보다 많이 팔린 것"**이라 로그에 아무것도 남지 않습니다.

### 5-2. 개선한 코드 ✔️

`computeIfPresent` 호출 전체가 원자적이고, 람다는 그 키의 bin 락 안에서 실행됩니다. 판정 결과를 돌려받아야 하므로 성공 여부를 람다 밖으로 꺼냅니다.

```java
@Service
public class StockCache {

    private final ConcurrentHashMap<Long, Integer> stock = new ConcurrentHashMap<>();

    public boolean deduct(Long productId, int quantity) {
        // 차감에 성공했을 때만 true를 담을 자리. 람다 안에서 쓰기 위해 1칸 배열을 씁니다.
        boolean[] deducted = {false};

        stock.computeIfPresent(productId, (id, current) -> {
            if (current < quantity) {
                return current;             // 값을 그대로 돌려 변경 없이 끝냅니다
            }
            deducted[0] = true;
            return current - quantity;
        });

        return deducted[0];
    }
}
```

람다 안에서 바깥 변수를 쓰는 게 일반적으로는 나쁜 신호지만, 여기서는 정당합니다. **그 람다가 해당 키의 락 안에서 한 번만 실행된다는 보장이 있기 때문입니다.** 명세는 키가 없을 때 함수가 **"메서드 호출당 정확히 한 번(exactly once)"** 실행된다고 적습니다.

단, 이건 **프로세스 하나 안에서만** 맞는 코드입니다. 인스턴스가 2대가 되는 순간 각자의 힙에 각자의 맵이 있으므로 재고 판정은 다시 깨집니다. 재고처럼 틀리면 돈이 되는 값은 DB나 Redis로 내려야 합니다(daily/day95-optimistic-pessimistic.md).

---

## 6. null을 못 넣는 이유

`ConcurrentHashMap`은 `HashMap`과 달리 키·값 모두 `null`을 금지합니다. `map.put(key, null)`은 `NullPointerException`입니다.

이유는 `get`의 반환값이 단독으로 해석 불가능해지기 때문입니다. `HashMap`에서 `get`이 `null`이면 "없거나, 아니면 `null`이 매핑되어 있거나"인데, 단일 스레드에서는 `containsKey`로 구분하면 됩니다. 동시 갱신 중에는 **`get`과 `containsKey` 사이에 맵이 바뀌므로 그 구분 자체가 불가능합니다.** 그래서 `null`을 아예 받지 않고, `get`이 `null`이면 "없다" 하나로 확정합니다. 금지가 제약이 아니라 보장을 만드는 쪽입니다.

이 결정이 실무에서 발을 거는 자리가 메모이제이션입니다.

```java
// ❌ 조회 결과가 없으면 null을 돌려주는 매핑 함수
Product p = cache.computeIfAbsent(productId,
        id -> repository.findById(id).orElse(null));
```

함수가 `null`을 반환하면 매핑이 **등록되지 않고** `computeIfAbsent`는 `null`을 돌려줍니다. 예외는 안 납니다. 대신 "존재하지 않는 상품"에 대한 조회가 매번 DB까지 갑니다. 없는 ID로 트래픽이 들어오면 캐시가 통째로 무력화됩니다. 없음을 캐싱하려면 `Optional`이나 전용 빈 객체를 값으로 넣어야 합니다.

---

## 7. `HashMap` + `synchronized`와 무엇이 다른가

`Collections.synchronizedMap(new HashMap<>())`도 thread-safe합니다. 셋을 가르는 축은 세 개입니다.

| | `HashMap` | `synchronizedMap` | `ConcurrentHashMap` |
|---|:---:|:---:|:---:|
| 동시 갱신 안전 | X | O (맵 전체 락) | O (bin 락 + CAS) |
| 동시 조회가 갱신에 막히나 | — | 막힙니다 | 안 막힙니다 |
| 순회 | `ConcurrentModificationException` | 수동 동기화 필요 | 약한 일관성 |
| `null` 키/값 | 허용 | 허용 | 금지 |

`synchronizedMap`의 복합 연산이 위험하다는 말은 **지금은 정확하지 않습니다.** JDK 25의 `Collections.SynchronizedMap`은 `putIfAbsent`·`compute`·`merge`·`getOrDefault`를 전부 재정의해 락 안에서 처리합니다. 실질적인 차이는 두 가지입니다. 하나는 모든 접근이 락 하나를 통과하므로 읽기가 많을수록 손해라는 점, 다른 하나는 **순회할 때 사용자가 직접 맵 객체에 `synchronized`를 걸어야 한다**는 점입니다. 명세가 **"컬렉션 뷰를 순회할 때 반환된 맵에 수동으로 동기화하는 것이 필수적"**이라고 적고, 지키지 않으면 "비결정적 동작"이 된다고 경고합니다([Java SE 25, Collections](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Collections.html#synchronizedMap(java.util.Map))). 이 수동 동기화를 빼먹는 코드가 많습니다.

정렬이 필요하면 `ConcurrentSkipListMap`, 읽기가 압도적이고 쓰기가 드문 목록이면 `CopyOnWriteArrayList`가 각각의 자리입니다. 캐시로 쓸 거라면 `ConcurrentHashMap`에는 만료도 용량 제한도 없다는 점을 먼저 봐야 합니다(daily/day45-local-cache.md).

---

## 8. 함정

**① 매핑 함수 안에서 같은 맵을 건드린다**

- **증상**: `java.lang.IllegalStateException: Recursive update`가 뜨거나, 예외도 없이 스레드가 영원히 멈춥니다.
- **원인**: `computeIfAbsent`의 람다는 해당 bin 락을 쥔 채 실행됩니다. 그 안에서 같은 맵에 다시 `computeIfAbsent`를 호출하면 자기 락을 다시 기다립니다. 명세는 **"매핑 함수는 계산 중에 이 맵을 수정해서는 안 된다"**고 적고, **"탐지 가능하게(detectably)"** 재귀 갱신을 시도하면 `IllegalStateException`을 던진다고 적습니다. 탐지는 최선 노력이라 걸리지 않는 경우가 남습니다. 재귀 피보나치를 `ConcurrentHashMap`에 메모이제이션하면 `Recursive update`가 뜹니다(직접 재현, JDK 25). 같은 코드가 Java 11에서는 무한 루프로 돌았다는 보고가 있습니다([JDK-8372437](https://bugs.openjdk.org/browse/JDK-8372437)).
- **해법**: 람다 안에서는 해당 키의 값만 계산합니다. 다른 키를 함께 채워야 한다면 `computeIfAbsent` 밖에서 계산을 끝낸 뒤 결과만 넣습니다.

**② 매핑 함수가 느리다**

- **증상**: 캐시 미스 한 건이 왜인지 다른 키의 `put`까지 함께 지연시킵니다.
- **원인**: 소스 주석이 bin 단위 락의 단점을 직접 적습니다. **같은 락으로 보호되는 bin 리스트의 다른 노드에 대한 갱신 연산이, 사용자 `equals()`나 매핑 함수가 오래 걸릴 때 지연될 수 있다**고요. 명세도 `computeIfAbsent`에 대해 "계산이 진행되는 동안 다른 스레드의 일부 갱신이 블로킹될 수 있으므로 계산은 짧고 단순해야 한다"고 적습니다. HTTP 호출이나 DB 조회를 람다 안에 넣으면 그 시간 동안 bin이 잠깁니다.
- **해법**: I/O는 람다 밖에서 수행하고 `putIfAbsent`로 등록합니다. 중복 계산을 막아야 한다면 `CompletableFuture`를 값으로 넣어 "계산 중"을 표현하거나, 만료·적재를 전담하는 캐시 라이브러리로 넘깁니다.

**③ `computeIfAbsent`는 값이 있어도 락을 잡을 수 있다**

- **증상**: 읽기만 하는 워크로드인데 `computeIfAbsent` 지점에서 경합이 보입니다.
- **원인**: JDK 25 구현은 `// check first node without acquiring lock` 주석과 함께 락 없는 빠른 경로를 두지만, **그 경로가 타는 건 찾는 키가 bin의 첫 노드일 때뿐**입니다. 키가 리스트 뒤쪽에 있으면 히트여도 bin 락을 잡습니다.
- **해법**: 읽기 비중이 압도적이면 `get`으로 먼저 확인하고 `null`일 때만 `computeIfAbsent`를 호출합니다. 보장은 그대로이고(등록은 여전히 원자적) 히트 경로에서 락이 빠집니다.

**④ `size()`로 용량을 제어한다**

- **증상**: 상한 1000으로 막아둔 맵에 1000개가 넘게 들어옵니다.
- **원인**: §4의 "제어용으로 적합하지 않다"가 바로 이 코드입니다. `size()` 확인과 `put` 사이에 다른 스레드가 들어옵니다.
- **해법**: 개수를 지켜야 한다면 별도의 `AtomicInteger`로 자리를 먼저 예약하고 실패 시 되돌리거나, 용량 제한이 있는 캐시 구현을 씁니다.

**⑤ `keySet()`에 `add`를 호출한다**

- **증상**: `UnsupportedOperationException`이 납니다.
- **원인**: `keySet()`이 반환하는 `KeySetView`는 **추가에 사용할 기본 매핑 값이 지정되지 않으면** `add`를 지원하지 않습니다. 맵이므로 키만 넣을 자리가 없습니다.
- **해법**: 동시성 `Set`이 필요하면 `ConcurrentHashMap.newKeySet()`을 씁니다(내부적으로 값에 `Boolean.TRUE`를 채웁니다). 기존 맵의 뷰로 쓰려면 `keySet(기본값)`처럼 기본 매핑 값을 넘깁니다.

**⑥ 값으로 담은 가변 객체를 그냥 수정한다**

- **증상**: 맵은 `ConcurrentHashMap`인데 담긴 객체의 필드 값이 깨집니다.
- **원인**: 맵이 보장하는 건 **매핑**의 안전이지 값 객체 내부가 아닙니다. `map.get(id).addItem(...)`은 맵 바깥에서 벌어지는 일입니다.
- **해법**: 값은 불변 객체로 두고 교체로 갱신합니다(daily/day43-immutability.md). 핫 키 하나에 쓰기가 몰린다면 값을 `LongAdder`처럼 동시성 자료형으로 바꾸는 쪽을 봅니다(daily/day63-hot-key.md).

---

## 9. 재현 코드

```java
import java.util.*;
import java.util.concurrent.*;

public class Verify {
    static Map<Integer, Integer> memo = new ConcurrentHashMap<>();

    static int fib(int n) {
        if (n <= 1) return n;
        return memo.computeIfAbsent(n, k -> fib(k - 1) + fib(k - 2));
    }

    public static void main(String[] args) throws Exception {
        ConcurrentHashMap<String, Integer> counter = new ConcurrentHashMap<>();
        ExecutorService es = Executors.newFixedThreadPool(8);
        for (int i = 0; i < 8; i++) {
            es.submit(() -> {
                for (int j = 0; j < 20000; j++) {
                    Integer cur = counter.get("hit");                // check
                    counter.put("hit", cur == null ? 1 : cur + 1);   // act
                }
            });
        }
        es.shutdown();
        es.awaitTermination(60, TimeUnit.SECONDS);
        System.out.println("get+put (기대 160000): " + counter.get("hit"));

        try {
            System.out.println(fib(25));
        } catch (IllegalStateException e) {
            System.out.println("재귀 computeIfAbsent -> " + e);
        }
    }
}
```

`java Verify.java`로 바로 실행됩니다. 출력은 `get+put (기대 160000): 38293`, `재귀 computeIfAbsent -> java.lang.IllegalStateException: Recursive update`였습니다(Temurin 25.0.5.1+2 / Linux x64, 첫 값은 실행마다 다릅니다).

---

## 10. 참고자료

- [Java SE 25 API — ConcurrentHashMap](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/ConcurrentHashMap.html)
- [Java SE 25 API — Collections.synchronizedMap](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Collections.html#synchronizedMap(java.util.Map))
- [OpenJDK 25 소스 — ConcurrentHashMap.java (Overview 주석, 상수)](https://github.com/openjdk/jdk/blob/jdk-25-ga/src/java.base/share/classes/java/util/concurrent/ConcurrentHashMap.java)
- [JDK-8372437 — 중첩 computeIfAbsent의 Recursive update (Not an Issue로 종결)](https://bugs.openjdk.org/browse/JDK-8372437)
- [JEP 491: Synchronize Virtual Threads without Pinning](https://openjdk.org/jeps/491)
- daily/day91-synchronized-volatile-atomic.md — 가시성과 원자성이 서로 다른 축이라는 것
- daily/day19-collections-choice.md — 컬렉션 선택의 기준
- daily/day45-local-cache.md — `ConcurrentHashMap`을 캐시로 쓸 때 부족한 것
- daily/day37-equals-hashcode.md — `hashCode()`가 쏠리면 bin 하나로 몰립니다
