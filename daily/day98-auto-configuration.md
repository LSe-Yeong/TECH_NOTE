# `DataSource`를 만든 적이 없는데 왜 떠 있나 — 자동 설정이 '알아서' 하는 범위와 그 경계

기준 버전: **Spring Boot 4.2** (2026-11-19 GA). 3.x와 달라지는 지점은 본문에 따로 표시합니다.

## 1. 핵심 개념

자동 설정(Auto-configuration)은 **조건이 붙은 `@Configuration` 클래스들의 목록**입니다. 그 이상도 이하도 아닙니다.

클래스패스에 HikariCP가 있고 `spring.datasource.url`이 있으면 `DataSource` 빈이 생깁니다. 내가 `DataSource` 빈을 직접 선언하면 그 빈은 안 생깁니다. 이 두 문장이 자동 설정의 전부입니다.

> 자동 설정이 주는 건 "기본값"이 아니라 **"내가 정의하지 않았을 때만 물러서는 기본값"** 입니다. 이 차이를 모르면 두 가지 방향으로 당합니다. 하나는 "분명히 빈을 만들었는데 내 설정이 안 먹는다", 다른 하나는 "아무것도 안 했는데 빈이 두 개라서 기동이 안 된다". 둘 다 원인은 같습니다 — **백오프(back-off)가 언제 일어나는지가 타이밍에 달려 있기 때문입니다.**

공식 문서는 이걸 이렇게 적습니다. "Auto-configuration is non-invasive. At any point, you can start to define your own configuration to replace specific parts of the auto-configuration." 비침습적이라는 말이 핵심인데, 비침습적이려면 **자동 설정이 내 코드보다 나중에 평가돼야 합니다.** 그 '나중에'를 어떻게 보장하는지가 이 문서의 주제입니다.

## 2. 구조

### 2-1. 후보 목록은 텍스트 파일 한 장

자동 설정 클래스는 컴포넌트 스캔으로 발견되지 않습니다. 각 jar의 다음 파일에 **한 줄에 하나씩 FQCN으로 적혀 있는 것만** 후보가 됩니다.

```
META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports
```

Spring Boot 2.7이 이 파일을 도입했고, 3.0에서 기존 `spring.factories`의 `EnableAutoConfiguration` 키 등록 방식은 제거됐습니다. `spring.factories`의 다른 키(`ApplicationContextInitializer` 등)는 그대로 살아 있습니다.

클래스 이름 변경에 대비한 `AutoConfiguration.replacements` 파일도 있습니다. 라이브러리가 자동 설정 클래스를 옮길 때, 사용자가 옛 이름으로 `exclude` 해둔 설정이 깨지지 않게 매핑해 줍니다.

```
com.acme.notification.autoconfigure.NotificationAutoConfiguration=\
  com.acme.notification.autoconfigure.core.NotificationAutoConfiguration
```

### 2-2. `@AutoConfiguration`은 `@Configuration`의 특수 케이스

`@AutoConfiguration`은 `@Configuration(proxyBeanMethods = false)`로 메타 애너테이션돼 있습니다. `proxyBeanMethods`는 **설정 가능한 속성이 아니라 고정값**입니다. 자동 설정 클래스 안에서 다른 `@Bean` 메서드를 직접 호출하면 CGLIB 프록시를 안 거치므로 매번 새 객체가 만들어집니다. 의존이 필요하면 메서드 파라미터로 받아야 합니다.

`before` / `after` / `beforeName` / `afterName` 속성은 각각 `@AutoConfigureBefore` / `@AutoConfigureAfter`의 별칭입니다.

### 2-3. 적용 순서 — `DeferredImportSelector`

`@SpringBootApplication` 안의 `@EnableAutoConfiguration`은 `AutoConfigurationImportSelector`를 import합니다. 이 클래스는 `ImportSelector`가 아니라 **`DeferredImportSelector`** 를 구현합니다. Spring Framework는 일반 `@Configuration` 클래스를 전부 처리한 **다음에** deferred selector를 돌립니다.

이게 "내 빈이 이긴다"의 전부입니다. 조건 애너테이션이 똑똑한 게 아니라, 평가 시점이 늦을 뿐입니다.

`getAutoConfigurationEntry()`가 실제로 하는 일을 순서대로 보면 이렇습니다.

1. `ImportCandidates.load()` — 모든 jar의 imports 파일을 읽어 후보 수집
2. 중복 제거
3. `exclude` / `excludeName` / `spring.autoconfigure.exclude` 수집 후 제외
4. `AutoConfigurationImportFilter` 적용 — 조건 평가 **전**에 떨어뜨릴 수 있는 것부터 떨어뜨림
5. `AutoConfigurationSorter`로 정렬
6. 정렬된 순서대로 `@Conditional` 평가 및 빈 정의 등록

