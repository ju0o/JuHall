# JuHall — API 명세 및 실행 계약 v0.1

- 기준일: 2026-12-21 KST / 설계 후보. 구현·서버 배포·외부 발신·실제 API QA 미수행.
- 기반: [PRD](PRD.md), [IA](IA.md), [User Flow](USER_FLOW.md), [기술 아키텍처](TECHNICAL_ARCHITECTURE.md), [데이터 모델](DATA_MODEL.md), [DBML](schema.dbml), [기술 PoC](TECHNICAL_POC.md).
- 기계 판독 요청/응답 계약: [openapi.json](openapi.json) (OpenAPI 3.1.1; JSON). 본 문서는 상태·트랜잭션·보안·예외·검증 정본 후보; OpenAPI는 전송 형식 정본 후보. 서로 충돌 시 제품 요구와 데이터 제약을 우선 대조해서 둘을 수정한다.
- 범위: P0 FR-01~10. P1/P2 공개·템플릿·개발사 등록·자율/병렬·구독·scheduler 제외. 실제 외부 adapter 경로·권한·인증 사양은 T01~T14 PoC 통과 전 확정하지 않는다.

## 1. API 경계와 흐름

```mermaid
sequenceDiagram
  participant U as Browser
  participant J as JuHall Go API
  participant D as PostgreSQL
  participant W as Run Worker
  participant A as Provider Adapter
  U->>J: POST plans (명령 아닌 초안)
  J->>D: plan request 예약/결과 저장
  J-->>U: Plan draft/status
  U->>J: POST versions (If-Match)
  J->>D: 불변 version 생성
  U->>J: POST review (입력/대상/기한)
  J-->>U: scope 검토, eligible/token
  U->>J: POST approvals (Idempotency-Key)
  J->>D: approval + approval steps
  J-->>U: 201 승인 (아직 실행 안 함)
  U->>J: POST runs (Idempotency-Key)
  J->>D: run + steps + first attempt/job
  J-->>U: 202 내부 접수
  W->>D: lease + 권한/승인 재검사
  W->>A: 검증된 채널만 전송
  A-->>W: 수락/실패/unknown 근거
  A-->>J: 인증/매칭된 결과 (PoC 필요)
  J->>D: inbox, result, event, next job 원자 저장
  U->>J: GET run, events, results
  J-->>U: 독립 상태 + 근거
```

상대 경로 /api/v1 사용. 웹 정적 자산/서버 동일 origin 우선, 실제 hostname 없음. 사용자 API는 REST/JSON. 내부 worker/adapter는 Go 모듈 호출을 우선하며 마치 외부 HTTP API가 존재하는 것처럼 구현하지 않는다. 게이트된 공급자 ingress는 별도 제한 endpoint로 후속 명세.

## 2. 공통 계약

