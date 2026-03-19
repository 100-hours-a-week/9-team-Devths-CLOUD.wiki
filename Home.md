# ☁️ Cloud & Infrastructure Architecture

> 본 문서는 우리 서비스의 클라우드 및 인프라 구조를 한눈에 보여주는 메인 페이지임. <br>
> 상세한 설계와 구현 내용은 각 영역별 문서에서 확인할 수 있도록 구성함. <br>

<br>

## 0. 현재 운영 아키텍처

> 현재 서비스가 운영되고 있는 최종 인프라 구조임. <br>

<img width="450" height="600" alt="image" src="https://github.com/user-attachments/assets/b4686857-4310-4616-b7b8-a9f844bf9e06" />

### 핵심 요약

* Private Subnet 기반으로 주요 서비스를 보호함 <br>
* Kubernetes 기반으로 서비스 배포와 확장을 자동화함 <br>
* GitHub Actions와 ArgoCD 기반으로 배포 자동화를 구성함 <br>
* Prometheus와 Grafana 기반으로 모니터링 체계를 운영함 <br>

<br>

## 1. 아키텍처 진화 요약

> 우리 서비스는 운영 과정에서 발생한 문제를 해결하며 점진적으로 구조를 개선해옴. <br>

| 버전 | 핵심 변화            | 목적                  |
| :- | :--------------- | :------------------ |
| V1 | 단일 EC2 기반 운영     | 빠른 개발 및 초기 배포       |
| V2 | Docker, ALB 도입   | 배포 일관성 및 확장성 확보     |
| V3 | Kubernetes 기반 전환 | 자동화, 운영 안정성, 확장성 강화 |

<br>

## 2. 인프라 설계 및 구현

> 인프라 구조와 기술 선택, 그리고 V1에서 V3까지의 인프라 진화 과정을 정리한 영역임. <br>

* EC2, Docker, Terraform, Kubernetes 도입 과정 정리 <br>
* 네트워크 및 인프라 구조 설계 내용 포함 <br>
* V1 → V2 → V3 인프라 변화 과정 포함 <br>

📄 [인프라 상세 문서](https://github.com/100-hours-a-week/9-team-Devths-CLOUD/wiki/Infrastructure/) <br>

<br>

## 3. CI/CD 설계 및 구현

> 배포 자동화 구조와 GitOps 기반 운영 방식을 정리한 영역임. <br>

* GitHub Actions 기반 CI 구성 <br>
* Helm, ArgoCD 기반 CD 구성 <br>
* V1 → V2 → V3 배포 방식 변화 과정 포함 <br>

📄 [CI/CD 상세 문서](https://github.com/100-hours-a-week/9-team-Devths-CLOUD/wiki/CI-CD/) <br>

<br>

## 4. 모니터링 설계 및 구현

> 서비스 상태를 수집하고 시각화하는 모니터링 체계를 정리한 영역임. <br>

* CloudWatch, Prometheus, Grafana 활용 방식 정리 <br>
* SLI/SLO 및 운영 지표 관리 내용 포함 <br>
* V1 → V2 → V3 모니터링 변화 과정 포함 <br>

📄 [모니터링 상세 문서](https://github.com/100-hours-a-week/9-team-Devths-CLOUD/wiki/Monitoring/) <br>

<br>

## 5. 신뢰성 및 운영 전략

> 안정적인 운영을 위한 보안, 장애 대응, 부하 테스트, 마이그레이션 내용을 정리한 영역임. <br>

* SSM, IAM 기반 접근 제어 <br>
* 부하 테스트 및 장애 대응 전략 <br>
* DB 마이그레이션 및 트러블슈팅 기록 포함 <br>

📄 [운영 전략 상세 문서](https://github.com/100-hours-a-week/9-team-Devths-CLOUD/wiki/Operations/) <br>

<br>

## 6. 트러블슈팅
> 인프라/배포 관련 장애 발생 및 해결 기록
#### [트러블 슈팅 보러가기](https://github.com/orgs/100-hours-a-week/projects/287/views/13)

<br>

## 7. 문서 구성 원칙
* 홈 페이지는 전체 구조를 빠르게 이해하기 위한 입구 역할만 수행함 <br>
* 상세한 설계, 구현, 트러블슈팅 내용은 각 하위 문서에서 관리함 <br>
* V1, V2, V3는 별도 메인 분류가 아니라 각 영역의 진화 과정으로 설명함 <br>

