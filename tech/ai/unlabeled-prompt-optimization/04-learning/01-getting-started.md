---
date: 2026-12-09
tags: [tech]
type: tech-tool-study
status: draft
---

# 시작하기

[[tech/ai/unlabeled-prompt-optimization/README|학습 경로로 돌아가기]]

## 1. 읽기 전용 mock 검색을 실행한다

가상의 문서를 조회하는 `lookup_doc(doc_id)`와 문서 제목 후보를 반환하는 `search_docs(query)`를 준비한다. 명확한 ID가 있는 요청, 필수 ID를 확정할 수 없는 요청, 여러 후보가 나오는 요청을 섞는다. 같은 prompt와 도구 설정으로 입력을 실행하고, 일부 입력은 수정 효과 검증용으로 따로 둔다.

```json
{
  "sample_id": "dev-03",
  "prompt_version": "v0",
  "input_type": "missing_doc_id",
  "input": "그 문서를 열어줘",
  "calls": [
    {"order": 1, "tool": "lookup_doc", "args": {"doc_id": ""}, "status": "missing_required_argument"}
  ],
  "final_response": "어느 문서인지 알려주세요."
}
```

최종 답변이 같은 두 실행을 골라 확인 질문 전에 호출이 있었는지 비교한다. Tool 호출이 없는 실행도 `calls: []`로 기록한다.

## 2. 수정 규칙을 기준으로 수작업으로 묶는다

| 관측된 패턴 | 피드백 초안 |
|---|---|
| 입력과 대화에서 필수 문서 ID를 확정할 수 없는데 조회부터 호출함 | 호출 전에 문서 ID를 확인하는 질문을 한다. |
| 검색 결과가 여러 개인데 사용자 의도를 확인하지 않고 첫 결과를 조회함 | 요청과 문맥으로 후보를 하나로 좁힐 수 없으면 어떤 문서인지 묻는다. |

각 묶음에서 대표 사례와 경계 사례를 함께 읽는다. 이전 대화에서 ID를 이미 확인한 경우에는 바로 조회해야 하므로, 첫 규칙의 적용 조건에 문맥에서 ID를 확정할 수 있는지 명시한다.

## 3. 수정 전후의 행동을 비교한다

피드백 하나를 prompt에 반영해 새 버전을 만들고, 보류한 입력을 기존 버전과 새 버전으로 각각 실행한다. ID가 불명확할 때 조회보다 확인 질문이 먼저 나오는지, ID가 명확한 정상 요청은 바로 처리하는지 함께 기록한다. 다음 단계에서는 [[tech/ai/unlabeled-prompt-optimization/04-learning/02-deep-dive|Deep Dive]]의 측정 항목으로 검증을 확장한다.

## Sources

- 논문 초록 <https://arxiv.org/abs/2612.06387>
