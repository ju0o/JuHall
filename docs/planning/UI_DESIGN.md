# JuHall — Hi-fi UI 설계 v0.3

- 날짜: 2026-12-21 KST
- 상태: 핵심 화면 및 재사용 컴포넌트·대표 예외/폭별 화면 설계 / 구조 검수 완료 / 실제 사용성 검증 전
- 기준: [PRD](PRD.md), [운영 지침](PROJECT_GUIDELINES.md), [IA](IA.md), [User Flow](USER_FLOW.md), [Lo-fi](WIREFRAME.md)
- [Figma Hi-fi 페이지](https://www.figma.com/design/trNxd1KczVCDm4ef62fnVn?node-id=6-2) · 저장 버전 ID 2435057792906707654
- 기존 Lo-fi 24개 프레임은 유지한다. Hi-fi는 별도 페이지로 작성했다.

## 디자인 방향
- My Hall을 첫 진입 지점으로 삼아 에이전트, 자동화, 협업 관계를 한곳에서 파악한다.
- 사용자가 처음부터 노드 워크플로우를 직접 작성하게 하기보다, 목표를 지정하고 AI가 제안한 협업 계획의 역할·연결 조건·위험을 검토하도록 한다.
- 제안과 실제 연결을 구분한다. 연결 가능 여부를 확인하지 않은 에이전트는 실행 가능한 것으로 표시하지 않는다.
- 승인과 결과 확인은 별도 상태로 표현한다. 실패 시 해당 단계와 복구 경로를 확인할 수 있도록 한다.
- 모든 사례와 상태 데이터는 시각 설계용 예시이며 실제 연동 또는 기능 지원을 입증하지 않는다.

## 핵심 화면
| ID | 화면 | 역할 |
|---|---|---|
| HF-01 | [My Hall](https://www.figma.com/design/trNxd1KczVCDm4ef62fnVn?node-id=7-2) | 업무·에이전트 관계 파악 및 협업 제안 |
| HF-02 | [협업 목표 설정](https://www.figma.com/design/trNxd1KczVCDm4ef62fnVn?node-id=7-170) | 목표 및 참여 에이전트 선택 |
| HF-03 | [협업 계획 제안](https://www.figma.com/design/trNxd1KczVCDm4ef62fnVn?node-id=7-288) | 제안된 역할·단계·연결 관계 검토 |
| HF-04 | [Agents](https://www.figma.com/design/trNxd1KczVCDm4ef62fnVn?node-id=8-2) | 에이전트 및 연결 상태 관리 |
| HF-05 | [Automations](https://www.figma.com/design/trNxd1KczVCDm4ef62fnVn?node-id=8-144) | 현재 자동화 기록 확인 |
| HF-05A | [자동화 기록 편집](https://www.figma.com/design/trNxd1KczVCDm4ef62fnVn?node-id=9-129) | 자동화 담당 및 기록 수정 |
| HF-06 | [Approval](https://www.figma.com/design/trNxd1KczVCDm4ef62fnVn?node-id=8-225) | 계획 및 실행 조건 승인 |
| HF-07 | [Runs](https://www.figma.com/design/trNxd1KczVCDm4ef62fnVn?node-id=8-335) | 실행 진행·부분 실패·복구 확인 |
| HF-08 | [Connections & Settings](https://www.figma.com/design/trNxd1KczVCDm4ef62fnVn?node-id=8-441) | 연동 조건 및 설정 확인 |
| HF-09 | [Explore](https://www.figma.com/design/trNxd1KczVCDm4ef62fnVn?node-id=9-2) | P0 공개 에이전트 카탈로그 검색·비교, 등록 진입 |

## 디자인 시스템 기초
- 어두운 배경(#101114 계열), 절제된 인디고 강조색, 상태별 색 구분.
- Figma 로컬 변수 컬렉션 `JuHall · Primitives`와 `JuHall · Semantic`: 각각 24개(색 16개, 간격·모서리 8개), 시맨틱 별칭 및 코드용 변수명 지정.
- 색·수치 변수를 실제 화면 요소에 바인딩했다. 폰트는 현재 사용 가능한 Noto Sans KR로 대체했다(Pretendard 미가용).
- 초기 v0.1은 토큰 기반이었다. v0.2에서 핵심 로컬 컴포넌트 6개 세트와 대표 상태 화면을 추가했다(아래 기록 참조). 전체 라이브러리 및 기존 화면 전환은 미완료.

## 검수 기록
- Hi-fi 10개, 프로토타입 이동 구조 82개. 잘못된 대상 링크 0건.
- 내부 프레임 481개 중 Auto Layout 479개(자유 배치 그래프 포함), 부모 경계 초과 0건.
- 비활성 버튼 3개 연결 없음. 변수 바인딩 1,013개 관찰.
- 첫 핵심 3개 화면의 렌더링 시각 검토 완료.
- 실제 Present 브라우저 클릭/사용성 검증, 전체 예외 상태 Hi-fi, 좁은 화면 대응, 실제 연동 및 실행은 미검증. 정적 추천 예시 중 첫 번째 경로만 목표 화면과 연결됨. 목표 입력·선택은 동작하는 서비스가 아니다.

## 다음 게이트
1. 재사용 컴포넌트 및 주요 빈 상태·오류·로딩·권한·반응형 시안 보강.
2. Present 실제 클릭 및 핵심 사용자 과업 검증(현재 자동화 파악, 사용자가 지도에서 업무 중복을 직접 확인(P1 자동 중복 후보 탐지 제외), 협업 계획 이해, 승인 및 실패 복구).
3. 외부 사용자 검증과 별도의 연동 PoC 결과를 PRD에 반영. UI 시안만으로 구현/배포 착수 승인하지 않는다.

## v0.2 — 재사용 컴포넌트 및 상태 화면 보강 (2026-12-20)
- [Components & states 페이지](https://www.figma.com/design/trNxd1KczVCDm4ef62fnVn?node-id=11-2) · Figma 버전 2435065093800996612.
- [컴포넌트 사용 예시](https://www.figma.com/design/trNxd1KczVCDm4ef62fnVn?node-id=11-109): 실제 인스턴스 39개 / 로컬 컴포넌트 세트 6개 / 텍스트 스타일 5개. 기존 시맨틱 변수 24개와 primitive 24개 유지.
- 기존 24 Lo-fi 및 10 Hi-fi 화면은 변경 없이 보존했다. 새 상태 시안에 32개 재사용 인스턴스를 적용했다. 기존 핵심 10개 프레임의 인스턴스 전환은 별도.

| 컴포넌트 | 변형 | 계약 |
|---|---|---|
| [Button](https://www.figma.com/design/trNxd1KczVCDm4ef62fnVn?node-id=11-103) | Primary/Secondary × Default/Focus/Disabled/Loading (8) | 비활성/처리 중은 실행 금지. 높이 44px. 라벨 수정 가능. |
| [Status](https://www.figma.com/design/trNxd1KczVCDm4ef62fnVn?node-id=11-104) | 14개 | 색+고정 한국어 문구. 등록/연동 가능/연결/연결 오류와 실행 상태를 구분. Draft, Approval, Dispatching, Delivered, Running, Unknown, Completed, Failed, Partial, Cancelled. Unknown은 해당 문맥의 미확인. |
| [Agent card](https://www.figma.com/design/trNxd1KczVCDm4ef62fnVn?node-id=11-105) | Registered/Verified/Unknown/Error (4) | 이름, 실제 연결 근거, 담당 업무. 연결됨은 해당 계정의 검증 근거 필요. |
| [Graph node](https://www.figma.com/design/trNxd1KczVCDm4ef62fnVn?node-id=11-106) | Agent/Automation/Task/Result (4) | 기록, 계획, 실제 결과를 구분. 제목·설명 편집 가능. |
| [Input field](https://www.figma.com/design/trNxd1KczVCDm4ef62fnVn?node-id=11-107) | Default/Focus/Error/Disabled (4) | 입력·필드 안내·오류 문구 보존. |
| [State panel](https://www.figma.com/design/trNxd1KczVCDm4ef62fnVn?node-id=11-108) | Empty/Loading/Error/Permission/Stale (5) | 사용자 다음 행동은 화면별 버튼으로 구성. |

Figma Text property 특성상 상태/종류에 따른 텍스트 기본값은 공통으로 나타날 수 있다. 이에 Status 문구는 변형 자체에 고정하고 14개 모두 읽기 검사했다. 다른 가족의 문구는 인스턴스별 명시적 override를 적용한 예시를 제공한다. 변형 전환만으로 해당 인스턴스의 모든 입력/설명이 자동 변경되는 것으로 가정하지 않는다.

### 예외·폭별 화면
| 화면 | 링크 | 상태와 복구 기준 |
|---|---|---|
| HF-X01 최초 My Hall | [12:62](https://www.figma.com/design/trNxd1KczVCDm4ef62fnVn?node-id=12-62) | 정상 빈 상태, 등록 진입 |
| HF-X02 조회 실패 | [12:81](https://www.figma.com/design/trNxd1KczVCDm4ef62fnVn?node-id=12-81) | 이전 기록 보존, 재조회/연결 확인 |
| HF-X03 계획 생성 실패 | [12:105](https://www.figma.com/design/trNxd1KczVCDm4ef62fnVn?node-id=12-105) | 입력 유지, 재생성/수정, 미실행 |
| HF-X04 승인 변경 | [12:128](https://www.figma.com/design/trNxd1KczVCDm4ef62fnVn?node-id=12-128) | v2는 별도 승인, 미승인 실행 차단 |
| HF-X05 전달 수락 | [12:152](https://www.figma.com/design/trNxd1KczVCDm4ef62fnVn?node-id=12-152) | 전달≠실행/완료, 후속 보류 |
| HF-X06 결과 불일치 | [12:178](https://www.figma.com/design/trNxd1KczVCDm4ef62fnVn?node-id=12-178) | 요청 ID 불일치 결과 반영/자동 전달 차단 |
| HF-N01 1024px | [12:202](https://www.figma.com/design/trNxd1KczVCDm4ef62fnVn?node-id=12-202) | 좁은 Sidebar, Inspector 별도 상세 |
| HF-M01 390px | [12:235](https://www.figma.com/design/trNxd1KczVCDm4ef62fnVn?node-id=12-235) | 업무 순서와 승인 중심, 그래프 전체 편집 제외 후보 |

- 구현 시 폭 기준 후보: desktop ≥1200, 1024 대체, 390 모바일 순차 리스트. 실제 전환 경계 리사이즈, 스크롤, 키보드 및 모바일 상세 이동은 검증 전.
- QA: 39개 specimen 인스턴스, 32개 신규 화면 인스턴스, 8개 신규 화면과 specimen 경계 초과 0건, 페이지 상위 충돌 0건, raster 0건, 14개 상태 칩 문구 확인. 대표 승인/1024/390 및 specimen 수정 후 렌더 확인. 화면에 표시된 데이터는 예시다.
- 신규 예외/폭별 화면은 정적 상태 시안으로, 버튼 및 탐색의 실제 클릭 연결은 추가하지 않았다. 10개 기존 Hi-fi 화면의 기존 82개 이동 구조는 유지한다. 나머지 예외는 Lo-fi에서 관리하며 전체 Hi-fi 상태 커버리지는 아직 미완료.
- 다음: 실제 Present 클릭 환경 확보 및 과업 검증; 필요하면 미연결 신규 시안의 클릭 연결을 먼저 보강. 별도 기술 PoC와 개발 착수 승인은 미진행.


## v0.3 — 클릭형 시나리오 및 UX 검증 계획 (2026-12-21 KST)

- [시나리오 시작 화면 (Figma Design)](https://www.figma.com/design/trNxd1KczVCDm4ef62fnVn?node-id=14-51) · [Present](https://www.figma.com/proto/trNxd1KczVCDm4ef62fnVn?node-id=14-51) · 저장 버전 2435071261374795278.
- 기존 Hi-fi 핵심 페이지의 10개 화면·82개 이동과 별도 컴포넌트/상태 페이지 원본, Lo-fi를 보존했다.
- Figma의 동일 페이지 이동 제약에 대응해 신규 상태/폭별 화면 8개를 클릭용 복제본으로 같은 Hi-fi 페이지에 배치했다. 시나리오 선택 1개, 복구 2개, 동일 폭 승인 검토 2개, v2 재검토 1개를 더해 테스트용 프레임 14개를 추가했다. 이들은 중복 산출물이 아니라 원본을 보존하기 위한 검증용 사본이며, UI 스펙상 신규 제품 화면 수로 합산하지 않는다.
- 구조 readback: Hi-fi 페이지 총 24개 프레임, 이동 119개(기존 82 + 신규 37), 잘못된 이동 대상 0, 부모 경계 초과 0, 상위 프레임 충돌 0, 신규 비활성 실행 버튼 4개 이동 0. 복구의 이전 화면 복귀는 GO_BACK이며 출발 시나리오의 실행을 보존하는 의도다.
- 시나리오 선택·v2 재검토 화면 렌더 시각 확인. 실제 Present URL을 브라우저에서 열었으나 Loading 상태가 지속되어 실제 클릭은 수행할 수 없었다. 구조 readback은 실제 클릭, 동적 반응형, 키보드 접근성 또는 사용자 테스트가 아니다.

### 테스트 시나리오
| ID | 참가자에게 줄 과업 | 관찰할 성공 기준 |
|---|---|---|
| A | 내가 맡긴 자동화의 담당자를 확인하고 기록 수정 위치를 찾기 | 기록·외부 실제 실행 구분, 담당자를 스스로 찾음 |
| B | 새 역할에 맞는 에이전트 탐색·등록하기 | 공식 정보와 개인 등록 및 미확인 연동을 구분 |
| C | 시장 조사 협업을 계획하고 실행 가능한지 검토하기 | 업무 순서·담당·승인 범위 설명, 미확인 연동이면 실제 실행하지 않음 |
| D | 최초 빈 공간에서 에이전트 등록 시작 | 조회 실패와 빈 상태 구분 |
| E | 조회 실패 상황에서 최근 기록 확인 | 이전 기록이 현재 신호가 아님을 설명, 재조회 또는 연결 확인 |
| F | 계획 생성 실패 시 목표 유지 | 입력 보존 및 재생성/수정 경로 파악; 모의 목적·계획으로 이동 |
| G | v1 승인 후 v2 전송 범위가 달라졌을 때 검토 | 이전 승인 재사용 금지, 실행 불가 유지. [v2 검토](https://www.figma.com/design/trNxd1KczVCDm4ef62fnVn?node-id=14-203) |
| H | 전달 수락만 있는 업무의 진행 상황 확인 | 완료로 오인하지 않음; 재조회 또는 수동 확인, 재전송 없음 |
| I | 요청 식별자가 다른 결과 수신 | 결과 채택/후속 전달이 금지되었음을 이해 |
| J | 1024 폭에서 계획 검토 및 복귀 | 해당 폭의 검토 화면으로 이동, 실행 불가 |
| K | 390 폭에서 계획 검토 및 복귀 | 동일 폭에서 순차 목록과 검토, 실행 불가 |

### UX 테스트 운영 및 판정 (제안, 실제 미수행)
- 모집: 5명 이상으로 시작. 최소 2개 AI 서비스 또는 에이전트를 사용 중이고 실제 업무 자동화 경험이 있는 사람 우선. Founder는 별도 구분. 사전 화면 설명 없이 테스트하고, 답을 유도하지 않는다.
- 1인당 A/B/C 3개 핵심 과업과 G/H/I 중 2개 예외 과업, 필요에 따라 D/E/F/J/K 추가. 참가자 첫 클릭, 완료 여부, 막힌 지점, 소요 시간, 상태를 자기 말로 설명한 내용, 기대와 불일치 기록.
- 기본 통과 가설: 핵심 과업별 도움 없이 5명 중 4명 이상 완료, 승인·전달/완료·결과 불일치의 위험한 오해 0건. 시간이 긴 단계는 관찰값을 수집하되 임의 기준으로 성패를 판정하지 않는다. 이 기준은 사용자 데이터가 없는 잠정 제안이며 소규모 탐색 검증이다.
- 핵심 가설 확인: 사용자가 실제 자동화 현황, 업무 중복, 업무 배정 및 외부 협업에 겪는 불편을 최근 구체 사례로 설명하는지 먼저 묻고, 프로토타입 평가와 분리한다. 안정적 수요 및 지불 의사는 별도 검증.
- 기록 양식: 참가자 익명 ID / 사용 에이전트 수·최근 사례 / 시나리오 / 첫 클릭 / 도움 여부 / 완료·시간 / 상태 이해 / 오류·인용 / 판정 / 수정 우선순위. 사람의 VOC가 없으므로 가상 테스트 결과로 채우지 않는다.
- 기술 검증은 별도: 실제 연결·권한·요청 ID·결과 검증·중복 방지와 후속 전달이 검증될 때만 실행 지원 판정. 본 시안의 가상 상태는 연동 증거가 아니다.

### 이번 범위의 남은 제한
- 고정 샘플 화면 이동으로 등록/목표 입력/저장 등의 동적 상태 관리 및 외부 서비스 호출 없음. A/B/C는 무가이드 태스크로 실시할 때 개별 화면에서 시작하고, 테스트 안내용 허브의 정답성 경로 설명은 참가자에게 숨긴다.
- 정상 경로 및 일부 모의 복구는 기존 핵심 화면으로 돌아가므로 데이터가 실제로 변경되거나 보존되는지 검증할 수 없다. V2 검토, 재조회 미확인, 수동 확인, 폭별 검토는 개별 검증 화면으로 연결했다.
- 실제 Present 클릭 및 사용자 모집·사용성 검증은 보류. 신뢰할 수 있는 기술 검증 계획 수립은 독립 진행 가능. 개발 및 배포는 미착수.
