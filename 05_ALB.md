# Application Load Balancer

## 핵심 개념
ALB는 HTTP/HTTPS 요청을 Listener 규칙에 따라 Target Group으로 전달한다.
```text
Internet → IGW → ALB:443 → Private EC2:8080
```
| Host | Target Group |
|---|---|
| aa.bb.c | 10.1.1.10:8080 |
| ee.dd.q | 10.1.1.10:8181 |
## 콘솔
EC2 → Target Groups 생성 및 대상 등록 → Load Balancers → Application Load Balancer → VPC 및 Subnet 선택 → Listener/Rules 설정.
## 주의
일반적인 인터넷용 ALB는 두 개 이상의 AZ의 Public Subnet을 선택한다. Health Check 경로와 SG를 설정한다. ALB SG는 443, EC2 SG는 ALB SG로부터 8080을 허용한다. 도메인 연결과 인증서는 별도 설정이다.
