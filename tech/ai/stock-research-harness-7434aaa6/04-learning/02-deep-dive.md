---
date: 2026-12-04
tags: [tech]
type: tech-tool-study
status: draft
---

# 심화 실습

[[tech/ai/stock-research-harness-7434aaa6/README|AXLABS 주식 리서치 하네스]]

## 관측값, 가정, 판단 조건

| 실습 | 확인할 결과 |
| --- | --- |
| `stock-source-evidence`로 주요 실적 수치 하나를 추적한다. | 공시 원문 URL, 항목, 회계 기간, 통화·단위를 리포트에서 확인할 수 있다. |
| `stock-valuation-scenarios`로 매출 가정과 비교기업 배수를 한 번에 하나씩 바꾼다. | 기준 시나리오와 변경 시나리오의 주당가치 차이 및 원인이 드러난다. |
| `stock-bull-bear-review`에서 가장 강한 반대 근거를 고른다. | 어느 증거가 나오면 결론을 다시 검토할지 한 문장으로 적을 수 있다. |

## 선택형 연결 전후 비교

프로젝트 루트에서 연결을 진단한다. 토스증권 조회 연결을 구성했다면 같은 종목과 기준일로 개인 화면을 열어 공개 리포트와 비교한다.

```sh
python3 harness/connectors.py doctor
python3 service/launch.py --personal
```

- 공개 공시에 근거한 기업 판단과 보유 비중·매수 가능 금액·계좌 수수료율이 바꾼 판단을 각각 기록한다.
- 공유본을 열어 계좌 ID, 보유 수량, 잔고, 수익률, 계좌 요율 같은 개인 정보가 빠져 있는지 확인한다.

## 출력 형식 대조

1. 같은 리포트에서 모바일 HTML과 A4 PDF를 만들고 핵심 수치, 기준일, 원문 URL이 일치하는지 확인한다.
2. 방송 실습에서는 아래 명령으로 출력 옵션을 조회한다. 대본과 자막의 숫자·단위·기준 시각을 원문과 대조한다.

   ```sh
   python3 harness/broadcast.py options
   ```

3. 기본 로컬 TTS와 외부 TTS 옵션의 데이터 경로를 확인한다. Typecast나 ElevenLabs를 선택하면 해설 문장이 서비스로 전송되고 비용이 발생한다.

## Sources

- [AXLABS 주식 리서치 하네스](https://axlabs-stock-harness.onpod.ai/)
