---
date: 2026-12-16
tags: [tech]
type: tech-tool-study
status: draft
---

# References

[[tech/devtools/codex-rust-release-178/README|릴리스 분석 · 학습 경로]]

| 확인할 질문 | 원문에서 찾을 항목 |
|---|---|
| 기본 모델과 TUI 기능은 어디에 적용되나? | 릴리스의 **New Features**에서 eligible accounts, supported chats, Windows `/agents`를 확인한다. |
| 무엇이 보존되고 어떤 요청이 보류되나? | **Bug Fixes**에서 대화 권한·폴더 보존, queued prompt 보류, Cloud의 답변 복구와 전달 불확실 메시지 보류를 확인한다. |
| CLI 실행은 언제 끝나고 어떤 이벤트를 내보내나? | 릴리스에서 #66928의 Goal 후속 turn 대기와 #66906의 JSON 이벤트·warning 보고를 확인한다. #66960과 #67523은 저장 설정과 piped input 동작을 다룬다. |
| 이력 화면에서 상세 데이터를 언제 가져올 수 있나? | **Documentation**과 **Changelog**에서 `thread/items/read`, item revision, turn metadata를 찾는다. |
| 동시 처리와 순서 보장의 범위는 어디까지인가? | **Chores**에서 연결당 기본 한도와 파일 변경·프로세스별 stdin 쓰기 순서를 확인한다. |

릴리스 본문은 사용자에게 공개된 동작을 확인하는 출발점이다. 비교 페이지는 이전 태그와의 변경 범위를 추적할 때 사용한다. 실습과 프로젝트의 측정 항목은 이 노트에서 제안하는 검증 절차다.

## Sources

- https://github.com/openai/codex/releases/tag/rust-v0.178.0
- https://github.com/openai/codex/compare/rust-v0.177.0...rust-v0.178.0
- https://github.com/openai/codex/pull/66928
- https://github.com/openai/codex/pull/66906
- https://github.com/openai/codex/pull/66798
- https://github.com/openai/codex/pull/67260

