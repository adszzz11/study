---
date: 2026-12-26
tags: [tech]
type: tech-tool-study
status: draft
---

# Visualize 원문 읽기와 근거 확인

## 질문별 읽기 순서

| 확인할 질문 | 먼저 열 자료 | 확인할 항목 |
|---|---|---|
| 어떤 조작이 가능한가? | [Gallery](https://aaryan1524.github.io/Visualize/) | 한 입력을 바꾼 뒤 장면과 수치가 함께 변하는지 |
| 내 Agent에서 어떻게 시작하는가? | [Quick start](https://github.com/Aaryan1524/Visualize#quick-start) | Node 버전, 설치 경로, 세션 재시작 |
| Agent는 무엇을 만들어야 하는가? | [SKILL.md](https://github.com/Aaryan1524/Visualize/blob/main/SKILL.md) | 주제별 엔진 선택과 검사 순서 |
| 카메라가 설명을 가리는가? | [Studio director](https://github.com/Aaryan1524/Visualize/blob/main/references/studio-director.md) | 단계별 초점과 callout 수 |
| 수치의 출처와 검토 범위는? | [Evidence](https://github.com/Aaryan1524/Visualize/blob/main/references/evidence.md) · [Review guide](https://github.com/Aaryan1524/Visualize/blob/main/trust/README.md) | 주장별 원문 맥락, 독립 계산, 검토 기록 |

## 버전과 근거 기록

확인한 공식 README의 표기는 **5.0.0 beta**다. 설치 경로와 검사 명령은 이 문서를 기준으로 했다. 심화 노트의 함수와 검수 흐름은 제공된 조사 자료를 바탕으로 재구성했다. 재현할 때는 설치한 저장소에서 `git rev-parse HEAD`로 버전을 기록한다.

엔진 데모가 보여 주는 값과 실제 엔진 사양을 구분한다. 예를 들어 화면에서 throttle 40%를 선택할 수 있다는 사실만으로 실제 엔진의 최저 운전점을 확정할 수 없다.

```text
검토할 주장과 단위 =
원문 URL 및 표·페이지 =
적용 조건과 생략한 변수 =
독립적으로 구한 기대값 / 화면 표시값 =
판정과 남은 불확실성 =
```

[[tech/ai/visualize-agent-skill/README|Visualize 학습 경로로 돌아가기]]

## Sources

- https://github.com/Aaryan1524/Visualize
- https://aaryan1524.github.io/Visualize/
- https://agentskills.io/specification
