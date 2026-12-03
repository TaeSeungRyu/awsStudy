# AWS — VPC Endpoint

## 1. 개념

VPC Endpoint는 VPC 내부에서 지원되는 AWS 서비스에 인터넷을 거치지 않고 접근하는 기능이다. 해당 서비스 접근에는 NAT Gateway, Internet Gateway, Public IP가 필요하지 않다. 일반 외부 API 접근을 제공하지는 않는다.

## 2. Gateway와 Interface 비교

| 항목 | Gateway Endpoint | Interface Endpoint |
|---|---|---|
| 목적 및 통신 방향 | VPC에서 AWS 서비스 접근 | 동일 |
| 연결 방식 | Route Table에 서비스 경로 추가 | ENI 및 Private IP (AWS PrivateLink) |
| 설정 대상 | Route Table | Subnet, Security Group |
| Private DNS | 별도 설정 불필요 | 일반적으로 활성화 |
| 대표 서비스 | S3, DynamoDB | ECR, SSM, CloudWatch Logs 등 |
| Endpoint 자체 비용 | 무료 | AZ별 시간당 및 데이터 처리 비용 |

설정 과정과 목적은 유사하지만 통신 경로를 만드는 원리가 다르다. S3는 두 방식 모두 지원하며 일반적인 동일 VPC 접근에는 Gateway 방식이 경제적이다.

```mermaid
flowchart LR
 A[EC2 / ECS] --> B[Route Table] --> C[Gateway Endpoint] --> D[S3 / DynamoDB]
 E[EC2 / ECS] --> F[Interface Endpoint ENI] --> G[AWS PrivateLink] --> H[ECR / SSM / Logs]
 DNS[Private DNS] -. 이름 해석 .-> F
```

## 3. Gateway Endpoint 설정

AWS Console → VPC → Endpoints → Create endpoint

- Service: `com.amazonaws.ap-northeast-2.s3`
- Type: Gateway
- VPC: 애플리케이션 VPC
- Route tables: 애플리케이션 Subnet에 연결된 Route Table
- Policy: 학습용 Full access 또는 필요한 범위의 Custom Policy

생성하면 AWS가 서비스 Prefix List에 대한 경로를 자동 추가한다.

| Destination | Target |
|---|---|
| 10.0.0.0/16 | local |
| 0.0.0.0/0 | nat-1234 (기존 NAT가 있는 경우) |
| pl-xxxxxxxx (S3) | vpce-1234 |

S3 트래픽은 Endpoint로, 일반 인터넷 트래픽은 기존 NAT로 전달된다. Gateway Endpoint에는 별도의 ENI나 SG를 설정하지 않는다. 호출 서버의 SG outbound 및 NACL은 통신을 허용해야 한다.

## 4. Interface Endpoint 설정 실습 (ECR)

### 4.1 Security Group 생성

VPC → Security groups → Create security group

- Name: `sg-endpoint`
- VPC: ECS가 사용하는 VPC
- Inbound: HTTPS / TCP 443 / Source: `sg-ecs`
- ECS SG outbound: Endpoint 방향 TCP 443 허용

### 4.2 Endpoint 생성

VPC → Endpoints → Create endpoint

| 항목 | 예시 설정 |
|---|---|
| Name tag | endpoint-ecr-api |
| Type | AWS services |
| Service | com.amazonaws.ap-northeast-2.ecr.api |
| Endpoint type | Interface |
| VPC | production-vpc |
| Subnets | private-subnet-a, private-subnet-b (AZ별 하나) |
| Enable DNS name | 활성화 |
| IP address type | IPv4 |
| Security groups | sg-endpoint |
| Policy | Full access (학습용) |

Create endpoint 클릭 후 상태가 Available인지 확인한다. 선택한 Subnet마다 ENI와 Private IP가 생성된다. EC2 → Network Interfaces에서도 확인 가능하다.

### 4.3 Private DNS 확인

VPC → Your VPCs → 해당 VPC → Actions → Edit VPC settings

- Enable DNS resolution 활성화
- Enable DNS hostnames 활성화

Private DNS를 활성화하면 기존 서비스 도메인(예: `api.ecr.ap-northeast-2.amazonaws.com`)이 VPC 내부에서 Endpoint의 Private IP로 해석된다. 애플리케이션 코드나 ECS 이미지 주소를 변경할 필요가 없다. 일반적으로 Route Table의 local 경로를 사용한다.

## 5. ECS Fargate에서 ECR 이미지 다운로드

