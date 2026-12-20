# JuHall — ADR-001 기술 스택·인프라 결정안 (PL-03)

- 확인일: 2026-12-21 KST
- 상태: **추천 기술 구성 결정안 작성 완료 / Founder 개발 승인 및 실환경 검증 전**. 본 ADR은 PL-03 산출물이며 G-DEV(PL-04), G-MODEL(W-07), G-POC(P-01), G-INTEGRATION(P-07), G-RELEASE(L-02)를 승인하지 않는다.
- 기준 커밋: [`fadd58ef07e0c2d72fe804640917289630bba039`](https://github.com/ju0o/JuHall/commit/fadd58ef07e0c2d72fe804640917289630bba039). [PRD](PRD.md), [TECHNICAL_ARCHITECTURE](TECHNICAL_ARCHITECTURE.md), [DATA_MODEL](DATA_MODEL.md), [API_SPEC](API_SPEC.md), [TECHNICAL_POC](TECHNICAL_POC.md), [HANDOFF](HANDOFF.md), [MASTER_WBS](MASTER_WBS.md).
- 결정 범위: 초기 로컬 구현 기술과 유료 운영 시 검토할 기본 후보. 실제 계정 개설, 결제, 공급자/모델 호출, 제품 코드, 인프라 변경, 배포 없음.

## 1. 결정

| 영역 | 추천 | 판단 이유 / 바뀌는 조건 |
|---|---|---|
| 제품 | 데스크톱 중심 웹, 공개 Explore + 개인 My Hall | 웹 우선 공유/배포가 용이. P0 FR-01~10 유지. 개인 관리/실행 도메인은 분리 |
| UI | React 19.3 계열 + TypeScript + Vite 8.4 계열 + React Flow 13 | 캔버스와 편집 상태, 타입 기반 API 연계. 신규 프로젝트라 v13 기준으로 시작, 빌드·접근성 확인 후 정확한 버전 lock |
| 실행 백엔드 | Go 1.27 지원 계열, stdlib net/http, pgx v5/pgxpool | HTTP/API/worker 동시 처리와 단일 서버 배포; DB 계약·테스트 중심. 기존 잠정 Go 설계 유지 |
| DB | 로컬 PostgreSQL 17 지원 계열, 클라우드 Supabase PostgreSQL 17 우선 | 관계형 무결성·트랜잭션·RLS·영속 큐. 운영 DB 실제 major 확인 후 같은 버전으로 검증. PostgreSQL 18/19 강제 도입 안 함 |
| 인증 | Supabase Auth 후보, 자체 회원 비밀번호/토큰 발급 구현 안 함 | 공식 JWKS·세션 관리, 개발 시 로컬 Supabase Auth 시험; 서버에서 JWT 및 workspace membership 검증 |
| Run 엔진 | Postgres transactional outbox/dispatch_jobs + inbox + lease/fencing | 외부 전달과 DB 상태가 함께 실패할 수 있음을 명시. Redis/Kafka/Temporal은 실제 부하·장애 증거 전 제외 |
| AI Planner | OpenAI Responses API의 JSON Schema 구조화 출력, Luna 1차 후보/Terra 비교 | 실제 도구 호출 없는 계획 초안. Sol은 필요 시 비교. 공급자·모델 참조는 설정으로, factory 없이 간단한 adapter interface |
| 배포 | Go가 빌드된 SPA 정적 자산 제공 + API + worker 단일 OCI 컨테이너; Render Singapore 후보 | 동일 origin, 별도 프론트 호스팅·API 비용/복잡도 감소. 실제 always-on 유료 운영은 별도 승인 |
| 운영 데이터 | Supabase Seoul 우선 검토; Singapore co-location 대안 | 서울 저장소가 서버·LLM 전체 경로의 국내 처리 보장을 뜻하지 않음. 실측·보안·국외 처리 검토 전 클라우드 확정 아님 |
| 로컬 비용 | 추가 신규 서비스 지출 0, mock/fixture만 | 사용자 기존 장비에서 로컬 재현 목표. 실제 AI·외부 연동 별도 승인 |

### 비교한 대안 (설계 판단이며 성능 벤치마크 아님)

| 선택 | 장점 | 비용/복잡도 및 판정 |
|---|---|---|
| Go + React | API와 장시간 worker 경계를 단순화, 기존 계획과 일치 | 프론트 TS, 백엔드 Go 두 언어 필요. **추천**: 문제 발견 시 수정 범위 분리. Agent가 Go를 안정적으로 빌드/QA하지 못하면 근거를 기록하고 재검토 |
| TS 풀스택 (Node.js LTS) | 타입·생태계 공유, 초기 웹 개발 편의 | 장기 작업과 queue 처리는 별도 설계가 필요. 현재 Go 계약을 바꿀 뚜렷한 근거 없음. Go 미충족 시 대안 |
| Python API/worker | AI SDK·데이터 분석 편의 | 계획은 외부 모델 API의 제한된 JSON 응답이므로 Python 별도 실행층이나 ML 런타임 불필요. 특화 모델 필요시 재검토 |
| Rust API | 세밀한 제어·메모리 안전성 | 현재 P0 병목이 언어 성능이라는 근거 없음; 팀/에이전트의 개발·검증 부담 증가. 도입 보류 |
| SPA 대신 Next.js SSR | 공개 검색/SEO 및 서버 렌더링 | 현재 주 사용은 로그인 후 Canvas; 공개 Explore SEO 실험 전 별도 Node runtime 불필요. 공개 페이지 SEO 필요 시 분리 검토 |
| Redis/Temporal/Kafka/그래프 DB | 높은 큐 처리량·복잡한 실행·관계 질의에 도움 | P0 순차 그래프는 PostgreSQL 관계 및 트랜잭션으로 검증할 수 있음. queue lag/claim 경쟁/장애 복구 SLO 실제 미달이면 별도 ADR |
| Supabase Auth/DB + Render | 서울 DB/Auth 선택, 인증·DB 운영 부담 낮춤 | 싱가포르 앱과 리전 간 통신 가능, SMTP/백업/비용 검토 필요. **우선 후보**, 클라우드 사용 미승인 |
| Neon + Render | PostgreSQL 사용량 기반 과금, Singapore DB/서버 공존, 관리형 Better Auth 후보 | 계속 polling하면 scale-to-zero 이점 감소. DB/Auth 전환·JWT/RLS·키/백업 재검증 필요. 비용/지연 또는 기능 미달 시 대안 |
| Render Postgres + Render | DB와 API 동일 지역 및 한 공급자 | 인증 별도 제공자/구성을 해결해야 함. DB 기본 가격만으로 전체 비용 판단 불가. 차선 |
| 자체 VPS/DB/Auth | 지역·리소스 직접 선택 및 제어 | 패치·백업·복구·SMTP·가용성 책임이 Founder에게 집중. 초기 무료 사용자 탐색에는 운영 부담이 큼 |

## 2. 버전·라이선스 기준 (개발 시작 시 lock)

공식 릴리스/정책 페이지 조사 결과를 기반으로 지원되는 계열을 추천한다. 버전 최신성 자체가 품질 증거는 아니다. 정확한 package/컨테이너 digest와 transitive dependencies는 F-01/F-02의 깨끗한 checkout에서 확인 후 기록한다.

| 구성요소 | 기준 버전/정책 | 라이선스·공식 출처 |
|---|---|---|
| Go | 1.27.5 확인(2026-12-08); 1.27 지원 계열, F-01 시 최신 보안 patch | [Go release policy](https://go.dev/doc/devel/release), [LICENSE](https://go.dev/LICENSE) (BSD 계열) |
| Node.js (개발/빌드 전용) | 24 LTS 우선, 26 LTS 대안. Node 22도 LTS로 확인되나 새 프로젝트 기준 24 선택. 제품 컨테이너 최종 runtime에는 Node 없음 | [release schedule](https://nodejs.org/en/about/previous-releases), [LICENSE](https://github.com/nodejs/node/blob/main/LICENSE) |
| React | 19.3 계열(19.3.0 공식 릴리스 확인), patch lock | [versions](https://react.dev/versions), [MIT](https://github.com/react/react/blob/main/LICENSE) |
| TypeScript | 6.0 이상 지원 안정판 중 Vite/React Flow와 호환되는 조합. 6.0은 공식 릴리스 확인; 실제 최신 patch/6.x 호환은 F-01 확인 | [6.0 release](https://devblogs.microsoft.com/typescript/announcing-typescript-6-0/), [Apache-2.0](https://github.com/microsoft/TypeScript/blob/main/LICENSE.txt) |
| Vite | 8.4 정기 patch 대상 확인; 8.3 중요/보안 fix, 8.2 보안 fix 대상(조사 시점). 기존 7.x 강제 유지 안 함. Node 요구 사항과 실제 빌드 확인 | [versions policy](https://vite.dev/releases), [8 release](https://v8.vite.dev/blog/announcing-vite8), [MIT](https://github.com/vitejs/vite/blob/main/LICENSE) |
| React Flow | v13.0.0 출시 확인, v13 호환 patch 및 React 18+/Zustand 5 조건 검토. 패키지 @xyflow/react, 기본 MIT만 사용 | [v13 release](https://reactflow.dev/whats-new/2026-11-16), [migration](https://reactflow.dev/learn/troubleshooting/migrate-to-v13), [MIT](https://github.com/xyflow/xyflow/blob/main/LICENSE) |
| PostgreSQL | 17.12 확인, 17 지원 종료 예정 2029-11-08; 18/19도 지원. 클라우드 버전·확장 실제 조회 필요 | [versioning](https://www.postgresql.org/support/versioning/), [PostgreSQL License](https://www.postgresql.org/about/licence/), [Supabase PG17 upgrade](https://supabase.com/docs/guides/platform/upgrading) |
| pgx | v5 계열, v5.13.0 등록 확인(최신이라고 주장하지 않음) | [Go package](https://pkg.go.dev/github.com/jackc/pgx/v5) (MIT) |
| Supabase SDK/검증 도구 | supabase-js와 vetted JOSE/JWT 검증 라이브러리, SQL migration runner/OpenAPI 검증기/Go test/Vitest/Playwright; 실제 최신 비취약 버전 F-01/02 결정·lock | 공식 repo/package license 및 dependency inventory 검증 후 채택; hosted 서비스는 별도 이용약관/플랜 |

- 한 프론트 패키지 관리 도구만 유지(추천 npm lock + npm ci 또는 사용자의 기존 pnpm lock을 채택하는 경우 동일한 원칙; F-01에서 하나만 선택). Go module go.mod/go.sum 잠금. DB migration 도구는 Go 또는 단순 SQL 기반 한 개, ORM/중복 schema generator 도입하지 않음.
- F-01/F-06에서 설치 버전, lockfile 및 이미지 digest, 직접/전이 라이선스 목록, Go vuln check/npm audit 및 테스트 CI를 기록. 심각도 높은 해당 경로 취약점/권한 우회는 해소 전 배포 금지. 실제 취약점 스캔은 미수행. 제품 자체 라이선스, 폰트/아이콘/상품 로고 재배포 권한 별도 검토; 라이선스 표가 전체 공급망 승인 아님.

## 3. 논리 배치 및 주요 기술 계약

```mermaid
flowchart TD
 U[브라우저 / React Canvas] -->|Bearer JWT| G[Go API 동일 origin]
 U -->|인증 세션| AU[Supabase Auth 후보]
 AU -. JWKS .-> G
 G --> DB[(PostgreSQL)]
 G --> PL[Planner interface]
 PL -->|계획 전용 / 승인 후| M[LLM API]
 DB --> W[Go worker / lease]
 W -->|기본 OFF| A[공식 provider adapter]
 A -. 인증·결과 매칭 .-> I[Ingress / inbox]
 I --> DB
 DB --> G
```

- F-01: 단일 배포 단위, 소스 폴더는 실제 저장소 확인 후 결정. 예시 모듈만 frontend/backend/domain/adapter/migration/test; 구현 경로로 확정하지 않음. 정적 SPA + API path 구분 및 dev proxy, API 오류를 SPA fallback으로 덮지 않음.
- F-02/F-03: DBML/OpenAPI 실제 validator 및 migration 검증. 기존 DM-01~18/54 operationId/29 table 경계 유지. SQL 파라미터 바인딩, version·승인·Run·job·event 원자 기록, lease/fencing, partial indexes/FK. 임의 URLs 및 공급자 호출 OFF. API 명세가 초기 아키텍처의 가칭 path보다 우선.
- E-01~07: local synthetic fixture에서 독립 상태 축(dispatch/execution/result/control/goal), 수동 evidence와 실제 evidence 구분. external boundary의 exactly-once 보장 불가, ACK는 완료가 아님, Unknown 무근거 재전송 금지.
- A-01~04: T01~T14 결과 + 실증 경로의 계정·권한·인증이 확정된 경우만 실제 adapter. 범용 A2A/MCP gateway, 외부 provider 계정 제어, browser UI 자동조작은 P0 기본 아님.

## 4. 인증·DB 접속·암호화 권한

### 인증과 테넌트 경계 (F-02/03/04, Q-01)
- 초기 개인 workspace, Supabase Auth email/password 테스트를 로컬에서 수행(로컬 SMTP capture; 외부 메일 발송 0), production signup/verification/reset은 승인된 SMTP 또는 별도 OAuth 결정 필요. 공식 [local stack](https://supabase.com/docs/guides/local-development)과 [SMTP 제한](https://supabase.com/docs/guides/auth/auth-smtp) 확인: 기본 SMTP는 프로젝트 팀 외 주소 발송을 지원하지 않는 테스트 용도. 무료 Auth MAU가 이메일 전달·운영 준비 완료를 뜻하지 않음.
- Browser는 publishable key만; secret/service role, DB password, planner/provider key는 서버 전용. JWT는 공급자 비대칭 키/JWKS(공식 [JWT](https://supabase.com/docs/guides/auth/jwts))를 사용해 설정된 issuer(예: https://<project-ref>.supabase.co/auth/v1), expected audience(공급자 실제 설정과 대조), exp/nbf(있으면), sub 및 허용 알고리즘/signature를 검증. unknown kid는 제한된 JWKS 재조회, 실패 시 거부. issuer/audience 임의 body/헤더/URL 신뢰 금지. 브라우저 토큰 및 비밀 로그 금지. 로컬 fixture signing key/issuer는 운영으로 전달 금지, 운영 설정에서 fixture 인증은 시작 실패. XSS 예방/CSP, 외부 스크립트 최소화, token 처리·logout/갱신·철회 검증.
- 서버가 membership 검증 후 DB transaction마다 신뢰된 workspace context 설정(SET LOCAL 또는 동등한 방법). 모든 private FK/RLS 경계, runtime non-owner/NOBYPASSRLS, migration owner 분리. 설정 누락/다른 tenant/pooled request context leak이 실패해야 한다. PostgreSQL RLS는 API 권한 검증의 추가 방어; worker cross-tenant claim에는 최소 권한 함수/역할만, 실제 payload 처리에는 동일 workspace 재검증. [Supabase RLS](https://supabase.com/docs/guides/database/postgres/row-level-security).
- Supabase API를 private app schema에 노출하지 않음. 서버는 direct connection(TLS, 호스트/인증서 검증) 또는 IPv4-only이면 session pooler 후보. 공식 [connection guide](https://supabase.com/docs/guides/database/connecting-to-postgres)는 direct IPv6, session pooler, transaction pooler 차이를 설명. 장기 worker는 session/direct 우선; transaction pooler 및 prepared statements/세션 상태 조합 별도 검증 없이 채택 안 함.
- 시작값 제안: 단일 컨테이너 API pool max 5, worker pool max 2, worker 동시 1~2, 별도 migration 연결. DB 대기/lock/connection 수와 CPU/RAM을 측정해 늘림. 실제 플랜의 DB max_connections/pooler limit은 배포 승인 전에 조회. readiness는 DB/필수 schema 상태, liveness 최소 진단; DB outage 때 신규 발송·실행 성공 표기 금지.

### 키·데이터 보존 (E-07, Q-03, L-01)
- DM-16 보존: 실행 payload 암호화 AEAD, 서버 키 버전·workspace별 키 분리. 후보 구현 Go 표준 crypto/aes 및 [crypto/cipher](https://pkg.go.dev/crypto/cipher)의 AES-256-GCM, 라이브러리의 무작위 nonce 관리, 인증된 context AAD(tenant/row/purpose/version). 상위 비밀 root key는 서버 비밀 저장소에 환경별/버전별 분리; workspace별 목적 분리된 키를 표준 [HKDF](https://pkg.go.dev/crypto/hkdf)로 용도 분리해 파생하는 후보(배포 전 리뷰). 상위 root key 유출 시 하위 키도 위험할 수 있으므로 운영의 권한 격리와 key rotation은 필수. 기존 payload_blobs.ciphertext에 버전 정의된 envelope(필요 nonce/tag 포함), key_version에 키 버전. 키 유실/rotation/old key 복호화/오류 및 tenant 교차 복호화 실패를 시험. 실제 provider credential은 PoC 후 별도 vault 합의, DB credential_refs는 참조만. 키 원문·토큰·사용자 응답 비노출. 운영 KMS/vault 및 백업된 예전 키의 폐기/복구 경로는 L-01에서 실제 승인 후 선택.
- 개발 fixture 보존 시험은 합성 데이터만. 기존 초안(실행 원문 30일, 운영 metadata 90일, command receipt 활성+종료 후 24시간 잠정, create identity 최소 유지)을 그대로 보존하며 사용자 동의·실제 backup 삭제 정책 전 확정하지 않는다. 삭제·purge·키 폐기와 replay 보호의 관계는 데이터 모델 기준. 장기 retention/법적 준수 및 계정 영구삭제 승인 전 실제 사용자 데이터 공개 운영 금지.
- 한국 사용자라도 서버 Singapore 및 LLM/메일 처리 과정에서 데이터가 외부 지역으로 갈 수 있음. 서울 DB/Auth 선택은 전체 국내 처리 보장 아님. 민감 원문·개인 이메일·접속 토큰을 Planner prompt에 보내지 않음; 공급자 처리위치·보존/제3자·국외 이전 고지/동의 또는 기타 적법 근거의 필요성은 출시 전 정확한 데이터 흐름을 기반으로 별도 검토할 것(법적 적합성 판정 아님).

## 5. AI Planner 모델 결정 및 비용 제어

공식 모델 문서(조사일 기준)의 비캐시 standard text token 단가(USD/1M). 세 후보 모두 구조화 출력 지원 확인. API 접근 국가에 [대한민국 포함](https://developers.openai.com/api/docs/supported-countries); 계정별 모델 접근/결제·한도는 실제 미확인. 사용자의 ChatGPT 구독과 [API 사용 요금은 별개](https://help.openai.com/en/articles/9039756-managing-billing-for-chatgpt-and-the-api-platform)다. 모델의 도구 사용 기능과 JuHall의 provider 연동 L3/L4는 무관.

| API 모델 ID | Input / Output | 4,000 input + 2,000 total billable output 기준 1회 | 1,000회 가정 | 판단 |
|---|---:|---:|---:|---|
| [gpt-6-luna](https://developers.openai.com/api/docs/models/gpt-6-luna) | $0.10 / $0.50 | $0.0014 | $1.40 | 1차 비용 후보; 계획 품질 미검증 |
| [gpt-6.1-terra](https://developers.openai.com/api/docs/models/gpt-6.1-terra) | $1 / $5 | $0.014 | $14 | Luna 기준 미달 시 비교 |
| [gpt-6.2-sol](https://developers.openai.com/api/docs/models/gpt-6.2-sol) | $2 / $10 | $0.028 | $28 | 복잡한 계획의 필요성 실증 후 제한 비교; 상시 기본 모델 아님 |

계산: (input tokens × input price + billable output tokens × output price) / 1,000,000. 출력은 reasoning 등 청구 output 포함한 가정. 실제 청구, retry, cache/서비스별 가격, 환율·세금, 공급자 계정 비용은 별도. 상위 모델 자동 fallback·동시 다중 호출 금지. 현재 지출 0.

- W-03 mock-only: provider key가 없으면 실제 호출이 아니라 모의/수동 경로. [Structured Outputs](https://developers.openai.com/api/docs/guides/structured-outputs)로 형식을 제한해도 도메인 검증·refusal·incomplete/timeout 처리가 필요. JSON Schema 지원 범위 확인, allowed capability/instance ID와 그래프/승인 검사를 서버에서 실행. 모델에 tool/MCP/web search/computer use 미부여, 사용자 실행 권한 없음.
- W-07 시험 제안(Founder 승인 전 실행 금지): 합성 한국어 목표 20개(짧은/다단계/미확인 capability/고의 invalid 입력 조합), Luna와 Terra 먼저 동일 세트 최대 40회, 필요 시 Sol 20회 추가(총 최대 60). 전체 60회를 4k+2k 가정으로 호출 시 최대 표의 단가 합계 $0.868. **신규 API 지출 승인 상한 제안 $5**, 4k input/2k 청구 output 제한 후보·요청 rate 및 타임아웃 20초(API 명세 후보) 설정. 입력에는 실제 개인정보/외부 키 없음. 승인 계정/예산, 현재 가격/API usage 실제 확인 전 비용 보장하지 않음.
- 수용 기준 제안: 20개 중 적절한 유효 계획 18개 이상(정상 목표는 agent/step/mapping 및 순서/사용 가능한 capability 일치; invalid/미지원 목표는 안전한 오류·수동 경로로 판정 기준 사전 고정), 허위 지원/승인 우회/외부 발신 0, JSON/도메인 오류 수신 시 실행 0, 중복 요청 실제 호출 최대 1, p95 응답 목표 20초 이내 또는 명시 timeout/복구. 이는 초기 사전 등록 기준, 표본/실측 전 성능 보장 아님. Luna 충족이면 채택, 미달 시 Terra, 둘 다 미달은 수동/제한 범위 재검토. 모델 참조/설정·가격·테스트 출력·usage 기록.
- 비동기 또는 sync 선택은 API_SPEC bounded synchronous 20초 후보 유지. request key/plan_requests 영속 예약, 동일 요청 재호출 금지, concurrent quota를 사전 차감/예약할 수 있는 내구성 있는 서버 budget counter 설계 후 강제. 응답 손실 unknown 비용은 최악값 예약 유지 후 청구 확인. 현재 기존 plan_requests 토큰 기록만으로 분산 비용 상한이 보장되지는 않음; W-03/W-07에서 global/workspace lock 및 receipt/필요 schema 변경 리뷰, 불충족이면 실제 모델 호출 OFF. 공급자 대시보드 budget/alert는 보조로만. 실사업 비용 초과 위험까지 막는 서버 hard stop 검증.
- [API data controls](https://developers.openai.com/api/docs/guides/your-data): API 데이터 학습 미사용(옵트인 예외), 기본 abuse monitoring 최대 30일(예외 가능), 캐싱 등 별도 retention. 가능한 요청에 store:false; 무보존이 아님. 데이터 최소화 및 실제 account 조건 검토, 비승인 ZDR/국내 처리 약속 금지.

## 6. 인프라·비용·리전

공식 조회일 2026-12-21, USD/월 세금·환율·모델/외부 agent 요금·SMTP/도메인·추가 트래픽/백업 별도. 스펙/지역에서 실제 가용성과 결제 가격, 운영 SLA·부하를 추정하지 않음.

| 배치 | 기본 고정/계산 비용 참고 | 판정 |
|---|---:|---|
| local PostgreSQL + local Auth + mock | 신규 지출 $0 가정(기존 PC 전력/인터넷 제외) | **현재 추천 / 구현 승인 후 사용** |
| Render Free + Supabase Free | $0 기본, DB 500MB/공유 compute·50k MAU, 5GB egress 등; Render 무료 15분 요청/메시지 없음 휴면, Supabase 저활동 1주 휴면 | 비실행 데모 후보만, durable 자동 실행/수신 SLA 약속 금지 |
| Render Hobby Starter급 $7(0.5CPU급/512MB) + Supabase Pro $25 (1 기본 project) | $32/월 시작 | 제한적 비공개 베타 예산 후보. 512MB 적합성·DB 1GB Micro·공급자 약관/팀 규모·부가비용 확인 필요 |
| Render Hobby 1CPU/2GB $25 + Supabase Pro $25 | $50/월 시작 | 메모리/동시성 미달 시 대안. Render Pro workspace가 필요하면 월 $25 별도 + compute |
| Render $7 + Neon Launch의 0.25 CU × 730h × $0.106/CUh = $19.345 | ~$26.35/월 + storage/전송/Auth 등 | Singapore co-location 대안. Neon Free 100 CUh/project/mo 예시로 0.25CU 400h이며 계속 실행 가정의 730h 감당 불가; scale-to-zero/worker polling 실측 |
| Render $7 + Render Postgres 최소 $6 (256MB/100 connections) | $13/월 + storage·별도 Auth 등 | 동일 지역·단순 운영 가능이나 256MB DB 적합성 및 인증 비용·백업 조건 미검증. 단지 더 낮은 기본가 |

공식: [Render pricing](https://render.com/pricing), [free](https://render.com/docs/free), [regions](https://render.com/docs/regions), [Supabase pricing](https://supabase.com/pricing), [compute/spend cap](https://supabase.com/docs/guides/platform/manage-your-usage/compute), [regions](https://supabase.com/regions), [Neon plans](https://neon.com/docs/introduction/plans), [Neon regions](https://neon.com/docs/introduction/regions). Supabase spend cap이 compute hours를 포함하지 않으므로 프로젝트 추가/compute resize 자동 금지 및 실제 청구 확인. Render free 휴면 회피용 비정상 ping 불허. 고정가에 실제 모델 $1.40~$28/1,000회 가정 등을 더해 예산 비교할 수 있으나 사용량은 미관측이다.

- 지역: Render 공식 APAC Singapore, Supabase Seoul(ap-northeast-2) 및 Singapore 제공 확인; Neon Singapore/Managed Better Auth 제공 문서 확인. 운영 후보는 Seoul DB/Auth + Singapore app(개인 업무 저장 위치 우선). 배포 전 실제 한국 사용자 경로와 TLS/DB roundtrip, 10명 합성 동시 사용자 CRUD, 1~2 worker queue 운영 확인. 서울-싱가포르 P95 지연/egress 또는 국외 처리 요구 미달이면 Singapore 동지역 DB 대안 또는 한국 리전 app provider 후보를 별도 ADR에서 재검토. 데이터 이전과 운영 계정 변경은 별도 승인.
- 운영 계획 후보: API 핵심 읽기/쓰기 p95 500ms(동일 시나리오와 합성 입력, 실제 위치 기록), 큐 대기 p95 5초 이하(외부 실행 시간 제외), CPU 여유·메모리 70% 이하 정상 관찰, RLS/중복/승인 우회 실패 0. 수치는 운영 측정 목표 제안이지 실제 SLA 아님. 시작 1 web+worker, 지속 polling backoff; queue age/heartbeat/failed/unknown, readiness, redacted logs, SIGTERM graceful stop([Render maintenance](https://render.com/docs/platform-maintenance)). 배포 전 동일 DB 버전 migration/rollback 또는 forward recovery, backup restore test, key rotation 및 actual failover 환경 검증.
- 초기 제한 베타 운영 예산 **승인안**: 고정 infra $32 기준, 성능 상향 및 별도 비용 전부 다시 승인; W-07 모델 시험 $5는 별도 제안. Founder 목표는 무료 사용자 확보이지만 서비스 운영비 무료를 약속하지 않는다. PL-04는 신규 유료 사용 $0인 로컬 구현만 승인하도록 권장. 실제 공개·가입/SMTP/도메인/개인 데이터 공개 운영 준비는 L-01/02 이후. 

## 7. 결정 검증과 No-Go 기준

| 담당 | 확인해야 할 근거 | 미통과 시 |
|---|---|---|
| F-01/F-05/F-06 | 지정 Go·Node·React/TS/Vite/Flow 조합의 깨끗한 빌드/테스트/GET health; 1440/1024/390 + 키보드 | 필요한 호환 patch 조정 후 해당 작업만 재검증; 프론트 구조와 스택 재선택은 근거 있는 ADR 변경 |
| F-02/F-03/F-04/Q-01 | PostgreSQL 17 시험 migration/rollback, API validator, non-owner RLS + membership, JWT/잘못된 issuer·pooler context·동시 bootstrap | 타 계정 접근/권한 우회 0 기준; 로컬 auth fixture가 운영에서 활성화되면 해당 후보 반려 |
| E-02/03/04/07/Q-03 | 장애/lease/outbox/inbox 및 duplicate/unknown, AEAD·키 rotation·purge/receipt·감사, 실제 외부 발신 0 | 임의 성공/중복/권한 유출 발견 시 해당 실행 격리. 독립 registry 계속 |
| W-07/G-MODEL | 지정 승인·모델 접근·quota reservation·실제 사용량·20개 합성 테스트 기준 | 실제 FR-05 AI 생성 수용 보류, mock/수동 보조만 |
| P-07/G-INTEGRATION/Q-04 | PoC T01~14 및 두 agent 실제 3회/수동 복붙 0·안전 결함 0; 동일 제품 후보 재검증 | 공급자 자동 adapter 개발/활성화 보류, 사용자 관리 및 수동 경로는 독립 가능 |
| L-01/G-RELEASE | 정확한 플랜·리전·DB버전·네트워크·계정 통제·SMTP·키/backup/복구·라이선스·개인정보/삭제 운영 책임·비용 승인 및 실제 부하 | 예산/권한/신뢰 조건 미달이면 공개 배포 금지. 제한판 범위 변경 Founder 승인 필요 |

본 단계의 통과 범위는 설계 추천안과 공식 근거, 비용 산식 및 보안·운영 결정 조건을 정리한 문서 검수다. 전체 제품 구현/버전 호환/실DB/RLS/API/실모델/외부 연동/UX/배포 테스트는 여전히 NOT_RUN. 63개 검증 기준은 계획 수이며 실제 통과 수가 아니다. 

## 8. 다음: PL-04 G-DEV Founder 결정

**추천 승인안(아직 승인되지 않음)**: 로컬 P0 독립 구축부터, 첫 실제 작업 F-01. 이후 WBS 의존성과 Lo-fi/Hi-fi 요구를 따르며 F, R, W(mock), E(격리/수동) 및 해당 slice QA를 진행. 추가 신규 지출 $0, 실제 LLM/외부 에이전트/provider API·메일 발송·계정 개설·구독·도메인 구매·배포 0, P1/P2 금지. 변경할 제품 코드/브랜치/PR의 실제 합의 범위만. 실제 모델/PoC/통합/출시·비용은 각 별도 Gate 승인. G-DEV 승인 전 제품 개발 미착수.

검수/문서 결정만 완료하며 Founder에게 위 승인안(대상·예산·금지 범위)을 명시적으로 확인받는 것이 다음 작업이다.
