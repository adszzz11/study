---
date: 2026-12-23
tags: [tech]
type: tech-tool-study
status: draft
---

# unrefuse References

[[tech/devtools/coding-agent-refusal-routing/README|학습 경로]]로 돌아가기

| 자료 | 읽을 내용 |
|---|---|
| Upstream README | 호스트별 설치 조건, Autopilot, 비용 안내, 감지와 재시도 흐름 |
| CONTRIBUTING | Node 24+ 테스트 환경, 저장소 구조, 오분류 fixture 추가 절차 |
| `test/fixtures/replies.ts` | 거부와 일반 응답을 분류하는 데 쓰는 라벨 예시 |

아래 파일 링크는 같은 upstream 커밋을 가리킨다. 감지기의 공통 위치는 CONTRIBUTING에서 확인했다. 호스트별 hook payload와 외부 endpoint로 전달되는 컨텍스트의 정확한 범위는 README와 CONTRIBUTING에 명시되어 있지 않다.

## Sources

- [day50-dev/unrefuse 저장소](https://github.com/day50-dev/unrefuse)
- [unrefuse README](https://github.com/day50-dev/unrefuse/blob/17ba4f4a930d2c33b366651cf21b79ceceabc2a9/README.md)
- [CONTRIBUTING](https://github.com/day50-dev/unrefuse/blob/17ba4f4a930d2c33b366651cf21b79ceceabc2a9/CONTRIBUTING.md)
- [응답 분류 fixture](https://github.com/day50-dev/unrefuse/blob/17ba4f4a930d2c33b366651cf21b79ceceabc2a9/test/fixtures/replies.ts)
