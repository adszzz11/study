---
date: 2026-12-03
tags: [tech]
type: tech-tool-study
status: draft
---

# 시작하기

## 4B로 단일 사이트 trajectory 기록

1. 공식 코드 저장소의 설치 절차에 따라 브라우저 harness를 준비하고 컬렉션에서 4B 모델을 고른다. 모델 revision과 harness commit을 적는다.
2. 공개 페이지 한 곳에서 검증할 수 있는 조건 두세 개를 정한다. 예를 들어 모델 컬렉션에서 이름에 4B가 들어간 모델을 찾고, 모델 카드에서 기반 모델을 확인해 URL과 함께 보고하도록 요청한다.
3. 새 브라우저 세션에서 같은 시작 URL로 실행한다. 화면, 선택한 행동, 다음 화면에서 관찰한 결과를 단계별로 남긴다.
4. 최종 답변의 각 조건을 원본 페이지로 검증한다. 실패했다면 처음 조건을 놓쳤거나 잘못된 페이지로 이동한 단계의 화면과 행동을 함께 읽는다.

```text
작업 ID / 모델 revision / 시작 URL / 실행 시각
단계 | 관찰 화면 파일 | 실행한 행동 | 결과 URL | 관찰한 변화
최종 근거 URL | 조건별 pass/fail | 첫 실패 단계 | 소요 시간
```

최소 산출물은 한 번의 실행 기록과 조건별 판정표다. 성공했더라도 각 판정에 근거 URL 또는 화면을 연결한다. [[tech/ai/molmoweb-visual-agents/04-learning/02-deep-dive|심화]] · [[tech/ai/molmoweb-visual-agents/README|학습 경로]]

## Sources

- [Ai2 발표 글 · Hugging Face](https://huggingface.co/blog/allenai/molmoweb2)
- [MolmoWeb 2 모델·데이터 컬렉션](https://huggingface.co/collections/allenai/molmoweb2)
- [Ai2 MolmoWeb 코드 저장소](https://github.com/allenai/molmoweb)
