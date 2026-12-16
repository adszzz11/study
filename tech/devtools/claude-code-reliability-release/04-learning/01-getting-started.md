---
date: 2026-12-17
tags: [tech]
type: tech-tool-study
status: draft
---

# 시작하기

## 릴리스 정보와 실행 버전 기록

1. 태그 `v2.1.351`, 짧은 커밋 ID `f137c10`, 표시된 asset 수 13을 각각 기록한다. 설치에 사용한 패키지나 채널은 시험 환경에서 확인해 별도 항목에 적는다.
2. 준비된 두 환경에서 실제 실행 버전과 저장소 리비전을 확인한다. 같은 저장소 리비전과 설정으로 비교를 준비한다.

```sh
claude --version
git rev-parse HEAD
```

## 첫 비교 준비

- **장애 작업** — 팀에서 이미 관찰한 실패 하나를 선택하고 동일한 오류로 집계할 메시지나 증상을 정한다.
- **정상 작업** — 평소 성공하는 대표 작업 하나를 선택하고 결과물이나 종료 상태로 완료 기준을 정한다.
- **고정 조건** — 같은 입력, 모델과 설정, 권한, 저장소 상태를 사용한다. 작업이 파일을 수정하면 다음 실행을 같은 초기 상태에서 시작한다.
- **반복 횟수** — 작업별로 두 버전의 실행 횟수를 같게 정한다. 각 실행의 첫 시도 결과와 재시도 횟수를 기록한다.

준비한 두 작업을 [[tech/devtools/claude-code-reliability-release/04-learning/02-deep-dive|심화 실습]]에서 반복한다.

[[tech/devtools/claude-code-reliability-release/README|Claude Code v2.1.351 릴리스 분석]]

## Sources

- https://github.com/anthropics/claude-code/releases/tag/v2.1.351
