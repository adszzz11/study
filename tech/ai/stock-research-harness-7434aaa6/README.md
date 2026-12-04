---
date: 2026-12-04
tags: [tech]
type: tech-tool-study
status: draft
---

# AXLABS 주식 리서치 하네스

> **한 줄 정의**: Codex와 Claude Code에서 전문 에이전트의 조사·반론·검증·편집을 조율해, 공개 자료와 선택적으로 연결한 토스증권 계좌를 바탕으로 한국어 투자 리서치 리포트를 만드는 오픈소스 하네스.

## Overview

주식 리서치에서는 정규장 종가와 장외 조회가를 구분하고, 애널리스트 목표가에 평가 기간을 붙여야 같은 숫자처럼 비교하는 일을 피할 수 있다. AXLABS는 자료 수집, 가치평가, 매매 조건 설계, 리스크 검토를 역할별로 나누고 리포트에 결론과 재검토 조건을 함께 남긴다. 제공 자료에 소개된 v2.13.0은 MIT 라이선스이며 에이전트 34개, 스킬 38개, 리포트 15종을 제공한다.

공개 공시와 시장 자료로 기업·산업 조사를 시작할 수 있다. 조회 전용 토스증권 Open API를 연결하면 보유 비중, 수익률, 매수 가능 금액, 계좌 수수료율을 판단에 반영할 수 있다. 소개 자료는 키와 계좌 정보를 로컬에 보관하고 공유 리포트에서 계좌 정보를 제외한다고 설명한다.

## Learning Path

- [ ] [[tech/ai/stock-research-harness-7434aaa6/01-overview|Overview]]에서 조사·반론·검증 역할과 ANT 사례를 읽는다.
- [ ] [[tech/ai/stock-research-harness-7434aaa6/02-ecosystem|Ecosystem]]에서 데이터 수집·가치평가·모의투자 도구를 비교한다.
- [ ] [[tech/ai/stock-research-harness-7434aaa6/03-references|References]]에서 기능 설명, 샘플, 실습 명령의 근거 범위를 확인한다.
- [ ] [[tech/ai/stock-research-harness-7434aaa6/04-learning/01-getting-started|시작하기]]에서 공개 자료만으로 한 장짜리 리포트를 만든다.
- [ ] [[tech/ai/stock-research-harness-7434aaa6/04-learning/02-deep-dive|심화 실습]]에서 가정을 바꿔 보고 계좌 연결 전후와 출력 형식을 비교한다.
- [ ] [[tech/ai/stock-research-harness-7434aaa6/05-projects|Projects]]에서 반복 조사, 포트폴리오 점검, 백테스트 중 하나를 실습한다.
- [ ] [[tech/ai/stock-research-harness-7434aaa6/cheatsheet|Cheatsheet]]로 명령과 리포트 검토 항목을 확인한다.

## When To Use

- 실적과 시장 시세를 같은 기준일로 정리하고, 출처를 다시 열어 확인해야 할 때
- 가치평가의 가정을 바꿔 보고, 반대 근거와 결론을 바꿀 조건을 한 문서에 정리할 때
- 종목별 리포트를 누적해 직전 실적 이후 무엇이 달라졌는지 비교할 때

## When Not To Use

- 실시간 체결이나 자동 주문이 필요할 때. 토스증권 연결은 조회 전용이며, 산출물은 리서치와 조건 알림이다.
- 독립 모델이나 독립 데이터로 재현한 교차 검증이 필수일 때. 소개 자료에서 확인되는 검증은 역할 분리까지다.
- 일봉 수집이나 기술지표 계산 하나만 필요할 때. 해당 작업을 맡는 데이터 도구나 계산 라이브러리만으로 처리할 수 있다.

## Related Notes

- [[MOCs/Index]]
- [[MOCs/AI]]
- [[tech/ai/codex/README|Codex]]
- [[tech/ai/claude-trading-tools/README|Claude 기반 TradingView MCP와 Trading Skills]]

## Sources

- [AXLABS 주식 리서치 하네스](https://axlabs-stock-harness.onpod.ai/)
