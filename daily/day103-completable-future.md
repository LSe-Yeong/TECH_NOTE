# 예외가 조용히 삼켜지는 이유 — `CompletableFuture`는 아무에게도 알리지 않습니다

> 이 문서가 답할 질문: **`CompletableFuture` 체인 안에서 던진 예외는 왜 로그 한 줄 남기지 않고 사라지며, 무엇을 어디에 붙여야 잡히는가?**
>
> 분류: 문제해결형(증상 → 원인 → 해법). 여러 출처가 공통으로 보고하는 증상은 "분명히 터졌는데 로그가 없다"인데, 원인으로 가장 많이 지목되는 "핸들러를 안 붙였다"는 절반만 맞습니다. 붙였는데도 안 불리는 경우가 실무에서 더 자주 나오기 때문에, **어떤 경로로 예외가 핸들러를 비껴가는가**를 축으로 조사했습니다.
>
> 기준: Temurin JDK 25.0.5.1+2 / Linux x64. 본문의 모든 출력은 직접 실행해 재현했고, OpenJDK 25의 `CompletableFuture` 소스를 근거로 설명합니다.

## 1. 증상 — 프로세스는 멀쩡하고, 결과만 없습니다

```java
Thread.setDefaultUncaughtExceptionHandler((t, e) -> System.out.println("[UEH] " + e));

System.out.println("시작");
loadOrder("ORD-1001")                                  // 안에서 IllegalStateException
    .thenApply(order -> order.amount() * 2)
    .thenAccept(amount -> System.out.println("정산 금액: " + amount));

Thread.sleep(500);
System.out.println("종료 — 이 사이에 출력된 게 있습니까?");
```

```
시작
종료 — 이 사이에 출력된 게 있습니까?
exit=0
```

스택트레이스도, 기본 `UncaughtExceptionHandler`도, 0이 아닌 종료 코드도 없습니다. `thenAccept`만 실행되지 않았습니다. 정산 금액이 안 찍힌 걸 누가 보기 전까지 **이 코드는 성공한 것과 구별되지 않습니다.**

> 동기 코드였다면 예외는 스택을 타고 올라가 어디선가 터지거나, 최소한 스레드 종료 시 `UncaughtExceptionHandler`를 거칩니다. 비동기로 바꾸는 순간 이 마지막 안전망이 사라집니다. `@Async`로 메서드 하나 감싸고 반환 타입을 `CompletableFuture`로 바꾼 뒤부터 장애 원인을 못 찾게 되는 게 이 때문입니다.

---

## 2. 원인 ① — 예외가 "던져지지" 않고 "값으로 저장"됩니다

`supplyAsync`에 넘긴 람다가 예외를 던지면, 그 예외는 스레드 밖으로 전파되지 않습니다. 프레임워크가 잡아서 **future의 결과 필드에 집어넣습니다.** OpenJDK 25 소스에서 실패는 `AltResult`라는 작은 래퍼로 표현됩니다.

```java
// OpenJDK 25, CompletableFuture.java
static AltResult encodeThrowable(Throwable x) {
    return new AltResult((x instanceof CompletionException) ? x :
            wrapInCompletionException(x));
}
```

즉 예외는 성공 결과와 **같은 자리에 들어가는 또 하나의 값**입니다. 값이므로 누군가 꺼내 보기 전에는 아무 일도 일어나지 않습니다. 그래서 세 가지가 동시에 성립합니다.

1. 작업 스레드는 정상 종료한 것으로 취급됩니다 → `UncaughtExceptionHandler`가 안 불립니다.
2. 뒤에 붙은 `thenApply`·`thenAccept`는 **실행되지 않고 실패만 그대로 복사**받습니다. 그래서 중간 스테이지에 `try/catch`를 넣어도 소용없습니다.
3. 아무도 `join()`·`get()`·예외 핸들러로 꺼내지 않으면 그 값은 future와 함께 GC 대상이 됩니다.

