# .github

Dev-Forge-Regime의 공개 조직 자료다. 비공개 프로젝트 정보나 내부 주소, 비밀값은 싣지 않는다.

| 자료 | 쓰임 |
|---|---|
| [조직 소개](profile/README.md) | 제품과 연구 방향 |
| [기여 안내](CONTRIBUTING.md) · [PR 양식](.github/pull_request_template.md) | 별도 안내나 양식이 없는 저장소의 기본값 |
| [작성자 표기 검사](.github/workflows/commit-attribution.yml) | 사용하는 저장소에서 `Dev-Forge-Regime/.github/.github/workflows/commit-attribution.yml@main`을 호출 |
| [실험 환경과 배포](https://github.com/Dev-Forge-Regime/devforge-deploy) | 두 버전 비교, 실험 정리, 배포와 복구 |

## 개발 방식을 정할 때 참고한 사례

2026-12-26에 확인한 공개 글과 팀별 사례다. 오른쪽 열은 Dev-Forge-Regime에서 적용하는 방식이다.

| 출처 | 참고한 점 | 우리 팀의 선택 |
|---|---|---|
| [Amazon · 2016 주주 서한](https://www.aboutamazon.com/news/company-news/2016-letter-to-shareholders) | 되돌리기 쉬운 결정의 절차를 줄인다. | 격리된 실험은 바로 시작한다. 외부에 영향을 줄 때 승인 범위를 확인한다. |
| [Google · Small CLs](https://google.github.io/eng-practices/review/developer/small-cls.html) | 한 번에 독립적으로 검토할 변경을 보낸다. | 결과를 따로 검증하고 되돌릴 수 있게 PR을 나눈다. 줄 수 제한은 두지 않는다. |
| [우아한형제들 · 실시간 마케팅 PoC](https://techblog.woowahan.com/22043/) | 목표 부하로 파이프라인의 병목을 찾았다. | 함수가 빨라져도 전체 작업 시간이 줄었는지 따로 잰다. |
| [토스 · 디바이스 팜](https://toss.tech/article/device-farm-nebula) | 팀마다 반복되던 기기 관리 부담을 모았다. | 여러 팀이 실제로 부담하는 비용부터 확인하고 공통화한다. |
| [PostHog · Small teams](https://posthog.com/handbook/wide-company) | 작은 팀이 제품을 맡고 사용자와 직접 일한다. | 제품 팀이 사용자 의견을 바탕으로 개발 우선순위와 구현 방법을 결정한다. |
| [Basecamp · Shape Up](https://basecamp.com/shapeup/1.2-chapter-03) | 먼저 투자할 시간을 정하고 범위를 맞춘다. | 실험마다 멈출 조건을 잡는다. 조직 공통 주기는 두지 않는다. |
| [Linear · Scope projects down](https://linear.app/method/scope-projects) | 초기 버전의 범위를 줄여 피드백을 빨리 받는다. | 한 사람이 한 가지 일을 끝내는 장면부터 시연한다. |
| [Plausible · 창업 회고](https://plausible.io/blog/ignore-startup-advice) | 글을 쓸 당시 핵심 인원 10명이 실제 수요에 집중했다. | 장기 연구는 허용한다. 제품에 계속 싣는 기능은 쓸 곳이 분명해야 한다. |
| [Microsoft · GitHub 프로필](https://github.com/microsoft/.github/blob/main/profile/README.md) | 제보와 기여를 해당 저장소의 이슈로 안내한다. | 조직 소개에서 제품 저장소와 기여 방법으로 바로 이동할 수 있게 한다. |
| [Google Open Source](https://opensource.google/) | 자사 제품에 오픈소스를 활용하고 코드 공개와 외부 기여를 지원한다. | 여러 사용자가 겪는 문제를 고쳤다면 원본 프로젝트에도 수정을 제안한다. |
| [Astral](https://astral.sh/about) | 개발 도구를 만들 때 기존 표준과 생태계의 호환성을 중시한다. | 독립 도구를 공개할 때 지원 버전과 별도 제품 설치 없이 실행할 예제를 제공한다. |
| [MIT CSAIL · PDOS](https://pdos.csail.mit.edu/) | 연구 주제와 [구현한 시스템](https://pdos.csail.mit.edu/software/)을 나누어 소개한다. | 당장 제품에 넣지 않는 연구도 허용하고, 결과를 공유할 때 실행 가능한 코드나 예제를 연결한다. |
| [Stanford · DAWN](https://dawn.cs.stanford.edu/) | 하나의 연구 목표 아래 [각 프로젝트](https://dawn.cs.stanford.edu/flagship-projects)가 어떤 문제를 다뤘는지 설명한다. | 조직의 장기 목표와 현재 개발 중인 제품을 구분하고, 제품마다 용도와 저장소를 함께 안내한다. |

### 우리 사례

[FlowMat의 2026-11-21 측정](https://github.com/Dev-Forge-Regime/FlowMat/blob/93ff7a473e1dfdde3a61352cb5f3fc23a3347baf/docs/operations/performance-baseline.md) §6에서 그래프 170개의 검증 결과는 같았다. 당시 JVM에서 Chicory로 컴파일한 WebAssembly의 검사 시간 중앙값은 Java의 18.7배였다. 서버는 Java를 유지하고 편집기는 WebAssembly로 브라우저에서 직접 검사한다. 런타임이나 부하가 바뀌면 같은 입력으로 다시 판단할 수 있다.
