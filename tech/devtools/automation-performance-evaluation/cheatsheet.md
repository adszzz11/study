---
date: 2026-11-29
tags: [tech]
type: tech-tool-study
status: draft
---

# Cheatsheet

## 28%를 보기 전에

- [ ] 무엇의 비율인지 분자·분모·집계 단위를 확인했다.
- [ ] task 성공과 action 성공을 구분했다.
- [ ] 작업 수, 실행 수, 성공 판정과 부분 성공 처리가 공개됐다.
- [ ] 비교 대상·설정·환경·timeout·재시도·개입 정책이 공개됐다.

위 조건을 모르면 **“지표와 조건이 미확인된 28%”**로 기록한다.

## 평가 전

- [ ] 동일 작업·난도·앱 비중
- [ ] 앱 데이터·로그인·권한·시작 화면 초기화
- [ ] Android·앱·도구 버전, 기기/emulator, 화면·네트워크 기록
- [ ] 옵션 실제 설정과 지시문 기록
- [ ] 독립적 성공 판정과 반복 횟수 확정

## 평가 후

- [ ] 성공 수 / 실행 수, 고유 작업 수 공개
- [ ] Macro/Micro 집계 방식과 작업별 결과 공개
- [ ] 성공·실패 시간과 timeout 수 분리
- [ ] 개입·재시도·실패 비용 포함 범위 표시
- [ ] 원시 로그와 판정 근거 연결
- [ ] 0 성공 시 Cost per success는 계산 불가로 표시

```text
Run success rate = 성공 실행 수 / 전체 실행 수
Intervention rate = 개입 실행 수 / 전체 실행 수
Cost per success = 실패·재시도 포함 총비용 / 성공 실행 수
```

분모가 0이면 비율을 계산하지 않는다. 고유 작업 단위 성공률을 쓸 경우 반복 실행을 작업 성공으로 환산하는 규칙을 별도로 정의한다.

## 피해야 할 해석

| 표시 | 허용되지 않는 추론 |
|---|---|
| 28% | 성공률·정확도·향상률·시간 절감률로 단정 |
| Flash / Pro | 빠름 / 정확함으로 단정 |
| Python | 전체 구현이나 평가 기능으로 단정 |
| 별·포크 | 사용자 수·성능·도입 규모로 환산 |
| Android 화면 | 연결·실행 성공으로 단정 |

이동: [[tech/devtools/automation-performance-evaluation/README|학습 경로]] · [[tech/devtools/automation-performance-evaluation/03-references|근거와 미확인 자료]]

## Sources

- 사용자 제공 dossier: Artemis 저장소 화면·콘솔을 관찰한 영상 요약. 원본 영상 및 수집 자료 URL은 제공되지 않았다.
- `google/artemis`는 화면에 보인 문자열이다. 실제 저장소 URL, 소유 관계와 배포 상태를 확인하지 못했으므로 URL로 확장하지 않는다.
- 보충 학습: Android 공식 testing 문서 — https://developer.android.com/training/testing (Artemis 또는 28%의 근거가 아님).
