---
date: 2026-12-24
tags: [tech]
type: tech-tool-study
status: draft
---

# 시작하기 — 리뷰 옵션 비교

## 준비

외부 공개가 가능한 작은 로컬 Git 저장소에서 검토할 변경을 준비한다. 먼저 설치 버전과 옵션의 지원 값을 확인한다.

```sh
codex --version
codex review --help
codex exec --help
git status --short
git diff HEAD --
```

## 같은 변경을 네 번 검토하기

1. `codex review --uncommitted`로 기준 리뷰를 실행한다. 설치된 도움말에서 이 옵션을 확인하고, 실습 중 diff를 고정한다.
2. 같은 리뷰를 세 번 더 실행하며 회차마다 `--effort`, `--verbosity`, `--reasoning-summary` 중 하나에만 도움말에서 확인한 값을 지정한다.
3. 응답 길이와 형식을 기록한 뒤, 각 지적이 diff에서 재현되는지 대조한다. 같은 문제를 문장만 달리 지적한 경우 한 건으로 센다.

| 회차 | 바꾼 설정 | 출력 기록 | 소스 대조 |
| --- | --- | --- | --- |
| 기준 | 기본값 | 길이, 요약 표시 | 확인된 지적의 파일과 위치 |
| 추론 수준 | `--effort` | 길이, 요약 표시 | 새로 확인된 지적 |
| 출력 상세도 | `--verbosity` | 길이, 항목별 상세도 | 유지되거나 달라진 지적 |
| 추론 요약 | `--reasoning-summary` | 요약 표시와 형태 | 유지되거나 달라진 지적 |

한 번의 실행에서는 관찰한 차이만 기록한다. 경향을 판단할 때는 회차를 반복하고 여러 실행에서 공통으로 나타나는 변화를 살핀다.

[[tech/devtools/codex-rust-release/README|학습 경로]] · [[tech/devtools/codex-rust-release/04-learning/02-deep-dive|심화 실습]]

## Sources

- [Codex Rust v0.180.0 릴리스 노트](https://github.com/openai/codex/releases/tag/rust-v0.180.0)
