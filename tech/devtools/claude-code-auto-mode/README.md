---
date: 2026-12-25
tags: [tech]
type: tech-tool-study
status: draft
---

# Claude Code v2.1.358 — Windows Git Bash의 rm 명령 자동 안전성 검사 개선

> **한 줄 정의**: Claude Code v2.1.358은 Windows Git Bash에서 삭제 대상 경로가 직접 적혀 있지 않은 `rm` 명령도 auto mode가 검사할 수 있도록 개선한 릴리스다.

## Overview

빌드가 끝난 뒤 agent가 `cd out && rm -rf *`를 제안했다. `rm` 부분만 읽으면 어느 폴더를 정리할지 알기 어렵다. `cd out`이 성공해야 다음 명령이 실행되고, 그때 Bash가 `out` 안에서 `*`에 맞는 이름을 찾는다.

이전에는 이 형태에서 승인을 요청하거나 실행을 거부했다. v2.1.358부터는 auto mode가 해당 명령을 검사한다. **검사를 거쳐도 자동 승인이 보장되지는 않는다.**

## Learning Path

- [ ] [[tech/devtools/claude-code-auto-mode/01-overview|Overview]]에서 삭제 범위를 결정하는 요소 찾기
- [ ] [[tech/devtools/claude-code-auto-mode/02-ecosystem|Ecosystem]]에서 승인·검사·격리 방식 비교하기
- [ ] [[tech/devtools/claude-code-auto-mode/03-references|References]]에서 릴리스 원문과 해석 구분하기
- [ ] [[tech/devtools/claude-code-auto-mode/04-learning/01-getting-started|시작하기]]에서 삭제 없이 인자 확인하기
- [ ] [[tech/devtools/claude-code-auto-mode/04-learning/02-deep-dive|Deep Dive]]에서 작업 경로와 실패 조건 추적하기
- [ ] [[tech/devtools/claude-code-auto-mode/05-projects|Projects]]에서 빌드 정리 명령의 검토표 만들기
- [ ] [[tech/devtools/claude-code-auto-mode/cheatsheet|Cheatsheet]]로 실행 전 확인 사항 복습하기

## When To Use

- Windows Git Bash에서 빌드 산출물 정리 중 승인 요청이 발생한 이유를 조사할 때
- agent가 제안한 복합 명령이 어느 디렉터리에 영향을 주는지 검토할 때

## When Not To Use

- PowerShell이나 macOS·Linux에서 같은 변경이 적용됐는지 판단할 때
- 운영 데이터 삭제를 일괄 허용하거나 검사 정확도를 수치로 평가할 때

## Related Notes

- [[MOCs/Index]]
- [[MOCs/Devtools]]
- [[tech/devtools/claude-code-setup/README|Claude Code Setup]]

## Sources

- [Anthropic · Claude Code v2.1.358](https://github.com/anthropics/claude-code/releases/tag/v2.1.358)
