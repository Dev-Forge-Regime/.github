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
| [PostHog · Small teams](https://posthog.com/handbook/wide-company) | 작은 팀이 제품을 맡는다. | 문제를 맡은 팀이 실험부터 채택 후 유지까지 책임진다. |
| [Basecamp · Shape Up](https://basecamp.com/shapeup/1.2-chapter-03) | 먼저 투자할 시간을 정하고 범위를 맞춘다. | 실험마다 멈출 조건을 잡는다. 조직 공통 주기는 두지 않는다. |
| [Linear · Scope projects down](https://linear.app/method/scope-projects) | 초기 버전의 범위를 줄여 피드백을 빨리 받는다. | 한 사람이 한 가지 일을 끝내는 장면부터 시연한다. |
| [Plausible · 창업 회고](https://plausible.io/blog/ignore-startup-advice) | 글을 쓸 당시 핵심 인원 10명이 실제 수요에 집중했다. | 장기 연구는 허용한다. 제품에 계속 싣는 기능은 쓸 곳이 분명해야 한다. |

### 우리 사례

[FlowMat의 2026-11-21 측정](https://github.com/Dev-Forge-Regime/FlowMat/blob/93ff7a473e1dfdde3a61352cb5f3fc23a3347baf/docs/operations/performance-baseline.md) §6에서 그래프 170개의 검증 결과는 같았다. 당시 JVM에서 Chicory로 컴파일한 WebAssembly의 검사 시간 중앙값은 Java의 18.7배였다. 서버는 Java를 유지하고 편집기는 WebAssembly로 브라우저에서 직접 검사한다. 런타임이나 부하가 바뀌면 같은 입력으로 다시 판단할 수 있다.
