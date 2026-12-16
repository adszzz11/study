---
date: 2026-12-17
tags: [tech]
type: tech-tool-study
status: draft
---

# Projects

## 릴리스 인벤토리

태그를 키로 삼아 게시 정보와 배포 자산의 확인 상태를 기록한다. 개별 파일을 검증할 때 파일명, checksum 또는 서명 확인 결과, 출처, 확인 시각을 추가한다.

```yaml
repository: openai/codex
tag: rust-v0.180.0-alpha.2
release_title: 0.180.0-alpha.2
commit_short: 19289ab
commit_full: null
publisher: github-actions
published_display: "16 Dec 04:53"
published_timezone: null
prerelease: true
assets_count_display: 196
assets_list_status: loading_error
compare_status: loading_error
```

`null`은 수집본에서 확인하지 못한 값이다.

## 회귀 평가표

이전 태그와 `alpha.2`의 diff 및 실행 자산을 확보한 뒤 같은 저장소 스냅샷, OS·CPU, 설정과 입력으로 각각 실행한다. 다음 표에 버전, 입력, 종료 코드와 출력 차이를 남긴다.

| 실행 버전 | 입력·설정 | 종료 코드 | 출력 요약 | 출력 차이 |
|---|---|---|---|---|
| 이전 태그 | 평가 입력 기록 | 미실행 | 미실행 | 기준 |
| `rust-v0.180.0-alpha.2` | 동일 입력·설정 | 미실행 | 미실행 | 비교 대기 |

## 사전 릴리스 도입 기록

- [ ] 평가 목적, 대상 환경, 필요한 동작과 통과 기준을 적는다.
- [ ] 사용할 파일과 무결성 정보의 출처 및 검증 결과를 남긴다.
- [ ] 같은 입력으로 얻은 결과를 기준 버전과 비교하고 도입 여부를 기록한다.

수집본을 기준으로 한 초기 판단은 보류다. 설치 파일과 검증 정보, 필요한 동작의 테스트 결과를 확보하면 판단 근거를 갱신한다.

[[tech/devtools/codex-rust-alpha-release/README|릴리스 분석 홈]]

## Sources

- https://github.com/openai/codex/releases/tag/rust-v0.180.0-alpha.2
