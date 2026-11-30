# VPC와 Subnet

## 핵심 개념
VPC는 독립적인 가상 네트워크, Subnet은 그 주소 범위를 나눈 구역이다.
```text
VPC 10.0.0.0/16
 ├─ Public Subnet  10.0.1.0/24
 └─ Private Subnet 10.0.2.0/24
```
| 구분 | Public | Private |
|---|---|---|
| 기본 경로 | IGW | NAT 또는 없음 |
| 일반 용도 | 인터넷용 ALB, Public NAT | API, DB |

## 콘솔
VPC → Your VPCs → Create VPC → Subnets → Create subnet → Route tables에서 연결.
## 주의
Public 여부는 이름이 아니라 IGW로 직접 연결되는 라우팅으로 결정된다. Public EC2의 IPv4 인터넷 통신에는 Public IP와 보안 설정도 필요하다. 모든 Subnet은 하나의 Route Table을 사용한다.
