---
date: 2026-11-29
tags: [tech]
type: tech-tool-study
status: draft
---

# Fleetlayer Projects

## 프로젝트 1: 두 머신의 작업 완료 알림

- **문제:** 서버의 작업 완료를 노트북 세션이 놓친다.
- **구현 범위:** 두 node와 작업 세션을 연결하고 `tab@node`로 메시지를 보낸다.
- **완료 기준:** 수신 확인, 잘못된 주소·종료 세션의 동작 기록, 허용되지 않은 sender의 결과 확인.
- **평가:** 수동 전달 단계가 줄었는지, 운영 설정 비용이 어느 정도인지 비교한다.

## 프로젝트 2: CI 실패를 원래 작성 세션으로 전달

- **문제:** 새 agent에 branch 문맥을 반복 설명한다.
- **구현 범위:** 테스트 repository에서 webhook routing을 검토한다. Branch-session 매핑과 fallback은 공식 설정을 확인한 뒤 구현한다.
- **완료 기준:** 의도한 세션 수신, 종료된 세션 처리, webhook 재전송 시 중복 동작 기록.
- **주의:** dossier는 매핑 방식이나 전달 보장 수준을 제공하지 않는다.

## 프로젝트 3: Mail과 infrastructure의 권한 분리

- **문제:** 외부 입력을 읽는 agent가 infra 권한까지 갖는다.
- **구현 범위:** 별도 Unix user와 node·key·policy로 테스트 역할을 나눈다. 가짜 email·secrets만 사용한다.
- **완료 기준:** 요약 메시지는 전달되지만 미허용 tool·session takeover·secrets 접근은 제한됨을 확인한다.
- **평가:** Outside-data 표시, approval, audit가 각각 무엇을 보여주는지 기록한다. Unix user 분리를 VM 격리로 보고하지 않는다.

## 프로젝트 4: Remote browser와 공통 Pages

- **문제:** 서버 agent가 로컬 browser나 계정별 artifact에 접근하기 어렵다.
- **구현 범위:** 테스트 browser를 원격 tool로 연결하고 plain folder 결과물의 Pages hosting을 평가한다.
- **완료 기준:** caller별 접근 차이, 공통 sign-in 접근 범위, 결과물 공개 범위 확인.
- **평가:** 재로그인·결과물 전달 비용과 새 운영 부담을 비교한다. Usage 표시와 자동 failover는 구분한다.

## 공통 산출물

- 구성도, 버전·OS, 허용/거부 표, 실패 재현 기록.
- 인증·backup·upgrade·상태 복구의 운영 담당과 절차.
- 도입 지속 여부: 해결한 반복 비용과 self-hosting 부담을 근거로 판단.

실험 순서는 [[tech/infra/fleetlayer-multi-machine-agents/04-learning/01-getting-started|시작하기]] → [[tech/infra/fleetlayer-multi-machine-agents/04-learning/02-deep-dive|Deep Dive]]를 따른다.

## Related Notes

- [[tech/infra/fleetlayer-multi-machine-agents/README|Fleetlayer 학습 진입점]]

## Sources

- https://fleetlayer.ai/ — 제공 dossier가 분석한 제품 설명의 출처. 이 노트에서는 원문 재조회나 실행 검증을 수행하지 않았다.
- 사용자 제공 dossier — 기능, 아키텍처, 제약의 직접 근거. Show HN의 정확한 discussion URL은 제공되지 않았다.
