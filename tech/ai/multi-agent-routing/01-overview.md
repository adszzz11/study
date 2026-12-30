---
date: 2026-12-31
tags: [tech]
type: tech-tool-study
status: draft
---

# Multi-Agent Routing의 역할과 병목

## What

Router는 사용자 요청과 Agent Registry를 받아 실행할 Agent ID를 결정한다. 선택이 맞아도 해당 Agent가 분석에 실패할 수 있다. 따라서 Routing Accuracy와 최종 작업 성공률은 따로 기록한다.

## Why

전체 Agent를 Prompt 또는 Function Calling 인터페이스에 나열하면 설명과 호출 Schema가 매번 입력에 들어간다.

| 병목 | 관찰할 현상 |
|---|---|
| Context Length | 설명이 길어질수록 한 요청에 담을 수 있는 Agent 수가 줄어든다. |
| Attention Degradation | 입력이 모두 들어가도 유사한 설명 사이에서 결정적 조건을 놓칠 수 있다. |
| Latency | 긴 입력을 처리하는 동안 선택 결과가 늦어진다. |
| Cost | 같은 Registry 정보를 반복해서 보내면 입력 토큰 비용이 쌓인다. |

예를 들어 ‘청구 내역 조회’와 ‘비용 증가 원인 분석’의 설명이 모두 비용이라는 단어를 포함한다. 설명 길이만 줄이다가 **조회와 원인 규명**의 차이를 지우면 입력은 짧아져도 선택은 어려워질 수 있다.

## 특징과 데이터 흐름

| 단계 | 일반적인 구현 예 | 성공 조건 |
|---|---|---|
| 1. Semantic Search | 설명 Embedding을 미리 색인하고 요청 벡터와 비교해 K개를 반환 | 정답이 Top-K에 포함된다. |
| 2. Cross-encoder Reranker | 요청과 설명을 쌍으로 넣어 각각 채점하고 상위 M개를 남긴다. | 유사한 후보 사이에서 정답이 Top-M에 남는다. |
| 3. LLM Selection | 남은 후보의 역할과 사용자 의도를 함께 읽고 ID를 고른다. | 선택한 ID가 허용된 정답과 일치한다. |

검색에서 탈락한 Agent는 이후 단계의 입력에 없다. 재검색 경로가 없다면 마지막 모델을 바꿔도 이 손실은 그대로다. 반대로 모든 후보를 Cross-encoder로 채점하면 요청마다 N쌍을 평가해야 한다. 검색을 먼저 수행하면 평가 범위를 K쌍으로 제한할 수 있다.

## Training-free의 운영 의미

연구진은 세 단계 모두 기성 모델을 사용했다. 별도 학습 없이도 Registry 설명이 바뀌면 색인을 갱신하고, 기존 요청의 경로가 바뀌는지 회귀 테스트하는 편이 좋다. 이는 운영 설계 제안이다.

다음으로 [[tech/ai/multi-agent-routing/02-ecosystem|구성별 비교]]에서 어떤 단계의 비용을 감수할지 살펴본다.

## Sources

- [Zhang, Nguyen, Bhargava (2026) · arXiv 초록](https://arxiv.org/abs/2612.45484)
