---
date: 2026-12-04
tags: [tech]
type: tech-tool-study
status: draft
---

# Ecosystem

자료에서 확인되는 Skill 연동 대상은 Claude Code와 Codex다. 아래는 동일한 UI 요구를 구현할 때 선택할 수 있는 작업 방식이다.

| 접근 | 재사용 대상 | 적합한 상황 | 통합 작업 |
|---|---|---|---|
| Lucian 프롬프트 복사 | 실행 코드와 적용 지침 | 고른 요소를 AI 도구에 전달할 때 | 삽입 위치, 기존 컴포넌트, 데이터 연결 조건을 지정한다. |
| Lucian 단독 HTML | 브라우저에서 재현되는 요소 | 포팅 전후 동작을 비교할 때 | 프로젝트의 상태 관리와 스타일 규칙에 맞춘다. |
| Lucian Skill | 자연어 또는 번호로 참조하는 패턴 | 에이전트 세션에서 탐색과 적용을 이어갈 때 | 요소 번호, 적용 위치와 실제 변경을 검토한다. |
| 기존 Design System | 팀 컴포넌트와 테마 토큰 | 여러 화면에 공통 API와 동작을 적용할 때 | 기존 컴포넌트 조합으로 상호작용을 표현한다. |
| 텍스트 명세·직접 구현 | 요구사항과 상태 전이 명세 | 도메인 고유 규칙이 구현을 좌우할 때 | 키보드 동작과 오류 복구, 화면 상태를 직접 정의한다. |

가격 페이지에서 HTML로 `056`의 전환 동작을 확인한 뒤 기존 Button과 테마 토큰으로 옮길 수 있다. 할인 계산처럼 서비스 고유 규칙은 별도의 상태 명세로 전달한다.

[[tech/devtools/agent-ui-pattern-catalog-148b99aa/README|학습 경로]]

## Sources

- Lucian의 반출 방식과 Agent Skill 안내. https://lucianlabs.dev/uxui-prompt/