`Future`를 쓰던 시절의 "`get()` 할 때 `ExecutionException`으로 받는다"와 구조는 같습니다. 달라진 건 **`get()`을 부르지 않는 게 정상인 코드 스타일로 바뀌었다**는 점뿐입니다.

---

## 3. 원인 ② — 핸들러는 붙였는데 체인이 끊어져 있습니다

이쪽이 더 자주 봅니다. 체인 안에서 또 다른 비동기 호출을 하면서 반환값을 버리는 경우입니다.

```java
// ❌ sendReceipt가 만든 future를 아무도 들고 있지 않습니다
CompletableFuture<Void> chain = CompletableFuture.supplyAsync(() -> "ORD-1001")
    .thenAccept(id -> sendReceipt(id))              // 반환값 버림
    .exceptionally(ex -> { log.error("실패", ex); return null; });
```

```
chain.state() = SUCCESS   ← 영수증 발송은 실패했는데 체인은 성공
```

`thenAccept`의 역할은 "값을 소비하는 것"까지입니다. 람다가 돌려준 future는 람다 입장에서 그냥 버려지는 반환값이고, 그 안의 실패는 바깥 체인과 연결되지 않습니다. `chain`은 "영수증 발송을 **시작하는 데** 성공했다"는 뜻이 됩니다.

```java
// ✔️ thenCompose로 이어 붙여야 바깥 핸들러가 받습니다
CompletableFuture.supplyAsync(() -> "ORD-1002")
    .thenCompose(this::sendReceipt)
    .exceptionally(ex -> { log.error("실패", ex); return null; });
```

```
② 바깥 핸들러 호출됨: 영수증 발송 실패: ORD-1002
```

**`CompletableFuture`를 반환하는 메서드를 `thenApply`/`thenAccept` 안에서 호출하고 있다면 거의 항상 버그입니다.** `thenApply`로 호출하면 타입이 `CompletableFuture<CompletableFuture<T>>`가 되어 그나마 눈에 띄지만, `thenAccept`는 조용히 통과합니다.

