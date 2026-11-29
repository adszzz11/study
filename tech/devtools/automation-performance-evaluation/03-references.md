---
date: 2026-11-29
tags: [tech]
type: tech-tool-study
status: draft
---

# References

## 근거의 범위

이 노트의 사례 근거는 사용자 제공 dossier 한 건이다. 이는 영상 요약이며 원본 영상·차트·실행 로그를 직접 검증한 자료가 아니다.

| 항목 | 상태 | 사용 범위 |
|---|---|---|
| 화면 요소·표시 수치 | 요약에 명시됨 | “자료에 보인다”는 관찰로만 인용 |
| 원본 영상·저장소 URL | 미제공 | URL을 추정하거나 공식 프로젝트로 단정하지 않음 |
| 28% 지표 명세 | 미확인 | 성공률·향상률로 재해석하지 않음 |
| 비교 조건·반복 로그 | 미확인 | 우위·재현성 주장 불가 |
| 본 노트의 실험 설계 | 제안 | Artemis의 실제 기능·평가 방식으로 인용하지 않음 |

## 추가로 확보할 자료

- 원본 차트와 지표 설명: 분자, 분모, 단위, 집계 방식
- 작업 목록과 성공 판정 기준, timeout·재시도·개입 정책
- 환경 및 도구·옵션 버전, 정확한 지시문
- 실행별 원시 로그, 초기화 절차, 반복 수와 실패 사례
- Flash·Pro 실제 설정 차이와 비교 대상의 설정

공식 Android testing 문서는 일반적인 테스트 설계 학습에만 사용한다. Artemis의 존재, 구현, 28%를 입증하지 않는다.

이동: [[tech/devtools/automation-performance-evaluation/README|학습 경로]] · [[tech/devtools/automation-performance-evaluation/cheatsheet|평가 체크리스트]]

## Sources

- 사용자 제공 dossier: Artemis 저장소 화면·콘솔을 관찰한 영상 요약. 원본 영상 및 수집 자료 URL은 제공되지 않았다.
- `google/artemis`는 화면에 보인 문자열이다. 실제 저장소 URL, 소유 관계와 배포 상태를 확인하지 못했으므로 URL로 확장하지 않는다.
- 보충 학습: Android 공식 testing 문서 — https://developer.android.com/training/testing (Artemis 또는 28%의 근거가 아님).
