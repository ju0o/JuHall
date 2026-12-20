# JuHall — 데이터 사전 v0.1

- 기준: [DATA_MODEL.md](DATA_MODEL.md), [schema.dbml](schema.dbml). 필드 타입·필수 여부·키를 DBML에서 동일 구조로 생성한 조회용 산출물. 별도 정본이 아님.
- UUID는 불변 ID, timestamptz는 UTC 저장/사용자 지역 표시, digest는 정규화 기준을 따르는 비교용 값, revision/version_no/epoch는 양수 증가. nullable은 실제 의미 있는 미확인/미설정/미해당에만 사용. 숫자·지원 상태·상태 전이·삭제·접근 규칙은 DATA_MODEL.md의 DM-01~18 참조.
- *_ref는 저장된 비밀값이 아니라 참조 또는 공급자 식별자. payload_ref/input_payload_ref는 같은 workspace의 암호화 본문 FK. *_snapshot은 승인 시 고정(민감값 최소화), detail_redacted는 민감 필드 제외 사건 메타데이터. 실제 DB는 미생성.
- 29 테이블 / 323 필드 / 78 관계. 복합 FK/UNIQUE의 개별 컬럼 자체가 단독으로 UNIQUE인 것은 아님.

### users
인증 제공자 subject와 매핑되는 앱 프로필; 비밀번호 저장 안 함

| 필드 | 타입 | 필수 | 제약/참조 |
|---|---|---|---|
| `id` | uuid | Y | PK 구성 |
| `auth_subject` | text | Y | UNIQUE 구성(복합 가능) |
| `display_name` | text | N | 아래 도메인 규칙 참조 |
| `created_at` | timestamptz | Y | 아래 도메인 규칙 참조 |
| `deleted_at` | timestamptz | N | 아래 도메인 규칙 참조 |

### workspaces
개인 공간; 기본 비공개

| 필드 | 타입 | 필수 | 제약/참조 |
|---|---|---|---|
| `id` | uuid | Y | PK 구성 |
| `name` | text | Y | 아래 도메인 규칙 참조 |
| `created_at` | timestamptz | Y | 아래 도메인 규칙 참조 |
| `archived_at` | timestamptz | N | 아래 도메인 규칙 참조 |

### memberships
P0 개인 소유권; 다인 협업 권한은 제외

| 필드 | 타입 | 필수 | 제약/참조 |
|---|---|---|---|
| `workspace_id` | uuid | Y | PK 구성; FK → workspaces.id |
| `user_id` | uuid | Y | PK 구성; FK → users.id |
| `role` | text | Y | 아래 도메인 규칙 참조 |
| `created_at` | timestamptz | Y | 아래 도메인 규칙 참조 |
| `revoked_at` | timestamptz | N | 아래 도메인 규칙 참조 |

### agent_products
공개 카탈로그; 사용자 개인 인스턴스와 분리

| 필드 | 타입 | 필수 | 제약/참조 |
|---|---|---|---|
| `id` | uuid | Y | PK 구성 |
| `slug` | text | Y | UNIQUE 구성(복합 가능) |
| `name` | text | Y | 아래 도메인 규칙 참조 |
| `vendor_name` | text | Y | 아래 도메인 규칙 참조 |
| `official_url` | text | N | 아래 도메인 규칙 참조 |
| `description` | text | N | 아래 도메인 규칙 참조 |
| `published_at` | timestamptz | N | 아래 도메인 규칙 참조 |
| `updated_at` | timestamptz | Y | 아래 도메인 규칙 참조 |
| `archived_at` | timestamptz | N | 아래 도메인 규칙 참조 |

### capabilities
공식 서비스의 역량 단위

| 필드 | 타입 | 필수 | 제약/참조 |
|---|---|---|---|
| `id` | uuid | Y | PK 구성; UNIQUE 구성(복합 가능) |
| `product_id` | uuid | Y | FK → agent_products.id; UNIQUE 구성(복합 가능) |
| `code` | text | Y | UNIQUE 구성(복합 가능) |
| `label` | text | Y | 아래 도메인 규칙 참조 |
| `description` | text | N | 아래 도메인 규칙 참조 |
| `updated_at` | timestamptz | Y | 아래 도메인 규칙 참조 |

### catalog_evidence
공식 출처별 관찰값: pricing/region/platform/function/automation/API/MCP/A2A/webhook 등

