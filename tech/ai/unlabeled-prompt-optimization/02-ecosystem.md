---
date: 2026-12-09
tags: [tech]
type: tech-tool-study
status: draft
---

# Ecosystem

[[tech/ai/unlabeled-prompt-optimization/README|학습 경로로 돌아가기]]

## 검토 접근 비교

| 접근 | 검토 신호와 단위 | 적합한 상황 | Trade-off |
|---|---|---|---|
| UPO | 실행 trace를 묶은 behavior pattern과 reviewer 피드백 | 반복 행동에 공통 수정 규칙을 적용할 수 있다. | 리뷰를 공유할 수 있고, 효과는 묶음의 품질과 예외 처리에 좌우된다. |
| Sample-level label 기반 meta-prompting | 입력별 label 또는 기대 행동 | 입력마다 달라지는 요구사항을 정밀하게 지정해야 한다. | 기대 행동과 사례의 대응이 명확하고, 입력 수와 복잡도에 따라 검토량이 커진다. |
| 최종 output review | 응답, 분류 결과, 생성물 | 결과만으로 정답과 요구 형식을 판단할 수 있다. | 검토 대상이 단순하고, 동일한 결과에 도달한 경로의 차이는 보기 어렵다. |
| Rule-based validation | Schema, 허용 tool 목록, 단계 조건 | 위반을 기계적으로 판정할 수 있다. | 반복 검사 결과가 일관되고, 맥락에 따라 달라지는 기대 행동에는 별도 기준이 필요하다. |

이 표는 검토 단위에 따른 개념 비교다. 제공된 초록에는 논문이 비교한 baseline의 이름이 제시되어 있지 않다.

## 함께 쓰는 예

문서 검색 agent에서 필수 인자의 누락은 schema 검사로 탐지한다. 여러 후보가 유효할 때 확인 질문을 생략하는 패턴은 trajectory로 검토하고, 사용자가 지정한 섹션이 실제 응답에 포함됐는지는 output review로 확인한다. 경계 사례마다 기대 행동이 다르면 sample-level 기록으로 조건을 구체화할 수 있다.

## Sources

- 논문 초록 <https://arxiv.org/abs/2612.06387>
