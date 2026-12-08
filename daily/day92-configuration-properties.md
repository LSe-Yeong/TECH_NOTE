# `@Value`로 꺼낼까, 객체로 받을까 — 타입 안전한 설정이 대신 잡아주는 것

> 이 문서가 답할 질문: **설정 값을 `@Value`로 하나씩 꺼내는 것과 `@ConfigurationProperties`로 객체에 바인딩하는 것은 무엇이 다르고, 무엇을 기준으로 고르는가?**

기준 버전: **Spring Boot 4.2** ([레퍼런스 문서](https://docs.spring.io/spring-boot/reference/features/external-config.html) 기준). 바인딩 엔진의 큰 틀은 `Binder`가 재작성된 2.0부터 같고, "파라미터 있는 생성자가 하나면 생성자 바인딩"이라는 규칙은 3.0부터 적용되므로 3.x에서도 그대로 읽을 수 있습니다. 유형은 **선택형**입니다 — 둘 다 동작하는 상황에서 무엇이 갈라지는지를 봅니다.

이 문서는 "어느 값이 이기는가"를 다루지 않습니다. 그건 `daily/day86-profile-config-order.md`에서 다뤘습니다. 여기서는 **이긴 그 값을 코드로 가져오는 방법**만 봅니다.

---

## 1. 핵심 개념 — 꺼내는 것과 바인딩하는 것

`@Value`는 **조회**입니다. 플레이스홀더 문자열 하나를 `Environment`에서 찾아 필드 하나에 꽂습니다. `@ConfigurationProperties`는 **바인딩**입니다. 접두어 아래의 키 전체를 객체 그래프에 매핑합니다.

> 결제 게이트웨이 타임아웃을 설정으로 뺐습니다. `@Value("${payment.gateway.read-timeout:10}")`로 받아 `int`에 담습니다. 로컬에서 잘 돕니다. 운영 배포 후 애플리케이션은 멀쩡히 떴는데 결제만 간헐적으로 실패합니다. 누군가 `application-prod.yml`에 `read-timeoutt: 30`이라고 적었습니다 — `t`가 하나 더 붙었습니다.
>
> 기본값 `:10`이 붙어 있으니 기동은 성공합니다. 10초가 조용히 들어가고, 오타 난 키는 아무도 읽지 않는 줄로 남습니다. 에러도 경고도, 시작 로그에 흔적도 없습니다. **설정이 틀렸다는 사실을 알려주는 지점이 코드 어디에도 없습니다.**

그래서 이 주제의 실무 질문은 "자동완성이 되는가"가 아닙니다. **"틀린 설정을 언제 알게 되는가"** 입니다.

---

## 2. 차이는 기능 목록이 아니라 검증 시점입니다

공식 문서가 제시하는 비교는 세 줄짜리입니다.

| 기능 | `@ConfigurationProperties` | `@Value` |
|---|---|---|
| Relaxed binding | 지원 | 제한적 |
| 메타데이터(IDE) 지원 | 지원 | 없음 |
| SpEL 평가 | 안 됨 | 됨 |

이 표는 실무 판단의 절반만 줍니다. 나머지 절반은 "값이 잘못됐을 때 어떻게 되는가"입니다.

| 상황 | `@Value` | `@ConfigurationProperties` |
|---|---|---|
| 키가 없다 | 기본값 없으면 기동 실패, 있으면 **조용히 기본값** | 생성자 바인딩이면 `null`(원시형은 0), `@Validated` + `@NotNull`이면 기동 실패 |
| 타입이 안 맞는다 | 변환 실패 → 기동 실패 | 바인딩 실패 → 기동 실패 |
| 키 이름이 틀렸다 | 모릅니다 | **기본적으로 모릅니다** (`ignoreUnknownFields`가 `true`) |
| 값의 조합이 말이 안 된다 | 못 잡습니다 | 검증기로 한 곳에서 잡습니다 |
| 운영 중 현재 값 확인 | 방법 없음 | `/actuator/configprops` |

여기서 중요한 결론이 나옵니다. **`@Value`를 `@ConfigurationProperties`로 바꾸는 것만으로는 안전해지지 않습니다.** 타입 안전한 설정이 실제로 사는 것은 `@Validated`를 걸 자리와 `ignoreUnknownFields = false`를 걸 자리입니다. 그 자리를 비워두면 클래스 하나만 늘어나고 끝입니다.

---

## 3. 바인딩 방식은 두 가지이고, 등록 방법이 다릅니다

### 3-1. JavaBean 바인딩 (setter)

표준 자바빈 프로퍼티 디스크립터로 바인딩합니다. getter/setter가 필요하고, **정적 프로퍼티와 일반 필드는 바인딩 대상이 아닙니다.**

setter를 생략할 수 있는 경우가 두 가지 있습니다.

1. 가변 구현체로 미리 초기화된 `Map`·`Collection` (`new ArrayList<>()` 등) — 바인더가 그 인스턴스에 채웁니다.
2. 미리 초기화된 중첩 POJO — 다만 바인더가 직접 생성하게 하려면 setter가 필요합니다.

### 3-2. 생성자 바인딩

**파라미터 있는 생성자가 하나면** 생성자 바인딩이 선택됩니다. 애노테이션을 붙일 필요가 없습니다. 생성자가 여럿일 때만 `@ConstructorBinding`으로 지목합니다. 반대로 생성자 바인딩을 **거부**하려면 그 생성자에 `@Autowired`를 붙이거나 `private`으로 만듭니다.

record와 가장 잘 맞습니다. 생성자가 하나뿐이니 애노테이션이 아예 필요 없습니다.

| | JavaBean 바인딩 | 생성자 바인딩 |
|---|---|---|
| 불변 | 아님 (setter 공개) | 맞음 |
| 등록 방법 | `@Component`도 가능 | `@EnableConfigurationProperties` 또는 `@ConfigurationPropertiesScan` **필수** |
| 기본값 표현 | 필드 초기화 | `@DefaultValue` |
| 값 없는 중첩 객체 | 초기화해뒀으면 그 인스턴스 | `null` (빈 `@DefaultValue`를 붙이면 인스턴스) |
| 다른 빈 주입 | 가능 (권장되지 않음) | 불가 |

생성자 바인딩은 **`-parameters` 컴파일 옵션**을 요구합니다. `spring-boot-starter-parent`를 쓰거나 Gradle 플러그인을 쓰면 자동으로 켜집니다. 직접 빌드를 구성했다면 이 옵션이 빠져 파라미터 이름을 못 읽는 경우가 생깁니다.

공식 문서의 권고가 하나 더 있습니다. **`@ConfigurationProperties`는 `Environment`만 다루고 다른 빈을 주입받지 않는 게 좋습니다.** 설정 객체에 서비스를 끌어오기 시작하면 바인딩 시점이 이른 탓에 초기화 순서 문제가 따라옵니다.

---

## 4. 코드로 보는 구성

```java
package com.example.order.payment;

import java.time.Duration;
import java.util.List;

import jakarta.validation.Valid;
import jakarta.validation.constraints.Max;
import jakarta.validation.constraints.Min;
import jakarta.validation.constraints.NotBlank;
import org.springframework.boot.context.properties.ConfigurationProperties;
import org.springframework.boot.context.properties.bind.DefaultValue;
import org.springframework.validation.annotation.Validated;

@Validated
@ConfigurationProperties(prefix = "payment.gateway", ignoreUnknownFields = false)
public record PaymentGatewayProperties(

        @NotBlank String baseUrl,

        @DefaultValue("3s") Duration connectTimeout,

        @DefaultValue("10s") Duration readTimeout,

        @Min(0) @Max(5) @DefaultValue("2") int maxRetries,

        @Valid @DefaultValue Retry retry) {

    public record Retry(@DefaultValue({"502", "503", "504"}) List<Integer> statuses) {
    }
}
```

`@Valid @DefaultValue Retry retry` 부분이 핵심입니다. 값이 없는 `@DefaultValue`는 "프로퍼티가 하나도 없어도 기본값으로 채운 인스턴스를 만들라"는 지시입니다. 이걸 빼면 `payment.gateway.retry.*`를 아무것도 안 적은 환경에서 `retry`가 `null`이 됩니다.

등록은 스캔으로 합니다.

```java
package com.example.order;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.boot.context.properties.ConfigurationPropertiesScan;

@SpringBootApplication
@ConfigurationPropertiesScan
public class OrderApplication {

    public static void main(String[] args) {
        SpringApplication.run(OrderApplication.class, args);
    }
}
```

```yaml
payment:
  gateway:
    base-url: "https://pg.example.com"
    read-timeout: 5s
    max-retries: 3
```

주입은 생성자로 받습니다.

```java
@Service
public class PaymentClient {

    private final PaymentGatewayProperties properties;

    public PaymentClient(PaymentGatewayProperties properties) {
        this.properties = properties;
    }

    public Duration readTimeout() {
        return this.properties.readTimeout();
    }
}
```

---

## 5. 실행 흐름

기동 시 순서는 이렇습니다.

1. `Environment`가 완성됩니다 — 모든 `PropertySource`가 쌓인 뒤입니다.
2. `ConfigurationPropertiesBindingPostProcessor`가 `@ConfigurationProperties` 빈을 가로챕니다.
3. `Binder`가 접두어(`payment.gateway`) 아래 키를 전부 모읍니다.
4. 이름을 정규형(canonical form, kebab-case)으로 바꿔 대상 프로퍼티와 느슨하게 맞춥니다.
5. `ConversionService`로 타입을 변환합니다 (`"5s"` → `Duration`).
6. 생성자를 호출하거나 setter를 호출합니다.
7. `@Validated`가 붙어 있으면 **바인딩이 끝난 객체를** 검증합니다.
8. 4~7 중 하나라도 실패하면 기동이 중단됩니다.

주목할 점은 **7번이 6번 뒤라는 것**입니다. 검증은 생성자 안에서 돌지 않습니다. 그래서 record 생성자에 직접 `if (maxRetries < 0) throw ...`를 쓰는 것과 `@Min(0)`을 쓰는 것은 실패 메시지의 품질이 완전히 다릅니다. 후자는 어느 키가 왜 틀렸는지 프로퍼티 경로까지 찍힙니다.

---

## 6. 검증 — 이 주제의 본론

제약 애노테이션은 `@Validated`가 없으면 **아무 일도 하지 않습니다.** 클래스에 `@NotBlank`가 50개 붙어 있어도 `@Validated`가 없으면 전부 장식입니다. 검증 구현체(Hibernate Validator 등)도 클래스패스에 있어야 합니다.

중첩 객체는 자동으로 검증 대상이 되지 않습니다. 검증을 아래로 내려보내려면 그 필드·컴포넌트에 `@Valid`를 붙여야 합니다.

필드 하나로 표현되지 않는 규칙 — "재시도를 켰으면 재시도 간격이 있어야 한다" 같은 조건 — 은 커스텀 `Validator`를 등록합니다. 빈 이름이 **`configurationPropertiesValidator`**로 고정되어 있고, **`static` 메서드로 선언해야** 합니다. 이 빈은 라이프사이클 아주 초반에 만들어지므로, 설정 클래스 인스턴스화를 피해야 하기 때문입니다.

```java
@Configuration
public class PaymentValidationConfig {

    @Bean
    public static Validator configurationPropertiesValidator() {
        return new PaymentGatewayPropertiesValidator();
    }
}
```

오타를 잡는 건 검증이 아니라 `ignoreUnknownFields = false`입니다. 접두어 아래에 바인딩할 곳이 없는 키가 있으면 기동이 실패합니다. 다만 대가가 있습니다 — 같은 접두어를 공유하는 다른 라이브러리나 운영 편의용 임시 키까지 전부 걸립니다. 그래서 **내가 소유한 접두어에만** 켜는 게 맞습니다.

---

## 7. 환경변수와 relaxed binding

컨테이너 환경에서는 설정이 환경변수로 들어옵니다. 변환 규칙은 세 단계입니다.

1. 점(`.`)을 밑줄(`_`)로 바꿉니다.
2. 하이픈(`-`)을 **지웁니다**.
3. 대문자로 올립니다.

`payment.gateway.read-timeout` → `PAYMENT_GATEWAY_READTIMEOUT`. 하이픈 자리에 밑줄을 넣는 게 아니라 **지운다**는 점이 자주 틀리는 부분입니다.

리스트는 인덱스를 밑줄로 감쌉니다. `my.service[0].other` → `MY_SERVICE_0_OTHER`.

`Map`에는 함정이 하나 있습니다. 환경변수 **이름은 소문자로 내려간 뒤** 바인딩됩니다. `MY_PROPS_VALUES_KEY=VALUE`를 주면 맵은 `{"key"="VALUE"}`가 됩니다 — 키만 소문자가 되고 값은 그대로입니다. 대문자 키를 기대하는 코드는 여기서 깨집니다.

그리고 `prefix` 값 자체는 **반드시 kebab-case**여야 합니다. `@ConfigurationProperties("paymentGateway")`는 바인딩이 안 되는 게 아니라 이름 규칙 위반으로 거부됩니다.

`@Value`를 계속 쓸 거라면 공식 권고는 **정규형(kebab-case)으로 적는 것**입니다. `@Value("${payment.gateway.read-timeout}")`은 `read-timeout`·`readTimeout`·`PAYMENT_GATEWAY_READTIMEOUT`을 다 집어내지만, `@Value("${payment.gateway.readTimeout}")`로 적으면 `read-timeout` 형태는 후보에서 빠집니다.

---

## 8. 나쁜 코드 → 좋은 코드

### 8-1. 흩어진 설정 ❌

```java
@Service
public class PaymentClient {

    @Value("${payment.gateway.base-url}")
    private String baseUrl;

    @Value("${payment.gateway.read-timeout:10}")
    private int readTimeoutSeconds;

    @Value("${payment.gateway.max-retries:2}")
    private int maxRetries;

    // 생성자에서 이 값들을 쓸 수 없습니다 — 필드 주입은 생성 후에 일어납니다
}
```

문제가 네 개 겹쳐 있습니다.

- 설정 전체를 보려면 클래스를 열어 애노테이션을 훑어야 합니다. 목록이 어디에도 없습니다.
- 기본값이 문자열 안에 숨어 있어 오타가 조용히 기본값으로 수렴합니다.
- `readTimeoutSeconds`가 초인지 밀리초인지 이름으로만 보증됩니다.
- 필드 주입이라 생성자에서 `RestClient`를 만들 수 없습니다.

### 8-2. 객체로 받은 설정 ✔️

```java
import org.springframework.http.client.SimpleClientHttpRequestFactory;
import org.springframework.stereotype.Service;
import org.springframework.web.client.RestClient;

@Service
public class PaymentClient {

    private final RestClient restClient;
    private final int maxRetries;

    public PaymentClient(PaymentGatewayProperties properties, RestClient.Builder builder) {
        this.maxRetries = properties.maxRetries();

        SimpleClientHttpRequestFactory factory = new SimpleClientHttpRequestFactory();
        factory.setConnectTimeout(properties.connectTimeout());
        factory.setReadTimeout(properties.readTimeout());

        this.restClient = builder
                .baseUrl(properties.baseUrl())
                .requestFactory(factory)
                .build();
    }
}
```

`setConnectTimeout(Duration)`·`setReadTimeout(Duration)` 오버로드는 Spring Framework 6.1부터 있습니다. 그 전 버전이면 밀리초 `int`를 받는 쪽만 있으므로 `properties.connectTimeout().toMillis()`로 넘깁니다.

`Duration`으로 받으니 단위 혼동이 사라지고, 생성자에서 값이 이미 검증된 상태로 들어옵니다. 설정 목록은 record 선언 하나가 전부입니다.

---

## 9. 메타데이터 — IDE 자동완성은 공짜가 아닙니다

`spring-boot-configuration-processor`를 빌드에 추가하면 컴파일 시점에 `spring-configuration-metadata.json`이 생성되고, IDE가 그걸로 자동완성과 문서를 보여줍니다. 안 넣으면 자동완성도 없습니다.

```groovy
dependencies {
    annotationProcessor "org.springframework.boot:spring-boot-configuration-processor"
}
```

알아둘 제약이 몇 가지 있습니다.

- 기본값은 **정적 리터럴**에서만 추출됩니다. 다른 클래스의 상수를 참조하면 인식되지 않습니다. 컬렉션 기본값은 자동 추출이 불가능해서 수동 메타데이터로 적어야 합니다.
- Lombok을 쓰면 **Lombok 프로세서가 먼저 돌아야** 합니다. 순서가 뒤집히면 프로퍼티가 누락됩니다.
- record는 필드 Javadoc이 없으므로 클래스 레벨 `@param` 태그로 설명을 씁니다.
- `@ConfigurationProperties`를 메타 애노테이션으로 감싼 커스텀 애노테이션은 지원되지 않습니다.

Spring Boot 4.0부터는 `@ConfigurationPropertiesSource`로 **다른 모듈에 있는 타입**의 메타데이터도 끌어올 수 있습니다. 공통 모듈에 설정 타입을 두는 멀티 모듈 구성에서 전에는 설명·기본값이 비어 보였던 문제가 여기서 풀립니다.

---

## 10. 운영 중 실제 값 확인

`/actuator/configprops`는 모든 `@ConfigurationProperties` 빈을 접두어·프로퍼티·**바인딩에 쓰인 입력의 출처(origin)**까지 보여줍니다. `daily/day86-profile-config-order.md`에서 다룬 "이 값은 어디서 왔는가"에 직접 답하는 엔드포인트입니다.

단, 값은 기본적으로 가려집니다. `management.endpoint.configprops.show-values`의 기본값이 **`never`** 입니다. 출처만 보고 싶으면 그대로 두고, 값까지 봐야 하면 `when-authorized`로 올리는 게 안전합니다 — `always`로 열면 설정에 섞인 자격 증명이 그대로 노출됩니다.

`@Value`로 꺼낸 값은 여기에 **안 나옵니다.** 이게 "운영 중 현재 설정을 확인할 수 있는가"에서 둘이 갈라지는 지점입니다.

---

## 11. 함정

### 1) `@Component` + 생성자 바인딩 → `java.lang.String` 빈을 찾습니다

- **증상**: `Parameter 0 of constructor in ...Properties required a bean of type 'java.lang.String' that could not be found.`
- **원인**: 생성자 바인딩은 `@EnableConfigurationProperties` 또는 `@ConfigurationPropertiesScan`으로 등록된 빈에만 적용됩니다. `@Component`·`@Bean`·`@Import`로 만들어진 빈은 일반 DI 경로를 타므로, 스프링이 `String` 파라미터를 의존성으로 해석합니다.
- **해법**: `@Component`를 떼고 `@ConfigurationPropertiesScan`에 맡깁니다. 꼭 `@Component`로 둬야 한다면 setter 기반 JavaBean 바인딩으로 바꿉니다.

### 2) Lombok이 만든 생성자가 바인딩 방식을 바꿉니다

- **증상**: 필드 초기화로 적어둔 기본값이 전부 무시되고 `null`·`0`이 됩니다. 어제까지 되던 게 Lombok 애노테이션 한 줄 추가 후 깨집니다.
- **원인**: `@AllArgsConstructor`·`@Value`(Lombok) 등이 파라미터 있는 생성자를 하나 만들면, 그게 "생성자 바인딩을 쓰라"는 신호로 해석됩니다. 생성자 바인딩에서는 필드 초기화가 기본값 역할을 하지 못합니다.
- **해법**: 공식 문서의 지침대로 **Lombok이 생성자를 만들지 않게** 합니다 (`@Getter`/`@Setter`만 쓰거나, `@NoArgsConstructor`를 함께 둡니다). 아니면 record로 옮기고 기본값을 `@DefaultValue`로 명시합니다.

### 3) `@Validated`가 없어서 제약이 전부 무음입니다

- **증상**: `@NotBlank`를 걸어둔 필수 설정이 비어 있는데 기동이 성공하고, 첫 요청에서 `NullPointerException`이 납니다.
- **원인**: 제약 처리는 `@Validated`가 트리거합니다. 중첩 객체는 추가로 `@Valid`가 필요합니다.
- **해법**: 설정 클래스에 `@Validated`를 붙이고, 중첩 컴포넌트에 `@Valid`를 붙입니다. 검증 구현체가 클래스패스에 있는지도 확인합니다.

### 4) 리스트는 병합되지 않습니다

- **증상**: `application.yml`에 항목 3개를 적고 `application-prod.yml`에서 첫 항목의 필드 하나만 바꿨는데, prod에서 **항목이 1개만** 남고 나머지 필드가 `null`이 됩니다.
- **원인**: 리스트는 우선순위가 가장 높은 소스가 **전체를 교체**합니다. 항목 단위·필드 단위 병합이 아닙니다. (`Map`은 반대로 키 단위 병합이 됩니다.)
- **해법**: 환경별로 리스트를 덮어쓸 거면 **전체를 다시 적습니다.** 부분 수정이 필요하면 리스트를 `Map`으로 바꾸는 쪽이 설계상 맞습니다.

### 5) `@DefaultValue`는 `Environment`에 없습니다

- **증상**: `@DefaultValue("10s") Duration readTimeout`을 선언해 뒀는데, 다른 설정에서 `${payment.gateway.read-timeout}`을 참조하면 플레이스홀더 해석 실패로 기동이 멈춥니다.
- **원인**: 설정 클래스의 기본값은 바인딩 결과일 뿐이고 `Environment`에 등록되지 않습니다. 공식 문서가 이 점을 명시합니다.
- **해법**: 플레이스홀더로 돌려써야 하는 값은 `application.yml`에 실제로 적습니다. 아니면 참조하는 쪽에 기본값을 다시 적습니다(`${...:10s}`).

### 6) 정적 필드와 일반 필드는 바인딩되지 않습니다

- **증상**: `public static int MAX_RETRIES;`나 getter/setter 없는 필드에 값이 안 들어옵니다. 에러는 없습니다.
- **원인**: JavaBean 바인딩은 표준 자바빈 프로퍼티만 봅니다. 정적 프로퍼티 바인딩은 지원되지 않습니다.
- **해법**: 인스턴스 프로퍼티로 선언하고 getter/setter를 두거나, 생성자 바인딩으로 전환합니다.

<!-- TODO: 확인 필요 — "Spring Boot 4부터 public 필드 바인딩이 제거됐다"는 서술이 커뮤니티 글 몇 곳에 보이지만, 4.0 릴리스 노트와 레퍼런스 문서에서 해당 변경을 찾지 못했습니다. 레퍼런스는 버전과 무관하게 "표준 자바빈 프로퍼티만 고려된다"고만 말합니다. 공식 출처 확인 전까지 본문에 넣지 않았습니다. -->

---

## 12. 그래서 무엇을 고르는가

**기본은 `@ConfigurationProperties`입니다.** 관련 키가 둘 이상 묶여 있거나, 필수 값이 있거나, 환경마다 달라지는 값이면 전부 여기에 해당합니다.

`@Value`가 여전히 맞는 경우는 좁습니다.

- **SpEL이 필요할 때.** `@ConfigurationProperties`는 SpEL을 평가하지 않습니다. `@Value("#{...}")`만 할 수 있는 일입니다.
- **다른 키와 묶이지 않는 단발성 값 하나.** 클래스를 하나 만드는 비용이 더 큽니다.

비용도 정직하게 적어둡니다.

- 클래스·레코드가 늘어납니다. 접두어 하나에 설정 하나면 보일러플레이트 쪽이 커집니다.
- 생성자 바인딩은 불변이라 **런타임 갱신이 안 됩니다.** 값을 바꿔 끼워야 한다면 setter 기반으로 두거나 별도 메커니즘이 필요합니다.
- 메타데이터는 빌드 설정(애노테이션 프로세서)을 추가로 요구합니다.
- 커스텀 `ConversionService`·검증기는 라이프사이클 초반에 생성되므로 의존성을 최소로 유지해야 합니다.

판단 기준은 하나로 줄여도 됩니다. **이 설정이 틀렸을 때 기동이 멈춰야 하는가.** 멈춰야 한다면 `@ConfigurationProperties` + `@Validated`이고, 그게 아니면 `@Value`로도 충분합니다.

---

## 13. 참고자료

- [Externalized Configuration — Spring Boot Reference](https://docs.spring.io/spring-boot/reference/features/external-config.html) — 바인딩 규칙, relaxed binding, 병합 규칙, 검증
- [Configuration Metadata Annotation Processor](https://docs.spring.io/spring-boot/specification/configuration-metadata/annotation-processor.html) — 메타데이터 생성과 제약
- [`@ConfigurationProperties` Javadoc](https://docs.spring.io/spring-boot/api/java/org/springframework/boot/context/properties/ConfigurationProperties.html) — `ignoreUnknownFields` 기본값 `true`
- [`@DefaultValue` Javadoc](https://docs.spring.io/spring-boot/api/java/org/springframework/boot/context/properties/bind/DefaultValue.html)
- [configprops 엔드포인트](https://docs.spring.io/spring-boot/api/rest/actuator/configprops.html) / [Common Application Properties](https://docs.spring.io/spring-boot/appendix/application-properties/index.html) — `show-values` 기본값 `never`
- [Spring Boot 4.0 Release Notes](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.0-Release-Notes) — 외부 모듈 타입의 설정 메타데이터
- `daily/day86-profile-config-order.md` — 같은 키가 여러 곳에 있을 때 어느 값이 이기는가
