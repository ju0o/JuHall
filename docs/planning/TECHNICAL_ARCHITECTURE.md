# JuHall — 기술 아키텍처 및 스택 v0.1

- 기준일: 2026-12-21 KST
- 기준: [PRD](PRD.md), [운영 지침](PROJECT_GUIDELINES.md), [기술 PoC](TECHNICAL_POC.md), [UI 설계](UI_DESIGN.md).
- 후속 기술 스택·인프라 결정안: [ADR-001_TECH_STACK.md](ADR-001_TECH_STACK.md) (PL-03). 본 문서의 v0.1 논리 설계·계약 경계는 유지하며 기술 채택 후보/버전/운영비/보안 검증 조건은 ADR을 우선 참조. 상세 API·DB 정본은 API_SPEC/DATA_MODEL이며 실제 착수 승인과 구분한다.
- 상태: **설계 기준선 후보 / 실제 구현·외부 호출·성능 및 보안 검증 미수행.** FR-08/09는 PoC 통과 전 실제 연동 구현 착수 보류. PRD P0 목표를 축소하거나 포기하는 결정은 아님.

## 1. 구조 결정

JuHall은 에이전트 자체를 재구현하지 않는다. 사용자 소유 에이전트 및 업무 관계를 관리하는 제어 계층과 공식 제공 채널로 업무를 전달·수신하는 실행 계층을 분리한다. 하나의 모듈러 모놀리스(논리적으로 분리한 모듈, 단일 배포 단위)로 시작하고, 데이터베이스를 실행의 정본으로 둔다.

| 선택 | 제안 | 이유 및 변경 조건 |
|---|---|---|
| 프론트엔드 | React + TypeScript + Vite | 데스크톱 웹·캔버스 중심. SSR 불필요한 개인 작업 공간. 검색 유입이 중요해지면 공개 카탈로그만 별도 최적화 |
| 그래프 | React Flow (@xyflow/react) | 노드, 엣지, 확대·이동·선택을 제공. 업무 관계/실행 DAG는 자체 도메인에서 검증. 렌더링과 키보드 접근성은 실제 QA 필요 |
| 백엔드 | Go, net/http, pgx 후보 | HTTP API, 백그라운드 실행·동시 작업·배포를 한 언어로 구성. 운영 단순성 기준; TypeScript 풀스택은 일관성 장점, Python은 AI SDK 생태계 장점. Go 선택은 성능 우위 실측 때문이 아님 |
| 데이터/Auth | PostgreSQL + Supabase Auth/DB 후보 | 업무/승인/실행 참조 무결성·트랜잭션·영속 큐. 인증 직접 구현 최소화. 공급자 변경 가능하게 DB·인증 경계 유지 |
| 실행 큐 | PostgreSQL job/outbox + inbox | 별도 Redis/Kafka 불필요, 상태·실행 예약 원자 저장. 부하 실측으로 분리 판단 |
| AI 계획 | 서버 측 구조화 출력 LLM adapter (OpenAI API 우선 검토) | 계획 초안만 생성; 권한이나 직접 실행 없음. 모델 선택 및 가격·지연은 실험으로 결정. API 비용은 사용자 ChatGPT 구독과 별도 확인 |
| 배포 | 빌드된 웹 정적 자산 + Go API/worker, 컨테이너 1개; Render 후보 | 프론트와 API 동일 origin, TLS; API와 worker 같은 프로세스로 출발하되 supervisor 및 graceful shutdown 분리. 운영상 필요해지면 별도 프로세스 |
| 관찰·검증 | 구조화 JSON 로그, trace/run/attempt ID, Go test, Vitest, Playwright 후보 | 상태 전이·보안·복구·핵심 사용자 흐름 검증 |
| 초기 제외 | Rust 신규 도입, microservices, K8s, 그래프 DB, 메시지 브로커, 자체 모델 호스팅, 브라우저 자동조작, 범용 MCP/A2A 게이트웨이 | P0 근거와 운영 역량을 초과. 필요성 입증 후 재검토 |

