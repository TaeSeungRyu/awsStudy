# AWS — Systems Manager (SSM) 심화

## 1. 개념

Systems Manager는 관리 대상 서버의 원격 접속, 명령 실행, 설정 관리 및 운영 자동화를 제공한다. Session Manager는 SSM의 하위 기능이다.

| 기능 | 역할 |
|---|---|
| Session Manager | 원격 터미널 및 포트 포워딩 |
| Run Command | 여러 서버에 명령 일괄 실행 |
| Parameter Store | 설정값 및 암호화 문자열 관리 |
| Patch Manager | OS 패치 관리 |
| Automation | 운영 작업 자동화 |
| Fleet Manager | 서버 통합 관리 |
| State Manager | 설정 상태 유지 |
| Inventory | 시스템 및 소프트웨어 정보 수집 |

## 2. 동작 구조

```mermaid
flowchart TD
    PC[개발자 PC: AWS CLI + Plugin] --> SSM[AWS Systems Manager]
    Console[AWS Console] --> SSM
    Agent[Private EC2: SSM Agent + IAM Role] -->|HTTPS 443 아웃바운드| EP[Interface Endpoint 또는 NAT]
    EP --> SSM
    Agent -->|TCP 5432| RDS[Private RDS]
```

SSM Agent가 아웃바운드 연결을 시작한다. EC2의 Public IP, SSH 인바운드 22번 포트, PEM 파일 없이 기본 Session Manager 접속이 가능하다.

필수 조건: Agent 실행, EC2 IAM 권한, 사용자 IAM 권한, 네트워크 연결.

## 3. Agent 설치 및 확인

Amazon Linux 2023 등 일부 AMI에는 기본 설치되어 있다.

```bash
sudo systemctl status amazon-ssm-agent
sudo systemctl start amazon-ssm-agent
sudo systemctl enable amazon-ssm-agent
# 미설치 시: 패키지 저장소 접근 필요
sudo dnf install -y amazon-ssm-agent
sudo tail -f /var/log/amazon/ssm/amazon-ssm-agent.log
```

Ubuntu는 설치 방식에 따라 서비스 이름 및 명령이 다르다.

## 4. IAM 설정

| 대상 | 권한 |
|---|---|
| EC2 IAM Role | AmazonSSMManagedInstanceCore |
| 개발자 | ssm:StartSession, ssm:TerminateSession, ssm:ResumeSession 등 |
| Run Command 사용자 | ssm:SendCommand 및 결과 조회 권한 등 |

IAM → Roles → Create role → AWS service → EC2 → AmazonSSMManagedInstanceCore → ec2-ssm-role.

EC2 → Instances → 대상 선택 → Actions → Security → Modify IAM role.

기존 Role이 있다면 필요한 Policy를 추가할 수 있다. 사용자 권한은 대상 인스턴스와 Document 등을 제한하여 최소 권한으로 구성한다.

## 5. VPC Endpoint

NAT 없는 Private Subnet의 서울 리전 예시.

| 서비스 이름 | 유형 | 역할 |
|---|---|---|
| com.amazonaws.ap-northeast-2.ssm | Interface | SSM API |
| com.amazonaws.ap-northeast-2.ssmmessages | Interface | 명령 및 세션 통신 |
| com.amazonaws.ap-northeast-2.ec2messages | Interface | 구형 Agent 등 필요 시 |
| com.amazonaws.ap-northeast-2.logs | Interface | 로그 전송 시 |
| com.amazonaws.ap-northeast-2.monitoring | Interface | 지표 전송 시 |
| com.amazonaws.ap-northeast-2.s3 | Gateway (일반적) | S3 로그, Agent 업데이트 등 |
| com.amazonaws.ap-northeast-2.kms | Interface | KMS 기능 사용 시 |

최신 Agent는 가능한 경우 ssmmessages를 우선 사용한다. ec2messages는 항상 필요한 것은 아니다.

VPC → Endpoints → Create endpoint → AWS services → Interface → VPC/Subnet 선택 → Private DNS 활성화 → SG 선택.

- EC2 SG: Endpoint 방향 TCP 443 아웃바운드 허용. SSM 전용 인바운드 불필요.
- Endpoint SG: EC2 SG로부터 TCP 443 인바운드 허용.
- VPC DNS resolution 및 DNS hostnames 활성화.

## 6. Session Manager — 웹 및 일반 PC

웹: EC2 → Instances → Connect → Session Manager → Connect.

Windows PC에는 AWS CLI v2와 Session Manager Plugin을 설치한다. 접속하는 PC에는 SSM Agent가 필요하지 않다.

```powershell
aws --version
session-manager-plugin
aws configure sso
aws sso login
aws ssm start-session --target i-0123456789abcdef0 --region ap-northeast-2
```

SSO 프로필을 별도로 생성했다면 `--profile`을 지정한다. IAM Access Key를 사용하는 경우 `aws configure`도 가능하지만 임시 인증을 권장한다.

접속 후 `whoami`, `pwd`, `docker ps`, `docker logs backend` 등 실행 가능. 기본 세션 OS 사용자가 관리자 권한을 가질 수 있으므로 주의한다.

### Private RDS 포트 포워딩

```powershell
aws ssm start-session --target i-0123456789abcdef0 --document-name AWS-StartPortForwardingSessionToRemoteHost --parameters "host=my-db.example.com,portNumber=5432,localPortNumber=15432" --region ap-northeast-2
```

DBeaver에서 localhost:15432, 실제 DB 이름 및 DB 계정으로 접속한다. EC2에서 RDS 주소를 해석하고 5432에 접근할 수 있어야 하며 RDS SG에 EC2 SG를 허용한다. 세션 유지 필요. TLS 호스트명 검증 설정도 확인한다.

