# ECS HTTPS (보충)

## 핵심 개념
ECS는 컨테이너 실행 관리 서비스, ECR은 Docker 이미지 저장소다. ECS + ALB + ACM 구성에서는 Let's Encrypt가 필요하지 않다.
```text
사용자 -- HTTPS 443 --> ALB (ACM 인증서)
ALB -- HTTP 8080 --> ECS Task (Private Subnet)
```
```javascript
app.listen(8080, "0.0.0.0");
```
## 설정 흐름
ACM 인증서 발급 → ALB HTTPS Listener 연결 → Target Group → ECS Service 연결 → Route 53 Alias 연결.
Fargate/awsvpc 구성에서는 일반적으로 IP 타입 Target Group을 사용한다.
## 기억할 점
TLS Termination은 ALB에서 HTTPS를 종료하는 방식이다. 내부 구간도 HTTPS로 구성할 수 있다. SSL 처리만을 위한 Nginx/Certbot은 불필요하다. EC2에도 같은 방식이 적용된다. ECS 자체가 인증서를 자동 적용하는 것은 아니다. ALB 없이 직접 공개한다면 별도 TLS 구성이 필요하다.
