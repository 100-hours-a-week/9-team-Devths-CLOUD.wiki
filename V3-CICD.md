## 📄 [V3] ArgoCD 기반 CI/CD 파이프라인 구현

> NonProd(K8s) 환경에서 GitOps 기반 배포 자동화를 구축하여 안정적인 운영과 배포 표준화를 달성하는 것을 목표로 함. <br>
>
> 기존 수동 배포 방식에서 발생하던 실수, 환경 불일치 문제를 제거하고, Git을 단일 진실 소스로 사용하는 구조로 전환함. <br>

---

## 1. 도입 배경 및 필요성
현재 우리 서비스는 FastAPI(AI), Spring Boot(Backend), Next.js(Frontend)로 구성된 멀티 서비스 구조이며, 커뮤니티/채팅/캘린더 등 **실시간성과 안정성이 중요한 기능**을 포함하고 있음. <br>

특히 프론트엔드 → 백엔드 → AI API로 이어지는 호출 구조를 가지기 때문에, **서비스 간 버전 정합성과 배포 순서가 매우 중요함.** <br>

이러한 구조에서 배포가 수동이거나 환경별로 다르게 운영될 경우 다음과 같은 문제가 발생함. <br>

* 환경(dev/stg/prod) 간 설정 불일치 발생 <br>
* 배포 시 사람 개입으로 인한 실수 가능성 증가 <br>
* 서비스 간 버전 불일치로 장애 발생 가능 <br>
* 장애 발생 시 어떤 변경이 원인인지 추적 어려움 <br>
* 롤백 절차가 복잡하여 대응 속도 저하 <br>

결국 문제가 발생할 수 있는 부분은 **배포 상태를 신뢰할 수 있는 기준(Source of Truth)이 없다는 점임.** 

<br>

이 문제를 해결하기 위해, **Git을 단일 진실 소스로 사용하는 GitOps 방식을 도입함.** 

<br>

---

## 2. 전체 CI/CD 아키텍처

<img width="900" height="570" alt="image" src="https://github.com/user-attachments/assets/57e902f3-b4af-474b-9973-5c403ddc5726" />

### 핵심 흐름

* CI와 CD를 완전히 분리함 <br>
* CI는 “이미지 생성”, CD는 “배포”만 담당함 <br>
* K8s 내부에 존재하는 ArgoImageUpdator가 ECR을 탐지하여, Git에 새로운 이미지 태그를 기입한다.
* Git이 항상 배포 상태의 기준이 되도록 설계함 <br>

---

## 3. GitOps 구조 설계

### 저장소 구조 역할

| 영역               | 역할               |
| ---------------- | ---------------- |
| Application(FE/BE/AI) Repo | 코드 및 Dockerfile  |
| Cloud Repo   | Kubernetes 배포 정의 |
| ArgoCD           | Git 상태 기반 배포     |

### 핵심 원칙

* Kubernetes 상태는 **Git에 선언된 상태와 동일해야 함** <br>
* kubectl 수동 적용 금지 (예외: 초기 bootstrap) <br>
* 모든 변경은 PR 기반으로 관리함 <br>

### 서비스 적용 방식

우리 서비스에서는 다음과 같이 적용함. <br>

* frontend / backend / ai 각각 독립 Application Repository로 관리 <br>
* dev, stg, prod 환경을 overlay로 분리 <br>
* ArgoCD App of Apps 패턴 적용 <br>

---

## 4. ArgoCD 구성 전략

### App of Apps 구조

```
├── applications
│   ├── dev
│   │   ├── ai.yaml
│   │   ├── backend.yaml
│   │   ├── frontend.yaml
│   │   └── image-updater.yaml
│   ├── prod (dev와 동일)
│   └── stg (dev와 동일)
└── root-apps
    ├── root-dev.yaml
    ├── root-prod.yaml
    └── root-stg.yaml
```

### 적용 이유

