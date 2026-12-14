---
date: 2026-12-15
tags: [tech]
type: tech-tool-study
status: draft
---

# What, Why, 핵심 특징

[[tech/devtools/claude-code-release-analysis/README|릴리스 분석]]

## What

v2.1.347은 리뷰 규칙을 과거 PR로 평가하는 경로를 추가하고 대화와 파일 상태를 다루는 동작을 수정했다. 권한, 설정, 인증서 검증이 바뀌어 기존 CI와 기업 인프라에는 업그레이드 검증이 필요하다.

## Why

- **리뷰 비교의 재현성**은 같은 diff에 같은 기준을 적용해야 확보된다. Graphite와 git-town 스택에서 대상을 생략하면 현재 브랜치만 검토하므로, 스택 전체를 대상으로 삼을 때는 범위를 고정한다.
- **세션 연속성**은 대화 기록, 실행 중인 에이전트, 로컬 편집 상태에 걸쳐 있다. 각각의 갱신 시점이 어긋나면 rewind 이후 이전 작업이 계속되거나 저장 전 편집이 사라질 수 있다.
- **실행 환경별 권한**이 다르다. 터미널에서 사용자가 승인한 작업도 같은 조건의 `claude -p`에서는 거부될 수 있다.

## 릴리스 노트에서 확인되는 동작

| 영역 | 변경 | 확인할 결과 |
|---|---|---|
| 리뷰 | 유료 Claude 플랜의 `/eval-builder` 베타가 과거 PR로 `REVIEW.md` 규칙 변경을 평가한다. `/code-review`는 보안과 `REVIEW.md` 관련 finding에 라벨을 붙이고 `Important` 라벨을 제거했다. | 라벨 없는 finding도 중요 항목으로 집계한다. |
| 권한과 파일 보호 | Auto mode에서 차단 때문에 작업이 멈추면 승인 프롬프트가 뜬다. macOS·Linux·WSL은 스크립트 안에서도 홈·전체 디스크·최상위 시스템 폴더를 대상으로 하는 `rm`을 거부한다. | Self-hosted runner와 임시 config 디렉터리 환경은 해당 `rm` 보호 범위 밖이다. |
| 세션 상태 | `/compact` 직후 새 요청 처리, `/rewind`로 제거된 메시지가 시작한 에이전트 정리, `MEMORY.md`의 동시 편집 보존이 개선됐다. | VS Code에서 @-mention한 파일의 저장 전 변경을 읽고, 코드 rewind 시 메시지 전의 저장 전 편집을 유지한다. 계정·조직 변경 확인은 VS Code와 background session에서 순차 배포된다. |
| MCP·인증 | 관리 설정으로 cloud provider의 MCP 제공 skill 베타를 활성화할 수 있다. MCP tasks는 fork와 VS Code·Claude Desktop의 subagent 등으로 확대됐다. | 관리형 IdP 로그인은 `inferenceIdpOidc`와 `ANTHROPIC_BASE_URL`을 쓴다. 로그아웃 시 가능한 서버에 최근 로그인 폐기를 요청하고, 폐기하지 못한 로그인을 경고에 표시한다. |
| Gateway·관측성 | 원인 불명의 `400`에서 한 번 재시도한 뒤 `/clear`까지 선택적 API 기능을 끈다. OpenTelemetry HTTP exporter는 collector에 연결할 수 없을 때 재시도한다. | 대상 gateway와 cloud 환경에서 세션 기능 상태 및 새 span 속성을 확인한다. |
| 설정·Runner | 별도 config의 지침 로딩, 신뢰 CA 검증, 중첩 런타임 허용 조건이 바뀌었다. Runner는 파일 기반 secret rotation과 상태 필드를 지원한다. | Staging에서 현재 설정과 인증서 체인, runner 및 중첩 Claude Code의 버전을 함께 기록한다. |

## Sources

- [Claude Code v2.1.347 공식 릴리스 노트](https://github.com/anthropics/claude-code/releases/tag/v2.1.347)
