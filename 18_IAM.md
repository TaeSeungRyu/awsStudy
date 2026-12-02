# AWS — IAM (Identity and Access Management)

## 1. IAM 개념

AWS 리소스에 누가, 어떤 행위를, 어디까지 할 수 있는지 관리하는 글로벌 서비스다. VPC나 Subnet에 소속되지 않는다.

| 구성 요소 | 역할 |
|---|---|
| User | IAM 사용자 계정 |
| Group | IAM User를 묶어 권한 관리 |
| Policy | 허용·거부할 행위를 정의하는 JSON 문서 |
| Role | 신뢰된 주체가 맡아 사용할 수 있는 권한 역할 |
| Access Key | AWS API 인증 자격 증명 |
| STS | 임시 보안 자격 증명 발급 |
| ARN | AWS 리소스 식별자 |

사람의 접근에는 가능하면 IAM Identity Center와 임시 자격 증명을 사용하고, AWS에서 실행되는 애플리케이션에는 Role을 사용한다.

## 2. Policy

예시: Django가 특정 S3 버킷의 객체를 조회하고 업로드하도록 허용한다.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:PutObject"],
      "Resource": "arn:aws:s3:::my-upload-bucket/*"
    }
  ]
}
```

| 속성 | 의미 |
|---|---|
| Version | 정책 문법 버전 |
| Statement | 권한 규칙 목록 |
| Effect | Allow 또는 Deny |
| Action | 대상 행위 |
| Resource | 대상 리소스 |
| Condition | 선택적 적용 조건 |

- 기본적으로 허용되지 않은 요청은 거부된다(Implicit Deny).
- 명시적 Deny는 Allow보다 우선한다.
- 위 예제는 객체 조회·업로드만 허용하며, 다른 정책이 없다면 삭제 및 버킷 목록 조회는 허용하지 않는다.
- 최소 권한 원칙(Least Privilege): 필요한 리소스와 행위만 허용한다.

| 정책 종류 | 설명 |
|---|---|
| AWS Managed Policy | AWS가 제공하고 관리 |
| Customer Managed Policy | 고객이 생성하고 관리하며 재사용 가능 |
| Inline Policy | 특정 User, Group, Role에 직접 포함 |

대표 정책: AmazonS3ReadOnlyAccess, AmazonS3FullAccess, AmazonEC2FullAccess, AmazonSSMManagedInstanceCore, AmazonECSTaskExecutionRolePolicy.

## 3. Role과 임시 인증 정보

Role은 신뢰된 사용자나 서비스가 맡아서 사용하는 권한 역할이다. 장기 Access Key를 소스 코드, Docker Image, .env에 저장할 필요 없이 AWS SDK가 임시 자격 증명을 자동으로 가져올 수 있다.

| 구분 | 의미 |
|---|---|
| Trust Policy | 누가 Role을 맡을 수 있는가? |
| Permissions Policy | Role을 맡으면 무엇을 할 수 있는가? |

ECS Task용 Trust Policy 예제:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Service": "ecs-tasks.amazonaws.com" },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

실제 운영에서는 `aws:SourceAccount`, `aws:SourceArn` 등 적절한 조건을 추가해 신뢰 범위를 제한한다.

```mermaid
flowchart TD
    A[ECS Task] -->|Trust Policy| B[IAM Role]
    B -->|Permissions Policy| C[S3 Bucket]
```

## 4. ECS: Task Execution Role vs Task Role

| 구분 | Task Execution Role | Task Role |
|---|---|---|
| 사용 주체 | ECS/Fargate 실행 에이전트 | 컨테이너 내부 애플리케이션 |
| 목적 | 컨테이너 실행 및 지원 | 애플리케이션의 AWS API 호출 |
| ECR 이미지 Pull | 담당 | 일반적으로 불필요 |
| awslogs 로그 전송 | 담당 | 일반적으로 불필요 |
| 시작 시 Secret 주입 | 담당, 추가 권한 필요 | 일반적으로 불필요 |
| Django의 S3 업로드 | 담당하지 않음 | 담당 |
| Django의 SES/SQS 호출 | 담당하지 않음 | 담당 |
| 설정 위치 | Task Definition | Task Definition |

```mermaid
flowchart TD
    A[Task Execution Role] --> B[ECR Image Pull]
    A --> C[CloudWatch Logs]
    A --> D[시작 시 Secret 주입]
    B --> E[Django Container 실행]
    E --> F[Task Role]
    F --> G[S3 / SES / SQS]