- 인증: Bearer JWT. 서버는 서명/issuer/audience/exp 검증, 사용자의 active membership을 조회하여 workspace context 설정. client의 workspaceId는 locator일 뿐 권한 증거가 아님. 사용자 ID/소유권/외부 인증 근거를 body에서 받지 않음. 공개 GET catalog만 사용자 인증 불필요(health도 공개 최소 응답). 로그인 및 Auth 토큰 갱신·비밀번호 흐름은 인증 공급자 책임. 세션 bootstrap은 사용자 row lock 아래 최초 개인 공간+owner를 원자 생성; 팀·조직 단위 공동 작업공간은 P0 범위 밖.
- 접근: 다른 workspace 또는 없는 자원은 404(존재 여부 비노출); 본인 영역에서 정책상 거부는 403. RLS 및 복합 FK 별도 적용. connection secrets/vault_ref, provider request 원문, private payload를 일반 목록/로그에 내보내지 않음. 필요한 사용자의 결과 본문 조회만 접근 감사, Cache-Control: no-store. 공개 카탈로그에는 source_url/checked_at/claim scope.
- 성공: 단일 자원 JSON, 목록 {items,next_cursor}. 201=자원 생성 또는 동일 요청 재사용, 202=JuHall 내부 요청 접수. 외부 수락/완료 보장 아님. 오류 JSON {error:{code,message,trace_id,retryable,field_errors?}}. X-Request-Id 서버 생성; retryable은 해당 오류 복구에 따라 설정하며 외부 업무 재전송 허가가 아님.
- Pagination: limit 1~100(기본 50), opaque next_cursor; resource scope/필터+정렬키와 무결성 검증. 일반 시간순 목록 created_at,id DESC, catalog name,id ASC, events created_at,id ASC; versions version_no DESC. cursor가 다른 scope/필터이면 400. 페이지 간 갱신으로 중복 가능하므로 UI에서 id 기준 병합, refresh로 신규 항목 재조회. 전체 map은 단일 스냅샷, 총 활성 agent/task/automation 500 노드 잠정 상한(쓰기 시 lock 검사, 기존 초과 데이터는 422/수정·정리 안내; 임의 잘림 없음).
- 동시성: GET detail의 강한 opaque ETag → PATCH/DELETE/POST versions의 If-Match. revision 또는 workflow 최신 버전+updated_at/metadata digest로 계산, SQL lock과 일치 검증. body base_version_id 확인. 428 없거나 412 불일치; * 허용 안 함. UI는 변경 전 초안 유지/최신 읽기. 명시 null은 nullable 필드만 해제. 누락은 기존값 유지. 신규 저장 요청은 client UUID; 실제 update에서는 DB의 값 재조회. Version 저장 후 최신 Workflow GET으로 ETag 갱신.
- Idempotency-Key: 16~128자 opaque, 의도마다 신규 키, 동일 본문·사용자·workspace·operation에서만 재사용. plan/approval/run은 기존 DB request_key+input/scope/request_digest 사용. 같은 키 다른 정규화 body/대상은 409 IDEMPOTENCY_CONFLICT. create agent/task/automation/workflow/version/connection은 client UUID + 원래 생성 요청 digest를 동일 txn의 audit receipt에 저장. 이후 변경된 객체도 최초 digest와 비교; archive된 ID 재사용 금지. create receipt의 최소 digest/ID는 리소스 활성 및 ID 재사용 금지 유지에 필요한 기간 보존한다. 성공 응답 유실 후 createVersion 재전송은 소유권·동일 원래 본문 검증 후 기존 생성 결과 반환(새 version 생성/If-Match 재실행 없음).
- retry/reconcile/verify 중복: resource lock 아래 audit command reservation을 (workspace, action, resource, key digest) 단일 수용하고 요청 digest 및 새 attempt/result 참조를 남긴다. 원래 요청 수락 이후 리플레이는 현재 저장 결과 조회; 외부 요청은 재발행하지 않는다. audit append-only 예약/완료 이벤트 분리. 활성 실행 및 최소 종료 후 24시간(잠정) receipt 유지. 키 재사용 금지; 운영 기록 보존 이내 replay guarantees, 기간 만료된 과거 attempt ID는 최신 상태 조건으로 차단. receipt 만료 또는 불확실한 외부 수락은 새 발신의 근거가 아니며 보존·삭제 기간은 출시 전에 확정. 취소/승인철회 최초 반영만, 같은 요청 반복은 읽기성 현재 상태 반환. 수동 결과 attempt+payload digest 중복 제거. 이 보완 무결성 규칙은 DATA_MODEL에 DM-18로 추가.
- 입력: JSON only, 선언된 필드 외 거절(동적 payload/schema 제외). null 의미 명확화. 본문 최대 256 KiB, 최초/수신/수동 payload JSON object 64 KiB, 최대 step 50개, mapping 50개/edge, map 500 노드, attempts 3개/step(전부 잠정 초기 보호값). bounded planner timeout 후보 20초, review token TTL 후보 5분, 승인 만료는 최대 24시간 제안. UTF-8/정규화·해시 규칙과 실제 비용/타임아웃은 구현 전 검증. arbitrary URL·외부 JSON Schema ref·스크립트/eval·임의 template 실행 금지. 단순 schema subset(type/properties/required/items/enum/const/additionalProperties 및 크기·범위 제약), nesting depth 8 후보, 제한적 JSON pointer mapping만.
- 폴링: active run 상세 2~5초 후보, backoff/Retry-After·브라우저 비활성 시 중단, terminal/중단 시 일반 polling 종료; 사용자 명시 재조회 유지. GET은 DB 기록 조회만, provider 조회를 숨겨서 실행하지 않음. 결과 데이터 최초/갱신 상태가 없는 오류와 빈 목록을 구별. 실제 수치 실측 후 조정.
- 예산·권한: 모델 호출 및 provider 외부 효과 발생 이전에 사용 한도/연동 상태/승인 확인. 모델 API billing 및 공급자 인증 방식 확정 전 실제 호출 금지. 개인 이메일·파일·결제·게시·삭제·예약 등 고위험 자동 실행 P0 제외. API 명세에서 외부 자격증명 입력/임의 URL 설정 경로 미제공.

## 3. 전체 API 목록

모든 경로는 /api/v1 기준. 실제 로직은 구현되지 않았으며, 54개 동작을 모두 동일 일정에 구현하겠다는 뜻도 아님. 요청/응답 schema 세부 필드는 OpenAPI 참조.

