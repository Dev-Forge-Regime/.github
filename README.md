# .github

Dev-Forge-Regime의 공통 개발 원칙과 기여 기준을 관리한다.

## Development Principles

- **Research & Development** — 제품 계획과 별개로 기술 연구를 제안하고 실행한다. 기존 구현을 유지한 채 새 언어, 런타임, 알고리즘을 시험할 수 있다.
- **Technical Evaluation** — 기능은 실제 실행 결과로, 최적화는 같은 입력과 환경에서 측정한 처리량·지연·메모리·비용으로 판단한다. 제품에 적용하지 않은 실험도 재현 가능한 결과를 남기면 연구 자산으로 활용한다.
- **Team Autonomy** — 기술 스택, 내부 아키텍처, 연구 우선순위는 담당 팀이 결정한다. 공동 모듈은 실제 공유 수요와 유지 비용을 검토한 뒤 분리한다.
- **Open Source** — 독립적으로 쓸 수 있는 라이브러리와 도구에는 실행 예제와 지원 범위를 제공한다. 외부 프로젝트에서 공통으로 발생하는 문제를 수정하면 원본 프로젝트에도 기여한다.
- **Delivery** — 개발 중에는 실험 속도를 우선하고, 사용자·공유 데이터·운영 환경에 영향을 주는 변경은 위험에 맞게 검증한다. 커밋은 짧은 영어 한 줄로 작성하고 필요한 설명은 PR과 기존 기록에 남긴다.

## Repository

| 경로 | 용도 |
|---|---|
| [profile/README.md](profile/README.md) | 조직의 목표, 제품, 연구 분야 |
| [CONTRIBUTING.md](CONTRIBUTING.md) | 실험, 코드 기여, 커밋·PR 및 검증 기준 |
| [PR template](.github/pull_request_template.md) | 공통 PR 양식 |
| [Commit attribution](.github/workflows/commit-attribution.yml) | 재사용 가능한 커밋 작성자 검사 |
| [devforge-deploy](https://github.com/Dev-Forge-Regime/devforge-deploy) | 버전 비교, 실험 환경, 배포 및 복구 |
