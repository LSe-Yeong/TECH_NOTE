# 장애가 터졌습니다 — 무엇을 먼저 하고, 누가 정하는가

> 이 문서가 답할 질문: **장애 대응 절차는 무엇을 막기 위해 존재하고, 실제로 어떤 순서로 움직이는가?**

기준: Google SRE Book 14장 / SRE Workbook 9장, PagerDuty Incident Response Guide(2026-12-14 조회), JDK 25, Spring Boot 4.2.0, Kubernetes 공식 문서입니다.

## 1. 핵심 개념 — 절차는 "고치는 법"이 아니라 "서로를 방해하지 않는 법"입니다

장애 대응 절차를 처음 보면 과해 보입니다. 지휘관을 세우고 역할을 나누고 기록을 남기라는데, 어차피 원인을 아는 사람이 고치면 끝 아닌가 싶습니다. 실제로 혼자 고치는 장애에서는 절차가 거의 쓸모없습니다.

문제는 혼자 못 고치는 장애입니다. 그 순간 투입되는 건 지식이 아니라 사람 수인데, 사람이 늘면 고쳐지는 속도보다 **서로를 방해하는 속도**가 먼저 올라갑니다.

> SRE Book이 드는 실패 사례는 셋입니다. **기술 문제에만 몰입**해서 아무도 "지금 당장 멈출 방법"을 생각하지 않고, **소통이 끊겨서** 옆 사람이 뭘 하는지 모른 채 같은 조사를 두 번 하고, **각자 프로덕션을 만집니다**(freelancing). 셋째가 가장 비쌉니다. 세 사람이 동시에 재시작하고 설정을 바꾸고 캐시를 비우면, 장애가 멈춰도 **무엇이 효과였는지 영원히 알 수 없습니다.** 그러면 다음 주에 같은 장애가 다시 옵니다. 절차는 장애를 빨리 고치는 장치가 아니라, 고친 뒤에 무엇을 고쳤는지 말할 수 있게 하는 장치입니다.

