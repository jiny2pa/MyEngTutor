# My Expression Listening & Reading Studio (`EngTutor`) — v1.16

모바일 화면 중앙 스와이프 탭과 체계화된 8단계 데이터 모듈(`01_`\~`08_`)을 기반으로 구축된 영어 리스닝·뉴스·리딩·내러티브·스토리·퀴즈·사전 통합 스튜디오입니다.

## 0. 필수 작업 원칙 (Workflow Rules)

1. **선(先) 원인·계획 보고, 후(後) 수정**: 버그 수정이나 기능 변경 요청 시 **절대 바로 코드를 수정·빌드하지 않는다.** 먼저 원인 파악 결과와 구체적인 수정 계획만 간결하게 설명하고, 사용자의 확인("실행해", "진행해" 등)을 받은 뒤에만 수정·재빌드·패키징을 실행한다. (불필요한 재작업 및 일일 토큰 소모 방지)

2. **버전 관리**: 릴리스마다 버전을 `+0.01`씩 올린다 (미배포 상태에서 추가 요청 시 해당 버전에 통합 가능).

3. **단일 문서 원칙**: 현재 버전 요구사양 문서(`MyEngTutor-app_vXXX.md`)를 유일한 마크다운 문서로 유지·갱신하며 배포 폴더·ZIP 및 Google Drive에 포함한다.

4. **폴더·ZIP·요구사양 파일명 통일**: 매 릴리스마다 배포 폴더, ZIP, 요구사양 마크다운 파일명을 `MyEngTutor-app_vXXX` 형식으로 동일하게 맞춘다 (예: `MyEngTutor-app_v116/`, `MyEngTutor-app_v116.zip`, `MyEngTutor-app_v116.md`).

5. **요구사양 파일 동시 전달**: 코드 또는 배포 ZIP을 전달할 때는 항상 같은 이름의 최신 요구사양 문서(`MyEngTutor-app_vXXX.md`)도 함께 전달한다.

## 1. 주요 탭 구성 (8대 스튜디오)

| 탭 번호 | 탭 이름 | 핵심 기능 | 
| ----- | ----- | ----- | 
| **1/8** | 🎧 **스마트 리스닝** | 3,932개 표현 셔플·연속 재생, 운전 모드(`🚗` + Wake Lock), 검색창 `✕`/`Esc`, **단어 발음기호 표시** | 
| **2/8** | 📰 **글로벌 뉴스** | The Guardian 실시간 헤드라인/전문, 반복 재생, 라이브 라디오 4채널(BBC/NPR/KQED) + 백그라운드 유지 | 
| **3/8** | 📖 **영어 리딩** | `/` 끊어읽기(Slash Chunking), WPM 속도 측정 타이머, 문단별·전체 듣기 및 2문항 독해 퀴즈 | 
| **4/8** | ✨ **1클릭 내러티브** | 상황별 원어민 스토리텔링, 반복 재생, 선택형 한글 해석 | 
| **5/8** | 🎯 **실전 청취 요약** | 리스닝 요약·녹음·스피킹 피드백 스튜디오 | 
| **6/8** | ❓ **객관식 퀴즈** | 구동사·전치사 빈칸, 밑줄 의미(수능형), 문맥 어휘, 최근 수능·토익 기출형 10제 모드 + 오답 즐겨찾기 | 
| **7/8** | 📜 **스토리 통암기** | **신규(v1.15)**: `Useful expression` 742개에서 추출한 실제 스토리 묶음(75세트) 통대본·문장별 듣기·랜덤 뽑기·가리기 암기 | 
| **8/8** | 🗄️ **표현 보관함 (DB)** | 2단계 하이라키, 전체 3,932개 통합 검색, **개별 수정(`✏️`)·삭제(`🗑️`)**, **발음기호 표시** | 

* **상단 보조 스튜디오**: **`[☀️ 오늘의 표현]`** (120자 이하 간결한 1문장 추천), **`[📖 영어사전]`** (품사별 뜻·발음기호·예문·문장 번역·네이버/캠브리지 연동), **`[📝 직접 등록]`** (단어·표현 **`뜻·예문 자동 채우기`** / 대본 분할 / **`스토리 통암기 직접 등록 + 표현 자동 분류`**)

## 2. 체계화된 데이터 아키텍처 (`data/01_` \~ `08_`)

* `01_useful_expressions.js` (`window.VOCAB_USEFUL_EXPRESSIONS`): 일상·비즈니스 핵심 표현 (1,466개)

* `02_native_expressions.js` (`window.VOCAB_NATIVE_EXPRESSIONS`): Google Keep 원어민 관용구·구동사 (564개)

* `03_voca_master.js` (`window.VOCAB_MASTER_WORDS`): VocaVol 1\~8·의미혼돈·분야별 단어장 (1,643개)

* `04_phrasal_prepositions.js` (`window.VOCAB_PHRASAL_SETS`): 동사별·전치사별 집중 암기 세트 (201개)

