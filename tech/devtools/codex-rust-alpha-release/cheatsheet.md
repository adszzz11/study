---
date: 2026-12-15
tags: [tech]
type: tech-tool-study
status: draft
---

# Cheatsheet

| 확인할 것 | 값 또는 상태 |
|---|---|
| 저장소 / 태그 | `openai/codex` / `rust-v0.180.0-alpha.1` |
| 제목 / 축약 커밋 ID | `Release 0.180.0-alpha.1` / `ce30899` |
| 태그 기록 | `imac-oai`, `14 Dec 19:24` (연도와 시간대 미확인) |
| 변경 상세 | `Compare` 로딩 오류, 기준 태그와 diff 필요 |
| 배포물 | `Assets 2` 표시, 목록 로딩 오류 |

## 검증 체크리스트

- [ ] **소스** · 전체 커밋 ID를 확인하고 화면의 축약 ID와 대조한다.
- [ ] **변경** · 기준 태그를 기록하고 파일 목록 → 관련 diff → 테스트 순서로 검토한다.
- [ ] **배포** · 파일명, 유형, 플랫폼, checksum과 서명 제공 여부를 확인한다.
- [ ] **채택** · 기존 검증 버전과 같은 입력·설정·작업으로 실행 결과를 비교한다.

검증에 필요한 Git 명령과 입력은 [[tech/devtools/codex-rust-alpha-release/04-learning/02-deep-dive|Deep Dive]]에서 확인한다.

[[tech/devtools/codex-rust-alpha-release/README|릴리스 분석 홈]]

## Sources

- https://github.com/openai/codex/releases/tag/rust-v0.180.0-alpha.1
