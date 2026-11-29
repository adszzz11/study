---
date: 2026-11-29
tags: [tech]
type: tech-tool-study
status: draft
---

# 시작하기: 작은 평가 명세 만들기

## 1. 지표부터 정의하기

28%를 복원하려 하지 말고 직접 측정할 지표를 정의한다. 예를 들어 task별로 초기화 후 5회 실행한다면 분모는 고유 작업 수와 전체 실행 수로 구분한다. 5회는 실습용 예시이며 충분한 표본 규모라는 뜻은 아니다.

## 2. 성공 기준 고정하기

실습 작업 예시: 테스트용 앱에서 지정된 설정을 변경한다. 실제 지원 여부를 먼저 확인하고 실행 가능한 작업을 선택한다.

```yaml
# 평가 명세 예시 — Artemis 설정 파일이 아님
task_id: settings_01
goal: 지정된 설정값이 목표값과 일치
initial_state: 앱 데이터·권한·로그인·시작 화면 고정
success_check: 종료 상태에서 목표값을 별도로 확인
timeout_seconds: 120
retries: 0
human_intervention: disallowed
runs_per_task: 5
```

부분 성공은 별도 상태로 기록하며 성공 분자에 넣을지 미리 결정한다. 완료 메시지 출력 여부와 최종 상태 검증 결과를 별도 필드에 남긴다.

## 3. 실행과 로그

1. Android·앱·도구 버전, 기기, 화면, 네트워크, 옵션과 지시문을 기록한다.
2. 매 실행 전에 초기 상태로 되돌린다.
3. 시작 시각과 종료 시각, timeout 여부를 남긴다.
4. 독립적인 성공 판정을 수행한다.
5. action 수, 재시도, 사람 개입, 실패 원인과 비용을 저장한다.

```text
task_id,run_id,tool,option,environment,initial_state,prompt,declared_done,verified_success,elapsed_seconds,action_count,retries,human_intervention,timeout,failure_reason,cost
```

환경·초기 상태는 별도 명세 ID로 연결해도 된다. 테스트용 데이터로 수행하고 각 판정의 근거를 추적할 수 있게 남긴다.

## 4. 첫 결과 확인

- 성공 수와 전체 실행 수를 백분율과 함께 표시한다.
- 성공 실행의 시간과 실패·timeout 시간을 구분한다.
- 작업 수와 반복 실행 수를 따로 공개한다.
- 미확인 설정은 빈 추정값 대신 `unknown`으로 기록한다.

다음: [[tech/devtools/automation-performance-evaluation/04-learning/02-deep-dive|집계와 반복 실험]] · [[tech/devtools/automation-performance-evaluation/README|학습 경로]]

## Sources

- 사용자 제공 dossier: Artemis 저장소 화면·콘솔을 관찰한 영상 요약. 원본 영상 및 수집 자료 URL은 제공되지 않았다.
- `google/artemis`는 화면에 보인 문자열이다. 실제 저장소 URL, 소유 관계와 배포 상태를 확인하지 못했으므로 URL로 확장하지 않는다.
- 보충 학습: Android 공식 testing 문서 — https://developer.android.com/training/testing (Artemis 또는 28%의 근거가 아님).
