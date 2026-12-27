---
date: 2026-12-28
tags: [tech]
type: tech-tool-study
status: draft
---

# 학습 목적에 맞는 AI 사용 방식과 검증 도구

[[tech/ai/developer-skills-2027/README|로드맵으로 돌아가기]]

## 위임 범위 비교

| 방식 | 잘 맞는 목표 | 사람이 먼저 할 일 | 전환 신호 |
|---|---|---|---|
| 독립 구현 | Rust 소유권, 핵심 알고리즘 학습 | 작은 입력을 손으로 추적 | 막힌 이유를 설명할 수 있으면 힌트 요청 |
| AI-assisted development | 낯선 API 탐색과 코드 리뷰 | 자신의 가설과 실패한 테스트 기록 | 제안의 근거를 확인할 수 없으면 문서와 최소 예제로 복귀 |
| 단일 Agent | 명세가 안정된 함수나 UI | 수정 범위와 합격 조건 고정 | 같은 오해가 반복되면 명세 재검토 |
| Agentic workflow | 반복적인 생성·검사 작업 | 단계별 입출력과 중단 조건 정의 | 검토 대기 시간이 늘면 동시 작업 수 축소 |

`rickcarlino`의 시스템 최적화와 `lt_snuffles`의 코드·콘텐츠 pipeline은 마지막 방식에 가깝다. 콘텐츠에는 출처와 사용 권한 확인이 추가된다. `BatchJob`이 제기한 저작권 우려는 기능 테스트만으로 해소되지 않는다.

## 검증 수단 비교

| 수단 | 가격 계산기에 적용한다면 | 남는 한계 |
|---|---|---|
| Custom Linter | 금액 모듈에서 float 변환을 탐지 | 정수 나눗셈 방향까지 보장하지 못함 |
| pre-commit hook | 커밋 전에 빠른 검사 실행 | 실행 시점만 정한다. 우회될 수 있어 CI에서도 재실행 |
| Automated Tests | 목표 97원과 98원의 경계 확인 | 작성자가 빠뜨린 경우가 남음 |
| Fuzz Testing | 다양한 입력에서 예외와 속성 위반 탐색 | 잘못된 기대값을 스스로 고치지 못함 |
| Formal Methods | 명세의 전제 아래 모든 허용 입력의 최소성 증명 | 실제 수수료 정책과 명세의 차이가 남음 |
| Human Review | ‘최소 청구액’의 의미와 표시 문구 검토 | 검토자의 맥락과 시간에 의존 |

`duttish`는 저장소 전용 Linter를 만들어 pre-commit에서 실행한다고 했다. 위의 float 규칙은 실습용 제안이다. 제공된 댓글에는 실제 규칙이 공개되지 않았다.

## 어디서 시작할까

- 일회성 시제품은 손으로 계산한 사례와 사용자 관찰부터 시작한다.
- 같은 결함이 반복되면 반례를 회귀 테스트로 만들고, 구문만으로 판별 가능한 규칙은 Linter로 옮긴다.
- 입력 조합이 많으면 속성을 먼저 정의하고 Fuzz Testing을 적용한다. 손실이 크고 명세가 안정적이면 증명할 속성과 모델 밖의 위험을 나눠 본다.

## Sources

- [Ask HN: What skills do you want to develop or improve in 2027?](https://news.ycombinator.com/item?id=51067587)
