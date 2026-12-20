# JuHall — Lo-fi 화면 설계 명세 v0.3

- 기준: [IA](IA.md), [User Flow](USER_FLOW.md), [PRD](PRD.md), [프로젝트 운영 지침](PROJECT_GUIDELINES.md)
- 작성: 2026-12-20 KST. P0 범위만. **Figma Lo-fi 24개 프레임 및 네이티브 연결 구현. 구조·연결 데이터 검수 완료, 실제 클릭·사용성 미검증.**
- 목적: 실제 연결이 없어도 사용자가 업무의 배치와 담당자를 볼 수 있고, 실제 실행 가능성이 있는 협업만 명시적으로 승인하도록 한다.

## 1. 공통 골격 및 배치
- Desktop 1440×900 후보: Sidebar W216 / Main Fill / Inspector W320(필요한 Canvas 화면만). 상단 64, Main 내부 padding 24, gap 16. 본문 스크롤 독립. 메뉴 Workspace, Agents, Automations, Runs, Settings. Workspace에는 Canvas와 Library 탭.
- 좁은 폭 1024: Sidebar W64 아이콘 대신 짧은 이름/접힘 및 접근 가능한 명칭 제공, Inspector는 별도 상세 전환. Canvas의 전체 관계는 팬·줌 허용하되 목표 입력·검토 버튼은 캔버스 바깥 고정 영역 유지. 폭 전환 최초 후보 1200.
- 390 모바일: 상단 영역 + 메뉴 전환, 순차 Task 목록·상세·승인·실행 중심. 가로 관계 그래프 대신 업무 순서 목록. P0 모바일에서 편집 범위는 사용성 확인 후 결정.
- Lo-fi 회색조. 연결 상태 등은 색만 쓰지 않고 텍스트로 표기. 실제 브랜드 색상 및 Pretendard 여부는 상세 UI 단계에서 확인.
- Auto Layout 필수: Screen HORIZONTAL padding 0 / gap 0 / W,H Fixed; Sidebar VERTICAL padding 16 / gap 8 / W Fixed H Fill; Main VERTICAL padding 24 / gap 16 / W,H Fill; Inspector VERTICAL padding 20 / gap 16 / W Fixed H Fill; 카드 VERTICAL padding 16 / gap 8 / W Fill H Hug; 버튼 HORIZONTAL padding 10/14/10/14 / gap 8 / W,H Hug; Row HORIZONTAL padding 12 / gap 12 / W Fill H Hug. 길어진 레이블은 높이 Hug + 본문 줄바꿈. 자유 배치 캔버스와 연결선만 예외.

## 2. Figma 프레임 구성
| ID | 화면 / 상태 | IA / Flow | 필수 정보 및 행동 |
|---|---|---|---|
| WF-01 | 최초 Canvas (빈 상태) | IA-00/01, UF-01 | 첫 에이전트 등록 / 목표 입력, 조회 실패는 별도 상태 |
| WF-02 | My Agents | IA-05/06, UF-02 | 에이전트 인스턴스 이름, 개인 역할, 등록/수정/삭제, 연결 등급, 담당 업무 |
| WF-03 | Explore | IA-07/08/09, UF-02 | 검색·필터, 공식 출처/확인일, 미확인 가격·연동, 상세/비교/등록 |
| WF-04 | 연결 관리 | IA-06/15, UF-03 | L0/L1/L2+ 및 실제 테스트 상태 구분, 권한·확인일, 테스트/재연결/수동 전달 |
| WF-05 | Automations | IA-10/11, UF-04 | 목록 + 기록 편집, 반복 조건·담당·출처, 외부 상태 미확인, 등록/저장 |
| WF-06 | My Hall Canvas | IA-01/03, UF-05 | 에이전트·기록 자동화·Task를 구분한 노드, 담당/결과 전달선의 의미, 목표 입력, 선택 Inspector |
| WF-07 | 계획 승인 | IA-04, UF-06 | 버전, 순서, 목적지/데이터/권한, 미확인 비용·연동, 수정/취소/승인 |
| WF-08 | Runs 목록 | IA-12, UF-07/08 | Run ID, 버전, 상태, 시작 시각(예시), 필터 및 상세 |
| WF-09 | Run 상세 (정상 시나리오) | IA-13, UF-07 | 요청 ID별 수락/실행/결과, 이전 결과의 다음 입력, 실제 근거 없음은 표시 |
| WF-10 | Run 상세 (실패/미확인) | IA-13, UF-08 | 선행 완료 보존, 후행 보류, 재조회/수동 확인, 무조건 재전송 금지 |
| WF-11 | Workflow Library | IA-02, UF-05 | Workflow 이름/버전/변경일, 새 구성·열기 |
| WF-12 | Settings | IA-14/15/16, UF-03 | 계정·작업공간·연결·비공개 정책, 공유 P1 미노출 |

