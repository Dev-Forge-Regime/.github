<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Dev-Forge-Regime/.github/main/profile/assets/banner-dark.svg">
    <img src="https://raw.githubusercontent.com/Dev-Forge-Regime/.github/main/profile/assets/banner-light.svg" alt="Dev-Forge-Regime — Software · Systems · Research" width="1200">
  </picture>
</h1>

<p align="center">
  <a href="#a0-software-solutions">Solutions</a> ·
  <a href="#a1-products--services">Products</a> ·
  <a href="#a2-engineering--standardization">Research &amp; Engineering</a> ·
  <a href="#a3-collaboration--governance">Collaboration</a> ·
  <a href="#a4-sustainability--evolution">Evolution</a>
</p>

Dev-Forge-Regime은 응용 소프트웨어부터 이를 실행하는 엔진·런타임·인프라까지 연구하고 개발한다. 기존 도구가 제공하지 못하는 기능이나 성능이 필요하면 기반 기술을 직접 구현한다. 제품 개발에서 얻은 기술을 독립 라이브러리와 개발 도구로 발전시키고, 장기적으로 다른 개발자도 이용할 수 있는 실행 환경과 인프라를 구축한다.

## A0. Software Solutions

기술을 제공하는 형태에 따라 다음 분야를 발전시킨다.

| 분야 | 개발 방향 |
|---|---|
| **Open-source Libraries & Frameworks** | 그래픽·계산·데이터 처리 등 독립적으로 설치할 수 있는 라이브러리와 언어별 SDK |
| **Developer Tools & Infrastructure** | 개발 환경 구성, 빌드, 성능 분석, 테스트와 배포를 자동화하는 CLI 및 개발 도구 |
| **Software as a Service (SaaS)** | 여러 조직이 사용할 수 있는 서비스. 계정·데이터 격리, 사용량 관리, 제품별 확장 기능 |
| **Platform as a Service (PaaS)** | 애플리케이션과 사용자 정의 작업을 실행하는 플랫폼. 패키징, 작업 스케줄링, 실행 환경 분리, 버전 관리 |
| **Infrastructure as a Service (IaaS)** | 연산·스토리지·네트워크 자원의 할당과 회수, 자원 사용량 및 비용 관리 |

현재는 제품과 라이브러리 개발 단계다. 다음으로 살펴볼 분야는 제품이 달라도 쓸 수 있는 계산 모듈, 실행 환경, 데이터 처리 및 개발 도구다. 독립 패키지와 자체 설치형 소프트웨어에서 시작해 수요와 기술이 확보되면 호스팅 서비스나 플랫폼으로 확장한다. PaaS·IaaS의 사업 범위와 제공 시기는 미정이다.

## A1. Products & Services

개별 제품과 독립 기술 프로젝트는 담당자가 개발 일정, 데이터 모델과 기술 스택을 정한다. 제품의 필요로 시작한 기술이라도 다른 분야에서 독립적으로 사용할 수 있다면 제품과 별개로 발전시킬 수 있다.

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/Dev-Forge-Regime/IBM-1st-Project">UniPlace</a></h3>
      <p>주거 및 공간 검색, 계약, 예약, 결제·시설 운영 서비스</p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/Dev-Forge-Regime/FlowMat">FlowMat</a></h3>
      <p>분야에 관계없이 흐름을 설계하고 실행·시뮬레이션하는 플랫폼과 제조·물류 등 업무 시스템</p>
    </td>
  </tr>
</table>

두 제품 모두 개발 중이다. 독립적인 신규 제품, 오픈소스 도구와 연구 프로젝트의 제안을 받는다.

## A2. Engineering & Standardization

### Research Areas

기반 기술 연구 후보는 다음과 같다. 분야별 우선순위와 실행 시기는 개별 연구 프로젝트에서 정한다.

| 연구 분야 | 검토할 기술과 목표 |
|---|---|
| **Systems & Programming Languages** | 타입을 갖춘 실행 모델, 중간 표현(IR), 표현식 언어·컴파일러, 메모리 관리 및 네이티브·WebAssembly 실행 성능. 독립 실행이 가능한 라이브러리와 런타임 개발 |
| **Graphics & Simulation** | 렌더링, 공간·기하 계산, GPU 가속, CAD 데이터 호환과 수치 계산. 화면 구성과 계산 모델을 분리한 편집기·시뮬레이션 엔진 개발 |
| **Data & AI** | 데이터 저장·인덱싱, 검색·추천, 모델 평가, 추론 엔진, CPU·GPU 연산 및 최적화 알고리즘. 모델과 데이터 처리 경로를 함께 개선하고 정확도·지연·메모리 사용량을 비교 |
| **Distributed Systems & Cloud** | 이벤트 전달, 상태 재현, 작업 스케줄링, 실행 격리와 연산·메모리·스토리지·네트워크 자원 할당. 여러 환경에 프로그램을 실행·배포할 수 있는 도구 개발 |
| **Security & Reliability** | 권한 경계, 데이터 무결성, 실행 환경 격리, 장애 복구. 독립 서비스와 실행 엔진을 연결할 때 필요한 안전한 통신·실행 방식 연구 |

### Technology Projects

현재 구현 중이며 저장소에서 코드와 사용 범위를 확인할 수 있는 기술

