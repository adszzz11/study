---
date: 2026-11-29
tags: [tech]
type: tech-tool-study
status: draft
---

# Fleetlayer 시작하기

## 목표와 전제

최소한의 두 node에서 세션을 찾고 메시지를 전달해 **연결의 가치**를 확인한다. 아래는 학습 절차 제안이며 설치·실행 완료 기록이 아니다.

- 공식 제품 사이트에서 현재 설치·인증 절차와 지원 OS/session manager를 먼저 확인한다.
- 설치 명령과 runtime 요구사항은 dossier에 없으므로 여기서는 제시하지 않는다.
- 테스트용 사용자·데이터로 시작하고 control plane 접근 경로와 node 인증을 정한다.
- 예시 구성: `laptop`의 작업 세션 `api`, 별도 머신의 발신 세션. Node는 Unix user별로도 분리할 수 있다.

## 1. 구성 배치

| 구성요소 | 먼저 결정할 것 |
|---|---|
| Control plane | 호스팅 위치, 인증, 접근 경로, 상태 backup |
| Node | 이름, 실행 Unix user, key, outbound 연결 |
| Session manager | 우선 herdr 기준으로 현재 지원 확인 |
| Agent | 현재 지원되는 Claude Code·Codex 등 선택 |

Node 측 inbound port가 필요 없다는 설명과 control plane이 접근 가능해야 한다는 조건을 구분한다.

## 2. Fleet와 세션 확인

설치를 마친 환경에서 dossier의 예시 명령을 확인한다. 버전별 옵션은 현재 공식 안내와 대조한다.

```sh
fleetlayer fleet
fleetlayer sessions
```

- [ ] 예상 node가 식별된다.
- [ ] 대상 세션의 실제 `tab@node` 주소가 보인다.
- [ ] 이름이 같거나 오래된 세션 때문에 대상이 혼동되지 않는다.

## 3. 메시지와 attach 확인

```sh
fleetlayer msg send --to api@laptop "the staging deploy is done"
fleetlayer attach api@laptop
```

- [ ] 수신자가 메시지와 발신자를 확인한다. CLI 성공 응답만으로 전달 보장을 단정하지 않는다.
- [ ] Attach의 관찰·조작 권한과 approval 동작을 확인한다.
- [ ] 대상 세션이 종료되면 어떤 응답을 받는지 기록한다.

## 4. Remote browser는 별도로 평가

Browser plugin·Playwright MCP와 caller policy를 구성한 후 테스트용 browser로 시도한다.

```sh
fleetlayer mcp browser@laptop
```

로그인된 browser를 공유하면 사용자의 계정 권한도 노출 범위에 들어간다. 허용 caller의 성공뿐 아니라 미허용 caller의 거부도 확인한다.

## 완료 기준

두 node·세션 주소·메시지 수신·접근 허용/거부를 기록하고, 남은 설정과 미확인 동작을 구분한다. 다음 단계는 [[tech/infra/fleetlayer-multi-machine-agents/04-learning/02-deep-dive|policy와 실패 경로 검토]]다.

## Related Notes

- [[tech/infra/fleetlayer-multi-machine-agents/README|Fleetlayer 학습 진입점]]

## Sources

- https://fleetlayer.ai/ — 제공 dossier가 분석한 제품 설명의 출처. 이 노트에서는 원문 재조회나 실행 검증을 수행하지 않았다.
- 사용자 제공 dossier — 기능, 아키텍처, 제약의 직접 근거. Show HN의 정확한 discussion URL은 제공되지 않았다.