4번의 필터는 `spring-boot-autoconfigure-processor`가 컴파일 시점에 만든 `META-INF/spring-autoconfigure-metadata.properties`를 봅니다. `@ConditionalOnClass` 같은 조건을 **클래스를 로딩하지 않고** 판정해서, 안 쓰는 기술의 자동 설정 수백 개를 기동 초반에 쳐냅니다.

### 2-4. 정렬은 3단계

`AutoConfigurationSorter`는 이 순서로 정렬합니다.

1. **클래스 이름 알파벳 순** — 기본 정렬. 아무 애너테이션도 없으면 여기서 끝납니다
2. `@AutoConfigureOrder` 값 순
3. `@AutoConfigureBefore` / `@AutoConfigureAfter` 관계를 위상 정렬

1번이 중요합니다. 순서 애너테이션을 안 붙이면 **파일에 적힌 순서가 아니라 클래스 이름순**으로 돕니다. 서로 `after`가 물리면 `AutoConfigure cycle detected between A and B` 로 기동이 멈춥니다.

그리고 이 정렬은 **빈 정의가 등록되는 순서**만 정합니다. 빈이 실제로 생성되는 순서는 의존 관계와 `@DependsOn`이 정합니다. 둘을 헷갈리면 "`@AutoConfigureAfter`를 붙였는데도 초기화 순서가 안 바뀐다"는 곳에서 막힙니다.

## 3. 흐름

### 3-1. 코드로 보는 구성

주문 알림 발송기를 자동 설정으로 제공한다고 해 봅니다.

```java
package com.acme.notification.autoconfigure;

import com.acme.notification.NotificationSender;
import com.acme.notification.SmtpNotificationSender;
import org.springframework.boot.autoconfigure.AutoConfiguration;
import org.springframework.boot.autoconfigure.condition.ConditionalOnClass;
import org.springframework.boot.autoconfigure.condition.ConditionalOnMissingBean;
import org.springframework.boot.autoconfigure.condition.ConditionalOnProperty;
import org.springframework.boot.context.properties.EnableConfigurationProperties;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@AutoConfiguration
@EnableConfigurationProperties(NotificationProperties.class)
@ConditionalOnProperty(prefix = "acme.notification", name = "enabled", matchIfMissing = true)
public class NotificationAutoConfiguration {

    @Configuration(proxyBeanMethods = false)
    @ConditionalOnClass(SmtpNotificationSender.class)
    static class SmtpSenderConfiguration {

        @Bean
        @ConditionalOnMissingBean(NotificationSender.class)
        NotificationSender notificationSender(NotificationProperties properties) {
            return new SmtpNotificationSender(properties.getHost(), properties.getTimeout());
        }
    }
}
```

등록 파일은 이 한 줄입니다.

```
com.acme.notification.autoconfigure.NotificationAutoConfiguration
```

### 3-2. 실행 흐름

사용자가 `NotificationSender` 빈을 직접 선언한 경우입니다.

```
컴포넌트 스캔 / 사용자 @Configuration 처리
  → notificationSender 빈 정의 등록됨 (사용자 것)
deferred selector 실행
  → imports 파일에서 NotificationAutoConfiguration 후보 수집
  → @ConditionalOnProperty 평가: acme.notification.enabled 없음 + matchIfMissing=true → 통과
  → @ConditionalOnClass 평가: SmtpNotificationSender 존재 → 통과
  → @ConditionalOnMissingBean 평가: NotificationSender 타입 빈이 이미 있음 → 불일치
  → @Bean 메서드 건너뜀
결과: 사용자 빈 1개
```

`@ConditionalOnMissingBean`은 "지금까지 등록된 빈 정의"를 봅니다. 사용자 빈이 먼저 등록돼 있는 건 deferred 덕분이고, 그래서 **백오프는 `@ConditionalOnMissingBean`의 기능이 아니라 순서의 결과**입니다.

## 4. 특징

### 4-1. 조건 애너테이션이 실제로 보는 것

