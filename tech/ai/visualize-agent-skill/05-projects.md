---
date: 2026-12-26
tags: [tech]
type: tech-tool-study
status: draft
---

# 실습 프로젝트 — 조건 하나를 바꿔 예측 검증하기

## 1. LRU와 FIFO의 차이가 드러나는 순간

**가설** — 캐시가 가득 찬 뒤 가장 먼저 넣은 키를 다시 읽으면 두 정책의 다음 퇴출 대상이 달라진다.

```text
/visualize 빈 캐시 두 개에 동일한 접근열을 보내고 LRU와 FIFO를 나란히 보여 줘.
용량은 3, 접근열은 A B C A D야. 네 번째 접근을 생략하는 스위치를 추가해 줘.
퇴출 전에 각 정책의 후보를 선택하게 하고 이유를 설명해 줘.
```

| 접근열 | LRU 퇴출 | FIFO 퇴출 |
|---|---|---|
| A B C D | A | A |
| A B C A D | B | A |

**완료 조건** — 양쪽 hit 수가 같아도 퇴출 대상은 달라질 수 있음을 설명한다. FIFO에서는 hit가 삽입 순서를 바꾸지 않아야 한다.

## 2. Turbofan의 두 공기 경로

```text
/visualize 3D cutaway에서 bypass와 core를 따로 강조해 줘.
bypass ratio를 1:1과 8:1로 바꾸고 전체 질량유량을 일정하게 유지해.
두 경로의 질량유량 비중과 계산 가정을 표시해 줘.
```

Bypass ratio가 우회 유량을 코어 유량으로 나눈 값 r이라면 우회 비중은 `r / (1 + r)`이다. 1:1에서는 50%, 8:1에서는 약 88.9%다. 이 값은 질량유량의 비중이다. 추력 비중을 구하려면 각 경로의 속도 변화 등 추가 정보가 필요하다.

**완료 조건** — 두 비중의 합이 반올림 전 1이고, 카메라를 회전해도 흐름의 범례와 경로가 일치한다.

## 3. 병렬 작업과 병합 대기

```text
/visualize A가 끝나면 B와 C가 동시에 시작하고 두 작업이 끝나야 D가 시작되는
2D 작업 흐름을 만들어 줘. A=1초, B=4초, C=2초, D=1초로 두고 C만 조절하게 해 줘.
```

**완료 조건** — 별도 실행 비용이 없다고 가정하면 전체 시간은 `1 + max(4, C) + 1`초다. C를 3초로 늘려도 전체는 6초이고, 5초로 늘리면 7초가 된다. 어느 작업 때문에 D가 기다렸는지 재생 중에 식별할 수 있어야 한다.

각 실습에서 HTML, 재현용 입력, 예상값과 실제값, 확인하지 못한 가정을 함께 보관한다.

[[tech/ai/visualize-agent-skill/README|Visualize 학습 경로로 돌아가기]]

## Sources

- https://github.com/Aaryan1524/Visualize
- https://aaryan1524.github.io/Visualize/
- https://www.grc.nasa.gov/www/k-12/airplane/aturbf.html
