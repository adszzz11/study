---
date: 2026-12-23
tags: [tech]
type: tech-tool-study
status: draft
---

# Cheatsheet

## 실행 전

- [ ] 기준 버전과 후보 버전 `v2.1.356` 기록. 후보 릴리스 커밋 표시값은 `7403d88`.
- [ ] 저장소 리비전, 작업 트리, 설정, 모델, 입력, 초기 대화 조건 확인.
- [ ] 실패 재현 사례와 정상 대조 사례별 성공 기준, 제한 시간, 반복 횟수 정의.

## 실행 기록 양식

```text
case:
run_id:
claude_version:
repository_revision:
initial_tree_state:
success_criterion:
outcome:
representative_error:
changed_files_or_diff_summary:
exclusion_reason_if_any:
```

## 결과 판정

| 관찰 | 기록 표현 |
| --- | --- |
| 간헐 오류가 이번에 나타나지 않음 | 해당 실행에서 미재현 |
| 유효 실행 중 실패 관찰 | 버전별 실패 횟수 / 유효 실행 횟수와 대표 오류 |
| 정상 작업에서 새 오류 발생 | 회귀 후보. 재실행 결과와 결과물 차이를 확인 |
| 실행 조건 불일치 | 제외 사유와 별도 집계 여부를 기록 |

[[tech/devtools/claude-code-patch-release/README|Claude Code v2.1.356 릴리스 분석]]

## Sources

- GitHub Releases 공식 릴리스 노트 <https://github.com/anthropics/claude-code/releases/tag/v2.1.356>
