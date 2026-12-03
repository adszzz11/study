---
date: 2026-12-04
tags: [tech]
type: tech-tool-study
status: draft
---

# Lucian UX/UI Prompt와 에이전트 기반 UI 패턴 재사용

> **한 줄 정의**: Lucian UX/UI Prompt는 직접 조작해 볼 수 있는 480개 UI 패턴을 실행 코드가 포함된 프롬프트, 단독 HTML, 코딩 에이전트용 Skill로 제공하는 카탈로그다.

## Overview

“요금제 토글을 넣어줘”라는 요청에 데모를 붙이면 개발자와 에이전트가 선택 상태, 가격 갱신, 키보드 조작을 같은 화면에서 확인할 수 있다. 개발자는 패턴과 적용 위치를 고르고, 에이전트는 예제 동작을 기존 컴포넌트와 데이터에 연결한다.

- 로그인, 커머스, 데이터 시각화, 에이전트 작업 화면에 걸친 UI 패턴을 검색하고 직접 조작할 수 있다.
- 실행 코드와 적용 지침을 프롬프트로 복사하거나, 라이트·다크 토큰을 담은 단독 HTML을 내려받을 수 있다.
- `.ux`·`.uNNN` 접두사로 스타일과 스크립트의 범위를 지정하고 `--ux-*`를 프로젝트 테마에 연결한다.
- Claude Code와 Codex의 `lucian-uxui` Skill에서 자연어 또는 요소 번호로 패턴을 참조할 수 있다.

## Learning Path

- [ ] [[tech/devtools/agent-ui-pattern-catalog-148b99aa/01-overview|Overview]]에서 사용자가 내려야 할 결정에 맞춰 패턴을 고른다.
- [ ] [[tech/devtools/agent-ui-pattern-catalog-148b99aa/02-ecosystem|Ecosystem]]에서 전달 및 구현 방식을 비교한다.
- [ ] [[tech/devtools/agent-ui-pattern-catalog-148b99aa/03-references|References]]에서 공식 안내와 확인 범위를 살핀다.
- [ ] [[tech/devtools/agent-ui-pattern-catalog-148b99aa/04-learning/01-getting-started|시작하기]]에서 두 FAQ 데모를 비교한다.
- [ ] [[tech/devtools/agent-ui-pattern-catalog-148b99aa/04-learning/02-deep-dive|Deep Dive]]에서 테마와 상태 전이를 검증한다.
- [ ] [[tech/devtools/agent-ui-pattern-catalog-148b99aa/05-projects|Projects]]에서 실제 화면을 조합한다.
- [ ] [[tech/devtools/agent-ui-pattern-catalog-148b99aa/cheatsheet|Cheatsheet]]로 에이전트 요청과 검수 항목을 점검한다.

## When To Use

- 팀과 구현 에이전트가 상호작용의 기준 동작을 빠르게 합의해야 할 때
- 비슷한 UI 후보를 직접 조작한 뒤 기존 Design System에 통합할 때
- 포팅 전후의 동작을 단독 HTML로 비교할 때

## When Not To Use

- 제품 고유의 상태 전이나 팀 컴포넌트 API를 중심으로 설계해야 할 때는 상태 명세와 Design System을 우선한다.
- 인증·승인처럼 서버가 최종 상태를 결정하는 기능은 서비스 연동과 검증을 별도로 설계한다.
- 도입 전에 라이선스, 접근성 기준, 프레임워크 지원 또는 성능을 확정해야 한다면 해당 근거를 먼저 확보한다.

## Related Notes

- [[MOCs/Index]]
- [[MOCs/Devtools]]
- [[tech/devtools/mobbin-mcp/README|Mobbin MCP]]

## Sources

- [Lucian UX/UI Prompt](https://lucianlabs.dev/uxui-prompt/)
