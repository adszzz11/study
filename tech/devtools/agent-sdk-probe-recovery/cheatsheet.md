---
date: 2026-12-12
tags: [tech]
type: tech-tool-study
status: draft
---

# Cheatsheet · 중단 분류와 복구 결과

[[tech/devtools/agent-sdk-probe-recovery/README|학습 경로]]

| 환경 | 관측값 | 분류 |
|---|---|---|
| 모든 환경 | `TimeoutExpired` | `undecided`, 반환 코드 `None` |
| Windows | `0xC000013A` | 중단. Ctrl+C 종료 코드 |
| Windows | `1` + `None`, 빈 값 또는 공백뿐인 stderr | 중단 |
| Windows | `1` + 내용 있는 stderr, 또는 `0xC0000005` | 중단 분류 제외 |
| POSIX | `-1`, `-2`, `-9`, `-15` | 중단. 각각 `SIGHUP`, `SIGINT`, `SIGKILL`, `SIGTERM` |
| POSIX | `-11` 또는 `1` | 중단 분류 제외 |

| 테스트 상황 | 확인할 값 |
|---|---|
| 완료 설치 + 중단 | `NOOP_VENV`, `builds == []`, `sdk_probe_undecided == 1` |
| 완료 설치 + 확인된 import 실패 | rebuild |
| 미완료 설치 + timeout | rebuild 인자에 `-m venv --clear` 포함 |

- 설치 경로는 `state_dir/agent-sdk-libs`다.
- Windows의 무출력 `1`은 휴리스틱이다. 분류 함수는 stderr의 내용 유무만 검사한다.
- `sdk_probe_undecided=1`은 해당 probe에서 import 성공 여부를 확정하지 못했다는 뜻이다.

## Sources

- `_was_stopped()`와 플랫폼별 분류 테스트. https://github.com/anthropics/claude-plugins-official/commit/d510031e8c061891a81861044bc86e2f7111a2ef
- 복구 결과를 검증하는 테스트 파일. https://github.com/anthropics/claude-plugins-official/blob/d510031e8c061891a81861044bc86e2f7111a2ef/plugins/security-guidance/tests/test_sdk_interrupted_install.py
