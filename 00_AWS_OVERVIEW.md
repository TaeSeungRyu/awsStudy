# 전체 아키텍처

## 전체 구조
```mermaid
flowchart TD
 U[사용자] -. DNS 조회 .-> R[Route 53]
 U --> CF[CloudFront]
 CF --> S[S3]
 U --> IG[IGW]
 subgraph VPC
 IG --> A[ALB / Public Subnets]
 A --> E[EC2 / Private Subnet]
 E --- B[EBS]
 E --> N[NAT Gateway / Public Subnet]
 N --> IG
 end
 ACM[ACM] -. 인증서 .-> CF
 ACM -. 인증서 .-> A
```
## 핵심 암기표
| 서비스 | 역할 |
|---|---|
| Region / AZ | 지역 / 독립된 가용 영역 |
| VPC / Subnet | 가상 네트워크 / 주소 구역 |
| IGW / NAT | 인터넷 연결 / 외부로 시작하는 통신 |
| Route Table | 목적지별 다음 경로 |
| SG / NACL | 리소스 / 서브넷 보안 |
| ALB | HTTP 요청 분배 |
| EC2 / EBS | 컴퓨터 / 디스크 |
| S3 / CloudFront | 객체 저장 / 콘텐츠 캐싱 |
| Route 53 / ACM | DNS / 인증서 |
| IAM | AWS 접근 권한 |
| ECS | 컨테이너 실행 관리 |

## 복습할 통신 경로
- 외부 → IGW → ALB → Private EC2
- Private EC2 → NAT → IGW → 인터넷
- 브라우저 → CloudFront → S3 (캐시 미스 시)
- DNS 조회는 HTTP 요청과 별개다. ACM과 EBS 역시 HTTP 전달 장비가 아니다.

그림은 개념도이며 SG, NACL, 라우팅 테이블, 다중 AZ 세부 구성은 생략했다.
