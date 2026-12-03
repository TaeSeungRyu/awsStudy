# AWS — CloudTrail

## 1. 개념
AWS 계정에서 지원되는 API 활동을 기록하는 감사(Audit) 서비스. 누가, 언제, 어떤 AWS API를 어떤 리소스에 호출했는지 추적한다. Console, CLI, SDK 등의 호출이 기록 대상이다. 별도 Agent 설치가 필요 없다.

| 구분 | CloudWatch | CloudTrail |
|---|---|---|
| 목적 | 성능·상태 모니터링 | AWS API 활동 감사 |
| 데이터 | Metrics, 애플리케이션 로그 | API 이벤트 |
| 사례 | CPU 상승, Django 오류 | ECS 배포, IAM 변경, EC2 중지 |

## 2. Event History

별도 Trail 없이 최근 90일의 Management Events를 무료로 조회할 수 있다. 리전별 조회이며 Data Events는 포함하지 않는다.

콘솔: CloudTrail → Event history.

검색 조건: Event name, User name, Resource name, Event source, Event ID, Access key ID, Read only 등.

이벤트 JSON 일부 예시:

```json
{
  "eventTime": "2026-12-03T05:32:01Z",
  "eventSource": "ecs.amazonaws.com",
  "eventName": "UpdateService",
  "awsRegion": "ap-northeast-2",
  "sourceIPAddress": "203.0.113.10",
  "userIdentity": {
    "type": "IAMUser",
    "userName": "backend-dev"
  },
  "requestParameters": {
    "cluster": "production-cluster",
    "service": "backend-service",
    "taskDefinition": "backend:3"
  },
  "readOnly": false,
  "managementEvent": true
}
```

userIdentity는 호출 주체, requestParameters는 요청 값, responseElements는 응답 정보, errorCode는 실패 오류 정보다. Role 사용 시 AssumedRole 등으로 기록될 수 있다. 모든 필드가 항상 존재하는 것은 아니다.

## 3. 이벤트 종류

| 종류 | 목적 | 예시 |
|---|---|---|
| Management Events | 리소스 관리(Control Plane) | RunInstances, UpdateService, CreateBucket |
| Data Events | 리소스 데이터 접근(Data Plane) | S3 GetObject, PutObject, DeleteObject |
| Insights Events | 비정상 API 활동 패턴 탐지 | API 호출량 또는 오류율 급변 |

Management Events의 대표 사례:

- EC2: RunInstances, StopInstances, TerminateInstances
- ECS: RegisterTaskDefinition, UpdateService
- IAM: CreateUser, AttachRolePolicy
- VPC: CreateVpcEndpoint, RevokeSecurityGroupIngress
- RDS: DeleteDBInstance
- S3: CreateBucket, PutBucketPolicy

Data Events와 Insights는 별도 수집 설정 및 비용을 고려한다. S3 파일 접근은 기본 Event History에 표시되지 않는다. 지원되는 Network Activity Events 등 추가 이벤트 유형도 있다.

## 4. Trail

Trail은 선택한 이벤트를 지속적으로 수집하고 S3에 저장하기 위한 설정 단위다.

| 구분 | Event History | Trail |
|---|---|---|
| 별도 생성 | 불필요 | 필요 |
| 보존 | 최근 90일 | S3 정책에 따라 결정 |
| Management Events | 지원 | 지원 |
| Data/Insights Events | 미지원 | 선택 설정 |
| S3 저장 | 미지원 | 지원 |
| CloudWatch Logs 연동 | 미지원 | 선택 설정 |

```mermaid
flowchart TD
    A[Console / CLI / SDK] --> B[AWS API]
    B --> C[CloudTrail]
    C --> D[Event History: 90일 관리 이벤트]
    C --> E[Trail]
    E --> F[S3 장기 보관]
    E --> G[CloudWatch Logs 선택 연동]
```

## 5. Trail 설정 방법

콘솔: CloudTrail → Trails → Create trail.

