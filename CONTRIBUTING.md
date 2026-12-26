# 기여 안내

질문과 오류 제보는 [해당 프로젝트](https://github.com/orgs/Dev-Forge-Regime/repositories)의 Issues로. 같은 글이 있으면 새로 확인한 내용만 댓글로 추가.

> **제보 예시**
>
> 사각형 두 개를 선으로 잇고 가운데를 확대하면 두 사각형이 화면 밖으로 나가는 순간 선도 사라짐. 다시 축소하면 보임.

사용한 버전이나 브라우저를 알면 함께 적을 것. 공개 글과 캡처에서 고객 자료·계정 정보·내부 주소는 제외. 보안 문제는 비공개로 제보.

## 아이디어를 시험할 때

가상 입력으로 로컬에서 바로 시도해도 됨. 기획서나 ADR은 필요 없음. 공유할 땐 입력, 실행 방법과 실제 결과를 남길 것. 유료 호출·공유 환경 변경·배포는 사전 승인 필요.

[개발 원칙](README.md#development-principles) · [두 버전 비교 방법](https://github.com/Dev-Forge-Regime/devforge-deploy#로컬에서-두-버전-비교하기)

## 제품에 넣을 때

해당 저장소의 기여 안내부터 확인. [PR](.github/pull_request_template.md)은 한 번에 검토하고 되돌릴 수 있는 범위로 작성. 데이터·권한·결제·외부 API에 영향이 있으면 담당자와 변경 범위 및 복구 방법부터 합의.

| 바꾼 내용 | PR에 남길 것 |
|---|---|
| 오류 수정 | 제보한 순서로 다시 해 본 결과 |
| 새 기능·API | 실행 예시와 기대 결과. 저장 요청은 실패 후 재시도까지 확인 |
| 성능 개선 | 같은 작업의 전후 값과 단위, 달라진 조건 |

변경 이유는 기존 이슈나 이력에 있으면 링크로 충분함. 검사 결과와 못 돌린 이유를 적고, 필수 검사 통과 후 병합. 수정 버전이 나오면 원래 이슈에 버전과 확인 방법을 남길 것.

## 커밋과 PR 제목

`type(scope): summary` 형식의 짧은 영어 한 줄. 동사 원형으로 시작하고 마침표 생략. 50자 안팎, 최대 72자. `feat`, `fix`, `perf`는 범위 필수.

```text
fix(editor): keep crossing lines visible on zoom
```

<details>
<summary>비호환 변경과 병합 제목</summary>

일반 커밋은 본문 생략. 호환성이 깨지면 제목에 `!`를 붙이고 한 줄 비운 뒤 이전 방법을 영어로 작성.

```text
feat(api)!: require payment currency

BREAKING CHANGE: Send currency with each payment request.
```

PR 번호는 squash 병합 때만 제목 뒤에 ` (#번호)`로 추가. 글자 수에서 제외함.

</details>

<details>
<summary>작성자 표기</summary>

직접 기여할 때는 본인 계정 사용. 도구에 맡긴 작업도 author와 committer는 맡긴 사람의 계정으로 설정. 실제 공동 작성자는 유지하고 자동으로 붙은 도구 계정·세션 링크·생성 문구는 제거할 것.

[작성자 검사](.github/workflows/commit-attribution.yml)는 연결된 저장소에서 author, committer, `Co-authored-by`를 확인함. PR 본문은 직접 확인.

</details>
