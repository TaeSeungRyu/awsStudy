# AWS — ECS (Elastic Container Service)

## 1. 핵심 개념

ECS는 컨테이너 실행, 상태 유지, 배포 및 확장을 관리하는 서비스다.

| 구성 요소 | 역할 |
|---|---|
| ECR | Docker Image 저장소 |
| Cluster | Service와 Task의 논리적 운영 공간 |
| Task Definition | 어떤 이미지와 스펙, 실행 옵션을 사용할지 정의하는 설계도 |
| Task | Task Definition을 기반으로 실제 실행된 단위 (컨테이너 하나 이상) |
| Service | 어디에서 몇 개의 Task를 실행하고 어떻게 유지할지 정의 |
| Fargate | AWS가 관리하는 컨테이너 실행 인프라 |

```mermaid
flowchart TD
 ECR[ECR 이미지] --> TD[Task Definition]
 subgraph Cluster
 S[Service: Desired Count 3] --> T1[Task 1]
 S --> T2[Task 2]
 S --> T3[Task 3]
 end
 TD --> S
```

## 2. Task Definition vs Service

Fargate 및 awsvpc 네트워크 모드 기준.

| 설정 | Task Definition | Service |
|---|---|---|
| CPU / Memory | O | |
| Docker Image | O | |
| 환경변수 / Secrets 참조 | O | |
| Container Port / Port name | O | |
| IAM Task Role / Execution Role | O | |
| 컨테이너 로그 설정 | O | |
| Task Definition 선택 | | O |
| Desired Count | | O |
| VPC / Subnet / Security Group | | O |
| ALB / Target Group | | O |
| 배포 정책 / Service Connect | | O |
| Auto Scaling | | O (관련 설정) |

- Task Definition: 실행 설계도
- Task: 실제 실행체
- Service: 실행체를 관리하는 관리자
- Cluster: 전체 운영 공간

독립 실행 Task도 가능하며, DB Migration 같은 일회성 작업에 적합하다. 지속 실행 API 서버는 Service로 운영한다.

### Task Definition 예시

```json
{
  "family": "backend",
  "networkMode": "awsvpc",
  "requiresCompatibilities": ["FARGATE"],
  "cpu": "512",
  "memory": "1024",
  "containerDefinitions": [{
    "name": "django",
    "image": "123456789012.dkr.ecr.ap-northeast-2.amazonaws.com/backend:v1.0.0",
    "essential": true,
    "portMappings": [{"name": "django-http", "containerPort": 8000, "protocol": "tcp", "appProtocol": "http"}],
    "environment": [{"name": "DJANGO_SETTINGS_MODULE", "value": "config.settings"}]
  }]
}
```

개념용 예시이며 실제 배포에는 ECR Pull용 executionRoleArn 등 필요한 설정을 추가해야 한다. CPU 512는 0.5 vCPU, memory 1024는 1 GiB다.

## 3. Revision과 배포

Task Definition 변경 시 새 Revision을 등록한다. 이미지 태그와 Revision은 별개다.

| Revision | Image | CPU | Memory |
|---|---|---|---|
| backend:1 | v1.0.0 | 0.5 vCPU | 1 GiB |
| backend:2 | v1.1.0 | 0.5 vCPU | 1 GiB |
| backend:3 | v1.1.0 | 1 vCPU | 2 GiB |

ECR Push만으로 기존 Task가 교체되지는 않는다. 새 Revision을 Service에 적용하여 배포한다.

Rolling Update 예시 (Desired Count 2, 충분한 실행 용량 및 배포 설정 가정):

1. 기존 Task 2개 실행.
2. 신규 Task 실행 및 Health Check.
3. 정상 확인 후 기존 Task를 순차 종료.
4. 신규 Task 2개로 교체 완료.

무중단 배포는 Health Check, 배포 설정, 애플리케이션 호환성 등에 따라 달라진다.

## 4. Desired Count와 Auto Scaling

- Desired Count: 유지하려는 Task 개수. 장애로 Task가 종료되면 Service가 대체 Task 실행을 시도한다.
- Auto Scaling: 부하에 따라 Desired Count를 자동 변경한다. 예: 최소 2개, 최대 6개, 목표 CPU 60%.
- Task IP는 재생성 시 변경될 수 있다. ALB와 연동된 Service는 Target Group의 대상 등록 및 해제를 관리한다.

## 5. Next.js + Django + RDS 운영 예시

```mermaid
flowchart TD
 U[사용자 브라우저] -->|HTTPS| A[Public ALB]
 subgraph VPC
 A -->|기본 경로| F[Next.js Service :3000]
 A -->|/api/*| B[Django Service :8000]
 F -->|Service Connect backend:8000| B
 B -->|RDS Endpoint :5432| R[(Private RDS PostgreSQL)]
 end
```

Route 53은 도메인을 ALB로 해석하고 ACM은 HTTPS 인증서를 제공한다. ALB는 Public Subnet, 애플리케이션 Task와 RDS는 Private Subnet에 배치하는 예시다.

| 리소스 | 예시 |
|---|---|
| ECR Repository | frontend, backend |
| Cluster | production-cluster |
| Task Definition | frontend, backend |
| Service | frontend-service, backend-service |
| Task | 각각 2개 (총 4개) |
| Target Group | frontend-tg, backend-tg (Fargate는 IP 타입) |

