---
date: 2026-12-26
tags: [tech]
type: tech-tool-study
status: draft
---

# 하나의 모델로 장면·수치·과제 연결하기

## Model-first 설계

그림을 그리기 전에 입력 범위, 반환 단위, 경계값의 기대 동작을 정의한다. 다음은 Raptor 예시를 단순화한 개념 코드다. 함수 이름과 인자는 설계를 설명하기 위한 것으로 설치 버전의 공개 API를 보장하지 않는다.

```javascript
const params = { throttlePct: 80 };
const state = simModel(params, selectedVariant, t);
renderScene(state);
updateTelemetry(state);
evaluateChallenge(state);
```

`params`는 조작값, `selectedVariant`는 장비 구성, `t`는 시뮬레이션 시간이다. 같은 세 입력에 같은 결과가 나오는 순수 함수라면 일시 정지한 프레임을 테스트로 재현할 수 있다.

```mermaid
flowchart LR
    I["Controls · Variant · Time"] --> M["simModel"]
    T["Unit tests"] --> M
    M --> S["계산 상태"]
    S --> A["배기 장면"]
    S --> B["압력과 추력 표시"]
    S --> C["과제 판정"]
```

## 입력과 표시 규칙 분리

조사 자료의 Raptor 설정에서 읽을 수 있는 값이다.

| 필드 | 의미 | 검사 방법 |
|---|---|---|
| throttlePct | 입력 범위 40–100% | 양 끝값과 중간값 80에서 실행 |
| chamberBar | 연소실 압력, bar | 표시 문자열과 원본 수치의 단위 대조 |
| thrustKn | 추력, kN | 장면·계기판·판정이 같은 시점의 상태를 참조하는지 확인 |

예를 들어 목표가 100 kN 이상이고 계산값이 99.96 kN이면 소수 첫째 자리 표시는 100.0 kN이다. 원본으로 판정하면 실패하므로 학습자는 모순을 느낀다. 경계 근처에서는 자릿수를 늘려 **99.96 < 100**을 보여 주고 판정 기준을 설명한다.

## 제작과 검수 흐름

조사 자료의 제작 절차를 재구성하면 다음과 같다.

1. 모델과 단위 테스트를 작성하고 3D 단면 또는 2D Rails를 선택한다.
2. 5~7단계 해설에 카메라 초점, 조작 시점, Kokoro 음성을 맞춘다.
3. 독립형 HTML을 빌드하고 Headless Chrome으로 실행 상태와 화면을 확인한다.
4. Concept & Physics Auditor는 가정·수식·단위를, Visual Design Director는 가독성과 강조 순서를 검토한다.
5. 자료의 예시는 blocker 수정과 재검토를 최대 두 라운드 진행하고 SHA-256으로 검토한 파일과 배포본의 일치 여부를 확인한다. 실제 검토 방식은 설치 버전의 [검토 지침](https://github.com/Aaryan1524/Visualize/blob/main/trust/README.md)을 확인한다.

## 검사가 놓치는 부분

모든 출력이 같은 잘못된 식을 공유해도 화면은 일관된다. 해시가 일치해도 식의 타당성은 알 수 없다. 동일한 운전 조건의 원문 수치와 독립 계산을 대조하고, 근거를 확보하지 못했다면 교육용 근사라고 명시한다.

[[tech/ai/visualize-agent-skill/README|Visualize 학습 경로로 돌아가기]]

## Sources

- https://github.com/Aaryan1524/Visualize
- https://github.com/Aaryan1524/Visualize/blob/main/references/evidence.md
- https://github.com/Aaryan1524/Visualize/blob/main/trust/README.md