| 필드 | 타입 | 필수 | 제약/참조 |
|---|---|---|---|
| `id` | uuid | Y | PK 구성; UNIQUE 구성(복합 가능) |
| `product_id` | uuid | Y | FK → agent_products.id; FK → capabilities.product_id; FK → catalog_evidence.product_id; UNIQUE 구성(복합 가능) |
| `capability_id` | uuid | N | FK → capabilities.id |
| `claim_key` | text | Y | 아래 도메인 규칙 참조 |
| `claim_value` | jsonb | N | 아래 도메인 규칙 참조 |
| `support_state` | text | Y | 아래 도메인 규칙 참조 |
| `source_url` | text | N | 아래 도메인 규칙 참조 |
| `source_type` | text | Y | 아래 도메인 규칙 참조 |
| `checked_at` | timestamptz | Y | 아래 도메인 규칙 참조 |
| `region_code` | text | N | 아래 도메인 규칙 참조 |
| `plan_label` | text | N | 아래 도메인 규칙 참조 |
| `supersedes_id` | uuid | N | FK → catalog_evidence.id |

### agent_instances
사용자가 등록한 동일 서비스의 여러 역할 또는 사용자 정의 agent

| 필드 | 타입 | 필수 | 제약/참조 |
|---|---|---|---|
| `workspace_id` | uuid | Y | PK 구성; FK → workspaces.id |
| `id` | uuid | Y | PK 구성 |
| `product_id` | uuid | N | FK → agent_products.id |
| `name` | text | Y | 아래 도메인 규칙 참조 |
| `role_description` | text | N | 아래 도메인 규칙 참조 |
| `notes` | text | N | 아래 도메인 규칙 참조 |
| `map_x` | double precision | N | 아래 도메인 규칙 참조 |
| `map_y` | double precision | N | 아래 도메인 규칙 참조 |
| `revision` | int | Y | 아래 도메인 규칙 참조 |
| `created_at` | timestamptz | Y | 아래 도메인 규칙 참조 |
| `updated_at` | timestamptz | Y | 아래 도메인 규칙 참조 |
| `archived_at` | timestamptz | N | 아래 도메인 규칙 참조 |

### connections
연동 계정·채널의 현재 epoch 및 상태; 비밀값 제외

| 필드 | 타입 | 필수 | 제약/참조 |
|---|---|---|---|
| `workspace_id` | uuid | Y | PK 구성; FK → workspaces.id; FK → agent_instances.workspace_id; UNIQUE 구성(복합 가능) |
| `id` | uuid | Y | PK 구성; UNIQUE 구성(복합 가능) |
| `agent_instance_id` | uuid | Y | FK → agent_instances.id; UNIQUE 구성(복합 가능) |
| `adapter_key` | text | Y | 아래 도메인 규칙 참조 |
| `account_ref` | text | Y | 아래 도메인 규칙 참조 |
| `status` | text | Y | 아래 도메인 규칙 참조 |
| `current_epoch` | int | Y | 아래 도메인 규칙 참조 |
| `checked_at` | timestamptz | N | 아래 도메인 규칙 참조 |
| `revoked_at` | timestamptz | N | 아래 도메인 규칙 참조 |
| `created_at` | timestamptz | Y | 아래 도메인 규칙 참조 |

### connection_epochs
변경 불가 연결 설정 버전; 목적지 및 인증의 실제 값은 vault 참조

| 필드 | 타입 | 필수 | 제약/참조 |
|---|---|---|---|
| `workspace_id` | uuid | Y | PK 구성; FK → workspaces.id; FK → connections.workspace_id |
| `connection_id` | uuid | Y | PK 구성; FK → connections.id |
| `epoch` | int | Y | PK 구성 |
| `destination_ref` | text | N | 아래 도메인 규칙 참조 |
| `destination_digest` | text | N | 아래 도메인 규칙 참조 |
| `channel_config` | jsonb | Y | 아래 도메인 규칙 참조 |
| `created_at` | timestamptz | Y | 아래 도메인 규칙 참조 |
| `retired_at` | timestamptz | N | 아래 도메인 규칙 참조 |

### credential_refs
연결 세대별 credential 목적·vault 참조만 보관

