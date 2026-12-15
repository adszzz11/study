---
date: 2026-12-16
tags: [tech]
type: tech-tool-study
status: draft
---

# Projects

[[tech/devtools/codex-rust-release-178/README|릴리스 분석 · 학습 경로]]

## Codex CLI 실행 리포터

- **구현** — `codex exec --json`에서 JSON 레코드를 순서대로 읽는다. tool call·hook prompt·subagent 활동은 시간순으로 보여주고 warning은 별도 집계한다. 최종 답변과 프로세스 종료 상태를 같은 실행 기록에 저장한다.
- **검증** — 일반 실행, 활성 Goal이 여러 turn을 거치는 실행, warning을 포함한 실행을 비교한다. 파서에 새로운 이벤트도 주입해 뒤따르는 레코드까지 읽는지 확인한다.
- **완료 기준** — Goal의 중간 turn에서 리포트가 닫히지 않고 후속 활동이 기록된다. warning을 별도로 집계하고 정상·실패 결과가 프로세스 종료 상태와 함께 남는다.

## app-server 대화 이력 뷰어

- **구현** — 목록에는 turn metadata로 활동을 표시한다. 사용자가 항목을 펼치면 이미지나 tool output을 조회한다. 같은 item과 revision의 상세를 캐시해 재개 후에도 재사용할 수 있는지 확인한다.
- **검증** — 같은 이력과 같은 항목 펼침 순서에서 초기 상세 포함 방식과 지연 조회 방식을 비교한다. 초기 응답 크기, 상세 조회 횟수, cache hit를 기록한다.
- **완료 기준** — 목록과 펼친 상세가 올바른 항목에 연결된다. 아직 펼치지 않은 항목에는 상세 조회가 발생하지 않고, revision이 바뀌면 최신 상세가 표시된다.

## exec server 동시성 검증 도구

- **구현** — 연결 하나에서 임시 파일과 stdin을 그대로 돌려주는 테스트 프로세스에 번호가 붙은 요청을 보낸다. 동시 진행 중인 요청 수, 파일 변경이 관찰된 순서, 프로세스별 stdin 수신 순서를 기록한다.
- **검증** — 기본 설정에서 32개보다 많은 요청을 제출한다. 동시에 처리된 수를 확인할 수 있도록 요청을 일정 시간 진행 상태에 두고, 파일 변경과 프로세스마다 순서 비교를 따로 실행한다.
- **완료 기준** — 연결당 기본 동시 처리 한도와 각 쓰기 범위의 순서 결과를 독립적으로 보고한다. 순서가 달라졌다면 요청 번호와 관찰 결과를 남긴다.

## Sources

- https://github.com/openai/codex/releases/tag/rust-v0.178.0
- https://github.com/openai/codex/pull/66906
- https://github.com/openai/codex/pull/66928
- https://github.com/openai/codex/pull/67260
- https://github.com/openai/codex/pull/66666
- https://github.com/openai/codex/pull/67159
- https://github.com/openai/codex/pull/67263

