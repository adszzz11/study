---
date: 2026-12-12
tags: [tech]
type: tech-tool-study
status: draft
---

# Projects · 로컬 dependency 복구에 적용하기

[[tech/devtools/agent-sdk-probe-recovery/README|학습 경로]]

## Python 도구 bootstrap 회귀 테스트

임시 경로에 테스트용 SDK 패키지를 만들고 완료 표시를 제어한다. 설치 함수는 호출 인자를 기록하는 테스트 대역으로 바꿔 실제 재설치 없이 복구 결정을 확인한다.

| 사례 | 주입할 관측값 | 검증할 결과 |
|---|---|---|
| 완료 설치에서 probe 중단 | Windows 무출력 `1` 또는 POSIX `SIGTERM` | 기존 설치 보존, 삭제·rebuild 0회, 판정 보류 기록 |
| 완료 설치에서 실제 실패 | `ImportError`와 traceback | rebuild 호출 및 대상 경로 |
| 미완료 설치에서 timeout | `TimeoutExpired` | rebuild 호출 및 `venv --clear` 인자 |

완료 기준은 결과 상태와 부작용을 함께 검증하는 것이다. 중단 시 패키지 파일이 보존되고, 실패나 미완료 timeout에서는 복구 경로가 호출되는지 확인한다.

## 중단에 강한 로컬 dependency 복구

1. 설치 완료 상태와 probe 결과를 별도 입력으로 하는 결정표를 작성한다.
2. 완료 설치와 `undecided` 조합은 설치를 보존하고, 다음 실행에서 다시 검사하도록 설계한다.
3. `undecided` 발생과 rebuild 호출을 각각 기록한다. 완료 설치 중단 뒤 정상 import가 가능한 테스트 시나리오를 만들어, 첫 실행에서 판정 보류만 기록되고 다음 실행에서 import가 성공하는지 확인한다.

완료 기준은 중단 빈도와 rebuild 빈도를 별도로 집계할 수 있고, 설치 상태가 달라지면 같은 판정 보류에서도 조치가 달라짐을 테스트로 설명할 수 있는 것이다.

## Sources

- 완료 설치 보존과 미완료 설치 rebuild의 회귀 테스트 사례. https://github.com/anthropics/claude-plugins-official/commit/d510031e8c061891a81861044bc86e2f7111a2ef
