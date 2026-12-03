---
date: 2026-12-04
tags: [tech]
type: tech-tool-study
status: draft
---

# Deep Dive

## Memory 검색과 생성 평가

- 로컬 기록만 검색하는 조건과 공유 사례도 검색하는 조건을 둔다. 로컬 기록과 공유 사례에 held-out 질문의 정답이 직접 포함되지 않도록 구성하고 같은 retrieval 및 context 예산을 적용한다.
- 질문별 관련 사례를 미리 표시하고, 상위 검색 결과에 관련 사례가 하나 이상 있었는지와 답변 정답 여부를 따로 기록한다. 관련 사례를 찾지 못한 경우와 찾았지만 답변에 잘못 적용한 경우를 구분한다.
- 접근 범위에 맞는 항목만 검색한다. 오래된 기록은 버전이나 유효기간을 기준으로 제외하고 충돌하는 사례는 client의 최신 정책으로 판정한다.

## Skill 호환성 및 효용 평가

같은 문서 검색·인용 정리 skill을 서로 다른 tool 구성을 가진 두 client에서 실행한다. 각 client가 허용한 tool과 입력 규약에 맞춰 연결한 뒤, 아래 단계별 결과와 분모를 기록한다.

| 단계 | 성공 조건 | 실패 기록 예시 |
|---|---|---|
| 로드 | skill과 요구사항을 읽고 해석 | 형식이나 버전 불일치 |
| 실행 | 필수 tool 호출과 결과 반환 완료 | 권한 부족, tool 미등록, 입력 형식 오류 |
| 작업 완료 | 결과가 client별 정답·형식 기준 충족 | 잘못된 문서 참조, 인용 누락 |

전체 시도 대비 각 단계의 성공률을 보고한다. 실행에 성공한 경우의 작업 품질도 기록해 실행 환경 문제와 절차 자체의 개선 효과를 살핀다.

## Fine-tuning으로 확장

- **Homogeneous** — 호환되는 공통 초기 모델에서 공유 update를 적용한 checkpoint와 로컬 추가 적응을 거친 checkpoint를 비교한다. 같은 초기 모델에서 local-only 학습한 조건을 둔다.
- **Heterogeneous** — 동일한 공통 입력에 대한 출력을 합의한 스키마로 표현한다. 각 client가 해석 가능한 출력을 학습 신호로 사용하고, 공통 입력이 어느 client의 작업을 덜 대표하는지 점검한다.
- 두 실험에서 같은 held-out 작업으로 client별 품질, 학습 시간, 전송량, 요청당 추론 비용을 비교한다. 공유 update나 출력에 로컬 정보가 남을 가능성, 접근 주체, 위협 모델, 검사 결과를 실험 기록에 포함한다.

[[tech/ai/federated-llm-personalization/README|학습 경로로 돌아가기]]

## Sources

- Qiao 외 (2026), [Federated LLM Personalization: from Fine-Tuning to Non-Parametric Agent Adaptation](https://arxiv.org/abs/2612.03187).
