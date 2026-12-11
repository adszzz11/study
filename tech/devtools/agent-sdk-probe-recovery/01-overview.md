---
date: 2026-12-12
tags: [tech]
type: tech-tool-study
status: draft
---

# Overview · 설치 완료 상태와 probe 판정

[[tech/devtools/agent-sdk-probe-recovery/README|학습 경로]]

## What

Claude Code의 `security-guidance` hook은 `_target_dir(state_dir)`가 가리키는 `state_dir/agent-sdk-libs`의 Agent SDK를 Python subprocess에서 import해 점검한다. 변경은 그 subprocess가 중단된 경우를 `undecided`로 분류한다.

## Why

이전 `_probe_sdk()`는 `-9`와 timeout을 판정 보류로 처리했다. 커밋 설명에 따르면 Claude Code가 세션 종료 시 hook의 subprocess를 정리하면 Windows에서는 `1`, 그 외 환경에서는 signal에 따른 반환 코드가 관찰된다. Windows의 `1`은 Python의 실제 import 실패와 겹친다. 중단을 실패로 해석해 rebuild가 기존 설치를 삭제한 후 세션이 끝나면 SDK를 다시 쓰기 어려워진다.

## 특징

- `subprocess.run()`의 `capture_output=True`, timeout, `cwd=_spawn_cwd()`는 기존 방식 그대로다. 변경 후 `CompletedProcess`를 보관해 `returncode`와 `stderr`를 `_was_stopped()`에 넘긴다.
- Windows는 `0xC000013A` 또는 stderr가 비어 있는 `1`을 중단으로 본다. POSIX는 `-1`, `-2`, `-9`, `-15`를 중단으로 본다.
- `subprocess.TimeoutExpired`는 이전과 같이 `code=None`, `undecided=True`로 처리한다.

| 설치 상태 | probe 관측 | 테스트에서 확인하는 조치 |
|---|---|---|
| 완료 | 중단 | `NOOP_VENV`, rebuild 0회, `sdk_probe_undecided=1` |
| 완료 | 실제 import 실패 | rebuild |
| 미완료 | timeout | `venv --clear`를 사용해 rebuild |

`NOOP_VENV`는 기존 환경을 유지하는 조치다. 이때 `sdk_probe_undecided=1`이면 해당 probe가 import 성공을 확인하지 못했다는 뜻이다. 각 플랫폼의 입력값은 [[tech/devtools/agent-sdk-probe-recovery/cheatsheet|Cheatsheet]]에서 확인할 수 있다.

## Sources

- `_target_dir()`, `_was_stopped()`, `_probe_sdk()`의 변경과 회귀 테스트. https://github.com/anthropics/claude-plugins-official/commit/d510031e8c061891a81861044bc86e2f7111a2ef
