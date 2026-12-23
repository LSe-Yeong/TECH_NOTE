# 요청 하나가 지나는 길 — `doDispatch`가 정하는 호출 계약

> 이 문서가 답할 질문: **`DispatcherServlet`이 요청 하나를 처리할 때 정확히 무엇을 어떤 순서로 부르고, 그 순서 때문에 내가 등록한 인터셉터와 예외 처리는 언제 조용히 건너뛰어지는가?**
>
> 기준 버전: Spring Boot 4.2.0 / Spring Framework 7.1.0. 6.x와 동작이 갈리는 지점은 본문에 표시했습니다. 요청이 톰캣에서 `DispatcherServlet`까지 오는 바깥쪽 경로는 `day02-spring-request-flow.md`에서 다뤘고, 이 문서는 그 안쪽만 봅니다.

## 1. 핵심 개념

`DispatcherServlet`의 실제 알고리즘은 `doDispatch()` 메서드 하나입니다. 60줄 남짓이고, 분기도 몇 개 없습니다. 그런데 이 메서드는 "요청을 처리한다"보다 훨씬 구체적인 것을 정의합니다 — **어떤 콜백이, 어떤 조건에서, 몇 번 불리는지에 대한 계약**입니다.

문제는 이 계약이 "전부 다 불린다"가 아니라는 점입니다. `doDispatch`에는 본문 중간에서 빠져나가는 `return`이 세 개 있고, 그중 둘은 `postHandle`과 `afterCompletion`을 건너뜁니다.

> 이걸 모르면 인터셉터에 넣은 코드가 **어떤 요청에서는 돌고 어떤 요청에서는 안 도는** 상황을 만납니다. MDC를 `preHandle`에서 넣고 `postHandle`에서 지우는 흔한 패턴은 예외가 난 요청에서 MDC를 지우지 않고, 그 스레드가 다음 요청을 받으면 엉뚱한 요청에 남의 traceId가 찍힙니다. 테스트에서는 절대 안 보이고 운영에서만 보입니다.

## 2. 구조 — 빠져나가는 길이 네 개입니다

