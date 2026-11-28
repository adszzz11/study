---
date: 2026-11-29
tags: [tech]
type: tech-tool-study
status: draft
---

# Overview: What / Why / 특징

## What

Sonnet이 코딩을 수행하고 Opus는 중요한 판단 시점에 Advisor 역할을 맡는 구성이다. 모든 단계에서 Opus를 사용하는 방식과 모델의 역할 및 사용 범위가 다르다.

## Why

실행이 진행된다는 사실만으로 방향이 적절하거나 완료 조건이 충족됐다고 볼 수 없다. 세 판단 지점은 각각 방향 선택, 실패 원인 재평가, 종료 판단을 다룬다.

- 접근 확정 전: 아직 바꿀 수 있는 대안을 비교한다.
- 오류 반복 시: 수정 이력이 뒷받침하는 가설인지 다시 살핀다.
- 완료 선언 전: 요구사항과 검증 증거를 대조한다.

## 역할 구성

| 구성 요소 | 자료에서 확인되는 역할 | 한계 |
|---|---|---|
| Sonnet | 코딩 작업 수행 | 세부 실행 과정 미제공 |
| Opus | 중요 판단에 조언 | 조언 반영 방식 미제공 |
| `/advisor opus` | Advisor를 Opus로 설정 | 적용 버전·현재 지원 여부 미확인 |
| `/advisor off` | Advisor 비활성화 | 최적 비활성화 시점 미제공 |

## 설정과 판단의 구분

설정 명령과 조언을 활용할 판단 지점은 별개다. 설정 이후 시스템이 세 시점을 자동 인식하는지, 어떤 대화나 코드가 전달되는지, 내부 API가 어떻게 구성되는지는 자료에 없다. 이 역할 설명을 자동 orchestration 아키텍처로 확대 해석하지 않는다.

Advisor의 동의는 접근의 정답을 보장하지 않는다. 새 원인 설명은 검증 전에는 가설이며, 완료 검토 의견은 테스트 결과 자체가 아니다.

## Related Notes

- [[tech/ai/advisor-decision-points/README|학습 진입점]]
- [[tech/ai/advisor-decision-points/03-references|근거와 확인 한계]]

## Sources

- 사용자 제공 dossier: 영상 내용을 정리한 수집 자료. 원문 URL, 영상 제목, 게시일 및 Claude Code 적용 버전은 제공되지 않았다.
- 출처 URL: 미제공. 검증되지 않은 URL을 대신 기재하지 않는다.