```

핵심: Execution Role은 실행 환경을 위한 권한, Task Role은 실행된 애플리케이션을 위한 권한이다. Execution Role은 실행 이후에도 로그 전송 등에 사용된다.

## 5. AWS Console 설정 순서

### 5.1 Task Execution Role

```text
IAM → Roles → Create role
  Trusted entity type: AWS service
  Use case: Elastic Container Service Task
  Policy: AmazonECSTaskExecutionRolePolicy
  Role name: ecsTaskExecutionRole
```

기본 Managed Policy에는 ECR 이미지 다운로드와 CloudWatch Logs 스트림 생성 및 로그 전송 권한이 포함된다. Secret 주입 등에는 추가 권한이 필요하다.

### 5.2 Task Role

먼저 IAM → Policies → Create policy에서 2절의 S3 정책을 `DjangoS3UploadPolicy`라는 이름으로 생성한다.

```text
IAM → Roles → Create role
  Trusted entity type: AWS service
  Use case: Elastic Container Service Task
  Policy: DjangoS3UploadPolicy
  Role name: django-task-role
```

### 5.3 Task Definition에 적용

```text
ECS → Task definitions → backend → Create new revision
  Task role: django-task-role
  Task execution role: ecsTaskExecutionRole
```

Task Definition 일부 예제(전체 등록용 JSON은 아님):

```json
{
  "family": "backend",
  "taskRoleArn": "arn:aws:iam::123456789012:role/django-task-role",
  "executionRoleArn": "arn:aws:iam::123456789012:role/ecsTaskExecutionRole",
  "requiresCompatibilities": ["FARGATE"],
  "networkMode": "awsvpc",
  "cpu": "512",
  "memory": "1024"
}
```

기존 Service에 신규 Revision을 적용하면 새 Task가 해당 설정으로 실행된다. 배포 주체에는 필요한 Role에 대한 `iam:PassRole` 권한도 필요하다.

## 6. Django에서 AWS SDK 사용

```python
import boto3

s3 = boto3.client("s3", region_name="ap-northeast-2")
s3.upload_file("test.png", "my-upload-bucket", "images/test.png")
```

ECS 환경에서는 boto3의 기본 자격 증명 탐색 과정에서 Task Role의 임시 자격 증명을 사용할 수 있다. 명시적 Access Key나 우선순위가 높은 다른 자격 증명 설정은 제거한다. 로컬 개발 환경에서는 AWS CLI의 SSO 프로필 등을 사용할 수 있다.

## 7. IAM vs Security Group

| 구분 | IAM | Security Group |
|---|---|---|
| 목적 | AWS API 접근 권한 | 네트워크 통신 제어 |
| 기준 | Action, Resource, Principal | IP, Port, Protocol, SG |
| 예시 | s3:PutObject 허용 | TCP 443 허용 |
| 범위 | 글로벌 IAM | VPC |

ECS가 ECR 이미지를 다운로드하려면 다음 조건을 모두 만족해야 한다.

1. 네트워크 경로: Public IP + IGW, NAT Gateway 또는 필요한 VPC Endpoint.
2. 네트워크 허용: SG, NACL 등.
3. 인증 및 권한: Task Execution Role의 ECR 접근 권한.

IAM 권한이 있다고 네트워크가 자동 연결되는 것은 아니다. 네트워크가 연결되어 있다고 AWS API 권한이 자동 부여되는 것도 아니다.

## 8. CI/CD와 IAM

GitHub Actions에서 ECR Push 및 ECS 배포를 자동화할 때는 장기 Access Key보다 OIDC를 통한 IAM Role 사용을 권장한다. 배포 Role과 ECS Task Role, Execution Role은 서로 다른 목적의 권한이다.

## 9. 복습 문제

1. ECS의 ECR 이미지 다운로드 권한은 어느 Role인가?
2. Django에서 boto3로 S3 업로드를 할 때 필요한 Role은?
3. Role을 맡을 수 있는 주체를 정의하는 정책은?
4. ECS의 두 Role은 어디에서 설정하는가?
5. IAM 권한이 있어도 Private Subnet에서 ECR까지 네트워크 경로가 없다면 다운로드할 수 있는가?

### 정답

1. Task Execution Role
2. Task Role
3. Trust Policy
4. Task Definition
5. 불가능하다. 네트워크 연결과 IAM 권한은 별개의 조건이다.

## 10. 다음 학습

AWS 17강 — VPC Endpoint: NAT Gateway 없이 Private Subnet에서 ECR, S3, SSM 등의 AWS 서비스에 접근하는 방법.

## 공식 참고 문서

- [IAM 소개](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html)
- [ECS Task IAM Role](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task-iam-roles.html)
- [ECS Task Execution IAM Role](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task_execution_IAM_role.html)

※ 콘솔 메뉴와 JSON은 학습용 예시이며 실제 계정의 설정 및 배포를 검증한 것은 아니다.
