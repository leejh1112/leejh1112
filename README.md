# 이지형 · Cloud Engineer

> 장애나 병목이 생기면 자원을 무작정 늘리기 전에 로그와 지표로 원인을 추적하고, 변경에 따른 추가 리스크까지 확인합니다.

부트캠프에서 EC2 기반 3-Tier, 쿠버네티스(EKS), AWS와 GCP를 함께 쓰는 서비스를 차례로 만들었습니다.

📧 mr.jihyung@gmail.com

## 프로젝트

### [VetCore: 멀티클라우드 진료 예약 서비스](https://github.com/leejh1112/vetcore)
**최종 팀 프로젝트 · 5명 · 2026.11.20 ~ 12.21**

월 1회 열리는 예약에 몰리는 요청을 EKS에서 처리하고, 서울 리전이 멈추면 GCP로 전환하는 서비스입니다.

- WEB·WAS 이미지와, AWS·GCP에서 함께 쓰는 Kustomize 배포 구성을 만들었습니다.
- 예약이 몰려도 조회가 막히지 않게 동시 처리 수를 제한하고, 예약이 열리기 전에 파드를 미리 늘리게 했습니다.
- k6로 부하 시험을 반복하며 병목을 고쳤습니다. 목표 1,200 RPS 시험에서 약 352만 건을 실패 없이 처리했습니다.

`EKS` `GKE` `Karpenter` `KEDA` `Argo CD` `Kustomize` `Terraform` `k6`

### [PetClinic on EKS](https://github.com/leejh1112/petclinic-eks)
**개인 프로젝트 · 2026.10.22 ~ 10.28**

Spring 애플리케이션을 컨테이너로 만들어 EKS에 배포하고, 쿠버네티스가 실제로 어떻게 움직이는지 실험했습니다.

- 네트워크, EKS, RDS, 이미지, 배포 설정까지 혼자 구성했습니다.
- 자동 확장, 노드 비우기, DB 파드 전환을 실험하고 결과를 기록했습니다.
- Ingress에서 Gateway API로 옮기는 과정을 실습했습니다.

`EKS` `Docker` `Kustomize` `RDS` `Gateway API` `CloudWatch`

### [AWS 3-Tier: WAS 계층](https://github.com/leejh1112/aws-3tier-was)
**중간 팀 프로젝트 · 4명 · 2026.09.14 ~ 10.01**

4명이 나눠 만든 3-Tier 서비스에서 WAS 계층을 맡았습니다.

- 새 서버가 볼륨 연결부터 앱 배포, 상태 확인까지 스스로 마치게 했습니다.
- 비밀번호는 Parameter Store에서 읽고, 로그는 서버가 사라져도 남도록 구성했습니다.
- JMeter로 최대 500 RPS까지 부하를 걸어, 요청 수에 따라 서버가 2대에서 4대로 늘고 다시 줄어드는 것을 확인했습니다.

`EC2 Auto Scaling` `ALB` `Tomcat` `SSM` `Lambda` `EventBridge` `JMeter`

## 기술

| 분야 | 써 본 것 | 해 본 일 |
|---|---|---|
| **AWS** | VPC, EC2, ALB, EKS, RDS, S3, Lambda, EventBridge, SSM, CloudWatch | 3-Tier와 EKS 구성, 자동 확장, 비밀값과 로그 관리 |
| **GCP** | GKE, Cloud SQL, HTTPS 로드밸런서 | 재해 복구용 배포 구성과 진입 경로 |
| **컨테이너** | Docker, Kubernetes, Kustomize, Argo CD, Argo Rollouts | 이미지 작성, 클라우드별 설정 분리, 프로브와 PDB 조정 |
| **확장** | KEDA, HPA, Karpenter | 요청 수·CPU 기준 확장, 노드 종류와 배치 조정 |
| **IaC** | Terraform | S3 버킷과 수명 주기 작성. GCP 로드밸런서 모듈은 팀원과 함께 작성 |
| **성능·모니터링** | k6, JMeter, JFR, Grafana, Prometheus | 부하 시험, 락과 스레드 분석, 대시보드 작성 |
| **서버** | Linux, Nginx, Tomcat, Bash | systemd 종료 순서, 볼륨 연결, 로그 회전 |

## 자격증

| 자격증 | 취득 |
|---|---|
| AWS Certified Solutions Architect – Associate | 2026.11 |
| 정보처리기사 | 2026.09 |

## 교육

**AI MSP 베스핀글로벌의 멀티클라우드(AWS·Azure·GCP·NCP) 엔지니어 부트캠프 5기** · 2026.06 ~ 2026.12 (1,000시간)

## 학력

**경동대학교 컴퓨터공학과** · 2027.02 졸업 예정
