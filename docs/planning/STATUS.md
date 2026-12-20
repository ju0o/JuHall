# JuHall — 프로젝트 재개 카드
- 프로젝트: JuHall (이전 가칭 Agent Atlas/JuCrew) / PRD v1.0
- 확인일: 2026-12-21 KST
- 이번 목표: Master WBS 작성 및 개발·PoC·QA·배포 의존성/수용 기준 정리. 구현·배포 미착수.
- 원본: [PRD](PRD.md), [운영 지침](PROJECT_GUIDELINES.md), [조사 기록](RESEARCH.md), [IA](IA.md), [User Flow](USER_FLOW.md), [Lo-fi](WIREFRAME.md), [Hi-fi UI 설계](UI_DESIGN.md), [기술 PoC](TECHNICAL_POC.md), [기술 아키텍처](TECHNICAL_ARCHITECTURE.md), [데이터 모델/ERD](DATA_MODEL.md), [DBML](schema.dbml), [데이터 사전](DATA_DICTIONARY.md), [API 명세](API_SPEC.md), [OpenAPI](openapi.json), [Master WBS](MASTER_WBS.md).
- 현재 단계: Master WBS v0.1 작성 완료(55개 작업/117개 선행 링크, NOT_STARTED 48·WAIT_GATE 7, 54 API/29 table/63 검증 기준 연결, 구조 검사 오류 0; 실제 작업 미착수). API v0.1 작성 완료(37개 경로/54개 동작/81개 schema/10개 예시, JSON Schema·구조 검수 오류 0; 전체 전용 OpenAPI validator 및 API-01~22 서버 테스트 미실행). 데이터 모델 v0.1 설계 완료(29개 테이블/323개 필드/78개 FK, 구조 검사 오류 0; DBML 전용 파서·SQL·DB 및 D01~D16 미실행). 기술 아키텍처 v0.1 잠정 설계 완료(React/TypeScript/Vite + React Flow, Go, PostgreSQL, Supabase Auth/DB 및 Render 후보). PoC 설계 완료, 실제 T01~T14 NOT_RUN. 기존 핵심 Hi-fi 10개 + 예외 6개 + 폭별 2개 / 6개 로컬 컴포넌트 세트 39변형 / 구조 검수 완료; 클릭용 검증 프레임 14개 추가(11개 과업 시작 허브 포함), 총 119개 이동 readback. [Figma](https://www.figma.com/design/trNxd1KczVCDm4ef62fnVn?node-id=6-2).
- 확보: Founder 인터뷰 8/8, 제품 방향·명칭 확정, FR-01~16 IA 매핑, P0 FR-01~10 사용자 흐름 연결. Lo-fi 24개/이동 190개 유지. Hi-fi 10개/이동 82개, 내부 프레임 481개 중 Auto Layout 479개, 경계 초과·대상 누락 0건, 변수 컬렉션 2개(각 24개). 신규 시안 8개와 39개 specimen 인스턴스, 신규 시안 인스턴스 32개; 14개 상태 문구 검수. [컴포넌트·상태](https://www.figma.com/design/trNxd1KczVCDm4ef62fnVn?node-id=11-2).
- 미확인: 전체 Hi-fi 예외·모바일 화면, 기존 Hi-fi의 컴포넌트 적용, 동적 반응형, 실제 Present 클릭(Loading 미완료로 보류) 및 사용자 수요·사용성, 에이전트 간 양방향 연동 및 결과 수집, 국가별/계정별 가격·가용성, 브랜드 상표/도메인, 스택 실제 검증·공급자 확정·운영비·데이터 보존 기간·DB 제약/RLS 실행 검증·수익화.
- 다음 한 가지: PL-01 전체 기획 문서 정합성 검수(PRD·IA·Flow·Figma·데이터·API·WBS 대조, 충돌/미확인 구분 및 필요한 수정). 이후 PL-02 개발 에이전트 인수인계 문서. 실제 T01~T14 실행은 시험용 계정·권한·외부 호출 범위 승인 후 진행. FR-08/09 실제 자동 실행 구현 착수는 통합 검증 전 보류. 실제 Present 및 사용자 테스트는 별도 진행. [UX 시나리오 허브](https://www.figma.com/design/trNxd1KczVCDm4ef62fnVn?node-id=14-51).
- 저장 위치: ju0o/JuHall, docs/planning/.
- 변경 관리: 명칭과 방향은 Founder 확정. 세부 UI와 모집 수치, 미검증 기술 사양은 잠정. 새 결정이나 검증 근거로 정본 갱신.

재개: "JuHall 프로젝트 이어서 진행해줘. docs/planning/STATUS.md와 PRD.md가 기준이야."
