# .github

Dev-Forge-Regime의 조직 공통 개발 원칙과 기여 기준을 관리한다.

## Development Principles

기술을 연구하고 제품을 개발하는 데 필요한 자율성을 보장한다. 연구용 시제품, 제품에 채택할 구현, 운영 환경에 배포할 변경에는 각각 다른 검증 기준을 적용한다.

### 개발 방식을 정할 때 참고한 사례

2026-12-26 기준. 공개된 기술 사례와 개발 방식을 조직의 실제 작업에 적용할 수 있도록 정리했다.

#### 1. Technical Research

MIT CSAIL의 PDOS 그룹은 운영체제, 멀티코어 확장성, 컴파일러, 분산 시스템을 연구하며 Noria 같은 데이터 흐름 시스템을 구현했다. Stanford DAWN은 머신러닝을 쉽게 개발하고 운영하기 위한 연구 프로그램에서 데이터 분석 런타임 Weld와 학습 데이터 관리 시스템 Snorkel 등을 개발했다. 개별 연구 프로젝트에는 해결하려는 문제와 실제 소프트웨어 결과물이 있다. ([MIT PDOS 연구](https://pdos.csail.mit.edu/), [소프트웨어](https://pdos.csail.mit.edu/software/), [Stanford DAWN](https://dawn.cs.stanford.edu/), [연구 프로젝트](https://dawn.cs.stanford.edu/flagship-projects))

**적용**

- 제품의 현재 로드맵과 독립적으로 시스템, 언어 및 런타임, 그래픽스, 데이터·AI, 인프라 연구를 제안하고 시험할 수 있다.
- 논문이나 기술 문서를 읽고 끝내지 않는다. 구현한 코드, 시연, 측정값, 발견한 한계 중 공유할 가치가 있는 결과를 남긴다.
- 제품의 코드나 서비스에 의존하지 않아도 쓸 수 있는 결과물은 라이브러리, 엔진, CLI, SDK 등 독립 소프트웨어로 발전시킬 후보가 된다.
- 기존 구현과 경쟁하는 실험을 허용한다. 아직 제품에 반영하지 않은 연구에는 ADR, 영구 회귀 테스트, 제품 모듈 추출을 요구하지 않는다.

#### 2. Decision Making & Team Autonomy

Amazon의 2016년 주주 서한은 쉽게 되돌릴 수 있는 결정에 가벼운 절차를 적용할 것을 제안한다. PostHog는 제품을 맡은 소규모 팀이 개발할 기능을 직접 결정하고 사용자와 소통하며 자율적으로 출시할 수 있도록 운영한다. ([Amazon](https://www.aboutamazon.com/news/company-news/2016-letter-to-shareholders), [PostHog](https://posthog.com/handbook/wide-company))

| 누가 결정하는가 | 범위 |
|---|---|
| 제품·연구 담당자 | 맡은 범위의 로컬 실험, 알고리즘, 기술 스택 비교, 내부 구현 방향 |
| 영향을 받는 팀 | 공용 패키지나 API 변경, 다른 제품으로의 연동, 호환 버전과 적용 순서 |
| 소유자 및 운영 책임자 | 기존 승인 기준에 따른 비용 발생, 외부 전송, 공유 데이터·결제·권한 변경, 패키지 발행과 배포 |

독립된 실험은 다른 팀의 일정이나 공통 기술 스택을 기다릴 필요가 없다. 외부 시스템, 공용 API, 사용자 데이터와 비용에 영향을 미치는 작업은 기존 승인 절차를 유지한다.

#### 3. Scope & Delivery

Basecamp의 Shape Up은 먼저 투자할 시간을 정하고 그 안에서 범위를 조절한다. Linear는 초기 제품 개발에서 소수 인원이 1~3주 안에 끝낼 수 있는 범위를 권한다. Google의 코드 리뷰 지침은 한 변경을 독립적으로 이해하고 검토할 수 있는 크기로 나누도록 한다. Plausible의 창업 회고는 핵심 인원 10명으로 실제 수요와 지속 가능한 운영에 집중한 사례를 설명한다. ([Basecamp](https://basecamp.com/shapeup/1.2-chapter-03), [Linear](https://linear.app/method/scope-projects), [Google Small CLs](https://google.github.io/eng-practices/review/developer/small-cls.html), [Plausible](https://plausible.io/blog/ignore-startup-advice))

**적용**

- 기술 실험은 확인할 질문과 투자할 범위를 정한다. 더 진행해도 판단이 달라질 근거가 없으면 멈추고, 후속 연구가 필요하면 이어간다. 모든 연구에 같은 기간을 적용하지 않는다.
- 새 기능은 사용자가 수행하는 작업 하나를 처음부터 끝까지 구현한 뒤 필요한 기능을 확장한다.
- PR은 독립적으로 검증하고 되돌릴 수 있는 변경으로 나눈다. 임의의 코드 줄 수 제한은 두지 않는다.
- 도입한 기술의 개수나 문서·커밋·저장소 수로 성과를 판단하지 않는다. 제품에 계속 유지할 기능에는 구체적인 사용처가 있어야 한다.

#### 4. Performance Engineering

우아한형제들의 실시간 마케팅 PoC는 최대 순간 요청량 12,000 RPS에서 데이터가 5초 안에 전달되는지를 목표로 삼았다. 이벤트 입력부터 데이터베이스까지 파이프라인 전체를 부하 테스트했으며, 각 단계가 감당하는 처리량과 재시작 뒤 밀린 데이터의 처리도 검토했다. ([우아한형제들](https://techblog.woowahan.com/22043/))

**적용**

- 성능 실험은 개선할 동작과 실제 병목을 먼저 확인한다. 비교 대상과 입력, 실행 환경을 맞추고 정확성, 지연, 처리량, 메모리 및 비용 중 해당하는 지표를 측정한다.
- 함수나 모듈 하나가 빨라졌다면 데이터 변환, 직렬화, 네트워크, 렌더링 등을 포함한 전체 작업에도 효과가 있는지 확인한다.
- 실험 결과가 편차보다 작거나 기대 이하라면 도입을 보류한다. 기술의 버전, 하드웨어, 입력 규모가 달라지면 다시 측정한다. 외부 기업의 부하 수치를 조직 공통 목표로 가져오지 않는다.

#### 실제 측정 사례

[FlowMat의 Java·WebAssembly 비교](https://github.com/Dev-Forge-Regime/FlowMat/blob/93ff7a473e1dfdde3a61352cb5f3fc23a3347baf/docs/operations/performance-baseline.md) (2026-11-21)

| 서버 검증 방식 | 중앙값 | p95 |
|---|---:|---:|
| Java 직접 실행 | 103 µs | 244 µs |
| JVM의 Chicory 컴파일 | 1.9 ms | 4.1 ms |
| JVM의 Chicory 해석 | 101 ms | 191 ms |

그래프 170개는 동일한 검증 결과를 냈다. 컴파일 방식의 중앙값은 Java의 18.7배로 당시 허용 기준인 2배를 초과했다. 서버의 Java 구현을 유지하고, 편집기는 브라우저에서 직접 실행할 수 있는 WebAssembly를 사용한다. 이 수치는 특정 입력과 실행 환경의 결과이므로 런타임이나 데이터 조건이 바뀌면 다시 측정할 수 있다.

[UniPlace AI의 HTTP 벤치마크](https://github.com/Dev-Forge-Regime/uniplace-ai/blob/main/README.md#measure-http-latency)에서는 합성 데이터로 추천과 검색 API를 비교한다. 공간 후보 5개와 50개, 동시 요청 1개와 8개에서 중앙값과 p95를 측정하며 응답 내용이 바뀌지 않는지도 검사한다. 실제 모델 호출과 벡터 검색 엔진은 제외하므로 결과의 적용 범위도 분명하다.

#### 5. Shared Infrastructure & Open Source

토스의 네뷸라는 각 팀이 5~10대 수준의 실기기를 관리하며 반복적으로 부담하던 작업을 공용 테스트 인프라로 통합했다. 기기 점유와 테스트 실행을 API로 제공하고, 기존 Appium의 확장 한계에 대응해 기기 컨트롤러를 직접 구현했다. Astral은 Rust로 Python 개발 도구 Ruff와 uv를 개발하면서 기존 Python 표준과 생태계의 호환을 중시한다. ([토스](https://toss.tech/article/device-farm-nebula), [Astral](https://astral.sh/about))

Microsoft의 공개 GitHub 프로필은 프로젝트별 이슈로 제보와 기여를 연결한다. Google의 Open Source Programs Office는 제품 내부의 오픈소스 활용, 코드 공개, 외부 공동체의 기여를 지원한다. ([Microsoft](https://github.com/microsoft/.github/blob/main/profile/README.md), [Google Open Source](https://opensource.google/))

**적용**

- 모듈이나 인프라를 공동 운영하기 전에 각 사용처의 요구사항, 반복 작업과 유지 비용을 확인한다. 실제로 같은 문제를 겪는 팀들이 있을 때 공용 API나 패키지를 설계한다.
- 라이브러리를 선택할 때 성능과 기능, 유지보수 상태, 라이선스, 교체 비용을 본다. 기존 기술의 구체적인 한계가 확인되면 직접 구현한 대안을 시험할 수 있다.
- 독립 도구는 제품의 내부 데이터나 서버 없이도 사용할 수 있게 한다. 지원 버전과 설치 방법, 실행 예제를 제공한다.
- 외부 라이브러리에는 공개 표준에 맞는 인터페이스를 사용하고, 공통 결함을 고쳤다면 재현 방법과 수정안을 upstream에 제안한다. 제보와 기여는 해당 프로젝트의 이슈와 PR에서 처리한다.

### 적용 중인 작업 규칙

| 구분 | 개발 방식 |
|---|---|
| 로컬 실험 | 격리된 환경에서 가상 입력으로 실행. 성공한 조건과 제약을 필요할 때 기록 |
| 제품 반영 | 관련 기능과 계약을 검증. 변경의 효과와 기존 호출자에 대한 영향을 확인 |
| 운영 반영 | 사용자·데이터·외부 서비스 영향과 복구 가능성을 검증하고 필요한 승인 획득 |
| 커밋·PR | 짧은 영어 한 줄 제목. 이유와 결과는 PR 또는 기존 이력에 기록 |
| 보고 | AI 에이전트의 일반 보고는 결과, 검사, 위험 중심으로 1~3줄 |
| 장기 결정 | 사용자 확보나 수익이 발생하는 제품에서 오래 유지할 결정은 필요에 따라 ADR에 기록 |

세부 작업 방법은 [CONTRIBUTING.md](CONTRIBUTING.md)와 개별 저장소의 개발 규칙을 따른다.

## Repository

| 경로 | 용도 |
|---|---|
| [profile/README.md](profile/README.md) | 조직의 목표, 제품, 연구 분야 |
| [CONTRIBUTING.md](CONTRIBUTING.md) | 실험, 코드 기여, 커밋·PR 및 검증 기준 |
| [PR template](.github/pull_request_template.md) | 공통 PR 양식 |
| [Commit attribution](.github/workflows/commit-attribution.yml) | 재사용 가능한 커밋 작성자 검사 |
| [devforge-deploy](https://github.com/Dev-Forge-Regime/devforge-deploy) | 버전 비교, 실험 환경, 배포 및 복구 |
