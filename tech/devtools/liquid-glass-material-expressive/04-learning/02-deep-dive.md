---
date: 2026-12-18
tags: [tech]
type: tech-tool-study
status: draft
---

# 심화

## 시각 읽기 과업

- 같은 기기와 화면 밝기에서 시안을 일정 시간 보여주고 시각을 말하게 한다. 표시 시작부터 응답 시작까지의 시간과 오독·무응답을 기록한다.
- 시안을 보여주는 순서는 참가자마다 바꾼다. 같은 사람이 같은 시각을 반복해서 보면 답을 기억할 수 있으므로, 비교 조건 간에는 같은 시각 세트를 균형 있게 배정한다. 한 참가자에게 제시할 시안에는 서로 다른 시각을 사용하고, 참가자 사이에서는 각 시각이 조건마다 돌아가며 나타나도록 배정한다.
- 시각 읽기 과업이 끝난 뒤 사진의 피사체가 얼마나 잘 보였는지와 어느 시안을 선호하는지를 별도로 묻는다.

```csv
participant,order,image,treatment,shown_time,reported_time,response_ms,incorrect,no_response,subject_visibility,preference
```

## 결과 읽기

사진별로 조건을 묶어 정답의 응답 시간 중앙값, 오독 수, 무응답 수를 비교한다. 유효 응답 수를 함께 기록하면 오독이 많은 조건이 정답 시간만으로 유리하게 보이는 일을 줄일 수 있다. 특정 처리에서 개선이 한 사진에만 나타났다면 시각 뒤의 밝기, 텍스처, 피사체 겹침을 함께 기록한다. 모션을 평가할 때는 정적 시안 검증 뒤에 시작·종료 상태를 고정한 별도 과업을 만든다.

[[tech/devtools/liquid-glass-material-expressive/README|학습 경로]]

## Sources

- 제공된 영상 요약 「2027 UI/UX 트렌드 미리보기」의 비교 구간 00:24, 00:29. 원본 URL 미제공.
- 웹 시안에서 글자 대비를 확인할 때 참고. [W3C · Understanding SC 1.4.3 Contrast (Minimum)](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html)