버전 고정·라이선스 확인·실제 빌드/테스트는 구현 준비 시 수행. 호스팅·모델·인증 공급자는 선택 후보이며 신규 구독 또는 계정 생성 없음.

## 2. 논리 구성

```mermaid
flowchart TD
  U[사용자 브라우저] --> WEB[React UI / Work Canvas]
  WEB --> API[Go API / 인증 및 작업공간 권한]
  API --> REG[카탈로그 / 개인 에이전트 / 업무 기록]
  API --> WF[워크플로우 / 버전 / 승인]
  API --> PLAN[계획 생성]
  PLAN --> LLM[LLM Adapter]
  API --> RUN[Run / 실행 정책 / 상태]
  REG --> DB[(PostgreSQL)]
  WF --> DB
  RUN --> DB
  DB --> W[영속 큐 Worker]
  W --> POL[승인 / 연결 / 정책 재검사]
  POL --> AD[Provider Adapter]
  AD --> A[외부 에이전트 A]
  AD --> B[외부 에이전트 B]
  A -. 검증된 수신 채널 .-> IN[결과 수신 / 인증 / 매칭]
  B -. 검증된 수신 채널 .-> IN
  IN --> DB
  DB --> RUN
```

- Catalog: 제품 및 capability별 공식 출처, 확인일, 미확인·검증 상태. 공개 카탈로그와 비공개 사용자의 agent instance 분리.
- Workspace/Registry: 개인 에이전트, 역할·업무, 반복 자동화 기록. MVP는 외부 스케줄러 관리/자동 동기화/실행을 의미하지 않음.
- Workflow: 캔버스 위치와 논리적 업무 연결을 분리; 순차 계획의 cycle/지원 범위 검증. 편집은 새 revision. 기록 지도에서는 논리적인 설명 관계에 제한을 강제하지 않음.
- Planner: 목표·선택된 이용 가능 capability·허용된 최소 context만 받고 구조화 초안 반환. 서버에서 ID/관계/필수값·지원 수준 검증. 실패 시 편집 가능한 수동 초안; AI 생성으로 집계하지 않음.
- Approval/Policy: 승인 스냅샷 고정, 허용된 대상·행위·데이터·기한. 사용자/권한·연결 확인 및 재검사. AI 텍스트 자체는 권한이 아님.
- Run Engine: 승인된 버전만 시작. 순차 Task 스케줄링·결과 검증·오류 및 부분 성공 보존. 사용자 요청 스레드에 장기 작업을 묶지 않음.
- Adapters: 공급자별 인증·요청·수락·결과·조회·취소 차이를 흡수. 존재하지 않는 기능을 공통 API로 꾸미지 않음.
- Ingress: 인증된 webhook/MCP 도구/허용된 이메일 수신 등 해당 PoC에서 입증된 채널만 활성화. 외부 입력은 검증 전 신뢰하지 않음.
- UI: 업무 지도와 Workflow Canvas는 연결 없이 제공 가능. Run Center는 실제 상태 근거 또는 수동 기록을 구별. API에서 계산한 상태를 사용.

## 3. Adapter 계약 (설계 명세, 구현 아님)

| 인터페이스 | 입력/출력 및 제약 |
|---|---|
| capabilities | provider × instance × account × connection × capability; outbound/inbound 채널, 공식 근거·확인일, 검증 L0~L4, idempotency/조회/취소 지원을 각각 true/false/unknown으로 기록 |
| validateConnection | 연결 ID, 권한 범위, credential version/epoch → 권한·접속 결과; 업무 실행을 테스트로 위장하지 않음 |
| dispatch | immutable approval/attempt/input digest + 최소 데이터 → accepted/rejected/unknown, provider request ref, 증거 종류·시각; accepted는 완료가 아님 |
| verifyInbound / parseResult | 인증된 source + raw envelope → trusted identity, event ref, attempt/handoff ID, schema, validated payload 또는 quarantine |
| pollStatus | 지원 확인 시에만 provider request ref → source 기반 실행 상태; 미지원은 Unknown |
| cancel | 지원 확인 시에만 request ref → requested/confirmed/unknown; 요청 접수만으로 취소 완료 금지 |
| prepareManualHandoff | copy/deep link + 수동 증거 기록, 자동 실행과 별도 |

