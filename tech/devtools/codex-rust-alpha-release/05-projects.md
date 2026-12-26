---
date: 2026-12-27
tags: [tech]
type: tech-tool-study
status: draft
---

# 실습 프로젝트 · Alpha 채택 검토서

## 1. 배포 파일 목록 만들기

[[tech/devtools/codex-rust-alpha-release/04-learning/01-getting-started|Release 조회]]에서 만든 `release`를 이용해 CSV를 표준 출력으로 내보낸다.

```bash
jq -r '["id","name","bytes","digest"], (.assets[] |
  [.id,.name,.size,.digest]) | @csv' <<< "$release"
```

- [ ] 헤더를 제외한 194행을 확인하고 소스 압축본 URL 두 개는 별도로 기록한다.
- [ ] `codex-aarch64-apple-darwin.dmg`와 `codex-x86_64-unknown-linux-musl.tar.gz`에서 CPU, OS, 포맷을 각각 추출한다.
- [ ] ABI를 읽을 수 없는 이름은 미상으로 둔다. `.sigstore` 파일은 실행 패키지 집계에서 분리한다.

**완료 기준**은 다른 사람이 Asset ID와 digest로 같은 파일을 찾을 수 있는 목록이다.

## 2. 업그레이드 판단 기록하기

기존에 검증한 버전을 기준으로 정한다. 두 버전에서 동일한 테스트 저장소, OS, CPU, 설정을 사용한다. 실행이 승인된 격리 환경에서만 테스트하고 실제 자격 증명과 운영 데이터를 제외한다.

| 검토 항목 | 이번 Alpha의 초기 기록 | 다음 증거 |
|---|---|---|
| 소스 고정 | `73adfb0` | 기준 버전의 전체 SHA |
| 무결성 | API digest 확인 | [[tech/devtools/codex-rust-alpha-release/04-learning/02-deep-dive|로컬 대조 결과]] |
| 기능 회귀 | 미실행 | 양쪽의 CLI 시작, 설정 로드, 종료 코드와 오류 로그 |
| 복구 | 미실행 | 기존 실행 파일과 설정 복원 후 같은 테스트 결과 |

**현재 판정은 운영 교체 보류**다. 서명·출처에 대한 조직의 요구사항을 충족하고 회귀 및 복구 테스트가 통과하면 제한 배포 여부를 검토한다. 실패하면 기존 버전과 설정으로 복원하고 실패한 입력, 실제 출력, Asset ID를 남긴다.

[[tech/devtools/codex-rust-alpha-release/README|학습 경로로 돌아가기]]

## Sources

- https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.23
- https://api.github.com/repos/openai/codex/releases/498336837
- https://github.com/openai/codex/commit/73adfb04db67c661281955624a338d24e60dd09a
