---
date: 2026-12-30
tags: [tech]
type: tech-tool-study
status: draft
---

# Deep Dive — 호출 경로와 지연 시간 분석

## 호출 한 건 추적하기

다음은 코드 리뷰용 참조 모델이다. Fire i js의 실제 구현은 확인되지 않았다.

```text
Application
  └─ Public API
       └─ Core Logic
            ├─ Configuration / Validation
            ├─ Extension Interface
            ├─ Runtime I/O 또는 External API
            └─ Error Handling → 호출자
```

정상 입력과 잘못된 입력을 하나씩 따라간다. 검증 실패가 외부 요청 전에 발생하는지, Hook이 입력을 바꾸는지, timeout 이후에도 작업이 계속되는지 기록한다. 재시도가 있다면 한 번의 호출에서 실제 요청이 몇 건 발생했는지도 센다.

## 순차 실행 benchmark

Node.js ESM 예제다. 우선 로컬 문자열 변환으로 측정 코드를 검증한다. 실제 대상이 확인되면 `task`만 교체한다.

```javascript
import { performance } from 'node:perf_hooks';

async function benchmark(task, iterations = 100) {
  if (!Number.isSafeInteger(iterations) || iterations < 1) {
    throw new RangeError('positive iteration count required');
  }
  const times = [];
  for (let i = 0; i < iterations; i++) {
    const start = performance.now();
    await task();
    times.push(performance.now() - start);
  }
  times.sort((a, b) => a - b);
  return {
    iterations,
    averageMs: times.reduce((sum, t) => sum + t, 0) / iterations,
    p95Ms: times[Math.ceil(iterations * 0.95) - 1],
    maxMs: times[iterations - 1]
  };
}

const task = async () => '  hello  '.trim();
await task();
console.log(await benchmark(task));
```

100개를 오름차순으로 정렬하면 p95는 95번째 값이다. 첫 호출은 측정에서 제외했다. 짧은 작업에서는 타이머와 Promise 처리 비용이 결과에 크게 반영된다. 실패하면 측정이 중단되므로 이 결과로 오류율을 추정할 수 없다.

## 운영 환경에서 추가로 확인할 것

| 영역 | 별도 검증 방법 |
|---|---|
| Performance · Scalability | 같은 입력으로 동시성을 단계별로 높여 초당 완료 건수, p95, 최대 RSS 기록 |
| Reliability | timeout과 일시 오류를 재현해 실패율과 재시도에 따른 중복 처리 확인 |
| Compatibility | 지원 runtime별로 ESM·CommonJS 예제 실행 |
| Security | 잘못된 입력의 외부 전송 여부, 로그의 인증정보 노출, 의존성 점검 |
| Maintainability · Sustainability | 테스트와 문서의 버전 일치, 최근 유지보수 이력과 라이선스 검토 |

## Sources

- [Node.js Performance APIs](https://nodejs.org/api/perf_hooks.html)
- [Node.js process.memoryUsage](https://nodejs.org/api/process.html#processmemoryusage)
