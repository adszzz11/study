---
date: 2026-12-09
tags: [tech]
type: tech-tool-study
status: draft
---

# 시작하기

## 1. 샘플 프로젝트 준비

| Task | Release | 실습에 입력할 정보 |
|---|---|---|
| 포털 투표 수 불일치 | 현재 `Active` Release | 높은 우선순위, 고객 제보를 흉내 낸 Signal, 완료 기준 |
| 요청 팔로우 | 다음 `Upcoming` Release | 기능 요구사항, 담당자, 완료 기준 |
| 피드백 검색 | 미배정 | 개선 아이디어, 검토할 질문 |

제품 소개에 나온 MCP 주소는 `https://getfrostbyte.dev/mcp`다. Claude Code 또는 Codex에서 현재 제품 안내에 따라 연결하고, 샘플 프로젝트의 Task와 Release를 읽을 수 있는지 확인한다. 연결에 필요한 클라이언트별 설치 방법과 인증 절차는 해당 안내에서 확인한다.

## 2. Release를 바꿔 작업 선택 비교

빈 에이전트 세션에서 현재 Release와 후보를 읽고, 코드를 수정하기 전에 선택한 Task와 우선순위·Signal·릴리스 근거를 답하게 한다. 첫 응답을 기록한 뒤 버그의 Release 배정만 바꾸고, 같은 요청을 새로운 세션에서 반복한다. 선택과 이유가 어떻게 달라졌는지 비교한다.

## 3. Task로 계획 인수인계

계획용 세션에서 Task에 다음 내용을 남긴다. 구현용 세션에는 Task ID를 주고 작업 범위와 완료 조건을 먼저 요약하게 한다.

```text
목표
  포털 목록과 상세 화면의 투표 수를 일치시킨다.
완료 기준
  같은 요청의 투표 수가 목록과 상세 화면에서 동일하다.
  투표 추가와 취소 뒤 두 화면의 표시를 확인한다.
근거
  연결된 Signal과 현재 Release를 확인한다.
```

구현용 세션은 시작할 때 Task 상태를 갱신하고, 작업 후에는 구현 요약, 실행한 테스트와 결과, 남은 사항을 기록한다. 이후 다른 새 세션에 Task ID만 전달해 작업 이유, 검증 결과, 다음 조치를 설명할 수 있는지 확인한다.

[[tech/devtools/frostbyte-agent-project-tracker/README|학습 경로]]

## Sources

- [Frostbyte – Project tracker for coding agents](https://getfrostbyte.dev/?via=hn)
