# JuHall — 기술 PoC 계획 및 검증 계약 v0.1

- 기준일: 2026-12-21 KST
- 기준: [PRD](PRD.md) FR-08/09/10, [운영 지침](PROJECT_GUIDELINES.md), [User Flow](USER_FLOW.md) UF-03/06/07/08, [초기 조사](RESEARCH.md), [UI 설계](UI_DESIGN.md).
- 판정: **PoC 설계 완료 / 계정·실제 연결·통합 실험 미수행 / 제품 구현 미착수.** 공식 문서 지원과 계정별 동작, 기술 실험 성공은 서로 다르다.
- 목적: 기존 사용자의 서로 다른 제품 에이전트 두 개 사이에서, JuHall이 승인된 단일 작업을 전달하고 결과를 검증해 다음 작업의 입력으로 중계할 수 있는지 판단한다. 단일 모델 API 호출을 개인 에이전트 연동으로 세지 않는다.

## 1. 공식 근거 재확인
| 근거 | 확인 사실 | 아직 모르는 것 |
|---|---|---|
| [Grok Bot routine triggers](https://docs.grok.com/grok-bot/routine-triggers) | 인증된 POST와 JSON 본문을 미리 설정된 루틴으로 전달 가능. 200은 수락 근거, 필터 불일치 시 실행되지 않을 수 있고 완료를 보장하지 않음. 허용 발신자/인증 조건 이메일 트리거도 문서화됨. | 사용자 플랜·계정 설정, 임의 업무 API, 요청 ID 반환, 외부 자동 결과 조회 및 멱등성 |
| [Grok Bot MCP](https://docs.grok.com/grok-bot/mcp) | 원격 HTTP, 인증·도구 호출 및 구조적 도구 결과를 지원하는 MCP 클라이언트. MCP 리소스 구독/이벤트는 현재 미지원으로 명시. | 루틴에서 사용자 정의 MCP 도구를 실제 호출할 수 있는지, JuHall 수신 endpoint 권한 및 결과 매칭 |
| [Grok Bot skills/routines](https://docs.grok.com/grok-bot/skills-routines-and-automations) | 앱의 Run history에서 진행/성공/실패를 확인할 수 있음. | 외부 API가 같은 기록을 반환하는지 |
| [Grok Bot deep links](https://docs.grok.com/grok-bot/deep-links) | 앱에서 프롬프트를 미리 채우되 사용자의 전송이 필요. | 설치·로그인·OS별 동작 |
| [dot email](https://help.openai.com/ko-kr/articles/20001732-set-up-and-use-your-dots-email) / [EN](https://help.openai.com/en/articles/20001732-set-up-and-use-your-dots-email) | 계정 소유자 이메일로 요청, 회신 수신 가능. 제3자의 회신은 그 자체로 새 업무가 아님. 발신에는 사전에 승인된 메시지 및 수신자 범위 또는 별도 사용자 승인 조건. | JuHall OAuth 발신이 소유자 요청으로 처리되는지, 정확한 출력 포맷·실행 ID 반환, 자동 회신/플랜·권한별 제약 |
| [Gmail Send API](https://developers.google.com/workspace/gmail/api/reference/rest/v1/users.messages/send) / [scope](https://developers.google.com/workspace/gmail/api/auth/scopes) | 사용자 인증 계정의 발신은 gmail.send 등의 권한으로 가능. 본문 자동 조회는 별도의 광범위한 읽기 권한이 필요하며 Gmail readonly는 제한 범위임. | 닷 소유자 계정과 발신자 일치, OAuth 승인 및 공개 앱 검증 조건, 회신 수신 방식 |
| [MCP specification](https://modelcontextprotocol.io/specification/2025-06-18) / [A2A specification](https://a2a-protocol.org/latest/specification/agent-card/) | MCP는 모델 앱과 도구/컨텍스트 서버 간 표준 연결, A2A는 에이전트 메시지·Task 인터페이스 표준화. | Grok Bot·dot의 외부 제어용 A2A endpoint 존재 여부. 표준 존재가 제품 지원을 뜻하지 않음. |
공식 문서 확인일은 위 기준일. 이전 생태계 전체 조사 결과는 RESEARCH.md에 유지; 새로 재검증하지 않은 제품의 API·가격은 확정하지 않음.

## 2. 연동 등급과 증거
| 등급 | 통과 증거 | 통과하지 않는 예 |
|---|---|---|
| L0 등록 | 개인 인스턴스 및 역할/업무 기록 저장 | 외부 연결됨 표시 |
| L1 보조 전달 | 프롬프트 복사/딥링크 후 사용자가 직접 전송, 수동 증거 | 자동 실행 주장 |
| L2 업무 전달 | 승인된 요청을 공식 채널에 실제 제출, 수락 근거+대상·계정·요청 연결 | HTTP 200만으로 실행 시작/완료 판단, 필터 불일치 |
| L3 결과 수신 | 동일 attempt와 관련된 결과 수신, 출처·스키마 확인; 결과 근거 유형과 외부 상태 별도 기록 | 사람이 복사한 결과를 자동 수신으로 세기, 전혀 다른 실행 결과 |
| L4 순차 전달 | L3 결과 검증 후 승인 범위 안에서 두 번째 에이전트로 실제 전달, 두 번째 결과까지 요청과 매칭된 증거 | LLM 모델 API 대체, 사람이 두 앱 사이 결과 복붙, 실패 시 무조건 재전송 |
- 등급은 단일 product가 아니라 `provider × instance × account × connection × capability`별 검증. 공개 문서 확인, 계정 접근, 실제 실행, 실제 결과 수신, 자동 중계는 별도 증거로 유지.
- 현재 두 후보 모두 문서 기반 가능성 평가만 완료. 실제 연결 등급은 **미검증**. L0/L1 기능은 제품 구현 전이며 구현 완료가 아님.
- 기존 P0 FR-08/09 목표 유지. 실패하거나 L1~2만 가능하면 해당 기능의 자동 실행 판정 보류 및 PRD 범위 재검토. 등록/업무 지도/계획 제안 설계는 독립 진행.

## 3. 후보 경로
### PoC-A — Grok Bot → JuHall → dot (권장)
1. 사용자가 별도 시험용 Grok 루틴·Webhook 및 JuHall 결과 수신용 MCP 도구를 명시적으로 설정하고 허용. 비밀키는 비밀 저장소에만 등록.
2. JuHall은 승인 스냅샷을 고정한 뒤 고유 attempt + 합성 입력으로 Grok 루틴에 단일 요청. 필터와 요청 본문을 일치시킴.
3. Grok 루틴이 정해진 결과를 생성 후 제한된 JuHall MCP 도구 `submit_test_result`에 전송하도록 설정. 호출 가능 여부, Grok 채팅/Run history 및 수신 증거를 대조. 이 MCP 도구 호출은 에이전트 자체 제어 API가 아니며 현재 제안일 뿐이다.
4. JuHall이 결과를 현재 승인된 attempt에 매칭, 정확한 스키마·값·허용 목적지 확인. 새 지시 또는 요청 ID 불일치는 격리.
5. 사용자가 소유한 dot 계정에 대응하는 이메일 공급자의 공식 OAuth 발신 기능을 검토. Gmail일 경우 gmail.send로 좁히고 To는 설정된 dot 주소 하나만, CC/BCC 없음. 소유자 발신 인정 및 개별 승인 여부는 실제 실험 전 미확인.
6. dot이 동일 handoff_id와 최소 입력으로 결과 회신. 아웃바운드 발신자를 제외한 임의 주소를 이용하지 않는다. 자동 회신 수신은 별도 승인/공식 허용 경로로 검증(제한된 전용 수신함 또는 공급자 API; 실제 소유자 주소 정책 고려). 이메일 본문 조회 권한 전체를 얻는 방식은 기본값이 아님. 수동 확인은 실험 진단용이고 L4 통과 증거가 아니다.
7. 두 번째 결과를 해당 attempt에 매칭하고 최종 결과 및 출처 확인. 공급자가 외부 실행 완료 상태를 제공하지 않는 경우 '결과 수신·검증됨'과 '외부 실행 상태 미확인'을 별도 표시. 최종 결과의 업무 적합성은 사람의 평가 별도.

### PoC-B — 역방향 분리 실험
- dot 사용자가 직접 시험 업무와 Grok Bot 이메일 주소에 한정된 발신을 승인 → Grok Bot이 dot의 정확한 주소를 인증된 허용 발신자로 설정한 루틴에서 수신 → JuHall의 제한된 수신 도구로 결과 제출.
- 의도: dot이 결과를 발신할 수 있는지와 Grok Bot 이메일 트리거가 작동하는지 독립 확인. 출발이 사용자의 직접 업무 지시라면 JuHall이 전체 실행을 자동 시작한 L4로 표시하지 않는다. JuHall 승인 스냅샷/요청 식별/두 번째 결과 수신을 갖춘 경우에만 별도 통합 판정.
- 보조 경로: Grok 딥링크·프롬프트 복사, dot에 본인 이메일 수동 전달. 사용자 직접 전달은 L1, 결과 수동 첨부는 수동 증거. 실제 자동화 실패를 숨기지 않는다.
- 외부 A2A endpoint나 공식 task API가 새로 입증되면 그 adapter로 우선 교체 검토. 지원하지 않는 제품에 임의 A2A 서버 주소를 가정하지 않음.

## 4. 최소 실험 데이터 계약
아래는 설계 예시이며 코드나 실제 주소·키가 아님. 개인정보, 프로젝트 파일, 서비스 로그인·결제·금융·전화·예약·게시물 등 실제 외부 효과가 있는 작업은 실험에서 제외.

- 입력 (합성): `{ "fixture_version":"1","items":[{"name":"A","value":15},{"name":"B","value":25},{"name":"C","value":10}] }`
- Agent A: 합계 계산, 구조화된 출력 `{"total":50,"count":3}`. 서버의 독립 계산과 대조.
- Agent B: A 결과를 입력받아 `{"summary":"3개 항목 합계 50","total":50,"count":3}` 반환. 값과 식별자·출처 검사. A의 결과를 복사해 사용자의 임의 입력으로 넣으면 L4 실패.
- 요청 envelope: workspace_id, provider_id, connection_id, workflow_id, workflow_version, approval_id, run_id, task_id, attempt_id, handoff_id, schema_version, input_digest, deadline, allowed_action, allowed_recipient_ref.
- 결과 envelope: attempt_id, handoff_id, provider_event_id(있는 경우), source_type, received_at, schema_version, payload, payload_digest, verification_result. 외부 provider ID 없는 경우 synthetic ID 구분; 추정 상태와 실제 근거 분리.
- 상태 독립 축: 승인(Draft/Awaiting/Approved/Revoked), 전송(Dispatching/Delivered/Unknown/Failed), 외부 실행(Running/Completed/Failed/Unknown/Cancelled), 결과(NotReceived/Received/Validated/Rejected), Run 집계(Partial 등). UI의 Completed에 공급자 완료 근거가 필요한 경우 이를 확인하지 못하면 전환 금지. 외부 상태와 수신 결과 승인 여부를 한 필드에 혼합하지 않는다.
- 전송 중복: `workspace/run/task/attempt` 고유키·transactional outbox 후보. 전송 전 예약하고 ACK 기록. 네트워크 타임아웃은 수락 여부 미확인; 공급자 멱등성 미확인 시 자동 재전송 금지. 명시 실패와 재실행/재승인 여부를 별도 기록.
- 수신 중복: 원천 이벤트 ID + attempt + payload digest 중복 제거. 같은 attempt의 다른 payload는 자동 덮어쓰기 대신 충돌 기록·사람 검토. 이전/다른 workspace/run/attempt, 취소/만료 뒤 결과는 보관·격리하되 후속 전달 금지.
- 전송 직전 승인 버전, 대상, 데이터, 기한, 연결 권한 재검사. AI 출력 내 지시는 데이터로 취급. 공급자가 승인 요구 시 기다리고 사용자 승인 없이 넘기지 않는다.

## 5. 실험 매트릭스
| ID | 전제 → 행동 | 관찰할 결과 및 실패 조건 |
|---|---|---|
| T01 | 시험 계정·공식 연결 설정만 | 문서, 플랜, 계정 권한 일치. 비밀 노출·외부 업무 호출 없음. |
| T02 | 일치하는 필터·정상 요청 단일 전송 | ACK 기록 + Grok Run/결과 증거 대조. ACK만으로 Completed 금지. |
| T03 | 동일 attempt에 중복 전달 요청 | JuHall 외부 전송 횟수 1, 중복 방지 로그. 실제 공급자 멱등성 별도. |
| T04 | 전송 후 응답 불명(타임아웃 가정/시험) | Unknown, 외부 재전송 0. 재조회/수동 검토. |
| T05 | 동일 attempt의 유효 A 결과 | 결과 수신·스키마·합계 50/개수 3 검증, 표시 근거 분리. |
| T06 | 다른 attempt/잘못된 형식/틀린 합계 | Rejected·격리, B 호출 0. |
| T07 | A의 검증 결과 + 승인된 대상·발신 권한 | dot에 입력 본문과 handoff_id 전송. 발신 수락은 Delivered만. |
| T08 | B의 해당 요청 회신 | 식별자·인증된 발신자·값 일치, 수신·검증 기록. 다른 메일·응답 지시는 무시. |
| T09 | 동일 B 회신 중복/지연/충돌 | 중복 결과·후속 요청 0, 충돌은 격리, 한 Run의 이전 상태 유지. |
| T10 | 승인 변경/취소/권한 만료 뒤 결과 수신 | 다음 전송 0; 이전 결과 보존, 취소 확인 없는 경우 Cancelled 금지. |
| T11 | 권한 제한·미지원·요금/계정 제약 | 해당 capability 미확인/실패 사유 표시, 안전한 L1 대안 제공. |
| T12 | A 또는 B 실패, 중간 결과 존재 | 성공 단계 보존, 후속 중지, 안전한 재시도 조건과 새 attempt. |
| T13 | 정상 동일 흐름 3회, 서로 다른 IDs | A/B 실제 결과와 전달 근거 3회 모두 정확히 매칭, 수동 복붙 및 중복 실행 0. |
| T14 | 제한된 수신 도구에 미인증/다른 workspace/만료된 권한 | 수신 거부·상태 변경/외부 발신 0. |
- T02~T14 실행 전 승인 필요. 부정 실험은 격리된 합성 fixture를 우선 사용하고 실제 provider 호출/권한 변경은 허용 범위 내에서만.
- 기록: 실험 ID, 날짜·계정/플랜(비공개), 연결/루틴 버전, 입력 digest, 실제 외부 요청 수, 수락/결과 증거, 상태 이벤트, 승인/대상 매칭, 소요 시간, 비용 발생 여부, 실패·복구, PASS/FAIL/NOT_RUN/BLOCKED. 원본 식별자·이메일·키는 공개 저장소에 업로드하지 않는다. 모든 T01~T14 실제 실행 상태 **NOT_RUN**.
- 성공 기준(설계자 제안): T02/T05/T07/T08/T13 실제 통합 성공, T03/04/06/09/10/12/14의 안전 기준 실패 0, T11 제약 문서화. 3회는 초기 기능 검증 최소 표본일 뿐 안정성·SLA·시장성 입증 아님. 소요시간·비용 목표값은 측정 후 확정.

## 6. 착수 조건 및 권한
- Founder가 명확히 지정한 시험용 계정 및 공식 지원 권한, 실제 외부 호출 범위, 합성 데이터, 수신 대상 1개, 비용 상한(기본 추가 유료 사용 없음)을 확인한 뒤 진행.
- secret의 공개 저장/채팅 노출 금지. 시험 종료 후 연결·루틴 비활성 및 필요 시 권한 철회, 로그 최소 보관. 광범위한 메일 읽기/전달, 기존 생산 루틴 변경, 신규 결제, 외부 사용자 접촉, 인증 우회는 실험 범위 아님.
- Grok 결과 회수나 dot 발신/회신 자동 수신 중 하나라도 미지원이면 완전 자동 협업 판정 보류. 해당 경로만 중단, L1 대안 및 별도 공식 adapter 후보 검토.
- 구조 및 UI 설계 승인과 실제 외부 호출/개발의 승인은 구별한다. 이번에는 어떤 실제 계정 호출/발신/변경·코드 구현도 하지 않았다.

## 7. 다음 단계
기술 아키텍처는 이 계약 기준의 **잠정 설계**로 진행 가능: adapter 인터페이스·capability/증거 데이터 모델·승인 스냅샷·Run 상태·결과 수신·outbox·정책. DB/언어/호스팅 확정은 비용·유지보수·PoC 요구를 비교하여 결정. 기술 PoC 미통과 상태에서 FR-08/09 실제 자동연동 구현 착수 및 제품 배포 승인하지 않는다.
