# CI / CD 
## **🔹 브랜치 전략**
<img width="793" height="747" alt="image" src="https://github.com/user-attachments/assets/9b531d21-4142-4585-85fe-c49ddda19f94" />


| 브랜치         | 역할                       | 트리거                     | 주요 동작                                                    | 배포 환경                    |
| ----------- | ------------------------ | ----------------------- | -------------------------------------------------------- | ------------------------ |
| `feat/*`    | 기능 단위 작업 브랜치             | PR                      | Gradle 테스트 + 빌드                                          | 없음                       |
| `dev-an`    | 안드로이드 전용 기능 개발/테스트       | Push / PR               | Gradle 테스트 + 빌드                                          | 없음 (CI 전용)               |
| `dev-be`    | 백엔드 전용 기능 개발/테스트         | Push / PR               | Gradle 테스트 + 빌드                                          | 없음 (CI 전용)               |
| `dev`       | 통합 개발 브랜치 (Android + BE) | Push                    | Gradle 테스트 → Docker 이미지 빌드 및 `dev-latest` 태깅 → Dev 서버 배포 | self-hosted (develop)    |
| `release/*` | 다음 배포 릴리즈 후보 검증용 브랜치     | -                       | -                                                        | 없음                       |
| `main`      | 실제 서비스 릴리즈 브랜치           | PR 머지(`release → main`) | SemVer 자동 버전 결정 + Git 태그 + Blue-Green Prod 배포            | self-hosted (production) |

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
