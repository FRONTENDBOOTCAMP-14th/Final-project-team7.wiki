# Convention

## Git
### Commit Message
| Type | Commit Contents |
| ------ | ------- |
| Init : | 초기 설정 |
| Feat : | 기능 추가, 변경 |
| Remove : | 파일이나 코드 삭제 |
| Fix : | 버그, 오류 수정 |
| Docs : | readme.md, json 파일 등 수정, 라이브러리 설치 (문서 관련, 코드 수정 없음) |
| Style : | CSS 등 사용자 UI 디자인 변경 (제품 코드 수정 발생, 코드 형식, 정렬, 주석 등의 변경) |
| Refactor : | 코드 리팩토링 |
| Test : | 테스트 코드 추가, 삭제, 변경 등 (코드 수정 없음, 테스트 코드에 관련된 모든 변경에 해당) |
| Ci : | npm 모듈 설치 등 |
| Chore : | 패키지 매니저 설정할 경우, etc 등 |

### Branch Strategy
- `main` : 배포용 브랜치
- `dev` : 개발용 병합 브랜치
- `feature/기능/개발자 성` : 개별 작업 브랜치
- PR 승인을 받아 `develop`에 merge 완료한 브랜치는 삭제
  ⇒ 추가 작업 필요시, 브랜치 재생성


### Pull Request
- PR header / message : 커밋 메시지와 동일하게 작성
- PR Template (체크 내용 외 항목 지우지 X)
```md
## PR 유형
- [] 새로운 기능 추가
- [] 버그 수정
- [] 사용자 UI 디자인 변경
- [] 코드에 영향을 주지 않는 변경사항(오타 수정, 탭 사이즈 변경, 변수명 변경)
- [] 코드 리팩토링
- [] 주석 추가 및 수정
- [] 문서 수정
- [] 테스트 추가, 테스트 리팩토링
- [] 빌드 부분 혹은 패키지 매니저 수정
- [] 파일 혹은 폴더명 수정
- [] 파일 혹은 폴더 삭제

## PR 체크리스트
- [] 커밋 메시지 컨벤션에 맞게 작성했습니다.
- [] 변경 사항에 대한 테스트를 했습니다.(버그 수정/기능에 대한 테스트)
- [] 기존 기능에 영향이 가지 않도록 확인했습니다.
- [] 필요시 브라우저 호환성(크롬/사파리 등)을 확인했습니다.

### PR 설명
<!--변경된 기능, 이유, 추가 정보 등을 작성해주세요. -->

## 관련 이슈

resolves #
```

### Project
- Backlog, Issue 제목 → Commit 헤더와 동일하게 사용

## Styling
TailwindCSS → 작성 순서 및 단위

### 작성 순서 및 단위
  1. 레이아웃 관련 속성
    `display`, `flex-*`, `grid-*`, `position`, `z-index`, `float`, etc.
      
  2. Box 속성
    `width`(`inline-size`), `height`(`block-size`), `min/max-width`, `aspect-ratio`, `margin`, `padding`, `gap`, `box-sizing`, `overflow`, etc.
      
  3. 배경 속성
    `background-*`, `border`, `border-*`, `box-shadow`, `outline`, etc.
      
  4. 폰트 관련 속성
    `color`, `font-*`, `text-*`, `line-height`, `letter-spacing`, `word-spacing`, `white-space`, etc.
      
  5. 동작 및 애니메이션
    `cursor`, `transition`, `transform`, `animation`, `opacity`, `visibility`, `pointer-events`, etc.
        
- 커스텀 단위 : `*-[px]` 사용

### Responsive UI - Breakpoint
- Mobile : (min) 320px(`sm`)
- Desktop : (min) 768px(`md`) (Max) 1280px(`xl`)

## React & TypeScript
### Naming pattern
- 함수형 컴포넌트 : PascalCase
- Boolean Variables → `is-` / `has-`
- Event Handler
  - 부모 내부에서 정의한 함수 (`handleXxx`)
    : 내부 이벤트 처리 함수 의미
  - 자식에게 내려주는 props 이름 (`onXxx`)
    : 자식이 이벤트 발생시 호출할 콜백 의미

### Props
- Props type : `interface`

### Module
- 커스텀 훅 및 컴포넌트 함수 → default export
- 그 외 정의된 함수 및 상수 → named export

## Directory Structure
### File Naming
- Custom Hooks, Component Files
  - 함수 이름과 동일하게 작성
  - `kebab-case` 사용

### Folder Naming
- `kebab-case` 사용
```bash
src/
 ├─ app/              # (Next.js 13+ App Router 기준)
 │   ├─ layout.tsx
 │   ├─ page.tsx
 │   └─ (routes)/
 ├─ components/       # 재사용 컴포넌트
 ├─ features/         # 도메인 단위 기능 모듈
 ├─ hooks/            # 커스텀 훅
 ├─ lib/              # util, API client 등
 ├─ styles/           # 전역 스타일, tailwind config
 ├─ types/            # 전역 타입 정의
 └─ constants/        # 상수
```

## PR 생성 시 체크리스트

### 코드 품질 관련
- `bun type-check`
- `bun lint`
- `bun format`

### 컨벤션
- 스타일링 컨벤션
(순서 확인 + 너무 길면 tw 써주세요)
- 네이밍 컨벤션
- 모듈 내보내기 방식

### 테스트 코드 제거
- `console.log` 제거
- 불필요한 주석 제거