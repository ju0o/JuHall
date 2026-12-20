# JuHall — Hi-fi UI 설계 v0.2

- 날짜: 2026-12-20 KST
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
| HF-09 | [Explore](https://www.figma.com/design/trNxd1KczVCDm4ef62fnVn?node-id=9-2) | 공유 구성 및 워크플로우 탐색 |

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
2. Present 실제 클릭 및 핵심 사용자 과업 검증(현재 자동화 파악, 업무 중복 확인, 협업 계획 이해, 승인 및 실패 복구).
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
