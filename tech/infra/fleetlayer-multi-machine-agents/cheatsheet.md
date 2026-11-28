---
date: 2026-11-29
tags: [tech]
type: tech-tool-study
status: draft
---

# Fleetlayer Cheatsheet

## 주소와 명령

`tab@node`는 세션의 운영 주소다. 아래는 dossier의 예시로 실제 버전의 CLI와 대조해야 한다.

| 목적 | 명령 |
|---|---|
| Fleet 확인 | `fleetlayer fleet` |
| 세션 확인 | `fleetlayer sessions` |
| 메시지 전달 | `fleetlayer msg send --to api@laptop "the staging deploy is done"` |
| 세션 attach | `fleetlayer attach api@laptop` |
| Remote browser MCP | `fleetlayer mcp browser@laptop` |

`api@laptop`과 `browser@laptop`은 예시 주소다. 설치·policy 설정 명령은 자료에 없어 생략했다.

## 운영 체크

- [ ] 대상 node·Unix user·세션 주소를 확인한다.
- [ ] 메시지, session 시작·takeover, tool 사용 권한을 따로 확인한다.
- [ ] 로그인된 browser와 cookies를 권한 자원으로 다룬다.
- [ ] 외부 입력 agent의 user·key·secrets를 분리한다.
- [ ] Approval 대기와 audit 결과를 확인한다.
- [ ] 상태 folder backup과 update compatibility를 관리한다.

## 과대 해석 방지

| 설명 | 보장하지 않는 것 |
|---|---|
| Node의 outbound connection | Control plane 인증·접근 설정 불필요 |
| Outside-data 표시 | Prompt injection 해결 |
| Unix user 분리 | Container·VM 수준 격리 |
| Tamper-evident audit | 삭제·변경 불가능 |
| Usage 표시 | 자동 account failover |
| Heartbeat·health check | 특정 가용성·규모 수치 |
| FSL-1.1-ALv2 source-available | 일반적인 permissive open-source와 동일한 조건 |

지원이 불분명한 session manager, Linux 한정 network policy, key lifecycle과 전달 보장은 [[tech/infra/fleetlayer-multi-machine-agents/03-references|후속 확인 질문]]에서 추적한다.

## Related Notes

- [[tech/infra/fleetlayer-multi-machine-agents/README|Fleetlayer 학습 진입점]]

## Sources

- https://fleetlayer.ai/ — 제공 dossier가 분석한 제품 설명의 출처. 이 노트에서는 원문 재조회나 실행 검증을 수행하지 않았다.
- 사용자 제공 dossier — 기능, 아키텍처, 제약의 직접 근거. Show HN의 정확한 discussion URL은 제공되지 않았다.
