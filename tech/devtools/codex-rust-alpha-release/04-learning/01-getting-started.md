---
date: 2026-12-25
tags: [tech]
type: tech-tool-study
status: draft
---

# 시작하기 · Alpha 버전 읽기

## 1. 태그에서 버전 추출

Python 3.9 이상에서 실행한다. Codex 설치나 네트워크 연결은 필요 없다.

```python
tag = "rust-v0.181.0-alpha.20"
version = tag.removeprefix("rust-v")
base, pre = version.split("-", 1)
major, minor, patch = map(int, base.split("."))
stage, number = pre.split(".")
print(major, minor, patch, stage, int(number))
```

예상 출력은 `0 181 0 alpha 20`이다. 여기서 `20`은 Patch가 아니라 Pre-release의 두 번째 식별자다.

## 2. 정렬 결과 비교

`alpha.9`와 정식 버전은 비교용 가상 값이다. 아래 코드는 기본 버전이 같고 접미사가 `alpha.N`인 경우만 다룬다.

```python
samples = ["alpha.9", "alpha.20"]
print(sorted(samples))
print(sorted(samples, key=lambda s: int(s.split(".")[1])))
```

| 방식 | 먼저 오는 값 | 이유 |
|---|---|---|
| 문자열 비교 | `alpha.20` | 문자 2가 9보다 앞선다 |
| 숫자 비교 | `alpha.9` | 정수 9가 20보다 작다 |

## 3. 우선순위 확인

```text
0.181.0-alpha.9 < 0.181.0-alpha.20 < 0.181.0
```

SemVer에서 기본 버전이 같으면 Pre-release가 정식 버전보다 우선순위가 낮다. 이 규칙으로 실제 공개 날짜나 안정성을 판정할 수는 없다. 다른 단계와 여러 기본 버전을 함께 다룰 때는 SemVer 전체 규칙을 적용한다.

[[tech/devtools/codex-rust-alpha-release/README|학습 경로로 돌아가기]]

## Sources

- https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.20
- https://semver.org/spec/v2.0.0.html