최신 Linux Fargate에서 일반적인 동일 리전 ECR Private Image를 NAT 없이 다운로드하는 구성:

| 서비스 이름 (서울 리전) | 유형 | 역할 |
|---|---|---|
| com.amazonaws.ap-northeast-2.ecr.api | Interface | ECR API 및 인증 |
| com.amazonaws.ap-northeast-2.ecr.dkr | Interface | Docker Registry |
| com.amazonaws.ap-northeast-2.s3 | Gateway | 이미지 레이어 다운로드 |
| com.amazonaws.ap-northeast-2.logs | Interface | awslogs 사용 시 로그 전송 |

ECR 이미지 레이어는 S3에 저장된다. ECS Task Execution Role의 ECR 접근 권한도 필요하다. Secret 주입 등 다른 기능을 사용하면 추가 Endpoint와 IAM 권한이 필요할 수 있다. Pull-through cache의 최초 외부 이미지 가져오기 등 예외는 별도 검토한다.

```mermaid
flowchart TD
 A[Fargate Task - Private Subnet] --> B[ecr.api Interface]
 A --> C[ecr.dkr Interface]
 A --> D[S3 Gateway]
 A --> E[Logs Interface - 필요 시]
 B --> F[ECR]
 C --> F
 D --> G[S3 이미지 레이어]
 E --> H[CloudWatch Logs]
```

## 6. Endpoint Policy와 IAM

Endpoint Policy는 해당 Endpoint를 통한 접근 범위를 제한한다. IAM 권한을 대신 부여하지 않는다. 서비스별 Endpoint Policy 지원 여부가 다르다.

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": "*",
    "Action": ["s3:GetObject", "s3:PutObject"],
    "Resource": "arn:aws:s3:::my-upload-bucket/*"
  }]
}
```

위 정책은 특정 Bucket 접근 제한 예시이다. ECR 이미지 다운로드에 같은 S3 Endpoint를 사용하면 ECR 레이어 저장 Bucket 접근도 허용해야 한다.

- SG: 네트워크 통신 권한
- IAM Policy: 호출 주체의 AWS API 권한
- Endpoint Policy: Endpoint를 통한 접근 제한
- Bucket Policy: S3 리소스 자체의 접근 권한

## 7. 비용 및 운영

Gateway Endpoint 자체는 무료다. Interface Endpoint는 사용하지 않아도 생성 상태에서 시간당 비용이 발생하며 데이터 처리 비용도 있다. 예를 들어 3종류를 2개 AZ에 각각 배치하면 6개 Endpoint-AZ 조합이 과금 대상이며 월 730시간 기준 4,380 Endpoint-hours이다. 실제 금액은 리전별 요금에 따른다.

NAT Gateway는 일반 인터넷 접근이 가능하므로 외부 API 호출이 필요한 경우 유용하다. NAT와 Endpoint를 혼합할 수도 있다. Interface Endpoint는 동일 VPC 내 여러 ECS 서비스가 공유할 수 있으며 반드시 ECS와 동일한 Subnet에 있어야 하는 것은 아니다. 여러 AZ 배치는 가용성을 높이지만 비용도 증가한다.

## 8. 복습 문제 및 정답

1. Gateway Endpoint가 연결되는 대상은? → Route Table
2. Interface Endpoint 생성 시 만들어지는 것은? → ENI와 Private IP
3. Private DNS의 목적은? → 기존 AWS 서비스 주소를 Endpoint IP로 해석
4. NAT 없는 일반적인 Fargate ECR Pull 구성은? → ecr.api, ecr.dkr, S3 Endpoint
5. Endpoint만으로 일반 인터넷 API에 접근 가능한가? → 불가능

## 9. 핵심 정리

**Gateway = Route Table / Interface = ENI + Private IP + Security Group.**

둘의 목적과 통신 방향은 동일하며 기존 네트워크에 AWS 서비스 전용 경로를 추가하는 방식이 다르다. Private DNS가 정상이라면 ECS에서 Interface Endpoint를 별도로 지정하지 않는다.

학습용 설정 예시이며 실제 AWS 환경에서 배포 검증하지 않았다.

## 참고 문서

- [Interface Endpoint 생성](https://docs.aws.amazon.com/vpc/latest/privatelink/create-interface-endpoint.html)
- [Gateway Endpoint](https://docs.aws.amazon.com/vpc/latest/privatelink/gateway-endpoints.html)
- [ECR VPC Endpoint](https://docs.aws.amazon.com/AmazonECR/latest/userguide/vpc-endpoints.html)

다음 학습: AWS 18강 — CloudWatch
