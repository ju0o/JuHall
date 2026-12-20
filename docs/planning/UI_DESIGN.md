# JuHall — Hi-fi UI 설계 v0.1

- 날짜: 2026-12-20 KST
- 상태: 핵심 화면 디자인 완성 / 구조 검수 완료 / 실제 사용성 검증 전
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
- 향후 버튼·상태 칩·에이전트 카드·그래프 노드·입력 필드·승인 패널을 재사용 가능한 컴포넌트/변형으로 정식화한다. 현 버전은 토큰 기반이며 완성된 컴포넌트 라이브러리가 아니다.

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
