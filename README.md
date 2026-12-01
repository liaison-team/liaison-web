## 🔗 Git Convention

### 📌 Git Flow

```
  develop ← 작업 브랜치
```

- `main branch` : 배포 브랜치
- `develop branch` : 개발 브랜치, feature 브랜치가 merge됨
- `feature / chore / refactor branch` : 개발 브랜치

  <br/>

### ✨ Flow

- 이슈 생성
- 이슈 번호에 맞게 `develop` 브랜치에서 새로운 브랜치 생성
- 작업 완료 후 커밋 컨벤션에 맞게 커밋
- PR 생성
- 코드 리뷰 후 `develop` 브랜치로 병합
  - 최소 1명 승인 후 `develop` 브랜치로 머지

  <br/>

### 🌿 Branch Naming Convention

- **구조**: `브랜치종류/#이슈번호-기능설명`
- **구분자**: 하이픈(`-`) 사용

| Prefix     | 설명               |
| ---------- | ------------------ |
| `init`     | 초기 프로젝트 세팅 |
| `feat`     | 새로운 기능 추가   |
| `fix`      | 버그 수정          |
| `docs`     | 문서 변경          |
| `style`    | UI 수정            |
| `refactor` | 코드 리팩토링      |
| `test`     | 테스트 코드 관련   |
| `chore`    | 설정 파일 변경     |
| `hotfix`   | 긴급한 버그 수정   |
| `deploy`   | 배포 관련 작업     |

  <br/>

### 🔥 Commit Message Convention

- **구조**: `prefix: 상세설명 (#이슈번호)`
- **예시**
  - `init: 프로젝트 초기 세팅 (#1)`
  - `feat: 로그인 페이지 개발 (#2)`

| Prefix     | 설명               |
| ---------- | ------------------ |
| `init`     | 초기 프로젝트 세팅 |
| `feat`     | 새로운 기능 추가   |
| `fix`      | 버그 수정          |
| `docs`     | 문서 변경          |
| `style`    | UI 수정            |
| `refactor` | 코드 리팩토링      |
| `test`     | 테스트 코드 관련   |
| `chore`    | 설정 파일 변경     |
| `hotfix`   | 긴급한 버그 수정   |
| `deploy`   | 배포 관련 작업     |

  <br/>

### 🔀 Pull Request Naming Convention

- **구조**: `prefix: 상세설명`
- **예시**
  - `init: 프로젝트 초기 세팅`
  - `feat: 로그인 페이지 개발`
  - `fix: 회원가입 유효성 검사 오류 수정`

| Prefix     | 설명                |
| ---------- | ------------------- |
| `init`     | 초기 프로젝트 세팅  |
| `feat`     | 새로운 기능 추가    |
| `fix`      | 버그 수정           |
| `docs`     | 문서 변경           |
| `style`    | UI 수정             |
| `refactor` | 코드 리팩토링       |
| `test`     | 테스트 코드 관련    |
| `chore`    | 설정 파일 변경      |
| `hotfix`   | 긴급한 버그 수정    |
| `deploy`   | 배포 관련 작업      |

  <br/>

<div>
