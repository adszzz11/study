---
date: 2026-12-11
tags: [tech]
type: tech-tool-study
status: draft
---

# Projects

[[tech/devtools/agent-sdk-data-migration/README|학습 홈]]

## 혼합 버전 업그레이드 검증

- **환경** — 동일한 테스트 머신에 신규 플러그인과 이전 Claude Code 또는 이전 플러그인을 준비한다. 일반 세션과 SDK 필수 세션을 각각 사용한다.
- **관찰** — 신규 SDK 준비 전후에 세션의 리뷰 방식, SDK import 위치, CLI 경로를 기록한다. 준비 전 일반 커밋은 `single-request review`, SDK 필수 환경은 기존 관리 설치를 사용하는지 확인한다.
- **완료 기준** — 준비 뒤 두 세션의 관리 설치 경로를 확인한다. 14일이 지난 상황은 임시 fixture로 재현하고 기존 설치 정리 후 구버전이 정상 `pip`로 SDK를 다시 설치하는지 확인한다.

## 플러그인 제거와 재설치 검증

- **환경** — 공식 marketplace 설치의 실제 데이터 폴더를 기록한다. SDK를 현재 Python에서 제공하는 환경과 관리 설치가 필요한 환경을 각각 준비한다.
- **관찰** — 업데이트 전후에 SDK 디렉터리와 생성·수정 시각을 비교한 뒤 uninstall 시 데이터 폴더가 제거되는지 확인한다. 재설치 후 첫 세션의 bootstrap 결과를 비교한다.
- **완료 기준** — 업데이트 간 SDK 재사용과 uninstall 시 데이터 폴더 제거를 확인한다. 재설치 시 자체 SDK가 있는 Python에서는 관리 설치를 생략하고, 필요한 환경에서는 새 관리 설치를 만든다.

## 부트스트랩 장애 복구 점검

- **환경** — 격리된 테스트 환경에서 일반 실패, timeout, 강제 종료를 각각 재현한다.
- **관찰** — 실제 설치 기준 폴더의 실패 마커, 다음 재시도 시각, 리뷰 방식을 기록한다. 원인을 고친 후 남은 실패 마커를 제거하고 다음 세션을 시작한다.
- **완료 기준** — SDK import 성공과 리뷰 경로 복구를 확인한다. 기록에 사용한 플러그인·Claude Code 버전, SDK 설치 위치, 리뷰 방식, CLI 경로를 남긴다.

## Sources

- 업데이트, 장애 복구, 리뷰 경로 설명 — <https://github.com/anthropics/claude-plugins-official/blob/2ae02e543aee2bc526663eba5568e50f0fd2a70a/plugins/security-guidance/README.md>
- 설치 및 기존 경로 정리 변경 — <https://github.com/anthropics/claude-plugins-official/commit/2ae02e543aee2bc526663eba5568e50f0fd2a70a>
