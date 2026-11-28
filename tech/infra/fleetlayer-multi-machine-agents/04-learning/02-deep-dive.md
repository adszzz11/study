---
date: 2026-11-29
tags: [tech]
type: tech-tool-study
status: draft
---

# Fleetlayer Deep Dive

## 1. 연결 경로와 권한 경로

```text
Agent → Session manager → Node → Control plane → 대상 Node → Session / Tool
                              routing·policy·approval·audit
```

이 그림은 개념 흐름이다. 실제 모든 tool 호출이 control plane을 경유한다는 구현 보장은 아니다. 상세 enforcement 위치는 추가 확인해야 한다.

Session 주소는 전달 대상을 정한다. **주소를 안다는 사실이 사용 권한을 뜻하지 않도록** 메시지·session 시작·takeover·tool 호출의 규칙을 각각 검토한다.

## 2. 신뢰 경계 실험

아래 role 이름은 학습용 예시이며 제품의 고정 role 이름이나 설정 문법이 아니다.

| 주체 | 필요 권한 | 제한할 경로 | 확인할 결과 |
|---|---|---|---|
| mail-reader | 외부 email 읽기, 요약 전달 | infra secrets·admin tool | 메시지를 보내도 infra 권한은 얻지 못함 |
| infra-worker | 허용된 infra 작업 | 승인 없는 고권한 변경 | approval 또는 거부가 실제 적용됨 |
| browser-caller | 테스트 browser 접근 | 다른 계정·미허용 tool | caller별 허용 범위 차이 |

별도 Unix user마다 node·key·access rule을 둔다. Outside-data 표시가 붙는지와 수신 agent가 그것을 어떻게 다루는지를 분리해 확인한다. 표시만으로 prompt injection 방어를 검증했다고 기록하지 않는다.

## 3. 보안 기능의 검증 질문

- Token을 봉인하는 key는 누가 소유하며 유출 시 어떻게 회수하는가?
- Scrubbing은 어떤 출력 경로에 적용되고 변형된 secret을 놓치는가? 실제 secrets 대신 가짜 canary로 점검한다.
- Linux network policy의 enforcement 위치와 미허용 host 승인 경로는 무엇인가?
- Timed admin window 종료 후 무엇이 cleanup되며 실패가 어떻게 드러나는가?
- Audit 검증은 누가 수행하며 어떤 변조를 탐지하는가? Tamper-evident를 immutable로 부르지 않는다.

## 4. 장애와 lifecycle

| 상황 | 확인할 질문 |
|---|---|
| Control plane 중단 | 기존 세션과 새 메시지·tool 요청은 각각 어떻게 되는가? |
| Node 재접속 | 메시지가 누락·중복·재정렬되는가? |
| CI 대상 세션 종료 | fallback과 운영자 알림이 있는가? |
| 자동 node update | 호환성 확인·rollback·실행 중 작업 처리는 어떻게 되는가? |
| 상태 folder 이전 | key·인증·backup을 포함해 무엇을 옮겨야 하는가? |

Heartbeat와 health check가 있다는 설명만으로 고가용성이나 전달 보장을 추정하지 않는다.

## 5. 결과 기록

각 실험은 `버전 / OS / node·role / policy / 입력 / 기대 / 실제 / audit 근거 / 미확인`으로 남긴다. 실험 결과 없이 제품 설명을 보안 보장으로 승격하지 않는다.

## Related Notes

- [[tech/infra/fleetlayer-multi-machine-agents/README|Fleetlayer 학습 진입점]]

## Sources

- https://fleetlayer.ai/ — 제공 dossier가 분석한 제품 설명의 출처. 이 노트에서는 원문 재조회나 실행 검증을 수행하지 않았다.
- 사용자 제공 dossier — 기능, 아키텍처, 제약의 직접 근거. Show HN의 정확한 discussion URL은 제공되지 않았다.
