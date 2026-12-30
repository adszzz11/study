---
date: 2026-12-30
tags: [tech]
type: tech-tool-study
status: draft
---

# 시작하기 — 비동기 함수의 입력과 출력 검증

## 준비

[[tech/devtools/fire-i-js/03-references|출처 기록]]에서 패키지가 식별되기 전에는 아래 연습용 함수를 사용한다. Node.js에서 `node --input-type=module`로 실행할 수 있는 ESM 예제다. Fire i js API를 가정하지 않는다.

## 정상 입력과 실패 입력

```javascript
import assert from 'node:assert/strict';

async function normalize(value) {
  if (typeof value !== 'string') throw new TypeError('string required');
  return value.trim();
}

const pending = normalize('  hello  ');
console.log('호출 완료');
assert.equal(await pending, 'hello');
await assert.rejects(normalize(null), TypeError);
assert.equal(await normalize('   '), '');
console.log('검증 3건 통과');
```

- `async` 함수의 반환값은 Promise다. 함수 안에서 발생한 예외는 rejection으로 전달되므로 `assert.rejects`로 검사한다.
- `await` 다음 코드는 Promise가 이미 이행됐어도 현재 동기 코드가 끝난 뒤 실행된다. 첫 로그를 `pending.then(...)` 안으로 옮겨 실행 순서를 관찰한다.
- 공백만 입력했을 때 빈 문자열을 허용하는 계약이다. 빈 값도 오류로 처리하려면 구현과 세 번째 테스트를 함께 바꾼다.

## 실제 라이브러리로 옮기기

1. 공식 지원 runtime과 버전을 고정하고 공식 문서의 최소 예제를 재현한다.
2. 공개 함수만 `import`하고 입력, 반환값, 부수 효과를 기록한다. TypeScript 선언이 있으면 실제 결과와 대조한다.
3. 잘못된 입력이 동기 예외, Promise rejection, 오류 이벤트 중 어디로 전달되는지 확인한다.
4. 동일 입력을 반복해 결과가 바뀌는지 확인한 뒤 [[tech/devtools/fire-i-js/04-learning/02-deep-dive|성능 측정]]으로 넘어간다.

## Sources

- [Node.js assert](https://nodejs.org/api/assert.html)
- [MDN await](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/await)
