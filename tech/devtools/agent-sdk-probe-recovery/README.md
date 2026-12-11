---
date: 2026-12-12
tags: [tech]
type: tech-tool-study
status: draft
---

# Agent SDK import probe 중단과 설치 복구 정책

> **한 줄 정의**: Claude Code `security-guidance`가 세션 종료 등으로 중단된 Agent SDK import probe를 `undecided`로 분류해 완료된 설치를 보존하는 변경이다.

## Overview

`security-guidance`는 Python subprocess에서 Agent SDK를 import해 `state_dir/agent-sdk-libs`의 설치 상태를 확인한다. 기존에는 timeout과 `-9`만 판정 보류로 처리했다. 세션 종료가 Windows의 무출력 `1`이나 POSIX의 `SIGTERM`으로 나타나면 import 실패처럼 rebuild에 진입할 수 있었다. Rebuild가 기존 설치를 삭제한 뒤 세션이 끝나면 다음 실행에서 쓸 설치가 남지 않을 수 있다.

변경 후에는 `_was_stopped()`가 플랫폼별 반환 코드와 Windows의 `stderr`를 해석한다. 완료 설치에서 중단이 감지되면 `NOOP_VENV`를 반환하고 rebuild를 호출하지 않는다. 이 경우 `sdk_probe_undecided=1`은 import 결과가 판정 보류였음을 기록한다.

## Learning Path

- [ ] [[tech/devtools/agent-sdk-probe-recovery/01-overview|Overview]]에서 설치 완료 상태와 probe 판정의 관계를 정리한다.
- [ ] [[tech/devtools/agent-sdk-probe-recovery/02-ecosystem|Ecosystem]]에서 네 가지 판정·복구 접근의 비용을 비교한다.
- [ ] [[tech/devtools/agent-sdk-probe-recovery/03-references|References]]에서 커밋, 구현, 회귀 테스트를 대조한다.
- [ ] [[tech/devtools/agent-sdk-probe-recovery/04-learning/01-getting-started|시작하기]]에서 Python subprocess의 반환 코드와 stderr를 관찰한다.
- [ ] [[tech/devtools/agent-sdk-probe-recovery/04-learning/02-deep-dive|Deep Dive]]에서 분류 경계와 rebuild 호출을 검증한다.
- [ ] [[tech/devtools/agent-sdk-probe-recovery/05-projects|Projects]]에서 bootstrap 회귀 테스트와 복구 결정표를 설계한다.
- [ ] [[tech/devtools/agent-sdk-probe-recovery/cheatsheet|Cheatsheet]]에서 판정 규칙과 테스트 기대값을 복습한다.

## When To Use

- 세션 수명에 묶인 hook이 재사용 가능한 로컬 SDK나 plugin dependency를 점검할 때.
- 설치 완료 상태를 별도로 식별할 수 있고, 중단된 점검 뒤 다음 실행에서 다시 검사할 수 있을 때.

## When Not To Use

- 실행을 계속하기 전에 현재 import 성공을 반드시 확인해야 할 때. `undecided`는 이 조건을 충족하지 않는다.
- 종료 원인에 따라 서로 다른 조치가 필요할 때. 특히 Windows의 무출력 `1`만으로는 취소와 조용한 실패를 구분하기 어렵다.

## Related Notes

- [[MOCs/Index]]
- [[MOCs/Devtools]]
- [[tech/devtools/claude-code-setup/README|Claude Code 설정]]

## Sources

- Anthropic 커밋 설명, 구현 diff, 회귀 테스트 diff. https://github.com/anthropics/claude-plugins-official/commit/d510031e8c061891a81861044bc86e2f7111a2ef
