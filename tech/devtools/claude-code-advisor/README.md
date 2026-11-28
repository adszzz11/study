---
date: 2026-11-29
tags: [tech]
type: tech-tool-study
status: draft
---

# Claude Code의 Opus advisor 활성화·비활성화와 Sonnet 협업 방식

> **한 줄 정의**: Claude Code에서 Sonnet이 코딩하는 동안 Opus를 advisor로 설정하고, `/advisor opus`와 `/advisor off`로 조언 구성을 켜고 끄는 방식이다.

## Overview

Sonnet은 구현을 맡고 Opus advisor는 중요한 판단 시점에 조언하는 역할 분담이다. 모델을 단순히 교체하는 방식으로 설명되지 않는다.

| 명령 | 자료에서 확인되는 의미 |
|---|---|
| `/advisor opus` | advisor를 Opus로 설정 |
| `/advisor off` | advisor 비활성화 |

설정 활성화와 실제 조언 수신은 별개다. 자동 호출 조건, 설정 유지 범위, 지원 버전은 자료에서 확인되지 않았다. 비용 절감이나 품질 향상도 측정 근거가 없다.

## Learning Path

- [ ] [[tech/devtools/claude-code-advisor/01-overview|Overview]] — 역할과 확인 범위 이해
- [ ] [[tech/devtools/claude-code-advisor/02-ecosystem|Ecosystem]] — 모델 활용 방식 비교
- [ ] [[tech/devtools/claude-code-advisor/03-references|References]] — 출처와 검증 한계 확인
- [ ] [[tech/devtools/claude-code-advisor/04-learning/01-getting-started|시작하기]] — 설정과 해제 확인
- [ ] [[tech/devtools/claude-code-advisor/04-learning/02-deep-dive|심화 학습]] — 세 가지 판단 시점과 조언 반영 기록
- [ ] [[tech/devtools/claude-code-advisor/05-projects|Projects]] — 작은 작업에 적용
- [ ] [[tech/devtools/claude-code-advisor/cheatsheet|Cheatsheet]] — 명령과 주의점 빠르게 확인

## When To Use

- 접근 방식을 확정하기 전에 구현 방향을 검토할 때.
- 같은 오류가 반복되어 기존 접근을 재검토할 때.
- 완료 선언 전에 요구사항과 미해결 항목을 확인할 때.

## When Not To Use

- advisor 설정만으로 모든 변경이 자동 검토됐다는 보장이 필요할 때.
- 지원 버전·호출 방식·비용 효과가 검증된 운영 사양이 필요할 때: 추가 확인이 우선이다.
- 조언 수신만으로 테스트와 결과 확인을 대체하려 할 때.

## Related Notes

- [[MOCs/Index]]
- [[MOCs/Devtools]]
- [[tech/devtools/claude-code-advisor/01-overview|Claude Code advisor 역할과 특징]] — 관련 tech 개요 노트.

## Sources

- 사용자 제공 dossier: Claude Code advisor 소개 영상의 수집 요약. 원본 영상 URL·게시일·Claude Code 버전은 제공되지 않았다.
- 출처 URL: 미제공. 따라서 링크를 기재할 수 없으며, 아래 설명은 공식 사양으로 검증된 내용이 아니다.
