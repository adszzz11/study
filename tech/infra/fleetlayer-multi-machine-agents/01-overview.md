---
date: 2026-11-29
tags: [tech]
type: tech-tool-study
status: draft
---

# Fleetlayer Overview

## What / Why

Fleetlayer는 agent를 교체하는 추론 framework보다 **분산 agent 세션을 연결하는 infrastructure**에 가깝다. 자료가 제시하는 문제는 다음과 같다.

| 문제 | 운영상의 불편 | Fleetlayer의 접근 |
|---|---|---|
| 세션 단절 | 서버 agent가 노트북 세션에 질문·완료를 알리지 못함 | 주소 기반 messaging과 webhook routing |
| 리소스 위치 제약 | 서버에서 Mac browser·Downloads·Screenshots 접근이 어려움 | 원격 tool·파일 공유 |
| 계정 분절 | 계정별 artifact 접근과 재로그인, usage 확인 | 공통 Pages와 계정 운영 기능 |
| 신뢰 경계 부재 | 외부 입력을 읽는 agent와 infra agent가 권한을 공유 | Unix user·role·policy·approval 분리 |

## 구성요소

| 계층 | 역할 | 구성요소 |
|---|---|---|
| Agent | 추론과 실제 작업 | Claude Code, Codex, Gemini 및 추가 CLI agent |
| Session manager | terminal·세션 실행 환경 | herdr 중심 |
| Node | 머신 또는 Unix user 단위 연결·메시지·plugin 실행 | Fleetlayer node |
| Control plane | 머신·세션·메시지·webhook·access rule 관리 | Fleetlayer service |
| 확장 | 계정·파일·pages·tools | 선택형 plugins, Executor, Playwright MCP |

Node는 control plane으로 outbound connection 하나를 유지한다는 설명이다. NAT 뒤 node의 inbound port 개방을 피할 수 있지만, control plane의 외부 접근 경로와 인증까지 불필요해지는 것은 아니다.

기존 app과 terminal을 유지하며 herdr에 부착하는 구조다. 자료의 아키텍처 설명은 “herdr today, others to come”이지만 feature 목록에는 herdr·Rex·tmux가 등장한다. **herdr 외 manager의 지원 수준과 제약은 확정할 수 없다.**

## 세션과 리소스의 주소화

세션은 `api@laptop` 같은 `tab@node` 주소로 다룬다. 주소는 메시지, terminal 관찰·조작, session 시작·재개·handoff의 기준이다.

```sh
fleetlayer fleet
fleetlayer sessions
fleetlayer msg send --to api@laptop "the staging deploy is done"
fleetlayer attach api@laptop
fleetlayer mcp browser@laptop
```

위 명령은 dossier에 나온 예시이며, 실제 설치 버전에서 실행을 검증하지 않았다. `api@laptop`과 `browser@laptop`은 환경에 맞게 바꿔야 한다.

CI 실패를 branch 작성 세션으로 보내는 webhook routing은 기존 문맥을 재사용한다. branch-session 매핑 방식, 종료된 세션의 fallback, 전달 보장은 미확인이다.

## 주요 기능과 해석 범위

- **Remote tools:** 로그인된 Chrome을 Playwright MCP로 공유하고 remote command·shared folders·file sync·browser cookies의 원격 CLI 활용을 지원한다는 설명이다. Browser의 사용자 권한도 접근 자원이므로 caller policy와 함께 검토한다.
- **외부 입력 격리:** email/web agent를 별도 Unix user와 node·key·access rule로 분리한다. 외부 입력 agent의 메시지를 outside data로 표시하고 tool·session takeover를 제한한다. 표시는 prompt injection 해결의 증명이 아니다.
- **계정·Pages:** Claude usage를 각 세션에 노출하고 장기 token을 머신별로 전달한다. Pages/Apps는 plain folder 결과물을 하나의 sign-in 뒤에서 hosting한다. Usage 표시가 자동 account failover를 보장하지는 않는다.
- **이동과 교체:** 구성요소별 상태 folder와 open protocol을 사용한다는 설명이다. 로컬에서 시작해 서버로 일부를 옮길 수 있으나 인증·backup·호환성 관리는 사용자의 책임이다.

## 보안·운영 경계

| 기능 | 제품 설명 | 확인할 한계 |
|---|---|---|
| Token 전달 | 대상 머신 key로 봉인, control plane에 저장하지 않음 | key 생성·회수·복구·폐기 |
| 역할별 secrets | 허용 role에만 1Password 항목 제공 | 세부 권한·예외 처리 |
| 출력 scrubbing | 머신 밖으로 나가는 secrets 제거 | 변형·인코딩된 값 탐지 범위 |
| Network policy | role별 host 허용 및 새 host 승인 | Linux 한정, enforcement 미확인 |
| Timed admin window | 일정 시간 admin role 활성화 후 cleanup | cleanup 범위와 실패 시 동작 |
| Audit | 누가 무엇을 언제 했는지 기록, tamper-evident | 저장·보존·검증 방식 |

Tamper-evident는 변조 흔적 확인 가능성을 뜻하며 삭제·변경 불가능성을 뜻하지 않는다. Unix user 분리는 container나 VM 수준의 격리로 확대 해석하지 않는다. Signed release, 자동 node update, heartbeat, health check가 제시되지만 가용성 수치나 규모 한계는 없다.

## Related Notes

- [[tech/infra/fleetlayer-multi-machine-agents/README|Fleetlayer 학습 진입점]]

## Sources

- https://fleetlayer.ai/ — 제공 dossier가 분석한 제품 설명의 출처. 이 노트에서는 원문 재조회나 실행 검증을 수행하지 않았다.
- 사용자 제공 dossier — 기능, 아키텍처, 제약의 직접 근거. Show HN의 정확한 discussion URL은 제공되지 않았다.
