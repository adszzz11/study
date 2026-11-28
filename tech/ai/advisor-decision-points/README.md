---
date: 2026-11-29
tags: [tech]
type: tech-tool-study
status: draft
---

# Sonnet 작업에서 Opus Advisor를 호출하는 의사결정 시점

> **한 줄 정의**: Sonnet이 코딩을 수행하면서 접근 방식 확정 전, 동일 오류 반복 시, 완료 선언 전에 Opus의 조언을 활용하는 선택적 의사결정 구성이다.

## Overview

핵심은 Sonnet의 **작업 실행**과 Opus의 **중요 판단 지원**을 구분하는 것이다. 작업량보다 다음 행동을 결정하는 순간에 주목한다.

| 판단 지점 | 목적 | 기대 산출물 |
|---|---|---|
| 접근 방식 확정 전 | 잘못된 방향을 구현하기 전에 검토 | 접근 유지·수정·대체 |
| 같은 오류 반복 시 | 원인 가설과 수정 방식 재평가 | 새 가설과 다음 검증 |
| 완료 선언 전 | 완료 조건과 실제 증거 대조 | 완료·추가 검증·추가 수정 |

영상에서 `/advisor opus`와 `/advisor off`를 소개하지만, 현재 지원 버전과 자동 호출 여부는 확인되지 않았다. 아래 실습 양식은 분석적 제안이며 제품 내장 동작에 대한 설명이 아니다. 비용·속도·정확도 개선 수치는 없다.

## Learning Path

- [ ] [[tech/ai/advisor-decision-points/README|학습 지도 다시 보기]]
- [ ] [[tech/ai/advisor-decision-points/01-overview|Overview]]: What/Why와 역할 구분 이해
- [ ] [[tech/ai/advisor-decision-points/02-ecosystem|Ecosystem]]: 전체 Opus 사용 방식과 비교
- [ ] [[tech/ai/advisor-decision-points/03-references|References]]: 자료의 근거와 확인 한계 점검
- [ ] [[tech/ai/advisor-decision-points/04-learning/01-getting-started|시작하기]]: 작은 과제로 세 판단 지점 연습
- [ ] [[tech/ai/advisor-decision-points/04-learning/02-deep-dive|Deep Dive]]: 가설·관찰·판단을 분리해 기록
- [ ] [[tech/ai/advisor-decision-points/05-projects|Projects]]: 구현과 검토 기록 완성
- [ ] [[tech/ai/advisor-decision-points/cheatsheet|Cheatsheet]]: 작업 중 질문 양식 활용

## When To Use

- 구현 전에 여러 접근의 선택 근거를 검토해야 할 때.
- 수정 후에도 오류가 반복되어 현재 가설을 재평가해야 할 때.
- 완료 조건마다 검증 근거가 있는지 점검할 때.

## When Not To Use

- 조언을 실행된 테스트나 관찰 결과의 대체물로 사용하려 할 때.
- 설정만으로 세 판단 지점의 자동 검토를 보장받으려 할 때.
- 측정 없이 비용 절감이나 정확도 향상을 보장해야 할 때.

## Related Notes

- [[MOCs/Index]]
- [[MOCs/AI]]
- [[tech/ai/advisor-decision-points/01-overview|관련 tech 노트: 역할 구성과 세 판단 지점]]

> 현재 작업 폴더는 빈 staging 공간이다. 위 두 필수 MOC 링크의 실제 대상과 추가 기존 tech 노트는 대상 vault에서 확인해야 한다. 관리 파일은 생성하거나 수정하지 않는다.

## Sources

- 사용자 제공 dossier: 영상 내용을 정리한 수집 자료. 원문 URL, 영상 제목, 게시일 및 Claude Code 적용 버전은 제공되지 않았다.
- 출처 URL: 미제공. 검증되지 않은 URL을 대신 기재하지 않는다.
