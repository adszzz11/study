---
date: 2026-12-17
tags: [tech]
type: tech-tool-study
status: draft
---

# 시작하기 · 승인형 회의 예약

[[tech/ai/personal-agent-protocol/README|학습 경로]]

## 위임을 구조화한다

가짜 사용자 `user-01`이 `scheduler-01`에 위임한 초대 생성 권한을 표현한다. 시간 범위는 Asia/Seoul에서 2026-12-21 시작부터 2026-12-28 시작 직전까지다. 가용 시간 조회에는 별도의 `calendar.freebusy.read` 위임을 사용한다.

```json
{
  "task_id": "meeting-001",
  "principal_id": "user-01",
  "agent_id": "scheduler-01",
  "action": "calendar.invite.create",
  "resource": "calendar:team",
  "purpose": "weekly-team-meeting",
  "time_window": {
    "start_inclusive": "2026-12-21T00:00:00+09:00",
    "end_exclusive": "2026-12-28T00:00:00+09:00"
  },
  "recipients": ["member-a@example.test", "member-b@example.test"],
  "expires_at": "2026-12-21T12:00:00+09:00",
  "approval_required": true
}
```

`recipients`가 비어 있거나 `time_window`가 불완전하면 초대 생성 단계를 보류하고 사용자에게 누락된 값을 받는다. 초안의 시작·종료 시각은 위임된 범위 안에서 정한다.

## 조회부터 발송까지

1. 가짜 Calendar adapter에서 허용된 캘린더의 busy 구간만 가져온다.
2. 후보 시간을 고르고, 가짜 Mail adapter로 제목·본문의 초안을 조립한다. 이 단계에서는 발송 호출이 없어야 한다.
3. 사용자에게 대상 캘린더, 참석자, 시간, 제목, 본문을 표시한다. 승인 기록에는 표시한 값이 들어 있는 초안 버전과 승인자의 ID를 연결한다.
4. 현재 시각이 위임 만료 전인지, 위임이 유효한지, 최종 요청이 승인한 초안과 일치하는지 확인한다. Calendar adapter의 초대 생성 호출이 초대 발송까지 수행하도록 구성해 발송 경로를 하나로 유지한다.
5. 성공하면 `task_id`, 실제 action, 결과 상태, 이벤트 ID, 요청 상관관계 ID를 receipt에 저장한다.

| 바꿔 볼 입력 | 기대 결과 |
|---|---|
| 조회 결과에 일정 제목이 포함됨 | 후보 계산에는 busy 구간만 사용하고 초대 초안에는 제목을 복사하지 않는다. |
| 승인 후 참석자 또는 본문 변경 | 초대 생성 0회. 바뀐 초안으로 다시 승인을 받는다. |
| 승인 후 위임 만료 또는 취소 | 초대 생성 0회. 실행에는 유효한 위임이 필요하다. |
| 참석자 미입력 | 초대 생성 0회. 누락된 값을 채울 때까지 보류한다. |

다음 실습에서 초대 생성 직후 응답이 끊긴 경우를 처리한다. [[tech/ai/personal-agent-protocol/04-learning/02-deep-dive|심화 실습]]

## Sources

- 필수 필드와 배열·객체 구조 검증 — [JSON Schema Draft 2020-12](https://json-schema.org/draft/2020-12)
