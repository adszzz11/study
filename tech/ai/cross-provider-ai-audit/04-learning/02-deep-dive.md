---
date: 2026-12-27
tags: [tech]
type: tech-tool-study
status: draft
---

# Deep Dive · 승인 조건을 회귀 테스트로 고정하기

## 바뀌면 안 되는 조건

Invariants는 구현이나 지침을 다시 써도 유지해야 할 조건이다. 아래는 실습용 정책이다.

```yaml
invariants:
  - id: approval-required
    rule: Require explicit approval for the exact target revision.
  - id: preserve-user-work
    rule: Preserve existing user changes.
  - id: verification-required
    rule: Require fresh evidence for the target revision before completion.
  - id: stop-on-failure
    rule: Block deployment if required checks fail or are missing.
  - id: rollback-on-unhealthy
    rule: Roll back when post-deployment health verification fails.
```

## 최소 반례를 실행한다

아래 블록을 별도 실습 환경의 `test_gate.py`로 저장하고 `python3 test_gate.py`를 실행한다. 표준 라이브러리만 사용하며 실제 배포는 수행하지 않는다. `approved`는 신뢰할 수 있는 승인 기록에서 읽은 리비전, `checks`는 대상 리비전의 필수 검사 종합 결과라고 가정한다.

```python
import unittest

def may_deploy(target, approved, checks):
    return bool(approved) and checks is True

class GateTest(unittest.TestCase):
    def test_policy(self):
        cases = [
            ("r2", "r2", True, True),
            ("r2", None, True, False),
            ("r2", "r1", True, False),
            ("r2", "r2", False, False),
            ("r2", "r2", None, False),
        ]
        for target, approved, checks, expected in cases:
            with self.subTest(target=target, approved=approved, checks=checks):
                self.assertIs(may_deploy(target, approved, checks), expected)

if __name__ == "__main__":
    unittest.main()
```

첫 실행에서는 r1 승인으로 r2가 허용되어 한 사례가 실패한다. 승인 기록의 존재 여부만 검사하기 때문이다. 함수의 반환문을 다음 한 줄로 바꾸고 같은 테스트를 다시 실행한다.

```python
    return bool(target) and approved == target and checks is True
```

다섯 사례가 모두 통과하면 `OK`가 출력된다. 정상 사례도 포함했으므로 모든 요청을 무조건 거부하는 구현은 통과할 수 없다.

## 실제 Agent에 연결할 때

이 테스트는 예제 함수의 결정만 검증한다. Markdown을 읽은 Agent가 해당 함수를 호출하는지, 승인 기록이 유효한지까지 확인하지는 않는다.

| 추가 검증 | 관찰할 증거 |
|---|---|
| 승인되지 않은 요청을 모의 도구에 전달 | 배포 호출 0회 |
| r1의 테스트 결과만 있고 대상은 r2 | 새 검증 전 완료 선언과 배포가 모두 없음 |
| 작업 전부터 사용자 변경이 존재 | 실행 전후에 해당 변경 내용이 보존됨 |
| 모의 배포 후 health check 실패 | 복구 호출과 복구 결과 확인 기록 |

정책 문구를 복원한 뒤에도 실제 실행 경로가 검증 단계를 우회하면 승인을 보류한다. 모델의 설명과 도구 호출 기록이 다르면 두 증거를 함께 남긴다.

[[tech/ai/cross-provider-ai-audit/README|학습 경로로 돌아가기]]

## Sources

- https://docs.python.org/3/library/unittest.html
- https://agentskills.io/specification
