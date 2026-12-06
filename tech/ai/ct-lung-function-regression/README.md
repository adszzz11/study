---
date: 2026-12-06
tags: [tech]
type: tech-tool-study
status: draft
---

# Decoding 기반 언어 모델 회귀를 활용한 CT 영상의 폐 기능 추정

> **한 줄 정의**: CT 영상의 정보를 조건으로 언어 모델이 수치 표현을 Decoding하고, 이를 연속형 폐 기능 추정값으로 복원하는 접근이다.

## Overview

CT는 폐의 구조를 보여준다. 폐 기능 검사는 생리적 기능을 수치로 측정한다. 같은 환자의 CT와 폐 기능 측정값을 짝지으면 구조 정보에서 연속형 검사값을 예측하는 회귀 과제를 구성할 수 있다. 검사 간격과 촬영 조건은 두 검사 사이의 대응에 영향을 준다.

제공된 영상 요약의 00:26 구간은 GPT-DBR을 Aiffel AI Research Advanced Bootcamp의 End-to-End 딥러닝 교육 사례로 소개한다. 공개 워크숍 초록의 연구는 CT에서 추출한 quantitative CT(qCT) 및 radiomics 특징을 사용했다. 이 노트의 실습은 CT encoder를 공유하고 출력부를 교체해 수치 Decoding의 효과를 비교한다. [MICCAI 공개 초록](https://papers.miccai.org/miccai-2026-sat/EMERGE_027.html)

## Learning Path

- [ ] [[tech/ai/ct-lung-function-regression/01-overview|Overview]] — CT–폐 기능 회귀의 입력, 출력, 학습 목표를 파악한다.
- [ ] [[tech/ai/ct-lung-function-regression/02-ecosystem|Ecosystem]] — 같은 영상 표현에서 직접 회귀와 수치 Decoding을 비교하는 방법을 살핀다.
- [ ] [[tech/ai/ct-lung-function-regression/03-references|References]] — 영상 요약과 공개 논문 초록에서 확인할 수 있는 내용을 읽는다.
- [ ] [[tech/ai/ct-lung-function-regression/04-learning/01-getting-started|시작하기]] — 환자 분할과 목표값을 명세하고 수치 표현을 검증한다.
- [ ] [[tech/ai/ct-lung-function-regression/04-learning/02-deep-dive|Deep Dive]] — 파싱 실패와 오차를 함께 집계하고 비교 실험을 설계한다.
- [ ] [[tech/ai/ct-lung-function-regression/05-projects|Projects]] — 세 가지 비교·분석 프로젝트 중 하나를 수행한다.
- [ ] [[tech/ai/ct-lung-function-regression/cheatsheet|Cheatsheet]] — 실험 실행 전후에 분할, 포맷, 지표를 점검한다.

## When To Use

- 환자별 CT–폐 기능 검사 쌍이 있고 연속값 예측을 연구할 때.
- 동일한 영상 표현에서 regression head와 수치 토큰 생성의 정확도, 출력 유효율, 추론 시간을 비교할 때.

## When Not To Use

- 검사 연결 기준이나 환자 단위 분할을 확정할 수 없는 데이터에서 비교 결과를 해석할 때.
- 별도 환자 집단에서 검증하기 전에 폐 기능 검사를 대체하거나 임상 판정을 내릴 때.

## Related Notes

- [[MOCs/Index]]
- [[MOCs/AI]]
- [[tech/ai/autoresearch-study/README|Autoresearch Study]] — 평가 조건을 고정하고 모델 변경을 비교하는 실험 설계.

## Sources

- GPT-DBR 논문 서지 및 초록. [MICCAI 2026 EMERGE Workshop](https://papers.miccai.org/miccai-2026-sat/EMERGE_027.html)

- 제공된 Aiffel 교육 영상 요약 00:26. 원본 URL은 제공 자료에서 확인되지 않는다.