| 필드 | 타입 | 필수 | 제약/참조 |
|---|---|---|---|
| `workspace_id` | uuid | Y | PK 구성; FK → workspaces.id; FK → connection_epochs.workspace_id; UNIQUE 구성(복합 가능) |
| `id` | uuid | Y | PK 구성 |
| `connection_id` | uuid | Y | FK → connection_epochs.connection_id; UNIQUE 구성(복합 가능) |
| `epoch` | int | Y | FK → connection_epochs.epoch; UNIQUE 구성(복합 가능) |
| `purpose` | text | Y | UNIQUE 구성(복합 가능) |
| `vault_ref` | text | Y | 아래 도메인 규칙 참조 |
| `created_at` | timestamptz | Y | 아래 도메인 규칙 참조 |
| `revoked_at` | timestamptz | N | 아래 도메인 규칙 참조 |

### connection_capabilities
연결 세대별 실제 관찰 지원 등급; unknown은 false와 다름

| 필드 | 타입 | 필수 | 제약/참조 |
|---|---|---|---|
| `workspace_id` | uuid | Y | PK 구성; FK → workspaces.id; FK → connection_epochs.workspace_id; UNIQUE 구성(복합 가능) |
| `id` | uuid | Y | PK 구성 |
| `connection_id` | uuid | Y | FK → connection_epochs.connection_id; UNIQUE 구성(복합 가능) |
| `epoch` | int | Y | FK → connection_epochs.epoch; UNIQUE 구성(복합 가능) |
| `capability_id` | uuid | N | FK → capabilities.id |
| `action_key` | text | Y | UNIQUE 구성(복합 가능) |
| `outbound_channel` | text | N | 아래 도메인 규칙 참조 |
| `inbound_channel` | text | N | 아래 도메인 규칙 참조 |
| `verification_level` | int | N | 아래 도메인 규칙 참조 |
| `verification_state` | text | Y | 아래 도메인 규칙 참조 |
| `supports_idempotency` | text | Y | 아래 도메인 규칙 참조 |
| `supports_poll` | text | Y | 아래 도메인 규칙 참조 |
| `supports_cancel` | text | Y | 아래 도메인 규칙 참조 |
| `evidence_ref` | text | N | 아래 도메인 규칙 참조 |
| `verified_at` | timestamptz | N | 아래 도메인 규칙 참조 |
| `expires_at` | timestamptz | N | 아래 도메인 규칙 참조 |

### task_records
기존 업무 기록; 실행 Task와 다른 객체

| 필드 | 타입 | 필수 | 제약/참조 |
|---|---|---|---|
| `workspace_id` | uuid | Y | PK 구성; FK → workspaces.id; FK → agent_instances.workspace_id |
| `id` | uuid | Y | PK 구성 |
| `agent_instance_id` | uuid | N | FK → agent_instances.id |
| `title` | text | Y | 아래 도메인 규칙 참조 |
| `description` | text | N | 아래 도메인 규칙 참조 |
| `record_status` | text | Y | 아래 도메인 규칙 참조 |
| `source_type` | text | Y | 아래 도메인 규칙 참조 |
| `source_ref` | text | N | 아래 도메인 규칙 참조 |
| `observed_at` | timestamptz | N | 아래 도메인 규칙 참조 |
| `map_x` | double precision | N | 아래 도메인 규칙 참조 |
| `map_y` | double precision | N | 아래 도메인 규칙 참조 |
| `revision` | int | Y | 아래 도메인 규칙 참조 |
| `created_at` | timestamptz | Y | 아래 도메인 규칙 참조 |
| `updated_at` | timestamptz | Y | 아래 도메인 규칙 참조 |
| `archived_at` | timestamptz | N | 아래 도메인 규칙 참조 |

### automation_records
외부 자동화 기록; JuHall scheduler가 아님

