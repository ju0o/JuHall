# JuHall — Master WBS v0.1

- 기준일: 2026-12-21 KST
- 상태: **계획 기준선 후보 / 개발·실제 PoC·배포 미착수.** Founder가 확정한 PRD P0 범위를 작업 단위로 분해했다. 본 문서 자체 작성은 향후 각 WBS의 실행/완료/승인과 다르다.
- 단일 WBS 정본: 이 문서. 진행 요약은 [STATUS.md](STATUS.md), 요구사항 정본은 [PRD.md](PRD.md). 후속 GitHub issue 생성 시 WBS ID를 참조하고 중복 작업 생성하지 않는다. 이번엔 issue·branch·코드 생성 및 외부 호출 없음.
- 범위: P0의 개인 에이전트 관리·업무 기록/지도·AI 계획·승인·두 개 이상 외부 에이전트의 순차 협업·실행 상태. P1(FR-11~13 공유/복제/중복 후보) 및 P2(FR-14~16 개발사 등록/병렬·자율/구독)는 예약만, 개발 작업으로 계산하지 않는다.
- 출시 판단: L0/L1 관리·수동 보조, 실제 모델 생성, 실제 L4 연동을 별도 Gate로 유지. 순차 자동 연동 미통과 시 **P0 완성으로 표시 금지**. 관리 기능의 독립 구현/제한판 검토는 가능하며, 공개판 범위 변경은 Founder 승인 필요.

## 1. 최종 기준선 참조

아래 SHA는 파일의 Git blob SHA(커밋 SHA가 아님). 본 문서 작성 직전 원격 파일을 확인한 기준이다. 변경 시 파일/커밋과 영향받은 WBS ID·테스트 ID를 연결한다.

