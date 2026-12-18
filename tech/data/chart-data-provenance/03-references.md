---
date: 2026-12-18
tags: [tech]
type: tech-tool-study
status: draft
---

# References

[[tech/data/chart-data-provenance/README|차트 수치의 출처 추적]]

## 시연 근거

| 확인 대상 | dossier에서 확인할 수 있는 내용 | 추가 확인 항목 |
|---|---|---|
| 5.9% | 00:22~00:27에 직원 1~4명 기업의 근거 표와 미국 인구조사국 링크가 표시됨 | 실제 URL, 조사 기간, 원표 셀, 원자료 값, 지표·분모 정의 |
| 20.5% | 직원 250명 이상 기업의 표시값 | 근거 표 연결 여부, 발행 기관, 원표 셀, 지표·분모 정의, 조사 기간 |
| 출시 권고 | 시연 발표 자료가 출시를 권고함 | 구매 의향과 도입 장벽을 뒷받침하는 별도 근거 |

## 원자료를 확보하면 확인할 순서

1. 영상의 근거 링크나 발표 자료 원본에서 URL을 확보한다.
2. 발행 자료의 표·행·열, 개정판 또는 스냅샷, 조사 기간을 기록한다.
3. 표의 주석이나 조사 방법 문서에서 지표 정의, 모집단, 분모 기준을 읽고 근거 표에 옮긴다.
4. 원자료 값과 표시값을 대조하고 반올림 규칙을 기록한다.

## Sources

- 제공 dossier · 시연 영상과 미국 인구조사국 원표의 URL은 미확인이다.
- W3C PROV-DM · Entity와 Activity, Derivation으로 데이터와 변환 관계를 모델링하는 표준이다. <https://www.w3.org/TR/prov-dm/>
- W3C Data on the Web Best Practices · 데이터의 provenance와 버전 정보를 제공하는 방법을 설명한다. <https://www.w3.org/TR/dwbp/>
