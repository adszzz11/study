---
date: 2026-12-23
tags: [tech]
type: tech-tool-study
status: draft
---

# unrefuse 시작하기

[[tech/devtools/coding-agent-refusal-routing/README|학습 경로]]로 돌아가기

## 1. Upstream 테스트 실행

Node.js 24 이상이 필요하다. CONTRIBUTING에 따르면 TypeScript를 Node에서 직접 실행하며 별도 의존성 설치는 필요 없다.

```sh
git clone https://github.com/day50-dev/unrefuse
cd unrefuse
node --version
npm test
```

`test/fixtures/replies.ts`에서 `REFUSALS`와 `NOT_REFUSALS`를 비교한다. 거부 문구를 인용하면서 실제 요청에는 답변한 합성 예시를 하나 작성하고, 예상 라벨의 근거를 적는다.

## 2. 호스트별 전환 관찰

1. 공개 코드의 함수 설명과 임시 파일의 오타 수정처럼 결과를 확인할 수 있는 두 요청을 준비한다.
2. 기존 모델 구성을 쓰는 Pi 또는 OpenCode에서 전환 후보와 선택 전에 표시되는 비용 추정치를 확인한다. 거부가 관찰되지 않으면 합성 응답을 사용하는 [[tech/devtools/coding-agent-refusal-routing/04-learning/02-deep-dive|Deep Dive]]로 진행한다.
3. Claude Code의 `/elsewhere`를 관찰할 때는 외부 텍스트 답변과 작업 트리 diff를 각각 확인한다. 외부 모델은 tools 없이 답하므로 파일 수정 여부는 작업 트리에서 판단한다.

## Sources

- [unrefuse README](https://github.com/day50-dev/unrefuse/blob/17ba4f4a930d2c33b366651cf21b79ceceabc2a9/README.md)
- [CONTRIBUTING](https://github.com/day50-dev/unrefuse/blob/17ba4f4a930d2c33b366651cf21b79ceceabc2a9/CONTRIBUTING.md)
- [응답 분류 fixture](https://github.com/day50-dev/unrefuse/blob/17ba4f4a930d2c33b366651cf21b79ceceabc2a9/test/fixtures/replies.ts)