Spring의 `@Async`도 같은 규칙을 따릅니다. 반환 타입이 `void`면 예외가 `AsyncUncaughtExceptionHandler`로 가지만, `CompletableFuture`를 반환하는 순간 그 경로는 끊기고 **호출자가 future에서 꺼내야 합니다**([Spring Framework 7.0 Javadoc](https://docs.spring.io/spring-framework/docs/7.0.1/javadoc-api/org/springframework/aop/interceptor/AsyncUncaughtExceptionHandler.html)).

---

## 4. 핸들러 셋은 각각 다른 일을 합니다

| 메서드 | 실패했을 때 | 성공했을 때 | 결과를 바꾸나 |
|---|---|---|---|
| `exceptionally(fn)` | 호출됨 | 건너뜀 | 예 (대체값으로 복구) |
| `handle(fn)` | 호출됨 | 호출됨 | 예 (양쪽 다 변환) |
| `whenComplete(action)` | 호출됨 | 호출됨 | **아니오** |

`whenComplete`의 명세는 "같은 결과 또는 예외를 가진 새 단계를 반환한다"입니다([Java SE 25 Javadoc](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/CompletionStage.html)). 복구용이 아니라 **관측용**입니다.

```java
String r = fail("재고 조회 실패")
    .whenComplete((v, ex) -> { if (ex != null) log.error("조회 실패", ex); })
    .join();
```

```
① 로깅: java.lang.IllegalStateException: 재고 조회 실패
① 결과 = 예외 그대로 전파: CompletionException
```

로그는 남고 예외도 그대로 갑니다. 이게 정상 동작입니다. 로그만 보고 "처리했다"고 판단하면 안 됩니다.

### 래핑 규칙이 일정하지 않습니다

핸들러가 받는 `Throwable`이 원본인지 `CompletionException`으로 한 겹 싸인 것인지는 **실패가 어떻게 만들어졌느냐**에 따라 달라집니다.

| 실패를 만든 방식 | 직접 붙인 `exceptionally`가 받는 것 |
|---|---|
| `supplyAsync` 람다가 throw | `CompletionException` → `getCause()`가 원본 |
| `completeExceptionally(ex)` | **`ex` 그 자체** (래핑 없음) |
| `completeExceptionally` 후 한 단계 거침 | `CompletionException` |

```
① CompletionException / cause=java.lang.IllegalStateException: A
② IllegalStateException / cause=null
③ CompletionException / cause=java.lang.IllegalStateException: C
```

`completeExceptionally`는 소스에서 `new AltResult(ex)`를 그대로 넣고 래핑 단계를 거치지 않기 때문입니다. 그래서 핸들러 안의 `if (ex instanceof TimeoutException)` 같은 분기는 **같은 코드가 실패 경로에 따라 다르게 동작합니다.** 원본을 보려면 항상 벗겨내야 합니다.

```java
static Throwable unwrap(Throwable ex) {
    return (ex instanceof CompletionException && ex.getCause() != null) ? ex.getCause() : ex;
}
```

`join()`은 `CompletionException`, `get()`은 `ExecutionException`을 던집니다(둘 다 cause는 원본). 같은 실패를 꺼내는 방법에 따라 잡아야 할 타입이 달라집니다.

---

## 5. 함정

### 5-1. 로깅하다 터진 예외는 suppressed로 숨습니다

- **증상**: `whenComplete` 안의 로깅 코드가 NPE를 내는데, 로그에는 원래 예외만 보입니다.
- **원인**: `uniWhenComplete`는 스테이지가 이미 실패한 상태라면 액션이 던진 예외를 `x.addSuppressed(ex)`로 붙입니다. 그것도 `CompletionException` 래퍼 쪽에 붙습니다.

```
밖 = CompletionException: java.lang.IllegalStateException: 원래 예외
cause = java.lang.IllegalStateException: 원래 예외
suppressed = [java.lang.RuntimeException: 로깅 중 터짐]
```

- **해법**: `log.error(msg, ex.getCause())`처럼 cause만 찍는 코드는 suppressed를 놓칩니다. 래퍼를 통째로 넘기거나 `getSuppressed()`를 함께 출력합니다.

⚠️ 반대로 **스테이지가 성공했는데** 액션이 터지면 suppressed가 아니라 결과를 **대체**합니다. 멀쩡히 성공한 응답이 로깅 코드 때문에 실패로 바뀝니다.

```
③ 성공 결과가 사라짐 → 로깅 중 터짐
```

### 5-2. `handle` 뒤의 `exceptionally`는 죽은 코드입니다

- **증상**: 안전망으로 맨 끝에 붙인 `exceptionally`가 한 번도 안 불립니다.
- **원인**: `handle`이 이미 실패를 정상값으로 바꿨습니다. 뒤 스테이지 입장에서 그 체인은 성공입니다.

```
④ 결과 = fallback          ← exceptionally는 출력 없음
```

- **해법**: `handle`은 체인의 **끝**에 둡니다. 중간에서 쓸 거면 그 뒤로도 실패할 수 있는 스테이지가 있을 때만 의미가 있습니다.

### 5-3. `exceptionally` 위치가 원인을 바꿔칩니다

- **증상**: 로그에 `ArithmeticException: / by zero`가 찍히는데, 실제 장애는 쿠폰 서버 다운이었습니다.
- **원인**: 중간의 `exceptionally`가 실패를 기본값으로 복구했고, 그 기본값이 뒤 스테이지에서 새 예외를 만들었습니다. 원래 예외는 그 자리에서 소비돼 흔적이 없습니다.

```java
// ❌ 쿠폰 조회 실패 → 할인 0 → 0으로 나누기
.exceptionally(ex -> new Coupon("NONE", 0))
.thenApply(c -> 10000 / c.discount())
```

```
② 원인이 바뀌어 보고됨 → java.lang.ArithmeticException: / by zero
```

- **해법**: 복구하는 `exceptionally`는 **무엇을 복구하는지 로그를 남기고** 넘깁니다. 그리고 체인 맨 끝에 관측용 `whenComplete` + 최종 `exceptionally`를 따로 둡니다.

### 5-4. `allOf`는 예외 하나만 올리고 성공분까지 버립니다

- **증상**: 세 개를 병렬 호출했는데 실패 원인이 하나만 보이고, 성공한 결과도 못 씁니다.
- **원인**: 명세상 `allOf`는 "**어느 하나**의 예외를 cause로 하는 `CompletionException`"으로 실패합니다. 어느 것인지는 정하지 않습니다. 그리고 `allOf(...).thenApply(v -> ...join()...)` 패턴은 실패가 하나라도 있으면 `thenApply` 자체가 실행되지 않습니다.

```
① allOf가 올려준 예외 = 재고 실패      (쿠폰 실패는 사라짐)
③ 성공한 '배송비'까지 함께 잃음 → 재고 실패
```

- **해법**: `allOf`에 넣기 **전에** 각 future를 `handle`로 중화해서 실패를 값으로 바꿉니다.

```java
// ✔️ 실패를 값으로 바꾼 뒤 모으면 전부 살아 있습니다
List<CompletableFuture<String>> safe = futures.stream()
    .map(f -> f.handle((v, ex) -> ex != null ? "실패(" + unwrap(ex).getMessage() + ")" : v))
    .toList();
```

```
④ [실패(재고 실패), 실패(쿠폰 실패), 배송비 성공]
```

개별 future는 `allOf`가 실패해도 각자 상태를 그대로 갖고 있으니, 진단할 때는 `f.state()`로 하나씩 보면 됩니다.

### 5-5. 스레드풀 거부는 future가 아니라 호출 스레드로 튑니다

- **증상**: 큐가 찬 순간 `exceptionally`를 거치지 않고 컨트롤러에서 바로 500이 납니다.
- **원인**: `supplyAsync(supplier, executor)`는 **제출 시점에** executor를 호출합니다. `AbortPolicy`면 `RejectedExecutionException`이 호출 스레드에서 동기적으로 throw되고, future는 만들어지지도 않습니다.

```
3번 → 호출 스레드(main)에서 RejectedExecutionException 가 바로 throw — exceptionally 못 받음
② 핸들러가 받음: RejectedExecutionException   ← 체인 중간의 thenApplyAsync는 future로 들어감
```

- **해법**: 첫 제출은 `try/catch`로 감싸거나 `CompletableFuture.completedFuture(seed).thenApplyAsync(fn, executor)`로 시작해 거부까지 체인 안으로 넣습니다. 풀 크기 자체는 daily/day85-thread-pool-sizing.md 쪽 문제입니다.

### 5-6. `orTimeout`은 원본을 실패시키고, 작업은 계속 돕니다

- **증상**: 타임아웃이 떴는데 DB 커넥션은 안 돌아오고, 같은 future를 쓰는 다른 코드도 같이 실패합니다.
- **원인**: `orTimeout`의 Javadoc 반환값은 `@return this CompletableFuture`입니다. 새 단계를 만드는 게 아니라 **원본을 실패시킵니다.** 그리고 `cancel`의 `mayInterruptIfRunning`은 "이 구현에서 아무 효과가 없다"고 명시돼 있어, 돌고 있는 공급자를 멈출 방법이 없습니다.

```
① java.util.concurrent.TimeoutException
① 타임아웃 직후 원본 state = FAILED
② cancel(true) 반환 = false, state = FAILED
③ 공급자가 끝까지 돌았는가 = true     ← 1.5초짜리 작업은 그대로 완주
```

- **해법**: 원본을 공유해야 하면 `copy()`에 `orTimeout`을 겁니다. 복사본만 실패하고 원본은 계속 진행합니다.

```java
CompletableFuture<String> timed = origin.copy().orTimeout(200, TimeUnit.MILLISECONDS);
```

```
copy 타임아웃 = TimeoutException
원본 state = RUNNING
원본 결과 = 원본 완료
```

  다만 이것도 "기다리기를 포기하는 것"이지 중단이 아닙니다. 실제 중단은 `CompletableFuture`가 아니라 하위 클라이언트의 소켓 타임아웃·`HttpClient` 타임아웃으로 걸어야 합니다.

---

## 6. 해법 정리

1. **모든 체인의 끝을 확인합니다.** `exceptionally`·`handle`·`whenComplete` 중 하나도 없이 끝나는 체인은 예외를 버립니다.
2. **체인이 끊긴 곳을 찾습니다.** 람다 안에서 `CompletableFuture`를 반환하는 메서드를 호출하면 `thenCompose`로 바꿉니다.
3. **관측과 복구를 분리합니다.** 로깅은 `whenComplete`, 대체값은 `exceptionally`, 둘 다면 `handle`. `whenComplete`로 복구하려 들지 않습니다.
4. **원본 예외를 벗겨서 비교합니다.** `instanceof` 분기 앞에 `unwrap`을 넣습니다.
5. **병렬 호출은 모으기 전에 중화합니다.** `allOf` 앞에서 `handle`.
6. **최종 안전망을 하나 둡니다.** 체인 끝에 `whenComplete` 로깅 + `exceptionally` 기본값을 붙이면 적어도 사라지지는 않습니다.

```java
Integer total = couponFuture
    .exceptionally(ex -> { log.warn("쿠폰 조회 실패, 할인 없이 진행", ex); return Coupon.none(); })
    .thenApply(this::calculate)
    .whenComplete((v, ex) -> { if (ex != null) log.error("정산 체인 실패", ex); })
    .exceptionally(ex -> 0)
    .join();
```

```
③ 최종 안전망 로깅: java.util.concurrent.CompletionException: java.lang.ArithmeticException: / by zero
③ 결과 = 0
```

---

## 7. 이미 사라진 뒤에 진단하기

future 참조만 쥐고 있으면 Java 19에서 들어온 `Future.State`로 꺼낼 수 있습니다. `exceptionNow()`는 `CompletionException`을 벗긴 원본을 돌려줍니다.

```java
System.out.println(f.state());          // FAILED
System.out.println(f.exceptionNow());   // java.lang.IllegalStateException: 배송 조회 실패
System.out.println(f);                  // [Completed exceptionally: ...CompletionException]
System.out.println(f.getNumberOfDependents());
```

```
pending deps = 2, java.util.concurrent.CompletableFuture@15db9742[Not completed, 2 dependents]
```

`getNumberOfDependents()`가 0이 아닌 채로 오래 남아 있는 future는 **아무도 완료시키지 않은 체인**입니다. 힙덤프에서 `CompletableFuture` 인스턴스가 쌓여 있다면 여기를 봅니다.

Javadoc은 이 값을 "완료를 기다리는 `CompletableFuture`의 **추정** 개수"이며 "동기화 제어가 아니라 시스템 상태 모니터링 용도"라고 못 박습니다. 분기 조건으로 쓰면 안 됩니다.

<!-- TODO: 확인 필요 — 완료된 future에서 이 값이 0으로 떨어지는 시점은 명세에 없습니다. 위 실행에서는 완료 직후 0이었지만, 이 타이밍을 전제로 한 진단 자동화는 쓰고 있는 JDK에서 재확인이 필요합니다. -->

---

## 8. 참고자료

- [Java SE 25 — `CompletableFuture`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/CompletableFuture.html) / [`CompletionStage`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/CompletionStage.html)
- [OpenJDK 25 — `CompletableFuture.java`](https://github.com/openjdk/jdk/blob/jdk-25-ga/src/java.base/share/classes/java/util/concurrent/CompletableFuture.java) — `encodeThrowable`, `uniWhenComplete`
- [Spring Framework — `AsyncUncaughtExceptionHandler`](https://docs.spring.io/spring-framework/docs/7.0.1/javadoc-api/org/springframework/aop/interceptor/AsyncUncaughtExceptionHandler.html)
- 관련 챕터: daily/day85-thread-pool-sizing.md, daily/day91-synchronized-volatile-atomic.md
