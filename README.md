<div align="center">

<img src="docs/readme-assets/banner.png" alt="familink — 가족의 일상을 대화로 잇다" width="720" />

# 패밀링크 familink

### 가족의 일상을 대화로 잇다

혼자 지내는 부모님은 AI와 안부 전화를 나누고,<br />
보호자는 통화 요약 리포트와 가족 피드로 서로의 하루를 확인하는 Android 서비스입니다.

**삼성청년SW·AI아카데미(SSAFY) 15기 공통 프로젝트 · 대전 1반 B104**

<p>
  <img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&amp;logo=springboot&amp;logoColor=white" alt="Spring Boot" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&amp;logo=postgresql&amp;logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&amp;logo=redis&amp;logoColor=white" alt="Redis" />
  <img src="https://img.shields.io/badge/React_Native-61DAFB?style=flat-square&amp;logo=react&amp;logoColor=20232A" alt="React Native" />
  <img src="https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&amp;logo=kotlin&amp;logoColor=white" alt="Kotlin" />
  <img src="https://img.shields.io/badge/OpenAI_Realtime-412991?style=flat-square&amp;logo=openai&amp;logoColor=white" alt="OpenAI Realtime" />
  <img src="https://img.shields.io/badge/AWS-232F3E?style=flat-square&amp;logo=amazonwebservices&amp;logoColor=white" alt="AWS" />
  <img src="https://img.shields.io/badge/Jenkins-D24939?style=flat-square&amp;logo=jenkins&amp;logoColor=white" alt="Jenkins" />
</p>