## 6. 내부 통신 — Service Connect

Service Connect는 ECS 서비스 간 통신을 IP 대신 고정된 서비스 이름으로 수행하도록 지원한다. Docker Compose의 서비스 이름 통신과 유사하지만 AWS 관리형 Proxy를 사용한다.

```javascript
// Next.js 서버 측 코드
const res = await fetch('http://backend:8000/api/users');
```

- backend: Service Connect Client alias의 DNS name
- 8000: Client alias Port
- /api/users: Django API 경로

같은 VPC에 있다고 이름 해석이 자동으로 되는 것은 아니다. 같은 Subnet일 필요는 없으며 서로 다른 Subnet에서도 라우팅과 보안 정책이 허용되면 통신 가능하다. 동일한 Service Connect Namespace를 사용한다.

```mermaid
flowchart LR
 F[Next.js Task] --> P[Service Connect Proxy]
 P --> B1[Django Task 1]
 P --> B2[Django Task 2]
```

Task IP 변경 및 증설에도 호출 주소를 유지할 수 있다. 별도의 Internal ALB나 Route 53 레코드를 직접 만들 필요는 없다.

### AWS Console 설정 위치

**Service Connect는 Service에서 활성화한다. Task에서 직접 설정하는 것이 아니다.**

1. ECS → Clusters → Service Connect defaults: 기본 Namespace `production` (선택).
2. ECS → Task definitions → backend → Create new revision → Port mappings: Container port `8000`, Port name `django-http`, Protocol TCP, App protocol HTTP.
3. ECS → Clusters → production-cluster → Services → backend-service → Create/Update service → Service Connect.
4. Next.js Service에서도 Service Connect 활성화 및 동일 Namespace 지정.

| 설정 | Django Service | Next.js Service |
|---|---|---|
| Service Connect | 활성화 | 활성화 |
| 구성 | Client and server | Client only |
| Namespace | production | production |
| Port name | django-http | — |
| Discovery name | backend | — |
| DNS name (Client alias) | backend | — |
| Client alias Port | 8000 | — |

Django에서 Next.js로도 요청하려면 Next.js 역시 Client and server로 구성하고 별도의 이름 및 포트를 정의한다. 신규 endpoint를 추가한 경우 기존 클라이언트 Service도 재배포해야 새 endpoint를 사용할 수 있다.

### 네트워크 및 애플리케이션 설정

- VPC Route Table의 local 경로 및 NACL 확인.
- Django SG에서 Next.js SG로부터 TCP 8000 허용 (기본 ingress port 가정). ALB에서 접근한다면 ALB SG도 허용.
- Django는 0.0.0.0:8000에서 수신하고 ALLOWED_HOSTS에 backend 및 외부 접속 도메인을 적절히 등록한다.
- Service Connect Proxy도 Task의 CPU/메모리를 사용하므로 용량을 고려한다.

### 브라우저와 서버 주소 구분

```env
NEXT_PUBLIC_API_URL=/api
INTERNAL_API_URL=http://backend:8000/api
```

| 요청 주체 | 주소 |
|---|---|
| 사용자 브라우저 | https://example.com/api/users |
| Next.js 서버 (SSR 등) | http://backend:8000/api/users |
| Django → RDS | RDS Endpoint |

브라우저는 Service Connect 내부 이름을 해석할 수 없다. ALB 경로 기반 라우팅은 Django가 /api 경로를 처리한다는 가정이다.

### 내부 통신 방식 비교

| 방식 | 특징 |
|---|---|
| Public ALB | 외부 요청 처리, 내부 서버에서도 접근 가능하나 네트워크 경로 필요 |
| Service Connect | ECS 내부 서비스 이름 기반 통신, 별도 ALB 불필요 |
| Internal ALB | VPC 내부 로드밸런싱, 별도 ALB 비용 발생 |

## 7. ECS + EC2 vs ECS + Fargate

| 항목 | EC2 | Fargate |
|---|---|---|
| 실행 인프라 | EC2 인스턴스 | AWS 관리 인프라 |
| OS / 서버 용량 관리 | 직접 관리 | AWS 관리 |
| 컴퓨팅 과금 | EC2 실행 시간 | Task CPU, 메모리, 실행 시간 등 |

## 8. 복습 문제 및 정답

1. Task Definition 생성만으로 Task가 실행되는가? → 아니다.
2. Desired Count 3에서 Task 하나가 종료되면? → Service가 대체 Task 실행을 시도한다.
3. CPU/메모리 변경? → Task Definition 새 Revision 등록 후 Service 적용.
4. Task 개수를 2개에서 5개로 변경? → Service의 Desired Count.
5. 환경변수 추가? → Task Definition 새 Revision 등록 후 Service 적용. 비밀값은 Secrets Manager 등 참조.
6. Service Connect 활성화 위치? → ECS Service 설정.
7. 같은 VPC에 있으면 backend라는 이름이 자동 해석되는가? → 아니다. Service Connect 등 이름 해석 설정 필요.

## 다음 학습

AWS 15강 — Fargate: CPU/메모리, 네트워크, IP 할당, 비용 및 Private Subnet 운영.

참고: [AWS Service Connect 공식 문서](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/service-connect-concepts.html)
