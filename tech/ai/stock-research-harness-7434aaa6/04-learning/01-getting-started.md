---
date: 2026-12-04
tags: [tech]
type: tech-tool-study
status: draft
---

# 시작하기

[[tech/ai/stock-research-harness-7434aaa6/README|AXLABS 주식 리서치 하네스]]

## 공개 자료로 리포트 한 장 만들기

1. 내려받은 프로젝트 폴더를 Codex에서 열고 프롬프트에 `$us-stock-research`를 사용한다. Claude Code로 실습하는 경우 프로젝트 루트에서 아래 명령을 실행한다.

   ```sh
   claude --plugin-dir ./claude/us-stock-team
   ```

2. 미국 주식 한 종목과 기준일을 정하고, 아래 프롬프트의 자리표시자를 채운다. 실행 환경을 비교할 때는 두 환경에 동일한 종목과 기준일을 입력한다.

   ```text
   <티커>를 <YYYY-MM-DD> 기준으로 공개 자료만 사용해 한국어 한 장 리포트로 조사해 줘.
   시세에는 거래 세션과 기준 시각, 실적에는 공시 기간과 원문 URL,
   애널리스트 목표가에는 발표일과 평가 기간을 기록해 줘.
   가치평가 가정, 가장 강한 반대 근거, 결론과 재검토 조건을 넣어 줘.
   ```

3. 리포트의 시세, 실적, 의견에서 항목을 하나씩 골라 원문을 연다. 가격 종류와 시간대, 실적 기간과 단위, 목표가 평가 기간을 대조한다. 원문을 찾지 못한 항목은 미확인으로 표시한다.
4. 결론을 바꿀 조건 하나를 골라 어느 지표를 언제 다시 확인할지 적는다.

소개 자료에서 Claude Code Marketplace 방식은 리서치를 지원한다. 백테스트·위키·토스증권 연결은 내려받은 프로젝트 폴더가 필요하다. 다음 실습은 [[tech/ai/stock-research-harness-7434aaa6/04-learning/02-deep-dive|심화 실습]]에서 이어간다.

## Sources

- [AXLABS 주식 리서치 하네스](https://axlabs-stock-harness.onpod.ai/)
