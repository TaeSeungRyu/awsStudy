# NAT Gateway

## 핵심 개념
Public NAT Gateway는 Private Subnet의 리소스가 외부 IPv4 인터넷으로 연결을 시작할 수 있게 한다.
```text
Private EC2 → NAT Gateway → IGW → Internet
```
| Subnet | 기본 경로 |
|---|---|
| Public | IGW |
| Private | NAT Gateway |
## 콘솔
VPC → NAT gateways → Create → Public Subnet 선택 → Public connectivity → Elastic IP 연결 → Private Route Table 수정.
## 주의
외부에서 시작하는 임의의 연결을 허용하지 않는다. 응답은 돌아올 수 있다. 시간 및 데이터 처리 비용이 발생한다. 위 예시는 전통적인 AZ 단위 Public NAT 구성이다. Private NAT는 별도의 사설 네트워크 연결 용도다.
