# EBS

## 핵심 개념
EC2에 연결하는 블록 스토리지(가상 디스크)다. OS, 데이터, 로그용 디스크를 분리할 수 있다.
| 유형 | 용도 |
|---|---|
| gp3 | 일반 SSD |
| gp2 | 기존 범용 SSD |
| io2 | 고성능 IOPS |
| st1/sc1 | HDD 기반 대용량 |
## 콘솔
EC2 → Elastic Block Store → Volumes → Create / Attach / Modify volume / Create snapshot.
## 기억할 점
EC2와 같은 AZ의 볼륨을 연결한다. Snapshot으로 다른 AZ에 새 볼륨을 복원할 수 있다. 용량 증설 후 OS 파일시스템 확장이 필요할 수 있고 직접 축소는 불가하다. DB 백업은 데이터 일관성을 고려한다. 중지해도 디스크는 유지된다.
