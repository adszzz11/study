---
date: 2026-12-12
tags: [tech]
type: tech-tool-study
status: draft
---

# Deep Dive · 두 태그의 비교 범위

[[tech/devtools/codex-rust-release/README|학습 경로]]

## 비교 기준 정하기

팀에서 실제로 사용하는 버전의 태그를 선택한다. 아래 `BASE_TAG`에는 그 태그 이름을 넣는다. 두 태그가 로컬에 있어야 한다.

```bash
BASE_TAG='실제-기준-태그'
git rev-parse --verify "refs/tags/${BASE_TAG}^{commit}"
git rev-parse --verify 'refs/tags/rust-v0.177.3^{commit}'

git log --oneline "${BASE_TAG}..rust-v0.177.3"
git diff --stat "${BASE_TAG}" rust-v0.177.3
```

- `git log`는 대상 태그에서 도달할 수 있고 기준 태그에서는 도달할 수 없는 커밋을 보여 준다.
- `git diff --stat`은 두 태그가 가리키는 소스 트리의 파일별 변경 규모를 보여 준다. 동작이나 호환성을 검토할 때는 관련 파일의 diff와 테스트 결과를 함께 확인한다.
- 결과에 기준 태그와 대상 태그의 전체 commit hash를 적어 비교 범위를 재현할 수 있게 한다.

## 수집 상태 기록하기

Compare는 로딩 오류로 diff를 확인할 수 없었다. Assets는 화면에 표시된 개수 `2`와 파일 목록 미확인 상태를 함께 기록한다. 파일명, 플랫폼, checksum 및 서명은 파일과 관련 검증 정보가 확보된 시점에 기록한다.

## Sources

- [GitHub · Release 0.177.3 · openai/codex](https://github.com/openai/codex/releases/tag/rust-v0.177.3)
