---
date: 2026-11-29
tags: [tech]
type: tech-tool-study
status: draft
---

# Fleetlayer Ecosystem

## 비교의 기준

제공 자료에는 직접 경쟁 제품의 기능 비교나 benchmark가 없다. 아래는 **대안적 운영 방식과 보완 구성요소**의 역할 비교이며 우열 평가가 아니다.

| 선택지·구성요소 | 주된 역할 | Fleetlayer와의 관계 | 선택 기준 |
|---|---|---|---|
| Claude Code 자체 기능 | 단일 agent 중심 작업 | 머신·계정 간 운영 계층을 추가 | 한 머신·한 계정이면 기본 기능으로 충분할 수 있음 |
| Vendor별 기본 기능 | vendor 내부 작업·결과물 관리 | 여러 vendor를 잇는 공통 계층 지향 | vendor를 넘는 연결이 필요한지 판단 |
| herdr / Rex / tmux | 세션·terminal 관리 | 하위 실행 계층 | 중앙 routing·policy와 실행 환경을 구분; 지원 수준 확인 필요 |
| Playwright MCP | Browser automation | 로그인된 browser를 원격 tool로 노출할 때 활용 | Browser 접근과 caller 권한을 함께 검토 |
| Executor | MCP servers와 서비스 sign-in | Tool 호출에 policy를 적용하는 구성요소 | 서비스별 tool 접근 통제 |
| Syncthing / Obsidian Sync / Obsidian LiveSync | 파일·노트 동기화 | 파일 이동·동기화 관점의 비교 대상 | 동기화만 필요한지 agent routing·권한 통제까지 필요한지 구분 |

마지막 행의 dossier는 “교체 가능한”에서 끊겼다. 특정 동기화 도구와의 공식 통합·교체 호환성은 확인되지 않았으므로 단정하지 않는다.

## 도입 판단 순서

1. 필요한 것이 세션 실행, 파일 동기화, browser automation, 중앙 policy 중 무엇인지 나눈다.
2. 기존 도구로 해결되는 부분과 머신·계정 경계를 넘는 부분을 구분한다.
3. 후자에서 반복되는 운영 비용이 self-hosting 비용보다 큰지 작은 실험으로 확인한다.
4. FSL-1.1-ALv2 조건과 breaking changes 수용 가능성을 검토한다.

Fleetlayer는 위 도구를 모두 대체하는 단일 제품으로 해석하지 않는다. 특히 파일 sync만으로 세션 messaging·approval·audit가 생기는 것은 아니다.

## Related Notes

- [[tech/infra/fleetlayer-multi-machine-agents/README|Fleetlayer 학습 진입점]]

## Sources

- https://fleetlayer.ai/ — 제공 dossier가 분석한 제품 설명의 출처. 이 노트에서는 원문 재조회나 실행 검증을 수행하지 않았다.
- 사용자 제공 dossier — 기능, 아키텍처, 제약의 직접 근거. Show HN의 정확한 discussion URL은 제공되지 않았다.
