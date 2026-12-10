---
date: 2026-12-11
tags: [tech]
type: tech-tool-study
status: draft
---

# References

[[tech/devtools/agent-sdk-data-migration/README|학습 홈]]

## 읽는 순서

1. **커밋 `2ae02e5`**에서 설치 경로 선택부터 리뷰 호출부까지 한 번에 추적한다. [커밋 diff](https://github.com/anthropics/claude-plugins-official/commit/2ae02e543aee2bc526663eba5568e50f0fd2a70a)
2. **플러그인 README**에서 버전 경계, 약 450 MB의 기존 설치, 실패 마커, 제공자별 CLI 선택을 확인한다. [README](https://github.com/anthropics/claude-plugins-official/blob/2ae02e543aee2bc526663eba5568e50f0fd2a70a/plugins/security-guidance/README.md)
3. **`_base.py`**에서 `agent_sdk_dir()`, 디렉터리 권한, 기본 로그 처리 방식을 읽는다. [경로와 권한](https://github.com/anthropics/claude-plugins-official/blob/2ae02e543aee2bc526663eba5568e50f0fd2a70a/plugins/security-guidance/hooks/_base.py)
4. **`ensure_agent_sdk.py`**에서 `_spawn_cwd()`, `_run_pip_install()`, `_remove_old_install()`을 읽는다. [부트스트랩 구현](https://github.com/anthropics/claude-plugins-official/blob/2ae02e543aee2bc526663eba5568e50f0fd2a70a/plugins/security-guidance/hooks/ensure_agent_sdk.py)
5. **`llm.py`**에서 `_call_claude_via_sdk()`와 `_agentic_review()`가 신규·기존 설치 중 무엇을 선택하는지 비교한다. [리뷰 구현](https://github.com/anthropics/claude-plugins-official/blob/2ae02e543aee2bc526663eba5568e50f0fd2a70a/plugins/security-guidance/hooks/llm.py)

## 테스트 읽기

- `test_bootstrap_spawn_cwd.py`와 `test_sdk_build_folder.py`에서 subprocess 작업 디렉터리, 루트 세션, 빌드 도구 설정 탐색을 추적한다. [cwd 테스트](https://github.com/anthropics/claude-plugins-official/blob/2ae02e543aee2bc526663eba5568e50f0fd2a70a/plugins/security-guidance/tests/test_bootstrap_spawn_cwd.py) · [빌드 디렉터리 테스트](https://github.com/anthropics/claude-plugins-official/blob/2ae02e543aee2bc526663eba5568e50f0fd2a70a/plugins/security-guidance/tests/test_sdk_build_folder.py)
- `test_sdk_data_folder.py`에서 경로 우선순위, SDK 필수 리뷰의 fallback, 디렉터리 및 로그 처리를 확인한다. [데이터 폴더 테스트](https://github.com/anthropics/claude-plugins-official/blob/2ae02e543aee2bc526663eba5568e50f0fd2a70a/plugins/security-guidance/tests/test_sdk_data_folder.py)
- `test_sdk_old_install.py`에서 build lock, 최신 기존 설치 보존, Windows rename 실패, 중단된 삭제의 재개를 확인한다. [기존 설치 테스트](https://github.com/anthropics/claude-plugins-official/blob/2ae02e543aee2bc526663eba5568e50f0fd2a70a/plugins/security-guidance/tests/test_sdk_old_install.py)

제공된 dossier 발췌는 변경 파일 목록까지 담고 있다. 이 노트의 테스트 범위는 원본 커밋 diff에서 확인했으며 실행 결과는 확인하지 않았다.

## Sources

- 원본 커밋 — <https://github.com/anthropics/claude-plugins-official/commit/2ae02e543aee2bc526663eba5568e50f0fd2a70a>
