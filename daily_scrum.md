# 회의록

## Week 1

<details>
  <summary>9/24 Wed Day1</summary>

1. **About**
   - 팀명 및 규칙 설정
2. **기획**
   - 주제 선정 완료 - 러닝 기록 관리 앱
   - 공용 작업 공간 세팅
     - GitHub repo/project
     - Figma
   - 컨벤션 및 논의 결정사항
     - 스택 - Typescript + React + Next.js + Supabase
     - 컨벤션 합의 완료
3. **일정 및 계획** - 일정 공유 및 마일스톤 설정 - 스크럼 일정 - 매일 오전/오후 총 2회
</details>

<details>
  <summary>9/25 Thu Day2</summary>
  
  1. **About**
      - 팀/개인 목표 설정 → GitHub에 업데이트 예정
      - 백로그, 이슈, 브랜치 정리 컨벤션 논의
      - 라이브러리 → 필요 시 GSAP 사용
  2. **Database**
      - Supabase 데이터베이스, 스토리지 세팅
        - `course`, `running_record`, `profiles` 테이블 생성
        - `course_image` 버킷 생성
  3. **Features** : **기능 단위 MVP → 확장 단계 구분**
      - 기본 기능 (최소 구현)
        - 코스 / 러닝 기록 CRUD
          - 코스 관리 : 코스명, 지도, 설명, 이미지, 생성 일시
          - 러닝 기록 관리 : 날짜, 거리, 시간, 페이스, 코스명
      - 확장 기능 (1차 확장)
        - 코스 즐겨찾기
        - 개인 목표치 설정
        - 달성률 확인
        - 응원 메시지
        - 대회 기록 관리
        - 달력탭 - 날짜별 모아보기
        - 러닝 계획 관리
      - 고급 부가 기능 (2차 확장)
        - 친구 관련 기능
        - 명소 매핑
        - 배지 시스템
          - 메인 - 캘린더 보기 → 배지 조회
          - 프로필 → 배지 조회
        - 음악 링크
  4. **User Flow**
      - `signin`/`signup`, `main`, `running_record`을 기준으로한 사용자 흐름 구성 완료 → 취합 후 전체 다이어그램 작성 예정
</details>

<details>
  <summary>9/26 Fri Day3</summary>
  
  1. **Conventions**
     - 상태 관리 방식
         - Client → Context API
         - Server → Next.js Fetch
     - Breakpoints
         - mobile : (min) 320px
         - desktop : (min) 768px (Max) 1280px
     - Tone & Manner : Healthy & Clean
         - point color : 푸른 계열
         - font : Pretendard(길형진)
  2. **Documentation**
     - README, wiki 수정 → PL이 develop, master 브랜치에서 일괄 진행
     - README/wiki profile → 노션 프로필 생성
     - 기대효과 및 목표 수치
     - 사용자 베타테스트 → 피드백 수렴 후 개선사항 만족도 지표 사용 예정
     - 기능 완성도
     - Lighthouse 검사 점수
     - 품질 체크리스트
     - User Flow Chart → 기능 단위로 1~3단계 표현 (data flow X)
  3. **Sprint Schedule**
     - 1차 스프린트 (9/29 ~ 10/9)(수업일수 4일) : MVP 구현
     - 2차 스프린트 (10/10 ~ 10/15[16])(수업일수 4~5일) : 1차 기능 확장
     - 3차 스프린트 (10/17 ~ 10/22)(수업일수 4~5일) : 2차 기능 확장 or User Test
     - rest - 발표/시연 준비 및 기능 구현 마무리
</details>

## Week 2 ~ 3

<details>
  <summary>9/29 Mon Day4</summary>
  
  1. **Environmental Variables**
     - `.env.local`, `.env.example` 작성 완료
        → 각자 **예시 파일 복사** / **로컬 환경변수 파일 생성** 후 URL, key 삽입해 사용
  2. **Deployment**
     - Vercel로 최초 배포 완료(빌드 오류 X)
  3. **File Structure**
     - 각자 맡은 기능 부분 컴포넌트 추출 후 파일 구조 정리해보기 → 내일 파일 구조 논의 예정
</details>

