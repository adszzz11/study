---
date: 2026-12-01
tags: [tech]
type: tech-tool-study
status: draft
---

# 시작하기

## 작업 대상과 조건부터 표시하기

짧은 작업 절차를 고르고 각 단계에서 작업자, 동작, 대상, 조건, 순서를 표시한다. `it`이나 `this`가 가리키는 후보가 둘 이상이면 도면이나 앞 단계로 대상을 확인한다.

```text
If it is damaged, replace it after you remove the cover.
```

이 문장만으로는 무엇을 교체하는지, 손상 여부를 덮개 제거 전후 어느 시점에 검사하는지 확정하기 어렵다. 실습에서는 기술 책임자가 **덮개를 먼저 제거하고 개스킷을 검사한 뒤 손상된 경우에만 교체한다**고 확인했다고 가정한다.

```text
1. Remove the cover.
2. Examine the gasket for damage.
3. If the gasket is damaged, replace the gasket.
```

## 원문 대조

- [ ] 손상 판단과 교체가 모두 같은 개스킷을 가리키는가?
- [ ] 덮개 제거와 검사 순서가 기술 책임자가 확인한 순서와 일치하는가?
- [ ] 교체 조건과 원문의 수치·단위가 그대로 유지됐는가?

자체 작성한 모호성 분석 예시다. 영문 어휘와 표현의 STE 허용 여부는 적용 판본에서 확인한다.

## Related Notes

- [[tech/devtools/asd-ste-100/README|ASD-STE-100 학습 경로]]

## Sources

- [ASD-STE100 공식 사이트](https://www.asd-ste100.org/)
- 원문에서 확인할 항목은 [[tech/devtools/asd-ste-100/03-references|References]]에 정리했다.
