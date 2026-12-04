---
date: 2026-12-04
tags: [tech]
type: tech-tool-study
status: draft
---

# Ecosystem

[[tech/ai/stock-research-harness-7434aaa6/README|AXLABS 주식 리서치 하네스]]

## 작업 단계별 비교

| 도구 | 소개 자료에 나온 역할 | 적용 범위 |
| --- | --- | --- |
| AXLABS 주식 리서치 하네스 | 조사 배정, 리스크 검토, 한국어 리포트, 계좌 맥락, 위키·방송 | 여러 자료와 분석을 연결해 반복 가능한 리포트를 만들 때 |
| OpenBB | 공개 Nasdaq 일봉과 SEC 공시 수집 | 시세와 공시 입력을 함께 모을 때 |
| TradingAgents | 전용 모델 키로 상승·하락 논지와 위험을 토론 | 상반된 투자 논지를 대조할 때 |
| AI Hedge Fund | 가상 자금의 체결, 현금, 보유 수량 추적 | 모의 포트폴리오 상태를 확인할 때 |
| Anthropic Financial Services | 실적 리뷰, DCF, 비교기업 평가 스킬 | 기업 실적과 가치평가에 집중할 때 |
| yfinance | 미국 주식, 연속선물, 환율 일봉 | 미국 시장 중심의 일봉 입력이 필요할 때 |
| FinanceDataReader | 국내 주식과 지수 일봉 | 국내 종목 및 비교 지수의 일봉 입력이 필요할 때 |
| quantstats · TA-Lib · PyPortfolioOpt · qlib | 성과지표, 기술지표 4종, 비중 계산, 모멘텀·변동성 순위의 계산법 참고 | 하네스에 일부 구현된 계산의 범위를 파악할 때 |

## 도입 기준

AXLABS는 라이선스, 주문 위험, 유지보수, 적합성, 검증 가능성으로 오픈소스 28개를 평가했다고 밝힌다. 6개는 직접 연결했고 4개는 계산법 일부를 구현했으며, 13개는 설계를 참고하고 5개는 제외했다. 소개 자료의 평가는 하네스 도입 적합성에 관한 것으로, 정확도·속도·비용의 비교 측정 결과는 제시돼 있지 않다.

## Sources

- [AXLABS 주식 리서치 하네스](https://axlabs-stock-harness.onpod.ai/)
