# JuHall — ERD 및 데이터 모델 v0.1

- 2026-12-21 KST / 설계 기준선 후보. 실제 테이블 생성·마이그레이션·외부 계정 연동 미실행.
- 기준: [PRD](PRD.md), [IA](IA.md), [User Flow](USER_FLOW.md), [기술 아키텍처](TECHNICAL_ARCHITECTURE.md), [PoC](TECHNICAL_POC.md).
- 컬럼·타입·키 정본: [schema.dbml](schema.dbml). 화면 관계와 보완 제약은 본 문서, 전체 필드 조회는 [DATA_DICTIONARY.md](DATA_DICTIONARY.md). DBML은 마이그레이션 SQL이 아니다.
- P0만: 사용자 공간/카탈로그/개인 업무·자동화 기록/계획·승인/순차 실행. P1 공개·복제·중복 탐지, P2 공급자 등록·병렬/자율·구독 통합은 테이블 선생성하지 않음.

## 1. 데이터가 흐르는 구조

```mermaid
flowchart TD
 U[사용자] --> W[개인 Workspace]
 W --> AI[개인 Agent Instance]
 C[공개 Agent Product] -. 참조 .-> AI
 C --> CP[Capability / 공식 근거]
 AI --> TR[Task Record]
 AI --> AU[Automation Record]
 AI --> CN[Connection / epoch / 지원 근거]
 W --> WF[Workflow]
 WF --> V[Workflow Version]
 V --> S[Step Definition / Step Link]
 AI -. 담당 지정 .-> S
 V --> AP[Approval / Step Scope]
 CN -. 고정 연결 세대 .-> AP
 AP --> RUN[Run]
 RUN --> RS[Run Step]
 RS --> AT[Attempt]
 AT --> J[Dispatch Job]
 AT --> IE[Inbound Event]
 IE --> RE[Result]
 RE -. 검증된 결과 → 승인된 mapping .-> AT
 AT --> EV[Run Event]
```

실제 FK 전부는 DBML에 포함한다. 워크스페이스의 업무 지도는 agent/task/automation과 assignment 관계에서 계산하며 map 좌표는 기록 객체에 저장. Workflow 내부는 버전별 step 좌표와 별도 step link. 하나의 서비스에 여러 개인 역할 등록 가능, 카탈로그 없는 사용자 정의 agent도 허용.

## 2. ERD 관계 및 카디널리티

```mermaid
erDiagram
 USERS ||--o{ MEMBERSHIPS : belongs
 WORKSPACES ||--o{ MEMBERSHIPS : grants
 AGENT_PRODUCTS ||--o{ CAPABILITIES : describes
 AGENT_PRODUCTS ||--o{ CATALOG_EVIDENCE : documents
 CAPABILITIES o|--o{ CATALOG_EVIDENCE : supports
 WORKSPACES ||--o{ AGENT_INSTANCES : owns
 AGENT_PRODUCTS o|--o{ AGENT_INSTANCES : references
 AGENT_INSTANCES o|--o{ TASK_RECORDS : handles
 AGENT_INSTANCES o|--o{ AUTOMATION_RECORDS : handles
 TASK_RECORDS o|--o{ AUTOMATION_RECORDS : relates
 WORKFLOWS o|--o{ AUTOMATION_RECORDS : documents
 AGENT_INSTANCES ||--o{ CONNECTIONS : connects
 CONNECTIONS ||--o{ CONNECTION_EPOCHS : versions
 CONNECTION_EPOCHS ||--o{ CREDENTIAL_REFS : references
 CONNECTION_EPOCHS ||--o{ CONNECTION_CAPABILITIES : observes
 CAPABILITIES o|--o{ CONNECTION_CAPABILITIES : describes
 WORKSPACES ||--o{ WORKFLOWS : owns
 WORKFLOWS ||--o{ PLAN_REQUESTS : proposes
 WORKFLOWS ||--o{ WORKFLOW_VERSIONS : versions
 PLAN_REQUESTS o|--o{ WORKFLOW_VERSIONS : originates
 WORKFLOW_VERSIONS ||--o{ STEP_DEFINITIONS : defines
 STEP_DEFINITIONS ||--o{ STEP_LINKS : source
 STEP_DEFINITIONS ||--o{ STEP_LINKS : target
 AGENT_INSTANCES o|--o{ STEP_DEFINITIONS : assigned
 TASK_RECORDS o|--o{ STEP_DEFINITIONS : references
 WORKFLOW_VERSIONS ||--o{ APPROVALS : approves
 APPROVALS ||--o{ APPROVAL_STEPS : scopes
 STEP_DEFINITIONS ||--o{ APPROVAL_STEPS : fixes
 CONNECTION_EPOCHS o|--o{ APPROVAL_STEPS : binds
 APPROVALS ||--o| RUNS : authorizes
 RUNS ||--o{ RUN_STEPS : contains
 APPROVAL_STEPS ||--o| RUN_STEPS : materializes
 RUN_STEPS ||--o{ ATTEMPTS : retries
 CONNECTION_EPOCHS o|--o{ ATTEMPTS : sends
 ATTEMPTS ||--o| DISPATCH_JOBS : schedules
 CONNECTION_EPOCHS ||--o{ INBOUND_EVENTS : receives
 ATTEMPTS o|--o{ INBOUND_EVENTS : matches
 ATTEMPTS ||--o{ RESULTS : yields
 INBOUND_EVENTS o|--o{ RESULTS : proves
 RESULTS o|--o{ ATTEMPTS : feeds
 RUNS ||--o{ RUN_EVENTS : records
 WORKSPACES ||--o{ AUDIT_EVENTS : audits
 WORKSPACES ||--o{ PAYLOAD_BLOBS : protects
```

