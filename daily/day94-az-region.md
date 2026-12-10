# 멀티 AZ가 선택이 아닌 이유 — 가용 영역이 격리하는 장애와 격리하지 못하는 장애

## 1. 핵심 개념 — AZ는 "같이 죽는 범위"를 자르는 선입니다

리전(Region)은 지리적으로 분리된 영역이고, 가용 영역(AZ, Availability Zone)은 **한 리전 안의 격리된 위치**입니다. 정의 자체는 심심하지만, AWS가 밝힌 물리적 속성을 보면 이 선이 어디에 그어졌는지가 드러납니다.

- 각 AZ는 "독립적인 전원, 냉각, 물리 보안"을 가집니다.
- AZ끼리는 "의미 있는 거리, 수 킬로미터" 떨어져 있고, 동시에 "모두 서로 100km(60마일) 안에" 있습니다.
- 그 거리에서도 "네트워크 성능이 AZ 간 동기 복제를 수행하기에 충분"합니다. ([AWS 글로벌 인프라 — 리전과 AZ](https://aws.amazon.com/about-aws/global-infrastructure/regions_az/))

이 세 줄은 하나의 공학적 타협입니다. **같은 사고로 함께 죽지 않을 만큼 멀고, 동기 복제가 성립할 만큼 가깝게.** AZ는 마케팅 용어가 아니라 이 타협의 결과물입니다.

> 그래서 단일 AZ 구성은 "조금 덜 안전한 선택"이 아니라 **다른 등급의 상품**입니다. EC2 SLA는 인스턴스 하나에 월 가동률 99.5%를 약속하고, 두 개 이상의 AZ에 걸쳐 띄운 구성에는 99.99%를 약속합니다. 리전 단위 장애의 정의도 "같은 리전의 **두 개 이상 AZ**에 배포된 모든 실행 중 인스턴스가 동시에 외부 연결을 잃는 것"입니다 ([AWS Compute SLA](https://aws.amazon.com/compute/sla/)). 30일을 한 달로 치면 99.5%는 **3시간 36분**, 99.99%는 **4분 19초**입니다. 숫자가 아니라 자리수가 다릅니다.

이 문서가 답하는 질문은 하나입니다. **멀티 AZ로 실제로 사는 보장은 무엇이고, 사지 못하는 보장은 무엇인가.**

---

## 2. 구조 — AZ에 묶이는 것과 리전에 걸치는 것

멀티 AZ 설계의 절반은 "내가 쓰는 리소스가 AZ 단위인지 리전 단위인지"를 아는 것입니다. 여기를 틀리면 "멀티 AZ로 깔았는데 AZ 하나 죽고 전체가 멈췄다"가 됩니다.

| 리소스 | 범위 | 의미 |
|---|---|---|
| VPC | 리전 | 여러 AZ에 걸칩니다 |
| 서브넷 | **AZ 1개** | "각 서브넷은 완전히 하나의 AZ 안에 있어야 하며 영역에 걸칠 수 없습니다" |
| EC2 인스턴스 / EBS 볼륨 | AZ 1개 | 볼륨은 다른 AZ의 인스턴스에 붙지 않습니다 |
| ALB/NLB 노드 | AZ별로 1개씩 | 활성화한 AZ마다 노드가 생깁니다 |
| NAT Gateway | AZ 1개 | AZ별로 따로 둬야 합니다 |
| RDS DB 인스턴스 | AZ 1개 | Multi-AZ는 "다른 AZ의 standby"를 추가하는 것 |
| S3 / DynamoDB | 리전 | AZ를 직접 고르지 않습니다 |

서브넷의 AZ 고정은 Auto Scaling 문서가 직접 못 박습니다 — "각 서브넷은 완전히 하나의 가용 영역 안에 있어야 하며 영역에 걸칠 수 없습니다" ([Auto Scaling과 AZ 분산](https://docs.aws.amazon.com/autoscaling/ec2/userguide/auto-scaling-benefits.html)). 그래서 **멀티 AZ의 최소 단위는 "서브넷을 AZ 수만큼 만드는 것"** 입니다. 서브넷 하나에 전부 넣고 ASG만 키우면 AZ는 하나입니다.

### 2-1. `us-east-1a`는 계정마다 다른 곳일 수 있습니다

여기가 실무에서 조용히 사고를 냅니다. AWS는 이렇게 적습니다.

> 2025년 11월 이전에 생성된 계정의 경우, 오래된 리전에서는 AZ를 계정마다 독립적으로 코드에 매핑합니다. 예를 들어 내 계정의 `us-east-1a`는 다른 계정의 `us-east-1a`와 같은 물리적 위치가 아닐 수 있습니다. 2025년 11월부터 생성된 계정은 동일한 매핑을 받습니다. ([AWS Availability Zones](https://docs.aws.amazon.com/global-infrastructure/latest/regions/aws-availability-zones.html))

물리적 위치를 가리키는 식별자는 **AZ ID**입니다. `use1-az1`, `apne2-az3` 같은 형태로, 모든 계정에서 같은 장소를 의미합니다. AWS 상태 페이지가 "USE1-AZ4 영향"이라고 공지하면 내 계정에서 그게 어느 글자인지 그 자리에서 확인해야 합니다.

```bash
aws ec2 describe-availability-zones \
  --filters Name=zone-type,Values=availability-zone \
  --region ap-northeast-2 \
  --query "AvailabilityZones[].{ZoneName:ZoneName,ZoneId:ZoneId}"
```

같은 문서가 하나 더 경고합니다. AZ가 커지면서 확장이 제약될 수 있고(constrained AZ), 그러면 "해당 AZ에 이미 리소스가 있지 않은 한" 새 리소스 생성이 막힐 수 있습니다. **계정마다 쓸 수 있는 AZ 개수가 다를 수 있다**는 뜻이고, 그래서 IaC에 AZ를 하드코딩하면 다른 계정에서 깨집니다.

---

## 3. 흐름 — AZ 하나가 빠질 때 실제로 일어나는 일

### 3-1. 코드로 보는 구성

AZ 목록을 하드코딩하지 않고 조회해서 쓰는 게 기본입니다.

```hcl
# aws_vpc.main, aws_launch_template.order_api, aws_lb_target_group.order_api,
# aws_db_subnet_group.orders, aws_security_group.db 정의는 생략

data "aws_availability_zones" "available" {
  state = "available"
  filter {
    name   = "zone-type"
    values = ["availability-zone"]
  }
}

locals {
  # 앞 3개 AZ만 사용. 서브넷 CIDR을 AZ 수에 맞춰 자동 분할
  azs = slice(data.aws_availability_zones.available.names, 0, 3)
}

resource "aws_subnet" "app" {
  count             = length(local.azs)
  vpc_id            = aws_vpc.main.id
  availability_zone = local.azs[count.index]
  cidr_block        = cidrsubnet("10.0.0.0/16", 8, count.index + 10)

  tags = { Name = "app-${local.azs[count.index]}" }
}

resource "aws_autoscaling_group" "order_api" {
  name                = "order-api"
  vpc_zone_identifier = aws_subnet.app[*].id   # 3개 AZ 전부
  min_size            = 6                       # AZ당 2대 — 근거는 5절
  max_size            = 18
  desired_capacity    = 6
  target_group_arns   = [aws_lb_target_group.order_api.arn]
  health_check_type   = "ELB"

  launch_template {
    id      = aws_launch_template.order_api.id
    version = "$Latest"
  }
}

resource "aws_db_instance" "orders" {
  identifier             = "orders"
  engine                 = "postgres"
  instance_class         = "db.m6g.large"
  allocated_storage      = 100
  multi_az               = true                 # standby를 다른 AZ에
  db_subnet_group_name   = aws_db_subnet_group.orders.name
  vpc_security_group_ids = [aws_security_group.db.id]
  skip_final_snapshot    = false
  final_snapshot_identifier = "orders-final"
}
```

ASG는 "활성화된 각 AZ에 동일한 수의 인스턴스를 유지하려 시도"하고, 인스턴스가 가장 적은 AZ에 먼저 띄웁니다. 실패하면 다른 AZ에서 성공할 때까지 시도합니다 ([인스턴스 분산](https://docs.aws.amazon.com/autoscaling/ec2/userguide/auto-scaling-benefits.html)). AZ 하나가 죽으면 분산이 깨진 상태로 운영되고, **AZ가 복구되면 ASG가 자동으로 재균형**을 맞춥니다 — 새 인스턴스를 먼저 띄운 뒤 기존 것을 종료하는 순서이고, 이때 최대 용량을 "10% 또는 1대 중 큰 쪽"만큼 일시적으로 초과할 수 있습니다.

### 3-2. 실행 흐름 — AZ-a 전원 상실

```
AZ-a 전원 상실
  → [웹 계층] ALB의 AZ-a 노드 타깃이 unhealthy → 트래픽은 AZ-b/c 노드로
  → [DB 계층] RDS가 primary 장애 감지 → standby 승격 → DNS 레코드 교체
  → [앱] 커넥션 풀의 기존 커넥션 전부 끊김 → 재연결
```

계층별로 걸리는 시간이 다릅니다.

| 계층 | 전환 방식 | 공식 문서가 밝힌 시간 |
|---|---|---|
| ALB/NLB | 헬스체크 실패 → 해당 타깃 제외 | 헬스체크 설정에 따름 (day82-health-check.md) |
| ALB DNS | 노드 IP 교체 | DNS TTL **60초** |
| RDS Multi-AZ **DB 인스턴스** | standby 동기 승격 | "일반적으로 **60~120초**" |
| RDS Multi-AZ **DB 클러스터** | reader 2대 중 하나 승격 | "일반적으로 **35초 미만**" |

RDS 인스턴스 배포의 60~120초는 조건부입니다 — "대규모 트랜잭션이나 긴 복구 과정은 페일오버 시간을 늘릴 수 있습니다" ([Multi-AZ 페일오버](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.Failover.html)). 커밋 안 된 큰 트랜잭션을 돌리는 중이면 2분이 넘습니다.

DB 클러스터 배포는 구조가 다릅니다. 3개 AZ에 writer 1대 + reader 2대이고, **반동기(semisynchronous) 복제**라 "최소 하나의 reader로부터 확인을 받아야 커밋"됩니다. reader가 읽기 트래픽도 처리합니다 ([Multi-AZ DB 클러스터](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/multi-az-db-clusters-concepts.html)). 대신 페일오버 시간이 복제 지연에 묶입니다 — 남은 reader가 미적용 트랜잭션을 다 적용해야 승격되기 때문입니다.

---

## 4. 특징 — 사는 것과 내는 값

### 4-1. 사는 것

AZ 단위의 **물리적 사고**를 격리합니다. 전원, 냉각, 특정 데이터센터 네트워크. AWS가 공개한 2012년 6월 29일 US-EAST-1 전원 장애 요약이 이 범위를 선명하게 보여줍니다 — 리전에는 "10개 이상의 데이터센터가 여러 AZ로 구성"되어 있고, 영향받은 AZ를 받치던 데이터센터 두 곳 중 **한 곳만** 발전기 전환에 실패했습니다. 그리고 "US East-1 리전의 다른 가용 영역은 정상적으로 계속 작동했습니다" ([2012-06-29 이벤트 요약](https://aws.amazon.com/message/67457/)).

### 4-2. 내는 값 — 지연, 요금, 복잡도

**쓰기 지연이 올라갑니다.** RDS 문서가 직접 적습니다 — "Multi-AZ DB 인스턴스 배포를 사용하는 DB 인스턴스는 Single-AZ 배포에 비해 쓰기 및 커밋 지연이 증가할 수 있습니다. 동기 데이터 복제 때문입니다" ([Multi-AZ DB 인스턴스 배포](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZSingleStandby.html)). 100km 떨어진 곳의 ACK를 기다리는 값입니다.

**AZ를 넘는 트래픽에 요금이 붙습니다.** VPC 요금 페이지는 피어링 연결에 대해 "같은 리전 내에서 AZ를 넘는 데이터는 $0.01/GB로 과금"되며 **"In"과 "Out" 양방향 모두** 과금한다고 명시합니다 ([Amazon VPC 요금](https://aws.amazon.com/vpc/pricing/)). AWS 아키텍처 블로그도 일반 AZ 간 전송을 동일 단가의 양방향 과금(`$0.01/GB in + $0.01/GB out`)으로 정리합니다 ([공통 아키텍처의 데이터 전송 비용](https://aws.amazon.com/blogs/architecture/overview-of-data-transfer-costs-for-common-architectures/)).

<!-- TODO: 확인 필요 — 일반 EC2 간 AZ 횡단 전송의 단가는 EC2 On-Demand 요금 페이지의 "Data Transfer within the same AWS Region" 항목이 1차 출처입니다. 해당 섹션이 스크립트로 렌더링되어 본문 확인이 불가했습니다. 예산을 잡기 전에 콘솔의 Pricing Calculator 또는 해당 페이지에서 리전별 단가를 직접 확인하십시오. -->

규모가 붙으면 이 항목이 의외로 큽니다. 서비스 간 호출이 AZ를 무작위로 넘나들면 내부 트래픽의 약 2/3가 과금 대상이 됩니다(3 AZ 균등 분산 가정). day58-cloud-cost-basics.md에서 다룬 "안 보이는 요금"의 전형입니다.

### 4-3. 사지 못하는 것 — 리전 장애와 컨트롤 플레인

멀티 AZ는 **리전 범위의 논리적 장애**를 막지 못합니다. 2025년 10월 19일 이벤트가 그 예입니다. 근본 원인은 "DynamoDB DNS 관리 시스템의 잠재적 경합 조건"이었고, 이것이 "서비스 리전 엔드포인트에 대한 잘못된 빈 DNS 레코드"를 만들었습니다 ([2025-10-19 이벤트 요약](https://aws.amazon.com/message/101925/)). **리전 엔드포인트**가 대상이므로 AZ를 몇 개 쓰든 무관합니다.

두 번째로, AZ 장애 때 컨트롤 플레인이 같이 느려집니다. 2012년 요약은 이 부분을 솔직하게 적습니다 — "EC2와 EBS의 컨트롤 플레인이 전원 장애로 심각한 영향을 받았습니다." 전원 복구 후에는 버그로 스케일링 요청이 폭주해 "요청이 갑자기 몰려 컨트롤 플레인에 백로그가 쌓이기 시작"했고, 결과적으로 "ELB 서비스가 새 요청을 빠르게 처리하지 못한 것이 잃어버린 EC2 용량을 교체하려던 많은 고객의 복구를 지연시켰습니다."

정리하면 이렇습니다. **AZ가 죽는 순간이 바로 "새 인스턴스를 띄우기 가장 어려운 순간"입니다.** 이게 다음 절의 전제입니다.

---

## 5. 이 구성이 지키는 원칙 — 정적 안정성(Static Stability)

AWS Builders' Library는 이 원칙을 한 문장으로 정의합니다 — "정적으로 안정적인 설계에서는 의존성이 손상되어도 전체 시스템이 계속 동작합니다." 그리고 반응에 의존하는 설계를 이렇게 평가합니다 — "장애가 일어나기 전에 준비되어 있는 것이 아니라 일어나는 대로 반응하는 데 의존하므로 효과가 떨어집니다" ([Static stability using Availability Zones](https://builder.aws.com/content/3K9SiqiJ369TGkkGzqPM95BuYWI/static-stability-using-availability-zones)).

같은 문서가 3 AZ 기준의 용량 수치를 제시합니다 — "세 개의 가용 영역을 사용할 때 우리는 **50% 과프로비저닝**합니다. 각 AZ는 부하 테스트한 수준의 **66%**로만 동작합니다."

### 5-1. 2 AZ와 3 AZ의 산술

출처가 준 수치는 3 AZ뿐입니다. 2 AZ는 같은 규칙("어느 AZ 하나가 빠져도 전체 부하를 감당")을 산술로 풀면 나옵니다. 아래는 인용이 아니라 **유도**입니다.

| AZ 수 | 평상시 AZ당 부하 | AZ 하나 상실 후 AZ당 부하 | 필요한 과프로비저닝 |
|---:|---:|---:|---:|
| 2 | 50% | 100% | **+100%** |
| 3 | 33% | 50% | +50% |
| 4 | 25% | 33% | +33% |

2 AZ는 "AZ 하나를 잃어도 버틴다"를 지키려면 용량을 두 배로 들고 있어야 합니다. 3 AZ는 1.5배입니다. **AZ를 하나 더 늘리는 쪽이 용량을 두 배로 드는 쪽보다 싼 지점**이 여기서 생깁니다. 이것이 많은 레퍼런스 아키텍처가 3 AZ를 기본으로 두는 이유입니다.

### 5-2. 원칙을 어긴 구성 ❌

```hcl
# ❌ 2개 AZ, 각 AZ 1대. "장애 나면 오토스케일링이 띄워줄 것"
resource "aws_autoscaling_group" "order_api" {
  vpc_zone_identifier = [aws_subnet.app_a.id, aws_subnet.app_b.id]
  min_size            = 2
  desired_capacity    = 2
  max_size            = 10
}
```

AZ-a가 죽으면 남는 건 1대이고, 그 1대가 전체 부하를 받습니다. 그리고 보충 인스턴스는 4절에서 본 "컨트롤 플레인이 가장 느린 순간"에 요청됩니다. 오토스케일링이 반응하는 데 걸리는 시간은 day88-autoscaling.md에서 구간별로 쪼갰습니다 — 지표 집계만 기본 5분입니다.

### 5-3. 원칙을 지킨 구성 ✔️

```hcl
# ✔️ 3개 AZ, AZ당 2대. AZ 하나를 잃어도 4대가 남아 피크를 감당
resource "aws_autoscaling_group" "order_api" {
  vpc_zone_identifier = aws_subnet.app[*].id   # 3 AZ
  min_size            = 6                       # 피크 소요 4대 기준 × 1.5
  desired_capacity    = 6
  max_size            = 18
}
```

`min_size`는 "AZ 하나가 빠진 뒤에도 피크를 감당할 수 있는 수"에서 거꾸로 계산합니다. **평상시 적정 대수가 아니라 장애 시 생존 대수가 기준입니다.**

AWS도 같은 말을 자동화 기능 문서에서 반복합니다. ARC 영역 자동 전환(zonal autoshift)은 활성화 전에 이렇게 요구합니다 — "애플리케이션 리소스 용량을 리전의 모든 AZ에 **미리 스케일**하기를 강력히 권장합니다. 자동 전환이나 연습 실행이 시작될 때 온디맨드 스케일링에 의존해서는 안 됩니다." 이유도 명시합니다 — "영역 자동 전환은 연습 실행을 포함해 독립적으로 동작하며 오토스케일링 작업이 끝나기를 기다리지 않습니다" ([ARC 영역 자동 전환](https://docs.aws.amazon.com/r53recovery/latest/dg/arc-zonal-autoshift.html)).

이 기능은 연습 실행(practice run)이 **필수**입니다. 주 1회, 약 30분간 실제로 한 AZ에서 트래픽을 빼봅니다. "AZ 하나 없이도 정상 동작하는가"를 선언이 아니라 측정으로 확인시키는 설계입니다.

---

## 6. 함정

### 6-1. 서브넷은 두 개인데 AZ는 하나

- **증상**: 콘솔에서 ALB를 만들려는데 "최소 두 개의 서브넷" 오류가 계속 납니다. 또는 RDS 생성 시 DB 서브넷 그룹이 거부됩니다.
- **원인**: 서브넷을 두 개 만들었지만 `availability_zone`이 같습니다. ALB는 "최소 두 개 이상의 AZ를 활성화해야 하는 **요구사항**"입니다 ([ELB 동작 방식](https://docs.aws.amazon.com/elasticloadbalancing/latest/userguide/how-elastic-load-balancing-works.html)).
- **해법**: 서브넷 개수가 아니라 AZ 개수를 셉니다. `aws ec2 describe-subnets --query "Subnets[].AvailabilityZone"`로 중복을 확인합니다.

### 6-2. NLB는 교차 영역 분산이 꺼진 채로 출발합니다

- **증상**: AZ별 인스턴스 수가 다른데 특정 AZ의 인스턴스만 CPU가 치솟습니다.
- **원인**: "Network Load Balancer와 Gateway Load Balancer는 교차 영역 로드 밸런싱이 **기본적으로 비활성화**"됩니다. ALB는 로드 밸런서 수준에서 항상 켜져 있고 타깃 그룹 수준에서만 끌 수 있습니다. 끈 상태에서는 각 노드가 자기 AZ 타깃에만 분배하므로, AZ-a에 2대 / AZ-b에 8대면 AZ-a 타깃은 각 25%, AZ-b 타깃은 각 6.25%를 받습니다 ([교차 영역 로드 밸런싱](https://docs.aws.amazon.com/elasticloadbalancing/latest/userguide/how-elastic-load-balancing-works.html)).
- **해법**: NLB를 쓰면 교차 영역 분산을 켜거나(AZ 간 전송 요금 발생), AZ별 타깃 수를 반드시 균등하게 유지합니다. ALB/NLB 선택은 day76-alb-vs-nlb.md를 참고합니다.

### 6-3. standby로 읽기를 보내려는 시도

- **증상**: Multi-AZ를 켰으니 읽기 부하가 분산될 줄 알았는데 primary 부하가 그대로입니다. standby의 엔드포인트를 찾을 수도 없습니다.
- **원인**: 설계상 불가입니다. RDS 문서가 명시합니다 — "고가용성 옵션은 읽기 전용 시나리오를 위한 확장 솔루션이 아닙니다. standby 복제본으로 읽기 트래픽을 처리할 수 없습니다."
- **해법**: 읽기 확장은 읽기 복제본(read replica) 또는 Multi-AZ **DB 클러스터**로 합니다. 두 가지는 다른 기능입니다 — 전자는 비동기 복제라 지연된 데이터를 읽고, 후자는 reader가 페일오버 대상이면서 읽기도 받습니다.

### 6-4. 페일오버는 끝났는데 애플리케이션은 옛 IP를 씁니다

- **증상**: RDS 이벤트에 `Multi-AZ instance failover completed`가 찍혔는데 앱은 계속 연결 타임아웃입니다. 재시작하면 즉시 복구됩니다.
- **원인**: 페일오버는 DNS 레코드를 바꿔 standby를 가리키게 합니다. 그런데 JVM은 DNS 조회 결과를 캐시하고, "일부 Java 구성에서는 기본 TTL이 JVM을 재시작할 때까지 DNS 항목을 절대 갱신하지 않도록 설정"되어 있습니다.
- **해법**: `networkaddress.cache.ttl`을 60초 이하로 둡니다. AWS 권고치도 "60초 이하"입니다.

```java
// 애플리케이션 초기화 코드, 네트워크 연결 수립 전에 실행
java.security.Security.setProperty("networkaddress.cache.ttl", "60");
```

페일오버가 끝나면 기존 커넥션은 전부 끊기므로, HikariCP 같은 커넥션 풀에 유효성 검사와 재시도 설정이 함께 필요합니다.

### 6-5. NAT Gateway를 AZ 하나에만 둡니다

- **증상**: 평상시엔 아무 문제 없습니다. AZ-a가 죽는 날, AZ-b/c의 인스턴스까지 외부 통신이 전부 끊깁니다.
- **원인**: NAT Gateway는 AZ 단위 리소스입니다. AZ-a에 하나만 두고 프라이빗 서브넷 세 개의 라우팅 테이블이 모두 그것을 가리키면, 멀티 AZ 구성의 외부 egress 경로는 단일 장애점입니다. 평상시에도 AZ 간 전송 요금이 붙습니다 — VPC 요금 페이지는 "NAT 게이트웨이와 EC2 인스턴스가 서로 다른 AZ에 있으면 데이터 전송 요금이 발생합니다"라고 적습니다.
- **해법**: AZ마다 NAT Gateway를 하나씩 두고, 라우팅 테이블도 AZ별로 분리해 같은 AZ의 NAT를 가리키게 합니다. 라우팅 테이블이 퍼블릭/프라이빗을 결정하는 구조는 day04-vpc-subnet.md에서 다뤘습니다.

### 6-6. 멀티 AZ 웹 계층 + 단일 AZ 의존성

- **증상**: EC2는 3 AZ에 깔려 있는데 특정 AZ 장애 때 에러율이 전체적으로 올라갑니다. 전체 지표는 "약간 나쁨"이라 알림 임계값을 넘지 않습니다.
- **원인**: 웹 계층만 분산하고 뒤의 단일 AZ 의존성(단일 AZ ElastiCache, 단일 AZ에만 배치한 배치/컨슈머 워커, 자체 구축 Redis 1대)을 남겨둔 경우입니다. 전체 집계 지표는 건강한 AZ의 정상 응답에 희석되어 신호를 숨깁니다.
- **해법**: 의존성 목록을 뽑아 각각의 AZ 범위를 적습니다. 그리고 지표에 **AZ 차원(dimension)을 붙여** AZ별로 에러율·지연을 봅니다. 전체 평균만 보면 AZ 하나가 반쯤 고장난 상태를 끝까지 못 봅니다. 에러 예산 관점의 알림 설계는 day90-slo-error-budget.md를 참고합니다.

> ⚠️ AZ 장애는 깨끗하게 꺼지지 않는 경우가 더 많습니다. ELB 문서도 "여러 인프라 문제가 서비스에 영향을 줄 때 AWS가 영역별 로드 밸런서 IP를 DNS에서 사전에 제거"한다고 적고, ARC 문서는 "ARC는 개별 리소스의 상태를 검사하지 않는다"고 명시합니다. 즉 **판정 주체가 AWS 텔레메트리이고, 내 리소스의 건강 상태와 일치하지 않을 수 있습니다.** AZ별 관측 지표를 내가 따로 갖고 있어야 "지금 빼야 하는가"를 판단할 수 있습니다.

---

## 7. 정리

멀티 AZ가 선택이 아닌 이유는 가용성 숫자 때문이 아닙니다. **단일 AZ 구성에는 "AZ 하나를 잃는 시나리오"에 대한 복구 계획을 세울 자리가 없기 때문**입니다. 그리고 멀티 AZ를 켠 것만으로는 아무것도 사지 못합니다. 실제로 사는 것은 세 가지를 갖췄을 때입니다.

1. **AZ 수만큼의 서브넷과, AZ 수만큼의 AZ 단위 리소스**(NAT Gateway, 워커, 캐시)
2. **AZ 하나가 빠진 상태를 기준으로 계산한 최소 용량** — 장애 중에 띄우는 것에 의존하지 않습니다
3. **AZ별로 쪼갠 관측 지표** — 전체 평균은 AZ 하나의 고장을 숨깁니다

---

## 8. 참고자료

- [AWS 글로벌 인프라 — 리전과 가용 영역](https://aws.amazon.com/about-aws/global-infrastructure/regions_az/)
- [AWS Availability Zones — AZ ID와 계정별 매핑](https://docs.aws.amazon.com/global-infrastructure/latest/regions/aws-availability-zones.html)
- [Amazon EC2 — 리전과 영역](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-regions-availability-zones.html)
- [AWS Compute SLA](https://aws.amazon.com/compute/sla/)
- [Static stability using Availability Zones (AWS Builders' Library)](https://builder.aws.com/content/3K9SiqiJ369TGkkGzqPM95BuYWI/static-stability-using-availability-zones)
- [RDS Multi-AZ DB 인스턴스 배포](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZSingleStandby.html) / [페일오버](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.Failover.html)
- [RDS Multi-AZ DB 클러스터](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/multi-az-db-clusters-concepts.html) / [페일오버](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/multi-az-db-clusters-concepts-failover.html)
- [ELB 동작 방식 — 교차 영역 로드 밸런싱과 영역 전환](https://docs.aws.amazon.com/elasticloadbalancing/latest/userguide/how-elastic-load-balancing-works.html)
- [ARC 영역 자동 전환](https://docs.aws.amazon.com/r53recovery/latest/dg/arc-zonal-autoshift.html)
- [EC2 Auto Scaling — AZ 분산과 재균형](https://docs.aws.amazon.com/autoscaling/ec2/userguide/auto-scaling-benefits.html)
- [Amazon VPC 요금](https://aws.amazon.com/vpc/pricing/)
- AWS 이벤트 요약: [2012-06-29 US-EAST-1 전원 장애](https://aws.amazon.com/message/67457/) / [2025-10-19 DynamoDB 장애](https://aws.amazon.com/message/101925/)
- 관련 챕터: day04-vpc-subnet.md, day76-alb-vs-nlb.md, day82-health-check.md, day88-autoscaling.md, day90-slo-error-budget.md, day58-cloud-cost-basics.md
