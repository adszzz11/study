---
date: 2026-11-29
tags: [tech]
type: tech-tool-study
status: draft
---

# Overview: 무엇을 평가하는가

## What

자동화 성능은 단일 숫자가 아니라 목표 상태 달성, 소요 시간, 반복 안정성, 사람 개입과 비용을 함께 살피는 대상이다. task 성공과 action 성공은 다르다. 일부 버튼을 올바르게 눌렀어도 요청한 최종 상태에 도달하지 못하면 전체 task는 실패할 수 있다.

## Why

자료에는 비교 차트의 Artemis 28%가 있지만 분모, 작업 구성, 실행 횟수, 비교 대상과 성공 판정이 없다. 수치만으로 상대적 우위를 주장하면 도구 차이와 실험 조건 차이를 혼동한다.

## 관찰되는 특징과 한계

| 관찰 요소 | 확인되는 범위 | 확인 불가 |
|---|---|---|
| `google/artemis` | 해당 이름의 저장소 형태 화면 | 실제 URL, 소유·관리 관계, 배포 상태 |
| Python | 화면의 언어 표기 | 전체 구현 언어, runtime, dependency |
| 별 18.2k·포크 2k | 화면에 표시된 수치 | 현재 수치, 사용자 수, 도입 규모, 성능 |
| 작업 입력란·추천 작업 카드 | 입력·선택 UI | 해석 방식과 실행 가능 범위 |
| Flash·Pro | 두 선택지의 이름 | model, 속도·비용·정확도 차이 |
| Android 홈 화면 | Android 화면 제시 | 실제 연결, emulator 여부, 성공 여부 |
| 28% | Artemis에 연결된 비율 | 지표, 분모, 조건, 통계적 신뢰도 |

콘솔은 사용자 접점만 보여 준다. 화면 인식, 계획, UI action, 결과 검증의 구현과 연결 방식은 확인할 수 없다.

## 평가를 위한 개념적 구조

```text
작업 정의 → 초기 상태 설정 → 자동화 실행 → 종료 상태 검증 → 지표 집계
```

이는 Artemis architecture 설명이 아닌 실험 설계안이다. 오류 없이 실행이 끝났다는 사실, 도구가 완료를 선언했다는 사실, 목표 상태가 검증됐다는 사실을 각각 기록한다. 사람 개입 후 성공도 완전 자동 성공과 분리한다.

## 지표 후보

아래 항목은 자료에서 실제 측정했다고 확인된 지표가 아니다.

| 지표 | 정의 후보 | 함께 명시할 조건 |
|---|---|---|
| Task success rate | 성공 작업 수 / 평가 작업 수 | 성공·부분 성공 기준, 집계 단위 |
| Completion time | 시작부터 성공 판정까지 시간 | 시작·종료 시점, timeout, 실패 포함 여부 |
| Action efficiency | 성공 작업의 action 수 | action 단위, 재시도, 기준 경로; 적은 수만으로 성공을 보장하지 않음 |
| Intervention rate | 개입 실행 수 / 전체 실행 수 | 개입 범위와 허용 시점 |
| Reliability | 반복 실행에서 성공이 유지되는 정도 | 반복 수, 초기화, 작업별 결과 |
| Cost per success | 총 실행 비용 / 성공 수 | 실패·재시도 비용 및 비용 범위 |

다음: [[tech/devtools/automation-performance-evaluation/04-learning/01-getting-started|시작하기]] · [[tech/devtools/automation-performance-evaluation/README|학습 경로]]

## Sources

- 사용자 제공 dossier: Artemis 저장소 화면·콘솔을 관찰한 영상 요약. 원본 영상 및 수집 자료 URL은 제공되지 않았다.
- `google/artemis`는 화면에 보인 문자열이다. 실제 저장소 URL, 소유 관계와 배포 상태를 확인하지 못했으므로 URL로 확장하지 않는다.
- 보충 학습: Android 공식 testing 문서 — https://developer.android.com/training/testing (Artemis 또는 28%의 근거가 아님).
