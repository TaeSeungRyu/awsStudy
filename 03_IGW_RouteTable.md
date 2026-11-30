# IGW와 Route Table

## 핵심 개념
IGW는 VPC의 인터넷 연결 게이트웨이. Route Table은 목적지 주소에 따른 다음 경로를 결정한다.
| Destination | Target |
|---|---|
| 10.0.0.0/16 | local |
| 0.0.0.0/0 | igw-xxx |

## 콘솔
VPC → Internet gateways → Create → Attach to VPC.
Route tables → Edit routes → IGW 기본 경로 추가 → Subnet associations.
## 기억할 점
local은 VPC 내부 통신 경로다. 가장 구체적인 목적지 경로가 우선한다. IGW는 방화벽이 아니며 Route Table은 ALB 자체에 붙이는 것이 아니다.