| 영역 | Method & path | operationId | Body → 응답 | FR |
|---|---|---|---|---|
| System | `GET /health` | `health` | — → 200 `Health` | 운영 |
| Workspace | `POST /session/bootstrap` | `bootstrapSession` | — → 200 `Me` | FR-02 |
| Workspace | `GET /me` | `getMe` | — → 200 `Me` | FR-02 |
| Workspace | `GET /workspaces/{workspaceId}` | `getWorkspace` | — → 200 `Workspace` | FR-02 |
| Workspace | `PATCH /workspaces/{workspaceId}` | `updateWorkspace` | `WorkspacePatch` → 200 `Workspace` | FR-02 |
| Catalog | `GET /catalog/agents` | `listCatalogAgents` | — → 200 `ProductsPage` | FR-01 |
| Catalog | `GET /catalog/agents/{productId}` | `getCatalogAgent` | — → 200 `ProductDetail` | FR-01 |
| Registry | `GET /workspaces/{workspaceId}/agents` | `listAgents` | — → 200 `AgentsPage` | FR-02, FR-04 |
| Registry | `POST /workspaces/{workspaceId}/agents` | `createAgent` | `AgentCreate` → 201 `Agent` | FR-02, FR-04 |
| Registry | `GET /workspaces/{workspaceId}/agents/{agentId}` | `getAgent` | — → 200 `Agent` | FR-02, FR-04 |
| Registry | `PATCH /workspaces/{workspaceId}/agents/{agentId}` | `updateAgent` | `AgentPatch` → 200 `Agent` | FR-02, FR-04 |
| Registry | `DELETE /workspaces/{workspaceId}/agents/{agentId}` | `archiveAgent` | — → 200 `MutationReceipt` | FR-02, FR-04 |
| Registry | `GET /workspaces/{workspaceId}/tasks` | `listTasks` | — → 200 `TasksPage` | FR-03, FR-04 |
| Registry | `POST /workspaces/{workspaceId}/tasks` | `createTask` | `TaskCreate` → 201 `Task` | FR-03, FR-04 |
| Registry | `GET /workspaces/{workspaceId}/tasks/{taskId}` | `getTask` | — → 200 `Task` | FR-03, FR-04 |
| Registry | `PATCH /workspaces/{workspaceId}/tasks/{taskId}` | `updateTask` | `TaskPatch` → 200 `Task` | FR-03, FR-04 |
| Registry | `DELETE /workspaces/{workspaceId}/tasks/{taskId}` | `archiveTask` | — → 200 `MutationReceipt` | FR-03, FR-04 |
| Registry | `GET /workspaces/{workspaceId}/automations` | `listAutomations` | — → 200 `AutomationsPage` | FR-03, FR-04 |
| Registry | `POST /workspaces/{workspaceId}/automations` | `createAutomation` | `AutomationCreate` → 201 `Automation` | FR-03, FR-04 |
| Registry | `GET /workspaces/{workspaceId}/automations/{automationId}` | `getAutomation` | — → 200 `Automation` | FR-03, FR-04 |
| Registry | `PATCH /workspaces/{workspaceId}/automations/{automationId}` | `updateAutomation` | `AutomationPatch` → 200 `Automation` | FR-03, FR-04 |
| Registry | `DELETE /workspaces/{workspaceId}/automations/{automationId}` | `archiveAutomation` | — → 200 `MutationReceipt` | FR-03, FR-04 |
| Registry | `GET /workspaces/{workspaceId}/map` | `getWorkspaceMap` | — → 200 `Map` | FR-04 |
| Connection | `GET /workspaces/{workspaceId}/connections` | `listConnections` | — → 200 `ConnectionsPage` | FR-02, FR-08, FR-09 |
| Connection | `POST /workspaces/{workspaceId}/connections` | `createConnectionDraft` | `ConnectionCreate` → 201 `Connection` | FR-02, FR-08 |
| Connection | `GET /workspaces/{workspaceId}/connections/{connectionId}` | `getConnection` | — → 200 `Connection` | FR-02, FR-08, FR-09 |
| Connection | `POST /workspaces/{workspaceId}/connections/{connectionId}/verify` | `verifyConnection` | `ConnectionVerify` → 200 `Connection` | FR-08, FR-09 |
| Connection | `DELETE /workspaces/{workspaceId}/connections/{connectionId}` | `revokeConnection` | — → 200 `Connection` | FR-02, FR-08, FR-10 |
| Workflow | `GET /workspaces/{workspaceId}/workflows` | `listWorkflows` | — → 200 `WorkflowsPage` | FR-04, FR-06 |
| Workflow | `POST /workspaces/{workspaceId}/workflows` | `createWorkflow` | `WorkflowCreate` → 201 `Workflow` | FR-04, FR-05, FR-06 |
| Workflow | `GET /workspaces/{workspaceId}/workflows/{workflowId}` | `getWorkflow` | — → 200 `Workflow` | FR-04, FR-06 |
| Workflow | `PATCH /workspaces/{workspaceId}/workflows/{workflowId}` | `renameWorkflow` | `WorkflowPatch` → 200 `Workflow` | FR-06 |
| Workflow | `DELETE /workspaces/{workspaceId}/workflows/{workflowId}` | `archiveWorkflow` | — → 200 `MutationReceipt` | FR-06 |
| Planner | `POST /workspaces/{workspaceId}/plans` | `generatePlan` | `PlanCreate` → 200 `Plan` | FR-05 |
| Planner | `GET /workspaces/{workspaceId}/plans/{planId}` | `getPlan` | — → 200 `Plan` | FR-05 |
| Workflow | `GET /workspaces/{workspaceId}/workflows/{workflowId}/versions` | `listWorkflowVersions` | — → 200 `VersionsPage` | FR-06, FR-07 |
| Workflow | `POST /workspaces/{workspaceId}/workflows/{workflowId}/versions` | `createWorkflowVersion` | `VersionCreate` → 201 `Version` | FR-06, FR-07 |
| Workflow | `GET /workspaces/{workspaceId}/workflows/{workflowId}/versions/{versionId}` | `getWorkflowVersion` | — → 200 `Version` | FR-06, FR-07 |
| Approval | `POST /workspaces/{workspaceId}/workflows/{workflowId}/versions/{versionId}/review` | `reviewVersion` | `ReviewInput` → 200 `Review` | FR-07, FR-08 |
| Approval | `POST /workspaces/{workspaceId}/workflows/{workflowId}/versions/{versionId}/approvals` | `approveVersion` | `ApproveInput` → 201 `Approval` | FR-07 |
| Approval | `GET /workspaces/{workspaceId}/approvals/{approvalId}` | `getApproval` | — → 200 `Approval` | FR-07 |
| Approval | `POST /workspaces/{workspaceId}/approvals/{approvalId}/revoke` | `revokeApproval` | `StopInput` → 200 `Approval` | FR-07, FR-10 |
| Run | `GET /workspaces/{workspaceId}/runs` | `listRuns` | — → 200 `RunsPage` | FR-10 |
| Run | `POST /workspaces/{workspaceId}/runs` | `startRun` | `RunCreate` → 202 `Run` | FR-07, FR-08, FR-09, FR-10 |
| Run | `GET /workspaces/{workspaceId}/runs/{runId}` | `getRun` | — → 200 `Run` | FR-10 |
| Run | `GET /workspaces/{workspaceId}/runs/{runId}/events` | `listRunEvents` | — → 200 `EventsPage` | FR-10 |
| Run | `GET /workspaces/{workspaceId}/runs/{runId}/results` | `listRunResults` | — → 200 `ResultsPage` | FR-09, FR-10 |
| Run | `GET /workspaces/{workspaceId}/runs/{runId}/results/{resultId}` | `getRunResult` | — → 200 `ResultDetail` | FR-09, FR-10 |
| Run | `POST /workspaces/{workspaceId}/runs/{runId}/cancel` | `stopRun` | `StopInput` → 202 `Run` | FR-10 |
| Run | `PATCH /workspaces/{workspaceId}/runs/{runId}/assessment` | `assessRun` | `AssessmentInput` → 200 `Run` | FR-10 |
| Run | `POST /workspaces/{workspaceId}/runs/{runId}/steps/{runStepId}/retry` | `retryRunStep` | `RetryInput` → 202 `Run` | FR-08, FR-09, FR-10 |
| Run | `POST /workspaces/{workspaceId}/runs/{runId}/steps/{runStepId}/reconcile` | `reconcileRunStep` | `ReconcileInput` → 200 `Run` | FR-08, FR-10 |
| Manual | `POST /workspaces/{workspaceId}/runs/{runId}/steps/{runStepId}/manual-handoff` | `prepareManualHandoff` | `ManualPrepare` → 200 `ManualHandoff` | FR-07, FR-08, FR-10 |
| Manual | `POST /workspaces/{workspaceId}/runs/{runId}/steps/{runStepId}/manual-results` | `recordManualResult` | `ManualResultInput` → 201 `ResultSummary` | FR-09, FR-10 |

