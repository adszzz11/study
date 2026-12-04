---
date: 2026-12-05
tags: [tech]
type: tech-tool-study
status: draft
---

# References

[[tech/ai/skilltide-skill-evolution/README|학습 경로]]

## 논문

**SKILLTIDE: Managing the Tencent Machine Learning Platform Agent with Evolving Skills** · Xiaokai Zhou 외 10명, arXiv:2612.04441, 2026-12-02 제출. https://arxiv.org/abs/2612.04441

## 초록에 보고된 운영 결과

| 지표 | 보고값 | 관측 범위 |
|---|---|---|
| 배포 규모 | 월간 활성 사용자 1,277명, 30개 팀 | 6개월 배포 |
| Skill 관련 결함이 있는 작업 비율 | 15.29% → 3.05%, 12.24%p 감소 | 최근 3개월 |
| 결함 없이 처리된 작업 비율 | 68.75% → 89.19%, 20.44%p 증가 | 같은 기간에 6주 이내 도달, 이후 87% 초과 유지 |
| 평균 repair effort | 89.8% 감소 | 엔지니어 10명이 참여한 1주 비교 |
| 운영에서 확인된 수리율 | 97% 초과 | 초록의 production-confirmed repair rate |

Skill 관련 결함률은 Skill에 귀속된 결함을 집계한다. 무결함 처리율은 어떤 결함도 관찰되지 않은 작업을 집계하므로 두 비율은 합해서 100%가 되는 지표가 아니다. 초록에는 전체 작업 건수와 팀별 분포, repair effort의 단위와 비교군 구성, 수리율의 구체적인 분모, 동기간의 다른 변경이 제시되지 않는다. 팀별 효과와 관측된 변화의 인과적 귀속을 평가하려면 이 정보가 필요하다.

## Sources

- arXiv 초록 · https://arxiv.org/abs/2612.04441
- 버전 고정 링크 · https://arxiv.org/abs/2612.04441v1
