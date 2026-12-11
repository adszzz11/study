---
date: 2026-12-12
tags: [tech]
type: tech-tool-study
status: draft
---

# Ecosystem · SDK bootstrap 복구 정책 비교

[[tech/devtools/agent-sdk-probe-recovery/README|학습 경로]]

비교 단위는 Python SDK bootstrap이 로컬 설치를 점검하고 rebuild 여부를 결정하는 정책이다.

| 접근 | 판정 근거 | 장점과 비용 |
|---|---|---|
| 비정상 반환 시 즉시 rebuild | 반환 코드의 성공·실패 | 구현이 단순하고 확인된 오류에 즉시 대응한다. probe 중단도 기존 설치 삭제로 이어질 수 있다. |
| 변경 전 `_probe_sdk()` | `-9`와 timeout을 `undecided`로 분류 | 일부 중단에서 완료 설치를 보존한다. 무출력 Windows `1`과 POSIX `SIGTERM`은 분류 범위 밖이었다. |
| 변경 후 `_was_stopped()` | 플랫폼별 반환 코드와 Windows `stderr` | 이미 수집하는 데이터로 중단 분류 범위를 넓힌다. Windows의 `1` 판정은 출력 유무에 의존한다. |
| 명시적 취소 원인 전달 | 상위 프로세스의 cancellation 상태 | 취소와 import 실패를 직접 구분할 수 있다. hook 실행 계층에서 원인을 받아 복구 판단 시점까지 전달하는 설계가 필요하다. |

## 적용 기준

- 완료된 설치를 다시 쓸 수 있고 rebuild가 기존 설치를 삭제하는 구조라면, `undecided`를 별도 상태로 두어 삭제 여부를 결정할 수 있다.
- Windows에서 조용한 실패와 중단이 모두 `1`로 관찰되는 환경이라면, stderr 휴리스틱의 오분류 비용을 검토한다. 명시적 취소 전달은 이 경우 고려할 설계 대안이다.

## Sources

- 변경 전후 조건과 rebuild가 기존 설치를 삭제하는 배경. https://github.com/anthropics/claude-plugins-official/commit/d510031e8c061891a81861044bc86e2f7111a2ef
