---
date: 2026-11-29
tags: [tech]
type: tech-tool-study
status: draft
---

# Projects

## 1. Automation Benchmark 명세서

**목적:** 모호한 성능 주장을 재현 가능한 실험 대상으로 바꾼다.

- 산출물: 작업 목록, 환경, 도구 설정, 성공·부분 성공 판정, timeout, 재시도·개입 정책, 반복 횟수
- 각 항목에 `확인됨` 또는 `미확인`과 근거를 기록한다.
- 완료 기준: 다른 평가자가 명세만으로 초기화·실행·판정을 수행할 수 있다. 미확인 항목이 실행에 필수라면 실험 시작 전 해결한다.

## 2. 실행 로그와 비교 리포트

**목적:** 집계 수치에서 개별 실행의 근거까지 추적한다.

- 산출물: 실행별 로그, 전체·작업별 결과표, 실패 유형별 요약
- 로그: `task_id`, `run_id`, 도구·옵션·환경·초기 상태, 성공, 시간, action, 재시도, 개입, 실패 원인, 비용
- 리포트: 작업 수·실행 수·집계 방식, 성공/실패별 시간, timeout 정책, 개입률, Cost per success
- 완료 기준: 임의의 요약 수치를 원시 로그에서 다시 계산할 수 있다.

Python은 분석 구현의 선택지다. 화면의 Python 표기가 Artemis의 로그·평가 기능을 입증하지 않는다.

## 3. 초기 상태 변화의 강건성 평가

**목적:** 기준 조건의 성공이 작은 변화에서도 유지되는지 확인한다.

- 먼저 기준 조건에서 반복 측정한다.
- 권한 상태 또는 시작 화면처럼 정의 가능한 조건 하나만 바꾼다.
- 각 조건에서 동일한 작업·판정·반복 정책을 적용한다.
- 산출물: 기준/변형 조건 명세와 작업별 성공·시간·개입 비교표
- 완료 기준: 차이를 어떤 변경 조건과 연결했는지 설명하고 다른 환경 변화도 기록한다.

이는 Artemis의 대응 능력을 확인한 사례가 아닌 실험 제안이다.

이동: [[tech/devtools/automation-performance-evaluation/04-learning/01-getting-started|명세와 로그 예시]] · [[tech/devtools/automation-performance-evaluation/cheatsheet|점검표]] · [[tech/devtools/automation-performance-evaluation/README|학습 경로]]

## Sources

- 사용자 제공 dossier: Artemis 저장소 화면·콘솔을 관찰한 영상 요약. 원본 영상 및 수집 자료 URL은 제공되지 않았다.
- `google/artemis`는 화면에 보인 문자열이다. 실제 저장소 URL, 소유 관계와 배포 상태를 확인하지 못했으므로 URL로 확장하지 않는다.
- 보충 학습: Android 공식 testing 문서 — https://developer.android.com/training/testing (Artemis 또는 28%의 근거가 아님).