[프로젝트 소개](#프로젝트-소개) · [서비스 화면](#서비스-화면) · [시스템 설계](#시스템-설계) · [팀과 개인 기여](#팀과-개인-기여) · [개발 안내](#개발-안내)

</div>

---

## 프로젝트 소개

바쁜 일상 속에서 부모님께 매일 전화드리기는 쉽지 않습니다. 전화를 드려도 "별일 없다"는 대답만 돌아오기 쉽습니다.

**familink**(Family + Link)는 **AI가 부모님과 안부 전화를 나누고, 그 내용을 요약 리포트로 가족에게 전달**하는 서비스입니다. 가족 피드와 공용 캘린더의 소식이 AI 통화의 대화 소재로 이어져, 부모님은 말로 가족 소식을 듣고 보호자는 리포트로 부모님의 하루와 감정 상태를 확인합니다.

| 구분 | 내용 |
| --- | --- |
| 개발 기간 | 2026.07.06–2026.08.14 (6주) |
| 팀 구성 | 6명 — AI 2명, Frontend 2명, Backend 2명 |
| 클라이언트 | Android 앱 (React Native + Kotlin 네이티브 모듈) |
| 개인 역할 | 이경호 — **Backend** (인증·계정, 가족 그룹, 공용 캘린더 전담, 공통 응답·예외 체계, 동시성 제어) + FCM 네이티브 브리지·딥링크 |

### 사용자 흐름

**가족 그룹 만들기 → 초대 코드로 가족 연결 → 부모님이 AI에게 안부 전화 → 보호자가 리포트 확인 → 피드·캘린더로 일상 공유**

아래 기능은 **팀이 함께 만든 서비스 전체**를 소개합니다. 이경호가 직접 담당한 범위는 [팀과 개인 기여](#팀과-개인-기여)에서 구분합니다.

## 서비스 화면

### 1. AI 안부전화와 요약 리포트

"듬직한 아들", "친구 복희"처럼 관계와 말투가 다른 **6종 페르소나** 중 오늘 이야기할 상대를 골라 발신합니다. OpenAI Realtime 기반의 **양방향 음성 대화**이며 AI 발화는 실시간 자막으로 표시됩니다. AI는 그날 가족이 피드에 올린 소식을 알고 통화를 시작하고, 대화 중 궁금한 가족 소식이나 일정은 **Tool Calling**으로 찾아 답합니다.

통화가 끝나면 요약·감정·전달 메시지를 담은 **건별 리포트**가, 매일 22시에는 하루를 묶은 **일일 리포트**가 만들어집니다.

| 페르소나 선택 | 통화 (실시간 자막) | 일일 리포트 | 통화 리포트 목록 |
| :---: | :---: | :---: | :---: |
| <img src="docs/readme-assets/1-ai-call/capture-call-persona-select.png" width="180" alt="6종 페르소나 선택 화면" /> | <img src="docs/readme-assets/1-ai-call/ai-call.gif" width="180" alt="AI와 통화하며 실시간 자막이 표시되는 화면" /> | <img src="docs/readme-assets/2-report/daily-report.jpg" width="180" alt="하루 통화를 묶은 일일 리포트" /> | <img src="docs/readme-assets/2-report/call-report-list.jpg" width="180" alt="통화 시각별 리포트 목록" /> |

### 2. 가족 피드와 보관함

**140자 본문에 사진 1~4장 또는 영상 1개**로 그날의 일상을 올리고 댓글과 반응을 남깁니다. 올라온 글은 AI 안부전화의 대화 소재가 됩니다. 보관함에서는 사진·영상만 모아 구성원·날짜·유형별로 찾아봅니다.

| 피드 | 게시글 상세·댓글 | 미디어 모아보기 | 구성원 필터 |
| :---: | :---: | :---: | :---: |
| <img src="docs/readme-assets/3-feed/clip-feed-scroll.gif" width="180" alt="가족 피드를 스크롤하는 화면" /> | <img src="docs/readme-assets/3-feed/capture-feed-detail-comment.png" width="180" alt="게시글 상세와 댓글" /> | <img src="docs/readme-assets/4-archive/capture-archive-grid.png" width="180" alt="보관함의 사진·영상 격자" /> | <img src="docs/readme-assets/4-archive/capture-archive-filter.png" width="180" alt="보관함 구성원 필터" /> |

### 3. 공용 캘린더와 그룹 관리

생일·가족 모임 같은 일정을 함께 관리하고, 참여자로 지정된 구성원에게 일정 알림을 보냅니다. 그룹은 **초대 코드 + 관리자 승인**으로만 들어올 수 있고, 한 사람이 여러 가족 그룹을 오갈 수 있습니다.

| 월간 뷰 | 일정 상세 | 그룹 정보·구성원 | 그룹 전환 |
| :---: | :---: | :---: | :---: |
| <img src="docs/readme-assets/5-calendar/capture-calendar-month.png" width="180" alt="일정이 표시된 월간 달력" /> | <img src="docs/readme-assets/5-calendar/capture-schedule-detail.png" width="180" alt="일정 상세와 참여자" /> | <img src="docs/readme-assets/6-group/capture-group-info.png" width="180" alt="그룹 정보와 보호자·피보호자 구성원 목록" /> | <img src="docs/readme-assets/6-group/capture-group-switch-sheet.jpg" width="180" alt="여러 그룹 사이를 전환하는 시트" /> |

### 4. 카네이션 잔디와 알림

하루 1건 이상 게시하면 카네이션 도장이 하루 1개 쌓이고, 주간 효자랭킹 1위에게는 왕관이 씌워집니다. 일정 시작·리포트 생성·게시글 반응은 FCM 푸시로 알리고, 유형별로 수신을 끌 수 있습니다.

| 도장 현황 | 주간 랭킹 | 알림 목록 | 알림 설정 |
| :---: | :---: | :---: | :---: |
| <img src="docs/readme-assets/7-stamp-ranking/capture-mypage-stamp.png" width="180" alt="마이페이지의 카네이션 도장 현황" /> | <img src="docs/readme-assets/7-stamp-ranking/weekly-ranking.jpg" width="180" alt="주간 효자랭킹과 왕관" /> | <img src="docs/readme-assets/8-notification/capture-notification-list.png" width="180" alt="앱 내 알림 목록" /> | <img src="docs/readme-assets/8-notification/notification-settings.jpg" width="180" alt="유형별 알림 수신 설정" /> |

> 화면의 인물 사진과 게시글은 시연용으로 생성한 데모 데이터입니다.

---

## 시스템 설계

### 서비스 구성

```mermaid
flowchart LR
  APP[Android 앱<br/>React Native · Kotlin] -->|HTTPS| NG[Nginx]
  APP <-->|WebRTC 실시간 음성| OAI[OpenAI Realtime]
  NG --> API[Spring Boot API<br/>Java 21 · JPA · Security]
  API --> PG[(PostgreSQL 16<br/>RDS · Flyway)]
  API --> RD[(Redis 7.4<br/>토큰 · 블랙리스트)]
  API --> S3[S3 미디어]
  API --> GM[Gemini<br/>리포트 · 게시글 분석]
  API --> FCM[FCM 푸시]
  CI[GitLab → Jenkins → ECR] -->|배포| API
```

- 앱은 WebRTC로 OpenAI Realtime과 직접 음성을 주고받고, 백엔드는 통화 세션 발급과 당일 게시글 컨텍스트 주입, Tool Calling 조회를 맡습니다.
- 통화가 끝나면 백엔드가 Gemini로 건별 리포트를 만들고, 매일 22시에 일일 리포트를 생성합니다.
- 인증은 JWT + Redis 단일 세션이며, 로그아웃·탈퇴 시 기발급 Access 토큰을 블랙리스트로 즉시 무효화합니다.

### 프로젝트 전체 기술

| 영역 | 사용 기술 |
| --- | --- |
| Backend | Java 21, Spring Boot 3.5, Spring Data JPA, Spring Security, Flyway |
| Frontend 및 Mobile | React Native 0.86, TypeScript, React Navigation, Kotlin 네이티브 모듈(WebRTC · FCM) |
| AI | OpenAI Realtime API, Gemini, Tool Calling |
| Database 및 Cache | PostgreSQL 16, Redis 7.4 |
| Test | JUnit 5, Testcontainers, Jest |
| Infrastructure 및 CI/CD | AWS EC2 · RDS · S3 · ECR, Docker Compose, Nginx, Jenkins |

팀 전체 기술 목록입니다. 개인이 직접 작성한 범위와는 구분합니다.

---

## 팀과 개인 기여

### 팀 역할

| 손수호 | 이종철 | 홍유라 | 강다영 | 이경호 | 장대산 |
|:---:|:---:|:---:|:---:|:---:|:---:|
| <img src="docs/readme-assets/members/shd437s.png" width="100" alt="손수호" /> | <img src="docs/readme-assets/members/whdcjf5454.png" width="100" alt="이종철" /> | <img src="docs/readme-assets/members/hongula2000.png" width="100" alt="홍유라" /> | <img src="docs/readme-assets/members/kdyarchive.png" width="100" alt="강다영" /> | <img src="docs/readme-assets/members/rudgh8182.png" width="100" alt="이경호" /> | <img src="docs/readme-assets/members/diqkraud.png" width="100" alt="장대산" /> |
| AI | AI | Frontend | Frontend | **Backend** | Backend · Infra |
| [@shd437s](https://lab.ssafy.com/shd437s) | [@whdcjf5454](https://lab.ssafy.com/whdcjf5454) | [@hongula2000](https://lab.ssafy.com/hongula2000) | [@kdyarchive](https://lab.ssafy.com/kdyarchive) | [@rudgh8182](https://lab.ssafy.com/rudgh8182) | [@diqkraud](https://lab.ssafy.com/diqkraud) |

### 이경호 / Backend

인증·계정, 가족 그룹, 공용 캘린더 도메인을 전담하고, 팀 전체가 쓰는 **공통 응답·예외 체계와 통합 테스트 기반**을 만들었습니다. 동시 요청에서 깨지던 데이터 정합성을 잡았고, FCM 푸시와 딥링크는 앱 끝단까지 직접 연결했습니다.

| 영역 | 직접 수행한 작업 |
| --- | --- |
| 인증·계정 | 회원가입·로그인·로그아웃·재발급 API, JWT 인증 필터, Redis 사용자당 단일 Refresh 키로 1계정 1세션, 재발급을 Redis Lua 스크립트로 원자화, 탈퇴 시 토큰 블랙리스트·개인정보 익명화 |
| 가족 그룹 | 초대 코드 조회 → 가입 요청 → 관리자 승인·거절, 그룹 CRUD, 역할 변경·관리자 위임·내보내기·재가입 재활성화까지 멤버십 상태 전이 통일 |
| 공용 캘린더 | 일정 CRUD·참여자 관리 API, 여러 날 일정(스키마 변경 제안 → 합의 → Flyway), 일정 시작 알림 예약·취소, 시간 컬럼 `TIMESTAMPTZ` 전환 |
| 리포트 조회 | 월별 달력·일일 요약·건별 통화 리포트 조회 API 3종 |
| 공통 기반 | 공통 응답 봉투(`ApiResponse`)·오류 코드·전역 예외 처리기, DB 제약 위반을 계약된 오류 코드로 바꾸는 변환기, Testcontainers(PostgreSQL·Redis) 통합 테스트 공통 클래스 |
| 크로스 스택 | FCM 토큰 발급·갱신 Kotlin 네이티브 브리지, 푸시 탭 유형별 딥링크, 포그라운드 수신 시 배지·목록 갱신, 리포트 화면 세대 번호 캐시 |

| 지표 | 값 |
| --- | --- |
| Jira 담당 이슈 완료 | 50건 (설계 12 · 구현/버그 38) |
| 커밋 / 병합된 MR | 103회 / 45건 |
| 코드 기여 | +23,000줄 (Backend 15,000 · Frontend 8,000) |
| 동시성 회귀 테스트 | 11종 |

### 주요 문제 해결과 검증

#### 동시 요청에서 무너지던 데이터 정합성

"멤버십 확인 후 쓰기" 같은 **검사-후-쓰기** 패턴이 동시 요청에서 깨졌습니다. 프로필 수정과 탈퇴가 겹치면 탈퇴한 계정이 되살아나고, 그룹 생성과 탈퇴가 겹치면 고아 그룹이 남았으며, 동시 가입 요청은 계약에 없는 500 오류를 냈습니다. 진입점에서 기준이 되는 계정·그룹·구성원 행을 **비관적 행 잠금으로 직렬화**하고, 그래도 뚫리는 경로는 DB 제약이 잡도록 한 뒤 제약 위반을 계약된 409로 바꾸는 공통 변환기를 만들었습니다. 경쟁 시나리오를 멀티스레드로 재현하는 회귀 테스트 11종으로 수정 전 실패 → 수정 후 통과를 확인했습니다.

#### 외래 키 검사와 얽힌 교착

게시글·댓글·일정 생성에 멤버십 행 잠금을 걸자 특정 조합에서 교착이 났습니다. 부모 행의 `FOR UPDATE`가 자식 INSERT의 외래 키 검사용 공유 잠금(`FOR KEY SHARE`)과 **호환되지 않는 것**이 원인이었습니다. 키를 바꾸지 않는 갱신이므로 부모 잠금을 `FOR NO KEY UPDATE`로 낮춰, 직렬화 의미는 유지하면서 교착을 없앴습니다.

#### 캐시 무효화 직후 되살아나던 낡은 데이터

리포트 화면에 캐시를 넣자, 통화 종료로 캐시를 비운 직후 **그 전에 출발한 응답이 뒤늦게 도착해 낡은 값을 다시 기록**하는 경쟁이 생겼습니다. 캐시에 세대 번호를 두고, 무효화할 때 세대를 올리며 응답을 기록할 때 요청 시작 시점의 세대와 다르면 버리게 했습니다. 재진입 시 즉시 표시되고 낡은 응답은 기록되지 않는 것을 단위 테스트로 검증했습니다.

<details>
<summary><b>그 외 해결한 문제</b></summary>

- **통합 테스트 커넥션 고갈**: 전체 테스트 실행 시 간헐 실패 → 테스트 DB 커넥션 상한 조정, Flyway 버전 충돌 정리
- **특정 API 상시 403**: 필터가 넣는 인증 주체와 컨트롤러 기대 타입 불일치 → 타입 정합화와 회귀 테스트
- **탈퇴 후에도 살아 있는 Access 토큰**: 탈퇴 이전 발급 토큰 전체를 블랙리스트로 무효화
- **시간대 없는 시간 컬럼**: 일정 시간 컬럼을 `TIMESTAMPTZ`로 전환하고 데이터 계약 문서와 스키마 정합화

</details>

<details>
<summary><b>검증 범위</b></summary>

- 동시성 결과는 멀티스레드 통합 테스트로 재현한 시나리오 기준입니다. 부하 도구로 트래픽 규모를 측정하지는 않았습니다.
- 교착 해결은 재현 테스트 통과와 PostgreSQL 잠금 호환성 표를 근거로 합니다.
- 줄 수·커밋 수는 팀 저장소 기준으로 센 값입니다.

</details>

---

## 개발 안내

### 저장소 구조

```text
backend/          Spring Boot 3.5 백엔드 (Java 21)
  domain/         account, calendar, call, carnation, feed, file, group, notification, report
  global/         ai, api, config, entity, exception, security
frontend/         React Native 0.86 Android 앱 (TypeScript)
  src/features/   ai-call, archive, auth, calendar, feed, group-info, notifications, profile, reports
  android/        Kotlin 네이티브 (WebRTC AI 통화, FCM 모듈)
docs/             공식 스펙(specs/), 컨벤션, QA, 기획 문서
infrastructure/   AWS 기반, Jenkins CI, staging · production 컴포즈
Jenkinsfile       테스트 → 빌드 → ECR → 배포 파이프라인
```

<details>
<summary><b>Backend 로컬 개발</b></summary>

JDK 21과 Docker(Compose)가 필요합니다. PostgreSQL 16과 Redis 7.4는 컴포즈로 실행합니다.

```bash
cd backend
cp .env.example .env                                      # 환경변수 채우기
docker compose --env-file .env -f compose.local.yml up -d # PostgreSQL 16 + Redis 7.4
./gradlew bootRun                                         # Windows는 .\gradlew.bat bootRun
```

실행 확인: `http://localhost:8080/actuator/health` · Swagger `http://localhost:8080/swagger-ui.html`

| 변수 | 용도 |
|---|---|
| `POSTGRES_*`, `REDIS_*` | 로컬 DB·캐시 접속 정보 |
| `OPENAI_API_KEY`, `OPENAI_REALTIME_MODEL` | AI 안부전화 실시간 음성 |
| `GMS_API_KEY` 또는 `GEMINI_*` | 리포트·게시글 분석용 Gemini 호출 |
| `GOOGLE_APPLICATION_CREDENTIALS`, `PUSH_ENABLED` | FCM 푸시 |
| `S3_*`, `AWS_*`, `MEDIA_*`, `FFPROBE_PATH` | 미디어 업로드·검증 |

```bash
./gradlew test    # Testcontainers 기반 — Docker 필요
```

</details>

<details>
<summary><b>Frontend(Android) 로컬 개발</b></summary>

Node.js 22.11 이상, JDK 17, Android Studio와 Android SDK가 필요합니다. 지원 플랫폼은 Android 7.0(API 24)~Android 16(API 36)이며 웹·iOS는 지원하지 않습니다.

```bash
cd frontend
npm install                                    # postinstall에서 patch-package 적용
cp .env.development.example .env.development   # API_BASE_URL=http://10.0.2.2:8080 (에뮬레이터 기준)
npm run android:dev                            # Metro·기기 연결 검사 후 빌드 & 실행
```

```bash
npm test
npm run typecheck && npm run lint
```

릴리스 빌드는 `frontend/android/keystore.properties`에 서명 정보가 필요합니다.

</details>

| 문서 | 내용 |
| --- | --- |
| `docs/specs/INDEX.md` | 도메인별 API·데이터 스펙 |
| `docs/development-contracts.md` | 개발 계약 |
| `docs/user-flow.md` | 사용자 흐름 |
| `docs/conventions/` | 코드·협업 컨벤션 |

---

<p align="center"><b>떨어져 살아도, 오늘 하루는 함께 — familink</b></p>
