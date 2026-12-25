---
date: 2026-12-26
tags: [tech]
type: tech-tool-study
status: draft
---

# 학습 목적에 따른 시각화 도구 선택

같은 LRU 알고리즘도 독자가 해야 할 일에 따라 적합한 도구가 달라진다.

| 도구 | LRU 수업에서 맡길 일 | 제작자가 직접 결정할 부분 |
|---|---|---|
| Mermaid | 문서에 hit와 miss의 분기 표시 | 분기 조건과 고정된 예시 |
| Visualize | 접근을 한 단계씩 실행하고 다음 퇴출 키 예측 | 입력 범위, 기대값, 설명의 근거 검수 |
| Jupyter | 여러 접근열에서 hit rate를 계산하고 코드 수정 | 실험 코드, 실행 환경, 데이터 공개 범위 |
| Three.js | 캐시 메모리의 공간 배치를 특수한 3D 장면으로 표현 | 렌더링, 상호작용, 해설, 테스트 구현 |

## 선택 예시

- **설계 문서**에 퇴출 조건을 남긴다면 Mermaid의 분기 두 개로 충분하다.
- **실습 수업**에서 재접근이 왜 중요한지 묻는다면 Visualize의 2D Rails에 같은 키를 다시 넣어 본다.
- **성능 분석**에서 실제 workload별 정책 차이를 재현하려면 Jupyter에 접근열과 계산 과정을 함께 둔다.
- **제품 UI**에 전용 카메라와 렌더링 동작을 통합하려면 Three.js를 직접 다루는 편이 제어하기 쉽다. Visualize도 Engine A에서 이 라이브러리를 활용한다.

## 함께 쓰는 방법

작은 입력의 기대값을 손으로 계산하거나 별도 Notebook에서 구한다. 그 값을 Visualize의 테스트 기준으로 쓰고, 문서에는 Mermaid로 정책을 요약한다. 생성 모델에서 계산한 값을 그대로 정답으로 복사하면 같은 오류가 테스트에도 남는다.

[[tech/ai/visualize-agent-skill/README|Visualize 학습 경로로 돌아가기]]

## Sources

- https://github.com/Aaryan1524/Visualize
- https://mermaid.js.org/intro/
- https://jupyter.org/
- https://threejs.org/manual/en/creating-a-scene.html
