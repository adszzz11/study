---
date: 2026-12-11
tags: [tech]
type: tech-tool-study
status: draft
---

# Overview

## What

Claude Code v2.1.345는 workflow 재개와 subagent 상태 처리, 인증과 권한 판단, 모델 선택, 로컬 도구와 runner 동작을 업데이트한다.

## Why

- 여러 agent가 작업을 나눌 때 완료 단계까지 다시 실행하면 시간과 요청 비용이 반복된다. `/workflows`에서 `p`를 누르면 실패하거나 중단한 workflow를 재개하고 완료된 agent는 건너뛴다. 중단된 단계가 남긴 파일 변경과 외부 작업의 처리 방식은 릴리스 노트에 명시돼 있지 않다.
- 같은 Bash·WebFetch 호출이라도 Auto mode, managed settings, hook 출처에 따라 승인 판단이 달라진다. 기존 자동화가 일시 정지하거나 다음 동작으로 넘어가는 조건을 각각 확인해야 한다.
- 로컬 환경은 MCP 재연결, rewind, VS Code 반응성의 영향을 받는다. Enterprise 배포에는 Identity Provider 등록, managed sandbox 값 검증, runner 상태 확인과 종료 기준이 추가로 필요하다.

## 핵심 특징

### Workflow와 subagent

- Rewind·retry·메시지 편집 후 끝난 background agent를 기다리던 문제와 예약 작업의 subagent가 전체 과업을 넘겨받던 문제를 수정했다. 종료 후 남는 worktree 잠금과 종료 시점의 메시지 도착으로 worktree가 삭제되던 문제도 수정했다.
- Claude가 질문하면 같은 응답에서 예정된 후속 동작을 실행하지 않고, 답을 받은 뒤 다시 결정한다. Plan mode에서 Explore·Plan agent 사용 여부도 Claude가 결정하며, 접근 방법이 불분명할 때 Plan mode를 제안한다.
- Web의 대부분 새 cloud·Remote Control 세션에서 실행 중인 subagent 패널로 메시지를 보낼 수 있다. Remote Control은 v2.1.339 이상이 필요하다. Web의 `/autocompact` 설정은 같은 모델의 이후 cloud 세션 대부분에 유지되며, terminal·VS Code에서는 v2.1.340 이상이 필요하다.

### Enterprise 인증과 승인

- Anthropic Enterprise Admin Console 관리 조직은 `/login`에서 Vertex AI Workforce Identity 또는 Foundry Microsoft Entra ID를 사용한다. 해당 경로가 `gcloud` 또는 `az`를 대체한다. Workforce Identity 관리자는 업데이트 전에 `/gateway-sign-in/callback`으로 끝나는 redirect 주소를 Identity Provider에 등록한다.
- Managed setting `permissions.webFetchAllowRulesSkipAsk`를 켜면 관리자가 허용한 사이트는 나머지 사이트의 일괄 `ask`가 적용되는 설정에서도 확인이 생략된다. `sandbox.allowManagedExcludedCommandsOnly`는 sandbox 명령 제외 권한을 관리자에게만 부여한다.
- Auto mode에서는 skill·command·agent hook의 승인 결과를 무시한다. settings·plugin hook은 계속 승인할 수 있다. Sandboxed Bash도 일반 권한 검사를 받으며 Bash 전체에 대한 `ask`가 적용된다. 이 모드에서 `sandbox.autoAllowBashIfSandboxed`는 자동 승인을 제공하지 않는다.
- 잘못된 managed sandbox 값은 명령을 제한하거나 시작을 막을 수 있다. 공식 노트가 적용 시작점을 **2.1.283**으로 기록한 변경이며, `claude doctor`가 대부분의 잘못된 값을 표시한다.

### 모델과 관측성