<details>
  <summary>9/30 Tue Day5</summary>
  
  1. **File Structure**
     - 공통 레이아웃 및 기능 관리할 파일 구조 논의 완료
     - 각자 담당 폴더 생성 후 작업 시작
  2. **Working Flow**
     - 기능 구현 시,
       - 공통 사용 부분 → Discord에 공유 및 협의 후 작업
       - 개별 사용 부분 → 각자 작업 폴더 생성 후 작업(e.g. `profile`/`image-upload`)
     - 10/2(목) : 재사용 로직 관련 논의
     - 연휴 기간 10/8(수)~10/9(목) : Discord 통해 모여서 작업

3. **작업 진행 상황** - **이성은** - 완료 : 프로필(수정버튼, 카드), 이메일 정보 컴포넌트 - 진행 중 : 시안 보고 안 된 부분 수정 - **정윤서** - 진행 중 : 메인 페이지 컴포넌트 제작 중 - **최도형** - 진행 중 : header/navigation 컴포넌트 제작 중 - **허시온** - 완료 : dropdown, 기록 테이블 컴포넌트 - 진행 중 : 컴포넌트 디자인 부분 재검토, 접근성 고려한 수정
</details>

<details>
  <summary>10/1 Wed Day6</summary>
  
  1. **Supabase**
     - supabase 의존성 설치 및 초기 구성
       - 데이터베이스 타입 파일 생성
       - 데이터베이스 타입 정의 설정
     - 생성된 데이터베이스 타입에서 사용할 테이블 타입 추가
       - `Tables`
       - `TablesInsert`
       - `TablesUpdate`
  2. **작업 진행 상황**
     - **이성은**
       - 완료 : 프로필 컴포넌트
       - 진행 중 : 프로필 페이지 컴포넌트 재조정
     - **정윤서**
       - 진행 중 : geolocation API 현재 위치 받아오기 
     - **최도형**
       - 진행 중 : 공통 컴포넌트 제작
     - **허시온**
       - 진행 중 : 기록 페이지 동적 변경 로직 작성
</details>

<details>
  <summary>10/2 Thu Day7</summary>
  
  1. **작업 진행 상황**
     - **이성은**
       - 완료 : 프로필, 프로필 편집 컴포넌트
       - 진행 중 : 컴포넌트 보완 및 기능 구현
     - **정윤서**
       - 진행 중 : Kakao Map API 연동 
     - **허시온**
       - 완료 : 러닝 기록 페이지 기본 동작
       - 완료 : 러닝 기록 리스트에 동적으로 코스명 말머리 추가
       - 진행 중 : 드롭다운 버튼에 러닝 코스 개수 동적 출력
       - 진행 중 : 디자인 수정(폰트 크기 및 색상)
</details>

<details>
  <summary>10/10 Fri Day8</summary>
  
  1. **1차 스프린트 결과 점검**
     - 구현 남은 부분
       - 로그인/회원가입 auth 구현
       - 코스 카드 상세보기 구현
       - 코스 탭 CRUD 구현
       - 공통 컴포넌트
  2. **2차 스프린트 일정 조정**
     - MVP 구현 마치는대로 기능별로 하나씩 맡아서 진행(~10/16 목 오전까지 완료)
       - 러닝 곡 관리(시온) - Spotify API(미리 듣기, 곡 목록 제공)
       - 친구 관련 기능(친구랑 공유, 러닝 코스 추천) - 총 거리, 평균 페이스, 공개 코스 목록을 포함하는 프로필 카드 구성
       - 달력 탭 - 달력 커스텀 + 러닝 거리 모아보기
       - 동기부여 메시지 - 토스터 라이브러리 사용
  3. **중간점검 및 최종 발표 목표 설정**
     - 중간 점검 목표
       - 기능 : 친구 관련 기능을 제한 나머지 1차 추가 기능 구현 시도
         ⇒ main 브랜치에 merge 된 상태까지!
     - 최종 산출물 최소 목표
       - 기능 : 1차 확장까지를 최소 커트라인으로 설정
       - 완성도 : 완결성을 지닌 product로서의 가치를 가질 수 있도록 할 것
       - 사용자 경험 : 로딩 및 낙관적 UI 반영, 모달창 접근성 고려 등 사용자 경험 최적화
  4. **User Interface**
     - 1차 확장 기능 - 와이어프레임 설계 완료, UI 디자인 예정(성은)
     - icon 사용 - Lucide-React 라이브러리 사용
  5. **Convention**
     - 커스텀 훅 및 컴포넌트 함수 → default export
     - 그 외 정의된 함수 및 상수 → named export
  6. **작업 진행 상황**
     - **이성은**
       - 완료 : 로그인/회원가입, 프로필/프로필 편집 컴포넌트 구현
       - 진행 중 : 로그인/회원가입 기능 구현
     - **정윤서**
       - 완료 : 현위치 기반 지도 로딩 구현
       - 완료 : 지도 API 불러와 경로 그리기 구현
       - 완료 : 코스 카드 리스트 / 상세보기 모달 / 코스 정렬 버튼 / 코스 추가 버튼 및 모달 UI
       - 완료 : 코스 목록 Read
       - 진행 중 : 모달 내 경로 그리기 기능 에러 해결 중
     - **허시온**
       - 완료 :  러닝 기록 컴포넌트 구현 (수정 / 삭제)
       - 완료 :  기록 테이블 Insert(추가), Read(조회),Delete(삭제) 구현 