`verifyConnection/reconcileRunStep` 명시적으로 PoC-gated. `reviewVersion/approveVersion/startRun/retryRunStep` 내 자동 연동 branch도 같은 gate 적용. 수동 관리·계획 저장·승인과 독립. 실제 공급자 수신 endpoint와 credential OAuth/callback 경로는 **미정**이며 OpenAPI 사용자 라우트에 포함하지 않음.

## 4. 데이터 정합성과 주요 정상 시나리오

### A. Registry/Map — FR-01~04
- Agent create는 catalog product 선택 또는 null(사용자 정의). agentPatch에서 product 교체는 금지; 다른 제품이면 새 instance. map position은 DB map_x/y와 양방향 변환, 둘 다 있거나 둘 다 null. source_type manual을 서버가 지정; 외부 provider 상태/출처를 사용자가 위조 입력할 수 없음.
- Task record status(active/done/paused), Automation record status(active/paused/inactive), trigger(scheduled/event/manual/other), external state(unknown/enabled/disabled/error)는 초기 UI enum 제안. 외부 근거 없으면 unknown 고정. 이름/주기/기록 삭제는 외부 schedule 생성·변경·취소 아님.
- agent 삭제 전에 연관 활성 Task/Automation 재배정/해제 안내. 기록 archive 성공 이후 연결 revoke 및 새 dispatch 차단, 실행 당시 스냅샷 불변. 삭제 API는 영구 계정 삭제 기능이 아님. 계정/개인정보 영구 삭제 정책 및 endpoint 출시 전 별도 확정 필요.
- catalog 목록의 q는 공개 제품명·공급자 또는 근거 있는 공개 업무 역량/연결 방식의 이름·키 검색에 사용한다. 미확인 역량을 지원되는 기능처럼 검색 결과에 표시하지 않는다. catalog detail은 현재 공개 claim/출처/checked_at 조회. `claim_value` 가격 객체는 amount/currency/interval/plan/region/tax 등 근거 범위 표현, 확인되지 않은 필드는 null/unknown, 무료는 근거가 있는 amount=0만. 증거 수가 제한 초과하면 운영자 검토/출처 분할 필요; silently truncate 금지.
- connections.account_label, destination_label은 비밀/실제 endpoint가 아닌 표시용 별칭(channel_config의 허용된 안전 필드에서 파생); account_ref 등 내부 식별자는 서버 생성. 연결 초기화 상태 unverified. 실제 OAuth·vault 저장·공급자별 계정 binding은 PoC 이후 보완. 공개 사용자 API에 raw API key/URL 입력 없음.

