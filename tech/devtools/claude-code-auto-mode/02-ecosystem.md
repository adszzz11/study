---
date: 2026-12-25
tags: [tech]
type: tech-tool-study
status: draft
---

# Shell 명령을 검토하는 방법 비교

## 같은 정리 요청에 각 방식이 답하는 질문

`cd out && rm -rf *`로 빌드 산출물을 정리하려는 상황을 가정한다. 아래 방식은 함께 쓸 수 있다. 제품별 성능 비교 자료는 공개되지 않았다.

| 접근법 | 판단 기준 | 장점 | 한계 |
|---|---|---|---|
| Manual Approval | 사용자가 이 작업을 승인했는가? | 예외 상황을 직접 검토 | 반복 작업 중단 |
| Command Denylist | 금지한 명령이 포함됐는가? | 알려진 위험을 일괄 차단 | 정상적인 정리도 막을 수 있음 |
| Command Allowlist | 허용한 작업에 해당하는가? | 실행 범위를 좁히기 쉬움 | 복합 명령의 각 부분을 검토해야 함 |
| Static String Matching | 문자열에 특정 패턴이 있는가? | 단순 패턴을 빠르게 식별 | 같은 `*`가 가리키는 위치를 놓칠 수 있음 |
| Context-aware Inspection | 어느 경로에서 어떤 인자가 만들어지는가? | 앞선 `cd`의 영향을 고려 | 실행 시점의 파일 상태에 의존 |
| Sandbox Execution | 실행 환경에서 어디까지 쓸 수 있는가? | 접근 가능한 리소스 제한 | 공유한 쓰기 가능 폴더는 영향을 받을 수 있음 |

## v2.1.358의 위치

공개된 변화는 위 사례가 승인 요청 또는 거부에서 **auto mode 검사**로 넘어갔다는 점이다. 문맥을 고려하는 방식으로 이 사례를 설명할 수 있지만, Anthropic이 특정 분석 기법이나 Sandbox 구성을 채택했다고 단정할 근거는 없다.

## 판단 오류와 정보 부족

- **False Positive** — 재생성 가능한 빌드 출력만 지우는 작업을 위험하다고 잘못 분류하면 빌드가 중단된다.
- **False Negative** — 원본이 섞인 폴더를 안전하다고 잘못 분류하면 데이터가 사라질 수 있다.
- **Unresolved Target** — 시작 경로나 대상이 불명확해 아직 판단할 수 없는 상태다. 먼저 경로와 내용을 확인한다.

승인 요청 횟수만 세면 위험한 명령을 놓쳤는지 알 수 없다. 검토할 때는 예상 삭제 범위와 실제 판단 결과를 따로 기록한다.

[[tech/devtools/claude-code-auto-mode/README|학습 경로로 돌아가기]]

## Sources

- [Anthropic · Claude Code v2.1.358](https://github.com/anthropics/claude-code/releases/tag/v2.1.358)
- [GNU Bash · Filename Expansion](https://www.gnu.org/software/bash/manual/html_node/Filename-Expansion.html)
- [GNU Bash · Lists of Commands](https://www.gnu.org/software/bash/manual/html_node/Lists.html)
