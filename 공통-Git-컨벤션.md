<h2>📌 Branch 전략</h2>
<ul>
<li>전체 전략 문서: <a href="https://github.com/dnd-side-project/dnd-10th-2-backend/wiki/%EA%B0%9C%EB%B0%9C%EC%9E%90-%EB%A7%A4%EB%89%B4%EC%96%BC-%7C-Git-Branch-%EC%A0%84%EB%9E%B5">Branch 전략 Wiki 링크</a></li>
<li>기본 구조: <code>main</code>, <code>develop</code>, <code>feature</code>, <code>hotfix</code>, <code>release</code> 등</li>
</ul>
<h3>📂 브랜치 명명 규칙</h3>
<ul>
<li>형식 예시:
<ul>
<li><code>feat/이슈번호</code> (예: <code>feat/26</code>)</li>
<li><code>fix/이슈번호</code></li>
</ul>
</li>
</ul>
<h3>🤝 브랜치 협업 규칙</h3>
<ul>
<li><strong>Squash Merge</strong>: <code>main</code>, <code>dev</code>
<ul>
<li><code>dev-be</code>, <code>dev-an</code>에서는 squash merge ❌</li>
</ul>
</li>
</ul>
<h3>📋 브랜치 용도 요약표</h3>

브랜치 | 설명 | 규칙
-- | -- | --
main | 주요 브랜치 | 스프린트 전 배포 시 dev → main 머지
dev | 통합 개발 브랜치 | 각 기능이 dev-be, dev-an에서 완료되면 머지
dev-an | 안드로이드 개발 브랜치 | 기능 단위 머지
dev-be | 백엔드 개발 브랜치 | 기능 단위 머지
feat | 신규 기능 브랜치 | 기능 완료 후 dev-an, dev-be에 머지 & 삭제
hotfix | 배포 후 긴급 수정 | main에서 발생한 치명적 버그 핫픽스용
fix | 일반 기능 버그 수정 | dev-* 내 기능 버그 해결용 브랜치


<h3>📌 기타 규칙</h3>
<ul>
<li><strong>기능 단위로 구현과 테스트를 함께 커밋</strong></li>
<li><strong>메서드 단위/리팩터링 명확히 커밋</strong></li>
<li><code>build</code> 대신 <strong><code>chore</code> 사용</strong></li>
</ul>
<hr>
<h2>🧾 참고 문서</h2>
<ul>
<li>커밋 메시지 참고: <a href="https://gist.github.com/stephenparish/9941e89d80e2bc58a153">커밋 컨벤션 Gist</a></li>
</ul>
<!-- notionvc: 010e5eb9-386c-46c5-a8aa-494d6ccb4257 -->## 📌 Branch 전략

- 전체 전략 문서: [Branch 전략 Wiki 링크](https://github.com/dnd-side-project/dnd-10th-2-backend/wiki/%EA%B0%9C%EB%B0%9C%EC%9E%90-%EB%A7%A4%EB%89%B4%EC%96%BC-%7C-Git-Branch-%EC%A0%84%EB%9E%B5)
- 기본 구조: `main`, `develop`, `feature`, `hotfix`, `release` 등

### 📂 브랜치 명명 규칙

- 형식 예시:
    - `feat/이슈번호` (예: `feat/26`)
    - `fix/이슈번호`

### 🤝 브랜치 협업 규칙

- **Squash Merge**: `main`, `dev`
    - `dev-be`, `dev-an`에서는 squash merge ❌

### 📋 브랜치 용도 요약표

| 브랜치 | 설명 | 규칙 |
| --- | --- | --- |
| `main` | 주요 브랜치 | 스프린트 전 배포 시 `dev` → `main` 머지 |
| `dev` | 통합 개발 브랜치 | 각 기능이 `dev-be`, `dev-an`에서 완료되면 머지 |
| `dev-an` | 안드로이드 개발 브랜치 | 기능 단위 머지 |
| `dev-be` | 백엔드 개발 브랜치 | 기능 단위 머지 |
| `feat` | 신규 기능 브랜치 | 기능 완료 후 `dev-an`, `dev-be`에 머지 & 삭제 |
| `hotfix` | 배포 후 긴급 수정 | `main`에서 발생한 치명적 버그 핫픽스용 |
| `fix` | 일반 기능 버그 수정 | `dev-*` 내 기능 버그 해결용 브랜치 |

---

## ✅ 커밋 메시지 컨벤션

### 📄 작성 형식

- 한글 작성
- `:` 앞엔 공백 ❌ / `:` 뒤엔 공백 ⭕
    - 예: `feat: 로그인 기능 구현`
- 커밋 메시지 끝에 **온점(.) 금지**

### 🧱 타입 가이드

| 타입 | 설명 |
| --- | --- |
| `feat` | 새로운 기능 구현 (`구현` 으로 통일) |
| `fix` | 버그 수정 |
| `refactor`  | 리팩터링 |
| `style` | 코드 포맷팅 등 스타일 변경 |
| `design` | UI 변경 시 |
| `chore` | 설정 파일 수정 (`application.yml`, `build.gradle` 등) |

### 📌 기타 규칙

- **기능 단위로 구현과 테스트를 함께 커밋**
- **메서드 단위/리팩터링 명확히 커밋**
- `build` 대신 **`chore` 사용**

---

## 🧾 참고 문서

- 커밋 메시지 참고: [커밋 컨벤션 Gist](https://gist.github.com/stephenparish/9941e89d80e2bc58a153)