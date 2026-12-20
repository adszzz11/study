---
date: 2026-11-07
tags: [tech]
type: tech-tool-study
status: draft
---

# Moral Deskilling — AI가 의사결정자의 윤리적 판단 역량을 약화시키는 방식

> **한 줄 정의**: **Moral deskilling**은 AI가 매개하는 의사결정을 반복하면서 사람이 윤리적 쟁점을 알아차리고, 이해관계자에게 미치는 영향을 살피고, 자신의 판단 근거를 재검토하는 역량이 점진적으로 약해지는 현상이다.

## Overview

AI 추천은 담당자의 주의와 증거 수집 방식에도 영향을 준다. 예를 들어 조달 화면에 가격과 납기만 표시되고 공급업체와 직접 대화하는 기회도 줄면, 노동 조건과 지역사회 영향을 승인 전에 발견하기 어려워진다. 검토를 설계할 때는 담당자가 추천을 보기 전에 어떤 근거로 판단할 수 있는지, 점수 밖의 정보를 어디에서 구하는지, 피해가 드러나면 누가 결정을 중단하고 시정하는지 살핀다.

## Learning Path

- [ ] [[tech/ai/moral-deskilling/01-overview|Overview]]에서 현장 사례와 네 가지 메커니즘을 읽는다.
- [ ] [[tech/ai/moral-deskilling/02-ecosystem|Ecosystem]]에서 공정성 감사와 사람의 감독 방식을 비교한다.
- [ ] [[tech/ai/moral-deskilling/03-references|References]]에서 기사와 연구 설명의 근거 범위를 확인한다.
- [ ] [[tech/ai/moral-deskilling/04-learning/01-getting-started|시작하기]]에서 대리변수와 독립 검토를 실습한다.
- [ ] [[tech/ai/moral-deskilling/04-learning/02-deep-dive|심화 실습]]에서 반대 증거 검토와 피해 시정 절차를 시험한다.
- [ ] [[tech/ai/moral-deskilling/05-projects|Projects]]에서 운영 도구와 역량 평가를 설계한다.
- [ ] [[tech/ai/moral-deskilling/cheatsheet|Cheatsheet]]를 사용해 실제 검토 절차를 점검한다.

## When To Use

- 조달, 복지, 의료 선별처럼 반복되는 AI 지원 결정이 개인이나 집단에 실질적인 영향을 줄 때.
- 사람이 최종 승인하는 과정에서 독립적인 판단, 중단 권한, 시정 책임이 작동하는지 확인할 때.
- AI 도입 전후에 담당자가 이해관계자와 누락된 증거를 찾아내는 능력을 점검할 때.

## When Not To Use

- 단일 출력의 사실 오류가 질문이라면 해당 출력의 근거와 원자료를 직접 대조한다.
- 집단별 선별 오류나 대리변수의 영향이 질문이라면 model fairness audit으로 측정한다.
- 특정 사건의 위법성이나 배상 책임을 판단할 때는 관련 법령과 사건 기록을 검토한다.

## Related Notes

- [[MOCs/Index]]
- [[MOCs/AI]]
- [[tech/ai/agent-orchestration/README|Agent Orchestration]] — 에이전트 작업 흐름에서 human-in-the-loop를 살펴볼 때 참고한다.

## Sources

- [Moral Deskilling: How AI Quietly Weakens the People Who Decide — SmarterArticles](https://smarterarticles.co.uk/moral-deskilling-how-ai-quietly-weakens-the-people-who-decide)
