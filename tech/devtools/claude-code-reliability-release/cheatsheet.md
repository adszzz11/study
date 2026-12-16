---
date: 2026-12-17
tags: [tech]
type: tech-tool-study
status: draft
---

# Cheatsheet

| 항목 | 요약 |
| --- | --- |
| 도구 | `anthropics/claude-code`의 Claude Code `v2.1.351` |
| 배포 식별 정보 | `Immutable release`, 커밋 `f137c10`, 표시된 asset 13개 |
| 공개 변경 범위 | 버그 수정과 신뢰성 개선. 세부 수정 항목과 내부 기술스택은 수집본에서 확인할 수 없다. |
| 적용 판단 | 동일한 작업을 반복해 기존 증상 재현율과 정상 작업 회귀를 비교한다. |

## 실행 기록 양식

```text
CLI 버전 / 설치 채널:
OS / 저장소 리비전 / 모델과 설정:
작업 / 입력 / 성공 기준:
실행 번호 / 첫 시도 결과:
기존 증상 또는 새 오류:
재시도 횟수 / 최종 완료 여부:
```

- 장애 재현율 = 기존 증상이 발생한 첫 시도 수 ÷ 전체 실행 횟수
- 정상 경로는 첫 시도 성공, 최종 완료, 오류 유형과 재시도를 비교한다.
- 미재현은 시험 조건과 함께 `0/N회`로 기록한다.

[[tech/devtools/claude-code-reliability-release/README|Claude Code v2.1.351 릴리스 분석]]

## Sources

- https://github.com/anthropics/claude-code/releases/tag/v2.1.351
