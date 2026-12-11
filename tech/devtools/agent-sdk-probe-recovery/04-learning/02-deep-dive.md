---
date: 2026-12-12
tags: [tech]
type: tech-tool-study
status: draft
---

# Deep Dive · 분류 경계와 복구 검증

[[tech/devtools/agent-sdk-probe-recovery/README|학습 경로]]

## 분류 함수의 입력 경계

커밋의 `test_what_counts_as_stopped`는 `os.name`을 바꿔 플랫폼별 분기만 직접 검증한다. 아래 표의 공백 입력은 `strip()`을 확인하기 위한 추가 실습이다.

| `os.name` | code | stderr | 중단 |
|---|---|---|---|
| `nt` | `1` | `None`, `b""`, `b" \n"` | 예 |
| `nt` | `1` | `b"Traceback"` | 아니요 |
| `nt` | `1` | `b"warning"` | 아니요 |
| `nt` | `0xC000013A` | 임의 | 예 |
| `nt` | `0xC0000005` | `b""` | 아니요 |
| `posix` | `-15`, `-9` | 임의 | 예 |
| `posix` | `-11`, `1` | 임의 | 아니요 |

Windows 분기는 traceback 문자열을 검색하는 대신 `(stderr or b"").strip()`이 비었는지 검사한다. 따라서 조용히 `1`로 끝난 실패는 중단으로 분류될 수 있고, stderr를 남기고 `1`로 끝난 중단은 이 조건에서 빠진다. POSIX의 음수 코드는 signal 종류를 나타내며 종료를 요청한 주체는 알려주지 않는다.

## 복구 동작 검증

원본 저장소에서 해당 SHA를 체크아웃한 뒤, `pytest`를 사용할 수 있는 Python 환경에서 저장소 루트를 기준으로 실행한다.

```sh
python -m pytest plugins/security-guidance/tests/test_sdk_interrupted_install.py -q
```

1. `test_stopped_import_check_keeps_a_complete_install`은 완료 표시가 있는 테스트 패키지의 import를 Windows의 무출력 `1` 또는 POSIX의 `SIGTERM`으로 끝낸다. `boot.main()[0] == boot.NOOP_VENV`, `builds == []`, `sdk_probe_undecided == 1`을 함께 확인한다.
2. `test_slow_import_check_of_an_unfinished_install_still_rebuilds`는 미완료 설치에서 probe timeout을 유도한다. 첫 rebuild 호출의 인자에 `-m venv --clear`가 들어가는지 확인한다.
3. `test_failing_import_still_rebuilds_a_complete_install`은 완료 설치에서 실제 import 실패가 rebuild로 이어지는 대조군이다.

두 운영체제의 실제 subprocess 종료를 확인하려면 각각의 환경에서 실행한다. `os.name`을 바꾸는 단위 테스트는 분류 규칙을 검증하고, 실제 subprocess 반환값은 실행 중인 OS에서 관찰한다.

## Sources

- 구현 diff와 추가된 두 회귀 테스트. https://github.com/anthropics/claude-plugins-official/commit/d510031e8c061891a81861044bc86e2f7111a2ef
- timeout 및 import 실패 대조군을 포함하는 테스트 파일. https://github.com/anthropics/claude-plugins-official/blob/d510031e8c061891a81861044bc86e2f7111a2ef/plugins/security-guidance/tests/test_sdk_interrupted_install.py
