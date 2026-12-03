---
date: 2026-12-04
tags: [tech]
type: tech-tool-study
status: draft
---

# 시작하기

## 두 client의 문서 질의응답

1. 같은 공개 또는 합성 문서로 두 client를 구성한다. A는 근거 인용의 완전성을, B는 지정된 JSON 응답 형식 준수를 우선한다.
2. 질문을 적응용과 held-out 평가용으로 나눈다. 적응용 질문으로 prompt를 작성한 뒤 평가용 질문과 채점 규칙을 고정한다.
3. 같은 모델과 생성 설정에서 아래 세 조건을 실행한다. 조건별로 동일한 문서 근거를 제공하고 입력·출력 token 상한을 같게 유지한다.
4. 각 client에서 정답률과 형식 준수율을 별도로 계산한다. A는 필요한 근거가 모두 인용된 답변의 비율도 기록한다. 사용 token을 함께 남긴다.

```text
local_only     = client별 로컬 prompt
shared_only    = 공통 질의응답 template
shared_local   = 공통 template + client별 인용 또는 JSON 규칙

client,question_id,condition,correct,format_ok,evidence_complete,input_tokens,output_tokens
```

Shared + local의 점수를 두 기준선과 각각 비교한다. 정답률이 올라도 인용 완전성이나 형식 준수율이 떨어지면 어떤 client 목표에서 손실이 생겼는지 기록한다. 조건별 자원 사용량 차이도 함께 확인한다.

다음 실습은 [[tech/ai/federated-llm-personalization/04-learning/02-deep-dive|Deep Dive]]에서 이어진다.

[[tech/ai/federated-llm-personalization/README|학습 경로로 돌아가기]]

## Sources

- Qiao 외 (2026), [Federated LLM Personalization: from Fine-Tuning to Non-Parametric Agent Adaptation](https://arxiv.org/abs/2612.03187).