</details>

## Week 4

<details>
  <summary>10/13 Mon Day9</summary>
  
  1. **작업 진행 상황**
     - **이성은**
       - 완료 : 프로필/프로필 편집 페이지 구현
       - 진행 중 : 로그인/회원가입 페이지 구현
     - **정윤서**
       - 완료 : 상세보기 모달 에러 해결
       - 진행 중 : 코스 데이터 CRUD
     - **허시온**
       - 완료 : 러닝 기록 페이지 CRUD
       - 진행 중 : 접근성 수정

</details>

<details>
  <summary>10/14 Tue Day10</summary>

1. **작업 진행 상황**
   - **이성은**
     - 완료 : 로그인/회원가입/프로필 완료
     - 진행 중 : 시안 추가 작업
   - **정윤서**
     - 진행 중 : 경로 그리기 지도 디버깅 중
   - **허시온**
     - 완료 : 러닝 기록 완료
     - 진행 중 : 러닝 음악 API 연동

</details>

<details>
  <summary>10/15 Wed Day11</summary>
  
  1. **Convention**
     - 커스텀 단위는 `*-[px]` 사용하는 것으로 통일
     - `.prettierrc` 수정 (arrowParens: avoid)
     - 작업 브랜치 네이밍 : `kebab-case` 사용
     - PR 생성 전 확인사항
         - 스타일링 적용 순서,
         - 네이밍 패턴(파일, 폴더 및 함수들),
         - 모듈 내보내기 방식
     - wiki 및 README 문서 GH 웹에서 편집 X
  2. **작업 진행 상황**
     - **이성은**
       - 완료 : 로그인/회원가입/프로필 페이지
       - 진행 중 : 달력 커스텀
     - **정윤서**
       - 진행 중 : 경로 그리기 지도 + 경로 지도 표시
     - **허시온**
       - 완료 : 러닝 기록 페이지 (추가, 수정, 삭제)
       - 진행 중 : 러닝 기록 스타일 순서 변경 및 Spotify 값 불러오기
</details>

<details>
  <summary>10/16 Thu Day12</summary>
  
  1. **Metadata**
     - RootLayout
      ```tsx
      export const metadata: Metadata = {
        title: {
            template: '%s | Running11',
            default: 'Running11 - 러닝 기록 관리 서비스',
        },
        description: '러닝 기록을 추가하고 관리할 수 있는 러닝 전용 페이지입니다.',
        keywords: ['러닝', '기록', '러닝 코스', '운동', 'Running Record'],
        openGraph: {
          title: 'Running11 - 러닝 기록 관리 서비스',
          description: '코스를 추가하고 러닝 기록을 관리하세요.',
          url: 'https://running11.vercel.app/',
          locale: 'ko_KR',
          type: 'website',
          images: [
            {
              url: '/',
              width: ,
              height: ,
              alt: '러닝 일레븐 사이트 로고'
            }
          ]
        },
      }
      ```
     - 개별 작업 페이지에 제목 및 설명 추가
      ```tsx
      // pages custom
      export const metadata: Metadata = {
        title: '마이페이지',
        description: '사용자의 프로필을 관리하고 ... 페이지입니다.'
      }
      ```
  2. **작업 진행 상황**
     - **이성은**
       - 완료 : 달력 기본 커스텀
       - 완료 : Supabase 데이터 패칭
       - 진행 중 : 달력 커스텀
     - **정윤서**
       - 완료 : 경로 그리기 지도 + 경로 지도 표시
       - 진행 중 : 코스 데이터 CRUD
     - **허시온**
       - 완료 : Spotify 토큰 받아오기
       - 완료 : 검색 기능 → 검색 시, 음악 가져오기
       - 진행 중 : 러닝 곡 카드 컴포넌트 및 페이지
