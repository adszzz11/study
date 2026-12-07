---
date: 2026-12-07
tags: [tech]
type: tech-tool-study
status: draft
---

# Ecosystem

같은 영상에 등장한 세 도구를 작업 흐름의 어느 부분이 화면에 드러났는지 기준으로 비교한다.

| 접근 | 영상에서 확인되는 요소 | Slack 봇 작업에 적용할 질문 |
| --- | --- | --- |
| Orca | Slack 요청, 봇 응답, 테스트 통과 표시 | 요청자가 어떤 실행의 테스트 결과를 확인하고 있는가? |
| CLI-Anything | Blender와 OBS Studio 화면, 큐브 추가 명령 | 실행 명령과 출력은 어느 요청에 속하고 결과를 어디에 반환하는가? |
| superpowers | 설계 및 계획 패널 | 계획에서 합의한 완료 조건과 검증 항목을 결과 메시지에서 어떻게 확인하는가? |

- Slack에서 **요청과 결과를 연결**하는 흐름은 Orca 시연을 참고한다.
- 작업을 **실행 가능한 명령으로 표현**하는 방식은 [[tech/ai/cli-anything/README|CLI-Anything]]을 참고한다.
- **실행 전 검증 항목을 구체화**하는 방식은 superpowers의 설계·계획 자료를 참고한다.

## Sources

- 시연 관찰은 제공된 영상 dossier에 근거한다. 영상 URL 제공 여부는 [[tech/devtools/slack-bot-task-workflow/03-references|References]]에 기록했다.
- 프로젝트의 사용 목적과 명령 구성. [CLI-Anything](https://github.com/HKUDS/CLI-Anything)
- 설계와 구현 계획 중심의 개발 워크플로 문서. [superpowers](https://github.com/obra/superpowers)