| 필드 | 타입 | 필수 | 제약/참조 |
|---|---|---|---|
| `workspace_id` | uuid | Y | PK 구성; FK → workspaces.id; FK → agent_instances.workspace_id; FK → task_records.workspace_id; FK → workflows.workspace_id |
| `id` | uuid | Y | PK 구성 |
| `agent_instance_id` | uuid | N | FK → agent_instances.id |
| `task_record_id` | uuid | N | FK → task_records.id |
| `title` | text | Y | 아래 도메인 규칙 참조 |
| `description` | text | N | 아래 도메인 규칙 참조 |
| `trigger_type` | text | Y | 아래 도메인 규칙 참조 |
| `schedule_text` | text | N | 아래 도메인 규칙 참조 |
| `timezone` | text | N | 아래 도메인 규칙 참조 |
| `record_status` | text | Y | 아래 도메인 규칙 참조 |
| `external_state` | text | Y | 아래 도메인 규칙 참조 |
| `source_type` | text | Y | 아래 도메인 규칙 참조 |
| `source_ref` | text | N | 아래 도메인 규칙 참조 |
| `observed_at` | timestamptz | N | 아래 도메인 규칙 참조 |
| `map_x` | double precision | N | 아래 도메인 규칙 참조 |
| `map_y` | double precision | N | 아래 도메인 규칙 참조 |
| `revision` | int | Y | 아래 도메인 규칙 참조 |
| `created_at` | timestamptz | Y | 아래 도메인 규칙 참조 |
| `updated_at` | timestamptz | Y | 아래 도메인 규칙 참조 |
| `archived_at` | timestamptz | N | 아래 도메인 규칙 참조 |
| `workflow_id` | uuid | N | FK → workflows.id |

### workflows
재사용 구성의 식별자; 최신 revision은 버전 번호로 조회

| 필드 | 타입 | 필수 | 제약/참조 |
|---|---|---|---|
| `workspace_id` | uuid | Y | PK 구성; FK → workspaces.id; FK → memberships.workspace_id |
| `id` | uuid | Y | PK 구성 |
| `title` | text | Y | 아래 도메인 규칙 참조 |
| `created_by` | uuid | Y | FK → memberships.user_id |
| `created_at` | timestamptz | Y | 아래 도메인 규칙 참조 |
| `updated_at` | timestamptz | Y | 아래 도메인 규칙 참조 |
| `archived_at` | timestamptz | N | 아래 도메인 규칙 참조 |

### plan_requests
목표 기반 AI 제안의 요청/오류/사용량; 결과 초안 선택은 별도

| 필드 | 타입 | 필수 | 제약/참조 |
|---|---|---|---|
| `workspace_id` | uuid | Y | PK 구성; FK → workspaces.id; FK → workflows.workspace_id; FK → memberships.workspace_id; UNIQUE 구성(복합 가능) |
| `id` | uuid | Y | PK 구성; UNIQUE 구성(복합 가능) |
| `workflow_id` | uuid | Y | FK → workflows.id; UNIQUE 구성(복합 가능) |
| `requested_by` | uuid | Y | FK → memberships.user_id |
| `request_key` | text | Y | UNIQUE 구성(복합 가능) |
| `goal` | text | Y | 아래 도메인 규칙 참조 |
| `status` | text | Y | 아래 도메인 규칙 참조 |
| `model_ref` | text | N | 아래 도메인 규칙 참조 |
| `input_digest` | text | Y | 아래 도메인 규칙 참조 |
| `draft_payload` | jsonb | N | 아래 도메인 규칙 참조 |
| `error_code` | text | N | 아래 도메인 규칙 참조 |
| `input_tokens` | int | N | 아래 도메인 규칙 참조 |
| `output_tokens` | int | N | 아래 도메인 규칙 참조 |
| `created_at` | timestamptz | Y | 아래 도메인 규칙 참조 |
| `finished_at` | timestamptz | N | 아래 도메인 규칙 참조 |

### workflow_versions
저장할 때마다 새로운 불변 설계 버전

| 필드 | 타입 | 필수 | 제약/참조 |
|---|---|---|---|
| `workspace_id` | uuid | Y | PK 구성; FK → workspaces.id; FK → workflows.workspace_id; FK → plan_requests.workspace_id; FK → memberships.workspace_id; UNIQUE 구성(복합 가능) |
| `id` | uuid | Y | PK 구성; UNIQUE 구성(복합 가능) |
| `workflow_id` | uuid | Y | FK → workflows.id; FK → plan_requests.workflow_id; UNIQUE 구성(복합 가능) |
| `version_no` | int | Y | UNIQUE 구성(복합 가능) |
| `plan_request_id` | uuid | N | FK → plan_requests.id |
| `origin` | text | Y | 아래 도메인 규칙 참조 |
| `goal` | text | Y | 아래 도메인 규칙 참조 |
| `content_digest` | text | Y | 아래 도메인 규칙 참조 |
| `created_by` | uuid | Y | FK → memberships.user_id |
| `created_at` | timestamptz | Y | 아래 도메인 규칙 참조 |