Grok Bot webhook → MCP 결과 제출, dot 소유자 이메일 발신 → 공식 회신 채널은 PoC 후보. L4 목표는 두 번째 결과까지 실제 자동 매칭. MCP는 도구 채널이며 외부 에이전트 제어 기능으로 단정하지 않는다. LLM API는 Planner이고 개인 에이전트 adapter로 세지 않는다. A2A는 공급자 공식 endpoint 확인 후에만 사용.

## 4. 실행 일관성

1. 목표 입력 → 초안 → 사용자의 편집 → 승인(계획 버전, 대상 instance, connection epoch, 행위, 입력 digest 또는 승인된 입력 mapping/schema, 예상 수신자, 만료 시각). 향후 수신 결과는 승인된 mapping만 이용하며 새 행동·대상·범위는 재승인.
2. Run 생성과 첫 작업 예약을 동일 DB 트랜잭션에 저장. 동일 요청 키는 같은 Run 반환, 새 실행 의도는 새 ID 발급. 외부 호출은 트랜잭션 밖에서.
3. Worker는 row lock/lease로 queue claim, 기한 및 권한 재검사. 외부 호출 직전 sending 상태를 영속화한다. lease 만료 시 미발송 확정 작업만 재예약; sending에서 장애 발생하면 Unknown으로 보내고 자동 재발송 금지 (공급자 멱등성이 입증된 경우에만 동일 키로 제한 재전송).
4. 수신 신호는 인증 및 요청 매칭 후 inbox에 저장. 외부 전송 ACK는 Delivered, 외부 실행 상태는 별도 근거. HTTP 200이나 SMTP 접수만으로 완료 판단 금지.
5. 유효 결과의 inbox 처리/결과 확정/다음 job 예약을 한 트랜잭션에 처리. 같은 이벤트는 no-op, 동일 attempt의 상충 결과는 격리. 재수신 시 다음 실행 중복 0. 결과가 ACK보다 먼저 올 수 있음; 정합한 결과를 보관하고 늦은 ACK가 상태를 되돌리지 않음.
6. 다음 실행 전에 다시 정책 검사. 연결 철회, 만료·취소, 승인 변경 시 미발송 작업 중지. 이미 전송된 작업의 외부 취소는 별도 확인; 외부 경계와 DB 사이의 원자성은 보장할 수 없고 exactly-once 주장을 하지 않음.
7. 실패·부분 완료 시 이전 성공 결과 유지. 명시된 실패 후 재시도는 새 attempt, 승인 유효성 확인. 수락 미확인 상태는 조회/사용자 확인 후 결정; 안전성 없는 강제 재시도 기본 제공 안 함.

상태 독립 축: approval(Draft/Awaiting/Approved/Revoked), dispatch(Queued/Dispatching/Delivered/Unknown/Failed), external execution(Unknown/Running/Completed/Failed/Cancelled), result(NotReceived/Received/Validated/Rejected). Run 집계는 해당 축과 목표 달성 평가에서 파생. 수신 검증됨과 외부 완료 미확인을 동시에 표현 가능. UI 명칭은 [기술 PoC](TECHNICAL_POC.md)와 일치시킨다.

## 5. 데이터 개념 모델 (ERD 이전)

| 영역 | 핵심 객체 |
|---|---|
| 인증 | User, Workspace, Membership (초기 개인 workspace, 협업 조직 권한은 제외) |
| 카탈로그 | AgentProduct, Capability, CapabilityEvidence (공식 출처/검증 범위) |
| 개인 관리 | AgentInstance, Connection, ConnectionCapability, TaskRecord, AutomationRecord |
| 계획 | Workflow, WorkflowVersion, StepDefinition, StepLink, Approval |
| 실행 | Run, RunStep, Attempt, DispatchJob, InboundEvent, Result, RunEvent |
| 보안 | CredentialRef, PolicySnapshot, AuditEvent |

