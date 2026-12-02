---
date: 2026-12-03
tags: [tech]
type: tech-tool-study
status: draft
---

# 실전 프로젝트

| 프로젝트 | 첫 구현 범위 | 검증 기준 |
|---|---|---|
| 오픈소스 모델 조사 에이전트 | 모델 소개와 코드 저장소를 찾아 기능, 저장소 링크, GitHub stars와 조회 시각을 정리한다. | 모델 소개와 저장소가 같은 프로젝트를 가리키고, 기록한 숫자가 조회 시점의 근거 화면과 일치한다. |
| 예약 가능 옵션 비교 에이전트 | 지역·날짜·시간·인원에 맞는 식당 후보 두 곳의 가용성, 음식 종류, 가격대, 평점을 비교한다. 결과 확인에서 종료한다. | 후보마다 필수 조건을 확인한다. 두 곳을 확보하지 못했거나 가용성이 바뀌면 실제 확인된 후보 수와 확인 시각을 표시한다. |
| 브라우저 workflow 평가 harness | 4B와 27B에 같은 읽기 작업을 실행해 trajectory와 결과를 저장하고, 동일 채점표와 모의 refusal 사례를 적용한다. | 모델별 task success, perfect completion, 실행 시간, 정상 요청의 과잉 거절률, 거절 기대 요청의 refusal rate를 남긴다. |

## 첫 실행의 산출물

- 작업별 필수 조건과 종료 상태를 정리한 채점표.
- 실행 ID별 화면·행동 기록과 최종 결과의 근거 URL.
- 실패한 조건과 최초 실패 단계. Live site의 확인 시각과 모델 revision도 함께 기록한다.

[[tech/ai/molmoweb-visual-agents/04-learning/02-deep-dive|평가 실습]] · [[tech/ai/molmoweb-visual-agents/README|학습 경로]]

## Sources

- [Ai2 발표 글 · Hugging Face](https://huggingface.co/blog/allenai/molmoweb2)
- [Ai2 MolmoWeb 코드 저장소](https://github.com/allenai/molmoweb)
