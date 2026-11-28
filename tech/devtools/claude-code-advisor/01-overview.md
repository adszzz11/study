---
date: 2026-11-29
tags: [tech]
type: tech-tool-study
status: draft
---

# Overview: What / Why / 특징

## What

Claude Code에서 Sonnet이 코딩·구현을 수행하고 Opus advisor가 중요한 판단 시점에 조언하는 구성이다. `/advisor opus`는 advisor 설정 명령으로 소개되며, 주 실행 모델을 Sonnet에서 Opus로 변경하는 명령으로 설명되지 않는다.

## Why

영상은 모든 단계에서 Opus를 쓰는 대신 구현과 판단의 역할을 나누는 방식을 제안한다. 핵심 질문은 “어느 모델이 더 우수한가”보다 “Opus를 언제 참여시킬 것인가”다. 비용·응답 시간·정확도 측정이 없어 효과를 수치로 단정할 수 없다.

## 특징과 역할 구조

| 구성 요소 | 역할 |
|---|---|
| Sonnet | 코딩과 구현 |
| Opus advisor | 중요한 판단 시점의 조언 |
| advisor 설정 | Opus 조언 구성의 활성화·비활성화 |

영상이 제시한 활용 시점은 접근 방식 확정 전, 같은 오류 반복 시, 완료 선언 전이다. 이는 확인된 내부 자동 trigger 목록이 아니다.

## 확인 범위

- 확인됨: 영상에서 `/advisor opus` 설정 화면을 보여주고 `/advisor off`로 해제하는 방법을 안내한다는 dossier의 설명.
- 미확인: 개별 조언의 자동 호출 여부와 별도 요청 방법, session 간 설정 유지 여부.
- 미확인: 지원 버전·계정·권한, Opus에 전달되는 context, 코드 자동 반영 여부.
- 미확인: 비활성화 이후 진행 중인 조언 요청 처리.

설정 성공을 실제 검토 완료로 해석하지 않는다. 내부 아키텍처를 추정하는 사양서가 아니라 사용 흐름을 이해하는 노트다.

## Related Notes

- [[tech/devtools/claude-code-advisor/README|학습 경로로 돌아가기]]

## Sources

- 사용자 제공 dossier: Claude Code advisor 소개 영상의 수집 요약. 원본 영상 URL·게시일·Claude Code 버전은 제공되지 않았다.
- 출처 URL: 미제공. 따라서 링크를 기재할 수 없으며, 아래 설명은 공식 사양으로 검증된 내용이 아니다.
