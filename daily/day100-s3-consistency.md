# 강한 일관성이 생겼는데도 S3가 파일시스템이 아닌 이유 — 보장의 단위는 "키 하나, 호출 한 번"입니다

## 1. 핵심 개념 — 무엇이 강하게 일관적인가

2020년 12월, S3는 모든 리전에서 객체 PUT·DELETE에 대해 **강한 읽기-쓰기 일관성(strong read-after-write consistency)** 을 제공하기 시작했습니다([AWS News Blog](https://aws.amazon.com/blogs/aws/amazon-s3-update-strong-read-after-write-consistency/)). 그 전까지는 새 객체만 즉시 읽혔고, 덮어쓰기와 삭제는 최종 일관성이었습니다. EMRFS Consistent View나 S3Guard 같은 외부 일관성 레이어가 존재했던 이유입니다.

공식 문서가 보장하는 범위는 명확합니다([Amazon S3 data consistency model](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html#ConsistencyModel), 2026년 12월 확인).

- `PUT` 성공 응답을 받은 뒤 시작된 `GET`·`LIST`는 그 데이터를 돌려줍니다. 새 객체·덮어쓰기·삭제 모두 해당합니다.
- `LIST`도 강하게 일관적입니다. 지운 객체는 바로 다음 목록에서 사라집니다.
- 한 키에 대한 갱신은 원자적입니다. 쓰는 중에 읽으면 **옛 데이터 아니면 새 데이터**이고, 섞인 바이트는 나오지 않습니다.

> 문제는 이 발표가 현장에서 "이제 S3를 파일시스템처럼 써도 된다"로 번역됐다는 점입니다. 강한 일관성이 메운 것은 **"내가 쓴 것을 내가 바로 읽을 수 있는가"** 하나뿐입니다. 파일시스템이 공짜로 주던 디렉터리·원자적 rename·부분 수정·락은 하나도 생기지 않았습니다. 그래서 깨지는 코드는 일관성 때문에 깨지지 않습니다. **파일시스템을 전제로 쓴 설계가 그대로 남아 있어서** 깨집니다.

이 문서가 답하는 질문은 하나입니다 — **S3가 강하게 일관적인데도 파일시스템처럼 다루면 무엇이 깨지는가.** 키 설계·presigned URL·라이프사이클 같은 첫 결정은 `day70-s3-basic-patterns.md`에 있습니다.

---

## 2. 파일시스템이 공짜로 주던 것 중 S3가 주지 않는 네 가지

### 2-1. 디렉터리 — prefix는 경로가 아니라 문자열의 앞부분입니다

S3는 `/`를 특수문자로 취급하지 않습니다. prefix가 `/`로 끝날 필요도 없습니다([성능 가이드](https://docs.aws.amazon.com/AmazonS3/latest/userguide/optimizing-performance.html)). 콘솔의 트리는 `ListObjectsV2`에 `delimiter=/`를 넘겨 공통 접두사를 `CommonPrefixes`로 접어 보여주는 화면일 뿐입니다.

여기서 나오는 비대칭이 하나 있습니다. 응답의 1,000개 상한을 셀 때 **접힌 공통 접두사 하나는 1개로 계산됩니다**([prefix 사용 문서](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-prefixes.html)). `orders/`라는 한 줄 뒤에 객체 수백만 개가 있을 수 있다는 뜻입니다. 화면에서 "폴더 3개"로 보이는 것을 코드가 "항목 3개"로 읽으면, 그 아래를 전부 처리한다고 믿는 배치가 아무것도 처리하지 않습니다.

반대 방향의 함정도 있습니다. 콘솔에서 폴더를 만들면 S3는 **이름 뒤에 `/`가 붙은 0바이트 객체**를 실제로 하나 만듭니다([folders 문서](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-folders.html)). 이 마커는 `ListObjectsV2` 결과에 객체로 들어옵니다. 목록을 돌며 다운로드하는 코드는 여기서 0바이트 파일을 하나 받거나, 키가 `/`로 끝나 로컬 경로 생성에 실패합니다.

### 2-2. 원자적 이름 바꾸기 — rename은 copy + delete입니다

범용 버킷에 `RenameObject`는 없습니다. 키를 바꾸는 방법은 복사 후 원본 삭제뿐이고, 요청은 객체당 2회입니다. 10만 개짜리 prefix를 옮기면 20만 요청이고, 그 20만 요청은 **하나의 트랜잭션이 아닙니다.** 중간에 프로세스가 죽으면 일부는 새 위치에, 일부는 옛 위치에, 일부는 양쪽에 있습니다.

파일시스템에서 `mv`는 원자적이기 때문에, "임시 경로에 다 쓰고 마지막에 rename" 패턴이 성립합니다. S3에서는 이 패턴이 성립하지 않습니다. 같은 효과가 필요하면 **이름이 아니라 포인터를 바꿔야 합니다.** 데이터는 `snapshots/<생성시각>/...` 처럼 불변 경로에 쓰고, "현재 유효한 스냅샷이 무엇인가"만 한 키(또는 DB 한 행)로 가리킵니다. 그러면 전환은 키 하나에 대한 `PUT` 한 번이 되고, 그건 원자적입니다.

```java
// ✔️ 이름을 바꾸지 않고, "현재 버전"을 가리키는 키 하나만 교체합니다
public void publishSnapshot(String snapshotId, byte[] catalogBody) {
    String dataKey = "snapshots/" + snapshotId + "/catalog.json";
    s3.putObject(PutObjectRequest.builder().bucket(BUCKET).key(dataKey).build(),
            RequestBody.fromBytes(catalogBody));

    // 포인터 교체는 키 하나에 대한 PUT 한 번 — 읽는 쪽은 옛 값 아니면 새 값만 봅니다
    s3.putObject(PutObjectRequest.builder()
                    .bucket(BUCKET).key("snapshots/CURRENT").build(),
            RequestBody.fromString(snapshotId, UTF_8));
}

public byte[] readCurrentCatalog() {
    String snapshotId = s3.getObjectAsBytes(GetObjectRequest.builder()
            .bucket(BUCKET).key("snapshots/CURRENT").build()).asUtf8String();

    return s3.getObjectAsBytes(GetObjectRequest.builder()
            .bucket(BUCKET)
            .key("snapshots/" + snapshotId + "/catalog.json")
            .build()).asByteArray();
}
```

포인터를 읽고 데이터를 읽는 사이에 포인터가 또 바뀌어도, 옛 스냅샷 경로는 그대로 남아 있으므로 읽기가 깨지지 않습니다. 옛 스냅샷은 라이프사이클이나 별도 정리 배치로 지웁니다 — **쓰는 쪽이 지우면 읽는 중인 클라이언트를 깨뜨립니다.**

### 2-3. 부분 수정과 append — 1바이트를 고치려면 전체를 다시 올립니다

범용 버킷의 객체는 불변입니다. 중간 오프셋에 쓰는 API도, 뒤에 덧붙이는 API도 없습니다. 로그를 S3 객체에 이어 붙이는 설계는 애초에 불가능하고, "읽어서 → 고쳐서 → 전체를 다시 PUT" 외에 길이 없습니다. 이 왕복 자체가 다음 절의 경합을 만듭니다.

### 2-4. 락 — 동시 PUT은 last-writer-wins입니다

공식 문서가 직접 적어둔 문장입니다. S3는 **동시 쓰기에 대한 객체 락을 지원하지 않고**, 같은 키에 두 `PUT`이 동시에 오면 타임스탬프가 늦은 쪽이 이깁니다. 필요하면 애플리케이션이 락 메커니즘을 직접 만들어야 합니다.

더 중요한 두 번째 문장도 있습니다. **갱신은 키 단위이고, 키를 가로지르는 원자적 갱신은 없습니다.** `report.csv`와 `report.meta.json`을 함께 갱신하는 코드는, 둘 다 성공하거나 둘 다 실패하는 보장을 받을 수 없습니다. 하나만 올라간 상태가 정상적으로 존재합니다.

그리고 마지막 예시가 실무에서 제일 아픕니다. W2가 W1의 응답을 받기 전에 시작되면 두 쓰기는 동시 쓰기로 취급되고, **어느 쪽이 이겼는지는 예측할 수 없습니다.** 네트워크 지연에 따라 같은 리전의 EC2가 보낸 쓰기가 먼저 도착할 수도, 나중일 수도 있습니다. 최종 값을 알 수 있는 유일한 방법은 두 응답을 다 받은 뒤에 읽어보는 것입니다.

---

## 3. 가장 자주 깨지는 지점 — "있는지 보고 쓴다"

### 3-1. 클린하지 않은 코드 ❌

```java
// ❌ 확인과 쓰기 사이가 비어 있습니다 — 그 틈에 다른 워커가 같은 키를 씁니다
@Service
@RequiredArgsConstructor
public class SettlementReportStore {

    private final S3Client s3;
    private static final String BUCKET = "settlement-reports";

    public void createOnce(String reportKey, byte[] body) {
        try {
            s3.headObject(HeadObjectRequest.builder()
                    .bucket(BUCKET).key(reportKey).build());
            throw new ReportAlreadyExistsException(reportKey);
        } catch (NoSuchKeyException notThereYet) {
            // 여기서 다른 인스턴스가 먼저 PUT을 끝내도 알 방법이 없습니다
            s3.putObject(PutObjectRequest.builder()
                            .bucket(BUCKET).key(reportKey).build(),
                    RequestBody.fromBytes(body));
        }
    }
}
```

강한 일관성은 이 코드를 고쳐주지 않습니다. `HeadObject`는 그 시점의 사실을 정확히 돌려줍니다. 문제는 **그 사실이 다음 줄에서도 참이라고 가정한 것**입니다. 배치 인스턴스를 2대로 늘리는 순간, 정산 리포트 두 개 중 하나가 조용히 덮어써집니다. 로그에는 둘 다 "생성 성공"으로 남습니다.

### 3-2. 조건부 쓰기로 고친 코드 ✔️

2024년 8월부터 S3는 `If-None-Match` 헤더를 지원합니다. 2024년 11월에는 `If-Match`가 추가됐고, 2025년 10월에 `CopyObject`까지 확대됐습니다([conditional writes 문서](https://docs.aws.amazon.com/AmazonS3/latest/userguide/conditional-writes.html)). 확인과 쓰기를 **S3 쪽에서 한 번의 호출로** 묶는 장치입니다.

```java
// ✔️ 존재 확인을 PUT 안으로 밀어 넣습니다 — 먼저 끝낸 쪽만 성공합니다
public void createOnce(String reportKey, byte[] body) {
    try {
        s3.putObject(PutObjectRequest.builder()
                        .bucket(BUCKET)
                        .key(reportKey)
                        .ifNoneMatch("*")      // 같은 키가 있으면 412
                        .build(),
                RequestBody.fromBytes(body));
    } catch (S3Exception e) {
        if (e.statusCode() == 412) {
            throw new ReportAlreadyExistsException(reportKey);
        }
        if (e.statusCode() == 409) {
            // 동시 삭제와 겹친 경우입니다. PutObject는 그대로 재시도할 수 있습니다
            throw new ReportWriteConflictException(reportKey, e);
        }
        throw e;
    }
}
```

문서가 명시한 동작은 이렇습니다. 같은 키에 조건부 쓰기가 여럿 들어오면 **먼저 끝낸 하나만 성공하고 나머지는 412 Precondition Failed** 입니다. 동시 삭제가 먼저 끝나면 409 Conflict가 올 수 있는데, `PutObject`는 재시도하면 되지만 `CompleteMultipartUpload`는 `CreateMultipartUpload`부터 통째로 다시 시작해야 합니다. 버저닝 버킷에서는 현재 버전이 삭제 마커면 `If-None-Match`가 성공합니다 — "없음"으로 취급합니다.

`If-None-Match`에는 `s3:PutObject` 권한만 있으면 되지만, `If-Match`는 ETag를 비교해야 하므로 `s3:GetObject` 권한까지 필요합니다.

### 3-3. 읽고-고쳐서-쓰는 경우는 `If-Match`입니다

2-3에서 본 전체 재업로드 왕복은, 낙관적 락과 구조가 똑같습니다. 버전 번호 자리에 ETag가 들어갈 뿐입니다(`day95-optimistic-pessimistic.md`).

```java
// ✔️ 읽을 때의 ETag를 조건으로 걸어 "그 사이에 안 바뀌었으면" 씁니다
public void appendLine(String reportKey, String line) {
    ResponseBytes<GetObjectResponse> current = s3.getObjectAsBytes(
            GetObjectRequest.builder().bucket(BUCKET).key(reportKey).build());

    byte[] merged = (current.asUtf8String() + line + "\n").getBytes(UTF_8);

    try {
        s3.putObject(PutObjectRequest.builder()
                        .bucket(BUCKET)
                        .key(reportKey)
                        .ifMatch(current.response().eTag())  // 바뀌었으면 412
                        .build(),
                RequestBody.fromBytes(merged));
    } catch (S3Exception e) {
        if (e.statusCode() == 412 || e.statusCode() == 409) {
            throw new ReportWriteConflictException(reportKey, e); // 읽기부터 재시도
        }
        if (e.statusCode() == 404) {
            throw new ReportVanishedException(reportKey, e);      // 동시 삭제
        }
        throw e;
    }
}
```

재시도는 **읽기부터** 다시 해야 합니다. 같은 ETag로 다시 던지면 영원히 412입니다.

ETag를 조건으로 쓸 때 알아둘 제약이 하나 있습니다. ETag가 객체 내용의 MD5인 경우는 제한적입니다. 멀티파트 업로드나 `UploadPartCopy`로 만든 객체, SSE-C·SSE-KMS로 암호화한 객체의 ETag는 MD5가 아닙니다. 콘솔은 16MB를 넘으면 멀티파트로 올립니다([ETag 문서](https://docs.aws.amazon.com/AmazonS3/latest/userguide/checking-object-integrity-upload.html#checking-object-integrity-etag-and-md5)). 조건 비교용으로는 아무 문제가 없지만, **ETag를 내용 해시로 신뢰하는 코드**는 여기서 틀립니다.

그리고 진행 중인 멀티파트 업로드는 조건부 쓰기의 판단 대상이 아닙니다. A가 멀티파트로 올리는 동안 B가 같은 키에 조건부 `PutObject`를 성공시키면, A의 `CompleteMultipartUpload`가 412로 실패합니다.

---

## 4. 여전히 최종 일관성인 영역

객체는 강하게 일관적이지만 **버킷 설정은 최종 일관성 모델**입니다. 문서가 든 예가 둘입니다.

1. 버킷을 지우고 즉시 목록을 조회하면 지운 버킷이 아직 보일 수 있습니다.
2. 버저닝을 처음 켜면 전파에 시간이 걸립니다. AWS는 **켠 뒤 15분을 기다린 다음** 객체 쓰기를 시작하라고 권고합니다.

인프라 코드가 "버킷 생성 → 버저닝/라이프사이클/정책 적용 → 즉시 업로드 테스트" 순서로 짜여 있으면 이 구간을 밟습니다. 테스트가 가끔 실패하는 CI는 보통 재시도로 덮이지만, 원인은 재시도가 필요하다는 사실 쪽에 있습니다.

리전 간·버킷 간 **복제도 비동기**입니다. 원본 버킷의 `PUT`이 성공했다고 대상 버킷에서 바로 읽히지 않습니다. 복제 대상 버킷을 읽는 서비스가 "원본에 썼으니 있겠지"로 동작하면 간헐적 404를 만납니다.

---

## 5. 디렉터리 버킷이 되돌린 것 — 그리고 그 대가

없다고 한 기능 중 일부는 **디렉터리 버킷(S3 Express One Zone)** 에 들어왔습니다.

- **append**: 2024년 11월부터 기존 객체 뒤에 데이터를 덧붙이고 바로 읽을 수 있습니다. 성공한 append 한 번은 `PutObject` 요청 하나로 과금됩니다([append 문서](https://docs.aws.amazon.com/AmazonS3/latest/userguide/directory-buckets-objects-append.html)).
- **RenameObject**: 2025년 6월부터 데이터 이동 없이 단일 호출로 이름을 바꿉니다. 키가 `/`로 끝나면 실패하고, `If-None-Match`로 덮어쓰기를 막을 수 있습니다. 요금은 PUT·COPY·POST·LIST 계열로 매겨집니다([rename 문서](https://docs.aws.amazon.com/AmazonS3/latest/userguide/directory-buckets-objects-rename.html)).

둘 다 **S3 Express One Zone 스토리지 클래스 전용**입니다. 그래서 대가가 따라옵니다. 데이터가 단일 AZ에 있고(`day94-az-region.md`), 계정당 기본 100개 버킷 제한이 있으며, Zonal 엔드포인트 작업은 `CreateSession`으로 받은 임시 자격증명을 요구합니다. "rename이 필요해서" 디렉터리 버킷을 고르는 건, AZ 하나가 죽으면 그 데이터에 접근할 수 없다는 조건을 같이 사는 선택입니다.

### 5-1. 마운트해서 쓰면 — Mountpoint가 솔직하게 적어둔 제약

`Mountpoint for Amazon S3`는 S3를 파일시스템으로 마운트해 줍니다. 그래서 오히려 "S3에 없는 것"이 무엇인지 가장 정확하게 적어둔 문서이기도 합니다([SEMANTICS.md](https://github.com/awslabs/mountpoint-s3/blob/main/doc/SEMANTICS.md)).

- 하드링크·심볼릭링크·`chmod`·`chown`·POSIX 파일 락 전부 미지원입니다.
- 쓰기는 **순차적**이어야 합니다. 직전 쓰기의 끝이 아닌 위치로 `seek`하면 실패합니다.
- 디렉터리 rename은 **어떤 버킷 타입에서도** 지원하지 않습니다.
- `mkdir`은 로컬에만 생깁니다. 안에 파일을 올리기 전까지 다른 클라이언트에게 안 보이고, 비어 있으면 재시작 때 사라집니다.
- 쓰는 중인 파일은 **닫기 전까지 읽을 수 없습니다.** 업로드는 `close` 시점에 완료됩니다.
- 다른 클라이언트가 바꾼 객체의 `stat` 메타데이터는 최대 1초까지 낡을 수 있고, 캐시를 켜면 메타데이터 TTL(기본 1분)만큼 낡습니다.

이 목록은 제한이라기보다 **S3의 의미론을 POSIX 인터페이스에 끼워 넣을 때 남는 틈의 목록**입니다. 마운트했다고 S3가 파일시스템이 되지는 않습니다.

---

## 6. 함정

**① 2대로 늘렸더니 정산 파일이 하나 사라집니다**
- **증상**: 배치 인스턴스를 늘린 뒤부터 같은 키의 리포트가 가끔 덮어써집니다. 양쪽 로그 모두 "생성 성공"입니다.
- **원인**: `HeadObject`로 확인하고 `PutObject`로 쓰는 TOCTOU입니다. S3는 동시 쓰기에 락을 걸지 않고 늦은 타임스탬프가 이깁니다.
- **해법**: `ifNoneMatch("*")`로 바꾸고 412를 "이미 있음"으로 처리합니다. 읽고-고쳐-쓰는 경로는 `ifMatch(eTag)`를 걸고 412면 읽기부터 재시도합니다.

**② 목록에 0바이트 파일이 섞여 들어옵니다**
- **증상**: prefix를 순회해 다운로드하는 배치가 0바이트 파일을 만들거나, 로컬 경로 생성에서 터집니다.
- **원인**: 콘솔에서 만든 폴더는 키가 `/`로 끝나는 0바이트 객체이고, 이게 목록에 객체로 들어옵니다.
- **해법**: 순회 시 `key.endsWith("/")` 이거나 `size == 0`인 항목을 건너뜁니다. 애초에 폴더를 콘솔에서 만들지 않습니다.

**③ 배치가 "처리할 게 없다"며 바로 끝납니다**
- **증상**: prefix 아래 객체가 수십만 개인데 처리 건수가 수십 건입니다.
- **원인**: `delimiter`를 넘긴 목록 조회입니다. 접힌 공통 접두사 하나가 1,000개 상한에서 1개로 계산되므로, 반환된 항목 수가 실제 객체 수와 전혀 다릅니다.
- **해법**: 전체 순회에는 `delimiter`를 쓰지 않고 `ListObjectsV2Iterable` 같은 페이지네이터로 끝까지 돕니다. `CommonPrefixes`와 `Contents`는 다른 것입니다.

**④ 멀티파트 업로드가 마지막에 412로 실패합니다**
- **증상**: 파트는 다 올라갔는데 `CompleteMultipartUpload`에서 412가 납니다.
- **원인**: 조건부 쓰기는 진행 중인 멀티파트 업로드를 고려하지 않습니다. 업로드 도중 다른 클라이언트가 같은 키를 먼저 완성시켰습니다.
- **해법**: 키에 업로드 식별자를 넣어 경합 자체를 없앱니다. 409가 났다면 `CreateMultipartUpload`부터 다시 시작해야 합니다 — 파트 재사용은 불가능합니다.

**⑤ 트래픽을 올리자 503 Slow Down이 뜹니다**
- **증상**: 평소 멀쩡하던 prefix에 부하를 걸자 503이 쏟아집니다.
- **원인**: S3는 파티션된 prefix당 최소 3,500 PUT/COPY/POST/DELETE 또는 11,000 GET/HEAD를 보장하고 그 위로 자동 확장하지만, **확장은 점진적이며 즉시가 아닙니다**([성능 가이드](https://docs.aws.amazon.com/AmazonS3/latest/userguide/optimizing-performance.html)). 트래픽이 없던 prefix에 갑자기 몰리면 확장이 끝날 때까지 503이 납니다.
- **해법**: 요청을 여러 prefix로 분산합니다. 키 앞부분에 해시 문자를 붙이는 식으로 **안정적인 prefix 집합**을 유지하면 S3가 한 번 확장한 뒤 계속 서빙합니다. `/`로 폴더처럼 묶는 것만으로는 처리율이 오르지 않습니다 — S3는 `/`를 특별하게 보지 않습니다.

**⑥ 두 파일 중 하나만 올라간 상태가 소비자에게 보입니다**
- **증상**: 데이터 파일과 메타데이터 파일을 함께 올리는데, 소비자가 가끔 "메타데이터가 가리키는 행 수와 실제 행 수가 다르다"고 보고합니다.
- **원인**: S3의 원자성은 키 단위입니다. 키를 가로지르는 원자적 갱신은 존재하지 않고, 둘 중 하나만 성공한 상태가 정상적으로 관측됩니다.
- **해법**: 두 파일을 하나의 객체로 합치거나, 2-2의 포인터 전환을 씁니다. 소비자가 보는 진입점을 **항상 한 개의 키**로 만들면 "둘 중 하나만"이라는 상태가 보이지 않습니다.

---

## 7. 한 장 요약

| 파일시스템이 주는 것 | S3(범용 버킷)에서는 | 대응 |
|---|---|---|
| 내가 쓴 것을 바로 읽기 | **보장됨** (2020년 12월~) | 그대로 믿어도 됩니다 |
| 디렉터리 | 없음 — prefix는 문자열 앞부분 | 순회는 페이지네이터, 마커 키 제외 |
| 원자적 rename | 없음 — copy + delete | 데이터는 불변 경로, 포인터 키 하나만 교체 |
| 부분 수정 / append | 없음 (디렉터리 버킷은 append 가능) | 전체 재업로드 + `If-Match` |
| 파일 락 | 없음 — last-writer-wins | `If-None-Match` / `If-Match` 조건부 쓰기 |
| 여러 파일 원자적 갱신 | 없음 — 키 단위 원자성뿐 | 한 객체로 합치거나 포인터 전환으로 설계 |

판단 기준은 하나입니다. **보장은 "키 하나, 호출 한 번"까지입니다.** 그 단위를 넘는 불변식은 전부 애플리케이션이 직접 지켜야 합니다.

---

## 8. 참고자료

- [Amazon S3 data consistency model](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html#ConsistencyModel) — 공식 일관성 모델과 동시 쓰기 시나리오
- [Amazon S3 Update – Strong Read-After-Write Consistency](https://aws.amazon.com/blogs/aws/amazon-s3-update-strong-read-after-write-consistency/) — 2020년 12월 발표
- [How to prevent object overwrites with conditional writes](https://docs.aws.amazon.com/AmazonS3/latest/userguide/conditional-writes.html) — `If-None-Match` / `If-Match` 동작과 상태 코드
- [Best practices design patterns: optimizing Amazon S3 performance](https://docs.aws.amazon.com/AmazonS3/latest/userguide/optimizing-performance.html) — 파티션된 prefix와 503
- [Organizing objects by using folders](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-folders.html) — 0바이트 폴더 마커
- [Mountpoint for Amazon S3 SEMANTICS.md](https://github.com/awslabs/mountpoint-s3/blob/main/doc/SEMANTICS.md) — 파일시스템 의미론과의 간극
- `day70-s3-basic-patterns.md` — S3를 쓰기로 정한 뒤의 첫 결정들
- `day95-optimistic-pessimistic.md` — `If-Match` 재시도와 같은 구조인 낙관적 락