### step_definitions
버전 내 업무·담당·I/O 계약; 미할당 초안 허용

| 필드 | 타입 | 필수 | 제약/참조 |
|---|---|---|---|
| `workspace_id` | uuid | Y | PK 구성; FK → workspaces.id; FK → workflow_versions.workspace_id; FK → task_records.workspace_id; FK → agent_instances.workspace_id; UNIQUE 구성(복합 가능) |
| `id` | uuid | Y | PK 구성; UNIQUE 구성(복합 가능) |
| `version_id` | uuid | Y | FK → workflow_versions.id; UNIQUE 구성(복합 가능) |
| `position` | int | Y | UNIQUE 구성(복합 가능) |
| `task_record_id` | uuid | N | FK → task_records.id |
| `agent_instance_id` | uuid | N | FK → agent_instances.id |
| `title` | text | Y | 아래 도메인 규칙 참조 |
| `instruction` | text | Y | 아래 도메인 규칙 참조 |
| `action_key` | text | N | 아래 도메인 규칙 참조 |
| `delivery_mode` | text | Y | 아래 도메인 규칙 참조 |
| `input_schema` | jsonb | N | 아래 도메인 규칙 참조 |
| `output_schema` | jsonb | N | 아래 도메인 규칙 참조 |
| `map_x` | double precision | Y | 아래 도메인 규칙 참조 |
| `map_y` | double precision | Y | 아래 도메인 규칙 참조 |

### step_links
동일 버전 내 순차 전달 관계; 승인된 출력→입력 mapping

| 필드 | 타입 | 필수 | 제약/참조 |
|---|---|---|---|
| `workspace_id` | uuid | Y | PK 구성; FK → workspaces.id; FK → step_definitions.workspace_id; UNIQUE 구성(복합 가능) |
| `id` | uuid | Y | PK 구성 |
| `version_id` | uuid | Y | FK → step_definitions.version_id; UNIQUE 구성(복합 가능) |
| `from_step_id` | uuid | Y | FK → step_definitions.id; UNIQUE 구성(복합 가능) |
| `to_step_id` | uuid | Y | FK → step_definitions.id; UNIQUE 구성(복합 가능) |
| `input_mapping` | jsonb | Y | 아래 도메인 규칙 참조 |

### approvals
단일 Run용 불변 승인 범위와 철회 메타데이터

| 필드 | 타입 | 필수 | 제약/참조 |
|---|---|---|---|
| `workspace_id` | uuid | Y | PK 구성; FK → workspaces.id; FK → workflow_versions.workspace_id; FK → memberships.workspace_id; UNIQUE 구성(복합 가능) |
| `id` | uuid | Y | PK 구성; UNIQUE 구성(복합 가능) |
| `version_id` | uuid | Y | FK → workflow_versions.id; UNIQUE 구성(복합 가능) |
| `approved_by` | uuid | Y | FK → memberships.user_id |
| `request_key` | text | Y | UNIQUE 구성(복합 가능) |
| `scope_digest` | text | Y | 아래 도메인 규칙 참조 |
| `policy_snapshot` | jsonb | Y | DM-09: 승인 당시 workflow_title 포함, 불변 |
| `approved_at` | timestamptz | Y | 아래 도메인 규칙 참조 |
| `expires_at` | timestamptz | Y | 아래 도메인 규칙 참조 |
| `revoked_at` | timestamptz | N | 아래 도메인 규칙 참조 |
| `revoke_reason` | text | N | 아래 도메인 규칙 참조 |

### approval_steps
단계별 승인된 실제 대상·연결 epoch·행위·데이터 범위