| 정본 | Blob SHA |
|---|---|
| [PRD.md](PRD.md) | `a11f8e31cd08e8ceb996e4378eb3487165437e6a` |
| [PROJECT_GUIDELINES.md](PROJECT_GUIDELINES.md) | `e967dc1f0e001d5e286b95f03902355d3fe12deb` |
| [IA.md](IA.md) | `91fb5e1c586f7c15654113b550953ae6f6b1f9dc` |
| [USER_FLOW.md](USER_FLOW.md) | `3cd9241a4b16b5721ea16847a3121f8cd04a8abd` |
| [UI_DESIGN.md](UI_DESIGN.md) | `f05a364b78fa830d482abf2928192e994feea55f` |
| [TECHNICAL_POC.md](TECHNICAL_POC.md) | `c20a0d3f58e03b073265a8625884ef99909fb8fc` |
| [TECHNICAL_ARCHITECTURE.md](TECHNICAL_ARCHITECTURE.md) | `cc52f9b3da3f4555df7dbca9a42f5d62ab82a093` |
| [DATA_MODEL.md](DATA_MODEL.md) | `ba1b4d5884b77d0d041e6bebdf9e5c32940c65bd` |
| [schema.dbml](schema.dbml) | `10c04407a57128b8933925205df1820ffc6fead9` |
| [API_SPEC.md](API_SPEC.md) | `8e5112dc60c44d74fd0d1e9a62b6da4978c3d4dd` |
| [openapi.json](openapi.json) | `52be5377da730412ac4f3cf09601f0273698f814` |
| [DATA_DICTIONARY.md](DATA_DICTIONARY.md) | `4c8f23feb8ee0acf9b2cb103f1dadee08e8370bf` |
| [RESEARCH.md](RESEARCH.md) | `82402ea46d8960cd3aae85c3f6bbaf3b324f4a81` |
| [WIREFRAME.md](WIREFRAME.md) | `cdfd9cf0065e3098a8caa74bfc7f59bf43492f97` |
| [PLANNING_QA.md](PLANNING_QA.md) | `2d85d009620b99572dea14c5918a9d680ac088dc` |
| [HANDOFF.md](HANDOFF.md) | `4ee0180bb9b954499303a38035aac330fb36bf6b` |
| [ADR-001_TECH_STACK.md](ADR-001_TECH_STACK.md) | `0d96c5381e2a31835bf6af738aa505cbb5e121ee` |
| [Figma Hi-fi](https://www.figma.com/design/trNxd1KczVCDm4ef62fnVn?node-id=6-2) · [검증용 시작 화면](https://www.figma.com/design/trNxd1KczVCDm4ef62fnVn?node-id=14-51) | UI_DESIGN v0.3 기록: 2435071261374795278; 이번 WBS에서 실제 Figma 재접속/클릭 검증은 아님 |

## 2. 작업 범위 및 진행 단위

| Track | 작업 수 | 담당 목적 |
|---|---:|---|
| PL | 4 | 기획 마감 및 착수 결정 |
| UX | 4 | 디자인·사용자 가설 검증 |
| F | 6 | 공통 기반 |
| R | 6 | 에이전트·업무·자동화 관리 |
| W | 7 | 협업 계획·승인 |
| E | 7 | 실행 기록 및 격리 엔진 |
| P | 7 | 공식 외부 연동 PoC |
| A | 4 | 증거 기반 실제 adapter |
| Q | 6 | 독립 QA·통합 검수 |
| L | 4 | 배포 준비 및 운영 |
| 합계 | 55 | 계획/검증/개발/운영 작업 합계(기능 수 아님) |

기본 운영: **작게 시작 → 독립 증거 → 검수 → 통합**. 한 작업은 하나의 lead와 산출물·수용 조건을 갖는다. '/' 역할 표기는 첫 역할이 실행 책임(예: Backend/Data의 Backend), 뒤 역할은 협업/검토; 사람 또는 특정 AI 모델을 현재 배정한 것이 아니다. Founder는 예산·권한·범위·출시 승인만, PM은 우선순위/작업 인계, Architect/Data는 계약·migration, Builder(Backend/Frontend/Integration/AI/Platform)는 구현, Reviewer/QA/Security는 별도 후보 검증, UX는 설계·실사용 관찰. 같은 에이전트가 직접 구현한 결과를 자기 선언으로 독립 QA 통과 처리하지 않는다.

```mermaid
flowchart TD
 PL[PL 기획 QA / 인수인계] --> GD{G-DEV 개발 승인}
 PL --> UX[UX 실제 클릭 / 사용자 검증]
 PL --> GP{G-POC 시험 승인}
 GD --> F[공통 기반]
 F --> R[등록소·지도]
 R --> W[계획·승인]
 W --> EM[실행 엔진·수동 / mock]
 W --> GM{G-MODEL 실제 모델 검증}
 GP --> P[합성 데이터 실제 PoC]
 P --> GI{G-INTEGRATION 실증 통과}
 GI -- PASS --> A[공식 adapter 구현]
 EM --> A
 GI -- No-Go --> H[자동 연동 보류 / 범위 재검토]
 EM --> Q[독립 QA / 통합 후보]
 A --> Q
 GM --> Q
 UX --> GR{G-RELEASE 공개 승인}
 Q --> GR
 GR --> L[제한 베타 / 관찰]
```

### 실행 Wave (기간 약속이 아닌 조건 중심)
- Wave 0: PL-01~03, UX-01~02의 독립 설계 검수. PL-01 문서 검수, PL-02 인수인계 및 PL-03 기술 결정안 완료; 다음 행동 PL-04 G-DEV Founder 명시 승인 요청. UX 접근 장애는 진단→대안(로컬 앱 실사용 클릭, 사용자 별도 검증)으로 전환하고 Present 미검증을 유지. PL-02는 미검증 가설·조건을 명시해 기획 인계 가능.
- Wave 1: G-DEV 이후 F 기반과 catalog/registry 최소 기능. UX 실제 모집과 G-POC는 별도 허용 조건에서만 병행. 모델 이용료·신규 서비스 구매는 자동 승인 아님.
- Wave 2: R/W 단계로 ‘내 에이전트·자동화 등록→My Hall→계획·승인’ 정상/오류 확인. W-07 실제 모델 검증은 별도 예산 승인; 그 전 fake LLM 결과는 명확히 mock.
- Wave 3: E 모의 실행 엔진·수동 보조 전달·결과 상태. 외부 adapter는 OFF, 수동을 자동 성공으로 집계하지 않음. P 단계가 통과하면 A 별도 진행, 실패하면 경로를 보류/PRD 변경 제안. 이미 확보된 독립 관리/실행 안전성 테스트를 반복하지 않는다.
- Wave 4: Q-01~03 및 Q-05는 가능한 slice별 독립 QA, Q-04 제품 실제 L4 재검증. Q-06은 모든 필수 조건(실제 모델 W-07 포함)의 동일 통합 후보 확인. UI/사용성 표본은 기술 테스트에 섞지 않는다.
- Wave 5: 공개 전 운영·개인정보/권한·복구 준비, 명시 출시 승인 후 제한 베타, 실제 반영 및 7일 관찰. 실패/중단도 분모에 포함.
- 현재 인력/개발 환경·PoC latency 미확정: 인일·마감일을 임의 산출하지 않음. W-03/P-02 이후 세부 견적과 실제 담당량으로 달력화. PR은 가능한 1개 WBS 또는 강한 의존성 묶음 1개 기준; 파일 충돌 방지(특히 DB migration/API contract) 위해 lead 조율.

## 3. Gate와 의존성 규칙

| Gate | 승인권자 / 근거 | 통과 후 | 불통과 시 |
|---|---|---|---|
| G-PLAN (PL-01~02) | PM/Reviewer: 문서 충돌·누락·수용 기준 및 미검증 목록 | 기준선 인계 가능 | 문제 있는 부분만 수정; 미검증 외부 연결을 완료로 주장하지 않음 |
| G-DEV (PL-04) | Founder 명시 구현 범위, 후보 기술·비용·금지 범위 | 로컬 P0 독립 관리/계획/격리 구현 | 모든 제품 코드 미착수 유지, 설계·PoC 계획만 가능 |
| G-UX (UX-03/04) | Founder 모집·외부 접촉 승인, 참여자 동의 및 익명 관찰 | 인터뷰/사용 테스트 | 검증 미수행. PL-02/G-DEV를 전면 차단하지 않지만 출시 전 수용 여부 명시 |
| G-MODEL (W-07) | Founder 실제 모델 호출/비용 상한 승인 및 QA 구조화 출력 검증 | 실제 AI 계획 기능 수용 | mock/수동만; FR-05 실제 AI 생성 통과 금지 |
| G-POC (P-01) | Founder 시험 계정·공식 허용 경로·목적지·합성 데이터·횟수·비용 상한 | P-02~07 isolated 실험만 | 외부 호출 0; 설계와 독립 개발은 계속 가능 |
| G-INTEGRATION (P-07) | 독립 QA T01~T14 실제/격리 근거 구분 + Founder Go, 정상 실제 3회·핵심 안전 조건 실패 0 | A-01~04 실제 adapter 개발(별도 G-DEV 필요), 비공개 허용 계정만 | FR-08/09 자동 경로 보류, L1 대안. 다른 후보 조사/범위 변경은 별도 명시 |
| G-RELEASE (L-02) | Founder, Q-06 동일 후보·실제 사용자 관찰·운영/개인정보/rollback·비용 | 승인 범위에 한해 배포 | 배포 없음. 자동 연동 미통과에서 full P0 공개 금지; 제한판은 PRD와 QA·Gate 별도 재정의 |

의존성 열은 선행 작업의 결과가 필요함을 의미한다. 필수 안전/Gate는 실제 PASS/명시 승인만 가능. 설계 QA의 비차단 미확인(예: Present 로딩)이 있다면 조건부 인계·다른 작업은 가능, 동일 작업의 통과를 선언하지 않음. P-04/P-05 실패라도 P-06의 가능한 격리 안전 검증/P-07 No-Go 기록은 계속; POC-B 역방향 후보는 시험 범위 승인 확인 후 별도 분기, A→B 실제 자동 통합 증거를 대체하지 않음. UX-01이 차단되면 UX-02는 독립 수정 가능, UX-03은 실제 조작 환경 확보 또는 Q-05 로컬 구현 사용 전까지 미실행. UX-04의 7일 재방문은 실험 대상이 있는 경우만 수행, 없으면 L-04에서 관찰; G-RELEASE에서 미확인 사실/투자 위험을 명시. L-02 사용자 테스트 미수행 예외는 Founder가 제한판 범위를 다시 승인한 경우만 별도 계획으로 전환. 

## 4. WBS 작업 목록

상태 규칙: NOT_STARTED(미착수), WAIT_GATE(승인/조건 필요), READY(해당 선행 및 허용 범위 해소), IN_PROGRESS, REVIEW, PASS(수용 증거 만족), FAIL, BLOCKED(사유와 다음 한 가지 기록), DEFERRED(범위 제외 변경 승인). PL-03 이후 현재 상태는 NOT_STARTED 45, WAIT_GATE 7(PL-04 포함), READY 0, PASS 3(PL-01 문서 검수, PL-02 기획 인수인계, PL-03 기술 결정안 작성). 문서 자체 완료와 구분. UI의 각 실행 후보·테스트 여부도 각각 분리한다.

### PL — 기획 마감 및 착수 결정 (4개)

| WBS ID | 작업 | 담당 역할 | 선행 | FR | 산출물 | 수용 기준 | 상태 |
|---|---|---|---|---|---|---|---|
| PL-01 | 통합 기획 QA | Reviewer | — | FR-01, FR-02, FR-03, FR-04, FR-05, FR-06, FR-07, FR-08, FR-09, FR-10 | 요구-IA-Flow-Figma-DB-API-WBS 대조 기록 | P0 ID·상태·승인·API 경계·테스트 추적, 실제 HF-09는 P0 카탈로그, 문서의 오래된 P1 설명 교정. 미검증·결함은 [PLANNING_QA.md](PLANNING_QA.md)에 기록 | PASS |
| PL-02 | 개발 인수인계 패키지 | PM | PL-01 | 공통/검증 | [HANDOFF.md](HANDOFF.md) + 확인한 기준 커밋·단계별 시작 지시 | 정본 링크/커밋, 역할·작업 ID·수용 기준·권한/비용 범위·미확인 근거 포함; 코드/배포 지시는 별도 | PASS |
| PL-03 | 스택·인프라·의존성 결정안 | Architect | PL-01 | 공통/검증 | [ADR-001_TECH_STACK.md](ADR-001_TECH_STACK.md), 용량/가격/권한/버전/라이선스 후보 | Go+React+Postgres 기준 대안 비교; Auth issuer, DB 연결·RLS, 암호화 키, LLM 예산·지역/비용 검토. 계정 생성·결제 없이 결정안 제출 | PASS |
| PL-04 | 개발 착수 승인 G-DEV | Founder | PL-02, PL-03 | 공통/검증 | 승인 기록(대상 slice·예산·금지범위) | 서면 명시 승인으로만 독립 P0 개발 시작. UX/PoC 미검증 인정, 실제 provider 연동·외부 호출·구독·배포 제외 | WAIT_GATE |

### UX — 디자인·사용자 가설 검증 (4개)

| WBS ID | 작업 | 담당 역할 | 선행 | FR | 산출물 | 수용 기준 | 상태 |
|---|---|---|---|---|---|---|---|
| UX-01 | Figma Present 실제 탐색 검수 | UX/QA | PL-01 | 공통/검증 | 클릭별 시작/대상/복구 캡처 및 재현 기록 | 11개 시나리오 실제 Present 확인; Loading 등 차단은 명시, 구조 readback으로 대체 금지 | NOT_STARTED |
| UX-02 | 미완료 화면·접근성 보완 | Designer | UX-01 | 공통/검증 | Figma 수정 프레임 / 컴포넌트 연결 명세 | 기존 핵심 컴포넌트 적용, 예외/1024/390, 포커스·키보드·비색상 상태, HF-09 P0 범위 유지, HF-08 L3·승인/시작·수동 결과 표현 확인; 발견된 결함만 수정 | NOT_STARTED |
| UX-03 | 프로토타입 사용자 테스트 | UX Researcher | UX-02 | 공통/검증 | 익명 관찰표(5명 이상 제안) | 사용자 모집/동의 별도 승인 후 A/B/C 및 G/H/I 중 2개; 핵심별 4/5 무도움 및 위험 오인 0 가설을 판정, 미달 이유 기록 | WAIT_GATE |
| UX-04 | 문제·반복 사용 가설 검증 | UX Researcher | UX-02 | 공통/검증 | 10명 탐색/최근 사례/7일 관찰표 | PRD의 샘플 및 분모 유지; 문제 6/10·독립 지도 7/10·재방문 4/10 잠정 기준. 재방문은 배포 전이라면 가능한 프로토타입 접근 수단/후속 관찰로 별도 기록; P1 가져오기 제외 | WAIT_GATE |

### F — 공통 기반 (6개)

| WBS ID | 작업 | 담당 역할 | 선행 | FR | 산출물 | 수용 기준 | 상태 |
|---|---|---|---|---|---|---|---|
| F-01 | 개발 골격 및 로컬 재현 환경 | Platform | PL-04 | 공통/검증 | Go/React/Vite 구성·env.example·실행 가이드 | 빈 로컬 checkout에서 빌드·테스트·GET health 성공; 실제 provider 키/비용/배포 없음 | NOT_STARTED |
| F-02 | DBML·OpenAPI 검증 및 DB 마이그레이션 기반 | Data | F-01 | 공통/검증 | 파서/validator 결과, migration runner, base DB | DBML 파서 및 SQL 변환 검증, 전체 OpenAPI validator, PostgreSQL clean migrate/rollback(시험 DB), 역할/복합 FK/RLS·owner 불변 조건 검토. 전체 테이블 일괄 구현 금지 | NOT_STARTED |
| F-03 | API 공통 경계 | Backend | F-01, F-02 | 공통/검증 | router/auth middleware, Problem/Error/ETag/커서/idempotency 공통 규칙 | JSON Schema·size·rate/limit/trace/401/404/412/428/429 처리; credential 미노출, 503/timeout을 성공으로 변환하지 않음 | NOT_STARTED |
| F-04 | 사용자·개인 공간 인증 | Backend | F-02, F-03 | FR-02 | Auth·workspace API 및 DB 테스트 | issuer/sub/active membership 검증, bootstrap 2회/동시 요청 하나의 개인 workspace, 다른 tenant 접근·변경 0 | NOT_STARTED |
| F-05 | 공통 프론트·디자인 시스템 | Frontend | F-01 | FR-02, FR-04 | Sidebar·토큰/6 컴포넌트 및 상태 shell | Figma 변수를 적용하고 클릭 가능한 포커스/오류/로딩/empty/permission/stale 포함; 1440·1024·390 및 좁은 폭 기본 동작 | NOT_STARTED |
| F-06 | 로컬 CI·테스트 harness | QA/Platform | F-01, F-02, F-03 | 공통/검증 | lint/typecheck/unit/DB/E2E workflow 및 synthetic fixtures | 재현 가능한 로컬/CI 체크, 외부 network mock/blocked 기본, 테스트 로그 redaction 및 실제 공급자 실험과 분리 | NOT_STARTED |

### R — 에이전트·업무·자동화 관리 (6개)

| WBS ID | 작업 | 담당 역할 | 선행 | FR | 산출물 | 수용 기준 | 상태 |
|---|---|---|---|---|---|---|---|
| R-01 | 공개 카탈로그 및 근거 | Backend/Data | F-04 | FR-01 | 카탈로그 migration/seed/API (RESEARCH 기준) | 공식 claim/출처/지역/플랜/확인일·unknown 표시, 공개 읽기만, 실제 검증된 개인 연결로 허위 표기 0 | NOT_STARTED |
| R-02 | 개인 에이전트 CRUD | Backend | F-04, R-01 | FR-02, FR-04 | 개인 agent API·migration | 동일 제품 여러 역할/custom agent/중복 UUID/ETag 충돌·archive; 담당·연결 해제 규칙과 기존 Run snapshot 보존 (연결/Run 통합 테스트 후 확정) | NOT_STARTED |
| R-03 | 업무 및 자동화 기록 CRUD | Backend | R-02, W-01 | FR-03, FR-04 | 업무·자동화 migration/API | 수정·삭제 및 담당 해제 후 동일 workspace 데이터 일치; 외부 예약/중단 호출 0. workflow_id FK는 선행 W-01과 연결 | NOT_STARTED |
| R-04 | 연결 메타데이터 및 철회 | Backend/Data | R-02 | FR-02, FR-08, FR-09, FR-10 | 연결/epoch/capability migration·표시 및 철회 API | 공식 연결 미확인 상태로 등록, 비밀/임의 URL 입력 없음, epoch/version lock·철회 이후 미발송 차단 계약; 실제 인증·연동은 A-01~03 | NOT_STARTED |
| R-05 | My Hall 관계 조회 | Backend | R-02, R-03 | FR-04 | map projection/API | 기록 3종 및 담당 관계/좌표 스냅샷, 빈 공간과 오류 구별, 상한에서 잘린 성공 금지 | NOT_STARTED |
| R-06 | 등록·탐색·자동화·관제 UI | Frontend | F-05, R-01, R-02, R-03, R-04, R-05 | FR-01, FR-02, FR-03, FR-04 | HF-01/04/05/05A/08/09 및 X01/02 연동 UI | 실제 로컬 API로 등록/비교/배정/수정/삭제/오류 복구, P0 Explore는 카탈로그; 공유/복제·미확인 연동 실행 버튼 금지 | NOT_STARTED |

### W — 협업 계획·승인 (7개)

| WBS ID | 작업 | 담당 역할 | 선행 | FR | 산출물 | 수용 기준 | 상태 |
|---|---|---|---|---|---|---|---|
| W-01 | 워크플로우 골격·라이브러리 | Backend/Data | F-04, R-02 | FR-04, FR-05, FR-06 | workflow migration/API | 최초 UUID 동일성, 제목/아카이브 및 ETag, version/run 불변; R-03의 optional workflow 관계는 후속 migration에서 참조 | NOT_STARTED |
| W-02 | 불변 계획 버전·단계·링크 | Backend/Data | W-01, R-03, W-03 | FR-06, FR-07 | version migration/graph validator/API | 원자 버전 저장, 연결 동일 workspace, 미할당 draft 허용, cycle/branch 및 invalid mapping 차단, 이전 snapshot 변경 0 | NOT_STARTED |
| W-03 | AI 계획 생성 및 수동 대안 | Backend/AI | W-01, R-01, R-04 | FR-05 | planner adapter·정형 초안·사용량 제한/API | 로컬 mock으로 실패/unknown/동일 key 재호출 0 및 schema 검사. 실제 모델 사용은 별도 예산/키/권한 승인 시에만, 실제 AI 기능 통과는 공급자 실측 필요 | NOT_STARTED |
| W-04 | 계획 캔버스·목표·편집 UI | Frontend | F-05, R-06, W-01, W-02, W-03 | FR-04, FR-05, FR-06 | HF-02/03, X03 및 workflow library/Inspector | 목표/agent/계획 편집·저장·오류·재생성/수동 작성, 입력 보존, 미할당/미확인 표시; 서버 오류를 성공 시안으로 대체 금지 | NOT_STARTED |
| W-05 | 검토·승인·철회 | Backend/Data | W-02, R-04, F-03 | FR-07, FR-08 | scope digest/token·immutable approval·audit/API | 버전/입력/epoch/대상·schema·기한 불일치 차단; 재검토/철회; automatic gate 기본 OFF, 승인 자체 발신 0 | NOT_STARTED |
| W-06 | 승인 및 상태 변경 UI | Frontend | W-04, W-05 | FR-07, FR-08 | HF-06, X04, N01/M01 승인 화면 | 승인 필요 범위·실행 불가·변경 재승인, 동일 폭 복귀·이탈 방지; 승인과 시작 구분 | NOT_STARTED |
| W-07 | 실제 AI 계획 생성 검증 G-MODEL | AI/Independent QA | W-03 | FR-05 | 승인된 모델/예산/테스트 입력·구조화 출력·비용 근거 | Founder의 모델 호출 및 비용 범위 별도 승인 후 합성 목표→정형 초안 실제 검증, 잘못된 schema/timeout·사용량 제한; mock만으로 FR-05 실제 AI 생성 통과 금지 | WAIT_GATE |

### E — 실행 기록 및 격리 엔진 (7개)

| WBS ID | 작업 | 담당 역할 | 선행 | FR | 산출물 | 수용 기준 | 상태 |
|---|---|---|---|---|---|---|---|
| E-01 | Run 생성·영속 상태·입력 저장 | Backend/Data | W-05, F-06 | FR-07, FR-08, FR-10 | Run migration 및 수동/격리 fixture 생성 API; upstream_result FK는 E-03에서 보완 | 승인당 Run 1, 실제 입력 digest·암호화 blob, atomically first step/attempt/job; automatic 생산 모드 차단 | NOT_STARTED |
| E-02 | 실행 worker 및 lease (격리) | Backend | E-01 | FR-08, FR-09, FR-10 | local worker/queue claim/lease/fencing 테스트 | 전송 전 lease/권한 체크, sending 이후 crash→unknown, 자동 무근거 재발송 0. fake adapter만, 외부 채널 없음 | NOT_STARTED |
| E-03 | 수신·결과 검증·상태 projection (격리) | Backend/Data | E-02 | FR-09, FR-10 | inbox/canonical result/events migration 및 read API; E-01의 upstream_result 복합 FK 보완 및 전체 FK 통합 검증 | 동일/충돌/역순/만료/다른 tenant 결과 격리, successor max1(모의), 전달/실행/검증/목표 상태 축 분리, purge 원문 차단 | NOT_STARTED |
| E-04 | 중단·재시도·목표 판단 | Backend | E-03, W-05, R-04 | FR-08, FR-09, FR-10 | 명령 receipt·cancel/retry/assessment API | Unknown 무조건 재시도 금지, 실패 새 attempt, 승인 철회 후 미발송 중단, 외부 취소 신호 없는 Cancelled 금지; provider 조회는 A-01 | NOT_STARTED |
| E-05 | 수동 전달/수동 결과 | Backend/Frontend | E-03, W-05, W-06 | FR-08, FR-09, FR-10 | 수동 handoff/API 및 UI | 승인된 최소 프롬프트 준비, 사용자 직접 전달 및 manual 결과 기록; 자동 후속 발신 및 L3/L4 집계 0 | NOT_STARTED |
| E-06 | Runs 상세·결과/오류 UX | Frontend | E-03, E-04, E-05 | FR-10 | HF-07, X05/X06 및 partial/unknown/failed 복구 UI | 상태 축+근거/실패/성공 단계 보존, 늦은 응답 방지, polling 종료 및 무근거 재전송 버튼 없음 | NOT_STARTED |
| E-07 | 데이터 보존·정리·비밀 접근 통제 | Data/Security | E-03, R-04, PL-03 | FR-10 | 격리 retention/purge/감사·복호화 접근 검증, 공개 전 삭제 운영 정책 | 실행 원문 purge 및 메타데이터/참조 유지, tenant 접근·키 회전/철회·로그 최소화. 보존 기간·영구 계정 삭제 및 신규 API는 Founder 승인 및 정본 보완 후 구현; 시험 fixture 외 영구 삭제 없음 | NOT_STARTED |

### P — 공식 외부 연동 PoC (7개)

| WBS ID | 작업 | 담당 역할 | 선행 | FR | 산출물 | 수용 기준 | 상태 |
|---|---|---|---|---|---|---|---|
| P-01 | 외부 PoC 시험 승인 G-POC | Founder | PL-01 | 공통/검증 | 시험 계정/공식 경로/권한/시험 입력·수신자/횟수·비용 상한 승인 | 실제 외부 호출 시험 별도 승인; 프로덕션 자산·광범위 메일·개인정보·결제 등 제외. 승인 없으면 P-02~07 실제 미수행 | WAIT_GATE |
| P-02 | 시험 계정 및 공식 지원 확인 | Integration/QA | P-01 | 공통/검증 | 공식 연결/계정/권한/플랜/제약 확인표 | 시험 계정만 설정, 비용/권한 명시, 실제 업무 호출 0(T01). 미지원 근거 기록 | NOT_STARTED |
| P-03 | 격리 PoC harness 준비 | Integration | P-02 | 공통/검증 | 실험 전용 mock·식별자·fixture·수신 검증 도구 | 합성 입력 15/25/10 → 합계 50/count 3; 고유 IDs·권한·로그·0비용 상한 검증. 제품 코드와 분리, 외부 호출 전 범위 재확인 | NOT_STARTED |
| P-04 | 첫 에이전트 Grok 경로 검증 | Integration/QA | P-03 | FR-08, FR-09 | Grok routine 수락/Run/실제 결과 검증 증거 | 단일 요청·합계 검증·중복 차단·Unknown 재전송 0·무효 결과 격리. MCP 수신 가능 여부 실제 확인 | NOT_STARTED |
| P-05 | 두 번째 dot 경로 검증 | Integration/QA | P-04 | FR-08, FR-09 | dot 소유자 공식 발신/회신·handoff 매칭 증거 | 실제 자동 수신 경로와 해당 회신 식별·검증; 수동 복사/임의 메일로 L4 인정 금지, 중복/지연/충돌 차단 | NOT_STARTED |
| P-06 | PoC 안전·권한·부분 실패 | Security/QA | P-04, P-05 | FR-08, FR-09, FR-10 | 권한 철회·실패·미인증 격리 실험 기록 | 부정 실험은 격리 fixture 우선, 허용된 범위만 실제 호출. 후속 발신 0·타 tenant 노출 0·성공 결과 보존 | NOT_STARTED |
| P-07 | 실제 순차 협업 Go/No-Go G-INTEGRATION | Independent QA/Founder | P-06 | FR-08, FR-09 | T01~14 증거·3회 실제 통합·결론 및 제한 | A→B 실제 자동 결과 전달 3회/IDs 일치·수동 복붙 0, 필수 안전조건 실패 0. 미달 시 해당 자동 경로 No-Go, 독립 개발 유지 | WAIT_GATE |

### A — 증거 기반 실제 adapter (4개)

| WBS ID | 작업 | 담당 역할 | 선행 | FR | 산출물 | 수용 기준 | 상태 |
|---|---|---|---|---|---|---|---|
| A-01 | 실증 기반 provider adapter 및 API 보완 | Architect/Integration | P-07, PL-04, E-02, R-04 | FR-08, FR-09, FR-10 | 공식 인증/수신·발신·조회 계약, OpenAPI 보완 및 실제 verify/reconcile | G-INTEGRATION 명시 PASS 후에만 구현. credential·epoch/권한/SSRF/재생 방지; 조회/취소 미지원은 unknown/unsupported 유지 | NOT_STARTED |
| A-02 | 첫 에이전트 공식 adapter 구현 | Integration | A-01, E-03 | FR-08, FR-09 | Grok 또는 입증된 후보 adapter + 인증 수신 | 실제 PoC 채널과 계정 권한 일치, 수락/실행/결과 분리, arbitrary task API 가정 0 | NOT_STARTED |
| A-03 | 두 번째 에이전트 공식 adapter 구현 | Integration | A-01, A-02 | FR-08, FR-09 | dot 또는 입증된 후보 adapter + 공식 회신 매칭 | PoC 증거와 동일 채널, 단일 목적지, 제한 권한·회신 검증, 결과 ID 및 payload 매칭 | NOT_STARTED |
| A-04 | 제품 순차 실행 활성화 (비공개 시험) | Backend/Integration | A-02, A-03, E-04, E-05 | FR-08, FR-09, FR-10 | feature gate·실제 결과→다음 step·취소 capability 분기 | 검증 계정+capability만 명시 승인 아래 enable; 안전성 조건·결과 mapping 재검사, 미확인 경로 차단. 공개 활성화 아님 | NOT_STARTED |

### Q — 독립 QA·통합 검수 (6개)

| WBS ID | 작업 | 담당 역할 | 선행 | FR | 산출물 | 수용 기준 | 상태 |
|---|---|---|---|---|---|---|---|
| Q-01 | 관리·권한·DB 독립 QA | QA | F-06, R-06, W-01 | FR-01, FR-02, FR-03, FR-04 | 관리/격리/정합성 QA 문서 | 테스트 DB migration+다른 tenant API/RLS/FK, CRUD/지도·소프트 삭제/중복/공식 근거. 결과와 후보 커밋 기록 | NOT_STARTED |
| Q-02 | 계획·승인 독립 QA | QA | F-06, W-06, E-01 | FR-05, FR-06, FR-07 | Graph/approval/receipt/비용 QA | 버전·승인 동시성/입력·scope 변경/키 재호출·한도·prompt injection 조건 검증; unverified 자동 발신 0 | NOT_STARTED |
| Q-03 | 실행·복구·보안 독립 QA (격리) | QA/Security | F-06, E-06, E-07 | FR-08, FR-09, FR-10 | mock/fault injection/보안/retention QA | 모의 worker crash/race/inbox replay/late events/revoke/tenant/수동 오표시/상태회귀/결과 purge; 모든 simulated label 유지 | NOT_STARTED |
| Q-04 | 실제 연동 E2E 독립 QA | Independent QA | A-04, Q-02, Q-03 | FR-08, FR-09, FR-10 | 제품 후보 실제 증거 및 P0 연동 판정 | 허용된 계정/범위 재확인, 3회 정상 L4 + 부정 실험의 안전 조건; prototype PoC/모의 성공으로 제품 통과 주장 금지 | NOT_STARTED |
| Q-05 | UI·접근성·실사용 흐름 QA | QA/UX | R-06, W-06, E-06, Q-01, Q-02, Q-03 | FR-01, FR-02, FR-03, FR-04, FR-05, FR-06, FR-07, FR-10 | Playwright/viewport/keyboard 실제 기능 및 시각 테스트 | 실제 로컬 클릭/1440·1024·390/포커스·키보드, 로딩/오류/빈 상태/권한/복구. 사용자 관찰 UX-03과 별개; Present 실패 시 로컬 앱 실제 클릭을 별도 근거로 기록. | NOT_STARTED |
| Q-06 | 통합 후보 및 P0 인수 QA | Reviewer/QA | Q-01, Q-02, Q-03, Q-04, Q-05, W-07 | FR-01, FR-02, FR-03, FR-04, FR-05, FR-06, FR-07, FR-08, FR-09, FR-10 | 현재 통합 commit, 요구별 테스트 증거·잔여 위험 | 같은 후보에서 필수 실패 0, 실제 연동 evidence 및 UX 검수, DB migration/rollback/보안 확인. 자동 PoC 실패 시 full P0 수용 금지 | NOT_STARTED |

### L — 배포 준비 및 운영 (4개)

| WBS ID | 작업 | 담당 역할 | 선행 | FR | 산출물 | 수용 기준 | 상태 |
|---|---|---|---|---|---|---|---|
| L-01 | 공개 운영 준비 | Platform/Security/PM | Q-06, PL-03 | 공통/검증 | release checklist: 비용·개인정보·삭제·도메인·백업·복구·모니터링 | 실제 운영권한/비밀키/인증 공개 적합성, 보존 정책/영구 삭제, 상표·도메인·제3자 정책 및 운영비 검토. 구매/배포는 승인 전 금지 | NOT_STARTED |
| L-02 | 배포 승인 G-RELEASE | Founder | L-01, UX-03 | 공통/검증 | release 범위·환경·비용·rollback 승인 | Q-06 동일 후보/사용성 근거와 UX-04 가설 관찰(가능 범위) 대조; 수요 미확인 명시·제한적 베타 범위 결정. full P0 미충족 시 PRD 변경 승인 없이 full release 금지 | WAIT_GATE |
| L-03 | 제한 베타 배포 및 smoke | Platform/QA | L-02 | 공통/검증 | 배포 버전/URL·smoke·rollback 실제 기록 | 승인된 크기/계정/환경 내 배포, DB 복구 시험 및 핵심 과업 실제 확인, 미승인 외부 연동 off, 증거 없는 출시 성공 금지 | NOT_STARTED |
| L-04 | 출시 후 7일 관찰 및 개선 결정 | PM/UX Researcher | L-03 | 공통/검증 | 관찰 이벤트·VOC·비용/장애·유지/수정 판단 | PRD 문제/지도 완성/재방문 분모와 사용경험 근거 구분, 비용·Unknown/오류 지표 및 개인정보 최소수집. 수익화/P1은 별도 승인 | NOT_STARTED |

## 5. API/DB/검증 ID 연결 (중복 구현 방지)

각 API operationId와 DB table은 주 담당 WBS 하나로 배정. 공통 middleware·후속 migration/adapter 보완·독립 테스트에서 같은 기능을 다시 소유하지 않는다. 선행/고립 모듈에는 유효한 source scope 및 테스트 fixture가 필요. `attempts.upstream_result_id`의 결과 참조는 E-03에서 FK 보완, E-01까지 해당 값은 null만 사용. connection epoch의 circular FK/권한 보완은 R-04에서 동일 migration 트랜잭션에 처리. 
검증 ID는 구현자가 참조할 조건이며 Q 그룹의 독립 검증이 별도다. D01~16은 데이터 모델, API-01~22는 API 명세, T01~14는 기술 PoC, UX-A~K는 Figma UI_DESIGN 시나리오. 실제 의존성/트리거/partial unique/DBML 미표현 제약도 DATA_MODEL DM-01~18로 추적한다.

| WBS | OpenAPI operationId | DB table 주 담당 | 관련 검증 |
|---|---|---|---|
| UX-01 | — | — | UX-A, UX-B, UX-C, UX-D, UX-E, UX-F, UX-G, UX-H, UX-I, UX-J, UX-K |
| F-01 | `health` | — | — |
| F-02 | — | `users`, `workspaces`, `memberships`, `audit_events` | D01 |
| F-03 | — | — | API-01, API-02, API-06, API-20 |
| F-04 | `bootstrapSession`, `getMe`, `getWorkspace`, `updateWorkspace` | — | D01, API-01, API-02, API-03 |
| R-01 | `listCatalogAgents`, `getCatalogAgent` | `agent_products`, `capabilities`, `catalog_evidence` | D16, API-04 |
| R-02 | `listAgents`, `createAgent`, `getAgent`, `updateAgent`, `archiveAgent` | `agent_instances` | D02, D15, API-05, API-06 |
| R-03 | `listTasks`, `createTask`, `getTask`, `updateTask`, `archiveTask`, `listAutomations`, `createAutomation`, `getAutomation`, `updateAutomation`, `archiveAutomation` | `task_records`, `automation_records` | D03, API-06, API-07 |
| R-04 | `listConnections`, `createConnectionDraft`, `getConnection`, `revokeConnection` | `connections`, `connection_epochs`, `credential_refs`, `connection_capabilities` | D07, API-10, API-17 |
| R-05 | `getWorkspaceMap` | — | D03, API-07 |
| R-06 | — | — | UX-A, UX-B, UX-D, UX-E |
| W-01 | `listWorkflows`, `createWorkflow`, `getWorkflow`, `renameWorkflow`, `archiveWorkflow` | `workflows` | API-05, API-06 |
| W-02 | `listWorkflowVersions`, `createWorkflowVersion`, `getWorkflowVersion` | `workflow_versions`, `step_definitions`, `step_links` | D04, D06, API-09 |
| W-03 | `generatePlan`, `getPlan` | `plan_requests` | API-08, API-20, API-22 |
| W-04 | — | — | UX-C, UX-F, API-08, API-09 |
| W-05 | `reviewVersion`, `approveVersion`, `getApproval`, `revokeApproval` | `approvals`, `approval_steps` | D04, D05, D06, D07, API-10, API-11, API-12, API-17 |
| W-06 | — | — | UX-G, UX-J, UX-K |
| W-07 | — | — | API-08, API-20, API-22 |
| E-01 | `startRun` | `runs`, `run_steps`, `attempts`, `dispatch_jobs`, `payload_blobs` | D05, D15, API-12, API-19 |
| E-02 | — | — | D07, D08, D09 |
| E-03 | `listRuns`, `getRun`, `listRunEvents`, `listRunResults`, `getRunResult` | `inbound_events`, `results`, `run_events` | D10, D11, D12, D15, API-13, API-14, API-15, API-19, API-22 |
| E-04 | `stopRun`, `assessRun`, `retryRunStep` | — | D07, D09, D12, D14, API-16, API-17 |
| E-05 | `prepareManualHandoff`, `recordManualResult` | — | D13, API-18 |
| E-06 | — | — | UX-H, UX-I, API-13, API-15, API-16, API-17, API-21 |
| E-07 | — | — | D15, API-19 |
| P-02 | — | — | T01, T11 |
| P-04 | — | — | T02, T03, T04, T05, T06 |
| P-05 | — | — | T07, T08, T09 |
| P-06 | — | — | T10, T11, T12, T14 |
| P-07 | — | — | T13 |
| A-01 | `verifyConnection`, `reconcileRunStep` | — | API-10, API-16 |
| A-02 | — | — | T02, T05 |
| A-03 | — | — | T07, T08 |
| A-04 | — | — | T13, API-10 |
| Q-01 | — | — | D01, D02, D03, D15, D16, API-01, API-02, API-03, API-04, API-05, API-06, API-07 |
| Q-02 | — | — | D04, D05, D06, API-08, API-09, API-10, API-11, API-12, API-20, API-22 |
| Q-03 | — | — | D07, D08, D09, D10, D11, D12, D13, D14, D15, API-13, API-14, API-15, API-16, API-17, API-18, API-19, API-21, API-22 |
| Q-04 | — | — | T01, T02, T03, T04, T05, T06, T07, T08, T09, T10, T11, T12, T13, T14 |
| Q-05 | — | — | UX-A, UX-B, UX-C, UX-D, UX-E, UX-F, UX-G, UX-H, UX-I, UX-J, UX-K |

### PRD → 개발 및 독립 QA
| PRD | 개발/설계 작업 | 독립 QA |
|---|---|---|
| FR-01 | R-01, R-06 | Q-01, Q-05, Q-06 |
| FR-02 | F-04, F-05, R-02, R-04, R-06 | Q-01, Q-05, Q-06 |
| FR-03 | R-03, R-06 | Q-01, Q-05, Q-06 |
| FR-04 | F-05, R-02, R-03, R-05, R-06, W-01, W-04 | Q-01, Q-05, Q-06 |
| FR-05 | W-01, W-03, W-04, W-07 | Q-02, Q-05, Q-06 |
| FR-06 | W-01, W-02, W-04 | Q-02, Q-05, Q-06 |
| FR-07 | W-02, W-05, W-06, E-01 | Q-02, Q-05, Q-06 |
| FR-08 | R-04, W-05, W-06, E-01, E-02, E-04, E-05, A-01, A-02, A-03, A-04 | Q-03, Q-04, Q-06 |
| FR-09 | R-04, E-02, E-03, E-04, E-05, A-01, A-02, A-03, A-04 | Q-03, Q-04, Q-06 |
| FR-10 | R-04, E-01, E-02, E-03, E-04, E-05, E-06, E-07, A-01, A-04 | Q-03, Q-04, Q-05, Q-06 |

## 6. 작업별 인계/변경/검증 규칙

각 Builder 시작 시 다음 최소 컨텍스트를 받는다: WBS ID/최신 정본 링크 및 SHA, 본인이 변경할 모듈/예상 파일, 허용 범위(신규 기능 금지), 완료 기준·검증 ID 및 mock vs 실제 구분, 선행 완료 근거. 실제 repo 파일 위치는 아직 개발 전이므로 예시 디렉토리를 확정 경로처럼 쓰지 않는다. 구현 시작 시 F-01에서 파일 구조를 실제 확인하고 계약별 artifact에 정확한 경로를 기록.

- Builder: 변경 파일/PR/commit, 실행한 테스트와 실패/미수행, 환경·재현 절차, 미확인 범위 및 비용/권한. 기존 state·scope·계약 변경 시 임의 수정 금지: PM에게 영향 FR/WBS/테스트 연결.
- Reviewer: 요구/DB/API/UX 규칙, 오류와 데이터 경계 확인. 테스트 로그 근거 없는 완료 반려. 독립 QA는 후보 commit 기준 및 실제 통합 후보를 각각 확인하고 동일 테스트 통과를 무조건 승계하지 않는다.
- 통합: WBS 선행/승인 상대 branch에서 수행, 보호 branch/merge/deploy 별도 권한. PR 상태와 실제 실행 검증 별도. 실패 시 재현/수정/관련 회귀만 수행, 앞서 통과한 독립 작업까지 일괄 중단하지 않음.
- QA evidence: candidate commit / WBS ID / test ID / 환경(모의·로컬·외부) / 입력 합성 또는 허용 데이터 / 관찰 결과(로그·스크린샷·요청 ID redacted) / PASS|FAIL|NOT_RUN|BLOCKED / 회귀 여부. 실제 외부 요청 수/비용/계정 경로 기록. 개인 ID/메일/credential/원문을 공개 repo에 올리지 않음.
- 데이터/승인 안전 실패(tenant 유출, 승인 범위 위반, 예상 밖 외부 발신, 중복 전송, 안전하지 않은 retry, 결과 오표시) 하나라도 나오면 해당 실행 경로 중단/격리·결함 수정 및 재검증. mock과 외부 실험을 혼동한 판정은 무효. 
- 종료/인계: 사용자 요청/환경 제약 때문에 중단 시 WBS 상태와 사유·다음 행동을 기록하고 STATUS 최신화. 새로 발견된 기능은 우선 FR에 변경 제안한 뒤 WBS 갱신, P1/P2를 silently 삽입하지 않음.

## 7. 이번 WBS 구조 검수 (실제 수행)

- 55개 ID 고유, 선행 링크 117개, 누락·자기 참조/순환 경로 없음(위상 정렬 확인).
- OpenAPI operationId 54/54 주 담당 정확히 1개씩, DBML table 29/29 주 담당 정확히 1개씩, P0 FR-01~10 전체 매핑.
- 데이터 16 + API 22 + PoC 14 + UX 11 = 63개 기준을 기존 원문 ID와 대응, 독립 Q 그룹에도 전체 매핑. 이 수는 설계된 검증 기준의 개수이지 실제 통과 테스트 수가 아님.
- 위 구조 검사 오류 0건. 실제 제품 migration/test, 사용자 연구, PoC, 배포 미수행. 단계별 시간/실제 인력/권한·비용 미확정이므로 기간 추정 및 인원 배정 유보.
- 다음 한 가지: **PL-04 G-DEV 개발 착수 승인(F 01부터 로컬 독립 구현, 신규 지출 $0 권고; Founder 명시 승인 전 미착수)**. PL-03 기술 결정안은 [ADR-001](ADR-001_TECH_STACK.md). PL-01 검수 결과는 [PLANNING_QA.md](PLANNING_QA.md), PL-02 인수인계는 [HANDOFF.md](HANDOFF.md). 실제 개발은 G-DEV 승인 전 진행하지 않음.