| 애너테이션 | 판정 근거 | 주의 |
|---|---|---|
| `@ConditionalOnClass` | ASM으로 읽은 애너테이션 메타데이터 | 클래스를 로딩하지 않으므로 없는 클래스를 `value`로 써도 안전 |
| `@ConditionalOnMissingBean` | 그 시점까지 등록된 빈 정의의 **타입** | `@Bean` 메서드의 선언 반환 타입만 봄 |
| `@ConditionalOnProperty` | `Environment` | 기본 판정은 "존재하고 `false`가 아니면 일치" |
| `@ConditionalOnWebApplication` | 컨텍스트 타입 | servlet / reactive / any 구분 |
| `@ConditionalOnExpression` | SpEL | 빈을 참조하면 그 빈이 **매우 이르게** 초기화됨 |

`@ConditionalOnClass`가 "없는 클래스를 참조해도 되는" 이유는 바이트코드를 ASM으로 읽기 때문입니다. 다만 메타 애너테이션으로 조합해 쓸 때는 이 처리가 적용되지 않으므로 `name` 속성을 써야 합니다.

### 4-2. 사용자 빈이 이기는 조건

공식 문서는 `@ConditionalOnBean` / `@ConditionalOnMissingBean`에 대해 이렇게 경고합니다. "You need to be very careful about the order in which bean definitions are added, as these conditions are evaluated based on what has been processed so far. For this reason, we recommend using only `@ConditionalOnBean` and `@ConditionalOnMissingBean` annotations on auto-configuration classes."

읽어보면 권고가 아니라 **이 두 애너테이션이 동작하는 조건의 서술**입니다. 자동 설정 클래스 밖에서는 "지금까지 처리된 것"이 무엇인지 보장되지 않으므로, 같은 코드가 어떤 날은 맞고 어떤 날은 틀립니다.

### 4-3. 트레이드오프

- **기동 시간을 먹습니다.** 후보가 수백 개고 전부 조건을 평가합니다. 그래서 2-3의 메타데이터 필터가 존재하고, Boot 4의 모듈 분리도 같은 맥락입니다
- **디버깅 난이도를 올립니다.** "왜 이 빈이 있는가"가 코드 어디에도 안 적혀 있습니다. 조건 평가 리포트를 읽는 법(§6)을 모르면 추측밖에 할 게 없습니다
- **내부 구현은 API가 아닙니다.** 공식 문서가 못을 박습니다. "the only aspect of the class that is considered public API is the name of the class which can be used for disabling the auto-configuration." Boot 4.0은 아예 자동 설정 클래스에서 상수를 제외한 public 멤버를 제거했습니다. 자동 설정 클래스의 중첩 클래스나 `@Bean` 메서드를 직접 참조하던 코드는 업그레이드에서 컴파일이 깨집니다

## 5. 예제

### 5-1. 클린하지 않은 코드 ❌

```java
@AutoConfiguration
public class NotificationAutoConfiguration {

    // ❌ 조건이 @Bean 메서드에 직접 붙었다
    @Bean
    @ConditionalOnClass(SmtpNotificationSender.class)
    @ConditionalOnMissingBean
    public SmtpNotificationSender notificationSender(NotificationProperties properties) {
        return new SmtpNotificationSender(properties.getHost(), properties.getTimeout());
    }
}
```

문제가 두 개입니다.

메서드에 붙은 `@ConditionalOnClass`는 **조건이 평가되기 전에 JVM이 반환 타입을 로딩**합니다. 라이브러리가 없으면 조건이 막아주는 게 아니라 `NoClassDefFoundError`가 납니다. 공식 문서도 이 점을 명시합니다. "before the condition on the method applies, the JVM will have loaded the class and potentially processed method references which will fail if the class is not present."

반환 타입이 구현체라서 `@ConditionalOnMissingBean`이 보는 타입도 `SmtpNotificationSender`입니다. 사용자가 `SlackNotificationSender implements NotificationSender`를 등록하면 **타입이 달라 백오프가 안 일어납니다.** 빈이 둘이 되고, `NotificationSender`로 주입받는 쪽에서 `NoUniqueBeanDefinitionException`이 납니다. 라이브러리를 쓰는 사람 입장에서는 "커스텀 구현을 넣었더니 기동이 안 된다"로 보입니다.

### 5-2. 개선한 코드 ✔️

```java
@AutoConfiguration
public class NotificationAutoConfiguration {

    // ✔️ 클래스 조건은 중첩 설정 클래스로 격리한다
    @Configuration(proxyBeanMethods = false)
    @ConditionalOnClass(SmtpNotificationSender.class)
    static class SmtpSenderConfiguration {

        // ✔️ 반환 타입은 사용자가 갈아끼울 추상 타입으로
        @Bean
        @ConditionalOnMissingBean(NotificationSender.class)
        NotificationSender notificationSender(NotificationProperties properties) {
            return new SmtpNotificationSender(properties.getHost(), properties.getTimeout());
        }
    }
}
```

