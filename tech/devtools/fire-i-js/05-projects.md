---
date: 2026-12-30
tags: [tech]
type: tech-tool-study
status: draft
---

# Fire i js 적용 가설을 검증하는 프로젝트

기능이 확인되면 아래에서 해당하는 과제 하나를 고른다. 각 과제의 완료 기준은 실험을 위한 제안이다.

## 1. JavaScript Library Evaluation Kit

Node.js 호환성이 확인되면 TypeScript와 Vitest로 정상·경계·실패 입력을 고정한다. [[tech/devtools/fire-i-js/04-learning/02-deep-dive|순차 측정 예제]]를 이용해 첫 호출과 반복 호출을 분리한다.

- JSON 보고서에 runtime, 패키지 버전, 입력 크기, 평균, p95, 최대 RSS, 실패 건수와 전체 호출 수를 남긴다.
- 같은 조건으로 대안도 측정한다. 직접 의존성과 전이 의존성은 나눠 센다.
- 완료 기준은 다른 사람이 같은 입력으로 결과의 정확성과 오류율을 재검증할 수 있는 것이다.

## 2. CLI Workflow Automation

CLI를 만들 수 있다면 여러 JSON 파일의 레코드 수를 합산하는 명령을 만든다.

```text
Arguments → Parser → Task Executor → Formatter → stdout
```

정상 파일 두 개와 손상된 파일 한 개로 시험한다. 성공 시 stdout에 파싱 가능한 JSON만 남고 실패 시 stderr에서 문제 파일을 찾을 수 있으며 종료 코드가 0이 아닌지 검사한다.

## 3. Web Data Collection Pipeline

콘텐츠 추출을 지원한다면 수집이 허용된 문서로 작은 검색용 데이터셋을 만든다.

```text
URL Queue → Collector → HTML/Markdown Parser → Normalize → Storage → Search
```

제목과 본문을 원문과 대조하고 출처 URL과 수집 시각을 저장한다. 같은 문서를 다시 수집해 중복 레코드가 생기지 않는지 확인한다. 한 페이지가 실패하면 그 URL만 재처리한다.

## 4. Library Adapter

외부 SDK를 교체할 가능성이 있다면 애플리케이션에서 쓰는 최소 계약을 먼저 정의한다. 다음은 3번 과제의 예시다.

```typescript
interface Collector {
  collect(url: URL): Promise<{ source: string; text: string }>;
}
```

고정 문자열을 반환하는 Fake와 실제 SDK를 호출하는 Adapter에 같은 계약 테스트를 적용한다. 빈 본문과 timeout의 처리 규칙을 정하고, 구현을 바꿔도 저장 코드와 검색 결과가 유지되는지 확인한다.

## Sources

- [Vitest 시작하기](https://vitest.dev/guide/)
- [TypeScript 객체 타입](https://www.typescriptlang.org/docs/handbook/2/objects.html)
- [Node.js 프로세스와 종료 코드](https://nodejs.org/api/process.html)
