---
date: 2026-12-23
tags: [tech]
type: tech-tool-study
status: draft
---

# unrefuse Projects

[[tech/devtools/coding-agent-refusal-routing/README|학습 경로]]로 돌아가기

## Over-refusal 회귀 테스트 세트

공개 코드 설명, 문서 요약, 일반적인 오류 분석 요청을 모은다. 각 요청에 기대 결과를 한 줄로 적고, provider 중단 신호, regex 선별, 분류 모델 판정, 전환 후 작업 성공 여부를 별도 열에 기록한다. 사람이 붙인 라벨과 분류 결과를 대조하면 감지 오류를 찾을 수 있고, 기대 결과와 최종 답변을 대조하면 전환 효과를 확인할 수 있다.

## Provider 전환 비용 비교

같은 작업을 비민감한 짧은 컨텍스트와 긴 컨텍스트로 실행한다. 실제 전환이 일어날 때마다 선택 화면의 비용 추정치, provider, 재전송 횟수, 최종 성공 여부를 기록한다. 결과를 비교해 추가 fallback에 드는 비용과 작업 완료 여부를 함께 평가한다.

## Claude Code 세션에서 외부 답변 활용

공개 코드에 대한 설명이나 오류 원인 가설을 `/elsewhere`로 요청한다. 텍스트 답변에서 확인할 가설을 골라 tools를 사용할 수 있는 세션에서 수정하고, 작업 트리 diff와 테스트 결과로 검증한다.

## Sources

- [unrefuse README](https://github.com/day50-dev/unrefuse/blob/17ba4f4a930d2c33b366651cf21b79ceceabc2a9/README.md)
- [CONTRIBUTING](https://github.com/day50-dev/unrefuse/blob/17ba4f4a930d2c33b366651cf21b79ceceabc2a9/CONTRIBUTING.md)