핵심 도메인 관계를 표시한 요약 ERD(모든 workspace FK, payload 참조 및 event 보조 FK는 DBML 참고). 실제 Run 1개에 특정 approval step이 중복 materialize되지 않음은 승인당 Run 1개와 Run 내 step unique로 보장.

## 3. 테이블 사전

| 테이블 | 역할 | PK | 필드 수 |
|---|---|---|---:|
| `users` | 인증 제공자 subject와 매핑되는 앱 프로필; 비밀번호 저장 안 함 | `id` | 5 |
| `workspaces` | 개인 공간; 기본 비공개 | `id` | 4 |
| `memberships` | P0 개인 소유권; 다인 협업 권한은 제외 | `workspace_id, user_id` | 5 |
| `agent_products` | 공개 카탈로그; 사용자 개인 인스턴스와 분리 | `id` | 9 |
| `capabilities` | 공식 서비스의 역량 단위 | `id` | 6 |
| `catalog_evidence` | 공식 출처별 관찰값: pricing/region/platform/function/automation/API/MCP/A2A/webhook 등 | `id` | 12 |
| `agent_instances` | 사용자가 등록한 동일 서비스의 여러 역할 또는 사용자 정의 agent | `workspace_id, id` | 12 |
| `connections` | 연동 계정·채널의 현재 epoch 및 상태; 비밀값 제외 | `workspace_id, id` | 10 |
| `connection_epochs` | 변경 불가 연결 설정 버전; 목적지 및 인증의 실제 값은 vault 참조 | `workspace_id, connection_id, epoch` | 8 |
| `credential_refs` | 연결 세대별 credential 목적·vault 참조만 보관 | `workspace_id, id` | 8 |
| `connection_capabilities` | 연결 세대별 실제 관찰 지원 등급; unknown은 false와 다름 | `workspace_id, id` | 16 |
| `task_records` | 기존 업무 기록; 실행 Task와 다른 객체 | `workspace_id, id` | 15 |
| `automation_records` | 외부 자동화 기록; JuHall scheduler가 아님 | `workspace_id, id` | 21 |
| `workflows` | 재사용 구성의 식별자; 최신 revision은 버전 번호로 조회 | `workspace_id, id` | 7 |
| `plan_requests` | 목표 기반 AI 제안의 요청/오류/사용량; 결과 초안 선택은 별도 | `workspace_id, id` | 15 |
| `workflow_versions` | 저장할 때마다 새로운 불변 설계 버전 | `workspace_id, id` | 10 |
| `step_definitions` | 버전 내 업무·담당·I/O 계약; 미할당 초안 허용 | `workspace_id, id` | 14 |
| `step_links` | 동일 버전 내 순차 전달 관계; 승인된 출력→입력 mapping | `workspace_id, id` | 6 |
| `approvals` | 단일 Run용 불변 승인 범위와 철회 메타데이터 | `workspace_id, id` | 11 |
| `approval_steps` | 단계별 승인된 실제 대상·연결 epoch·행위·데이터 범위 | `workspace_id, approval_id, step_id` | 13 |
| `runs` | 승인 버전의 한 실행; 요청 키 및 승인 재사용 방지 | `workspace_id, id` | 13 |
| `run_steps` | 실행 단위 Task; 계획 버전 및 승인 단계에 고정 | `workspace_id, id` | 9 |
| `payload_blobs` | 실행 입력·수신·결과의 암호화된 본문; 보존 만료 시 ciphertext만 제거 | `workspace_id, id` | 9 |
| `attempts` | 전송 시도별 독립 상태·실제 입력 digest·연결 epoch | `workspace_id, id` | 19 |
| `dispatch_jobs` | Postgres 영속 outbox; attempt당 job 1개 | `workspace_id, id` | 11 |
| `inbound_events` | 인증된 connection epoch에 귀속된 inbox; 미매칭/충돌 격리 | `workspace_id, id` | 15 |
| `results` | 시도별 결과 후보; canonical은 최초 검증 통과한 결과 한 개만 | `workspace_id, id` | 14 |
| `run_events` | 실행 상태 변화 근거 및 사용자 확인; append-only | `workspace_id, id` | 16 |
| `audit_events` | 권한·연결·승인·데이터 관리 감사 메타데이터 | `workspace_id, id` | 10 |