| 필드 | 타입 | 필수 | 제약/참조 |
|---|---|---|---|
| `workspace_id` | uuid | Y | PK 구성; FK → workspaces.id; FK → approvals.workspace_id; FK → step_definitions.workspace_id; FK → agent_instances.workspace_id; FK → connections.workspace_id; FK → connection_epochs.workspace_id; UNIQUE 구성(복합 가능) |
| `approval_id` | uuid | Y | PK 구성; FK → approvals.id; UNIQUE 구성(복합 가능) |
| `version_id` | uuid | Y | FK → approvals.version_id; FK → step_definitions.version_id; UNIQUE 구성(복합 가능) |
| `step_id` | uuid | Y | PK 구성; FK → step_definitions.id; UNIQUE 구성(복합 가능) |
| `agent_instance_id` | uuid | Y | FK → agent_instances.id; FK → connections.agent_instance_id |
| `connection_id` | uuid | N | FK → connections.id; FK → connection_epochs.connection_id |
| `connection_epoch` | int | N | FK → connection_epochs.epoch |
| `mode` | text | Y | 아래 도메인 규칙 참조 |
| `action_key` | text | Y | 아래 도메인 규칙 참조 |
| `destination_digest` | text | N | 아래 도메인 규칙 참조 |
| `input_digest` | text | N | 아래 도메인 규칙 참조 |
| `mapping_digest` | text | N | 아래 도메인 규칙 참조 |
| `scope_snapshot` | jsonb | Y | 아래 도메인 규칙 참조 |

### runs
승인 버전의 한 실행; 요청 키 및 승인 재사용 방지

| 필드 | 타입 | 필수 | 제약/참조 |
|---|---|---|---|
| `workspace_id` | uuid | Y | PK 구성; FK → workspaces.id; FK → approvals.workspace_id; FK → memberships.workspace_id; UNIQUE 구성(복합 가능) |
| `id` | uuid | Y | PK 구성; UNIQUE 구성(복합 가능) |
| `version_id` | uuid | Y | FK → approvals.version_id; UNIQUE 구성(복합 가능) |
| `approval_id` | uuid | Y | FK → approvals.id; UNIQUE 구성(복합 가능) |
| `request_key` | text | Y | UNIQUE 구성(복합 가능) |
| `request_digest` | text | Y | 아래 도메인 규칙 참조 |
| `requested_by` | uuid | Y | FK → memberships.user_id |
| `control_state` | text | Y | 아래 도메인 규칙 참조 |
| `goal_assessment` | text | Y | 아래 도메인 규칙 참조 |
| `created_at` | timestamptz | Y | 아래 도메인 규칙 참조 |
| `started_at` | timestamptz | N | 아래 도메인 규칙 참조 |
| `stop_requested_at` | timestamptz | N | 아래 도메인 규칙 참조 |
| `closed_at` | timestamptz | N | 아래 도메인 규칙 참조 |

### run_steps
실행 단위 Task; 계획 버전 및 승인 단계에 고정

| 필드 | 타입 | 필수 | 제약/참조 |
|---|---|---|---|
| `workspace_id` | uuid | Y | PK 구성; FK → workspaces.id; FK → runs.workspace_id; FK → approval_steps.workspace_id; UNIQUE 구성(복합 가능) |
| `id` | uuid | Y | PK 구성; UNIQUE 구성(복합 가능) |
| `run_id` | uuid | Y | FK → runs.id; UNIQUE 구성(복합 가능) |
| `version_id` | uuid | Y | FK → runs.version_id; FK → approval_steps.version_id |
| `approval_id` | uuid | Y | FK → runs.approval_id; FK → approval_steps.approval_id |
| `step_id` | uuid | Y | FK → approval_steps.step_id; UNIQUE 구성(복합 가능) |
| `control_state` | text | Y | 아래 도메인 규칙 참조 |
| `created_at` | timestamptz | Y | 아래 도메인 규칙 참조 |
| `closed_at` | timestamptz | N | 아래 도메인 규칙 참조 |

### payload_blobs
실행 입력·수신·결과의 암호화된 본문; 보존 만료 시 ciphertext만 제거

| 필드 | 타입 | 필수 | 제약/참조 |
|---|---|---|---|
| `workspace_id` | uuid | Y | PK 구성; FK → workspaces.id |
| `id` | uuid | Y | PK 구성 |
| `purpose` | text | Y | 아래 도메인 규칙 참조 |
| `payload_digest` | text | Y | 아래 도메인 규칙 참조 |
| `ciphertext` | bytea | N | 아래 도메인 규칙 참조 |
| `key_version` | text | Y | 아래 도메인 규칙 참조 |
| `created_at` | timestamptz | Y | 아래 도메인 규칙 참조 |
| `retain_until` | timestamptz | Y | 아래 도메인 규칙 참조 |
| `purged_at` | timestamptz | N | 아래 도메인 규칙 참조 |

### attempts
전송 시도별 독립 상태·실제 입력 digest·연결 epoch

