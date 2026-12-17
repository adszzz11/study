---
date: 2026-12-17
tags: [tech]
type: tech-tool-study
status: draft
---

# Projects

[[tech/ai/personal-agent-protocol/README|학습 경로]]

| 프로젝트 | 구현 범위 | 완료 기준 |
|---|---|---|
| 승인형 일정 agent | 가용 시간 조회 → 후보 제시 → 승인 → 초대 생성 | 승인한 참석자·시간·본문만 사용한다. 생성 후 응답이 끊겨도 같은 작업의 이벤트는 한 건이고 receipt에서 이벤트 ID를 찾을 수 있다. |
| 개인 업무 조율 agent | 이메일 요청을 읽어 할 일 초안을 제안하고, 승인 뒤 업무 도구에 등록 | 메일 원문 열람 권한과 업무 도구에 공개 가능한 필드를 따로 평가한다. 승인된 제목·기한만 등록하고 업무 ID를 사용자 요청과 연결한다. |
| 두 agent 간 위임 실험 | 개인 agent가 일정 agent에 지정한 캘린더·기간의 가용 시간 조회를 재위임 | 상대 agent가 범위 밖 조회, 일정 생성, 만료된 위임을 거부한다. 양쪽이 완료·결과 미확인·실행 전 취소의 의미와 후속 동작을 같은 테스트로 확인한다. |

- 일정 agent는 [[tech/ai/personal-agent-protocol/04-learning/01-getting-started|시작하기]]의 fake adapter와 승인 기록에서 출발한다.
- 업무 조율 agent는 Mail 조회와 업무 도구 등록 사이에 공개 가능한 필드 목록을 적용한다. 같은 메일에서 생성한 초안의 중복 등록과 원문 복사 여부를 확인한다.
- 두 agent 실험은 [[tech/ai/personal-agent-protocol/04-learning/02-deep-dive|심화 실습]]의 상태 사례를 요청·응답 fixture로 만들고 동일한 입력으로 두 구현을 검사한다.

## Sources

- Agent 간 요청 및 결과 교환 — [A2A Protocol Specification](https://a2a-protocol.org/latest/specification/)
- 접근 권한의 범위 — [OAuth 2.0 (RFC 6749)](https://www.rfc-editor.org/rfc/rfc6749)
