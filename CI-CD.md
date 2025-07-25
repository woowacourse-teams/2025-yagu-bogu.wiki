# CI / CD 
## **🔹 브랜치 전략**
<img width="863" height="505" alt="image" src="https://github.com/user-attachments/assets/e4ea63de-eb55-4fa5-b8d4-46ad6457d754" />

- `main`은 항상 최신 릴리즈 버전만 반영
  - 앱스토어에 **최초 배포 완료된 시점부터 `main` 브랜치를 생성**하고, 이후에는 **배포된 안정 버전만 `main`에 병합**
  - **초기 개발 단계**에서는 `main`을 사용하지 않음

- `dev/an`, `dev/be`에서 각자 개발, `dev`로 병합하여 통합 테스트 진행
  - 충돌하기 쉬운 단일 레포 구조에서 파트별로 분리하여 충돌 가능성을 낮춤 

### 🔸 브랜치 구조 요약

| 브랜치       | 역할 설명 |
|--------------|-----------|
| `main`       | 앱스토어에 실제 배포된 버전만 관리하는 **안정 브랜치** |
| `dev`        | 안드로이드와 백엔드 코드 통합 테스트용 **공용 개발 브랜치** |
| `dev/an`     | 안드로이드 전용 개발 브랜치 |
| `dev/be`     | 백엔드 전용 개발 브랜치 |
| `feat/an/*`  | 안드로이드 기능 단위 작업 브랜치 |
| `feat/be/*`  | 백엔드 기능 단위 작업 브랜치 |

### 🔸 브랜치 흐름

```plaintext
📦 main         ← 앱스토어 배포 기준 릴리즈 브랜치
  ↑
  └── dev       ← 전체 통합 개발 브랜치
       ├── dev/an    ← 안드로이드 개발 브랜치
       │    └── feat/an/login-screen
       └── dev/be    ← 백엔드 개발 브랜치
            └── feat/be/signup-api
```

---
### 🔸 CI/CD 자동화 흐름 
<img width="311" height="313" alt="image" src="https://github.com/user-attachments/assets/a97114ab-7435-4562-8ae5-bb83dfc67e3b" />


|**단계**|**목적**|**자동화 동작**|
|---|---|---|
|`feat/*` → `dev-be` (PR 생성)|기능 단위 개발 후 통합 전, **PR 안정성 검증**|dev-be로의 **PR 생성 시**, **CI** 자동 수행 (빌드/테스트)|
|`dev-be` (Push 또는 PR 머지)|통합 브랜치의 전체 코드에 대해 **빌드 및 통합 테스트** 수행|dev-be 기준 **Push 발생 시**, **CI** 자동 수행|
|`dev-be` → `dev` (머지)|통합 기능을 운영 브랜치로 반영, **자동 배포 실행**|dev 브랜치 기준 **Push 발생 시**, **CI + CD** 자동 수행|

## **🔹 Self Hosted Runner**
- `GitHub-hosted runner`: GitHub Actions에서 workflow를 실행할 때 사용하는 자동 제공되는 서버
  - 유동적인 IP, 도메인
- `Self Hosted Runner` : GitHub Actions workflow를 실행할 수 있도록 직접 운영하는 서버
  - 고정 IP, 프라이빗 네트워크 환경에서 사용 가능

### 사용 이유
- 내부망 리소스(AWS RDS, 사내 서비스 등)에 접근해야 하는 경우 보안그룹에 IP 추가 필요
- → `GitHub-hosted runner`는 IP가 매번 바뀌므로 불가능
- → `Self-hosted runner` 사용