### B. Planner/Workflow — FR-05/06
1. workflow 골격 생성 → goal/허용된 개인 agent IDs로 generatePlan(옵션: 수동으로 편집) → AI 결과는 PlanDraft일 뿐. 선택된 개인 정보 최소화, credential/원본 실행 결과 제외.
2. 모델 호출 전 plan_requests row 예약 후 txn 밖에서 호출, 성공/실패/unknown 기록. 동일 키 POST 또는 GET으로 상태 확인. 실패라도 goal과 기존 version 유지, 사용자가 새 요청 의도를 명시하면 새로운 key. 호출 여부 불명/timeout에서 동일 키는 재호출 안 함. model 응답 스키마/ID/mapping 검증. 모델 요청 가능 공급자 없으면 실제 호출하지 않음.
3. createWorkflowVersion은 client_step_key를 새 서버 Step UUID로 매핑, 링크는 같은 요청의 키만 사용. base_version_id null은 최초 저장만, 현재 최신과 일치해야 함. draft에서 미할당 Agent/미지원 연결 허용; 중복 step key/position, 다른 workspace, 자기 참조, cycle, 범위 밖 링크, nonfinite coordinate, 알 수 없는 mapping은 저장 거부. 순차 후보에는 branch/join 금지, 승인은 반드시 완전한 선형 체인. 무편집으로 AI 결과를 그대로 저장 시 origin ai, 변경한 AI 초안 ai_edited, 수동 manual. 서버 판정, 사용자 임의 지정 금지.
4. 기존 Workflow version은 UPDATE/DELETE 대상 아님. 이름과 기록 archive는 버전과 별개. 기존 승인 Run에는 고정 버전 유지. 새 Run 시작에 최신이 아닌 unused approval 사용 금지. 승인된 plan의 기존 위치 이동도 P0에서는 새 버전.

### C. Review/Approval — FR-07
- review body는 모든 step의 connection_id/epoch binding, initial_input, expires_at. 수동 연결은 null/null; automatic은 검증된 현재 connection epoch와 동일 agent/action이 필요. 공급자 전송 L2, 자동 결과 중계에는 L3 및 실제 조합별 L4 PoC 증거 확인. 새 목표/데이터/행위/수신처는 자동 보정하지 않고 재검토.
- 첫 step input schema, 각 edge input_mapping/output schema, 데이터 최소화, 연결 endpoint 신뢰 및 승인 만료, 위험 행위 차단을 검증한다. 미지원 또는 PoC 미통과 시 eligible=false 및 blocking_reasons, review_token=null.
- eligible인 경우 정규화된 version/content hash, 요청자/workspace, 각 step 대상/연결 epoch/action/mapping/schema/destination digest, 정책 revision, initial input digest, expires_at를 짧은 유효 무결성 토큰으로 연결. 서버 생성 서명/검증; token에 비밀값/원문 넣지 않으며 검토 결과에서 사용자에게 대상/정보 범위를 보여줌. 구현 라이브러리·키 관리 추후 선택. 토큰은 실행 권한 아님.
- approve는 review 동일 본문+review_token, Idempotency-Key. 토큰 및 현재 상태 다시 계산·검증 후 approval scope와 각 승인 step 불변 저장. 최초 동일 성공 키 재호출은 기존 approval 반환(만료 뒤에도 이전 승인 조회일 뿐 새 실행 불허). 승인 하나당 Run 하나. 같은 version 반복 실행은 새 승인.
- 승인에는 initial_input 원문 저장 안 함. 최초 입력 digest만 고정, startRun에서 사용자 요청이 정확한 입력 재제출(화면에서 유지하거나 다시 입력); 서버 digest 대조, Run 생성과 암호화 payload 저장. 목적지의 실제 값은 서버 vault 관리, 변경하면 새 connection epoch. 수동 후 자동 단계는 승인 단계에서 차단; 수동 선택은 새 version으로 변경.

