# Network ACL

## 핵심 개념
Subnet 경계의 Stateless 방화벽이다. Allow와 Deny가 있으며 작은 규칙 번호부터 첫 일치 규칙을 적용한다.
| 구분 | SG | NACL |
|---|---|---|
| 범위 | 네트워크 인터페이스 | Subnet |
| 상태 | Stateful | Stateless |
| 규칙 | Allow | Allow/Deny |
| 응답 | 자동 허용 | 별도 규칙 필요 |
## 예시
외부 HTTPS 호출: Outbound TCP 443 및 Inbound 임시 포트 범위 허용 필요(예: 1024–65535, 실제 범위는 환경에 따라 다름).
## 콘솔
VPC → Network ACLs → Inbound/Outbound rules → Subnet associations.
## 기억할 점
기본 NACL은 일반적으로 전체 허용, 새 Custom NACL은 기본 전체 거부다. 보통 SG 중심으로 관리하고 NACL은 추가적인 서브넷 단위 통제에 활용한다.
