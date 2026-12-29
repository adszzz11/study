---
date: 2026-12-30
tags: [tech]
type: tech-tool-study
status: draft
---

# The Great De-skilling — AI Coding Agent와 개발자 기술 역량의 쇠퇴

> **한 줄 정의**: AI Coding Agent에 대한 지속적인 의존으로 개발자가 직접 설계·구현·디버깅하며 축적하던 기술적 숙련도와 시스템 이해력이 점진적으로 약화되는 현상.

## Overview

어제 Agent가 완성한 기능이 오늘 장애를 일으켰다. Agent를 쓸 수 없어도 어느 입력에서 문제가 생겼는지 재현하고 안전하게 고칠 수 있을까?

John McBride는 창업 과정에서 개발 속도가 빨라졌지만 자신이 만든 시스템의 세부 동작을 설명하기 어려워졌다고 쓴다. 이 노트에서는 **기능을 완성하는 능력과 그 기능을 독립적으로 고치는 능력**을 나누어 살펴본다.

원문은 개인의 비평 에세이다. 아래 학습 경로에서는 저자의 경험과 산업 전망을 구분하고, 작은 Retry 함수로 직접 판단하고 검증하는 연습을 한다.

## Learning Path

- [ ] [[tech/ai/ai-coding-deskilling/01-overview|Overview]] — 구현 경험이 지식으로 남는 과정을 그려 본다.
- [ ] [[tech/ai/ai-coding-deskilling/02-ecosystem|Ecosystem]] — 작업별로 Agent에게 맡길 범위를 정한다.
- [ ] [[tech/ai/ai-coding-deskilling/03-references|References]] — 경험담과 검증이 필요한 가설을 구별한다.
- [ ] [[tech/ai/ai-coding-deskilling/04-learning/01-getting-started|시작하기]] — 실패한 호출이 몇 번 반복될지 예측한다.
- [ ] [[tech/ai/ai-coding-deskilling/04-learning/02-deep-dive|Deep Dive]] — 중복 처리의 원인을 추적하고 복구 절차를 설계한다.
- [ ] [[tech/ai/ai-coding-deskilling/05-projects|Projects]] — 독립적인 재구현과 동료 인수인계를 시험한다.
- [ ] [[tech/ai/ai-coding-deskilling/cheatsheet|Cheatsheet]] — 다음 PR에서 검증 질문을 사용한다.

## When To Use

- 코드 리뷰에서 테스트 통과 여부는 알지만 실패 조건을 설명하기 어려울 때
- Junior에게 구현과 디버깅을 직접 연습할 기회를 배분할 때
- Agent 서비스 중단이나 Token 예산 소진에 대비해 복구 역량을 점검할 때

## When Not To Use

- Claude Code와 Codex의 가격이나 성능을 비교해 구매 결정을 내릴 때
- 산업 전체의 장애율이나 채용 변화에 대한 인과관계를 입증할 때
- Agent 사용량만으로 개인의 역량을 평가할 때

## Related Notes

- [[MOCs/Index]]
- [[MOCs/AI]]
- [[tech/ai/codex/README|Codex]]

## Sources

- John McBride, [The great de-skilling of tech workers](https://johncodes.com/archive/2026/12-29-im-angry/) (2026-12-29)
