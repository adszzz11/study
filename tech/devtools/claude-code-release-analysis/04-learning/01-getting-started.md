---
date: 2026-12-15
tags: [tech]
type: tech-tool-study
status: draft
---

# 시작하기 · 첫 리뷰 비교

[[tech/devtools/claude-code-release-analysis/README|릴리스 분석]]

## 실습 환경

테스트 저장소와 비교 가능한 과거 PR 몇 개를 준비한다. 각 PR의 base·head SHA, 미커밋 변경 포함 여부, 리뷰가 포착해야 할 문제와 허용할 패턴을 기록한다.

```bash
claude --version
git status --short
git log --oneline origin/main..HEAD
```

`origin/main`은 예시의 기준 브랜치다. 대상 저장소의 실제 base를 확인하고, 비교하는 두 실행에서 같은 diff를 사용한다.

## 리뷰 범위 확인

Graphite나 git-town 스택에서 인자 없는 `/code-review`는 현재 브랜치만 검토한다. 릴리스 노트가 안내하는 전체 스택과 미커밋 변경 포함 예시는 다음과 같다.

```text
/code-review
/code-review origin/main...HEAD plus uncommitted changes
```

각 실행에서 검토한 브랜치와 범위를 기록한다. 전체 스택을 검토할 때 미커밋 변경도 포함할지 실험 시작 전에 정한다.

## REVIEW.md 평가

1. 유료 플랜에서 `/eval-builder` 베타가 제공되면 같은 과거 PR 세트에 기존 `REVIEW.md`와 수정본을 각각 적용한다. 베타를 사용할 수 없으면 고정된 diff에서 `/code-review`로 두 규칙을 비교한다.
2. 각 finding을 사람이 사전에 기록한 기대 항목과 대조한다. 기대 finding의 누락과 불필요한 finding을 따로 센다.
3. 보안 및 `REVIEW.md` 라벨을 기록한다. `Important` 라벨은 제거됐으며 라벨 없는 finding은 중요 항목으로 취급한다.

| PR과 diff | REVIEW.md 버전 | 기대 finding 누락 | 불필요한 finding | 라벨 및 판단 근거 |
|---|---|---|---|---|
| PR 번호와 base/head SHA | 기존 또는 수정 | 건수와 해당 항목 | 건수와 해당 항목 | 분류와 파일 위치 |

규칙별로 어떤 finding이 추가되거나 사라졌는지 설명할 수 있으면 실습을 마친다.

## Sources

- [Claude Code v2.1.347 공식 릴리스 노트](https://github.com/anthropics/claude-code/releases/tag/v2.1.347)
