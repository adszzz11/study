---
date: 2026-12-11
tags: [tech]
type: tech-tool-study
status: draft
---

# 시작하기

[[tech/devtools/agent-sdk-data-migration/README|학습 홈]]

## 1. 경로 선택표 채우기

공식 marketplace 설치 예시는 `~/.claude/plugins/data/security-guidance-claude-plugins-official/`이다. 실습에서는 격리된 checkout과 임시 디렉터리를 사용한다. 아래 표의 경로는 `agent_sdk_dir()`가 반환할 **관리 설치 기준 경로**다. 실제 설치 필요 여부는 SDK import 확인 결과에 달려 있다.

| `SECURITY_WARNINGS_STATE_DIR` | `CLAUDE_PLUGIN_DATA` | 예상 기준 경로 |
|---|---|---|
| 미설정 | 임시 디렉터리의 절대 경로 | 해당 데이터 폴더 |
| 미설정 | 상대 경로 | `state_dir()` |
| 미설정 | 빈 값 | `state_dir()` |
| 임시 디렉터리의 절대 경로 | 절대 경로, 상대 경로, 빈 값 각각 | 지정한 상태 디렉터리 |

`state_dir()`는 사용자 지정 상태 경로, `CLAUDE_CONFIG_DIR/security`, `~/.claude/security/` 순으로 해석한다. 데이터 폴더가 유효하면 상태 디렉터리와 SDK 설치 디렉터리를 각각 기록한다.

## 2. 설치 없이 경로 테스트 확인하기

커밋 `2ae02e5`의 저장소 루트에서 pytest가 준비된 환경을 사용한다. 아래 명령은 경로 선택을 확인하는 테스트만 골라 실행한다.

```bash
python3 -m pytest -q plugins/security-guidance/tests/test_sdk_data_folder.py \
  -k 'data_folder_is_used_where_there_is_one or state_dir_without_a_usable_data_folder or named_state_dir_comes_first'
```

## 3. 실패 마커 위치 예측하기

- 표의 각 경우에 `agent-sdk-venv`와 실패 마커가 어느 기준 경로 아래에 놓이는지 적는다.
- 현재 Python에서 SDK가 import되는 경우를 추가해 경로 판정과 관리 설치 생략 여부를 따로 적는다.
- 부트스트랩 실패를 관찰했다면 실제 설치 폴더의 `agent-sdk-venv.failed`, `agent-sdk-venv.timeout`, `agent-sdk-venv.cooldown`을 확인한다. 재시도 조건은 [[tech/devtools/agent-sdk-data-migration/cheatsheet|Cheatsheet]]에서 대조한다.

## Sources

- 경로 해석 구현 — <https://github.com/anthropics/claude-plugins-official/blob/2ae02e543aee2bc526663eba5568e50f0fd2a70a/plugins/security-guidance/hooks/_base.py>
- 데이터 폴더 테스트 — <https://github.com/anthropics/claude-plugins-official/blob/2ae02e543aee2bc526663eba5568e50f0fd2a70a/plugins/security-guidance/tests/test_sdk_data_folder.py>