총 29개 테이블, 323개 필드, 78개 DBML FK. 수치에는 FK 중복 방지를 위한 workspace 식별자 등 복합키 필드도 포함. 독립 구현 단계는 관리·계획과 실행 영역을 분리하며 29개를 한꺼번에 생성할 필요 없다.

## 4. 보완 무결성 규칙 (SQL/서비스 구현 시 반드시 적용)

| ID | 규칙 | 적용 위치 |
|---|---|---|
| DM-01 | UUID는 불변 식별자. 모든 private entity는 workspace_id 포함 복합 PK/FK. nullable 복합 FK의 선택적 업무 식별자들은 필요한 경우 모두 null 또는 모두 non-null(필수 workspace_id 제외). workspace와 membership은 인증 주체에서 결정 | DB FK/CHECK + API/worker 권한 + RLS |
| DM-02 | P0 workspace 개인 owner 1명: active owner 부분 unique; 생성 시 workspace + owner 원자 저장, 소유권 최소 1명 및 revoked 차단. users.auth_subject는 단일 인증 issuer의 검증된 sub. migration owner와 runtime role 분리 | DB partial unique + 서비스 |
| DM-03 | 공식 claim 값과 계정 실검증 분리. support_state: supported/unsupported/unknown; source_type: official/provider_claim/user_report/unverified; 공식 확인은 URL·checked_at 필요. claim_value는 가격이면 통화/금액/주기/플랜/지역/세금 여부, 무료와 unknown 구별. 과거 evidence append-only; supersedes는 동일 claim 범위 및 기존 행만 | DB CHECK + 서비스 |
| DM-04 | 개인 기록의 source_type manual/verified_provider. provider 근거 없으면 external_state unknown. 반복 스케줄은 설명·시간대 IANA 값이며 실행 예약 없음. Task와 Automation 담당자가 별도로 있을 수 있음을 UI에서 명시. map 좌표 둘 다 있거나 모두 없음, 유한값만 | CHECK + 도메인 |
| DM-05 | agent/record/workflow 쓰기 revision 또는 명시적 If-Match/최신 버전 확인. 등록은 client 생성 UUID+동일 요청 digest 검증으로 중복 방지(완전 동일 재요청만 재사용). 문서 이름 변경이 실행 버전을 바꾸지 않도록 분리 | DB PK + 서비스 트랜잭션 |
| DM-06 | connections.status: unverified/connected/error/revoked/expired; current_epoch >=1이며 실제 connection_epochs를 참조(동일 생성 트랜잭션, PostgreSQL deferred FK로 추가). 설정·권한·목적지 변경은 새 epoch, 기존 epoch retire. vault_ref는 비밀값 아님. capability action_key는 공급자 product와 일치, custom agent는 미검증 수동 전용. verification_level null 또는 0~4, observed state unknown/verified/failed; poll/cancel/idempotency supported/unsupported/unknown. L2~4 실제 증거 필수, 만료 시 상태 재평가 | DB CHECK/FK + 서비스 |
| DM-07 | version_no·position·attempt_no·revision 양수. Workflow 행 lock 아래 max(version_no)+1, 부모 버전 일치 확인. 승인에 영향 주는 instruction, agent, 링크, mapping 등 수정은 새 불변 version. coordinate 변경도 MVP에서는 버전 생성으로 단순화. step/link insert는 version 생성 트랜잭션에서만 가능, 버전 이후 update/delete 금지(보존 정리 예외) | DB unique + 권한/서비스 |
| DM-08 | step_link 동일 version, self-link 금지; P0 승인 시 position 연속 1..N, edge N-1개, 인접 position만 predecessor→successor, 유효한 I/O mapping, cycle/branch/join 없음. 초안은 미할당 허용, 실행 승인은 전 단계 대상 지정·지원 검증 필요 | DB CHECK + 그래프 검증 |
| DM-09 | Draft/Awaiting은 version 존재 및 검토 화면 상태에서 유도(approvals에 미승인 행 없음). Approval은 승인 행위만 기록하며 expires_at > approved_at, immutable scope·version·policy snapshot(승인 당시 workflow_title 포함); revoke metadata만 1회 갱신. approval_steps는 각 step의 agent/connection/epoch/action/destination/schema mapping과 일치. manual일 때 connection/epoch null; automatic이면 둘 다 필수. 초기 step의 사용자 입력 digest 또는 이후 step의 mapping digest 필수. 고위험 행위 P0 불가 | CHECK + 트랜잭션 |
| DM-10 | approval 1개당 Run 1개(반복 실행은 새 승인), approval request_key 동일 scope만 재사용, run request_key 동일 request_digest만 재사용. 키 충돌 다른 payload는 409. 새 버전의 미사용 이전 승인은 새 Run 시작에 사용 금지. 기존 Run의 고정 버전은 자동 수정하지 않는다. 기존 승인을 명시 철회/권한 변경 시 미발송 후속 작업 차단 | unique + lock |
| DM-11 | run_step은 run의 version/approval 및 정확한 승인 step과 일치. attempt.connection/epoch는 승인 binding과 똑같아야 함; upstream_result는 바로 이전 run_step의 현재 성공 attempt의 canonical validated 자동 결과만 자동 중계 가능. input_digest는 실제 정규화 입력으로 계산. attempt 생성·job 예약·RunEvent는 원자적 | 복합 FK + 서비스 |
| DM-12 | 동일 attempt에 dispatch_job 최대 1개. queued/leased/sending/done/abandoned, lease_token 기준 fencing. 네트워크 호출은 txn 밖; 보내기 직전 sending 영속화. 보내지 않았음이 확실한 expired leased만 queue 복귀. sending 중 응답 상실은 Unknown 및 job abandoned, 입증된 공급자 멱등성·동일 키·승인 유효성 조건만 재조정 후보 | DB unique + worker |
| DM-13 | inbox event_key는 provider ID가 있으면 채널 namespace+provider ID, 없으면 인증된 connection·epoch 아래 정규화된 attempt/handoff/이벤트 유형/본문 digest 기반. 미인증은 상태 변경 금지 및 민감정보 없는 보안 감사. event_key 동일 digest는 no-op, 다른 digest는 기존 event 불변·충돌 감사 및 격리/필요시 중단. claim/reconcile txn/재처리 안전성 요구 | DB unique + ingress |
| DM-14 | results.canonical은 validated일 때만 true, **partial unique(workspace_id, attempt_id) WHERE is_canonical**. 같은 attempt/digest 중복 무시. 서로 다른 유효 결과가 오면 기존 결과 덮어쓰지 않고 conflict 기록·다음 미발송 작업 중단, 이미 외부 전송한 행위는 되돌림 보장 없음. 늦은 과거 attempt 결과는 감사만, 현재 step 성공으로 사용 금지 | partial unique + 서비스 |
| DM-15 | run_event는 append-only, actor/evidence 및 state_axis 기록, attempt_id면 run_step_id 필수, inbound_event_id면 attempt_id 필수. FK의 nullable MATCH SIMPLE 우회 금지. 승인 철회, 연결 해제, 결과 정리 등 AuditEvent는 최소 메타데이터만 | CHECK + FK + 권한 |
| DM-16 | payload_blobs는 workspace 별 암호화 AEAD와 별도 키, digest(서버 canonical JSON/바이트 정의, 저엔트로피 데이터에는 비공개 keyed digest 검토), ciphertext/retain_until; purge 시 ciphertext 제거 및 purged_at 기록. 참조 workflow/이벤트는 남되 본문 열람 불가. 민감성 높은 payload의 복호화와 접근 감사, 원문·credential·토큰 로그 금지 | 저장 계층 + retention 작업 |
| DM-17 | source_type manual/provider_authenticated 구분. 외부 증거 없는 수동 결과는 자동 L3/L4 집계·자동 중계 금지; 사용자에게 별도의 보조 전달 안내. result.state rejected/validated 등과 provider 실행 완료 상태 독립 | 정책 및 projection |
| DM-18 | API 생성·명령 idempotency의 영속 receipt 보완. create UUID의 최초 정규화 request digest 및 original resource 참조는 동일 생성 txn의 audit_events에 남긴다. retry/reconcile/verify는 resource lock 아래 action/resource/workspace/key_digest 단위 command reservation 한 개(부분 expression unique index; reserve 이벤트에만 적용), 요청 digest 및 결과 참조 기록, 별도 append-only completion event. 외부 호출 여부 미확인 시 예약을 새 발신으로 바꾸지 않음. create receipt(최초 digest와 ID의 최소 메타데이터)는 리소스 활성 및 ID 재사용 금지 유지에 필요한 기간 보존; command receipt는 활성 실행 및 최소 종료 후 24시간(잠정) 보존. 만료 또는 미확인 요청은 새 외부 발신으로 자동 재시도하지 않는다. 비밀값/원문 없음. 구체적인 보존·삭제 기간은 출시 전에 확정. 구체적인 HTTP 계약과 replay 규칙은 [API_SPEC.md](API_SPEC.md) 참조 | DB partial unique + 서비스 트랜잭션 |

