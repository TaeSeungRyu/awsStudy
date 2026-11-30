# ACM과 SSL/TLS

## 핵심 개념
ACM은 인증서 발급 및 갱신을 관리한다. 인증서는 Route 53이 아니라 ALB 또는 CloudFront에 연결한다.
```text
도메인 확보 → ACM 인증서 요청 → DNS CNAME 검증 → 발급 → ALB/CloudFront 연결
```
| 대상 | 인증서 리전 |
|---|---|
| CloudFront | us-east-1 |
| 서울 ALB | ap-northeast-2 |
## 콘솔
ACM → Request public certificate → 도메인 입력 → DNS validation → Route 53에 검증 CNAME 등록 → 발급 후 서비스에 연결.
## 자동 갱신
갱신 가능한 ACM 발급 인증서를 지원 서비스에서 사용하고 DNS 검증 CNAME을 유지한다. 외부에서 가져온 인증서는 ACM이 자동 갱신하지 않는다. 일반적인 비내보내기 공개 인증서는 무료이며 내보내기 가능한 공개 인증서는 유료다.
## 주의
도메인 구매만으로 인증서가 자동 발급되지는 않는다. 외부 구매 도메인도 사용 가능하다. *.example.com은 example.com 자체나 다단계 하위 도메인을 포함하지 않는다. 도메인 등록 갱신은 별도다.