`doDispatch`의 전체 골격입니다. ([DispatcherServlet.java v7.1.0](https://github.com/spring-projects/spring-framework/blob/v7.1.0/spring-webmvc/src/main/java/org/springframework/web/servlet/DispatcherServlet.java))

```java
// 실제 소스의 구조만 추린 것입니다. 주석의 (A)~(D)가 네 개의 종료 경로입니다.
try {
    try {
        processedRequest = checkMultipart(request);          // 1. multipart면 래핑
        mappedHandler = getHandler(processedRequest);        // 2. 핸들러 + 인터셉터 목록 찾기
        if (mappedHandler == null) {
            noHandlerFound(processedRequest, response);      // (A) 핸들러 없음
            return;
        }
        if (!mappedHandler.applyPreHandle(processedRequest, response)) {
            return;                                          // (B) 인터셉터가 중단
        }
        HandlerAdapter ha = getHandlerAdapter(mappedHandler.getHandler());
        mv = ha.handle(processedRequest, response, mappedHandler.getHandler());  // 3. 컨트롤러 호출

        if (asyncManager.isConcurrentHandlingStarted()) {
            return;                                          // (C) 비동기 시작
        }
        applyDefaultViewName(processedRequest, mv);
        mappedHandler.applyPostHandle(processedRequest, response, mv);
    }
    catch (Exception ex) { dispatchException = ex; }         // 4. 예외를 삼켜서 변수에 담음
    processDispatchResult(..., mv, dispatchException);       // (D) 정상/예외 공통 종착점
}
```

여기서 읽어야 할 것은 순서가 아니라 **무엇이 어디에 없는가**입니다.

| 종료 경로 | `preHandle` | `postHandle` | `afterCompletion` |
|---|:---:|:---:|:---:|
| (A) 핸들러 없음 (404) | ❌ | ❌ | ❌ |
| (B) `preHandle`이 `false` | 중단 지점까지 | ❌ | 중단 지점까지 |
| (C) 비동기 시작 | ✅ | ❌ | ❌ (대신 `afterConcurrentHandlingStarted`) |
| (D) 정상 / 예외 | ✅ | 정상일 때만 | ✅ |

(D)의 `postHandle` 칸이 "정상일 때만"인 이유가 중요합니다. `applyPostHandle`은 `catch` 블록 **앞**에 있습니다. 컨트롤러가 예외를 던지면 그 줄까지 도달하지 못하고 바로 `catch`로 빠집니다.

### 2-1. 인터셉터 호출 순서는 비대칭입니다

`HandlerExecutionChain`이 인터셉터 목록을 관리합니다. ([HandlerExecutionChain.java](https://github.com/spring-projects/spring-framework/blob/v7.1.0/spring-webmvc/src/main/java/org/springframework/web/servlet/HandlerExecutionChain.java))

- `applyPreHandle` — 등록 순서대로(0 → n). 성공한 마지막 인덱스를 `interceptorIndex`에 기록합니다.
- `applyPostHandle` — 역순(n → 0).
- `triggerAfterCompletion` — `interceptorIndex`부터 역순으로 0까지. 즉 **`preHandle`이 성공한 인터셉터에만** `afterCompletion`이 갑니다.

`triggerAfterCompletion`의 각 호출은 `try`/`catch`로 감싸여 있고, 안에서 `Throwable`이 나면 로그만 남기고 전파하지 않습니다. 정리 로직이 터져도 응답은 그대로 나갑니다 — 좋은 설계지만, **`afterCompletion`에서 던진 예외는 `@RestControllerAdvice`에 안 잡힌다**는 뜻이기도 합니다.

## 3. 흐름

### 3-1. 코드로 보는 구성

```java
@Component
public class RequestTraceInterceptor implements HandlerInterceptor {

    private static final Logger log = LoggerFactory.getLogger(RequestTraceInterceptor.class);

    @Override
    public boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler) {
        MDC.put("traceId", UUID.randomUUID().toString());
        request.setAttribute("startedAt", System.nanoTime());
        return true;
    }

    @Override
    public void postHandle(HttpServletRequest request, HttpServletResponse response,
                           Object handler, ModelAndView modelAndView) {
        log.info("postHandle 도달");
    }

    @Override
    public void afterCompletion(HttpServletRequest request, HttpServletResponse response,
                                Object handler, Exception ex) {
        long startedAt = (long) request.getAttribute("startedAt");
        log.info("완료 status={} elapsedMs={} ex={}",
                response.getStatus(), (System.nanoTime() - startedAt) / 1_000_000, ex);
        MDC.clear();
    }
}
```

```java
@Configuration
public class WebMvcConfig implements WebMvcConfigurer {

    private final RequestTraceInterceptor requestTraceInterceptor;

    public WebMvcConfig(RequestTraceInterceptor requestTraceInterceptor) {
        this.requestTraceInterceptor = requestTraceInterceptor;
    }

    @Override
    public void addInterceptors(InterceptorRegistry registry) {
        registry.addInterceptor(requestTraceInterceptor).addPathPatterns("/api/**");
    }
}
```

### 3-2. 실행 흐름 — 정상 요청

`GET /api/orders/1001`이 성공하는 경우입니다.

1. `FrameworkServlet.processRequest` — `RequestContextHolder`·`LocaleContextHolder`에 현재 요청을 바인딩합니다.
2. `doService` — `WEB_APPLICATION_CONTEXT_ATTRIBUTE`, `LOCALE_RESOLVER_ATTRIBUTE`, `INPUT_FLASH_MAP_ATTRIBUTE` 등을 request 속성으로 심습니다.
3. `doDispatch` → `getHandler` — `RequestMappingHandlerMapping`이 `OrderController#findOne` + 인터셉터 목록을 담은 `HandlerExecutionChain`을 반환합니다.
4. `preHandle` → 컨트롤러 호출 → `postHandle` → `processDispatchResult`
5. `processDispatchResult` — `@ResponseBody`라 `ModelAndView`가 `null`이므로 렌더링 없이 `triggerAfterCompletion`으로 갑니다.
6. `processRequest`의 `finally` — 컨텍스트 홀더를 원복합니다.

`@RestController`에서 `ModelAndView`가 `null`인 이유는, 응답 본문을 이미 `RequestResponseBodyMethodProcessor`가 `HandlerAdapter` 안에서 써버렸기 때문입니다. 레퍼런스 문서도 "애너테이션 컨트롤러는 `HandlerAdapter` 안에서 응답이 렌더링될 수 있다"고 적습니다. ([Processing](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-servlet/sequence.html))

### 3-3. 실행 흐름 — 컨트롤러가 예외를 던질 때

1. `preHandle` ✅
2. 컨트롤러가 `OrderNotFoundException`을 던집니다.
3. `catch (Exception ex) { dispatchException = ex; }` — **`postHandle`은 건너뜁니다.**
4. `processDispatchResult`가 `processHandlerException`을 부르고, `ExceptionHandlerExceptionResolver`가 `@ExceptionHandler`를 찾아 실행합니다.
5. 리졸버가 처리에 성공하면 `triggerAfterCompletion(request, response, null)` — **`ex` 인자가 `null`입니다.**

4번과 5번이 한 세트입니다. 예외가 리졸버에서 해결된 순간 `doDispatch` 입장에서 그 요청은 더 이상 실패가 아닙니다. 그래서 `afterCompletion(.., Exception ex)`로 에러율을 집계하면 `@ExceptionHandler`가 처리한 예외는 전부 성공으로 셉니다. 에러 판정은 `ex`가 아니라 `response.getStatus()`로 해야 합니다.

## 4. 한 요청이 `doDispatch`를 여러 번 지납니다

여기가 실무에서 제일 많이 깨지는 부분입니다. HTTP 요청 하나와 `doDispatch` 호출 횟수는 1:1이 아닙니다.

| `DispatcherType` | 언제 | `doDispatch` 재진입 |
|---|---|---|
| `REQUEST` | 최초 진입 | 1회 |
| `ASYNC` | `Callable`/`DeferredResult` 결과가 준비됨 | +1회 |
| `ERROR` | 컨테이너가 에러 페이지(`/error`)로 디스패치 | +1회 |
| `FORWARD` / `INCLUDE` | 서버사이드 포워드 | +1회 |

비동기 경로를 보겠습니다. 컨트롤러가 `DeferredResult`를 반환하면 `ha.handle(...)` 직후 `asyncManager.isConcurrentHandlingStarted()`가 `true`가 되어 (C)로 빠집니다. 레퍼런스 문서 표현으로는 "서블릿과 필터가 빠져나가지만 응답은 열린 채로 남습니다". 이때 `finally` 블록이 `postHandle`/`afterCompletion` 대신 `applyAfterConcurrentHandlingStarted`를 부릅니다 — 그런데 이건 `AsyncHandlerInterceptor`를 구현한 인터셉터에만 갑니다. 평범한 `HandlerInterceptor`는 **아무 콜백도 못 받습니다.** ([Asynchronous Requests](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-ann-async.html))

나중에 `setResult`가 불리면 컨테이너가 `ASYNC` 디스패치를 일으키고, `doDispatch`가 처음부터 다시 돕니다. 핸들러 매핑도 다시 하고, `preHandle`도 **다시** 부릅니다. 레퍼런스 문서는 이걸 "컨트롤러가 다시 매핑되지만, 호출하는 대신 `DeferredResult` 값을 사용한다"고 설명합니다.

정리하면 비동기 요청 한 개에서 인터셉터 콜백은 이렇게 나옵니다.

```
[REQUEST] preHandle → (컨트롤러) → afterConcurrentHandlingStarted
                                     ※ AsyncHandlerInterceptor일 때만
[ASYNC]   preHandle → postHandle → afterCompletion
```

`preHandle`이 두 번입니다. 여기서 카운터를 올리면 비동기 엔드포인트만 호출 수가 두 배로 집계됩니다.

## 5. 예제 — 인터셉터로 응답 시간을 재는 코드

### 5-1. 계약을 모르고 쓴 코드 ❌

```java
@Override
public boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler) {
    MDC.put("traceId", UUID.randomUUID().toString());
    STARTED_AT.set(System.nanoTime());   // ThreadLocal<Long>
    return true;
}

@Override
public void postHandle(HttpServletRequest request, HttpServletResponse response,
                       Object handler, ModelAndView modelAndView) {
    // ❌ 1) 컨트롤러가 예외를 던지면 여기까지 안 옵니다 → ThreadLocal·MDC가 안 지워집니다
    // ❌ 2) 404 요청은 아예 이 인터셉터를 타지 않습니다
    meterRegistry.timer("api.latency").record(System.nanoTime() - STARTED_AT.get(), NANOSECONDS);
    STARTED_AT.remove();
    MDC.clear();
}
```

톰캣 워커 스레드는 재사용됩니다. 예외 한 번에 남은 `ThreadLocal`이 다음 요청까지 따라갑니다. 그리고 집계된 지연시간에는 **실패한 요청이 통째로 빠져 있습니다** — 보통 느린 쪽이 실패하는데, 그래프에는 빠른 요청만 남습니다.

### 5-2. 계약에 맞춘 코드 ✔️

```java
// private static final String STARTED_AT_ATTR = RequestTraceInterceptor.class.getName() + ".startedAt";

@Override
public boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler) {
    if (request.getDispatcherType() != DispatcherType.REQUEST) {
        return true;   // ASYNC·ERROR 재진입에서는 다시 시작하지 않습니다
    }
    MDC.put("traceId", UUID.randomUUID().toString());
    request.setAttribute(STARTED_AT_ATTR, System.nanoTime());   // ThreadLocal 대신 request 속성
    return true;
}

@Override
public void afterCompletion(HttpServletRequest request, HttpServletResponse response,
                            Object handler, Exception ex) {
    Object startedAt = request.getAttribute(STARTED_AT_ATTR);
    if (startedAt == null) {
        return;
    }
    meterRegistry.timer("api.latency", "status", String.valueOf(response.getStatus()))
            .record(System.nanoTime() - (long) startedAt, NANOSECONDS);
    MDC.clear();
}
```

바뀐 것은 세 가지입니다. 정리는 예외 여부와 무관하게 불리는 `afterCompletion`으로 옮겼고, 스레드가 갈릴 수 있으므로 상태를 `ThreadLocal`이 아니라 요청 객체에 담았고, 실패 여부는 `ex`가 아니라 `response.getStatus()`로 판정합니다.

## 6. 함정

### 함정 1 — 404 요청에는 인터셉터가 한 번도 안 돕니다

- **증상**: 접근 로그 인터셉터를 붙였는데 404 요청만 로그가 없습니다. 오타 난 URL로 들어오는 트래픽이 집계에서 통째로 빠집니다.
- **원인**: `getHandler`가 `null`을 반환하면 `noHandlerFound`로 직행합니다. 경로 (A)입니다. 인터셉터 목록 자체가 `HandlerExecutionChain`에 담겨 오는데, 체인이 없으니 부를 대상도 없습니다.
- **해법**: 인터셉터가 아니라 `Filter`에서 기록합니다. 필터는 `DispatcherServlet` 바깥이라 매핑 성공 여부와 무관하게 돕니다.

### 함정 2 — `@ExceptionHandler`가 처리한 예외가 성공으로 집계됩니다

- **증상**: `@RestControllerAdvice`가 400·500을 잘 내보내고 있는데, 인터셉터가 세는 에러율은 0%입니다.
- **원인**: `processDispatchResult`가 리졸버로 예외를 해결한 뒤 `triggerAfterCompletion(request, response, null)`을 부릅니다. 세 번째 인자가 하드코딩된 `null`입니다.
- **해법**: `afterCompletion`의 `ex`는 "리졸버가 처리하지 못한 예외"로만 읽습니다. 에러율은 `response.getStatus()`로 셉니다.

### 함정 3 — 404 응답 포맷이 Boot 6.x 업그레이드 후 달라집니다

- **증상**: 없는 URL을 부르면 `@ExceptionHandler(NoHandlerFoundException.class)`가 안 타거나, 반대로 안 타던 게 갑자기 탑니다.
- **원인**: `throwExceptionIfNoHandlerFound` 필드의 기본값이 Spring Framework 6.0까지 `false`였습니다. 6.1에서 기본값이 `true`가 되면서 동시에 `@Deprecated(since = "6.1", forRemoval = true)`가 붙었고, **7.0에서 필드와 setter가 제거**됐습니다. 7.1.0의 `noHandlerFound`는 조건 없이 `NoHandlerFoundException`을 던집니다.
- **해법**: 7.x에서는 설정할 것이 없습니다. 다만 정적 리소스 핸들러가 매핑돼 있으면 그쪽이 먼저 매칭돼 `NoResourceFoundException`이 나옵니다 — 둘 다 핸들러에 등록해 두는 편이 안전합니다. 6.x에 머물러 있다면 `spring.mvc.throw-exception-if-no-handler-found`로 명시하되, 7.x로 올라갈 때 제거 대상입니다.

### 함정 4 — 비동기 컨트롤러에서 traceId가 중간에 사라집니다

- **증상**: `DeferredResult`를 반환하는 엔드포인트에서, 컨트롤러 진입 로그에는 traceId가 찍히는데 결과를 채우는 스레드의 로그에는 비어 있습니다.
- **원인**: `FrameworkServlet.processRequest`의 `finally`는 비동기 여부와 무관하게 `resetContextHolders`를 부릅니다. 컨테이너 스레드가 풀려나는 순간 `RequestContextHolder`와 MDC는 그 스레드에서 사라집니다. `setResult`를 부르는 쪽은 애초에 다른 스레드라 복사본이 없습니다.
- **해법**: 비동기 작업을 제출하기 전에 `MDC.getCopyOfContextMap()`으로 떠서 작업 쪽에서 `MDC.setContextMap`으로 심습니다. 인터셉터로 해결하려면 `AsyncHandlerInterceptor`를 구현해야 (C) 경로에서 콜백을 받습니다.

### 함정 5 — `OncePerRequestFilter`가 에러 응답에서만 안 돕니다

- **증상**: 응답 헤더에 요청 ID를 넣는 필터를 만들었는데, 500 응답에만 헤더가 없습니다.
- **원인**: Spring Boot는 `OncePerRequestFilter`를 자동 등록할 때 `EnumSet.allOf(DispatcherType.class)`로 매핑합니다 — 즉 `ERROR` 디스패치에도 필터가 들어오기는 합니다. 그런데 `OncePerRequestFilter.shouldNotFilterErrorDispatch()`의 기본 반환값이 `true`라 그 자리에서 되돌아 나갑니다. ([AbstractFilterRegistrationBean](https://github.com/spring-projects/spring-boot/blob/v4.2.0/core/spring-boot/src/main/java/org/springframework/boot/web/servlet/AbstractFilterRegistrationBean.java), [OncePerRequestFilter javadoc](https://docs.spring.io/spring-framework/docs/7.0.3/javadoc-api/org/springframework/web/filter/OncePerRequestFilter.html))
- **해법**: `shouldNotFilterErrorDispatch()`를 `false`로 오버라이드합니다. 단 그러면 같은 요청에서 두 번 돌 수 있으므로, 헤더를 덮어쓰지 않고 이미 있으면 건너뛰도록 짜야 합니다. `shouldNotFilterAsyncDispatch()`도 기본값이 `true`로 같은 구조입니다.

### 함정 6 — multipart 임시 파일이 비동기 요청에서 일찍 지워졌습니다

- **증상**: 파일 업로드를 받아 비동기로 처리하는 엔드포인트에서, 작업 스레드가 `MultipartFile`을 읽으려 할 때 임시 파일이 없습니다.
- **원인**: `doDispatch`의 `finally`가 `cleanupMultipart`를 부르면 파싱된 임시 파일이 삭제됩니다. 비동기로 빠질 때는 이 정리를 미루려고 `asyncManager.setMultipartRequestParsed(true)`로 플래그만 넘기고 `ASYNC` 디스패치 끝에서 정리합니다 — 즉 **프레임워크가 보장하는 수명은 `ASYNC` 디스패치 종료까지**입니다. 거기서 더 살아야 하는 스레드에 `MultipartFile`을 그대로 넘기면 경합이 생깁니다.
- **해법**: 디스패치 경계를 넘길 때는 `MultipartFile` 참조가 아니라 바이트나 직접 관리하는 경로로 복사해서 넘깁니다.

## 7. 참고자료

- [DispatcherServlet — Spring Framework Reference](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-servlet.html)
- [Processing (요청 처리 순서)](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-servlet/sequence.html)
- [Asynchronous Requests](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-ann-async.html)
- [DispatcherServlet.java v7.1.0 (소스)](https://github.com/spring-projects/spring-framework/blob/v7.1.0/spring-webmvc/src/main/java/org/springframework/web/servlet/DispatcherServlet.java)
- [HandlerExecutionChain.java v7.1.0 (소스)](https://github.com/spring-projects/spring-framework/blob/v7.1.0/spring-webmvc/src/main/java/org/springframework/web/servlet/HandlerExecutionChain.java)
- [Spring Boot 4.2 Release Notes](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.2-Release-Notes)
- 관련 챕터: `day02-spring-request-flow.md`, `day68-exception-handling.md`
