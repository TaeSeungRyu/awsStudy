# Security Group

## 핵심 개념
서버들의 그룹이 아니라 재사용 가능한 네트워크 허용 정책의 집합이다. Stateful이며 Allow 규칙만 있다.
| 대상 | Inbound | Outbound |
|---|---|---|
| ALB SG | TCP 443 인터넷 | EC2 8080 허용 |
| EC2 SG | TCP 8080 ALB SG | 필요한 외부 통신 |
## 콘솔
EC2 → Security Groups → Create → Inbound/Outbound rules → EC2 또는 ALB에 연결.
## 기억할 점
여러 EC2가 같은 SG를 공유할 수 있고 하나의 EC2에 여러 SG를 적용하면 허용 규칙의 합집합이 적용된다. 허용된 연결의 응답은 자동 허용된다. 새 SG는 기본적으로 인바운드 없음, 아웃바운드 전체 허용이며 VPC 기본 SG는 같은 SG의 인바운드를 허용한다. OS 방화벽은 별도다.