### D. Run/Adapter — FR-08/09/10
- RunSummary.workflow_title은 해당 승인 시점 policy_snapshot의 불변 제목으로 반환한다. Attempt.upstream_result_id는 같은 Run의 검증된 선행 결과를 소유자에게 연결(없으면 null)한다. JuHall attempt/result ID로 추적하며 raw provider_request_ref/credential/원문은 노출하지 않는다. RunEvent.evidence_type/detail_redacted는 확인 근거의 종류·시각 및 안전한 요약만 표시, 외부 인증 자체를 대체하지 않는다.
- startRun: 승인/기한/최신 version/connection epoch/권한과 입력 digest 확인 → run, 모든 run_steps, 처음 attempt 및 automatic인 경우 job, payload, RunEvent를 한 transaction에 저장. 동일 승인에 다른 키로 Run 추가 생성 금지. 202 = 내부 queued.
- Worker: lease, 해당 attempt에 대한 정책 재검사, sending 기록 후 외부 호출. 내부 normalized DispatchEnvelope은 서버 생성. provider adapter의 ACK가 전달 수락 근거일 때만 delivered로 저장. 요청 이후 응답 소실 unknown, 입증된 멱등성 경로가 없으면 재발송 금지.
- Ingress: 공급자 실제 인증(공식 서명/토큰 등 PoC 이후 확정), connection/epoch와 attempt/handoff 식별, replay/크기/시간 제한, schema 검사. 외부 요청에서 "provider_authenticated" 표시를 받는다고 신뢰하지 않음. 검증 이후 서버만 VerifiedInboundEvent 생성. event_key/digest 중복·충돌은 DM-13~14; 같은 attempt의 canonical 검증 결과 한 개. 수신 후 승인된 mapping을 서버에서 실행, 새 successor attempt/job를 같은 transaction에 예약. 외부 완료는 별도 자료가 있을 때만 completed.
- 목적지/데이터/epoch/승인 만료 또는 철회, 멈춤 상태는 이후 dispatch 차단. 결과 도착이 ACK보다 빠르면 정합한 결과 보존, 늦은 ACK가 상태를 퇴행시키지 않음. 이전 시도의 늦은 결과 및 타 workspace/event 충돌은 격리.
- retry는 현재 expected_attempt_id가 명시 실패/안전한 재시도 조건 충족할 때만 새 attempt_no. 자동 retry는 P0 기본 비활성, user action required; 최대 3 attempts 제안. 사용한 승인 범위/입력/대상 변경은 새 승인/Run. receipt 예약 후 응답 미확인이면 같은 키 재전송은 현재 저장 결과 조회. 공급자 read-only 상태 조회가 확인되었을 때만 reconcile. 상태 조회가 불가하면 unknown 유지.
- cancel은 JuHall 미발송 작업 중단, 이미 외부 경계에 나간 호출은 adapter 지원 및 실제 외부 취소 신호 없으면 unknown/stop_requested. 승인철회도 외부 취소/원래 작업 제거 아님. Run control_state closed는 후속 작업 종료 의미. 표시 상태는 독립 축에서 projection: 외부 완료 증거 없는 결과 검증은 validated+external unknown, 성공과 실패 혼재 partial, 사용자 중단 stopped/partial; cancelled는 외부 취소 실제 확인 및 미해결/부분 성공 구분. completed는 필수 외부 완료/결과 근거가 충족되어야 함. goal_assessment는 사람의 판단으로 별도.
- 수동: 승인된 step의 manual-handoff 요청에서 서버가 프롬프트·필요 최소 입력 반환, 첫 attempt 존재하면 재사용. 두 번째 manual step은 predecessor의 검증 가능한 수동/자동 결과 및 현재 승인된 mapping 확인 후 사용자의 명시 요청으로만 처음 attempt 생성. 사용자 직접 복사/전송은 외부 전달 ACK가 아님. manual-results는 현재 수동 attempt의 결과 등록·스키마 검사(source=manual); 정형 값 검증 가능해도 L3/L4 자동 성공 집계/자동 중계 금지. 수동 전송 확인을 provider running/completed로 위장하지 않음. manual evidence의 완료 표시는 수동 결과 검증 + 외부 미확인, goal_assessment 별도.