* 서비스가 커질수록 Application 개수가 증가함 <br>
* 하나의 root에서 전체를 관리하여 운영 복잡도를 줄임 <br>

<img width="850" height="500" alt="스크린샷 2026-03-16 19 32 50" src="https://github.com/user-attachments/assets/43fcf7cb-0a7b-49c3-b126-e4f07b17da14" />

* root-app을 등록하게되면, 모든 서비스가 다 등록되는 구조

---

## 5. CI (GitHub Actions) 설계

### 주요 역할

* 코드 빌드 및 테스트 수행 <br>
* Docker 이미지 생성 <br>
* AWS Private ECR에 이미지 Push <br>

### 동일한 이미지 태그 전략

```
YYYYMMDD_HHMMSS-commitHash
```

### 적용 이유

* 배포 버전 추적 가능 <br>
* 롤백 시 특정 시점으로 복원 가능 <br>

---

## 6. CD (ArgoCD + Image Updater) 설계

### Image Updater 흐름

```
ECR 이미지 변경
   ↓
Image Updater 감지
   ↓
Git (kustomize overlay) 수정
   ↓
ArgoCD 자동 Sync
```

### 핵심 특징

* CD 단계에서 직접 이미지 변경하지 않음 <br>
* 반드시 Git을 통해 반영되도록 강제함 <br>

### 서비스 기준 설득

우리 서비스는 AI/Backend/Frontend 간 버전 정합성이 중요함. <br>

→ Git을 기준으로 상태를 관리해야 장애 발생 시 원인 추적 가능함 <br>

---

## 7. 배포 전략

### Rolling Update 정책

| 항목             | 값 |
| -------------- | - |
| maxUnavailable | 0 |
| maxSurge       | 1 |

### 적용 이유

* 채팅/커뮤니티 서비스는 다운타임 허용 불가 <br>
* 항상 최소 Pod 유지 필요 <br>

---

## 8. 환경별 배포 전략

### Dev

* 빠른 테스트 목적 <br>
* 자동 배포 (Auto Sync) <br>

### Staging

* 검증 환경 <br>
* 수동 승인 후 Sync <br>

### Prod (확장 예정)

* 안정성 최우선 <br>
* 승인 기반 배포 <br>

---

## 9. Secret 및 설정 관리

### 구조

```
AWS Parameter Store
   ↓
External Secrets Operator
   ↓
Kubernetes Secret
   ↓
Pod 환경변수 주입
```

### 서비스 기준 설득

* 우리 서비스는 OAuth, JWT, DB 정보 등 민감 데이터 많음 <br>
* Git에 포함될 경우 보안 리스크 발생 <br>

→ AWS 기반 Secret 관리 필수 <br>

---

## 10. 롤백 전략

### 방식

* Git revert <br>
* ArgoCD Revision Rollback <br>

### 장점

* 특정 시점으로 즉시 복구 가능 <br>
* 장애 대응 속도 향상 <br>

---

## 11. 기대 효과

### 운영 측면

* 배포 자동화로 운영 부담 감소 <br>
* 사람 개입 최소화 <br>

### 안정성 측면

* 무중단 배포 가능 <br>
* 장애 발생 시 빠른 롤백 <br>

### 협업 측면

* Git 기반 변경 이력 관리 <br>
* 팀원 간 배포 방식 통일 <br>

---

## 12. 결론

ArgoCD 기반 CI/CD 파이프라인은 단순한 배포 자동화를 넘어서, <br>

우리 서비스의 **운영 안정성, 확장성, 협업 효율성을 동시에 개선하는 핵심 인프라 전략임.** <br>

특히 멀티 서비스 구조(Frontend, Backend, AI)를 가진 현재 구조에서는 <br>

GitOps 기반 배포 체계가 필수이며, <br>

NonProd에서 검증 후 Prod까지 확장 적용하는 것이 가장 안전한 방향임. <br>
