---
date: 2026-12-12
tags: [tech]
type: tech-tool-study
status: draft
---

# 시작하기 · subprocess 종료 관찰

[[tech/devtools/agent-sdk-probe-recovery/README|학습 경로]]

Python 3로 부모 프로세스가 보는 `returncode`와 `stderr`를 비교한다. 예제는 현재 Python으로 자식 프로세스를 실행한다. Agent SDK 설치는 필요 없다.

```python
import os
import subprocess
import sys

cases = {
    "success": "pass",
    "import error": "raise ImportError('demo')",
    "silent exit": "import os; os._exit(1)",
}
if os.name == "posix":
    cases["SIGTERM"] = (
        "import os, signal; os.kill(os.getpid(), signal.SIGTERM)"
    )

for label, snippet in cases.items():
    done = subprocess.run(
        [sys.executable, "-c", snippet],
        capture_output=True,
        timeout=10,
    )
    print(label, done.returncode, repr(done.stderr))
```

| 입력 | 예상 반환 코드 | 예상 stderr |
|---|---:|---|
| 정상 종료 | 0 | `b""` |
| `ImportError` | 1 | traceback 포함 |
| 조용한 종료 | 1 | `b""` |
| POSIX의 `SIGTERM` | -15 | `b""` |

- [ ] 두 `1`에서 `stderr`가 어떻게 다른지 관찰한다.
- [ ] POSIX에서 Python이 signal 종료를 음수로 보고하는지 확인한다.
- [ ] Windows의 무출력 `1` 규칙에 조용한 실패도 들어갈 수 있는 이유를 설명한다.

다음 단계는 [[tech/devtools/agent-sdk-probe-recovery/04-learning/02-deep-dive|Deep Dive]]에서 분류 결과와 rebuild 동작을 각각 확인하는 것이다.

## Sources

- 회귀 테스트가 사용하는 Windows `os._exit(1)` 및 POSIX `SIGTERM` 재현 코드. https://github.com/anthropics/claude-plugins-official/commit/d510031e8c061891a81861044bc86e2f7111a2ef
- Python `CompletedProcess`와 signal 반환 코드 설명. https://docs.python.org/3/library/subprocess.html#subprocess.CompletedProcess
