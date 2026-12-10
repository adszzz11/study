---
date: 2026-12-11
tags: [tech]
type: tech-tool-study
status: draft
---

# 심화 학습

[[tech/devtools/agent-sdk-data-migration/README|학습 홈]]

## 기존 설치 정리 재현

임시 디렉터리로 신규 데이터 폴더와 기존 상태 디렉터리를 구성한다. 테스트처럼 bootstrap 결과, import 가능 여부, 빌드 중 여부를 fixture로 제어한 다음 세션 시작 시 정리의 결과를 비교한다.

| 변경할 조건 | 기대 결과 |
|---|---|
| `NOOP_VENV` 또는 `NOOP_TARGET`, import 판정 확정, 실제 경로가 서로 다름 | 경로와 소유권 검사 후 기존 설치 정리를 검토한다. |
| 신규 관리 설치의 디렉터리 `mtime`이 14일 초과, 기존 설치의 `mtime`이 신규 설치보다 이전, 인접 `security-guidance-*` 설치 완료, 신규 SDK import 성공 | 기존 위치의 build lock을 얻은 뒤 삭제 후보를 다시 확인하고 정리한다. |
| 14일이 지났어도 구버전에서 기존 SDK를 다시 설치해 더 최신이 됨 | 해당 기존 설치를 보존한다. |
| 인접 데이터 폴더 설치가 미완료이거나 신규 SDK import가 실패 또는 미정 | 기존 설치를 보존한다. |
| 기존 위치의 build lock이 사용 중 | 현재 쓰이는 이름의 기존 설치를 보존한다. |
| 이전 삭제가 중단되어 `old-sdk-venv` 또는 `old-sdk-libs`가 남음 | 기본 정리 진입 조건을 통과한 다음 세션에서 남은 경로의 삭제를 다시 시도한다. |

정리 코드는 사용자 소유의 실제 디렉터리인지 확인한다. 기존 위치에서 build lock을 확보하면 `agent-sdk-venv`나 `agent-sdk-libs`를 대응하는 `old-sdk-*` 이름으로 rename하고 이후 삭제한다. 설치 이름에서 먼저 치우면 삭제가 중단되어도 리뷰가 일부만 남은 설치를 선택하는 일을 막을 수 있다. Windows에서는 실행 중인 설치의 rename이 실패할 수 있다.

## Bootstrap subprocess의 작업 디렉터리 확인

`python -c`와 `python -m`의 import 경로는 작업 디렉터리의 영향을 받는다. `pip`가 실행하는 도구도 상위 경로에서 설정을 찾을 수 있으며, 코드 주석은 `rustup`의 `rust-toolchain` 탐색을 예로 든다.

| 환경 | `_spawn_cwd()` | 함께 관찰할 조건 |
|---|---|---|
| 일반 비Windows 세션 | `/` | 저장소 작업 경로와 분리된다. |
| 비Windows 루트 세션 | SDK 설치 폴더. 생성에 실패하면 플러그인 폴더 | `/.git`이 존재하거나 `CLAUDE_PROJECT_DIR` 또는 현재 위치가 `/`를 가리키면 해당한다. 이때 `pip`에 `RUSTUP_TOOLCHAIN=none`을 전달한다. |
| Windows | SDK 설치 폴더. 생성에 실패하면 플러그인 폴더 | 드라이브 루트 대신 플러그인이 관리하는 경로를 사용한다. |

`python -m venv` 호출에도 `RUSTUP_TOOLCHAIN=none`을 전달한다. `venv` 자체가 `pip`를 시작할 수 있기 때문이다. `test_sdk_build_folder.py`와 `test_sdk_old_install.py`에서 위 조건을 설정하는 fixture와 결과 assertion을 대응시킨다.

## Sources

- subprocess 및 정리 구현 — <https://github.com/anthropics/claude-plugins-official/blob/2ae02e543aee2bc526663eba5568e50f0fd2a70a/plugins/security-guidance/hooks/ensure_agent_sdk.py>
- 설치 디렉터리 테스트 — <https://github.com/anthropics/claude-plugins-official/blob/2ae02e543aee2bc526663eba5568e50f0fd2a70a/plugins/security-guidance/tests/test_sdk_build_folder.py>
- 기존 설치 정리 테스트 — <https://github.com/anthropics/claude-plugins-official/blob/2ae02e543aee2bc526663eba5568e50f0fd2a70a/plugins/security-guidance/tests/test_sdk_old_install.py>