중첩 클래스의 `@ConditionalOnClass`는 바깥 클래스의 메타데이터를 ASM으로 읽을 때 판정되므로, 불일치하면 중첩 클래스 자체가 파싱되지 않습니다. 반환 타입과 `@ConditionalOnMissingBean`의 타입을 "사용자가 바꿔 끼울 지점"에 맞추는 것도 한 쌍으로 봐야 합니다.

## 6. 실무에서 조건 평가 리포트 읽기

`--debug`로 띄우면 조건 평가 리포트가 콘솔에 찍힙니다. `application.yml`에 `debug: true`도 같습니다.

```bash
java -jar order-api.jar --debug
```

섹션은 네 개입니다.

- **Positive matches** — 조건이 전부 통과해서 적용된 자동 설정
- **Negative matches** — 후보였지만 조건에서 떨어진 것. **"왜 안 생겼나"는 여기부터 봅니다.** `did not find class`인지 `found beans of type`인지가 바로 적혀 있습니다
- **Exclusions** — `exclude` / `spring.autoconfigure.exclude`로 제외된 것
- **Unconditional classes** — 조건 없이 무조건 적용된 것

Actuator를 쓰면 같은 내용이 JSON으로 나옵니다. `/actuator/conditions`가 `positiveMatches` / `negativeMatches` / `unconditionalClasses`를 반환합니다.

```yaml
management:
  endpoints:
    web:
      exposure:
        include: conditions
```

## 7. 함정

### 7-1. 오타 난 `spring.autoconfigure.exclude`는 조용히 무시됩니다 ⚠️

- **증상**: 특정 자동 설정을 껐는데 여전히 적용됩니다. 로그에도 아무 경고가 없습니다
- **원인**: `AutoConfigurationImportSelector.checkExcludedClasses()`는 제외 대상이 **클래스패스에 존재하는데 후보 목록에는 없을 때만** 오류를 냅니다. FQCN에 오타가 나면 클래스 자체가 없으므로 검사를 그냥 통과합니다. 반대로 실존하는 평범한 `@Configuration`을 적으면 기동이 멈춥니다

```
java.lang.IllegalStateException: The following classes could not be excluded
because they are not auto-configuration classes:
	- com.acme.order.OrderConfiguration
```

- **해법**: 제외는 프로퍼티 문자열 대신 `@SpringBootApplication(exclude = ...)`로 **클래스 리터럴**을 씁니다. 컴파일러가 오타를 잡습니다. 프로퍼티로 써야 하면 끈 다음 `--debug`의 Exclusions 섹션에 그 이름이 올라왔는지 반드시 확인합니다
- **덤**: Boot 4에서 패키지가 많이 옮겨졌습니다. 예를 들어 `DataSourceAutoConfiguration`은 `org.springframework.boot.jdbc.autoconfigure` 아래에 있습니다. 3.x 시절 FQCN을 문자열로 복사해 온 exclude 설정은 업그레이드 후 전부 조용히 무효가 됩니다

### 7-2. 자동 설정 클래스를 직접 `@Import`하면 백오프가 깨집니다

- **증상**: 테스트에서는 내 커스텀 빈이 적용되는데, 애플리케이션에서는 자동 설정 빈과 둘 다 뜹니다. 또는 그 반대
- **원인**: `@Import(SomeAutoConfiguration.class)`나 컴포넌트 스캔으로 집어오면 **일반 `@Configuration`으로** 처리됩니다. deferred 경로를 안 타니까 `@ConditionalOnMissingBean`이 사용자 빈보다 먼저 평가될 수 있습니다
- **해법**: 자동 설정 클래스는 imports 파일로만 등록합니다. 테스트에서 특정 자동 설정만 올리려면 `ApplicationContextRunner.withConfiguration(AutoConfigurations.of(...))`를 씁니다. 이쪽은 실제 애플리케이션과 같은 순서를 재현합니다

```java
private final ApplicationContextRunner contextRunner = new ApplicationContextRunner()
        .withConfiguration(AutoConfigurations.of(NotificationAutoConfiguration.class));

@Test
void backsOffWhenUserDefinesSender() {
    this.contextRunner
            .withUserConfiguration(CustomSenderConfiguration.class)
            .run((context) -> assertThat(context).hasSingleBean(NotificationSender.class));
}

@Test
void backsOffWhenLibraryAbsent() {
    this.contextRunner
            .withClassLoader(new FilteredClassLoader(SmtpNotificationSender.class))
            .run((context) -> assertThat(context).doesNotHaveBean(NotificationSender.class));
}
```

