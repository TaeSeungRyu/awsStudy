# CloudFront

## 핵심 개념
글로벌 CDN으로 Edge에서 콘텐츠를 캐싱한다.
```text
Cache Miss: 사용자 → CloudFront → S3
Cache Hit:  사용자 → CloudFront (캐시 응답)
```
| 개념 | 의미 |
|---|---|
| Distribution | 설정 단위 |
| Origin | 원본 서버 |
| Behavior | 경로별 정책 |
| TTL | 캐시 유효 시간 |
| Invalidation | 캐시 무효화 |
| OAC | S3 원본 접근 인증 |
## 실무
기본 Behavior → S3, /api/* → ALB (API 캐시 비활성화 및 필요한 헤더/메서드 전달). S3 REST Origin에 OAC를 사용해 비공개 버킷을 보호한다.
## 콘솔
CloudFront → Create distribution → Origin → Cache policy → Viewer protocol → Default root object(index.html).
## 주의
배포 후 이전 화면이 보이면 캐시 확인. 해시 파일명과 index.html의 짧은 TTL을 활용한다. SPA 하위 경로 새로고침 처리도 필요하다. CloudFront는 VPC 내부에 생성하지 않는다.
