---
date: 2026-12-30
tags: [tech]
type: tech-tool-study
status: draft
---

# Fire i js 검토용 Cheatsheet

**현재 판단은 식별 보류.** 공식 설치명과 API는 미확인이다.

| 지금 가진 단서 | 다음 행동 |
|---|---|
| 이름만 있음 | 원문에서 import 문자열, 명령어, 입력과 출력 찾기 |
| 패키지와 버전 확보 | [[tech/devtools/fire-i-js/03-references|배포 정보 교차 확인]] |
| 실행 예제 확보 | [[tech/devtools/fire-i-js/04-learning/01-getting-started|정상·경계·실패 입력 검증]] |
| 결과가 정확함 | [[tech/devtools/fire-i-js/02-ecosystem|같은 과제의 대안]]과 비용·지연 비교 |

## 측정값 읽기

- **p95** — 지연 시간을 정렬하고 1부터 세어 올림한 `0.95 × N`번째 값
- **Throughput** — 완료 건수 ÷ 전체 경과 시간(초)
- **Error rate** — 실패 건수 ÷ 전체 시도 건수 × 100%. 재시도를 개별 요청으로 세는지 명시한다.
- **Cold start** — 새 프로세스 시작부터 첫 결과까지 측정한다. 반복 호출 평균과 분리한다.

## 도입 판단 기록

- [ ] 원문 링크, 패키지명, 버전, 라이선스를 확인했다.
- [ ] 지원 runtime과 모듈 형식을 실제 환경에서 검증했다.
- [ ] 외부 전송 데이터와 인증정보 보관 위치를 확인했다.
- [ ] 실패 시 복구 방법과 대안으로 교체할 비용을 기록했다.

[[tech/devtools/fire-i-js/README|학습 경로로 돌아가기]]

## Sources

- [npm view](https://docs.npmjs.com/cli/v11/commands/npm-view/)
- [Node.js Performance APIs](https://nodejs.org/api/perf_hooks.html)