출처: [SRE Book Ch.14 Managing Incidents](https://sre.google/sre-book/managing-incidents/), [SRE Workbook Ch.9 Incident Response](https://sre.google/workbook/incident-response/)

이 체계의 원형은 IT가 아닙니다. Google의 IMAG(Incident Management at Google)는 1968년 미국 산불 진화를 위해 만들어진 ICS(Incident Command System)를 가져온 것입니다. 불을 끄는 기술이 아니라 **처음 만난 사람들이 현장에서 즉시 한 팀이 되는 기술**을 가져온 겁니다.

---

## 2. 구조 — 역할은 일이 아니라 결정권을 나눕니다

역할을 "업무 분담"으로 읽으면 오해합니다. 나누는 것은 **무엇을 결정할 권한**입니다.

| 역할 | 결정하는 것 | 하지 않는 것 |
|---|---|---|
| IC (Incident Commander) | 우선순위, 역할 배정, 공지 여부, 종료 선언 | 직접 디버깅 (손이 묶이면 전체가 멈춤) |
| OL (Operations Lead) | 어떤 조치를 어떤 순서로 실행할지 | 혼자 판단해서 범위 밖 변경 |
| CL (Communications Lead) | 대외·대내 공지 문안과 주기 | 원인 추측을 공지에 섞기 |
| Scribe (기록) | 무엇을 몇 시에 누가 했는지 남김 | 조사 참여 (기록이 끊김) |
| Planning | 버그 티켓, 교대 준비, 되돌릴 변경 추적 | — |

핵심 규칙은 하나입니다. **장애 중 시스템을 변경하는 주체는 OL 한 곳뿐입니다.** SRE Book은 이걸 못 박습니다. 다른 사람이 좋은 아이디어를 냈다면 실행이 아니라 IC에게 보고하는 것이 올바른 행동입니다. PagerDuty 가이드도 같은 규칙을 씁니다 — 전문가는 조사하고 보고하되, IC가 지시하지 않은 조치는 취하지 않습니다.

### 2-1. 3명짜리 팀이라면

역할을 다섯 개로 쪼갤 사람이 없습니다. 괜찮습니다. 기본값이 정해져 있습니다.

- IC는 보통 **장애를 선언한 사람**이고, 위임하지 않은 역할은 전부 IC가 떠안습니다 (Workbook).
- 작은 장애에서는 CL을 IC가 겸합니다.
- 사람이 늘면 그때 떼어냅니다. 먼저 떼어낼 것은 OL이 아니라 **CL과 기록**입니다. 고치는 사람에게 "지금 어떻게 돼가요?"가 10분마다 꽂히는 것이 실제로 복구를 가장 많이 늦춥니다.

겸임하더라도 **지금 내가 어떤 모자를 쓰고 있는지는 구분합니다.** "나는 지금 지휘 중이라 터미널을 안 잡는다"와 "나는 지금 조치 중이라 슬랙을 안 본다"는 다른 상태입니다.

---

## 3. 선언 — 어디서부터가 "장애"인가

가장 흔한 실패는 대응이 서툰 것이 아니라 **선언을 안 하는 것**입니다. 선언에는 심리적 비용이 따라붙습니다. 밤에 사람을 깨우고, 별일 아니었으면 민망합니다. 그래서 혼자 두 시간을 봅니다.

SRE Book의 기준은 셋 중 하나라도 참이면 장애입니다.

1. 문제를 고치는 데 **두 번째 팀**을 불러야 하는가
2. 장애가 **고객에게 보이는가**
3. 집중해서 **한 시간을 분석했는데도** 해결되지 않았는가

세 번째가 실무에서 제일 유용합니다. "심각한가"는 주관이지만 "한 시간 지났는가"는 시계가 답합니다. 타이머를 걸어두면 선언이 판단이 아니라 규칙이 됩니다.

### 3-1. 심각도는 단계 수가 아니라 "대응"이 정의돼야 합니다

PagerDuty는 SEV-1부터 SEV-5까지 다섯 단계를 씁니다. 세 단계만 쓰는 조직도 많습니다. 단계 수는 중요하지 않습니다. 중요한 것은 각 단계가 **어떤 대응을 자동으로 호출하는가**입니다.

| | PagerDuty 기준(요약) | 호출되는 대응 |
|---|---|---|
| SEV-1 | 다수 고객 영향, SLA를 깰 만큼의 기능 상실, 고객 데이터 노출 | IC 페이지 + 내부 이해관계자 통지 + **대외 공지** |
| SEV-2 | 다수 고객이 제품을 쓰기 어려울 만큼 심각하게 저하 | IC 페이지 (major incident 처리) |
| SEV-3 | 일부 고객의 부분 기능 상실, SEV-2로 번질 조짐 | 담당팀 긴급 페이지, 최근 배포가 원인이면 롤백 |
| SEV-4 | 고객 사용성에 영향 없는 경미한 문제 | 담당팀 낮은 긴급도 페이지 |
| SEV-5 | 외형상 문제 | 티켓 생성 |

여기서 가져갈 것은 등급표가 아니라 두 문장입니다. **애매하면 높은 쪽으로 분류하고, 분류가 맞았는지는 회고에서 따집니다.** 그리고 심각도가 높을수록 더 위험한 복구 수단을 쓸 권한이 생깁니다 — 평소라면 승인이 필요한 조치가 SEV-1에서는 즉시 허용됩니다. 등급은 과장을 막는 장치가 아니라 **권한을 여는 장치**입니다.

출처: [PagerDuty Severity Levels](https://docs.pagerduty.com/ops-guides/incident-response-guide/severity-levels)

---

## 4. 흐름 — 영향 확인 → 완화 → 원인 → 재발 방지

순서가 이것인 이유는 한 문장입니다. **고객은 원인을 알고 싶은 게 아니라 에러가 멈추기를 원합니다.**

주니어가 가장 많이 틀리는 지점이 여기입니다. 원인을 찾아야 고칠 수 있다고 생각해서, 스택트레이스를 읽고 쿼리 플랜을 뜨고 커밋을 뒤지는 동안 에러는 계속 나갑니다. 그런데 **완화는 원인을 몰라도 할 수 있습니다.**

### 4-1. 일반적 완화 (generic mitigation)

Workbook은 원인과 무관하게 적용 가능한 수단을 "generic mitigation"이라 부릅니다. 무디지만 빠릅니다.

1. **롤백** — 최근 배포가 있었으면 1순위입니다
2. **트래픽 빼기** — 특정 AZ·클러스터·인스턴스를 LB에서 제외
3. **기능 끄기** — 문제 기능만 플래그로 차단
4. **용량 늘리기** — 포화라면 일단 더 붙입니다
5. **의존 차단** — 느린 외부 호출을 끊고 폴백으로 전환

그리고 결정적인 요령이 하나 있습니다. **원인을 몰라도 "위치"만 알면 완화할 수 있습니다.** "왜 느려졌는지"는 몰라도 "결제 서비스 v2.14.0에서만 느리다"를 알면 그 버전을 내릴 수 있습니다.

```bash
# 리비전 확인 → 직전으로 되돌리기 (Kubernetes)
kubectl rollout history deployment/payment-api
kubectl rollout undo deployment/payment-api
kubectl rollout undo deployment/payment-api --to-revision=2
kubectl rollout status deployment/payment-api
```

주의할 기본값이 있습니다. `.spec.revisionHistoryLimit`의 기본값은 **10**이고, 이 값을 `0`으로 두면 이력이 전부 정리되어 **롤백 자체가 불가능해집니다**. 장애 한복판에서 확인할 값이 아니라 지금 확인할 값입니다.

출처: [Kubernetes Deployment 문서](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)

### 4-2. 실제 타임라인

```
10:02  알림 수신 (5xx 비율 급증)
10:04  영향 확인 — 결제 API 전체, 대시보드에서 약 40% 실패   ← 여기까지가 "영향 확인"
10:05  장애 선언. 선언자가 IC. 채널 개설
10:06  CL 지정 → 사내 공지 1차 (원인은 쓰지 않음)
10:08  10:00 배포 사실 확인. 위치 특정
10:09  스레드 덤프 1회 확보                                  ← 증거 보존 (6절)
10:11  OL이 롤백 실행. 다른 사람은 손대지 않음
10:16  5xx 정상 수준 복귀 → IC가 "영향 종료" 선언
10:20  원인 조사 시작. 회고 담당자 지정
```

10:04와 10:11 사이에 "원인 규명"이 없다는 점이 핵심입니다. 원인 조사는 10:20에 시작합니다.

---

## 5. 코드로 준비하는 완화 — "끌 수 있게" 만들어 두기

완화를 빨리 하라는 말은 손을 빨리 움직이라는 뜻이 아닙니다. **끌 수 있는 코드로 미리 만들어 두라는 뜻**입니다. 배포해야만 끌 수 있는 기능은 장애 중에 끌 수 없습니다.

### 5-1. 장애 중에 끌 수 없는 코드 ❌

```java
@Service
@RequiredArgsConstructor
public class OrderService {

    private final OrderRepository orderRepository;
    private final RecommendationClient recommendationClient;

    public OrderResponse place(OrderCommand command) {
        Order order = orderRepository.save(command.toEntity());
        // 추천 서비스가 느려지면 주문 전체가 같이 느려집니다
        List<Product> related = recommendationClient.findRelated(order.getProductId());
        return OrderResponse.of(order, related);
    }
}
```

주문의 핵심은 저장입니다. 추천은 부가 정보입니다. 그런데 추천 서비스가 응답하지 않으면 **주문 API 전체가 타임아웃**납니다. 이 상태에서 할 수 있는 완화는 "추천 서비스를 복구한다" 하나뿐이고, 그건 완화가 아니라 수정입니다.

### 5-2. 끌 수 있는 코드 ✔️

```java
@Slf4j
@Service
@RequiredArgsConstructor
public class OrderService {

    private final OrderRepository orderRepository;
    private final RecommendationClient recommendationClient;
    private final FeatureFlags featureFlags;   // 설정 저장소·Redis 등 외부에서 읽습니다

    public OrderResponse place(OrderCommand command) {
        Order order = orderRepository.save(command.toEntity());
        return OrderResponse.of(order, findRelatedSafely(order));
    }

    private List<Product> findRelatedSafely(Order order) {
        if (!featureFlags.isEnabled("order.recommendation")) {
            return List.of();                  // 배포 없이 끌 수 있는 지점
        }
        try {
            return recommendationClient.findRelated(order.getProductId());
        } catch (RestClientException e) {
            log.warn("추천 조회 실패 orderId={}", order.getId(), e);
            return List.of();                  // 실패해도 주문은 성공합니다
        }
    }
}
```

바뀐 것은 두 줄이지만 대응 가능한 선택지가 늘었습니다. 10:08에 "추천 호출이 범인"이라는 **위치**만 알면 10:09에 플래그를 내려 주문을 살릴 수 있습니다. 원인은 그다음에 봅니다.

트레이드오프도 분명합니다. 플래그는 **분기이고 부채**입니다. 하나 늘 때마다 테스트해야 할 경로가 두 배가 되고, 지우지 않으면 1년 뒤 아무도 그 플래그가 켜진 상태가 정상인지 모릅니다. 그래서 플래그는 **"장애 때 끌 가치가 있는 기능"에만** 붙이고, 수정이 배포된 뒤에는 코드와 함께 제거합니다. 판단 기준은 하나입니다 — 이 기능이 죽었을 때 **핵심 기능이 같이 죽어도 되는가**. 답이 "아니오"면 끌 수 있어야 합니다.

---

## 6. 증거 보존 — 완화와 충돌하는 유일한 지점

완화 우선 원칙에는 비용이 있습니다. **롤백과 재시작은 원인을 같이 지웁니다.** 그래서 SRE Book의 우선순위는 "피해를 멈추고, 서비스를 복구하고, **근본 원인 분석을 위한 증거를 보존한다**" 세 개가 한 줄에 묶여 있습니다.

실무 타협점은 "완화 전에 30초 안에 뜨는 것만 뜬다"입니다. JVM이라면 스레드 덤프입니다.

```bash
# 프로세스 확인 후 스레드 덤프 (JDK 25)
jcmd 12345 Thread.print -l > /tmp/threads-$(date +%H%M%S).txt

# 힙 덤프 — 영향이 큽니다
jcmd 12345 GC.heap_dump /tmp/heap.hprof
```

`Thread.print`는 공식 문서상 영향도가 Medium(스레드 수에 비례)이라 운영 중에도 비교적 안전합니다. 반면 `GC.heap_dump`는 영향도 **High**이고, `-all` 옵션을 주지 않으면 **덤프 전에 full GC를 요청합니다.** 즉 트래픽을 받는 인스턴스에 그냥 치면 그 순간 응답이 멈춥니다. 힙 덤프는 **LB에서 뺀 인스턴스 하나**에만 뜹니다 — 그 한 대를 종료하지 않고 격리해 두는 것이 증거 보존의 실체입니다.

출처: [jcmd (JDK 25)](https://docs.oracle.com/en/java/javase/25/docs/specs/man/jcmd.html)

OOM은 애초에 사후에 뜰 수 없습니다. 미리 켜둬야 합니다.

```bash
# 기본값은 비활성입니다. OOM 시 자동으로 덤프를 남기려면 평소에 켜둡니다
-XX:+HeapDumpOnOutOfMemoryError
-XX:HeapDumpPath=/var/log/app/heapdump/java_pid%p.hprof
```

`-XX:+HeapDumpOnOutOfMemoryError`는 **기본적으로 꺼져 있고**, 힙 고갈로 인한 `OutOfMemoryError`에만 동작합니다. 코드에서 직접 던진 `OutOfMemoryError`나 네이티브 스레드 생성 실패에는 적용되지 않습니다. 그리고 `HeapDumpPath`를 컨테이너 로컬 경로로 두면 **파드가 사라질 때 덤프도 같이 사라집니다.** 영속 볼륨이나 오브젝트 스토리지로 빼야 의미가 있습니다.

출처: [java 명령 옵션 (JDK 25)](https://docs.oracle.com/en/java/javase/25/docs/specs/man/java.html)

컨테이너가 이미 재시작됐다면 로그는 아직 남아 있을 수 있습니다.

```bash
kubectl logs -p payment-api-7d9f8-x2k4m          # 직전 컨테이너의 로그
kubectl get events --sort-by=.metadata.creationTimestamp
```

`-p`(`--previous`)는 크래시했거나 크래시 루프 중인 컨테이너를 볼 때 쓰는 플래그입니다. 다만 직전 컨테이너가 이미 정리됐으면 남아 있지 않으므로, 믿을 것은 결국 **밖으로 내보낸 로그**입니다(`day36-log-design.md`, `day42-structured-log-trace-id.md`).

Spring Boot라면 `/actuator/threaddump`로도 같은 덤프를 받을 수 있습니다(Spring Boot 4.2.0 기준, `Accept: text/plain`이면 사람이 읽는 형식). 단 HTTP로 기본 노출되는 엔드포인트는 `health` 하나뿐이라, 장애 때 쓰려면 미리 노출 설정과 접근 제어를 해둬야 합니다.

---

## 7. 커뮤니케이션 — 공지에 쓸 것은 진행 상황이 아니라 "다음 공지 시각"입니다

장애 공지를 처음 쓰면 원인 추측을 씁니다. "DB 커넥션 문제로 보입니다"라고 쓴 뒤 그게 아니었던 경우, 두 번째 공지부터는 아무도 공지를 믿지 않습니다.

공지에 들어갈 것은 네 줄입니다.

```
[장애] 결제 API 오류 (10:05~)
영향: 결제 요청 약 40% 실패. 조회·주문 조회는 정상
상태: 원인 조사 중 / 완화 조치 적용 중
다음 공지: 10:35 (상황 변화가 없어도 보냅니다)
```

**다음 공지 시각**이 가장 중요합니다. 이것이 있으면 사람들이 묻지 않습니다. PagerDuty 가이드는 내부 이해관계자에게 **약 30분 주기**로 요약을 보내도록 하고, 공지 여부가 애매할 때의 규칙을 이렇게 둡니다 — "If in doubt, post it out"(애매하면 보낸다).

그리고 **3명 이상이 붙으면 채팅으로는 부족합니다.** Workbook은 공유 문서를 열어 현재 가설, 배제된 원인, 로그와 그래프를 적으라고 권합니다. 채팅은 결정을, 문서는 상태를 담습니다. 채팅만 쓰면 30분 뒤 합류한 사람이 스크롤을 400줄 올려야 하고, 그 사람은 결국 이미 배제된 가설을 다시 조사합니다.

출처: [PagerDuty During an Incident](https://docs.pagerduty.com/ops-guides/incident-response-guide/during-an-incident)

---

## 8. 길어지는 장애 — 교대와 종료

사람은 장애 대응을 길게 못 합니다. Workbook의 PagerDuty NTP 사례에서는 8시간 장애 동안 **IC를 4시간마다 교대**했습니다. 쉬게 하려는 목적도 있지만, 더 큰 이유는 **새 사람이 들어와야 가설이 갱신되기 때문**입니다. 3시간째 같은 가설을 붙잡은 사람은 반증을 봐도 반증으로 보지 않습니다.

인계할 때 넘기는 것은 셋입니다 — 현재 영향 범위, 배제된 가설, 지금 돌아가고 있는 조치. "어디까지 했는지"가 아니라 "무엇이 아닌 것으로 밝혀졌는지"가 핵심입니다.

종료 선언의 기준도 분명히 해둡니다. **원인을 알아낸 시점이 아니라 영향이 끝난 시점입니다.** PagerDuty 가이드에서도 IC는 복구됐거나 복구 중인 시점에 장애를 종료하고, 남은 논의는 긴급하지 않은 채널로 옮깁니다. 원인 미상인 채로 종료하는 것은 정상입니다.

대신 닫기 전에 **회고 담당자를 지정**합니다. 담당자 없이 닫힌 장애는 회고가 열리지 않습니다.

<!-- TODO: 확인 필요 — Atlassian 핸드북은 해결(resolution)을 "현재 또는 임박한 비즈니스 영향이 끝났을 때"로 정의한다고 알려져 있으나, atlassian.com 페이지가 본문 없이 내비게이션만 반환되어 원문을 직접 확인하지 못했습니다. 같은 취지를 PagerDuty 가이드로 대체해 서술했습니다. -->

---

## 9. 함정

**① 원인부터 찾다가 완화가 늦습니다**
- **증상**: 30분째 로그를 보고 있고, 그 사이 에러는 계속 나갑니다. 사후에 보면 롤백 한 번으로 끝날 일이었습니다.
- **원인**: "고친다 = 원인을 제거한다"로 배웠기 때문입니다. 완화와 수정이 다른 작업이라는 인식이 없습니다.
- **해법**: 영향 확인 직후 "지금 당장 멈출 방법이 있는가"를 먼저 묻습니다. 최근 배포가 있었으면 원인 조사 전에 롤백합니다.

**② 다 같이 프로덕션을 만집니다**
- **증상**: 장애는 멈췄는데 무엇 때문에 멈췄는지 아무도 모릅니다. 다음 주에 재발합니다.
- **원인**: 선의의 freelancing입니다. 역할이 "일"로만 나뉘고 변경 권한이 한 곳으로 묶이지 않았습니다.
- **해법**: 변경은 OL만 실행합니다. 나머지는 IC에게 제안합니다. 실행한 조치는 시각과 함께 기록합니다.

**③ 혼자 두 시간을 봅니다**
- **증상**: 고객 문의가 먼저 올라오고, 그제야 팀이 장애를 압니다. 합류한 사람들은 맥락이 없어 처음부터 조사합니다.
- **원인**: 선언 기준이 "심각도"라는 주관에 맡겨져 있습니다. 밤에 사람을 깨우는 것이 더 부담스럽습니다.
- **해법**: 시간 기준을 규칙으로 박습니다 — 집중 분석 1시간, 두 번째 팀 필요, 고객 영향 중 하나면 선언. 과잉 선언은 회고에서 등급을 내리면 끝이고, 과소 선언은 복구 시간으로 갚습니다.

**④ 롤백으로 원인을 같이 지웁니다**
- **증상**: 복구는 됐는데 원인 분석이 불가능합니다. 같은 장애가 다시 나야 조사할 수 있습니다.
- **원인**: 완화를 우선했지만 증거 보존이 절차에 없습니다. 특히 메모리 문제는 재시작하는 순간 끝입니다.
- **해법**: 완화 직전에 스레드 덤프 1회. 인스턴스 하나를 종료하지 말고 LB에서만 빼둡니다. `-XX:+HeapDumpOnOutOfMemoryError`는 평소에 켜두고, 경로는 파드 밖으로 둡니다.

**⑤ 완화 수단을 장애 중에 만듭니다**
- **증상**: "롤백하면 되잖아요"에 "롤백 스크립트가 지금은 안 돌아요"가 돌아옵니다. 기능 플래그가 없어 배포로만 끌 수 있습니다.
- **원인**: 완화 수단을 평상시에 검증하지 않았습니다. Workbook은 완화 도구를 장애 전에 만들어두라고 명시합니다.
- **해법**: 롤백·트래픽 차단·기능 플래그를 분기마다 실제로 한 번 실행해 봅니다. 회고에서 "이번에 있었으면 좋았을 완화 수단"을 뽑아 다음 분기 과제로 넘깁니다.

**⑥ 알림이 너무 많아 장애를 못 알아챕니다**
- **증상**: 알림은 10:02에 왔는데 사람이 10:40에 봤습니다. 채널에 하루 300건이 쌓여 있습니다.
- **원인**: 대응 절차 이전의 문제입니다. 절차는 "장애를 인지한 시점"부터 작동합니다.
- **해법**: 알림 정리가 선행 과제입니다(`day60-alert-fatigue.md`). 사람을 깨우는 알림은 SLO를 태우는 알림으로만 제한합니다(`day90-slo-error-budget.md`).

---

## 10. 정리

- 절차는 장애를 빨리 고치려고 있는 게 아니라, **여러 사람이 붙어도 느려지지 않게** 하려고 있습니다.
- 역할은 일이 아니라 결정권을 나눕니다. 시스템을 바꾸는 주체는 한 곳입니다.
- 순서는 영향 확인 → 완화 → 원인입니다. 완화는 원인을 몰라도 할 수 있고, **위치만 알아도 충분합니다.**
- 완화 직전 30초가 증거를 남길 마지막 기회입니다.
- 종료 기준은 원인 규명이 아니라 영향 종료이고, 회고 담당자를 지정하고 닫습니다.

## 11. 참고자료

- [Google SRE Book Ch.14 — Managing Incidents](https://sre.google/sre-book/managing-incidents/)
- [Google SRE Workbook Ch.9 — Incident Response](https://sre.google/workbook/incident-response/)
- [PagerDuty Incident Response Guide — Severity Levels](https://docs.pagerduty.com/ops-guides/incident-response-guide/severity-levels)
- [PagerDuty Incident Response Guide — During an Incident](https://docs.pagerduty.com/ops-guides/incident-response-guide/during-an-incident)
- [Kubernetes — Deployments (rollout undo, revisionHistoryLimit)](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
- [JDK 25 — jcmd](https://docs.oracle.com/en/java/javase/25/docs/specs/man/jcmd.html)
- [JDK 25 — java 명령 옵션](https://docs.oracle.com/en/java/javase/25/docs/specs/man/java.html)
- [Spring Boot Actuator — threaddump](https://docs.spring.io/spring-boot/api/rest/actuator/threaddump.html)
