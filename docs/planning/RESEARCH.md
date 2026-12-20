# JuHall — 초기 조사 기록
2026-12-20 KST. 이전 대화의 공개 자료 조사 요약. 신규 계정 가입이나 실제 외부 실행은 테스트하지 않았다. 가격은 조사 당시 표시된 플랜·공개 자료에 기반하며 한국 결제 금액/계정별 한도는 별도 확인 필요.

## 에이전트 조사
| 서비스 | 기능 | 가격 정보 | 공식 근거 / 확인 한계 |
|---|---|---|---|
| Muse (Meta) | 일상, 쇼핑, SNS, 이메일, 백그라운드 | 기본 무료+유료, 상세 미확인 | [한국 출시](https://about.fb.com/ko/news/2026/12/meta-muse-launch-in-korea/) |
| dot (OpenAI) | 업무·일정·조사·반복 작업 | Plus $20/월부터, 순차 제공 | [도움말](https://help.openai.com/ko-kr/articles/20001530-getting-started-with-your-dot), [요금](https://help.openai.com/en/articles/6950777-what-is-chatgpt-plus) |
| Claude Duet | 회의·브리핑·문서·예약 작업 | Pro $20/월부터 | [제품](https://claude.com/changelog/claude-duet-out-of-research-preview), [가격](https://claude.com/pricing) |
| Grok Bot | 장기 업무·이벤트 루틴 | 신규 Premium $30/월부터, 기존 일부 플랜 지원 | [FAQ](https://docs.grok.com/grok-bot/faq), [가격](https://docs.grok.com/x-subscription/pricing) |
| Pickle | 전화·예약·쇼핑·정기 작업 | 무료 다운로드, 인앱 구매 | [공식](https://pickle.com/ko/), [예약 업무](https://www.pickle.com/help/tasks/scheduled) |
| 키링 | 전화·해지·소비·가격 감시 | 무료 다운로드+인앱 구매, 세부 미확인 | [공식](https://keyringapp.ai/keyring/landing) |
| Vooy | 소셜·그룹 계획·일상 | 기본 무료+토큰 충전, 공개 약관 기준 | [공식](https://vooy.com/ko), [약관](https://vooy.com/en/docs/terms/2026-10-30) |
| 버드 | 네이버 생활 서비스·브리핑·가격 감시 | 앱 무료 다운로드, 가입 초대 순차 확대 | [공식 발표](https://navercorp.com/media/pressReleasesDetail?seq=10035002) |
| 에이닷올(SK텔레콤) | 전화·문자·앱 | 기본 무료 방향, 한도 미확인 | [모두의 AI 발표](https://www.korea.kr/multi/visualNewsView.do?newsId=148978086&pWise=main&pWiseMain=R4) |
| 톡톡박사(카카오) | 카카오톡 기반 | 동일, 세부 미확인 | 위 정부 발표 |
| 이음큐브(KT) | 전화·문자·TV | 동일, 세부 미확인 | 위 정부 발표 |
| Aside | 브라우저 업무·예약 루틴 | 무료 3개 활성 루틴, Pro $20/월, Max $200/월 | [요금](https://docs.aside.com/help/subscription), [루틴](https://docs.aside.com/help/automation) |
| 클릭(메멘토AI) | Android 모바일 UI 조작 | 세부 미확인 | [공식](https://clickapp.io/) |
| Instinct | 문자·전화 개인 비서 | 미확인 | [공식](https://instinct.com/), 국내 가입 및 한국어 확인 필요 |

모두의 AI는 단일 앱이 아니라 세 개 제공 서비스의 정부 지원 프로젝트다.

## 외부 연결 근거
| 서비스 | 외부 제어 API | MCP | A2A | 수신 Webhook |
|---|---|---|---|---|
| Grok Bot | 미확인 | 도구 연결 확인 | 미확인 | 루틴 트리거 확인 |
| dot | 미확인 | 개별 사양 미확인 | 미확인 | 미확인(대신 본인 이메일 업무 전송) |
| Duet | 미확인 | 커넥터 지원, 사용자 정의 범위 미확인 | 미확인 | 미확인 |
| Aside | 미확인 | 로컬 도구 연결 확인 | 미확인 | 미확인 |
| Vooy | 미확인 | 제3자 사례, 현재 공식 사양 미확인 | 미확인 | 미확인 |
| 나머지 서비스 | 미확인 | 미확인 | 미확인 | 미확인 |

미확인은 미지원이 아니다. 모델 API, 내부 파트너 API, MCP 클라이언트 지원은 외부 에이전트의 업무 등록/조회 API와 다르다.
- [Grok Bot Webhook](https://docs.grok.com/grok-bot/routine-triggers)
- [Grok Bot MCP](https://docs.grok.com/grok-bot/mcp)
- [dot 이메일](https://help.openai.com/en/articles/20001732-set-up-and-use-your-dots-email): 사용자 소유 인증 발신자만 업무 지시 가능.
- [Poppy](https://personalagentprotocol.org/): 개인용 에이전트와 기업의 상호작용 규격. [Pickle 설계 파트너 합류](https://sierra.ai/blog/pickle-joins-poppy). 외부 에이전트 직접 제어 능력 증거는 아님.
- 다음 기술 검증: Grok Bot 루틴과 dot 이메일 전달 → 결과 수신 및 요청 매칭 → 다른 에이전트에 결과 전달. 실제 계정 및 API/이메일 발신 권한은 미검증.

## 경쟁 제품
| 제품 | 공개 기능 | JuHall 검토 |
|---|---|---|
| [딸깍](https://ddalkak.work/ai) | 한국 AI 비서 소개·비교·추천 링크 | 카탈로그만으로 차별화 부족 |
| [AI Toolkit KR](https://www.aitoolkit-kr.com/) | 도구·워크플로우 안내 | 한국어 탐색 대체재 |
| [Futurepedia](https://www.futurepedia.io/) | 도구 스택·워크플로우 추천 및 진척 | 활용법 공유·추천 겹침 |
| [The AI Catalogue](https://aicatalogue.ai/) | 도구·에이전트·MCP·스킬 지도 | 탐색·스택 구성 겹침 |
| [Agent.ai](https://agent.ai/) | 에이전트 제작·마켓플레이스 | 활용 및 공유 경쟁 |
| [Make Grid](https://www.make.com/grid) | Make 시나리오·앱·AI 에이전트 시각화 | 캔버스와 자동화 가시성 참고 |
| [Zapier Agents](https://zapier.com/apps/agents/integrations) | 앱 연동 자동화 | 실행 대체재 |
| [Boomi](https://boomi.com/platform/agent-management/) | 기업용 에이전트 등록·통제 | 관리 계층 유사 |
| [MuleSoft Agent Fabric](https://www.mulesoft.com/ai/agent-fabric) | 기업용 다중 플랫폼 에이전트 관리 | 장기 기술 방향 유사 |
| [Agent Atlas](https://www.agent-atlas.com/) | 에이전트 비교 디렉터리 | 기존 가칭과 중복, 현재 JuHall로 변경 |

결론: 등록, 워크플로우 시각화, 개인 AI 환경의 실제 협업 결합은 차별화 가설이지 시장 독점 또는 경쟁 부재가 아니다. 경쟁 제품 실제 계정 사용 비교 및 외부 수요 조사 필요.

## 2026-12-21 기술 연결 재확인
- [기술 PoC 계획](TECHNICAL_POC.md)에 공식 연동 근거 및 실험 매트릭스를 상세히 기록했다. Grok Bot Webhook 200은 루틴 수락일 뿐 완료가 아니며 필터 불일치 시 실제 실행이 없을 수 있다. Grok Bot MCP는 외부 도구 호출 방향이고, 공개 결과 수신 API를 확인한 것은 아니다.
- dot의 이메일 업무 요청은 소유자 계정에서만 가능하다. 제3자 회신 자체는 새 업무가 아니다. JuHall의 사용자 승인 OAuth 발신 및 실제 회신 자동수신 가능성은 미검증. 기존 전체 서비스 기능·가격 목록은 재검증하지 않았다.