| 설정 | 예시 |
|---|---|
| Trail name | production-audit-trail |
| S3 Bucket | company-cloudtrail-logs-123456789012 |
| Multi-region | 콘솔 생성 시 모든 활성 리전 대상 |
| Log file validation | 활성화 권장 |
| Encryption | SSE-KMS 등 필요에 따라 설정 |
| Management Events | Read / Write |
| Data Events | 필요한 리소스만 선택 |
| Insights Events | 필요 시 활성화 |
| CloudWatch Logs | 선택 연동 |

S3 Bucket Policy와 KMS 사용 시 키 정책 등 전달 권한이 필요하다. CloudWatch Logs 연동에는 CloudTrail의 로그 전달용 IAM Role도 필요하다. Log file validation은 변조 탐지에 도움을 주지만 삭제 자체를 막지는 않는다.

S3 저장 경로 예시:

```text
company-cloudtrail-logs/
  AWSLogs/123456789012/CloudTrail/
    ap-northeast-2/2026/12/03/xxx.json.gz
```

S3 Lifecycle로 오래된 로그의 스토리지 클래스와 보존 기간을 관리한다. 감사 목적의 로그는 접근 및 삭제 권한을 제한한다.

## 6. CloudWatch 연동 실습

RDS 삭제 API 요청 발생 시 관리자 알림을 전달하는 예시.

```mermaid
flowchart TD
    A[DeleteDBInstance API 요청] --> B[CloudTrail]
    B --> C[CloudWatch Logs]
    C --> D[Metric Filter]
    D --> E[CloudWatch Alarm]
    E --> F[SNS Topic / 이메일]
```

1. Trail에서 CloudWatch Logs 연동을 활성화한다.
2. CloudWatch → Log groups → 대상 그룹 → Metric filters에서 필터를 생성한다.
3. 필터 패턴을 지정하고 일치할 때 Metric 값을 1로 기록한다.
4. 해당 Metric의 Sum이 1 이상이면 ALARM이 되도록 설정하고 SNS를 연동한다.

```text
{ $.eventName = "DeleteDBInstance" }
```

이 필터는 성공 여부와 관계없이 삭제 요청을 감지할 수 있다. 실제 성공 여부는 오류 정보 등을 확인한다. 알림은 요청을 차단하지 않는다. 삭제 방지는 IAM 권한 및 RDS 삭제 방지 설정 등으로 별도 구성한다.

## 7. 장애 조사 예시

- 14:00 CloudTrail: RevokeSecurityGroupIngress 호출 기록.
- 14:01 CloudWatch: ALB 연결 오류 및 5xx 증가.
- 14:02 CloudWatch Alarm → SNS 알림.
- 14:05 CloudTrail에서 변경 주체와 요청 정보 조사.
- 14:10 관리자가 SG 규칙 복구.

CloudWatch는 장애 발견, CloudTrail은 AWS 리소스 변경 원인 추적에 도움을 준다. 위 시간은 가상 사례이며 이벤트 전달 지연이 발생할 수 있다.

## 8. 비용 및 운영

- Event History: 최근 90일 관리 이벤트 무료 조회.
- Management Events: 리전별 첫 번째 Trail 사본의 CloudTrail 전송 비용 무료, 추가 사본 유료.
- Data Events, Insights Events: 추가 과금.
- S3 저장, CloudWatch Logs 연동, KMS 사용 등: 별도 서비스 비용.
- CloudTrail Lake: 이벤트 저장 및 SQL 분석 기능으로 별도 과금 및 이용 가능 여부 확인 필요.

정확한 요금은 리전 및 사용량에 따라 공식 요금표를 확인한다.

## 9. 복습

1. 누가 ECS Service를 업데이트했는지 확인? → CloudTrail.
2. Event History 보존 기간? → 90일.
3. S3 GetObject 이벤트 유형? → Data Event.
4. 1년 이상 감사 이력 저장? → Trail + S3 보존 정책.
5. EC2에 CloudTrail Agent 설치? → 불필요.

공식 문서: https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html

설정값은 학습용 예시이며 실제 배포 검증은 하지 않았다.

다음 학습: AWS 20강 — Systems Manager (SSM) 심화.
