---
date: 2026-12-26
tags: [tech]
type: tech-tool-study
status: draft
---

# Visualize가 질문을 실험으로 바꾸는 과정

## What

Visualize는 Coding Agent가 읽는 제작 지침과 빌드·검사 도구를 함께 제공한다. 사용자는 다음처럼 주제를 지정한다.

```text
/visualize explain how a Raptor rocket engine works
```

Agent는 무엇을 조작하고 어떤 결과를 보여 줄지 정한다. 예를 들어 엔진의 throttle을 움직이면 계산 모델이 연소실 압력과 추력을 구한다. 배기 장면과 계기판, 과제 판정은 이 결과를 공유한다. 여기서 telemetry는 시뮬레이션 출력이다. 실제 엔진 센서와 연결됐다는 뜻은 아니다.

## Why

텍스트로 여러 시점의 상태를 읽다 보면 어느 조건에서 무엇이 바뀌었는지 놓치기 쉽다. 제작자 Aaryan Gajula가 말하는 “Lessons, not walls of text”를 수업 설계에 적용하려면 먼저 학습자가 직접 확인할 질문을 고른다.

| 주제 | 조작 | 관찰할 관계 |
|---|---|---|
| 중력 렌즈 | 관측 각도 변경 | 시선 방향과 왜곡된 배경의 위치 |
| Raptor 엔진 | throttle 조절 | 연소실 압력과 추력의 동시 변화 |
| EUV 노광 장비 | 광학 경로를 단계별로 진행 | 현재 강조된 부품과 다음 반사 지점 |
| LRU Cache | 같은 키 재접근 | 최근 사용 순서와 퇴출 후보 |
| Multi-agent orchestration | 한 작업을 지연 | 독립 작업의 진행과 병합 단계의 대기 |

## 표현 방식 선택

- **Engine A · 3D Cutaway** — Three.js와 WebGL로 장비 단면을 구성한다. Orthographic projection은 거리에 따른 크기 차이를 줄인다. Turbofan 예시에서는 무광 재질 위에 공기 흐름과 배기를 표시한다. 드래그로 회전하고 스크롤로 확대해 fan과 core의 위치를 확인한다.
- **Engine C · 2D Rails** — Rail 위에서 항목의 순서를, Node와 연결선으로 작업의 의존성을 나타낸다. 위치가 바뀐 항목과 새로 생긴 항목을 구분하려면 이동 전후에 같은 식별자를 유지한다.

## 제작과 재사용

도메인 모델링, 그래픽, UI, 단계별 설명, Kokoro 음성 합성, 브라우저 검사를 하나의 제작 절차로 연결한다. 학습자에게는 독립형 HTML을 전달하고, 제작자는 수정과 재빌드를 위해 모델·테스트·출처도 보관한다. 공개 배포 전에는 MIT 라이선스의 고지 조건과 외부 자료의 이용 조건을 각각 확인한다.

[[tech/ai/visualize-agent-skill/README|Visualize 학습 경로로 돌아가기]]

## Sources

- https://aaryan1524.github.io/Visualize/
- https://github.com/Aaryan1524/Visualize
- https://github.com/Aaryan1524/Visualize/blob/main/LICENSE
