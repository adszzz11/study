---
date: 2026-12-22
tags: [tech]
type: tech-tool-study
status: draft
---

# 시작하기

[[tech/devtools/orwell-writing-principles/README|조지 오웰의 글쓰기 원칙]]

장애 보고서나 Runbook 초안에서 한 문단을 골라 아래 순서로 고친다.

1. 사실, 가설, 결정을 표시한다. 관찰값에는 시간과 단위를 붙이고 가설에는 확실성의 범위를 남긴다.
2. 행동을 요구하는 문장마다 언제, 누가, 무엇을 하는지 적는다. 발동 기준이나 담당자를 모르면 확인할 항목으로 남긴다.
3. 상투어와 반복 표현을 줄인다. 수정 전후 문장에서 언제 실행하고 언제 멈추는지 각각 적어 비교한다.
4. `rollback`처럼 필요한 용어는 첫 등장에 “이전 배포 버전으로 되돌리는 작업”처럼 효과를 설명한다. 이후에는 같은 뜻에 같은 용어를 쓴다.

## 예제

아래 수치와 조치는 실습용이다.

```text
초안
오류율이 증가했고 캐시 만료가 원인으로 보인다. 적절한 조치를 완료했다.

편집
관찰 — 14:05에 결제 API의 5분 평균 오류율이 3%를 넘었다.
가설 — 캐시 만료가 오류율 증가에 영향을 줬을 수 있다.
대응 — 운영팀은 14:07에 결제 API를 이전 배포 버전으로 되돌렸다.
확인할 항목 — 되돌린 뒤 오류율과 원인 조사 결과.
```

편집본을 읽은 동료가 관찰한 사실, 추정 중인 원인, 실제 조치를 각각 설명하면 실습을 마친다. 다음으로 [[tech/devtools/orwell-writing-principles/04-learning/02-deep-dive|조건과 용어 검증]]을 진행한다.

## Sources

- George Orwell, *Politics and the English Language*. [The Orwell Foundation](https://www.orwellfoundation.com/the-orwell-foundation/orwell/essays-and-other-works/politics-and-the-english-language/)