| 프로젝트 | 구현 중인 기술 |
|---|---|
| [flowmat-editor](https://github.com/Dev-Forge-Regime/flowmat-editor) | 독립형 TypeScript 벡터 편집 라이브러리 |
| [flowmat-compute](https://github.com/Dev-Forge-Regime/flowmat-compute) | Rust·WebAssembly 계산 라이브러리 |
| [uniplace-ai](https://github.com/Dev-Forge-Regime/uniplace-ai), [flowmat-ai](https://github.com/Dev-Forge-Regime/flowmat-ai) | AI 서비스 및 모델 호출 없이 저장된 응답을 채점하는 평가 도구 |

### Engineering Principles

- 연구 단계에서는 경쟁 구현을 허용한다. 기존 구조의 제약이 해결하기 어려우면 다른 언어·자료구조·알고리즘·엔진으로 새로 설계할 수 있다. 채택은 기술의 유행이나 이전 투자보다 기능, 실제 워크로드, 정확성과 자원 사용량으로 결정한다.
- 여러 제품이 연결되는 지점에서는 API, 자료형, 단위, 데이터 형식, 오류 의미와 버전 호환 범위를 맞춘다. 제품 내부의 언어·런타임·구현은 각 팀이 결정한다.
- 한 제품에서 연구 중인 엔진이나 모듈을 일찍 분리할 필요는 없다. 인증·결제·알림·공용 UI 등의 통합도 실제 공유 수요와 독립 실행을 검증한 뒤 결정한다. 이미 쓰이는 공개 계약과 데이터는 이전 방법을 갖춘다.
- 독립적으로 공개하는 소프트웨어에는 제품 내부 데이터 모델이나 인프라에 대한 의존성을 최소화하고, 설치·실행 방법과 지원 범위를 제공한다. 외부 라이브러리의 공개 표준과 라이선스를 존중한다.

## A3. Collaboration & Governance

- 제품과 연구 프로젝트의 기술적 결정은 담당자가 주도한다. 되돌릴 수 있는 실험은 별도 계획서나 ADR 없이 시작하고, 이견은 확인 가능한 가설로 바꾸어 비교한다. 공용 작업은 담당자끼리 직접 조정한다.
- 초기 제품 기능은 사용자가 막히는 실제 동작부터 해결한다. 투자할 범위를 좁혀 끝까지 동작하는 버전을 만들고 피드백을 받아 확장한다. 장기 기술 연구에 제품 출시 주기를 강제하지 않는다.
- 여러 팀에서 같은 기술 문제를 연구할 수 있다. 재현 입력과 결과 형식을 공유하고, 새로 개발한 기술을 독립 도구로 만들지는 담당자가 판단한다.
- 연구 결과는 실행 코드, 입력과 측정 결과로 공유한다. 실패한 연구도 재현 가치가 있으면 남긴다. 빌드·실행·결과 확인에 걸리는 반복 시간을 개선해 다음 실험을 빠르게 시작한다.
- 커밋과 PR 제목은 짧은 영어로 작성하고 변경 이유는 이력에 남긴다. 연구·개발 결과는 직접 확인할 수 있는 구현과 근거로 공유한다. 상세 기여 절차는 아래 기여 안내, 실험 방법은 Experiment & Deployment에서 관리한다.
- 공용 API, 사용자 데이터, 결제, 공유 환경과 운영 시스템에 영향을 주는 변경은 영향을 받는 팀과 적용 범위·순서를 협의하고 필요한 승인을 받는다. 외부 오픈소스의 공통 결함을 수정했다면 원본 프로젝트에도 기여한다.

## A4. Sustainability & Evolution

언어·런타임·하드웨어가 발전하면서 기존의 기술적 제약이 사라지면 다시 연구한다. 초기 개발에서는 아직 사용되지 않는 내부 구현을 과감히 교체할 수 있다. 실제 워크로드에서 새 구현의 기능과 정확성, 지연·처리량, 메모리·비용을 확인한다.

| 단계 | 우선하는 결과 |
|---|---|
| **Research** | 작동하는 시제품, 새롭게 해결한 문제, 재현 가능한 측정 |
| **Development** | 끝까지 실행되는 기능, 병목 제거, 구현 변경의 효과 |
| **Adoption** | 실제 사용처에서 개선 확인, 필요한 연동 방식과 교체 비용 |
| **Production** | 서비스의 정확성·가용성, 보안, 장애 대응과 데이터 복구 |

구현한 기능과 해결한 기술 문제를 개발 성과로 평가한다. 사용자나 운영 시스템에 미치는 영향이 커질수록 검증을 확대한다. 기존 구현보다 효과가 좋은 것으로 확인되면 단계적으로 교체할 수 있다. 매출이 발생하거나 사용자 확보를 진행하는 단계에서는 운영·호환성에 오래 영향을 미치는 결정을 필요에 따라 ADR로 남긴다.

---

## Contribution

[Projects](https://github.com/orgs/Dev-Forge-Regime/repositories) · [Contribution Guide](https://github.com/Dev-Forge-Regime/.github/blob/main/CONTRIBUTING.md) · [Experiment & Deployment](https://github.com/Dev-Forge-Regime/devforge-deploy) · [Engineering Practices](https://github.com/Dev-Forge-Regime/.github#development-principles)
