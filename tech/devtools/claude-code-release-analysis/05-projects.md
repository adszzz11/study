---
date: 2026-12-15
tags: [tech]
type: tech-tool-study
status: draft
---

# Projects · 팀에서 적용하기

[[tech/devtools/claude-code-release-analysis/README|릴리스 분석]]

| 프로젝트 | 적용 방법 | 완료 기준 |
|---|---|---|
| 팀 `REVIEW.md` 평가 세트 | 과거 PR의 diff를 고정하고 기대 finding과 허용할 패턴을 기록한다. 기존 규칙과 수정 규칙을 같은 PR 세트로 평가한다. | PR별 누락·불필요한 finding과 보안·`REVIEW.md` 라벨의 변화를 기록했다. |
| v2.1.347 CI·기업 환경 검증 | Staging에서 실제 `CLAUDE_CONFIG_DIR`, Bash 규칙, 사내 CA, gateway, runner 조합을 재현하고 이전 버전과 비교한다. | 기대 지침이 로딩되고 CI가 승인 입력 없이 완료된다. TLS 연결과 중첩 런타임 버전을 확인했다. Gateway에서는 `400` 처리 이후 및 `/clear` 이후 상태를 기록했다. |
| Runner·OpenTelemetry 대시보드 보정 | Runner의 `GET /healthz`에서 `connected`, `last_error`를 수집한다. Linux의 low-memory 로그와 `/metrics` 지표를 함께 본다. `claude_code.llm_request`의 모델 및 응답 ID 매핑을 갱신한다. | 연결 해제와 메모리 부족을 구분하고, 모델명의 `[1m]` 제거와 실패 요청의 ID 부재를 처리한다. 성공 요청은 메시지 ID로 연결된다. |

## 업그레이드 검증 기록

| 실행 경로와 버전 | 입력·설정 | 업그레이드 전 관찰 | v2.1.347 관찰 | 판정과 근거 |
|---|---|---|---|---|
| 예시 · Agent SDK 앱 | 테스트 저장소에서 shell 구문이 있는 읽기 전용 명령 | 실제 종료 상태 기록 | 앱 권한 적용 후 실제 종료 상태 기록 | 기대 출력과 비교 |

Self-hosted runner에서 파일 기반 secret rotation을 사용하는 경우 테스트 secret을 교체한 뒤 runner가 재시작 없이 새 값을 읽는지 확인한다. `--nested-model-access`와 서버 관리 설정을 함께 쓰면 세션에서 시작한 구버전 Claude Code가 거부되므로 중첩 런타임 버전도 기록한다.

## Sources

- [Claude Code v2.1.347 공식 릴리스 노트](https://github.com/anthropics/claude-code/releases/tag/v2.1.347)