## 3. 핵심 화면 기본 설계
- WF-06 Canvas: 상단 제목/워크플로우 선택/버전, 본문 왼쪽(에이전트와 업무 현황) 및 오른쪽(선택 Inspector); 중앙의 실제 제안 흐름은 목표 → Task A → Task B → 결과로 위 또는 가로 방향. 담당(Agent→Task)과 결과 전달(Task→Task)을 선/레이블로 구별. 외부 자동화는 '기록' 표기하고 해당 Workflow의 실시간 실행 흐름과 분리. Inspector에 선택 Task 담당자, 입력/출력, 연결 지원/검증 상태, 수정 위치. 하단 또는 상단 고정 목표 입력 및 계획 생성/검토 버튼.
- WF-07: 승인 가능한 데이터만 제출하되 기본 PoC 미검증 사례에는 승인·실행 버튼 비활성, 수정/연결 관리/수동 흐름 안내. 클릭형 데모에서는 별도의 모의 충족 조건을 표시한 샘플로 정상 흐름만 시연할 수 있다.
- WF-09/10: 모든 가상 결과 및 요청 ID는 '시나리오 예시'로 표시. 완료와 실제 실행 결과의 목표 적합성은 별개. 성공 기록 보존, 미확인·실패 원인 및 복구 선택. 인증/비밀 데이터 노출 금지.

## 4. 연결 프로토타입 경로
- A 최초 진입: WF-01 → WF-02 → WF-03 → WF-04 → WF-06.
- B 자동화 관리: WF-06 → WF-05 → WF-06; 기록 추가·삭제는 외부 예약 작업 실행/중단을 의미하지 않는다.
- C 협업: WF-06 → WF-07 → WF-09 → WF-08 → WF-06. 모의 전제 충족 사례만 승인 가능하며 실제 실행하지 않는다.
- D 예외: WF-07 권한 미충족 → WF-04/06; WF-09 → WF-10 → WF-08 또는 WF-06. 미확인과 명시 실패의 재시도 조건을 구별.
- E 탐색: 공통 메뉴 5개로 이동, WF-11에서 기존 계획 열기. Settings 연결/권한 화면으로 왕복.
- 길게 읽는 비교·승인·실행 상세는 전용 영역; 오버레이는 짧은 확인에만 사용. 오버레이 사용 시 초기 포커스·ESC·닫기·트리거 복귀·수정 손실 안내 규칙 필요. 키보드 실제 테스트 별도.

## 5. QA 및 인계
| 검사 | 기준 | 현재 |
|---|---|---|
| 추적성 | P0 FR-01~10, UF-01~08 및 IA-00~16을 화면 후보/상태에 연결 | 문서 설계 |
| Auto Layout | 관련 그룹/카드/버튼/열/목록의 TRBL padding, gap, direction, W/H 속성 확인 | 실제 프레임 내부 444/444 Auto Layout 확인 |
| 레이아웃 | 1440, 1024, 390 및 긴 한국어 문구 실제 프레임 확인. 전환 폭 앞뒤도 검사 | 1440/1024/390 별도 시안 구조 검사, 핵심 화면 렌더 확인; 실제 동적 리사이즈/경계 전환 미검증 |
| 프로토타입 | 정상·예외 클릭 연결 및 복귀, 비활성 승인, 닫기 동작 | 190개 클릭 이동 설정·대상 readback 확인. 실제 Present 클릭/키보드 미검증 |
| 사용자 검증 | 업무 담당 파악, 자동화 기록과 실행 구분, 승인 범위 이해, 미확인 복구 과업 | 미수행 |
| 연동 | 실제 에이전트 호출/수신/전달/권한 검증 | PoC 전 |