## 7. Run Command

Session Manager는 대화형 터미널, Run Command는 비대화형 명령 전달 및 일괄 실행이다.

Systems Manager → Run Command → Run command → AWS-RunShellScript → Commands → 대상 서버 선택 → Run.

```bash
docker ps
df -h
free -m
```

```powershell
aws ssm send-command --instance-ids i-0123456789abcdef0 --document-name AWS-RunShellScript --parameters "commands=docker ps" --region ap-northeast-2
```

반환된 Command ID로 실행 결과를 조회할 수 있다. 여러 서버를 태그로 선택하거나 동시 실행 수와 오류 허용 수를 제한할 수 있다. Linux Run Command는 일반적으로 root 권한으로 실행되므로 권한 제한이 중요하다.

## 8. SSM Document

SSM 작업을 정의한 JSON/YAML 문서.

| Document | 역할 |
|---|---|
| AWS-RunShellScript | Linux 명령 |
| AWS-RunPowerShellScript | Windows 명령 |
| AWS-StartPortForwardingSession | 포트 포워딩 |
| AWS-StartPortForwardingSessionToRemoteHost | 원격 호스트 포워딩 |
| AWS-RunPatchBaseline | 패치 작업 |
| AWS-UpdateSSMAgent | Agent 업데이트 |

사용자 정의 Command Document 예시:

```yaml
schemaVersion: '2.2'
description: Check server status
mainSteps:
  - action: aws:runShellScript
    name: checkServer
    inputs:
      runCommand:
        - docker ps
        - df -h
        - free -m
```

## 9. Parameter Store

Systems Manager → Parameter Store → Create parameter.

| 유형 | 의미 |
|---|---|
| String | 일반 문자열 |
| StringList | 쉼표로 구분된 문자열 |
| SecureString | KMS 암호화 문자열 |

예시: `/production/backend/DB_HOST`, `/production/backend/DB_PASSWORD`.

ECS Task Definition의 컨테이너 설정:

```json
{
  "secrets": [
    {
      "name": "DB_PASSWORD",
      "valueFrom": "arn:aws:ssm:ap-northeast-2:123456789012:parameter/production/backend/DB_PASSWORD"
    }
  ]
}
```

Django에서는 `os.getenv("DB_PASSWORD")`로 사용한다.

Task Execution Role에 `ssm:GetParameters`, 고객 관리형 KMS 키 사용 시 `kms:Decrypt` 등 필요한 권한을 부여한다. Private Subnet은 SSM API 접근 경로도 필요하다. 컨테이너에 SSM Agent를 설치할 필요는 없다. 값 변경 시 이미 실행 중인 Task에는 자동 반영되지 않으므로 재배포가 필요하다. 애플리케이션이 SDK로 직접 조회하는 경우에는 Task Role을 사용한다.

## 10. Patch Manager 및 기타 기능

Patch Manager는 패치 정책에 따라 관리 대상 서버의 OS 패치 및 준수 상태를 관리한다. 패키지 저장소 접근 경로가 필요하다. Fargate 호스트 OS는 AWS가 관리하며 컨테이너 이미지 내부 패키지는 개발자가 업데이트한다.

Automation은 운영 작업을 자동화하고 State Manager는 설정 상태를 유지한다. Hybrid Activations를 통해 지원되는 AWS 외부 서버도 관리 대상으로 등록할 수 있다. 지원 OS, Agent, 네트워크 및 서비스 등급 조건을 확인한다.

## 11. CloudWatch / CloudTrail 연동

| 서비스 | 역할 |
|---|---|
| CloudTrail | StartSession, TerminateSession, SendCommand 등 API 활동 감사 |
| CloudWatch Logs | 설정에 따라 일반 셸 세션 및 명령 결과 기록 |
| S3 | 로그 및 실행 결과 장기 보관 |

포트 포워딩 및 SSH 터널 내부 통신은 Session Manager 세션 로깅으로 기록되지 않는다. SQL 감사는 DB 자체 감사 기능 등을 사용한다.

## 12. 연결 실패 체크리스트

- [ ] EC2 Running 상태
- [ ] SSM Agent 설치 및 실행
- [ ] EC2 IAM Role 권한 확인
- [ ] NAT 또는 필요한 Endpoint 확인
- [ ] Endpoint SG TCP 443 확인
- [ ] Private DNS 및 VPC DNS 설정 확인
- [ ] 사용자 StartSession 권한 확인
- [ ] 로컬 CLI 인증, Plugin, 리전 확인

## 13. 복습 문제

1. EC2 20대에서 docker ps를 일괄 실행하려면? → Run Command
2. EC2의 대표 SSM Policy는? → AmazonSSMManagedInstanceCore
3. 기본 Session Manager 접속에 SSH 22번 인바운드가 필요한가? → 아니다.
4. ECS 환경변수 주입 설정 위치는? → Task Definition
5. 누가 Run Command를 요청했는지 확인하는 서비스는? → CloudTrail (SendCommand API 기록)
6. Parameter Store 변경 시 실행 중인 ECS 환경변수가 자동 변경되는가? → 아니다. 새로운 Task 실행 필요.

## 14. 공식 참고 문서

- [Systems Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/what-is-systems-manager.html)
- [Session Manager Plugin](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-working-with-install-plugin.html)
- [AWS CLI 설치](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html)

설정 및 명령어는 서울 리전 기반 학습 예시이며 실제 AWS 계정에서 실행 검증하지 않았다. 콘솔 UI 및 서비스 요건은 변경될 수 있다.

다음 학습: AWS 21강 — Secrets Manager & Parameter Store.