### E. Provider adapter 계약 (내부 타입, 외부 API 아님)
| 계약 타입 | 목적 | 제한 |
|---|---|---|
| DispatchEnvelope | 승인된 run/attempt/connection epoch/행위/입력/기한 고정 | JuHall 서버에서만 생성; provider 실제 wire request로 변환 |
| AdapterAck | delivered/failed/unknown + 공식 근거 | HTTP 200, 이메일 접수만으로 completed 금지 |
| VerifiedInboundEvent | 인증 이후 normalized event/매칭·digest | 원문 sender 필드 또는 임의 external workspace_id로 인증하지 않음 |

Grok Bot webhook→MCP 결과 제출, dot 소유자 이메일 공식 경로는 실제 PoC 후보. `/providers/{provider}/events`는 이전 기술 아키텍처의 가칭일 뿐이며, PoC 이후 provider별 별도 인증·수신 계약 확정 전 공개 OpenAPI에 넣지 않는다. MCP 도구/메일/공식 API/A2A 등 서로 다른 형태를 강제로 동일 외부 API로 취급하지 않는다. 포맷/credential/권한, ingress auth, 요청 매칭, 수락·결과 수신, 재처리 검증은 T01~T14 기준.

## 5. 오류/복구 계약

| HTTP | 대표 code | 클라이언트 동작 |
|---|---|---|
| 400 | INVALID_REQUEST | 구문/커서 오류; 필드 수정, 자동 재전송 금지 |
| 401 | UNAUTHENTICATED | 인증 갱신/로그인. 기존 입력 보존, 새 외부 실행 금지 |
| 403 | FORBIDDEN | 권한/정책 안내 |
| 404 | NOT_FOUND | 없음 또는 권한 없는 리소스; 이전 화면 복귀 |
| 409 | CONFLICT, IDEMPOTENCY_CONFLICT, APPROVAL_STALE/EXPIRED/REVOKED, CONNECTION_CHANGED/UNVERIFIED, UNSUPPORTED_CAPABILITY, POC_REQUIRED, UNSAFE_RETRY, STATUS_UNKNOWN, AUTH_SETUP_REQUIRED | 상태·승인·연결 재검토; Unknown이면 조회/사용자 확인, 무조건 재전송 안 됨 |
| 410 | RESULT_PURGED | 본문 만료; 목록 이력 유지, 새 입력/승인 필요 |
| 412 | STALE_REVISION | 최신 조회+수정 초안 보존; 사용자 선택으로 재편집 |
| 413 | PAYLOAD_TOO_LARGE | 데이터 축소 후 새 의도 |
| 422 | VALIDATION_FAILED, INVALID_GRAPH, LIMIT_EXCEEDED | 그래프·범위·입력 검증 결과 표시 |
| 428 | PRECONDITION_REQUIRED | 최신 ETag 조회 필요 |
| 429 | RATE_LIMITED, BUDGET_EXCEEDED | Retry-After가 있으면 재조회 backoff, 예산 초과 새 호출 차단 |
| 503 | DEPENDENCY_UNAVAILABLE | DB/인프라 장애; 읽기/같은 요청 키 상태 확인 우선 |
| 500 | INTERNAL_ERROR | trace_id 확보, 요청 키·현재 상태 확인. 외부 전송 재시도 금지 |

실행 자체의 실패/unknown/partial은 200 GET의 상태 데이터로 정상 조회. Plan 생성에서 모델 실패가 영속 기록되면 200 + status=failed, 요청 자체를 저장하지 못했으면 적절한 HTTP 오류. 409 등 모든 오류 response에 원문·토큰·provider 비밀·다른 workspace 존재 정보 노출 금지.

## 6. 추적성 및 API 검증 계획

| 화면/흐름 | 주요 operationId | PRD |
|---|---|---|
| IA-00/01/14, UF-01 | bootstrapSession/getMe/getWorkspace/updateWorkspace/getWorkspaceMap | FR-02/04 |
| IA-05~09, UF-02 | listCatalogAgents/getCatalogAgent/listAgents/createAgent/updateAgent/archiveAgent | FR-01/02 |
| IA-06/15, UF-03 | listConnections/createConnectionDraft/verifyConnection/revokeConnection | FR-02/08/09 |
| IA-10/11, UF-04 | task·automation CRUD + getWorkspaceMap | FR-03/04 |
| IA-01/02/03, UF-05 | createWorkflow/generatePlan/getPlan/createWorkflowVersion/getWorkflowVersion | FR-04/05/06 |
| IA-04, UF-06 | reviewVersion/approveVersion/startRun/revokeApproval | FR-07/08 |
| IA-12/13, UF-07 | getRun/listRunResults/getRunResult/manual handoff/record + gated adapter | FR-08/09/10 |
| IA-12/13, UF-08 | listRuns/listRunEvents/retryRunStep/reconcileRunStep/stopRun/assessRun | FR-10 |
| IA-16 | 기본 비공개·권한 상태 안내; 별도 공개/공유/영구 삭제 정책 미확정 | P0 정책/P1 |

