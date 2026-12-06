# synchronized · volatile · Atomic — 셋은 각각 무엇을 보장하는가

> 이 문서가 답할 질문: **공유 변수를 여러 스레드가 만질 때 셋은 각각 무엇을 보장하고 무엇을 보장하지 않는가 — 그래서 언제 무엇을 고르는가?**

기준 버전: **JDK 25**. 명세는 Java SE 25판 JLS, API 문서는 Java SE 25 기준입니다. Oracle의 지원 로드맵은 8·11·17·21·25를 LTS로 명시하고 다음 LTS를 2027년 9월 Java 29로 예고합니다([Oracle, Java SE Support Roadmap](https://www.oracle.com/java/technologies/java-se-support-roadmap.html)). 집필 시점의 최신 feature release는 JDK 27(GA 2026-09-15)이지만, 이 문서의 내용은 JDK 25 기준으로 표기합니다([OpenJDK, JDK Project](https://openjdk.org/projects/jdk/)). 유형은 선택형입니다 — 셋이 같은 문제의 경쟁 해법처럼 보이지만 실제로는 보장하는 축이 다르고, 그 축을 세우는 것이 선택의 전부입니다.

## 1. 핵심 개념 — 축은 두 개입니다

> 두 가지 버그를 봅니다. 하나는 정산 배치 워커에 종료 플래그를 두고 `while (!shutdown)`으로 돌렸는데, 다른 스레드에서 `shutdown = true`를 넣어도 루프가 끝나지 않습니다. 다른 하나는 처리 건수를 세는 `long count`에 `count++`를 돌렸는데, 스레드 10개가 각각 10만 번씩 올렸더니 100만보다 작은 값이 나옵니다. 두 버그를 "동시성 문제" 한 덩어리로 보면 처방이 손 가는 대로 나옵니다 — 카운터에 `volatile`을 붙이고, 플래그에 `synchronized`를 겁니다. **앞쪽은 고쳐지지 않고, 뒤쪽은 고쳐지지만 필요 이상을 지불합니다.** 두 버그는 서로 다른 축에서 깨졌습니다.

축은 이 두 개입니다.

- **가시성(visibility)** — 내가 쓴 값을 다른 스레드가 보는가
- **원자성(atomicity)** — 읽고·수정하고·쓰는 세 동작이 중간에 끼어들기 없이 한 덩어리로 일어나는가

| | 가시성 | 읽기-수정-쓰기 원자성 | 상호배제 |
|---|:---:|:---:|:---:|
| `volatile` | O | X | X |
| `Atomic*` | O | 변수 **하나**에 대해서만 O | X (lock-free) |
| `synchronized` / `Lock` | O | O | O |

이 표가 이 문서의 결론입니다. 나머지는 왜 그런지와, 각 칸의 가격입니다.

---

## 2. 보장의 정체 — 전부 happens-before 한 줄에서 나옵니다

JLS 17장은 메모리 연산 사이의 **happens-before** 관계를 정의하고, 그 관계가 있을 때만 앞의 쓰기가 뒤의 읽기에 보인다고 규정합니다. §17.4.5가 정리하는 규칙 중 우리에게 필요한 건 두 줄입니다 — 모니터의 unlock은 같은 모니터의 이후 lock보다 happens-before이고, `volatile` 필드에 대한 쓰기는 같은 필드에 대한 이후 읽기보다 happens-before입니다([JLS SE 25 §17.4.5](https://docs.oracle.com/javase/specs/jls/se25/html/jls-17.html#jls-17.4.5)).

`java.util.concurrent` 패키지 문서는 이 둘의 관계를 한 문장으로 못 박습니다. `volatile` 필드의 쓰기·읽기는 **모니터에 들어가고 나오는 것과 유사한 메모리 일관성 효과를 갖지만, 상호배제 락을 수반하지 않는다**고요([Java SE 25, java.util.concurrent](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/package-summary.html)).

그래서 `volatile`의 정체는 이렇게 말하는 게 정확합니다. **`synchronized`에서 가시성만 떼어낸 것**입니다. 떼어낸 나머지가 상호배제이고, 거기에 원자성이 들어 있었습니다.

### 2-1. 원자성이 깨지는 자리 — `count++`는 한 동작이 아닙니다

`count++`는 바이트코드로 "필드를 읽고 → 1을 더하고 → 필드에 쓴다"의 세 단계입니다. `volatile`은 읽기 한 번과 쓰기 한 번을 각각 원자적으로 만들 뿐, **그 사이를 잠그지 않습니다.**

```
스레드 A: read(41) ──────────────→ write(42)
스레드 B:        read(41) ──────────────→ write(42)
결과: 두 번 증가했는데 값은 42
```

두 스레드가 같은 41을 읽었고, 각자 올바르게 42를 썼습니다. 어느 쪽도 "오래된 값"을 본 게 아니므로 가시성을 강화해도 사라지지 않습니다. 잃어버린 갱신(lost update)은 가시성 문제가 아니라 원자성 문제입니다.

### 2-2. 64비트 예외 — `long`과 `double`은 반쪼가리로 보일 수 있습니다

JLS §17.7은 **non-volatile `long`·`double`에 대한 한 번의 쓰기가 32비트씩 두 번의 쓰기로 취급된다**고 규정합니다. 그래서 한 스레드가 앞의 32비트는 어떤 쓰기에서, 뒤의 32비트는 다른 쓰기에서 가져온 값을 볼 수 있습니다. 같은 절은 `volatile long`·`volatile double`의 읽기·쓰기는 항상 원자적이며, 참조(reference)의 읽기·쓰기는 32비트든 64비트든 항상 원자적이라고 덧붙입니다([JLS SE 25 §17.7](https://docs.oracle.com/javase/specs/jls/se25/html/jls-17.html#jls-17.7)).

실제로 쪼갤지는 JVM 구현에 맡겨져 있습니다. 명세는 쪼개지 않기를 권장하고, 동시에 **프로그래머에게는 공유 64비트 값을 `volatile`로 선언하거나 올바르게 동기화하라고 권고합니다.** 요약하면 공유 `long` 필드는 가시성이 아쉽지 않아도 "존재하지 않는 값이 읽히는 것"만 막기 위해 `volatile`이 필요할 수 있습니다.

### 2-3. Atomic — 경계선은 "단일 변수"입니다

`java.util.concurrent.atomic` 패키지 문서는 이 패키지를 **단일 변수(single variables)에 대한 lock-free 스레드 안전 프로그래밍을 지원하는 작은 도구 모음**으로 소개합니다. 값은 대응하는 원자적 `VarHandle` 연산으로 읽고 갱신되며, 임의의 변환은 `compareAndSet` 같은 저수준 읽기-수정-쓰기와 `getAndUpdate` 같은 고수준 메서드로 제공된다고 설명합니다([Java SE 25, java.util.concurrent.atomic](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/atomic/package-summary.html)).

**"단일 변수"가 이 도구의 한계선입니다.** 필드 두 개가 하나의 규칙으로 묶여 있으면 `Atomic*` 두 개로는 그 규칙을 지킬 수 없습니다. 5절이 그 이야기입니다.

---

## 3. 세 처방을 코드로

### 3-1. 종료 플래그 — `volatile`이 정확히 맞는 자리

```java
public class SettlementWorker implements Runnable {

    private volatile boolean shutdown = false;

    @Override
    public void run() {
        while (!shutdown) {
            settleNextBatch();
        }
    }

    public void shutdown() {
        this.shutdown = true;
    }

    private void settleNextBatch() { /* ... 생략 */ }
}
```

`shutdown = true`는 **이전 값을 읽지 않는 단순 대입**입니다. 읽기-수정-쓰기가 아니므로 원자성이 필요 없고, 필요한 건 가시성 하나입니다. `volatile`을 빼면 happens-before 관계가 없어지므로 루프의 읽기가 다른 스레드의 쓰기를 볼 것이라는 보장이 사라집니다. 보장이 없다는 것과 안 보인다는 것은 다른 말이지만, 실제로 관측되는 모습은 끝나지 않는 루프입니다.

이 자리에 `synchronized`를 걸어도 동작은 합니다. 대신 루프를 한 바퀴 돌 때마다 모니터를 잡고 놓습니다. 가시성만 필요한데 상호배제를 함께 사는 셈입니다.

### 3-2. 카운터 — `volatile`로는 안 되고 `Atomic`이 맞습니다

```java
// ❌ volatile은 각 읽기·쓰기를 원자적으로 만들 뿐, 세 동작을 묶지 않습니다
private volatile long count = 0;

public void record() {
    count++;   // read → add → write, 사이에 끼어들 수 있습니다
}
```

```java
// ✔️ 읽기-수정-쓰기 한 덩어리가 변수 하나에서 끝납니다
private final AtomicLong count = new AtomicLong();

public void record() {
    count.incrementAndGet();
}
```

`AtomicLong` 필드 자체는 `final`입니다. 바뀌는 건 참조가 아니라 그 안의 값이므로, 참조를 재대입할 필요가 없습니다.

### 3-3. CAS가 실제로 하는 일

`incrementAndGet()`이 개념적으로 수행하는 동작은 이렇습니다.

```java
long prev;
long next;
do {
    prev = counter.get();
    next = prev + 1;
} while (!counter.compareAndSet(prev, next));
```

락이 없으므로 대기 큐도 없고, 락을 쥔 스레드가 멈춰도 남은 스레드가 함께 멈추지 않습니다. 대신 **실패하면 다시 합니다.** 경합이 세지면 재시도 횟수가 늘어납니다. 이 성질이 4-2의 `LongAdder` 이야기로 이어집니다.

그리고 `updateAndGet`·`getAndUpdate`에 넘기는 람다는 **부수효과가 없어야 합니다.** javadoc이 이유를 직접 씁니다 — 스레드 간 경합으로 갱신 시도가 실패하면 함수가 다시 적용될 수 있기 때문입니다([Java SE 25, AtomicReference](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/atomic/AtomicReference.html)). 이 성질 때문에 CAS 루프와 불변 객체는 원래 짝입니다(daily/day43-immutability.md).

---

## 4. 선택 기준

### 4-1. 판단 순서

1. **공유 상태를 없앨 수 있는가.** 요청마다 새로 만드는 지역 변수나 불변 객체로 끝나면 세 도구 모두 필요 없습니다. 싱글톤 빈 필드에 상태를 둔 것이 원인인 경우가 많습니다(daily/day80-bean-scope-state.md).
2. **쓰기가 이전 값을 읽지 않는 단순 대입인가** → `volatile`. 플래그, 설정 스냅샷 참조 교체가 이쪽입니다.
3. **읽기-수정-쓰기가 변수 하나에서 끝나는가** → `Atomic*`.
4. **두 개 이상의 필드가 하나의 규칙으로 묶여 있는가** → 락, 또는 그 필드들을 한 객체로 묶어서 3번으로 되돌리기.

### 4-2. 각각의 가격

**`volatile`** — 공짜는 아닙니다. 읽기·쓰기가 다른 스레드와 순서를 맞춰야 하므로 평범한 필드 접근으로 컴파일되지 않습니다. 다만 **셋의 성능을 비교한 수치는 공식 문서에 없습니다.** 플랫폼과 경합 수준에 따라 달라지는 값이라 명세가 숫자를 주지 않습니다. 그래서 선택의 근거로 성능을 먼저 꺼내지 않는 편이 낫습니다. 실무에서 `volatile`의 더 큰 비용은 원자성이 없다는 사실이 **조용하다**는 점입니다 — 예외가 아니라 틀린 숫자로 나타나고, 단위 테스트는 스레드가 하나라 재현하지 못합니다.

**`synchronized`** — 임계 구역이 직렬화됩니다. 무경합 획득을 싸게 만들던 biased locking은 JDK 15에서 기본 비활성화됐고(JEP 374), 관련 코드는 JDK 18에서 제거됐습니다([JEP 374](https://openjdk.org/jeps/374), [JDK-8256425](https://bugs.openjdk.org/browse/JDK-8256425)). JEP 374은 biased locking의 목적이 모니터 획득 시 compare-and-swap 원자 연산을 피하는 것이었다고 설명합니다 — 즉 지금은 경합이 없어도 그 비용을 냅니다.

**`Atomic*`** — 경합이 세지면 CAS 재시도가 쌓입니다. 여러 스레드가 공통 합계를 갱신하는 통계용 카운터라면 `LongAdder`가 답입니다. javadoc은 이 클래스가 "세밀한 동기화 제어가 아니라 통계 수집 같은 목적으로 여러 스레드가 공통 합을 갱신할 때 보통 `AtomicLong`보다 낫다"고 쓰고, **낮은 경합에서는 둘이 비슷하지만 높은 경합에서는 기대 처리량이 유의미하게 높고 그 대가가 더 많은 공간 사용**이라고 명시합니다([Java SE 25, LongAdder](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/atomic/LongAdder.html)).

**`ReentrantLock`** — `Lock` 인터페이스 문서가 추가 기능을 세 개로 정리합니다. 블로킹하지 않는 획득 시도(`tryLock()`), 인터럽트 가능한 획득(`lockInterruptibly()`), 타임아웃이 있는 획득(`tryLock(long, TimeUnit)`)입니다. 같은 문서는 대가도 함께 씁니다 — `synchronized`는 락 획득·해제를 블록 구조로 강제하지만, 블록 구조가 없어지면 **자동 해제도 없어집니다**([Java SE 25, Lock](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/locks/Lock.html)). 그래서 `lock()` 직후 `try`, `finally` 첫 줄에 `unlock()`이 권장 관용구입니다.

---

## 5. 예제 — 보장의 단위는 변수가 아니라 불변식입니다

재고를 메모리에서 세는 컴포넌트를 가정합니다. 규칙은 `available + reserved == total` 하나입니다.

### 5-1. 클린하지 않은 코드 ❌

```java
public class StockCounter {

    private final AtomicInteger available = new AtomicInteger(100);
    private final AtomicInteger reserved = new AtomicInteger(0);

    public boolean reserve(int quantity) {
        if (available.get() < quantity) {   // ① 검사
            return false;
        }
        available.addAndGet(-quantity);     // ② 적용
        reserved.addAndGet(quantity);       // ③ 적용
        return true;
    }
}
```

두 가지가 깨집니다.

- **① 과 ② 사이에 다른 스레드가 끼어듭니다.** 둘 다 통과한 뒤 각각 차감하면 `available`이 음수가 됩니다. 전형적인 check-then-act이고, 변수 각각이 원자적이어도 조합은 원자적이지 않습니다.
- **② 와 ③ 사이에 규칙이 깨진 상태가 노출됩니다.** 이 순간 합계를 읽는 스레드는 `total`보다 작은 값을 봅니다.

`AtomicInteger`를 세 개로 늘리거나 `volatile`을 더 붙여도 달라지지 않습니다. 보장해야 하는 단위가 **변수가 아니라 규칙**이기 때문입니다.

### 5-2. 개선한 코드 ✔️ — 규칙을 한 객체로 묶어 CAS 한 번으로

```java
public record Stock(int available, int reserved) {

    public Stock reserve(int quantity) {
        if (available < quantity) {
            throw new IllegalStateException("재고 부족: " + available);
        }
        return new Stock(available - quantity, reserved + quantity);
    }

    public int total() {
        return available + reserved;
    }
}
```

```java
public class StockCounter {

    private final AtomicReference<Stock> stock =
            new AtomicReference<>(new Stock(100, 0));

    public boolean reserve(int quantity) {
        Stock prev;
        Stock next;
        do {
            prev = stock.get();
            if (prev.available() < quantity) {
                return false;
            }
            next = prev.reserve(quantity);
        } while (!stock.compareAndSet(prev, next));
        return true;
    }

    public Stock snapshot() {
        return stock.get();   // 규칙이 성립하는 상태만 보입니다
    }
}
```

두 필드가 한 객체 안에 있으므로 "단일 변수"라는 `Atomic*`의 제약을 다시 만족합니다. 중간 상태가 아예 만들어지지 않고, `snapshot()`은 락 없이 읽습니다.

### 5-3. 락으로 가는 쪽

임계 구역에 분기가 많거나 외부 호출이 끼면 CAS 루프가 오히려 읽기 어려워집니다. 그럴 땐 락이 맞습니다.

```java
public class StockCounter {

    private final Object lock = new Object();
    private int available = 100;
    private int reserved = 0;

    public boolean reserve(int quantity) {
        synchronized (lock) {
            if (available < quantity) {
                return false;
            }
            available -= quantity;
            reserved += quantity;
            return true;
        }
    }

    public int available() {
        synchronized (lock) {   // 읽기도 같은 락을 잡습니다
            return available;
        }
    }
}
```

**읽기에도 락이 필요합니다.** 쓰기만 동기화하면 상호배제는 생기지만 읽는 쪽에는 happens-before가 없습니다. 7절 함정 ③입니다.

갈림길은 이렇게 정리됩니다 — 재시도가 저렴하고 블로킹을 피하고 싶으면 CAS, 임계 구역이 길거나 조건 대기가 필요하면 락입니다.

---

## 6. 실무에서 찾아보는 보장

- **`AtomicInteger`의 바닥은 `VarHandle`입니다.** 패키지 문서가 직접 그렇게 설명합니다 — Atomic 클래스의 인스턴스는 "필드에 대해 사용할 수 있는 원자적 `VarHandle` 연산"으로 값을 읽고 갱신합니다. 반대로 `AtomicIntegerFieldUpdater` 계열은 `VarHandle` 도입 이전 산물이며 쓰임이 더 제한적이라고 같은 문서가 밝힙니다.
- **빈도 맵은 `ConcurrentHashMap<String, LongAdder>`입니다.** `LongAdder` javadoc이 제시하는 패턴이 `freqs.computeIfAbsent(key, k -> new LongAdder()).increment();` 입니다. `get` 후 `put`이 아니라 한 번의 원자적 연산으로 묶는다는 점이 핵심입니다(daily/day80-bean-scope-state.md).
- **`synchronized`의 대상이 될 수 없는 타입이 생깁니다.** JEP 401(Value Objects)은 JDK 28 프리뷰로 통합된 기능인데, **value 객체에는 동기화가 불가능하므로 그 객체에 `wait`·`notify`를 호출하면 항상 `IllegalMonitorStateException`으로 실패한다**고 명시합니다([JEP 401](https://openjdk.org/jeps/401)). 아무 객체나 락 대상으로 삼는 코드가 깨질 수 있다는 뜻입니다. 지금 당장은 JDK 25에 없는 이야기이지만, 락 객체를 `private final Object`로 직접 두는 습관이 왜 안전한지에 대한 근거가 하나 더 늘었습니다.
- **가상 스레드에서 `synchronized`를 피할 이유가 사라졌습니다.** JEP 491(JDK 24)은 모니터 소유자를 캐리어 플랫폼 스레드가 아니라 가상 스레드 기준으로 추적하도록 JVM 구현을 바꿨습니다. 그래서 모니터 획득 대기와 `Object.wait()` 모두 가상 스레드를 언마운트시킵니다. JEP의 결론은 명확합니다 — 이제 `synchronized`와 `java.util.concurrent.locks` 중 **어느 쪽이 문제를 더 잘 푸는지만 보고 고르면 됩니다.** 남은 pinning은 네이티브 프레임 관련 경우(네이티브 메서드나 FFM API에서 Java로 되돌아와 블로킹하는 경우, 클래스 로딩·초기화 대기)뿐이고, `jdk.VirtualThreadPinned` JFR 이벤트가 그쪽을 담당합니다.

---

## 7. 함정

**① `volatile`로 카운터를 고쳤다고 믿는다**

- **증상**: 지표가 항상 실제보다 **조금** 작습니다. 예외는 없고 로그도 깨끗합니다. 부하가 낮으면 맞게 나와서 더 오래 안 들킵니다.
- **원인**: `count++`가 읽기-수정-쓰기 세 동작인데 `volatile`은 그 사이를 잠그지 않습니다(2-1).
- **해법**: `AtomicLong.incrementAndGet()`으로 바꿉니다. 통계용이고 경합이 심하면 `LongAdder`로 갑니다.

**② `LongAdder.sum()`을 정확한 합계로 취급한다**

- **증상**: 모니터링 값이 미세하게 어긋나고, `sumThenReset()`으로 주기 집계를 하는 코드에서 건수가 샙니다.
- **원인**: javadoc이 명시합니다 — `sum()`의 반환값은 **원자적 스냅샷이 아니고**, 합을 계산하는 동안 발생한 갱신은 반영되지 않을 수 있습니다. `reset()`은 본질적으로 racy해서 동시 갱신이 없을 때만 유효합니다.
- **해법**: 추세용 지표로만 씁니다. 결제 금액처럼 한 건도 틀리면 안 되는 값은 `LongAdder`가 아니라 트랜잭션이 있는 저장소에 둡니다.

**③ 쓰기만 동기화하고 읽기는 그냥 둔다**

- **증상**: 게터가 오래된 값을 반환합니다. 디버거를 붙이거나 로그를 추가하면 재현되지 않습니다.
- **원인**: happens-before는 **같은 모니터**의 unlock → lock 쌍에서만 생깁니다. 읽는 쪽이 락을 잡지 않으면 쌍이 성립하지 않습니다(§17.4.5).
- **해법**: 읽기도 같은 락을 잡거나(5-3), 공개 지점을 `volatile` 필드 또는 `AtomicReference`로 바꿉니다.

**④ 공유 `long`을 `volatile` 없이 둔다**

- **증상**: 통계 필드에서 도저히 나올 수 없는 값이 한 번씩 찍힙니다.
- **원인**: non-volatile 64비트 쓰기는 32비트 둘로 쪼개질 수 있습니다(§17.7). 두 쓰기의 반쪽을 섞어 읽으면 어느 쪽도 쓰지 않은 값이 나옵니다. 헷갈리기 쉬운 지점이 있는데, **인접한 필드끼리 간섭하는 word tearing은 §17.6이 금지합니다.** 금지되지 않은 것은 64비트 값 하나의 내부가 찢어지는 경우뿐입니다.
- **해법**: 공유 64비트 값은 `volatile`로 선언하거나 `AtomicLong`으로 바꿉니다. 32비트 `int`에는 해당하지 않습니다.

**⑤ `jdk.tracePinnedThreads`로 pinning을 찾으려 한다**

- **증상**: 가상 스레드 성능을 조사하려고 이 시스템 프로퍼티를 켰는데 아무 출력이 없습니다.
- **원인**: JEP 491이 이 프로퍼티를 **제거**했습니다. 커맨드라인에 지정해도 아무 효과가 없습니다. JDK 24 이상에서는 애초에 `synchronized`가 pinning을 만들지 않습니다.
- **해법**: JFR의 `jdk.VirtualThreadPinned` 이벤트를 봅니다. 이 이벤트는 pinning 이유와 캐리어 스레드 식별 정보를 함께 전달하도록 확장됐습니다.

---

## 8. 참고자료

- [JLS SE 25 §17.4.5 Happens-before Order](https://docs.oracle.com/javase/specs/jls/se25/html/jls-17.html#jls-17.4.5)
- [JLS SE 25 §17.7 Non-Atomic Treatment of double and long](https://docs.oracle.com/javase/specs/jls/se25/html/jls-17.html#jls-17.7)
- [Java SE 25 API — java.util.concurrent (Memory Consistency Properties)](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/package-summary.html)
- [Java SE 25 API — java.util.concurrent.atomic](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/atomic/package-summary.html)
- [Java SE 25 API — LongAdder](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/atomic/LongAdder.html)
- [Java SE 25 API — Lock](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/locks/Lock.html)
- [Oracle, Java SE Support Roadmap (LTS 지정)](https://www.oracle.com/java/technologies/java-se-support-roadmap.html)
- [JEP 491: Synchronize Virtual Threads without Pinning](https://openjdk.org/jeps/491)
- [JEP 374: Deprecate and Disable Biased Locking](https://openjdk.org/jeps/374)
- [JEP 401: Value Objects (Preview)](https://openjdk.org/jeps/401)
- daily/day43-immutability.md — 불변이 동시성 문제의 절반을 없애는 이유
- daily/day80-bean-scope-state.md — 싱글톤 빈 필드가 공유 변수가 되는 지점
- daily/day85-thread-pool-sizing.md — 공유 변수를 동시에 만지는 스레드가 몇 개인가