DBML은 복합키/인덱스/FK 설계용이며 CHECK, partial unique, deferred FK, RLS, immutable role/trigger, lock/transaction 규칙은 위 목록에서 실제 migration과 서비스 테스트로 구현한다. 일반 FK는 RESTRICT로 설계. PostgreSQL CHECK는 여러 행의 조건(DB 그래프/승인/연결 권한)을 대체하지 못하므로 서버 검증과 트랜잭션을 결합.

## 5. 상태 전이 정본 후보

| 축·정본 위치 | 값 | 허용 전이 / 증거 |
|---|---|---|
| Approval | draft/awaiting/approved/revoked/expired(파생) | draft↔awaiting, awaiting→approved, approved→revoked/expired. 승인 기록은 approved_at이 존재할 때만. 새 조건은 새 approval |
| Run.control_state / RunStep.control_state | queued/active/paused/stopping/closed | queued→active/closed; active→paused/stopping/closed; paused→active/stopping/closed; stopping→closed. closed는 제어 종료, 외부 취소/완료 아님 |
| Attempt.dispatch_state | not_sent/queued/dispatching/delivered/unknown/failed | not_sent→queued(automatic) 또는 수동 전달 기록; queued→dispatching/failed; dispatching→delivered/unknown/failed; unknown→delivered/failed(검증된 수락/거절 근거만). 실패는 새 attempt; accepted 이후 늦은 실패 응답으로 상태 회귀 금지 |
| Attempt.external_state | unknown/running/completed/failed/cancelled | unknown→running/terminal, running→terminal, terminal 충돌은 사건 기록/검토. 정확한 run/attempt 출처 신호 필수 |
| Attempt.result_state | not_received/received/validated/rejected | not_received→received→validated/rejected; rejected 후 올바른 별개 후보가 도착하면 재검증 가능(현재 attempt·승인 유효 조건). validated canonical은 불변; 상충 후보 별도 |
| Goal assessment | unassessed/met/not_met | 사용자가 명시 판단. LLM 결과 또는 완료 신호만으로 met 설정 금지 |
| Planner | pending/running/succeeded/failed/unknown | 입력 동일 요청 키 재사용, timeout/비용 미확인의 무조건 재호출 금지. P0 bounded synchronous API 기본, 필요시 별도 lease 세부 계약 추가 |

