---
date: 2026-12-18
tags: [tech]
type: tech-tool-study
status: draft
---

# Frames Overview

## What

Frame은 사용자 소유의 선언적 파일로 관리하는 prompt prefix와 그 재사용 정책을 묶는다. 한 호출에서 쓰는 입력은 공통 prefix와 현재 요청·실행 상태 같은 동적 부분으로 나눌 수 있다. 여러 호출의 prefix가 같은 버전이라면, 렌더링된 바이트가 일치하는지 검사할 수 있다.

## Why

| 지표 | 단일 workspace 관측 결과 |
|---|---:|
| 관측 기간 | 2026년 7~11월 |
| 모델 호출 | 206,753회 |
| 세션 | 14,022개 |
| Cache에서 제공된 token / 전체 prompt token | 89.9% |
| Cache write token / 전체 prompt token | 9.3% |
| Cache write spend / 전체 input spend | 54~68% |

코딩·생산성 agent harness를 쓰는 개발자 한 명의 관측이다. 높은 token 재사용률에서도 write가 입력 비용의 과반을 차지했다. 같은 재사용률이라도 큰 prefix를 얼마나 자주 다시 쓰는지, 어떤 단가가 적용되는지에 따라 지출은 달라진다. 초록에는 54~68% 범위의 산정 방식과 Frames 도입 후 실측 절감률이 제시되지 않는다.

## 핵심 특징

| 논문에서 제안한 구성 | 적용 시 확인할 점 |
|---|---|
| Named, versioned prefix | 같은 버전의 렌더링 바이트를 비교한다. 공백과 직렬화 순서도 결과에 영향을 준다. |
| Sharing and lifetime policy | 공유할 수 있는 호출의 범위와 재사용을 허용하는 기간을 기록한다. 참여자나 권한에 따라 달라지는 내용은 공유 경계에 반영한다. |
| Per-call cost and reset ledger | Frame 버전별 write 비용을 집계하고, 근거가 있는 reset 원인과 원인을 알 수 없는 사례를 구별한다. |
| Replay evaluation | 호출 순서와 간격을 보존한 채 동일한 가격 가정으로 현행 정책과 후보 정책을 비교한다. |

설계에서는 Frame에 선언한 정책과 provider가 호출마다 보고한 cache 결과를 함께 남긴다. 예를 들어 Frame의 수명이 남아 있어도 provider에서 재사용이 관측되지 않을 수 있다. 원인을 확인할 근거가 있으면 ledger에 남긴다. 선언 파일 schema와 provider별 cache 동작은 실습에서 사용하는 환경에 맞춰 정한다.

[[tech/ai/agent-prompt-cache-frames/README|학습 경로]]

## Sources

- [arXiv 초록](https://arxiv.org/abs/2612.25352)
