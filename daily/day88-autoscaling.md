# 오토스케일링은 왜 항상 늦게 뜨는가 — 지연을 만드는 구간과 줄일 수 있는 구간

## 1. 핵심 개념 — 오토스케일링은 예측이 아니라 반응입니다

오토스케일링의 기본형인 **타깃 트래킹(Target Tracking)**은 온도조절기와 같은 구조입니다. "CPU 평균을 50%로 유지해라"를 선언하면, AWS가 CloudWatch 알람을 만들어 지표가 목표에서 벗어날 때 용량을 조절합니다 ([타깃 트래킹 정책](https://docs.aws.amazon.com/autoscaling/ec2/userguide/as-scaling-target-tracking.html)).

여기서 중요한 건 입력이 **지표**라는 점입니다. 지표는 "이미 일어난 일"의 집계값입니다. 즉 오토스케일링은 정의상 사후 반응이고, 반응에 필요한 시간이 전부 지연으로 쌓입니다.

> 그래서 이벤트 오픈 10시 정각에 트래픽이 10배로 뛰면, 서버는 10시 정각에 늘지 않습니다. 10시 4분쯤 늘기 시작하고 10시 6분쯤 트래픽을 받습니다. 그 사이 4~6분은 기존 인스턴스가 전부 감당합니다. 그리고 그 구간에서 응답이 느려지고, 헬스체크가 타임아웃되고, 오히려 인스턴스가 교체되기 시작하면 용량이 **줄어듭니다**. "스케일아웃을 걸어뒀는데 장애가 났다"의 대부분은 이 시나리오입니다.

이 문서가 답하는 질문은 하나입니다. **스케일아웃이 늦는 시간은 어떤 구간들로 쪼개지고, 그중 무엇을 줄일 수 있는가.**

---

## 2. 증상 — 지연을 네 구간으로 쪼갭니다

"늦다"를 하나의 덩어리로 보면 손댈 곳이 없습니다. 메트릭이 발생한 시점부터 새 인스턴스가 실제 요청을 받는 시점까지는 네 개의 독립된 구간입니다.

```
부하 발생 → [1] 지표 집계 → [2] 알람 평가 → [3] 인스턴스 기동 → [4] LB 등록 → 트래픽 처리
```

| 구간 | 무엇을 기다리는가 | 기본값에서 걸리는 시간 |
|---|---|---|
| 1. 지표 집계 | EC2가 CloudWatch에 지표를 올릴 때까지 | **5분** (기본 모니터링) |
| 2. 알람 평가 | 알람이 ALARM 상태로 바뀔 때까지 | 1분 단위 집계 기준으로 수 분 |
| 3. 인스턴스 기동 | EC2 프로비저닝 + 부팅 + 앱 시작 | 애플리케이션마다 다름 (측정 대상) |
| 4. LB 등록 | 타깃 그룹 등록 + 첫 헬스체크 통과 | **약 30초** (ALB 기본 인터벌) |

구간별로 근거를 봅니다.

### 2-1. 1구간 — EC2 지표는 기본이 5분입니다

여기가 가장 자주 놓치는 구간입니다. 문서에 명확히 적혀 있습니다. "기본적으로 모든 Amazon EC2 지표는 5분 간격으로 발행되며, 상세 모니터링을 켜면 1분으로 내릴 수 있습니다" ([타깃 트래킹 — 지표 선택](https://docs.aws.amazon.com/autoscaling/ec2/userguide/as-scaling-target-tracking.html)).

`ASGAverageCPUUtilization`로 정책을 만들었는데 상세 모니터링을 안 켰다면, 스케일링 판단의 입력이 최대 5분 지난 값입니다. 이 구간은 어떤 튜닝으로도 줄 수 없습니다 — 데이터가 없으니까요.

### 2-2. 2구간 — 알람은 한 번 튄 값으로 움직이지 않습니다

타깃 트래킹이 만드는 알람은 AWS가 직접 관리하고, 사용자가 편집하면 안 됩니다. 문서는 평가 횟수를 명시하지 않고 "필요할 때 알람을 수정·교체·삭제할 수 있다"고만 말합니다. 다만 모든 사전 정의 지표와 사용자 지표를 **1분 단위로 집계해 평가한다**는 것은 명시되어 있습니다 ([Application Auto Scaling — 타깃 트래킹 동작](https://docs.aws.amazon.com/autoscaling/application/userguide/target-tracking-scaling-policy-overview.html)).

<!-- TODO: 확인 필요 — 커뮤니티(re:Post)에서는 스케일아웃 알람이 60초 데이터포인트 3개 연속, 스케일인 알람이 15개 연속이라고 보고합니다. 공식 문서에서 확인되지 않았습니다. 본인 계정의 CloudWatch 콘솔에서 `TargetTracking-...-AlarmHigh/AlarmLow` 알람의 "Datapoints to alarm" 값을 직접 확인하는 것이 정확합니다. -->

**확정할 수 있는 것은 방향성입니다.** 스케일아웃보다 스케일인이 훨씬 보수적입니다. 문서는 스케일인을 "목표값보다 충분히 아래, 보통 10% 이상 낮은 임계값을 지날 때만" 수행한다고 적습니다. 이유도 적혀 있습니다 — 최소 단위를 줄였을 때 지표가 다시 목표 위로 올라갈 것 같으면 아예 줄이지 않습니다. 진동(oscillation)을 막기 위한 설계입니다.

### 2-3. 3구간 — 기동 시간은 측정해야 하는 값입니다

이 구간은 일반화된 숫자가 없습니다. AMI 크기, 유저데이터 스크립트, JVM 워밍업, 캐시 프리로드에 전부 좌우됩니다. 문서가 주는 유일한 기준점은 워밍업 시간 설정에 대한 조언입니다. "얼마가 필요한지 모르겠으면 **300초**로 시작해서 점차 조정하라" ([기본 인스턴스 워밍업](https://docs.aws.amazon.com/autoscaling/ec2/userguide/ec2-auto-scaling-default-instance-warmup.html)).

AWS가 300초를 출발점으로 제시한다는 건, 이 구간이 분 단위라는 뜻입니다.

### 2-4. 4구간 — 신규 등록은 헬스체크 한 번입니다

여기는 좋은 소식입니다. ALB 문서는 "타깃이 등록된 후 healthy로 간주되려면 헬스체크 **한 번**을 통과해야 한다"고 적습니다. `HealthyThresholdCount`(기본 5)는 **unhealthy였던 타깃을 다시 투입할 때** 쓰이는 값입니다 ([ALB 타깃 그룹 헬스체크](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/target-group-health-checks.html)).

| ALB 헬스체크 설정 | 기본값 (instance/ip 타깃) |
|---|---|
| `HealthCheckIntervalSeconds` | 30초 |
| `HealthCheckTimeoutSeconds` | 5초 |
| `HealthyThresholdCount` | 5 |
| `UnhealthyThresholdCount` | 2 |

즉 신규 인스턴스는 등록 후 최대 1인터벌(기본 30초)만 기다립니다. `150초(30×5)`를 기다린다고 계산하면 틀립니다.

---

## 3. 원인 — 기본값이 "늦게" 설계되어 있습니다

지연의 상당 부분은 버그가 아니라 의도된 보수성입니다. 어떤 보수성이 켜져 있는지 알아야 어디를 풀지 정할 수 있습니다.

**첫째, 기본 인스턴스 워밍업이 기본적으로 꺼져 있습니다.** 문서는 "활성화하거나 구성되어 있지 않다(It is not enabled or configured by default)"고 명시합니다. 그러면 기능별로 다른 값이 대입됩니다.

| 기능 | 워밍업이 비어 있을 때 쓰는 값 |
|---|---|
| 타깃 트래킹 · 스텝 스케일링 | 기본 쿨다운 값 |
| 인스턴스 리프레시 | 헬스체크 그레이스 기간 |
| 예측 스케일링 | 없음 (워밍업 미적용) |

그리고 기본 쿨다운은 **300초**입니다. 콘솔에서 ASG를 처음 만들 때는 이 값을 설정할 수조차 없고, 생성 후에 바꿔야 합니다 ([스케일링 쿨다운](https://docs.aws.amazon.com/autoscaling/ec2/userguide/ec2-auto-scaling-scaling-cooldowns.html)). 아무것도 안 건드린 ASG는 300초라는 숫자를 어딘가에서 쓰고 있습니다.

**둘째, 워밍업 중에는 스케일인이 막힙니다.** 이건 지연이 아니라 보호 장치입니다. 스케일아웃이 진행 중이면 모든 스케일인 활동이 차단되고, 워밍업 중인 인스턴스는 다음 스케일아웃 계산에서 이미 있는 용량으로 쳐줍니다. 알람이 여러 번 터져도 스케일링 활동이 한 번으로 합쳐지는 이유입니다 — 문서 표현으로는 "지속적으로, 그러나 과도하지 않게" 늘립니다.

**셋째, 가용성이 비용보다 우선입니다.** 타깃 트래킹 정책이 여러 개 걸려 있으면, **하나라도** 스케일아웃 준비가 되면 늘리고, **전부** 스케일인 준비가 되어야 줄입니다. 늘리는 쪽으로 기울어진 비대칭 설계입니다.

여기서 결론이 하나 나옵니다. **"스케일아웃이 늦다"는 문제와 "스케일인이 안 된다"는 문제는 같은 설계에서 나오지만 해법이 반대입니다.** 전자는 구간을 줄여야 하고, 후자는 대부분 정상 동작이라 건드리면 안 됩니다.

---

## 4. 해법 — 구간별로 다른 수단을 씁니다

지연 구간마다 들을 수 있는 수단이 정해져 있습니다. 모든 구간에 한 가지 해법을 쓰려 하면 실패합니다.

### 4-1. 관측 구간(1·2) — 해상도를 올립니다

가장 먼저 할 일은 **상세 모니터링 활성화**입니다. 5분 → 1분. 비용이 붙지만 1구간을 80% 줄입니다.

더 내려야 하면 **고해상도 타깃 트래킹**이 있습니다. 정책에 `Period`를 60초 미만으로 지정하는 방식이고, 현재 지원되는 최소 간격은 **10초**입니다. 60보다 큰 period는 지원되지 않습니다 ([고해상도 지표 기반 타깃 트래킹](https://docs.aws.amazon.com/autoscaling/ec2/userguide/policy-creating-high-resolution-metrics.html)).

```json
{
  "TargetValue": 1000.0,
  "CustomizedMetricSpecification": {
    "MetricName": "OrderApiRequestsPerInstance",
    "Namespace": "OrderService",
    "Statistic": "Average",
    "Unit": "None",
    "Period": 10
  }
}
```

```bash
aws autoscaling put-scaling-policy \
  --auto-scaling-group-name order-api-asg \
  --policy-name order-api-highres-tracking \
  --policy-type TargetTrackingScaling \
  --target-tracking-configuration file://policy.json
```

조건이 둘 있습니다. 지표를 **지정한 period와 같거나 더 높은 해상도로 발행**해야 합니다 — 안 그러면 데이터 공백이 생기고, 공백은 알람을 `INSUFFICIENT_DATA`로 보냅니다. 그리고 그 상태에서는 **새 데이터가 들어올 때까지 스케일링이 아예 멈춥니다**. 또 고해상도 알람은 일반 CloudWatch 알람과 요금이 다릅니다.

지표 수학을 쓸 때 주의할 점이 있습니다. ASG 용량 지표(`GroupInServiceInstances`)는 1분 단위로만 발행되므로, 10초 지표와 나누면 period가 어긋납니다. 문서는 `FILL(m2, REPEAT)`로 빈 값을 직전 분의 값으로 채우라고 권합니다.

### 4-2. 기동 구간(3) — 부팅을 미리 끝내둡니다

이 구간은 짧게 만들거나, **미리 해두거나** 둘 중 하나입니다.

짧게 만드는 쪽은 평범합니다. 유저데이터로 하던 설치를 AMI에 구워 넣고, 앱이 받아오던 대용량 에셋을 이미지에 포함시킵니다.

미리 해두는 쪽이 **웜 풀(Warm Pool)**입니다. 초기화를 끝낸 인스턴스를 ASG 옆에 세워두고, 스케일아웃 때 거기서 꺼냅니다(warm start). 문서가 지목하는 대상은 "디스크에 대량의 데이터를 써야 해서 부팅이 유난히 오래 걸리는 애플리케이션"입니다.

```bash
aws autoscaling put-warm-pool \
  --auto-scaling-group-name order-api-asg \
  --pool-state Stopped \
  --min-size 2 \
  --max-group-prepared-capacity 12 \
  --instance-reuse-policy ReuseOnScaleIn=true
```

| 풀 상태 | 과금 대상 |
|---|---|
| `Stopped` | EBS 볼륨 + 연결된 EIP |
| `Hibernated` | EBS 볼륨(RAM 내용 저장 포함) + EIP |
| `Running` | 인스턴스 요금 전액 — 문서가 강력히 비권장 |

기본 풀 크기는 **ASG 최대 용량 − 희망 용량**입니다. desired 6 / max 10이면 웜 풀이 4대로 만들어집니다. 1000대 규모에서 max를 1500으로 잡아두면 웜 풀이 500대가 된다는 뜻이라, 큰 그룹에서는 `MaxGroupPreparedCapacity`로 상한을 따로 잡습니다.

함정이 둘 있습니다. ASG는 인스턴스가 웜 풀에 들어올 때 **유저데이터가 끝나기를 기다리지 않고** 정지·최대절전시킵니다. 그래서 라이프사이클 훅이 없으면 초기화가 덜 끝난 인스턴스가 그대로 투입될 수 있습니다. 그리고 웜 풀이 바닥나면 그대로 콜드 스타트로 떨어집니다 — 가용 영역 용량이 부족할 때도 마찬가지입니다.

### 4-3. 아예 기다리지 않습니다 — 예측 스케일링

반응의 지연을 줄이는 대신, 반응을 **먼저** 하는 방법입니다. 과거 데이터로 주기 패턴을 찾아 미리 늘립니다 ([예측 스케일링 동작](https://docs.aws.amazon.com/autoscaling/ec2/userguide/predictive-scaling-policy-overview.html)).

| 항목 | 값 |
|---|---|
| 예측 시작에 필요한 최소 데이터 | 24시간 |
| 분석 대상 기간 | 최근 최대 14일 |
| 예측 산출 | 향후 48시간, 1시간 단위 |
| 예측 갱신 주기 | 6시간 |
| 스케일인 | 하지 않음 (동적 스케일링 정책이 별도로 필요) |

처음 켜면 **forecast only** 모드로 동작합니다. 예측만 만들고 실제로 조절하지는 않으므로, 패턴이 맞는지 먼저 보고 나서 **forecast and scale**로 바꿉니다. 기본 동작은 매 정시에 그 시간대 예측값으로 조절하는 것이고, `SchedulingBufferTime`(콘솔의 **Pre-launch instances**)으로 더 일찍 띄워 부팅 시간을 벌 수 있습니다.

주의: 예측 스케일링에는 기본 워밍업이 적용되지 않습니다. 문서가 같은 페이지에서 기본 인스턴스 워밍업을 "강력히 권장"하는 이유가 이것입니다. 시작 시 리소스를 많이 먹는 앱이면 미리 띄운 인스턴스가 집계 지표를 튀게 만들고, 그 스파이크로 동적 정책이 또 늘립니다.

그리고 `MaxCapacityBreachBehavior`로 최대 용량 자동 증가를 켜는 선택은 신중해야 합니다. 문서 경고 그대로 — 한번 올라간 최대 용량은 **자동으로 내려오지 않고** 그게 새 기준이 됩니다.

주기가 명확하고 시점을 아는 트래픽(이벤트 오픈, 배치 윈도)이라면 예측보다 **예정된 작업(Scheduled Action)**이 더 정확합니다. 예측은 패턴을 추정하지만, 예정된 작업은 사람이 아는 사실을 그대로 넣습니다.

### 4-4. 지표를 선행 지표로 바꿉니다

CPU는 후행 지표입니다. 요청이 들어오고, 처리가 쌓이고, 그 다음에 CPU가 올라갑니다. `ALBRequestCountPerTarget`는 그보다 앞에서 움직입니다.

반대로 문서가 **쓰지 말라고 지목한** 지표도 있습니다. 용량에 비례해 변하지 않기 때문입니다.

- `RequestCount` — LB가 받은 총 요청 수. 인스턴스를 늘려도 값이 그대로입니다.
- `Latency` — 부하에 따라 오르지만 비례하지는 않습니다.
- SQS `ApproximateNumberOfMessagesVisible` — 큐 길이는 컨슈머 수에 비례하지 않습니다. 다만 **인스턴스당 메시지 수**로 가공하면 쓸 수 있습니다.

---

## 5. 쿠버네티스는 같은 문제를 어떻게 다루는가

HPA는 기본값이 훨씬 공격적입니다. 컨트롤 루프 주기가 `--horizontal-pod-autoscaler-sync-period` 기준 **15초**이고, 기본 동작은 이렇습니다 ([HPA 문서](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/)).

```yaml
behavior:
  scaleDown:
    stabilizationWindowSeconds: 300
    policies:
    - type: Percent
      value: 100
      periodSeconds: 15
  scaleUp:
    stabilizationWindowSeconds: 0
    policies:
    - type: Percent
      value: 100
      periodSeconds: 15
    - type: Pods
      value: 4
      periodSeconds: 15
    selectPolicy: Max
```

`scaleUp`의 안정화 창이 **0초**입니다. ASG의 300초와 대비됩니다. 반대로 `scaleDown`은 300초로 ASG와 같은 보수성을 갖습니다. 그리고 지표 비율이 1.0에서 **10%(0.1)** 이내면 아예 조정하지 않습니다 — `--horizontal-pod-autoscaler-tolerance` 기본값입니다.

그런데 여기에 함정이 있습니다. **파드가 15초에 늘어도 노드가 없으면 Pending입니다.** 클러스터 오토스케일러의 기본값은 전혀 공격적이지 않습니다 ([Cluster Autoscaler FAQ](https://github.com/kubernetes/autoscaler/blob/master/cluster-autoscaler/FAQ.md)).

| 설정 | 기본값 |
|---|---|
| `--scan-interval` | 10초 |
| `--max-node-provision-time` | 15분 |
| `--scale-down-unneeded-time` | 10분 |
| `--scale-down-delay-after-add` | 10분 |

동작 방식도 봐야 합니다. CA는 스케줄러가 배치하지 못해 `unschedulable` 조건이 붙은 파드를 스캔 주기마다 찾고, 기존 노드 그룹과 같은 노드를 추가하면 그 파드가 뜰 수 있는지 시뮬레이션합니다. 즉 **파드가 먼저 Pending이 되어야** 노드가 늘어납니다. EC2에서 지표 → 알람 → 인스턴스였던 단계가, 여기서는 지표 → 파드 → 노드로 바뀐 것입니다. 단계 수는 줄지 않았습니다.

이 구조에서 쓰는 수단은 **여유 노드를 미리 띄워두는 것**입니다. 우선순위를 낮게 준 더미 파드를 배치해 노드를 확보하면, 실제 파드가 그 파드를 밀어내고 즉시 실행됩니다. 웜 풀과 같은 아이디어를 스케줄러로 구현한 셈입니다.

<!-- TODO: 확인 필요 — Karpenter가 CA보다 노드 프로비저닝이 빠르다는 주장은 널리 보이지만, 검색된 수치(30~60초 대 2~5분 등)는 전부 벤더 블로그·튜토리얼이고 방법론이 공개된 독립 벤치마크를 찾지 못했습니다. 수치 인용은 보류합니다. 메커니즘 차이(CA는 노드 그룹 단위 스캔, Karpenter는 스케줄링 이벤트 기반)만 사실로 다룹니다. -->

---

## 6. 함정

**① 상세 모니터링을 끈 채로 공격적인 임계값을 잡습니다**
- **증상**: CPU 임계값을 50%까지 내렸는데도 스케일아웃이 5분 넘게 걸립니다. 정작 급증이 끝난 뒤에 인스턴스가 뜹니다.
- **원인**: 임계값은 2구간 문제이고, 막혀 있는 건 1구간입니다. 기본 5분 간격 지표로는 어떤 임계값도 5분보다 빠를 수 없습니다.
- **해법**: 임계값보다 먼저 상세 모니터링을 켭니다. 그래도 부족하면 10초 고해상도 지표로 내립니다.

**② 워밍업을 안 잡고 쿨다운만 늘립니다**
- **증상**: 진동을 막으려고 기본 쿨다운을 600초로 올렸는데 스케일아웃이 더 느려집니다.
- **원인**: 타깃 트래킹과 스텝 스케일링은 쿨다운을 기다리지 않고 즉시 스케일아웃할 수 있습니다. 대신 워밍업이 비어 있으면 **기본 쿨다운 값을 워밍업으로 대입**합니다. 쿨다운을 올린 것이 워밍업을 올린 결과가 됩니다.
- **해법**: `--default-instance-warmup`을 명시적으로 설정합니다. 300초에서 시작해 조정합니다. 참고로 AWS는 단순 스케일링과 쿨다운 자체를 권장하지 않습니다.

**③ 웜 풀을 라이프사이클 훅 없이 붙입니다**
- **증상**: 웜 풀을 붙였더니 오히려 5xx가 늘어납니다. 꺼낸 인스턴스가 바로 에러를 냅니다.
- **원인**: ASG는 유저데이터 완료를 기다리지 않고 정지시킵니다. 초기화 중간에 멈춘 인스턴스가 스케일아웃 때 그대로 투입됩니다.
- **해법**: 라이프사이클 훅으로 대기 상태를 만들고, 초기화 완료 후 직접 수명 주기 액션을 완료합니다. 재부팅 시 유저데이터를 다시 실행해야 하면 `cloud_final_modules`에 `[scripts-user, always]`를 넣습니다.

**④ 스케일인이 안 된다고 임계값을 건드립니다**
- **증상**: 트래픽이 빠졌는데 인스턴스가 한참 안 줄어 비용이 샙니다. CloudWatch 콘솔에서 `AlarmLow` 알람을 직접 수정합니다.
- **원인**: 타깃 트래킹 알람은 AWS가 소유합니다. 문서는 생성·수정·삭제를 금지하고, AWS가 필요할 때 교체·삭제한다고 명시합니다. 고친 알람은 조용히 덮어씁니다. 게다가 목표값보다 10% 이상 낮아져야 줄이는 것은 진동 방지 설계입니다.
- **해법**: 알람 대신 정책을 바꿉니다. 더 세밀한 제어가 필요하면 스텝 스케일링을 쓰거나, 타깃 트래킹의 스케일인만 비활성화하고 스케일인은 별도 정책으로 처리합니다.

**⑤ 혼합 인스턴스 그룹에 예측 스케일링을 겁니다**
- **증상**: 예측은 그럴듯한데 실제 용량이 계속 모자라거나 남습니다.
- **원인**: 예측 스케일링은 그룹이 **균질하고 모든 인스턴스 성능이 같다**고 가정합니다. vCPU 수가 다른 타입이 섞이면 CPU 기반 예측이, 네트워크 대역폭이 다른 타입이 섞이면 네트워크 기반 예측이 틀어집니다.
- **해법**: 혼합 그룹에서는 예측 스케일링을 피하거나, 인스턴스 성능 차이를 흡수하는 사용자 지표(요청 처리량 등)를 씁니다.

**⑥ 스케일아웃은 고쳤는데 교체 루프가 돕니다**
- **증상**: 지연을 다 줄였더니 이번엔 새로 뜬 인스턴스가 계속 종료되고 다시 뜹니다.
- **원인**: 헬스체크 그레이스 기간이 앱 기동 시간보다 짧습니다. `daily/day82-health-check.md`에서 다룬 문제입니다.
- **해법**: 그레이스 기간과 인스턴스 워밍업을 실제 기동 시간 기준으로 함께 맞춥니다. 두 값은 다른 기능이 쓰지만 같은 현실(앱이 준비되는 시점)을 가리킵니다.

---

## 7. 정리

늦는 이유를 한 줄로 쓰면 **"지표가 늦게 오고, 알람이 신중하고, 부팅에 시간이 걸리기 때문"**입니다. 세 원인에 각각 다른 수단이 붙습니다.

| 줄이려는 구간 | 수단 | 지불하는 것 |
|---|---|---|
| 지표 집계 | 상세 모니터링, 고해상도 지표 | CloudWatch 지표·알람 요금 |
| 알람 평가 | 선행 지표로 교체, 스텝 스케일링 | 직접 임계값을 설계하는 부담 |
| 인스턴스 기동 | AMI 베이킹, 웜 풀 | 이미지 관리 비용, EBS·EIP 상시 요금 |
| 반응 자체 | 예측 스케일링, 예정된 작업 | 패턴이 없으면 효과 없음, 과잉 프로비저닝 위험 |

그리고 어떤 수단을 다 써도 **0으로는 안 됩니다.** 급증 구간을 버티는 건 결국 평소 확보해둔 여유 용량입니다. 오토스케일링은 그 여유를 작게 유지하게 해주는 도구이지, 여유를 없애주는 도구가 아닙니다.

---

## 8. 참고자료

- [Target tracking scaling policies for Amazon EC2 Auto Scaling](https://docs.aws.amazon.com/autoscaling/ec2/userguide/as-scaling-target-tracking.html)
- [Create a target tracking policy using high-resolution metrics](https://docs.aws.amazon.com/autoscaling/ec2/userguide/policy-creating-high-resolution-metrics.html)
- [Set the default instance warmup for an Auto Scaling group](https://docs.aws.amazon.com/autoscaling/ec2/userguide/ec2-auto-scaling-default-instance-warmup.html)
- [Scaling cooldowns for Amazon EC2 Auto Scaling](https://docs.aws.amazon.com/autoscaling/ec2/userguide/ec2-auto-scaling-scaling-cooldowns.html)
- [Decrease latency for applications with long boot times using warm pools](https://docs.aws.amazon.com/autoscaling/ec2/userguide/ec2-auto-scaling-warm-pools.html)
- [How predictive scaling works](https://docs.aws.amazon.com/autoscaling/ec2/userguide/predictive-scaling-policy-overview.html)
- [How target tracking scaling for Application Auto Scaling works](https://docs.aws.amazon.com/autoscaling/application/userguide/target-tracking-scaling-policy-overview.html)
- [Health checks for Application Load Balancer target groups](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/target-group-health-checks.html)
- [Horizontal Pod Autoscaling — Kubernetes](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/)
- [Cluster Autoscaler FAQ](https://github.com/kubernetes/autoscaler/blob/master/cluster-autoscaler/FAQ.md)
- 관련 챕터: `daily/day82-health-check.md`, `daily/day76-alb-vs-nlb.md`