| 테스트 | 전제 → 행동 → 관찰 결과 |
|---|---|
| API-01 | 로그인 전 private GET → 401; 공개 catalog 정상 조회 |
| API-02 | A 토큰으로 B workspace/리소스/중첩 ID 접근 → 404, 쓰기·조회 노출 0 |
| API-03 | 최초 세션 요청 두 번/동시 요청 → 사용자/개인 공간 중복 0 |
| API-04 | catalog 미확인 가격/capability → unknown, 공식 근거 시각과 scope 표시, 무료/연결됨 오표시 0 |
| API-05 | 같은 제품 다른 역할·custom agent 생성, 같은 UUID 재전송 → 각 논리 ID 고유 및 중복 0; 다른 body 409 |
| API-06 | 기록 수정 ETag 불일치 또는 미제공 → 412/428, 입력 보존/덮어쓰기 0 |
| API-07 | 자동화 기록 수정/삭제 → map 일치, 외부 호출 0 |
| API-08 | 모델 장애/timeout 또는 중복 plan key → 실패/unknown 영속, 무조건 재호출 0 |
| API-09 | 버전 old base·다른 workspace step/순환 → 412/422/404 적합 오류, 저장·승인 오염 0 |
| API-10 | PoC 미통과 automatic review/verify/start → eligible=false/409 POC_REQUIRED, 발신 0 |
| API-11 | review token scope/입력/epoch/버전 변경 → 승인 거부, Run 0 |
| API-12 | 승인/Run 동일 키 연타·응답 유실 → 동일 ID, approval당 Run 1개, 최초 job 1개; 키 내용 충돌 409 |
| API-13 | 외부 전달 수락만 존재 → delivered, external unknown, completed 아님 |
| API-14 | 잘못된 epoch/handoff 또는 중복 수신/동일 event key 다른 payload → 거부/격리, successor 중복 0 |
| API-15 | ACK보다 결과 먼저 도착 → 검증 결과 보존, 늦은 ACK 상태 회귀 0 |
| API-16 | 명시 실패 vs unknown 상태 각각 retry → 실패 안전 조건만 새 attempt, unknown 409, 성공한 이전 단계 보존 |
| API-17 | stop/revoke/연결 해제 후 결과 수신 → 다음 미발송 작업 0, 외부 취소 미확인 유지 |
| API-18 | manual handoff/결과 등록 → 외부 호출 0, source manual, 자동 L3/L4 집계 0 |
| API-19 | result purge 또는 타 Run 결과 조회 → 410/404, 본문 노출 0 |
| API-20 | 예산/요청 크기/동시성 상한 초과 → 429/413/422, 승인되지 않은 호출 0 |
| API-21 | GET 이전 Run 응답 늦게 도착/커서 불일치 → 상태 전환된 화면 덮어쓰기 0, 유효 cursor 재조회 |
| API-22 | 외부 결과 내 새 지시/목적지·schema ref/eval 등 포함 → 권한 확대 0 및 검증/격리 |

API-01~22 실제 서버/DB/외부 연동 테스트 모두 NOT_RUN. DATA_MODEL D01~D16, PoC T01~T14 및 UX 실사용 검증과 별도.

## 7. 이번 설계 검증

- OpenAPI 37개 경로, 54개 HTTP 동작, 81개 schema(내부 adapter 타입 포함), 766개 로컬 참조. FR-01~10 매핑 확인.
- Python JSON parser, JSON Schema Draft 2020-12의 named schema `check_schema`, 로컬 $ref 해석, path parameter 대조, unique operationId, 보안 선언·성공 응답 유무, 필수 필드 정의 대조 및 10개 예시 payload schema validation 수행: 오류 0건.
- 전용 OpenAPI 문서 전체 validator 및 client generation은 미실행(설치 없음). 표준 문서 완전 적합성이나 서버 동작, 보안, 성능, 실제 외부 전달을 확인했다는 뜻 아님.
- 설계 검토: 조건부(개발 문서 작성 계속 가능). 실제 자동 실행 FR-08/09 및 외부 인증·공급자 ingress 계약은 PoC 검증 전 보류. 범위 변경/구현 착수 승인 없음.
- 공식 규격 근거: [OpenAPI Specification](https://spec.openapis.org/oas/), 3.1.1 JSON 스키마 기반 계약 사용. HTTP 상태·API 경로·상한은 JuHall 설계 결정.
- **다음: Master WBS** — P0 management/plan 설계→실행/PoC gate→QA·인계 마일스톤, 담당 역할/선행조건/완료 기준/증거를 연결. 이후 통합 기획 QA와 개발 에이전트 인계.