Workspace 범위의 복합 FK/unique 키로 다른 사용자 리소스 연결 금지. 계획 버전, 승인, 실행 당시 연결·대상 snapshot은 변경 불가. Result 원문은 필요한 최소 기간만 보관하되 삭제·철회가 감사 이벤트와 혼동되지 않도록 설계. CredentialRef는 secret 값이 아닌 참조. 카탈로그 출처와 개인 연결 검증 결과를 동일 엔티티로 덮어쓰지 않는다. 실제 SQL/ERD/DBML, 타입·인덱스·삭제 관계/보존 기간은 다음 설계에서 명세.

## 6. API 경계 (초안)

- GET /api/v1/catalog/agents, GET /api/v1/catalog/agents/{id}: 공개 조회, 출처 및 불확실성
- GET/POST /api/v1/workspaces/{w}/agents, /tasks, /automations, /connections: 개인 관리; 각 리소스의 PATCH/DELETE는 명시적 변경 및 연결된 실행 보존 규칙을 따름
- POST /api/v1/workspaces/{w}/plans: 구조화 AI 초안; 비동기 작업인 경우 job ID 반환
- GET/POST /api/v1/workspaces/{w}/workflows; POST /.../{id}/versions; POST /.../{id}/versions/{v}/approvals
- POST /api/v1/workspaces/{w}/runs: approval ID + idempotency key; 202는 내부 접수
- GET /api/v1/workspaces/{w}/runs/{id}, /events; POST /.../{id}/cancel; POST /.../{id}/steps/{step}/retry
- POST /api/v1/providers/{provider}/events: 채널별 인증·연결 매핑, 실제 PoC에 맞는 endpoint 확정. MCP 전용 도구 endpoint는 필요한 경우 별도 제한.
- 성공 응답, pagination, optimistic concurrency, 오류 코드, 멱등성 키 정책, OpenAPI는 후속 상세 API 설계에서 확정. P0는 내역 조회/제한적 polling; SSE/실시간 연결은 필요 실측 후 추가.

## 7. 보안·운영 기본값

- Auth JWT 서명/issuer/audience/만료 검증; 사용자 ID는 인증 토큰에서 얻음. 모든 경로와 worker에서 workspace membership/리소스 소유권을 서버 검증.
- PostgreSQL RLS는 추가 방어선. 직접 DB 접근 시 migration owner와 별도 non-owner/NOBYPASSRLS runtime role, 트랜잭션별 검증된 workspace 컨텍스트. 일반 API와 ingress는 임의 workspace context를 사용하지 않음. 전역 queue claim은 최소 권한 전용 함수/역할로 ID·lease만 반환하고 작업 처리의 tenant 컨텍스트를 강제. Supabase secret/service_role을 브라우저 및 일반 사용자 요청에 사용하지 않음; RLS 우회 여부 테스트. 공개 Data API에서 내부 스키마 노출 금지.
- 연결 비밀은 vault 또는 별도 키로 암호화한 저장소; 키는 서버 secret 환경에 둠. JWT/토큰/메일/원문 로그 금지. 키 rotation·권한 철회 단계 설계. 일반 URL을 그대로 호출하지 않고 공급자별 고정 허용 endpoint, HTTPS, redirect 제한, DNS/IP 재검증, 사설망/메타데이터 차단. 임의 사용자 webhook URL 등록은 MVP 제외.
- 수신은 provider 서명·토큰/공식 인증, 발급된 connection과 요청 매핑, 만료·재생 방지·크기 제한·rate limit. 외부 문자열 내 지시를 명령으로 처리하지 않는다. 신뢰 근거 없는 이메일 From 헤더만으로 인증하지 않음.
- 외부 발신은 사전 승인된 단일 목적지 및 범위, P0에서 게시·결제·예약·삭제 등 고위험 실행 제외. 요청당 모델 토큰·시간·횟수·workspace 일일 한도 설정, 비용 초과 전 중단. 한도 값 및 보관 기간은 실측/사용성 검증 후 확정.
- DB 백업·복구 훈련, health/readiness, worker heartbeat, queue age/Unknown count, redacted structured logs, graceful stop 검증 전 배포 합격 선언 금지.