* `05_domain_vocabulary.js` (`window.VOCAB_DOMAIN_SETS`): 6대 분야별 필수 어휘 — 테크·금융·법률·의료·식당·여행 (58개)

* `06_custom_added.js` (`window.VOCAB_CUSTOM_ADDED`): 사용자 추가 커스텀 표현 (0개 기본)

* `07_quiz_bank.js` (`window.STUDIO_QUIZ_BANK`): 최근 수능·토익 Part 5 유형 객관식 기출형 문제 은행 (16제)

* `08_studio_contents.js`: 글로벌 뉴스 풀, 내러티브 시나리오, 리스닝 테스트, 리딩 지문 데이터

* `master_vocab_cleaned.csv`: 전체 3,932개 표현 UTF-8 BOM 마스터 CSV 백업

## 3. 버전 변경 이력 (Changelog)

* **v1.16 (2026-12-19)**:

  * **최상단 헤더 `📻 뉴스 바로듣기` 원클릭 버튼 신설**: 앱 실행 직후 어느 탭에서든 1번 탭으로 `글로벌 뉴스` 탭 이동 + 마지막 청취 생방송 채널 즉시 재생 + Wake Lock/Media Session 연동

  * 마지막 재생 라디오 채널 `localStorage`(`engtutor_last_radio_ch_v1`) 기억 및 재생 중 버튼 상태(`방송 중 · 정지`) 실시간 동기화

  * `data/*.js?v=116` 캐시 무력화 및 문서 변경 이력(`v1.14` 중복 표기) 정리

* **v1.15 (2026-12-16)**:

  * **핵심 질문·대화 패턴 7종 + 실전 예문 추가** (`How did you end up ~ing?`, `Who would've thought ~?`, `How long have you been ~ing?`, `Since when do you ~?`, `What's your take on ~?`, `How long did it take you to ~?`, `Could you walk me through ~?`) 및 **스토리 통암기 75번 세트** 신설

  * **스토리 통암기 연속 듣기 화면 꺼짐 방지**: Wake Lock API, Silent Audio Keep-Alive, Media Session, `visibilitychange` 복구 연동

  * `data/*.js?v=115` 캐시 무력화 및 총 3,932개 마스터 DB 동기화

* **v1.14 (2026-12-14)**:

  * **7번 탭 `📜 스토리 통암기 (75세트)` 신설**: `Useful expression` 탭의 연속 스토리 스크립트(75세트, 4\~8문장)를 정제·추출해 통대본 보기/문장별 보기·핵심 표현 태그·랜덤 뽑기(`🎲`)·연속 듣기·가리기 암기 지원 + **`직접 등록`에서 커스텀 스토리 추가·표현 자동 분류·삭제(`localStorage`)**

  * `표현 보관함` 각 행에 **`[✏️ 수정 / 삭제]`** 기능 추가 (예문 추가·뜻 수정 시 `localStorage` 영구 저장)

  * **`오늘의 표현`** 추천 풀을 120자 이하 간결한 1문장 표현으로 필터링 및 본문 스크롤 적용

  * **`직접 등록`** 시 무료 사전·번역 API로 **`[✨ 뜻·예문 자동 채우기]`** 지원

  * **스마트 리스닝 카드** 및 **표현 보관함**에 단어 발음기호(`/phonetic/`) 자동 조회·캐시 표시 추가

* **v1.13**: 메뉴 재배치(`표현 보관함` 맨 오른쪽), 원어민 관용구 128건 정상화, 검색창 지우기 강화, 오늘의 표현·빠른 영어사전·통합 등록 모달 추가

* **v1.12**: `표현 보관함` 전체 3,932개 통합 검색 기본 ON 및 등록 여부·출처 배너 추가

* **v1.11**: `표현 보관함` 2단 하이라키 개편 및 차량 운전 중 Wake Lock / Media Session 백그라운드 유지 적용

* **v1.10**: `data/` 8단계(`01_`\~`08_`) 체계화, 구동사·6대 분야 덱 보강, 객관식 퀴즈 탭 신설

## 4. GitHub 저장소 생성 및 업로드 가이드

* **대상 저장소:** `https://github.com/jiny2pa/MyEngTutor.git`
* **기본 브랜치:** `main`
* **기준 버전/스냅샷:** `v1.16 baseline backup`

### 4-1. 최초 업로드 (로컬 → GitHub)

프로젝트 루트 폴더(`MyEngTutor-app_v116`)에서 아래 순서대로 실행합니다.

```powershell
git init
git add .
git commit -m "v1.16 baseline backup"
git branch -M main
git remote add origin https://github.com/jiny2pa/MyEngTutor.git
git push -u origin main
```

### 4-2. 이후 버전 업데이트 시

```powershell
git add .
git commit -m "v1.17 <변경 내용 요약>"
git push
```
