---
date: 2026-12-18
tags: [tech]
type: tech-tool-study
status: draft
---

# 차트 수치의 출처 추적

> **한 줄 정의**: 차트 수치의 출처 추적(Data Provenance)은 각 데이터 포인트를 원자료의 위치, 지표 정의, 집계 조건, 계산 과정에 연결해 값의 의미와 재현 가능성을 확인하는 방법이다.

## Overview

소상공인용 AI 회계 패키지 출시 검토 시연에서 재무·회계 분야 AI 사용률은 직원 1~4명 기업이 **5.9%**, 직원 250명 이상 기업이 **20.5%**로 표시됐다. 영상 00:22~00:27의 5.9% 근거 표에는 기업 규모 기준, 조사 기간, 미국 인구조사국 출처 링크가 표시된다. 제공 자료에는 실제 조사 기간과 링크 URL이 빠져 있으며, 20.5%에 같은 수준의 근거 연결이 시연됐는지는 미확인이다.

두 표시값의 차는 **14.6%p**다. 규모별 사용률 격차로 해석하려면 지표 정의, 조사 기간, 분모 기준의 일치 여부를 확인해야 한다. 시연에서는 출시를 권고했으며, 구매 의향과 도입 장벽을 판단하려면 별도 근거가 필요하다.

시연은 Claude 설정의 Skills 메뉴에서 스킬을 업로드하는 경로를 보여준다. 차트 포인트마다 근거 표를 연결하고 출처가 빠진 값은 물음표로 표시한다. 실습에서는 근거를 Provenance Registry에 기록하고 파생값의 입력 ID와 계산식을 Data Lineage로 남긴다.

## Learning Path

- [ ] [[tech/data/chart-data-provenance/01-overview|Overview]]에서 시연에서 확인한 사항과 검증에 필요한 항목을 읽는다.
- [ ] [[tech/data/chart-data-provenance/02-ecosystem|Ecosystem]]에서 각주, 부록, 포인트 연결, 파이프라인을 비교한다.
- [ ] [[tech/data/chart-data-provenance/03-references|References]]에서 시연 근거와 보충 자료를 확인한다.
- [ ] [[tech/data/chart-data-provenance/04-learning/01-getting-started|시작하기]]에서 두 값의 근거 표를 만들고 차이를 검산한다.
- [ ] [[tech/data/chart-data-provenance/04-learning/02-deep-dive|심화 실습]]에서 Data Lineage와 누락 표시를 테스트한다.
- [ ] [[tech/data/chart-data-provenance/05-projects|Projects]]에서 출시 검토용 근거 부록과 생성 전 점검을 설계한다.
- [ ] [[tech/data/chart-data-provenance/cheatsheet|Cheatsheet]]로 배포 전에 필수 항목을 확인한다.

## When To Use

- 여러 조사나 집계표에서 가져온 수치를 한 차트에 배치할 때
- 규모별 격차처럼 입력값이 바뀌면 다시 계산해야 하는 수치를 인용할 때
- 슬라이드 또는 PDF의 수치를 검토자가 원표까지 추적해야 할 때

## When Not To Use

- 동일한 표에서 가져온 단순 차트에 표 위치와 기간을 안내하는 각주만으로 검토가 끝날 때
- 구매 의향이나 도입 장벽을 평가할 때. 설문, 인터뷰, 구매 행동처럼 해당 질문에 직접 답하는 증거가 필요하다.

## Related Notes

- [[MOCs/Index]]
- [[MOCs/Data]]
- [[tech/data/dolt/README|Dolt]] · 원자료 스냅샷과 변경 이력을 관리할 때 참고한다.

## Sources

- 시연 수치와 화면 설명은 제공 dossier를 따른다. 영상 URL, 원표 URL, 실제 조사 기간은 미확인이다.
- Provenance 개념 보충 자료 · W3C PROV-DM <https://www.w3.org/TR/prov-dm/>