## 8. 배포·비용 계획 (미확정, USD)

- 로컬 설계/시험: 추가 유료 인프라 구매 불필요. 비용 발생하는 모델·공급자 실험은 별도 범위 승인.
- 제한적 데모/비실행 카탈로그: 무료 compute/DB 가능성만 검토. Render 무료 서비스 휴면, Supabase 무료 DB 저활동 중단 정책이 있으므로 지속 자동실행을 무료 구성으로 약속하지 않는다.
- 항상 켜진 비공개 베타 후보: Render $7/월 기본 compute 및 Supabase Pro $25/월(기본 프로젝트 1개 예시)의 합 $32/월부터 가정. 실제 메모리/지역/백업/트래픽/모델 API/외부 서비스/세금·환율 추가 및 요금 변경 가능. 요구량 검증 전 운영비 확정 아님.
- Founder 전략의 무료 사용자 제공과 서비스 운영자 비용을 분리. 모델 사용 quota·실제 사용량·비용 대시보드로 통제하고 유료 공개 베타/인프라 구매는 별도 결정.

## 9. 요구사항 추적 및 검증 Gate

| PRD | 담당 모듈 | 검증 |
|---|---|---|
| FR-01~04 | Catalog/Registry/Canvas | 출처·개인 등록·자동화 수동관리·관계 저장/재로드 |
| FR-05~06 | Planner/Workflow | 정형 스키마, ID·권한·순차 제약, 수동 대안, 변경 충돌 |
| FR-07 | Approval/Policy | 변경 후 재승인, 권한 만료 및 회수, 불변 snapshot |
| FR-08~09 | Run/Adapter/Ingress | TECHNICAL_POC T01~T14, 두 후보 실제 결과 매칭 3회 및 안전 조건 |
| FR-10 | Run/Events | 독립 상태 축, 증거 부족/타임아웃/재시도/취소/부분 성공 |
| FR-11~16 | 범위 밖 | P1/P2, 별도 요구 검증 |

검증 순서: (a) ERD/DBML/API/WBS 검토 (b) 시험 계정과 허용 범위 승인, 실제 PoC (c) 구현 허가 후 단위/DB 통합 테스트: 타 workspace 접근, 승인 무효화, 중복/늦은 결과, 충돌·lease 만료 및 crash gap, 비용 제한 (d) 실제 연동 E2E 및 복구/장애 검증 (e) 사용자 테스트·배포 준비. 모의 adapter는 안전성 테스트에는 이용하되 실제 연동 통과 증거가 아니다. 모두 미수행. FR-08/09가 미통과여도 나머지 설계 독립 진행; P0 실제 협업 완성은 선언하지 않는다.

## 10. 공식 기술 근거 (2026-12-21)
- [React Flow](https://reactflow.dev/) — 노드 기반 편집과 MIT 라이선스.
- [PostgreSQL SELECT](https://www.postgresql.org/docs/current/sql-select.html) — SKIP LOCKED의 queue-like 사용 사례. 외부 실행 exactly-once 보장과 무관.
- [Supabase RLS](https://supabase.com/docs/guides/database/postgres/row-level-security), [Auth architecture](https://supabase.com/docs/guides/auth/architecture) — RLS 우회 역할 및 인증 구조.
- [Render pricing](https://render.com/pricing), [free limitations](https://render.com/docs/free), [Supabase billing](https://supabase.com/docs/guides/platform/billing-faq), [project pausing](https://supabase.com/docs/guides/platform/free-project-pausing) — 후보 비용과 중단 제약.
- LLM 구조화 출력 공급자 및 Go 패키지 선택은 설계 제안이며 실제 API 연동·버전 확인은 구현 전 별도 수행.

## 11. 다음
ERD/DBML/데이터 사전, API 명세, Master WBS 및 인수인계 문서는 후속 작성 완료(문서 단계). 최신 기술 선택안은 [ADR-001](ADR-001_TECH_STACK.md). 실제 구현·PoC·모델 검증 및 배포는 아직 미수행이며 최신 [STATUS.md](STATUS.md)의 다음 Gate를 따른다.
