# IAM (보충)

## 핵심 개념
AWS 리소스에 누가 어떤 행동을 할 수 있는지 관리한다.
| 항목 | 의미 |
|---|---|
| User | IAM 사용자 |
| Group | 사용자 권한 그룹 |
| Policy | 권한 규칙 |
| Role | 맡아서 사용하는 권한 |
| Access Key | API 인증 자격 증명 |
## 콘솔
IAM → Users → Security credentials → Access keys. 장기 키가 필요한 경우에만 발급한다.
## CI/CD
GitHub Actions → OIDC → IAM Role → 임시 자격 증명 → AWS 배포.
## 주의
최소 권한을 적용하고 장기 키를 코드에 저장하지 않는다. SSH Key Pair와 Access Key는 다르다. IAM은 키 자체가 아니라 인증/권한 관리 서비스다. 사람의 접근은 IAM Identity Center 등 임시 자격 증명을 우선 고려한다.
