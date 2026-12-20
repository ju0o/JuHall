# JuHall — 개발 에이전트 인수인계 v0.1 (PL-02)

- 기준일: 2026-12-21 KST
- 소유 저장소: [ju0o/JuHall](https://github.com/ju0o/JuHall), `docs/planning/`
- 상태: **기획 인수인계용 / 구현 미승인**. PRD v1.0 P0와 PL-01 보완 계약을 기준으로 한다. 이 파일은 개발 명령이나 출시 승인서가 아니다.
- 변경 전 기준 커밋: [`883f44c0045878629d531a0297c2772eee823aa8`](https://github.com/ju0o/JuHall/commit/883f44c0045878629d531a0297c2772eee823aa8); [고정 기획 정본](https://github.com/ju0o/JuHall/tree/883f44c0045878629d531a0297c2772eee823aa8/docs/planning). 인수인계 자체와 진행표 업데이트는 이 커밋 이후 새 변경이다.
- 최신 진행 상황은 [STATUS.md](STATUS.md), 작업·선행·수용 조건의 정본은 [MASTER_WBS.md](MASTER_WBS.md)이다. 본 파일은 해당 정본의 실행 방법을 설명하며 범위와 테스트를 새로 정의하지 않는다.

## 1. 목표·범위

JuHall은 여러 AI 서비스 자체를 대체하는 슈퍼 에이전트가 아니다. 개인이 사용하는 에이전트, 담당 업무와 반복 자동화 기록을 등록하고 My Hall에서 관계를 시각화하며, 협업 계획을 제안·수정·승인하고 가능한 공식 연동을 통해 결과를 이어주는 운영 공간이다.

- P0 FR-01~10: 공개 카탈로그/비교, 내 에이전트 등록·관리, 업무/자동화 기록, 관계 지도, 계획 생성·편집·승인, 업무 전달 및 순차 결과 연결, 실행·오류 확인. 실제 자동 협업은 PoC와 제품 E2E 근거가 필요하다.
- FR-01~07 및 FR-10의 독립 관리/기록/격리 구현은 G-DEV 이후 진행 가능. FR-05 실제 모델 생성은 G-MODEL, FR-08/09의 실제 외부 전달 및 자동 중계는 G-INTEGRATION 이후만 활성화한다. 수동 보조 흐름은 L1이다.
- P1 FR-11~13 공개·복제·자동 중복 후보, P2 FR-14~16 개발사 포털·병렬/자율·구독은 금지 범위. 자동화 등록은 외부 서비스 일정을 등록·변경·삭제한다는 뜻이 아니다.
- 사용자 수요/가격/국내 가용성 및 연동 가능성은 기존 조사 범위 밖으로 추정 금지. Founder 가설·설계 시안은 실사용 근거가 아니다.

## 2. 인수자가 사용할 정본과 기준점

아래 14개 기존 정본은 위 기준 커밋에서 Git blob SHA를 재조회하여 MASTER_WBS의 값과 모두 일치 확인했다. Figma는 이전 PL-01에서 실제 텍스트 재조회한 증거이며 이번에는 새 클릭·수정하지 않았다. 문서가 변경되면 최신 WBS/STATUS와 변경 근거를 검토하고 해당 작업의 기준 커밋을 다시 고정한다.

| 정본 (고정 링크) | 인계 시 확인할 역할 | Blob SHA |
|---|---|---|
| [PRD.md](https://github.com/ju0o/JuHall/blob/883f44c0045878629d531a0297c2772eee823aa8/docs/planning/PRD.md) | 제품 의도·FR·범위 | `a11f8e31cd08e8ceb996e4378eb3487165437e6a` |
| [PROJECT_GUIDELINES.md](https://github.com/ju0o/JuHall/blob/883f44c0045878629d531a0297c2772eee823aa8/docs/planning/PROJECT_GUIDELINES.md) | 권한·연결 등급·상태·UX 원칙 | `e967dc1f0e001d5e286b95f03902355d3fe12deb` |
| [IA.md](https://github.com/ju0o/JuHall/blob/883f44c0045878629d531a0297c2772eee823aa8/docs/planning/IA.md) | 화면 구조·요구 매핑 | `91fb5e1c586f7c15654113b550953ae6f6b1f9dc` |
| [USER_FLOW.md](https://github.com/ju0o/JuHall/blob/883f44c0045878629d531a0297c2772eee823aa8/docs/planning/USER_FLOW.md) | 사용자 행동·정상/예외·복구 | `3cd9241a4b16b5721ea16847a3121f8cd04a8abd` |
| [UI_DESIGN.md](https://github.com/ju0o/JuHall/blob/883f44c0045878629d531a0297c2772eee823aa8/docs/planning/UI_DESIGN.md) | 화면·컴포넌트·검증 시나리오 | `f05a364b78fa830d482abf2928192e994feea55f` |
| [TECHNICAL_POC.md](https://github.com/ju0o/JuHall/blob/883f44c0045878629d531a0297c2772eee823aa8/docs/planning/TECHNICAL_POC.md) | 공식 근거·외부 시험·T01~14 | `c20a0d3f58e03b073265a8625884ef99909fb8fc` |
| [TECHNICAL_ARCHITECTURE.md](https://github.com/ju0o/JuHall/blob/883f44c0045878629d531a0297c2772eee823aa8/docs/planning/TECHNICAL_ARCHITECTURE.md) | 잠정 아키텍처·모듈 경계 | `ff857c704ed7cc1f16a88580db68d869c663a481` |
| [DATA_MODEL.md](https://github.com/ju0o/JuHall/blob/883f44c0045878629d531a0297c2772eee823aa8/docs/planning/DATA_MODEL.md) | DM-01~18 제약·D01~16 | `ba1b4d5884b77d0d041e6bebdf9e5c32940c65bd` |
| [schema.dbml](https://github.com/ju0o/JuHall/blob/883f44c0045878629d531a0297c2772eee823aa8/docs/planning/schema.dbml) | 관계·필드·제약 초안 | `10c04407a57128b8933925205df1820ffc6fead9` |
| [API_SPEC.md](https://github.com/ju0o/JuHall/blob/883f44c0045878629d531a0297c2772eee823aa8/docs/planning/API_SPEC.md) | HTTP 및 상태 계약·API-01~22 | `8e5112dc60c44d74fd0d1e9a62b6da4978c3d4dd` |
| [openapi.json](https://github.com/ju0o/JuHall/blob/883f44c0045878629d531a0297c2772eee823aa8/docs/planning/openapi.json) | 기계 판독 API 계약 | `52be5377da730412ac4f3cf09601f0273698f814` |
| [DATA_DICTIONARY.md](https://github.com/ju0o/JuHall/blob/883f44c0045878629d531a0297c2772eee823aa8/docs/planning/DATA_DICTIONARY.md) | 323개 필드 조회용(별도 정본 아님) | `4c8f23feb8ee0acf9b2cb103f1dadee08e8370bf` |
| [RESEARCH.md](https://github.com/ju0o/JuHall/blob/883f44c0045878629d531a0297c2772eee823aa8/docs/planning/RESEARCH.md) | 확인된 출처·미확인 사항 | `82402ea46d8960cd3aae85c3f6bbaf3b324f4a81` |
| [WIREFRAME.md](https://github.com/ju0o/JuHall/blob/883f44c0045878629d531a0297c2772eee823aa8/docs/planning/WIREFRAME.md) | 초기 설계·화면 상태 | `cdfd9cf0065e3098a8caa74bfc7f59bf43492f97` |
| [MASTER_WBS.md](https://github.com/ju0o/JuHall/blob/883f44c0045878629d531a0297c2772eee823aa8/docs/planning/MASTER_WBS.md) | 기존 작업 기준선(상태는 최신판) | `6c80fc74a9c7adf9a839576dfad488a033bc5912` |
| [PLANNING_QA.md](https://github.com/ju0o/JuHall/blob/883f44c0045878629d531a0297c2772eee823aa8/docs/planning/PLANNING_QA.md) | 9개 보완사항·미검증 기록 | `2d85d009620b99572dea14c5918a9d680ac088dc` |
| [STATUS.md](https://github.com/ju0o/JuHall/blob/883f44c0045878629d531a0297c2772eee823aa8/docs/planning/STATUS.md) | 과거 재개 체크포인트(상태는 최신판) | `75e39d46ed3cb3bc43cd368c544f102fa4f77656` |

[Figma 핵심 UI](https://www.figma.com/design/trNxd1KczVCDm4ef62fnVn?node-id=6-2) · [컴포넌트](https://www.figma.com/design/trNxd1KczVCDm4ef62fnVn?node-id=11-2) · [UX 검증 허브](https://www.figma.com/design/trNxd1KczVCDm4ef62fnVn?node-id=14-51). 화면 식별자는 UI_DESIGN에서 찾는다. 10개 핵심 프레임/11개 UX 시나리오; 실제 Present, 키보드·반응형·사용자 행동 검증은 미수행.

판단 우선순위: 승인된 PRD/지침은 의도, DATA_MODEL/DBML과 API_SPEC/OpenAPI는 구현 계약, IA/Flow/Figma는 설계, 실행 후보의 테스트는 관찰 증거다. 과거 버전·초안이 의도를 덮지 않는다. 계약끼리 불일치하면 FR/WBS/테스트 영향을 기록하고 해당 분기의 수정 제안을 PM에게 보내며, 독립 작업은 계속한다. 화면·성공 토스트를 근거 없는 외부 실행 성공으로 구현하지 않는다.

## 3. 역할과 작업 소유권

현재 특정 AI/인원/시간 예산을 실제 할당하지 않았다. 아래는 역할별 책임이며 55개 WBS의 상세 담당·선행·수용 기준은 WBS §4~5를 사용한다. 한 작업은 lead 한 명; Reviewer/QA는 구현 후보와 통합 후보를 검증한다.

| 역할 | 책임과 산출물 | 권한 경계 |
|---|---|---|
| Founder | PL-04, P-01, P-07, W-07, UX-03/04, L-02 등 명시 승인 | 개발/시험/실제 모델/외부 접촉/배포·비용·권한을 별도로 승인 |
| PM/Supervisor | PL-02, WBS 상태 및 실제 증거, 준비된 작업 배정, 통합 후보 추적 | 범위 변경·승인 자동 생략 금지; READY는 배정 가능, PASS는 증거 |
| Architect/Data | PL-03, F-02, API/DB 계약·migration 검수, E-07, A-01 | 잠정 스택을 실제 운영 공급자로 단정하지 않음; migration 순서/제약 조율 |
| Platform/Backend | F-01/03/04, R-01~05, W-01~03/05, E-01~05, A-04의 해당 구현 | WBS의 단일 operation/table 소유권과 gate 준수, 실제 외부 호출 금지 기본 |
| Frontend/UX | F-05, R-06, W-04/06, E-06, UX-01~04 | 화면 및 데이터 계약 사용, UI 표시·실제 실행 분리, Figma 한계 기록; UX-03/04 별도 동의 |
| AI/Integration | W-03/07, P-02~06, A-02/03의 모델·연동 검증/구현 | 내부 fixture 우선, 실제 모델/계정/외부 발신 별도 gate; 공급자 인증/권한 추측 금지 |
| Independent QA/Reviewer/Security | PL-01, F-06, Q-01~06, P-07 및 출시 관련 검수 | 구현자의 자체 기록을 독립 QA로 간주하지 않음; 실제 후보/환경별 판정 |
| Platform/PM/UX 운영 | L-01~04 운영 준비, 승인된 배포, 7일 관찰 | 승인 전 계정·결제·배포 금지; 제한판과 full P0 판정 구분 |

## 4. 실행 순서 및 독립 작업 분기

아래 순서는 작업 묶음의 추천 진행 경로이며 개별 의존성의 유일한 정본은 WBS 117개 edge다. 같은 묶음이라도 선행 증거가 부족하면 해당 작업만 대기한다. 세로 기능 단위로 작은 통합 결과를 만든 뒤 다음 범위로 확장한다.

| 단계 | WBS | 해당 단계의 관찰할 산출물 |
|---|---|---|
| 기획 준비 | PL-01~04 | PL-01 통과, PL-02 인계. 다음은 PL-03 ADR 결정안. PL-04는 Founder가 개발 범위/비용/금지사항을 명시 승인할 때만 |
| 디자인·수요 분기 | UX-01~04 | 실제 UX 클릭/예외/접근성 기록 및 외부 사용자 가설 실험(모집 동의 별도). Present 문제는 Q-05 실제 로컬 UI로 대체 경로 설정, 클릭 미검증은 유지 |
| F: 기반 | F-01~06 | 재현되는 local checkout, clean migration/rollback, health/auth/workspace 경계, shell 및 CI. F-01 후 F-05는 독립 가능; F-02→F-03→F-04/F-06 선행 준수 |
| R: 관리 및 지도 | R-01~06, W-01 | 카탈로그·개인 등록→업무/자동화 기록→지도. R-03은 W-01 선행; R-04 이후 archive/연결철회 통합 검수, R-06은 필요한 API 모두 준비 후 |
| W: 계획·승인 | W-02~07 | W-03 mock 계획 및 실패→W-02 version/graph→W-04 편집→W-05/06 검토·승인. W-07 실모델 승인/실측은 독립 조건(모의 결과는 실모델 아님) |
| E: 격리 실행 | E-01~07 | 실제 provider OFF 상태에서 Run/attempt/job, mock 결과·replay/실패, 수동 handoff, Runs 상세 및 정책 검증 |
| P: 실제 기술 PoC 분기 | P-01~07 | G-POC 승인 시에만 제품 코드와 분리된 합성 fixture 시험. 정방향 두 에이전트 실제 3회·결과/요청 매칭. No-Go라면 자동 경로 보류, 관리·격리 검증은 유지 |
| A: 공식 adapter | A-01~04 | G-INTEGRATION 및 G-DEV 통과 후 공식 채널 실제 발신/수신과 비공개 feature gate. 계정/채널별 계약 변경은 API 정본과 테스트 갱신 |
| Q: QA/통합 | Q-01~06 | Q-01~03 및 Q-05 해당 slice 증거, Q-04는 실제 연동 E2E, Q-06 동일 통합 후보의 모든 필수 증거와 실제 W-07. 전부 통과 전 full P0 완료 금지 |
| L: 제한 베타 | L-01~04 | 운영/보안/삭제/비용/rollback, 명시 G-RELEASE 뒤 배포·smoke·7일 관찰. 실제 연동 실패 시 제한판은 별도 PRD/QA/승인 필요 |

특수 의존성: R-02는 R-04/E-03 없이 실제 연결 철회·과거 실행 회귀를 완료로 주장하지 않는다. W-02는 W-03 선행(계획 초안은 version 저장과 분리). E-01 upstream_result_id는 null만 허용하고 E-03에서 results 복합 FK를 보완·통합 검증. connection epoch circular FK와 권한은 R-04 동일 migration 단위 확인. 실제 공급자/모델/배포 사용과 별개로 로컬 모의 테스트는 허용된 구현 범위 내에서 진행한다.

## 5. 필수 수용 기준 (핵심 금지 결과 포함)

표는 신규 요구사항이 아니라 WBS 및 원래 검증 ID의 실무 적용 예다. 개별 작업의 전체 수용 조건은 WBS/API/D/PoC/UX 정본을 그대로 적용한다.

| 전제 → 행동 | 관찰할 결과 / 나와서는 안 될 결과 | 연결 |
|---|---|---|
| 공개 카탈로그에서 미확인 가격·역량 검색 → 비교 | 공식 출처/확인일/적용 범위 및 unknown 표시; 무료·실제 연동됨 오표시 0 | R-01/06, API-04, UX-B |
| 내 workspace에 역할이 다른 동일 제품 또는 custom agent 등록 → 업무/자동화 배정·지도 갱신 | 별도 instance 및 동일 만든 요청 중복 0, 타 tenant 노출 0, 기록 수정이 외부 일정 수정으로 연결되지 않음 | R-02~06, D01~03, API-02/05~07, UX-A/B/D |
| 합성 사용자 목표 및 미확인 연결 → 계획 생성·수정·저장 | 정형 초안, 실패/timeout 명시·입력 보존, 미할당 draft 가능, 유효하지 않은 그래프는 승인/실행 불가; fake 결과 실제 AI 오표시 0 | W-02~04/07, D04/06, API-08/09/20 |
| v1 승인 후 v2 저장 또는 epoch 변경 → v1 승인으로 새 Run 시도 | stale/권한 불일치 차단, 기존 Run snapshot 유지, 승인만으로 외부 호출 0, 동일 승인 Run 최대 1 | W-05/06/E-01, D04/05/07, API-10~12 |
| 승인된 격리 attempt 외부 수락 모의 → 완료 근거 없이 결과 수신/응답 유실 | ACK=Delivered, actual status unknown 가능, 인증·ID·schema 맞는 canonical 결과만 기록, 재발송 0 | E-02/03/04, D08~12, API-13~17, T02~06/09 |
| 이전 또는 타 tenant 결과/권한 만료·철회 → 수신/후속 전달 시도 | 잘못된 결과 격리, 후속 발신 0, 성공 결과 보존. 이미 외부에 나간 작업을 실제 취소 확인 없이 Cancelled로 표시하지 않음 | E-03/04, D10~14, API-14~17, T06/09/10/14 |
| 지원 미확인 → 사용자가 직접 보조 입력·결과 기록 | 수동 증거/수동 다음 전달, 자동 L3/L4 또는 실제 provider 완료 집계 0 | E-05/06, D13, API-18/21 |
| G-POC 허용 환경에서 [15,25,10] → A 합계 50/count 3 → B 요약 | 인증·요청/handoff·결과 ID 매칭, 3회 실제 정상 흐름, 무단/중복 발신 0·수동 복붙 0. 응답/중계 실패는 No-Go 기록 | P-04~07/A-01~04/Q-04, T01~14 |
| 로컬 UI 1440/1024/390 및 키보드, 로딩·오류·빈 상태 | 실제 기능 접근과 포커스 복귀, false success 0. Figma 구조 readback만으로 통과 금지 | Q-05, UX-A~K |

플랫폼의 보안/데이터/권한 계약: 실행·상태의 독립 축과 승인 snapshot 보존, workspace 복합키·RLS 검증, 증거 최소수집, 비밀값/JWT/raw payload 로그 금지, retry receipt·lease/fencing·canonical result·후속 예약. DBML은 실DB 제약 실행 결과가 아니다. 계약 변경은 FR, WBS ID, 관련 검증 ID와 함께 리뷰한다.

## 6. 작업 시작 카드 및 결과 보고

실제 에이전트에 전달할 최소 단위. 이 형식을 사용해 새 역할마다 전체 계획을 재작성하지 않는다. 작업 시작 전에 최신 STATUS/WBS 및 해당 ID의 선행 증거 확인. 허용된 범위에서만 브랜치/PR을 만들고, 코드 경로는 F-01에서 실제 저장소 확인 후 명시한다. 다음 카드의 값은 예시 및 조건부 지시이며 지금 실행하지 않는다.

```text
역할: Platform Builder
작업: F-01 (개발 골격 및 로컬 재현 환경)
착수 전제: PL-04 G-DEV 명시 승인, 최신 PL-03 기술 결정안 및 허용 범위 확인
읽을 정본: docs/planning/HANDOFF.md, STATUS.md, MASTER_WBS.md §4 F-01,
          PRD.md, PROJECT_GUIDELINES.md, TECHNICAL_ARCHITECTURE.md, 최신 PL-03 ADR
기준 커밋: 착수 시 실제 승인된 HEAD를 기록; 인수인계 전 기준 커밋과 구분
목표: 빈 로컬 checkout에서 build / test / GET health 재현
산출물: 실제 저장소 구조, 환경변수 예시(비밀값 없음), 로컬 실행 절차, health 테스트 로그
제외: 실제 provider 또는 모델 호출, 배포, 계정/결제/구독, 전체 기능 구현
종료: 변경 파일·커밋·환경·명령·관찰 결과·PASS/FAIL/NOT_RUN와 후속 조건 제출
검수: 독립 QA가 동일 후보에서 로컬 재실행; 합격 후 PM이 WBS 업데이트
다음: F-02/F-05는 실제 선행 및 허용 범위 충족 시에만 배정
```

다른 작업의 카드에는 WBS ID(담당, 선행, 산출물, 수용 조건), FR 및 화면 ID, API operation/table 소유권, 검증 ID, 이전 작업 증거의 커밋/링크, 허용 변경 모듈/예상 파일을 대입한다. 스펙 전면 재작성, 동일 API/table 재구현, 관련 없는 변경 금지. 확정 경로가 아직 없으므로 가상의 경로를 현재 파일처럼 쓰지 않는다.

결과 제출 형식:

```text
[WBS ID / 역할 / 후보 commit / 기준 commit]
변경 파일·PR: 실제 경로·변경 요약
선행 근거: WBS ID → 산출물/커밋
검증: test ID | env(mock/local/external/deployed) | 입력/전제 | 실행 명령/행동 |
      관찰 결과 및 redacted 증거 | PASS/FAIL/NOT_RUN/BLOCKED
외부 요청 수/비용: 실제 계정·허용 범위(비밀값 없이), 없으면 0
잔여 이슈: 재현 단계, 영향 FR/WBS/test ID, 다음 담당·한 가지 행동
통합: 소스 후보 / 최신 대상 결합 후보와 실제 테스트 범위 각각 기록
```

Supervisor는 WBS 선행·승인·소유권으로 준비된 작업만 배정하고, 새 Builder에게 테스트 증거를 넘긴다. QA 실패는 재현→수정→영향 회귀 후 다시 판정. 보안/권한/중복 발신/오표시는 해당 경로를 격리하고 독립 영역 병행 가능. 같은 실패를 반복 수행할 근거가 없으면 차단 사유·대안을 남긴다. 실제 배포·병합 및 외부 연락 승인 상태는 QA PASS에서 자동 상속되지 않는다.

## 7. 승인·예산·미확인 항목

현재 제품 외부 호출/신규 지출/개발 변경 승인은 없음. 계획 단계 신규 지출 0, 실서비스 계정 생성/키 입력/외부 메시지/배포 금지. G-DEV는 로컬 구현 범위만 지정하는 별도 명시 승인; 비용이 드는 모델·PoC·인프라 등은 각 권한/예산/횟수/계정·지출 상한을 따로 명시한다. G-PLAN 문서 인수 완료는 개발 허용이 아니다.

| 미확인/결정 | 해소 담당 및 근거 | 차단할 부분 / 계속할 부분 |
|---|---|---|
| Go/React/Postgres, Supabase/Render, Auth/LLM/암호화·리전·버전·라이선스·비용 | PL-03 ADR, 실제 운영 근거/대안 및 승인안 | PL-04 제품 구현 전 결정안 필요; 설계 및 기술 조사 가능 |
| 실제 UX 조작·수요, 개인 사용자 반복 이용 | UX-01~04/Q-05/L-04, PRD 분모와 실제 관찰 | 사용성/수요 주장 금지, 관리 기능 독립 설계 |
| 실제 API/MCP/A2A/Webhook·가격/가용성, Grok Bot/dot 공식 연동 | P-02~07 및 증거 기록; T01~14 전부 NOT_RUN | 실제 L3/L4 A-01~04 금지, G-DEV 후 mock/수동 경로 가능 |
| DB/SQL/RLS·OpenAPI/서버/보안 실제 검수 | F-02/F-06/E-07/Q-01~03 및 Q-05 | 개발 게이트 전 실행 안 함, 기획 구조 검사와 구분 |
| 수익화, 삭제/보존 기간, 운영비, 브랜드·도메인 | PL-03/L-01/L-02 및 Founder 검토, 실제 사용자 근거 | 결제/공개 운영/출시 보류; 가입·구매·도메인 등록 없음 |

## 8. 인수인계 검수와 다음 행동

55개 작업 및 117개 선행 관계, 54 API 동작·29 DB 테이블의 단일 소유권, 63개 검증 기준(데이터 16/API 22/PoC 14/UX 11)은 WBS에서 유지한다. 이번 검수는 14개 정본 blob SHA 실제 일치와 WBS 추적·인계 문서 내용 확인이다. 63개는 테스트 계획 개수이며 실제 제품 통과 0; 별도 validator, 실제 provider/model/사용성/배포 시험은 수행하지 않았다. PL-02의 문서 산출물은 인수 가능. 전체 G-PLAN은 기획 범위에서 인계 가능(잔여 기술/UX 검증 조건 명시), **G-DEV는 WAIT_GATE**.

다음 한 가지: PL-03을 읽기 전용 기술 결정안 작성으로 진행. 기존 기술 구조를 유지하되 후보별 공식 근거·지원 버전/라이선스·한국 이용·비용 한도·보안/운영 책임을 비교하고 선택안과 No-Go 조건을 문서화. 계정 생성/구매/API 호출/제품 구현 없이 작성한다. 그 뒤 PL-04는 Founder에게 명시 개발 착수 범위 및 유료 사용 금지/허용 범위를 결정받는다.

재개 프롬프트: “JuHall의 최신 docs/planning/STATUS.md와 HANDOFF.md, MASTER_WBS.md의 다음 READY 작업을 읽고 이어서 진행해줘. 현재 기획만 승인됐으니 실제 구현·외부 시험·비용·배포는 승인되지 않았다고 간주해. 결과 근거와 미검증 항목을 정본에 반영해줘.”