아래에 Figma 파일 링크와 실제 생성 Frame ID 및 검수 결과를 기록한다. 화면 후보 및 배치는 가역적인 설계자 제안이며 공식 기능 또는 실제 제품 동작이 아니다.

## 6. Figma 산출물 및 실제 검수 (2026-12-20 KST)
- [JuHall — P0 Lo-fi Wireframes](https://www.figma.com/design/trNxd1KczVCDm4ef62fnVn) (개인 팀)
- 전체 15개: 기본 12개, My Hall 1024·390 대체 2개, 재조회 결과 모의 1개.
- 화면 내부 Frame 304개 모두 Auto Layout; 부모 경계 초과 0건(좌표/크기 검사). 1440 핵심 Canvas·승인·미확인·재조회 및 좁은 화면 2개 렌더 검토. 실제 리사이즈 및 모든 화면의 시각 검수는 별도.
- 117개 네이티브 ON_CLICK → NAVIGATE_TO 연결 확인, 의도된 동일 화면 제외. 실제 Present 클릭·폼 입력·키보드 동작·사용성 검증 미수행. 좁은 화면의 이동은 데스크톱 모의 화면과 연결되며 전체 모바일 프로토타입 아님.
- 기존 JuHall 라이브러리 없음; 회색조 로컬 Auto Layout, Pretendard 미확인으로 Noto Sans KR 사용(임시). 화면은 정적 예시이며 실행/승인/등록 등 외부 기능·제품 구현 없음. 실제 데이터 및 사용자 정의 입력 연동 미검증.
- 단일 Mock 경로 및 대표 예외로 제한. 조회 실패·명시 실패/부분 완료·승인 후 변경·실제 취소 등 독립 상태 시안 및 등록/비교 상세 액션 설계는 이후 보강.

| 프레임 | Figma |
|---|---|
| WF-01 · My Hall · 시작 | [1440×900](https://www.figma.com/design/trNxd1KczVCDm4ef62fnVn?node-id=2-2) |
| WF-02 · My Agents | [1440×900](https://www.figma.com/design/trNxd1KczVCDm4ef62fnVn?node-id=2-31) |
| WF-03 · Explore | [1440×900](https://www.figma.com/design/trNxd1KczVCDm4ef62fnVn?node-id=2-91) |
| WF-04 · Connections | [1440×900](https://www.figma.com/design/trNxd1KczVCDm4ef62fnVn?node-id=2-145) |
| WF-05 · Automations | [1440×900](https://www.figma.com/design/trNxd1KczVCDm4ef62fnVn?node-id=2-195) |
| WF-06 · My Hall | [1440×900](https://www.figma.com/design/trNxd1KczVCDm4ef62fnVn?node-id=2-252) |
| WF-07 · 계획 검토 및 승인 | [1440×900](https://www.figma.com/design/trNxd1KczVCDm4ef62fnVn?node-id=3-2) |
| WF-08 · Runs | [1440×900](https://www.figma.com/design/trNxd1KczVCDm4ef62fnVn?node-id=3-52) |
| WF-09 · Run 상세 · 정상 예시 | [1440×900](https://www.figma.com/design/trNxd1KczVCDm4ef62fnVn?node-id=3-94) |
| WF-10 · Run 상세 · 미확인 예시 | [1440×900](https://www.figma.com/design/trNxd1KczVCDm4ef62fnVn?node-id=3-143) |
| WF-11 · Workflow Library | [1440×900](https://www.figma.com/design/trNxd1KczVCDm4ef62fnVn?node-id=3-194) |
| WF-12 · Settings | [1440×900](https://www.figma.com/design/trNxd1KczVCDm4ef62fnVn?node-id=3-234) |
| WF-06N · My Hall / 1024 | [1024×900](https://www.figma.com/design/trNxd1KczVCDm4ef62fnVn?node-id=3-281) |
| WF-06M · My Hall / 390 | [390×844](https://www.figma.com/design/trNxd1KczVCDm4ef62fnVn?node-id=3-315) |
| WF-10R · 재조회 결과 (모의) | [1440×900](https://www.figma.com/design/trNxd1KczVCDm4ef62fnVn?node-id=3-454) |

위 기록은 최초 15개 프레임 시점의 근거이며 아래 신규 기록이 현재 기준이다.

## 7. 예외 상태 보강 및 재검수 (2026-12-20 KST)
총 24개 프레임(기존 15 + 9). 1440×900 데스크톱 예외 화면 추가. 기존 시안과 흐름 보존.
| 신규 프레임 | 조건·행동 | Figma |
|---|---|---|
| WF-13 | 조회 실패, 기존 데이터·입력 보존, 재조회/연결 확인 | [5:2](https://www.figma.com/design/trNxd1KczVCDm4ef62fnVn?node-id=5-2) |
| WF-14 | 계획 생성 실패, 기존 초안 보존, 재생성/수정 | [5:31](https://www.figma.com/design/trNxd1KczVCDm4ef62fnVn?node-id=5-31) |
| WF-15 | v1 승인 후 v2 범위 변경, v2 실행 차단 | [5:77](https://www.figma.com/design/trNxd1KczVCDm4ef62fnVn?node-id=5-77) |
| WF-15A | 정확한 v2 전송 범위 검토, 실제 연결 미검증으로 실행 불가 | [5:230](https://www.figma.com/design/trNxd1KczVCDm4ef62fnVn?node-id=5-230) |
| WF-16 | 선행 완료·후행 명시 실패. 성공 결과 보존, 자동 재실행 차단 | [5:116](https://www.figma.com/design/trNxd1KczVCDm4ef62fnVn?node-id=5-116) |
| WF-17 | 추가 JuHall 전송 차단 및 외부 취소 미확인 구분 | [5:160](https://www.figma.com/design/trNxd1KczVCDm4ef62fnVn?node-id=5-160) |
| WF-18 | 동일 요청 ID의 외부 취소 근거가 있는 모의 예시 | [5:191](https://www.figma.com/design/trNxd1KczVCDm4ef62fnVn?node-id=5-191) |
| WF-19 | 전달 수락만 확인, 실행/완료 미확인 및 후속 미실행 | [5:263](https://www.figma.com/design/trNxd1KczVCDm4ef62fnVn?node-id=5-263) |
| WF-20 | 요청 ID 불일치 수신 결과 거부 및 자동 전달 차단 | [5:303](https://www.figma.com/design/trNxd1KczVCDm4ef62fnVn?node-id=5-303) |

- 사용자 진입 경로: WF-06 → WF-13/14, WF-07 → WF-15 → WF-15A, WF-09 → WF-16/17 → WF-18, WF-08 → WF-19/20. 실제 실행을 일으키지 않는 예시 버튼.
- 검사: 444/444 Auto Layout 내부 프레임, 경계 초과 0, 링크 190개 readback(신규 73), 누락/충돌 0건. 비활성 버튼 8개에서 상호작용 0개 확인. 대표 예외 5개 렌더 확인.
- Present 실제 실행 확인 시도: https://www.figma.com/proto/trNxd1KczVCDm4ef62fnVn?node-id=2-2 를 열었으나 화면 로딩이 완료되지 않아 실제 클릭 테스트는 미수행. 연결 속성 확인을 실제 클릭 테스트로 간주하지 않음.
- 남은 부분: 조회/입력 저장 오류 세부, 결과 형식/승인 범위 불일치 및 실제 Running 상태, 등록/비교 상세, 실사용·키보드·동적 반응형·실제 연동 검증. 샘플 화면에서 모의 재조회 성공은 실제 API 동작이 아님.
- 판정: **조건부**. Lo-fi 핵심 및 주요 예외 구조·연결 검수 완료. 실제 Present 클릭은 환경 접근 시 별도로 재검증; 독립 Hi-fi 상세 화면·디자인 시스템 설계로 진행 가능. 구현 착수는 여전히 별도.
