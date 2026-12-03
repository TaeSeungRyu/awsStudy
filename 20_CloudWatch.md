# AWS — CloudWatch

## 1. 개념
AWS 리소스 및 애플리케이션의 성능, 상태, 로그를 모니터링하는 서비스.

| 구성 | 역할 |
|---|---|
| Metrics | 시간에 따른 수치 데이터 |
| Logs | 로그 수집 및 보관 |
| Logs Insights | 로그 검색 및 집계 |
| Alarms | 조건 감시 및 알림·작업 실행 |
| Dashboards | 통합 모니터링 화면 |

## 2. Metrics

| 서비스 | 대표 지표 |
|---|---|
| EC2 | CPUUtilization, NetworkIn, NetworkOut |
| ECS | CPUUtilization, MemoryUtilization |
| RDS | DatabaseConnections, FreeStorageSpace, CPUUtilization |
| ALB | RequestCount, TargetResponseTime, HTTPCode_Target_5XX_Count |

콘솔: CloudWatch → Metrics → All metrics.

- Namespace: 지표 분류 (예: AWS/ECS)
- Metric name: 지표 이름 (예: CPUUtilization)
- Dimension: 지표 대상 구분 (ClusterName=production-cluster, ServiceName=backend-service)
- Statistic: Average, Maximum, Sum 등 집계 방식
- Period: 집계 시간 단위

## 3. CloudWatch Logs

Log Group은 관련 로그의 관리 단위, Log Stream은 개별 발생 주체의 로그 흐름, Log Event는 개별 메시지와 시간이다.

```text
/ecs/backend                     # Log Group
  ecs/backend/task-001           # Log Stream
  ecs/backend/task-002
/ecs/frontend
  ecs/frontend/task-003
```

ECS Task가 교체되어도 기존 로그는 보존 정책에 따라 유지된다. 컨테이너의 stdout/stderr를 awslogs 드라이버로 전송할 수 있다.

## 4. ECS 설정 실습

콘솔: ECS → Task definitions → backend → Create new revision → Container → Logging.

Task Definition의 컨테이너 설정 일부:

```json
{
  "name": "backend",
  "image": "123456789012.dkr.ecr.ap-northeast-2.amazonaws.com/backend:v1",
  "logConfiguration": {
    "logDriver": "awslogs",
    "options": {
      "awslogs-group": "/ecs/backend",
      "awslogs-region": "ap-northeast-2",
      "awslogs-stream-prefix": "ecs"
    }
  }
}
```

1. CloudWatch → Logs → Log groups에서 `/ecs/backend`를 미리 생성한다.
2. Task Execution Role에 `AmazonECSTaskExecutionRolePolicy`를 연결한다 (Fargate 기준).
3. 새 Task Definition revision을 등록하고 ECS Service를 업데이트한다.
4. CloudWatch → Logs → Log groups → /ecs/backend → Log streams에서 확인한다.

기본 실행 Role 정책은 `logs:CreateLogStream`, `logs:PutLogEvents`를 포함한다. `awslogs-create-group: true`로 그룹까지 자동 생성하려면 `logs:CreateLogGroup` 권한을 추가해야 한다.

Private Subnet의 Fargate는 NAT Gateway 또는 `com.amazonaws.ap-northeast-2.logs` Interface Endpoint를 통해 Logs에 접근한다. Endpoint SG는 ECS SG에서 TCP 443 접근을 허용한다. Private DNS를 활성화하면 기존 서비스 주소를 그대로 사용한다.

```mermaid
flowchart LR
    A[Django stdout/stderr] --> B[awslogs]
    B --> C[CloudWatch Logs]
    C --> D[Log Group / Log Stream]
    D --> E[Logs Insights]
```

## 5. Logs Insights

콘솔: CloudWatch → Logs Insights → Log Group 및 기간 선택 → Run query.

최근 100건:
```sql
fields @timestamp, @message
| sort @timestamp desc
| limit 100
```

ERROR 검색:
```sql
fields @timestamp, @message
| filter @message like /ERROR/
| sort @timestamp desc
| limit 100
```

5분 단위 오류 집계:
```sql
filter @message like /ERROR/
| stats count(*) as errorCount by bin(5m)
```

## 6. Alarms와 SNS

콘솔: CloudWatch → Alarms → All alarms → Create alarm.

| 설정 | 예시 |
|---|---|
| Metric | AWS/ECS CPUUtilization |
| Dimension | backend-service |
| Statistic | Average |
| Period | 1 minute |
| Threshold | 80% 이상 |
| Evaluation periods | 5 |
| Datapoints to alarm | 5 |
| Action | SNS Topic |

1분 평균 CPU가 연속 5개 평가 구간에서 임계값을 충족하면 ALARM으로 전환될 수 있다. 누락 데이터 처리 정책도 설정한다.

상태: OK(정상), ALARM(조건 충족), INSUFFICIENT_DATA(판단 데이터 부족).

```mermaid
flowchart LR
    A[ECS Metrics] --> B[CloudWatch Alarm]
    B --> C[SNS Topic]
    C --> D[관리자 이메일]
```

SNS 이메일 구독 확인이 필요하다. Auto Scaling과도 연동할 수 있다.

## 7. CloudWatch Agent

EC2 기본 지표에는 OS 메모리 사용률과 파일시스템 사용률이 포함되지 않는다. Agent를 설치하고 수집 항목을 설정하면 추가 지표 및 로그 파일을 전송할 수 있다.

| 구분 | SSM Agent | CloudWatch Agent |
|---|---|---|
| 목적 | 원격 서버 관리 | 추가 지표 및 로그 수집 |
| 대표 정책 | AmazonSSMManagedInstanceCore | CloudWatchAgentServerPolicy |
| Session Manager | 지원 | 해당 없음 |
| 메모리·파일시스템 수집 | 주된 기능 아님 | 지원 |

두 Agent는 같은 EC2에 설치 가능하다. Private 환경에서 CloudWatch API 지표 전송에는 monitoring Interface Endpoint, 로그 전송에는 logs Interface Endpoint를 활용할 수 있다. ECS Fargate 기본 서비스 지표와 awslogs에는 Agent 직접 설치가 필요 없다. 상세 컨테이너 관측에는 Container Insights를 검토한다.

## 8. Dashboard 및 비용

Dashboard에 Next.js/Django CPU, 메모리, RDS 연결 수, ALB 응답 시간 및 5xx 오류 등을 배치할 수 있다.

과금 항목: 로그 수집·저장, Logs Insights 스캔량, Custom Metrics, Alarms, Dashboard, Container Insights 등.

Log Group의 Retention을 설정한다. 개발 7일, 테스트 14일, 운영 30~90일은 예시이며 회사 정책에 따라 결정한다. 기본 무기한 보존은 비용 증가에 주의한다. 민감정보를 로그에 출력하지 않는다.

## 9. 복습

1. ECS 로그 설정 위치? → Task Definition.
2. Fargate awslogs 권한? → Task Execution Role.
3. EC2 OS 메모리 지표 수집? → CloudWatch Agent.
4. 로그 쿼리 분석? → Logs Insights.
5. 이메일 알림 연동? → SNS.

공식 문서: https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html

설정값은 학습용 예시이며 실제 배포 검증은 하지 않았다.
