---
date: 2026-11-29
tags: [tech]
type: tech-tool-study
status: draft
---

# Sonnet 코딩과 Opus advisor의 역할 분담

> **한 줄 정의**: Sonnet이 코딩을 수행하고 중요한 판단 시점에 Opus의 조언을 활용하도록 실행과 자문을 나누는 Claude Code 작업 구성이다.

## Overview

핵심은 코드를 작성하는 **실행**과 접근·원인·완료를 결정하는 **판단**을 구분하는 것이다. 제공 dossier의 영상 설명은 `/advisor opus`로 advisor를 설정하고 `/advisor off`로 해제하며, 다음 세 시점에 자문을 권한다.

- 접근 방식을 확정하기 전
- 같은 오류가 반복될 때
- 작업 완료를 선언하기 전

이 노트는 제공 자료의 요약과 이를 확장한 실습안이다. 내부 호출 구조, 자동 호출 조건, context 공유 범위, 지원 버전·계정·과금 조건은 확인되지 않았다. 비용·속도·정확도 개선도 측정된 사실이 아니다.

## Learning Path

- [ ] [[tech/ai/sonnet-opus-role-split/01-overview|Overview: 정의와 특징]]
- [ ] [[tech/ai/sonnet-opus-role-split/02-ecosystem|Ecosystem: 역할 구성 비교]]
- [ ] [[tech/ai/sonnet-opus-role-split/03-references|References: 근거와 한계]]
- [ ] [[tech/ai/sonnet-opus-role-split/04-learning/01-getting-started|시작하기]]
- [ ] [[tech/ai/sonnet-opus-role-split/04-learning/02-deep-dive|심화 학습]]
- [ ] [[tech/ai/sonnet-opus-role-split/05-projects|Projects: 실전 적용]]
- [ ] [[tech/ai/sonnet-opus-role-split/cheatsheet|Cheatsheet: 빠른 참조]]

## When To Use

- 구현 전 접근의 전제와 대안을 점검하고 싶을 때
- 반복 수정이 새로운 증거를 만들지 못해 원인 가설을 재검토할 때
- 완료 선언 전에 요구사항과 검증 근거의 빈틈을 확인할 때

## When Not To Use

- advisor 지원 여부를 확인하지 않은 환경에서 명령 동작을 전제로 작업할 때
- 조언을 테스트·재현·검증의 대체물로 사용하려 할 때
- 측정 없이 비용 절감이나 품질 향상을 보장해야 할 때

## Related Notes

- [[MOCs/Index]]
- [[MOCs/AI]]
- [[tech/ai/sonnet-opus-role-split/01-overview|관련 tech 노트: 실행과 자문의 구분]]

현재 작업 공간에는 기존 vault 노트가 없어 외부 관련 tech 노트의 존재를 확인하지 못했다. 위 tech 링크는 이 폴더에서 생성한 노트다. 필수 MOC 링크의 대상 파일은 이 작업에서 생성하거나 수정하지 않는다.

## Sources

- 사용자 제공 dossier: Sonnet 코딩과 Opus advisor의 역할 분담. 원본 영상 URL과 수집 날짜는 제공되지 않았다.
- 출처 URL: 미제공. 확인되지 않은 영상 주소나 공식 문서 URL을 대신 기재하지 않는다.