Run 표시용 집계는 독립 축·현재 활성 attempt·각 Task의 증거 기반 projection. partial = 일부 완료/검증 결과 존재하고 나머지가 실패/미확인/중단. delivered는 전달 근거, validated는 내용 검증 근거, completed는 공급자 완료 근거; 조합 표시 허용. 사용자 중단은 stop_requested_at 및 control_state로 기록하고 실제 취소 확인 전 external.cancelled로 표시하지 않는다. 결과가 수락 ACK보다 먼저 도착해도 정확한 요청 근거를 보존하며 외부 축을 임의 추정하지 않는다.

## 6. 트랜잭션 경계 및 복구

- Save version: workflow lock → 최신 버전 조건 확인 → version, step, link 저장 → commit. 클라이언트 입력 유지, 충돌 시 409 및 최신 버전 재조회.
- Approve: 최신 버전/편집 digest와 권한·capability 검사 → 승인 및 단계별 고정 범위 저장 → commit. 중복 승인 키로 기존 승인 반환.
- Start run: 동일 승인 lock + 요청 키 확인 → run + 전체 run_steps + 첫 attempt/job + event → commit. manual은 사용자 보조 전달만, job 생성 없음. 승인 및 시작 API 분리 가능하나 승인 화면에서는 연속 흐름. 승인된 후 시작 장애는 동일 요청 키로 복구.
- Claim: 제한된 queue 전용 role/function은 job id, workspace, lease token만 반환; 실제 처리는 workspace 문맥 내에서만. 승인/연결 epoch/기한 확인 후 sending 상태와 token 기록. 외부 호출 이후 결과 반영 시 token·attempt 확인. sending 중 crash → Unknown, 실증 없는 재전송 금지.
- Ingest: 인증/tenant 식별 → inbox 예약·digest 중복 판정 → attempt/epoch/handoff/schema 검사 → result 후보 및 상태 이벤트 → 아직 현재 승인 및 predecessor valid면 다음 attempt/job 예약 → 동일 txn commit. inbox 재처리 시 successor 중복 방지(다음 step lock, 기존 attempt 확인).
- Retry: 동일 Run Step lock, 최신 attempt 및 안전한 실패 여부 확인, 현재 승인 유효·연결 동일한 경우 새 attempt_no, 새 job. 변경된 입력 범위/대상은 새 승인/새 Run. Unknown 상태 무조건 재시도 금지.
- Stop/revoke: 동일 순서의 관련 row lock으로 stop flag/revoke 기록, 가능한 미발송 job 방지. 이미 외부 경계에 나간 호출은 실제 취소/미확인 별도 증거. 완료 시각/이벤트 역전은 외부 event time만으로 판단하지 않음.