| 필드 | 타입 | 필수 | 제약/참조 |
|---|---|---|---|
| `workspace_id` | uuid | Y | PK 구성; FK → workspaces.id; FK → run_steps.workspace_id; FK → connection_epochs.workspace_id; FK → results.workspace_id; FK → payload_blobs.workspace_id; UNIQUE 구성(복합 가능) |
| `id` | uuid | Y | PK 구성; UNIQUE 구성(복합 가능) |
| `run_step_id` | uuid | Y | FK → run_steps.id; UNIQUE 구성(복합 가능) |
| `attempt_no` | int | Y | UNIQUE 구성(복합 가능) |
| `handoff_id` | uuid | Y | UNIQUE 구성(복합 가능) |
| `connection_id` | uuid | N | FK → connection_epochs.connection_id; UNIQUE 구성(복합 가능) |
| `connection_epoch` | int | N | FK → connection_epochs.epoch; UNIQUE 구성(복합 가능) |
| `input_digest` | text | Y | 아래 도메인 규칙 참조 |
| `input_payload_ref` | uuid | N | FK → payload_blobs.id |
| `upstream_result_id` | uuid | N | FK → results.id |
| `dispatch_state` | text | Y | 아래 도메인 규칙 참조 |
| `external_state` | text | Y | 아래 도메인 규칙 참조 |
| `result_state` | text | Y | 아래 도메인 규칙 참조 |
| `provider_request_ref` | text | N | 아래 도메인 규칙 참조 |
| `deadline_at` | timestamptz | Y | 아래 도메인 규칙 참조 |
| `created_at` | timestamptz | Y | 아래 도메인 규칙 참조 |
| `sent_at` | timestamptz | N | 아래 도메인 규칙 참조 |
| `updated_at` | timestamptz | Y | 아래 도메인 규칙 참조 |
| `error_code` | text | N | 아래 도메인 규칙 참조 |

### dispatch_jobs
Postgres 영속 outbox; attempt당 job 1개

| 필드 | 타입 | 필수 | 제약/참조 |
|---|---|---|---|
| `workspace_id` | uuid | Y | PK 구성; FK → workspaces.id; FK → attempts.workspace_id; UNIQUE 구성(복합 가능) |
| `id` | uuid | Y | PK 구성 |
| `attempt_id` | uuid | Y | FK → attempts.id; UNIQUE 구성(복합 가능) |
| `job_state` | text | Y | 아래 도메인 규칙 참조 |
| `available_at` | timestamptz | Y | 아래 도메인 규칙 참조 |
| `lease_owner` | text | N | 아래 도메인 규칙 참조 |
| `lease_until` | timestamptz | N | 아래 도메인 규칙 참조 |
| `lease_token` | uuid | N | 아래 도메인 규칙 참조 |
| `send_started_at` | timestamptz | N | 아래 도메인 규칙 참조 |
| `created_at` | timestamptz | Y | 아래 도메인 규칙 참조 |
| `updated_at` | timestamptz | Y | 아래 도메인 규칙 참조 |

### inbound_events
인증된 connection epoch에 귀속된 inbox; 미매칭/충돌 격리

| 필드 | 타입 | 필수 | 제약/참조 |
|---|---|---|---|
| `workspace_id` | uuid | Y | PK 구성; FK → workspaces.id; FK → connection_epochs.workspace_id; FK → attempts.workspace_id; FK → payload_blobs.workspace_id; UNIQUE 구성(복합 가능) |
| `id` | uuid | Y | PK 구성; UNIQUE 구성(복합 가능) |
| `connection_id` | uuid | Y | FK → connection_epochs.connection_id; FK → attempts.connection_id; UNIQUE 구성(복합 가능) |
| `connection_epoch` | int | Y | FK → connection_epochs.epoch; FK → attempts.connection_epoch; UNIQUE 구성(복합 가능) |
| `attempt_id` | uuid | N | FK → attempts.id; UNIQUE 구성(복합 가능) |
| `event_key` | text | Y | UNIQUE 구성(복합 가능) |
| `provider_event_ref` | text | N | 아래 도메인 규칙 참조 |
| `source_type` | text | Y | 아래 도메인 규칙 참조 |
| `event_type` | text | Y | 아래 도메인 규칙 참조 |
| `payload_digest` | text | Y | 아래 도메인 규칙 참조 |
| `payload_ref` | uuid | N | FK → payload_blobs.id |
| `processing_state` | text | Y | 아래 도메인 규칙 참조 |
| `received_at` | timestamptz | Y | 아래 도메인 규칙 참조 |
| `processed_at` | timestamptz | N | 아래 도메인 규칙 참조 |
| `error_code` | text | N | 아래 도메인 규칙 참조 |

