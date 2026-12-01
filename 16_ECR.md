# ECR (Elastic Container Registry)

## 1. 핵심 개념

ECR은 Docker Image를 저장하고 관리하는 AWS의 관리형 이미지 저장소다. Docker Hub와 유사하며 컨테이너를 직접 실행하지 않는다.

| 개념 | 역할 |
|---|---|
| Registry | AWS 계정 및 리전 단위 이미지 저장 공간 |
| Repository | 애플리케이션별 이미지 저장소 |
| Image | 빌드된 컨테이너 이미지 |
| Tag | 이미지 버전 이름 |
| Digest | 이미지 내용을 식별하는 고유 해시 |
| ECS | 컨테이너 실행 및 운영 관리 |
| Fargate | 서버를 직접 관리하지 않고 컨테이너를 실행하는 인프라 |

## 2. 전체 배포 흐름

```mermaid
flowchart TD
 A[소스코드 + Dockerfile] -->|docker build| B[Docker Image]
 B -->|docker push| C[ECR Repository]
 C -->|Image Pull| D[ECS Task]
 E[ECS 배포 요청] --> D
```

**ECR Push만으로 기존 ECS 컨테이너가 교체되지는 않는다.** 새로운 이미지로 배포하려면 ECS 배포 요청이 별도로 필요하다.

## 3. Repository 생성

AWS Console → ECR → Private registry → Repositories → Create repository

- Repository name: backend
- Visibility: Private
- Tag mutability: Immutable (버전 덮어쓰기 방지)
- Encryption: AES-256

프론트엔드와 백엔드의 Repository를 각각 관리할 수 있다.

예시 URI: `123456789012.dkr.ecr.ap-northeast-2.amazonaws.com/backend`

## 4. 이미지 업로드 실습

개인 PC에 Docker, AWS CLI 및 ECR 접근 IAM 권한이 필요하다. 아래 계정 ID는 예시다.

```powershell
# 1. ECR 로그인 (토큰 유효기간 12시간)
aws ecr get-login-password --region ap-northeast-2 | docker login --username AWS --password-stdin 123456789012.dkr.ecr.ap-northeast-2.amazonaws.com

# 2. 이미지 빌드
docker build -t backend:v1.0.0 .

# 3. ECR 주소 태그 추가
docker tag backend:v1.0.0 123456789012.dkr.ecr.ap-northeast-2.amazonaws.com/backend:v1.0.0

# 4. 이미지 업로드
docker push 123456789012.dkr.ecr.ap-northeast-2.amazonaws.com/backend:v1.0.0

# 5. 이미지 다운로드
docker pull 123456789012.dkr.ecr.ap-northeast-2.amazonaws.com/backend:v1.0.0
```

## 5. 버전 관리

- Mutable: 동일 태그 덮어쓰기 가능
- Immutable: 기존 태그 덮어쓰기 불가
- 운영에서는 명시적인 버전 또는 Git Commit Hash 사용 권장
- 이전 이미지와 배포 설정을 보존하면 롤백 가능

## 6. Private Subnet에서 ECR 접근

```mermaid
flowchart TD
 A[ECS Fargate - Private Subnet] --> B[NAT Gateway]
 B --> C[IGW]
 C --> D[ECR 공개 서비스 엔드포인트]
 A --> E[ECR API / DKR Interface Endpoints]
 E --> F[ECR]
 A --> G[S3 Gateway Endpoint]
 G --> H[이미지 레이어 저장소]
```

ECR은 VPC 내부에 배치하는 서비스가 아니다. Private Fargate Task는 NAT 경로 또는 ECR API/DKR Interface Endpoint 및 S3 Gateway Endpoint를 이용할 수 있다. 로그 등 다른 AWS 서비스에는 추가 통신 경로가 필요할 수 있다.

Fargate에서 ECR 이미지를 Pull할 때 Task Execution Role의 권한이 필요하다. 네트워크 경로와 IAM 권한은 별개다.

## 7. 관리 기능 및 비용

| 기능 | 설명 |
|---|---|
| Lifecycle Policy | 오래된 이미지 자동 정리 |
| Image Scanning | 이미지 취약점 검사 |
| Tag Immutability | 태그 덮어쓰기 방지 |
| Repository Policy | 저장소 접근 권한 관리 |
| Replication | 다른 리전 또는 계정으로 복제 |
| Encryption | 이미지 암호화 |

주요 비용은 이미지 저장 용량, 과금 대상 데이터 전송 및 일부 고급 스캔 기능이다. 운영 및 롤백에 필요한 이미지가 Lifecycle Policy로 삭제되지 않도록 주의한다.

## 8. 복습 문제

ECS에서 backend:v1.0.0 컨테이너 3개가 실행 중일 때 backend:v1.1.0을 ECR에 Push하면?

**정답: C. 기존 컨테이너는 v1.0.0으로 계속 실행된다.**

## 9. 다음 학습

ECS Cluster → Task Definition → Task → Service → Fargate
