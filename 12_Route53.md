# Route 53

## 핵심 개념
DNS 서비스로 도메인에 대응하는 접속 주소를 알려준다. HTTP 요청이 통과하는 장비가 아니다.
| Record | 역할 |
|---|---|
| A / AAAA | IPv4 / IPv6 |
| CNAME | 다른 도메인 |
| Alias | ALB/CloudFront 등 AWS 대상 연결 |
| MX | 메일 서버 |
| TXT | 검증 정보 등 |
| NS | 네임서버 |
## 실무
www.example.com → CloudFront, api.example.com → ALB. 루트 도메인은 CNAME 대신 Alias 등을 사용한다.
## 콘솔
Route 53 → Hosted zones → Create hosted zone → Create record → A + Alias → 대상 선택.
외부 구매 도메인은 등록 업체에서 NS를 Route 53으로 변경할 수 있다. 기존 DNS 레코드를 이전해야 한다.
## 기억할 점
Public Hosted Zone은 인터넷 DNS, Private Hosted Zone은 연결된 VPC 등의 내부 DNS용이다. Simple, Weighted, Latency, Failover, Geolocation 등의 정책이 있다. Weighted는 HTTP 요청이 아닌 DNS 응답 비율이다.