### results
시도별 결과 후보; canonical은 최초 검증 통과한 결과 한 개만

| 필드 | 타입 | 필수 | 제약/참조 |
|---|---|---|---|
| `workspace_id` | uuid | Y | PK 구성; FK → workspaces.id; FK → attempts.workspace_id; FK → inbound_events.workspace_id; FK → payload_blobs.workspace_id; UNIQUE 구성(복합 가능) |
| `id` | uuid | Y | PK 구성 |
| `attempt_id` | uuid | Y | FK → attempts.id; FK → inbound_events.attempt_id; UNIQUE 구성(복합 가능) |
| `inbound_event_id` | uuid | N | FK → inbound_events.id |
| `source_type` | text | Y | 아래 도메인 규칙 참조 |
| `schema_version` | text | Y | 아래 도메인 규칙 참조 |
| `payload_digest` | text | Y | UNIQUE 구성(복합 가능) |
| `payload_ref` | uuid | N | FK → payload_blobs.id |
| `validation_state` | text | Y | 아래 도메인 규칙 참조 |
| `validation_code` | text | N | 아래 도메인 규칙 참조 |
| `is_canonical` | boolean | Y | 아래 도메인 규칙 참조 |
| `received_at` | timestamptz | Y | 아래 도메인 규칙 참조 |
| `validated_at` | timestamptz | N | 아래 도메인 규칙 참조 |
| `purged_at` | timestamptz | N | 아래 도메인 규칙 참조 |

### run_events
실행 상태 변화 근거 및 사용자 확인; append-only

| 필드 | 타입 | 필수 | 제약/참조 |
|---|---|---|---|
| `workspace_id` | uuid | Y | PK 구성; FK → workspaces.id; FK → runs.workspace_id; FK → run_steps.workspace_id; FK → attempts.workspace_id; FK → inbound_events.workspace_id; FK → memberships.workspace_id |
| `id` | uuid | Y | PK 구성 |
| `run_id` | uuid | Y | FK → runs.id; FK → run_steps.run_id |
| `run_step_id` | uuid | N | FK → run_steps.id; FK → attempts.run_step_id |
| `attempt_id` | uuid | N | FK → attempts.id; FK → inbound_events.attempt_id |
| `inbound_event_id` | uuid | N | FK → inbound_events.id |
| `actor_type` | text | Y | 아래 도메인 규칙 참조 |
| `actor_user_id` | uuid | N | FK → memberships.user_id |
| `event_type` | text | Y | 아래 도메인 규칙 참조 |
| `state_axis` | text | N | 아래 도메인 규칙 참조 |
| `from_state` | text | N | 아래 도메인 규칙 참조 |
| `to_state` | text | N | 아래 도메인 규칙 참조 |
| `evidence_type` | text | Y | 아래 도메인 규칙 참조 |
| `evidence_ref` | text | N | 아래 도메인 규칙 참조 |
| `detail_redacted` | jsonb | N | 아래 도메인 규칙 참조 |
| `created_at` | timestamptz | Y | 아래 도메인 규칙 참조 |

### audit_events
권한·연결·승인·데이터 관리 감사 메타데이터

| 필드 | 타입 | 필수 | 제약/참조 |
|---|---|---|---|
| `workspace_id` | uuid | Y | PK 구성; FK → workspaces.id; FK → memberships.workspace_id |
| `id` | uuid | Y | PK 구성 |
| `actor_user_id` | uuid | N | FK → memberships.user_id |
| `actor_type` | text | Y | 아래 도메인 규칙 참조 |
| `action_key` | text | Y | 아래 도메인 규칙 참조 |
| `resource_type` | text | Y | 아래 도메인 규칙 참조 |
| `resource_id` | uuid | N | 아래 도메인 규칙 참조 |
| `trace_id` | text | Y | 아래 도메인 규칙 참조 |
| `detail_redacted` | jsonb | N | 아래 도메인 규칙 참조 |
| `created_at` | timestamptz | Y | 아래 도메인 규칙 참조 |
