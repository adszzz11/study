---
date: 2026-12-09
tags: [tech]
type: tech-tool-study
status: draft
---

# UPO Overview

[[tech/ai/unlabeled-prompt-optimization/README|학습 경로로 돌아가기]]

## What

Execution trajectory는 한 sample을 처리하는 동안 관측한 행동의 기록이다. Tool use 실습에서는 호출 여부와 순서, 도구의 반환 상태, 최종 응답을 함께 기록한다. 최종 응답이 같아도 한 실행은 올바른 도구를 한 번 호출하고, 다른 실행은 실패한 호출을 여러 번 반복했을 수 있다.

## Why

Sample-level label 기반 meta-prompting은 입력별 기대 행동을 기록한다. 입력이 길어지면 개별 검토 비용이 늘고, label이 없는 사례는 수정 근거에서 빠질 수 있다. Agent의 task misalignment는 응답뿐 아니라 tool 호출이나 후속 시스템의 동작에도 영향을 줄 수 있다.

UPO에서 reviewer는 반복 행동에 대한 피드백을 한 번 작성한다. 필수 정보가 없을 때의 추측이 여러 실행에서 반복된다면, “필수 식별자를 확정할 수 없으면 호출 전에 확인 질문을 한다”는 규칙을 해당 패턴에 적용할 수 있다.

## 핵심 특징

| 단계 | 역할 | 실습에서 확인할 점 |
|---|---|---|
| Execution | 현재 prompt나 agent skill로 입력을 실행하고 trajectory를 얻는다. | 최종 응답과 중간 호출을 함께 볼 수 있는가? |
| Clustering | 유사한 trajectory를 공통 패턴으로 묶는다. | 하나의 수정 규칙이 대표 사례와 경계 사례에 모두 적용되는가? |
| Review | Reviewer가 패턴에 대한 피드백을 작성한다. | 적용 조건, 기대 행동, 예외를 관측 가능한 문장으로 적었는가? |
| Prompt optimization | 패턴 피드백을 바탕으로 instruction을 개선한다. | 대상으로 삼은 실패가 줄고 기존 정상 경로도 유지되는가? |

묶음이 넓으면 원인이나 예외가 섞이고, 좁으면 유사한 행동을 여러 번 검토하게 된다. 빈도와 결과의 중요도를 함께 고려하면 드문 오호출을 빈번한 형식 오류보다 먼저 볼 수 있다. Trajectory에 관측되지 않은 행동은 별도 계측이나 검증 입력이 있어야 살펴볼 수 있다.

논문 제목은 *Multi-Agent Clustering*을 명시한다. 제공된 초록으로 확인할 수 있는 내용은 executor와 reviewer의 역할 및 trajectory 기반 검토 흐름이다. Agent별 clustering 역할과 구체적인 구현 절차의 확인 범위는 [[tech/ai/unlabeled-prompt-optimization/03-references|References]]에 정리했다.

## Sources

- 논문 초록 <https://arxiv.org/abs/2612.06387>