## 7. 데이터 보존 및 접근 (잠정 정책)

- katalog: published_at 존재 및 archived_at 없음 조건으로 읽기 공개. evidence공개 데이터에는 개인 계정/연결 정보 미포함. 운영자 카탈로그 쓰기 별도 role.
- 개인 workspace, 계획·업무·사용량 및 실행 결과 비공개. 브라우저 직접 DB 접근, credential 조회, queue claim 불허. private schema/Data API 미노출. PostgreSQL RLS tenant 검증 및 membership 서버 검사. 조회/생성/수정/삭제 대상 owner 권한 필수.
- Agent 삭제: archive 처리, 연결 revoke/epoch retire, 향후 dispatch 중지, 업무/자동화 담당 해제(또는 재배정), 승인된 이전 버전/Run 참조는 불변. 과거 버전의 표시 이름·역할은 승인 scope_snapshot에, workflow_title은 policy_snapshot에 승인 당시 값 보관. Workflow/record 삭제도 우선 archive; 외부 서비스 삭제 의미 아님.
- 보관 초안(운영 전 승인 필요): 실행 원문 기본 30일, 운영 메타데이터 기본 90일, private catalog/업무/설계 기록은 사용자 유지 또는 삭제까지. 활동 기간·계정 삭제·법적 요구 및 백업 보존은 출시 이전 확정. 사용자 삭제 요청은 archive와 영구 제거를 구별하고 연관 본문·백업 만료·키 삭제 설명. Vault secret은 철회 시 바로 폐기 또는 외부 토큰 철회, 참조/metadata만 최소화. payload purge 이후 중계 재개 불가: 새 입력/승인 필요.
- 구조적 RLS·암호화·삭제 테스트 없이 보안 검증 완료로 판단하지 않음. 감사 actor ID나 hash도 개인 식별 가능 정보로 관리.
- 비용 한도: plan_requests 토큰 사용량·상태와 run audit로 제한 가능성 검토, 초기 global/workspace rate limit 및 모델 API 사용량 제한은 설정으로 관리. 동시 요청 비용 상한·정산 ledger는 실제 모델 비용 조건 확인 후 확정, P2 구독 통합과 별개.

## 8. PRD / IA / 구현 추적