</details>

<details>
  <summary>10/17 Fri Day13</summary>
  
  1. **중간 점검**
     - 중간 점검 관련 논의
       - 중간점검 피드백 반영
       - 질의응답 답변 관련 논의
  2. **작업 진행 상황**
     - **이성은**
       - 진행 중 : 달력 커스텀 + 러닝 요약 컴포넌트 (계산 로직)
     - **정윤서**
       - 진행 중 : 코스 데이터 추가 로직
     - **허시온**
       - 진행 중 : Spotify API 연동 및 페이지 제작 및 CRUD 수정
</details>

## Week 5

<details>
  <summary>10/20 Mon Day14</summary>
  
  1. **휴강 기간 작업**
     - `10/23(목) ~ 10/24(금)`, `10/25(토) ~ 10/26(일)` 각각 진행상황 공유
  2. **작업 진행 상황**
     - **이성은** 
       - 진행 중 : 달력 커스텀 + 러닝 요약 컴포넌트
     - **정윤서** 
       - 진행 중 : 코스 추가 로직 구현
     - **허시온** 
       - 진행 중 : 음악 컴포넌트 및 페이지
</details>

<details>
  <summary>10/21 Tue Day15</summary>
  
  1. Action Items
     - 필수(Must Do)
       - 최소 기능 구현 (공통 컴포넌트, 코스 관리)
       - 러닝 곡 관리, 달력 탭 구현
       - 포커스 트랩
       - 리디렉션
     - 권장(Should Do)
       - 친구 기능 구현
       - 낙관적 UI 반영
       - 실시간 반영
     - 선택(Nice to Do)
       - 동기부여 시스템
       - 로딩 속도 개선(성능 향상)
       - 디자인 개선
  2. **작업 진행 상황**
     - **이성은**
       - 완료 : (중간점검 피드백 수렴) 로그인/회원가입/프로필 컴포넌트
       - 진행 중 : 달력 커스텀
     - **정윤서**
       - 완료 : 코스 추가 로직 구현
     - **허시온**
       - 완료 : 러닝 기록 컴포넌트 리팩토링
       - 진행 중 : 러닝 곡 컴포넌트 수정
</details>

<details>
  <summary>10/22 Wed Day16</summary>
  
  1. **Database**
       - Supabase 데이터베이스 세팅
         - `friends` 테이블 생성
  2. **작업 진행 상황**
       - **이성은**
         - 완료 : 공용 컴포넌트 (상세 페이지 헤더)
         - 완료 : 달력 커스텀
       - **정윤서**
         - 진행 중 : 코스 관리 페이지 디버깅
       - **허시온**
         - 진행 중 : 러닝 기록 페이지 추가 기능 오류 수정
</details>

<details>
  <summary>10/24 Fri Day17</summary>
  
  1. **작업 진행 상황**
    - **이성은**
      - 진행 중 : 달력 페이지 데이터 패칭 확인
    - **정윤서**
      - 완료 : 코스 수정/삭제 UI 및 기능 구현
    - **허시온**
      - 완료 : 러닝곡 리스트에 중복 있을 경우 추가/수정 되지 않도록 기능 구현
      - 진행 중 : 러닝곡 관련 bpm, 미리듣기 사용 가능한 API 있는지 확인
</details>

<details>
  <summary>10/26 Sun Day18</summary>
  
  1. **작업 진행 상황**
     - **허시온**
       - 완료 : 러닝 기록 컴포넌트 구현 완료
       - 진행 중 : 러닝곡 접근성 관련 로직 작성 및 디자인 수정
</details>

## Week 6

<details>
  <summary>10/27 Mon Day19</summary>
  
  1. **작업 진행 상황**
     - **이성은**
       - 완료 : 컴포넌트 리펙토링(기능 제어, 스타일 수정)
     - **허시온**
       - 완료 : 러닝곡 컴포넌트, 헤더/네비게이션 디자인 UI 변경 완료
</details>

<details>
  <summary>10/28 Tue Day20</summary>
  
  1. **작업 진행 상황**
     - **이성은**
       - 완료 : 달력 페이지 성능개선(지연로드) 컴포넌트 리펙토링
     - **허시온**
       - 완료 : 친구 목록 기본적인 기능 구현(요청, 추가, 거절, 삭제)
       - 진행 중 : 담당 컴포넌트 리팩토링
</details>
