---
date: 2026-12-18
tags: [tech]
type: tech-tool-study
status: draft
---

# 시작하기

[[tech/data/firm-size-statistics-visualization/README|학습 경로로 돌아가기]]

## 두 표시값을 CSV로 기록하기

`value`는 0~100 척도의 숫자로 저장한다. 빈 필드는 미확인 상태를 뜻한다. 기관명은 영상 요약에서 확인할 수 있었던 행에만 적는다.

```csv
record_id,metric,firm_size_band,value,unit,survey_period,source_url,source_org,source_status
A,재무·회계 분야 AI 사용률,직원 1~4명,5.9,%,,,미국 인구조사국,unverified
B,재무·회계 분야 AI 사용률,직원 250명 이상,20.5,%,,,,unverified
```

## 차이 읽기

```text
20.5% − 5.9% = 14.6%p
```

퍼센트포인트는 두 비율의 차이를 나타내는 단위다. 이 실습에서는 **시연 표시값 차이 14.6%p**로 적는다. 원자료를 확보하면 조사 기간, 모집단, 분모 정의와 지표 정의를 대조한 뒤 통계 비교 문구를 작성한다.

## 차트 초안 만들기

1. 직원 수 구간 두 개를 범주 축에 배치하고 막대의 수치 축은 0%에서 시작한다.
2. 막대에 A·B와 값 라벨을 붙이고, 같은 ID의 근거 행을 옆에 둔다.
3. 두 행에 출처 미확인을 표시한다. 영상 설명에서 기관명만 확인된 A에는 기관명과 URL 미확보 상태를 함께 적는다.
