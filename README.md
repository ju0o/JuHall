# JuHall

**서로 다른 AI 에이전트가 하나의 팀으로 업무를 서빙하는 공간.**

JuHall은 개인이 사용하는 AI 에이전트를 등록하고 업무 및 자동화의 관계를 시각화하며, AI가 제안한 협업 계획을 사용자의 승인 아래 실행하도록 지원하는 개인용 에이전트 관리 플랫폼이다.

## 기획 정본

| 문서 | 내용 |
|---|---|
| [PRD v1.0](docs/planning/PRD.md) | 제품 정의, Founder 결정, 기능 범위, 수용 기준 |
| [프로젝트 운영 지침](docs/planning/PROJECT_GUIDELINES.md) | 연결 등급, 상태·승인·공유 정책, 디자인 및 검수 기준 |
| [초기 조사 기록](docs/planning/RESEARCH.md) | 에이전트 생태계, 공식 출처, 경쟁 제품, 기술 근거 |
| [IA v1.0](docs/planning/IA.md) | 화면 계층, 메뉴 구조, 요구사항 연결 및 화면 상태 |
| [User Flow v1.0](docs/planning/USER_FLOW.md) | 사용자 여정, 업무 승인·실행·실패·복구 흐름 |
| [Lo-fi 화면 명세](docs/planning/WIREFRAME.md) | 프레임 구성, 상태, 레이아웃, 검증 기준 및 실제 Figma 링크 |
| [Hi-fi UI 설계 v0.3](docs/planning/UI_DESIGN.md) | 핵심 10개, 예외·폭별 8개 화면, 컴포넌트 6세트/39변형 및 검수 |
| [기술 PoC 계획 v0.1](docs/planning/TECHNICAL_POC.md) | 공식 연결 근거, 두 후보 경로, 데이터·승인 계약, 14개 실험 기준 |
| [기술 아키텍처 v0.1](docs/planning/TECHNICAL_ARCHITECTURE.md) | 잠정 스택, 모듈 경계, adapter 계약, 실행 일관성, 보안 및 비용 후보 |
| [데이터 모델/ERD v0.1](docs/planning/DATA_MODEL.md) | 29개 테이블 및 상태·승인·실행 무결성, 검증 16개 |
| [DBML v0.1](docs/planning/schema.dbml) | 323개 필드·78개 FK 설계, 복합키 및 인덱스 |
| [데이터 사전](docs/planning/DATA_DICTIONARY.md) | 전체 필드 타입·필수 여부·키 연결 |
| [API 명세 v0.1](docs/planning/API_SPEC.md) | 54개 동작, 오류·멱등성·승인 및 실행 계약, 22개 검증 계획 |
| [OpenAPI v0.1](docs/planning/openapi.json) | 37개 경로·81개 schema, 요청/응답·인증·예시 |
| [Master WBS v0.1](docs/planning/MASTER_WBS.md) | 55개 작업·117개 선행 관계, 역할·Gate·검증 기준 연결 |
| [PL-01 통합 기획 QA](docs/planning/PLANNING_QA.md) | 문서 충돌 수정, 실제 Figma 읽기 검수, 구조 검증 및 미확인 목록 |
| [PL-02 개발 에이전트 인수인계](docs/planning/HANDOFF.md) | 고정 기획 기준선, 역할·작업 순서·수용 기준·승인 및 보고 방식 |
| [PL-03 기술 결정안 ADR-001](docs/planning/ADR-001_TECH_STACK.md) | 기술 추천 조합·공식 버전/라이선스·인프라/모델 비용·권한/검증 기준 |
| [프로젝트 재개 카드](docs/planning/STATUS.md) | 현재 단계, 미확인 항목, 다음 행동 |

## 현재 상태

- Founder 인터뷰 및 제품 방향 정립
- 기획·지침·IA·User Flow 기준선 수립, [Lo-fi Figma](https://www.figma.com/design/trNxd1KczVCDm4ef62fnVn) 24개 프레임 및 190개 프로토타입 이동 구조 검수 (실제 클릭 미검증)
- [Hi-fi 핵심 화면](https://www.figma.com/design/trNxd1KczVCDm4ef62fnVn?node-id=6-2) 10개 및 이동 구조 82개, 시맨틱 변수 기반 디자인 시스템 기초 작성 (실제 클릭·사용성 미검증)
- [디자인 시스템·상태 시안](https://www.figma.com/design/trNxd1KczVCDm4ef62fnVn?node-id=11-2) 컴포넌트 6세트/39변형, 예외 6개 및 폭별 2개 신규 화면 (정적 시안, 실제 클릭 미검증)
- [UX 검증용 시나리오](https://www.figma.com/design/trNxd1KczVCDm4ef62fnVn?node-id=14-51): 11개 과업 시작점, Hi-fi 페이지 이동 119개 구조 검수. 실제 Present 클릭은 로딩 지연으로 미수행, 외부 사용자 검증 미수행.
- 기술 PoC 계획 작성 및 공식 근거 재확인(실험 14개 미수행, 제품 구현 미착수)
- 기술 아키텍처 잠정 설계: React/TypeScript/Vite, Go, PostgreSQL, 워크플로우 영속 큐; Supabase 및 Render 후보. 실제 연동·인프라·비용 미검증.
- ERD/DBML/데이터 사전 작성, 구조 검수 오류 0. DBML 전용 파서·DB 생성·데이터 검증 16개 미실행.
- API/OpenAPI 설계 작성 및 JSON Schema/참조/예시 검수 오류 0. 전용 OpenAPI 전체 validator·API 서버 테스트·실제 외부 연동 미실행.
- Master WBS 작성: 55개 작업, 54 API·29 table·63 검증 기준 추적, 구조 검사 오류 0. PL-01 문서 검수·PL-02 인계 패키지·PL-03 기술 결정안 PASS. PL-04 명시 개발 착수 승인 대기. 실제 구현·유료 사용 미수행.
- 외부 사용자 수요 및 실제 에이전트 간 협업 미검증
- 제품 구현 및 배포 미착수

명칭: JuHall (Founder 확정, 2026-12-20). 이전 가칭 Agent Atlas 및 JuCrew는 사용하지 않는다.