| 요구사항 | 데이터 | 주요 화면 |
|---|---|---|
| FR-01 | agent_products/capabilities/catalog_evidence | IA-07~09 |
| FR-02 | agent_instances/connections/connection_capabilities | IA-05/06/15 |
| FR-03/04 | task_records/automation_records/agent_instances 및 workflow_versions/steps/links | IA-01/03/10/11 |
| FR-05/06 | plan_requests/workflows/workflow_versions/step_definitions/step_links | IA-01/02/03 |
| FR-07 | approvals/approval_steps | IA-04 |
| FR-08/09 | runs/run_steps/attempts/dispatch_jobs/inbound_events/results/payload_blobs | IA-04/13/15 |
| FR-10 | run_events, 4개 독립 상태, audit_events | IA-12/13 |

## 9. 검증 계약

| ID | 전제 → 행동 | 관찰 기준 |
|---|---|---|
| D01 | workspace A 사용자 → B ID로 읽기/변경/연결 삽입 | API/RLS/FK 차단, B 데이터 노출·변경 0 |
| D02 | 사용자 정의 agent와 동일 제품 두 역할 → 등록 | 각각 고유 instance, 공식 카탈로그 덮어쓰기 0 |
| D03 | 외부 반복 업무 기록 → 수정/삭제 | 지도 갱신, 실제 외부 호출 0 |
| D04 | v1 승인 → v2 변경 → v1 승인으로 v2 시작 | 차단, 이전 Run snapshot 불변 |
| D05 | 동일 승인·실행 요청 동시 2회 | approval/run/job 각 1, 다른 payload 키 충돌 거부 |
| D06 | 타 버전 step/link, cycle/branch → 승인 | 연결 FK 또는 그래프 검증 거부 |
| D07 | 연결 epoch 변경/철회 후 다음 job | 발신 0, 근거 있는 이전 결과 유지 |
| D08 | worker claim 경합, 전송 전 장애 | 1개 lease만 유효; 미발송 확정 시 회수 |
| D09 | sending 후 crash/timeout | Unknown, 자동 재전송 0(미검증 idempotency) |
| D10 | 동일 정상 inbound 이벤트 2회 또는 역순 ACK | canonical 1, successor 1, 상태 회귀 0 |
| D11 | 다른 workspace/epoch/attempt 또는 충돌 결과 | 격리, 기존 결과 불변, 후속 자동 발신 0 |
| D12 | 실패 후 새 attempt, 이전 attempt 지연 결과 | 이전 성공 보존, 늦은 결과가 현재 실행을 변경하지 않음 |
| D13 | 수동으로 복사한 결과 등록 | manual 증거, L3/L4 자동 전송 및 집계 0 |
| D14 | 결과 수신 중 승인 철회/중단 | 후속 미발송 작업 0; 이미 전송한 업무의 취소 확인 없는 Cancelled 금지 |
| D15 | 만료된 본문 purge / agent archive | 원문 복호화 불가, 실행 참조 유지, 새 연결/실행 제한 |
| D16 | 카탈로그 근거 없음·미확인 | unsupported/무료/실연동 가능으로 임의 표시하지 않음 |

D01~D16 실제 DB 및 앱 테스트 NOT_RUN. PoC T01~T14와 별도. DBML 생성 시 구조 검수: 29 테이블, 78 FK의 대상/컬럼 타입/컬럼 수/PK 또는 UNIQUE 대상 및 tenant 복합키 검사 오류 0; 323 필드의 중복 명명·인덱스 필드 존재 검사 오류 0. DBML 전용 파서/SQL 변환/DB 적용은 미실행. 동적 제약과 부하·권한은 실행 테스트 필요.

## 10. 근거 및 다음 단계
- [DBML Syntax](https://dbml.dbdiagram.io/docs/) — ERD 모델링, 복합 관계와 인덱스 구문.
- [PostgreSQL constraints](https://www.postgresql.org/docs/current/ddl-constraints.html) — 복합 FK와 unique/check 제약 및 삭제 관계.
- 상세 API 계약: [API_SPEC.md](API_SPEC.md), [openapi.json](openapi.json). API v0.1은 기존 29개 테이블/필드/FK를 변경하지 않고 DM-18 보완 제약을 추가했다. 실제 migration/보안/실행 미검증. 이후 Master WBS, 구현 인계. FR-08/09 실제 연동은 PoC 이전 착수 불가; 제품 구현·배포는 여전히 미착수.
