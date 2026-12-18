---
date: 2026-12-18
tags: [tech]
type: tech-tool-study
status: draft
---

# Overview

[[tech/ai/agentic-ux/README|Agentic UX의 상태 표시와 사용자 제어]]

## What

영상은 Agentic UX를 네 가지 디자인 주제 중 하나로 소개한다. 제공된 요약에 기록된 요소는 토글, 슬라이더, 날씨 아이콘이다. 각 요소가 어떤 기능을 맡는지와 에이전트가 어떤 작업을 수행하는지는 요약으로 확인할 수 없다.

## Why

사용자가 자동 실행 토글을 끌 때 진행 중인 작업까지 멈출 것으로 예상할 수 있다. 제품이 새 작업의 시작만 차단한다면 토글의 적용 범위와 현재 작업 상태를 함께 보여줘야 한다. 슬라이더 역시 값이 즉시 적용되는지 다음 실행부터 적용되는지에 따라 의미가 달라진다.

## 핵심 특징

아래 모델은 관찰한 요소를 바탕으로 구성한 실습 설계다.

| 요소 | 화면과 시스템의 일치 조건 |
|---|---|
| 사용자 설정 | 토글의 허용 범위, 슬라이더의 단위와 적용 시점을 표시한다. |
| 실행 상태 | 설정과 작업 상태를 분리한다. 자동 평가가 켜져 있어도 작업은 대기 중일 수 있다. |
| 결과 피드백 | 적용값과 결과 이유를 표시한다. 날씨 아이콘에는 ‘입력 강수 확률’처럼 역할이 드러나는 라벨을 붙인다. |
| 사용자 개입 | 실행 전에는 설정을 수정할 수 있게 한다. 실행 중에는 중지 요청 접수와 실제 중지 완료를 구분해 표시한다. |

```text
사용자 설정 → 실행 조건 판단 → 작업 상태 갱신 → 결과 표시
```

현재 설정이 70%이고 실행 시작 시 적용한 기준이 40%라면 화면에 두 값을 함께 표시한다. 사용자는 변경이 저장됐는지와 이번 평가에 어느 값이 쓰이는지 확인할 수 있다.

## Sources

- 제공 dossier — ‘2027 UI/UX 트렌드 미리보기’ 영상 요약. 원본 URL 미제공.
- Nielsen Norman Group — Visibility of System Status. https://www.nngroup.com/articles/visibility-system-status/
- Nielsen Norman Group — User Control and Freedom. https://www.nngroup.com/articles/user-control-and-freedom/