참고로 `@SpringBootApplication`의 컴포넌트 스캔은 `AutoConfigurationExcludeFilter`를 달고 있어서, `@AutoConfiguration` 클래스가 스캔 범위에 들어와도 스캔으로는 안 잡힙니다. 하지만 직접 쓴 `@ComponentScan`이나 `@Import`에는 이 필터가 없습니다.

### 7-3. `@ConditionalOnMissingBean`을 내 `@Configuration`에 붙이기

- **증상**: 로컬에서는 맞는데 다른 환경·다른 프로필에서 빈이 중복되거나 사라집니다
- **원인**: 4-2의 그 이유입니다. 자동 설정 밖에서는 평가 시점에 무엇이 등록돼 있는지 보장되지 않습니다
- **해법**: 애플리케이션 코드에서 "있으면 쓰고 없으면 만든다"가 필요하면 조건부 빈이 아니라 `@Profile`이나 `@ConditionalOnProperty`처럼 **빈 등록 상태에 의존하지 않는 조건**으로 바꿉니다. 혹은 라이브러리로 뽑아 진짜 자동 설정으로 만듭니다

### 7-4. Boot 4 모듈 분리 — jar만 있으면 되던 것이 안 됩니다

- **증상**: Boot 3 → 4 업그레이드 후 Flyway 마이그레이션이 실행되지 않습니다. 의존성은 그대로입니다
- **원인**: Boot 3까지는 `spring-boot-autoconfigure` 한 덩어리가 모든 기술의 자동 설정을 들고 있어서 **jar가 클래스패스에 있기만 하면** 자동 설정됐습니다. Boot 4는 이걸 기술별 모듈로 쪼갰습니다. Flyway 자동 설정은 `spring-boot-flyway` 모듈 안에 있고, 그 모듈은 `spring-boot-starter-flyway`가 끌고 옵니다. 라이브러리 jar는 있는데 자동 설정 모듈이 없으면 아무 일도 안 일어납니다
- **해법**: 해당 기술의 스타터를 추가합니다. `spring-boot-starter-web`은 `spring-boot-starter-webmvc`로 이름이 바뀌었습니다. 전환기에는 모듈을 전부 묶은 "classic" 스타터를 쓰다가 선택적으로 줄여갈 수 있습니다
- **배경**: `spring-boot-autoconfigure`는 1.0의 182 KiB에서 3.5의 약 2 MiB까지 커졌습니다. 대부분은 그 앱이 안 쓰는 기술의 클래스입니다

### 7-5. `@ConditionalOnExpression`으로 빈을 참조하기

- **증상**: `@ConfigurationProperties` 바인딩이 안 된 객체가 주입되거나, BeanPostProcessor가 안 걸린 빈이 돌아다닙니다
- **원인**: 공식 문서의 경고 그대로입니다. "Referencing a bean in the expression will cause that bean to be initialized very early in context refresh processing. As a result, the bean won't be eligible for post-processing (such as configuration properties binding) and its state may be incomplete."
- **해법**: 조건은 `Environment`만 보게 만듭니다. 프로퍼티 조합이 복잡하면 `@ConditionalOnProperty`를 여러 개 붙입니다(Spring Boot 3.5부터 `@Repeatable`, 전부 통과해야 일치). 그래도 모자라면 `Condition`을 직접 구현해 `ConditionContext.getEnvironment()`만 참조합니다

## 8. 참고자료

- [Auto-configuration — Spring Boot Reference](https://docs.spring.io/spring-boot/reference/using/auto-configuration.html)
- [Creating Your Own Auto-configuration — Spring Boot Reference](https://docs.spring.io/spring-boot/reference/features/developing-auto-configuration.html)
- [`@AutoConfiguration` Javadoc](https://docs.spring.io/spring-boot/api/java/org/springframework/boot/autoconfigure/AutoConfiguration.html)
- [Modularizing Spring Boot — Spring Blog (2025-10-28)](https://spring.io/blog/2025/10/28/modularizing-spring-boot/)
- [Spring Boot 4.0 Release Notes](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.0-Release-Notes)
- [Spring Boot 3.0 Migration Guide](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-3.0-Migration-Guide)
- [Conditions Evaluation Report (Actuator)](https://docs.spring.io/spring-boot/api/rest/actuator/conditions.html)
- 설정 바인딩은 `daily/day92-configuration-properties.md`, 빈 생성 시점은 `daily/day80-bean-scope-state.md`