- Bedrock·Vertex·Foundry의 `/model`에서 계정으로 사용할 수 없는 모델을 선택 상태로 남기던 문제를 수정했다. Enterprise의 저장 모델과 관리자 기본값이 혼재할 때의 표시·실행 오류, `ANTHROPIC_BASE_URL` gateway 뒤에서 대화 재개 시 모델 ID가 바뀌던 오류도 수정했다.
- Bedrock·Vertex는 고정 모델보다 이전 버전도 표시한다. 목록은 `modelPicker`로 지정한다. 리전과 모델이 맞지 않거나 일부 모델 설정에만 `[1m]`이 붙으면 경고한다.
- Safeguard 분류에 따라 요청 모델이 자동 전환될 수 있다. 릴리스 노트의 cryptanalysis 분류에서는 Fable 5.2 → Fable 5.1, Opus 5.5 → Opus 5 전환이 명시돼 있다.
- OpenTelemetry에는 provider 간 공통 이름인 `canonical_model`, 요청별 비용과 context window 크기, plugin 로드 실패 이벤트가 추가됐다. Tool·permission·Stop hook에는 `model`과 `context_window.context_window_size`가 전달된다. Context window 크기는 모델의 수용 한도이며 실제 요청의 토큰 사용량과 별개다. Fast mode를 켠 구독자는 시작 시와 `/fast`에서 usage credits 안내를 확인할 수 있다.

### MCP, plugin, 로컬 클라이언트

- MCP tool 정의가 너무 커서 대화가 `Prompt is too long`에 갇히던 문제, 설정 수정 뒤 최대 15분까지 연결을 건너뛰던 문제, 절전 복귀 후 긴 로컬 호출이 타임아웃되던 문제를 수정했다. macOS·Linux에서 로컬 MCP 서버 종료 시 무관한 프로그램도 종료되던 문제가 수정됐다.
- Marketplace에 접근할 수 없을 때 이름을 바꾼 plugin이 제거되거나, 잘못된 `marketplace.json` 업데이트 뒤 plugin이 로드되지 않던 경로를 수정했다.
- VS Code는 세션 목록에서 일어나던 MCP·session hook 시작을 수정했다. 최근 terminal 명령·출력과 열린 탭 읽기 도구에는 확인 또는 비활성화 규칙을 설정할 수 있다.
- Node.js 18·20에서 버전을 고정하지 않은 npm 설치가 2.1.197을 받던 문제가 수정됐다. 시작 프롬프트는 공식 설명 기준 최대 2초 빨라질 수 있다. 대용량 파일 편집 시 메모리 사용, VS Code 멈춤, screen reader의 선택 상태 안내, Windows의 한국어·일본어·중국어 명령 출력도 개선됐다.

### Self-hosted runner

- `--push-outcome-on-release`에서 느린 push 후 commit이 유실되던 문제를 수정했다. 느린 push 중 세션은 최대 15분 유지될 수 있으며 runner 종료에는 최소 110초를 배정한다. 보존 디스크의 오래된 파일이 팀원의 변경을 되돌릴 수 있어 해당 옵션 사용 시 세션별로 새 디스크를 사용한다.
- On-demand runner는 등록을 계속 재시도하며 그동안 `/healthz`에 응답하지 않는다. Liveness probe는 2분 이상을 준다. `--hooks-dir`이 60초 동안 멈추거나 오류를 내면 runner 또는 세션 시작이 실패할 수 있다. 세션 시작 단계별 소요 시간과 실패한 `PreToolUse` hook이 검사하지 못한 tool call에 대한 로그·메트릭이 추가됐다.
- Custom Git wrapper가 새 인자를 막으면 세션 시작이나 plugin 설치가 실패할 수 있다. TLS 검사 proxy 뒤 Anthropic-managed Git에는 `GIT_SSL_CAINFO`로 CA 파일을 지정한다. Wrapper의 `--system-prompt`·`--append-system-prompt` 텍스트는 서버 프롬프트에 추가되고, 교체에는 해당 flag의 `-file` 형식을 사용한다. CA와 prompt 변경은 공식 노트에서 2.1.283 적용으로 표시한다.
- Host와 project에 동일한 background hook을 등록하면 두 번 실행될 수 있다. 로그 기반 알림은 `account workload drained`, `RefreshToken call:`, `IssueSessionToken call:` 등 변경된 메시지를 확인한다.

[[tech/devtools/claude-code-release-analysis/README|Claude Code v2.1.345 릴리스 분석]]

## Sources

- [Claude Code v2.1.345 릴리스 노트](https://github.com/anthropics/claude-code/releases/tag/v2.1.345)
