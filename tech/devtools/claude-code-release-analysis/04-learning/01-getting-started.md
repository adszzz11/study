---
date: 2026-12-11
tags: [tech]
type: tech-tool-study
status: draft
---

# 시작하기

## 준비

- 작은 연습 저장소를 사용한다. Workflow의 단계별 출력과 실행 전후 파일 차이를 쉽게 확인할 수 있도록 작업 범위를 정한다.
- 터미널에서 설치 버전과 설정 진단 결과를 확인한다. 이 노트의 관찰 기준은 v2.1.345다.

```bash
claude --version
claude doctor
git status --short
```

## 실습 1. Workflow 중단과 재개

1. Claude Code에서 두 subagent가 서로 다른 폴더를 읽고 각자 요약하는 작은 workflow를 요청한다. 두 결과는 별도 단계로 확인할 수 있게 요청한다.
2. 한 agent가 완료되고 다른 agent가 진행 중일 때 workflow를 중단한다. 완료 agent와 중단된 agent의 이름·상태를 기록한다.
3. `/workflows`에서 해당 workflow를 선택하고 `p`를 누른다.
4. 완료 agent에 새 실행이 생기지 않고 남은 작업이 진행되는지 확인한다. 두 agent가 모두 끝났다면 읽을 범위를 조정해 다시 시도한다.
5. 파일 쓰기를 추가한 실습이라면 중단 전후에 `git status --short`와 `git diff`를 비교한다. 미추적 파일은 별도로 내용을 확인한다. 실패 단계가 남긴 출력의 처리 방식은 환경별 관찰 결과로 기록한다.

## 실습 2. MCP 설정 수정 후 재연결

1. 테스트 MCP 서버의 주소를 연습 프로필에서만 틀리게 설정해 연결 실패를 확인한다.
2. 주소를 복원한 시각을 남기고 해당 MCP 도구를 다시 사용해 본다.
3. 연결이 재시도된 시각과 간단한 읽기 호출 결과를 기록한다. 절전 복귀도 확인하려면 같은 로컬 서버로 별도 실행을 남긴다.

## 다음 실습

[[tech/devtools/claude-code-release-analysis/04-learning/02-deep-dive|심화 실습]]에서 승인 출처, 요청 모델, runner 상태를 확인한다.

[[tech/devtools/claude-code-release-analysis/README|Claude Code v2.1.345 릴리스 분석]]

## Sources

- [Claude Code v2.1.345 릴리스 노트](https://github.com/anthropics/claude-code/releases/tag/v2.1.345)
