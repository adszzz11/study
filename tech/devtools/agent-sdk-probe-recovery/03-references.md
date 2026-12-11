---
date: 2026-12-12
tags: [tech]
type: tech-tool-study
status: draft
---

# References · 커밋과 구현 근거

[[tech/devtools/agent-sdk-probe-recovery/README|학습 경로]]

| 자료 | 읽을 부분 |
|---|---|
| 커밋 설명 및 diff | 세션 종료 시 플랫폼별 관측값과 rebuild가 설치 삭제로 시작하는 이유 |
| `ensure_agent_sdk.py` | `_target_dir()`, `_was_stopped()`, `_probe_sdk()` 및 `_install_context_metrics()` |
| `test_sdk_interrupted_install.py` | 완료 설치의 중단 보존, 미완료 설치의 timeout rebuild, 실제 import 실패의 rebuild, 플랫폼별 분류 경계 |
| Python `subprocess` 문서 | `CompletedProcess.returncode`, `stderr`, `TimeoutExpired`의 의미 |

구현에서 먼저 `returncode`와 `stderr`가 판정에 들어가는 지점을 찾는다. 이어 회귀 테스트의 `outcome`, `builds`, `sdk_probe_undecided` assertion을 함께 읽으면 관측 신호가 설치 조치로 연결되는 지점을 확인할 수 있다.

## Sources

- Anthropic 커밋 `d510031e8c06`. https://github.com/anthropics/claude-plugins-official/commit/d510031e8c061891a81861044bc86e2f7111a2ef
- 같은 SHA의 bootstrap 구현. https://github.com/anthropics/claude-plugins-official/blob/d510031e8c061891a81861044bc86e2f7111a2ef/plugins/security-guidance/hooks/ensure_agent_sdk.py
- 같은 SHA의 회귀 테스트. https://github.com/anthropics/claude-plugins-official/blob/d510031e8c061891a81861044bc86e2f7111a2ef/plugins/security-guidance/tests/test_sdk_interrupted_install.py
- Python `subprocess` 표준 라이브러리 문서. https://docs.python.org/3/library/subprocess.html
