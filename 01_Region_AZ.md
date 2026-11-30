# Region과 AZ

## 핵심 개념
Region은 AWS의 지리적 서비스 지역, AZ는 리전 안의 독립적인 장애 격리 영역이다.

| 구분 | 예시 |
|---|---|
| Region | 서울 ap-northeast-2 |
| AZ | ap-northeast-2a, ap-northeast-2b |

## 구조
```text
서울 Region
 ├─ AZ A: Subnet A / EC2 A
 └─ AZ B: Subnet B / EC2 B
```
## 실무
ALB와 여러 AZ의 서버를 구성하면 한 AZ 장애에 대비할 수 있다. 단, 데이터와 애플리케이션도 장애 대응 구조가 필요하다.
## 콘솔
상단 Region 선택 → EC2 또는 VPC에서 AZ 확인.
## 기억할 점
VPC는 리전 범위, Subnet과 EBS는 AZ 범위다. AZ 이름은 계정별 물리적 매핑이 다를 수 있다.
