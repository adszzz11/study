---
date: 2026-12-11
tags: [tech]
type: tech-tool-study
status: draft
---

# 심화 실습

## 1. Enterprise 로그인과 권한

테스트 사용자와 관리 정책을 적용한 환경을 사용한다. Workforce Identity의 경우 사용자 업데이트 전에 관리자가 `/gateway-sign-in/callback`으로 끝나는 전체 redirect 주소를 Identity Provider에 등록한다. Vertex AI 또는 Foundry 관리 조직에서는 `/login`에서 조직 인증을 확인한다. 적용된 sandbox 설정은 `claude doctor`로 점검한다.

| 비교할 조건 | 확인할 결과 |
|---|---|
| Auto mode + Bash 전체 `ask` + sandbox 안에서 읽기 명령 실행 | `sandbox.autoAllowBashIfSandboxed`가 켜져 있어도 Bash 권한 확인이 적용된다. |
| 관리자가 허용한 테스트 사이트와 나머지 사이트에 대한 일괄 `ask` | `permissions.webFetchAllowRulesSkipAsk`를 켠 상태에서 관리자가 허용한 사이트는 확인이 생략되고, 일반 테스트 사이트에는 `ask`가 적용된다. |
| 동일한 간단한 Bash 요청에 skill·command·agent hook 또는 settings·plugin hook 적용 | Auto mode가 앞의 세 출처에서 내린 승인을 무시하는지, settings·plugin hook의 승인 자격이 유지되는지 비교한다. |
| `sandbox.allowManagedExcludedCommandsOnly`를 켠 환경 | 테스트용 제외 명령을 사용자 설정과 managed settings에 번갈아 두고 administrator의 제외 규칙만 적용되는지 확인한다. |

한 번에 하나의 조건을 바꾸고 도구, 규칙 출처, hook 출처, prompt 유무, 최종 결과를 기록한다.

## 2. 선택한 모델과 요청 관측값 비교

1. Bedrock·Vertex·Foundry의 테스트 계정에서 `/model`로 선택 가능한 모델을 기록하고 짧은 요청을 보낸다. Bedrock·Vertex에서는 리전과 `[1m]` 설정의 경고도 기록한다.
2. 설정한 Enterprise 기본값과 사용자 저장 모델을 함께 기록한다. Gateway를 쓰면 `ANTHROPIC_BASE_URL` 환경에서 한 세션을 재개해 모델 ID와 다음 요청의 성공 여부를 확인한다.
3. OpenTelemetry에서 `canonical_model`, 요청 비용, context window 크기를 확인한다. 실제 hook payload에 들어온 `model`과 `context_window.context_window_size`도 남긴다. Context window 크기와 토큰 사용량은 별도 열에 둔다.
4. Web에서 `/autocompact` 값을 설정한 뒤 동일 모델의 새 cloud 세션에서 유지되는지 본다. Terminal·VS Code에서 비교할 경우 v2.1.340 이상을 사용한다.

## 3. Runner 상태와 종료 확인

- 등록 중 runner가 `/healthz`에 응답하지 않는 구간과 등록 완료 시점을 기록한다. Liveness probe 허용 시간이 2분 이상인지 확인한다.
- 테스트 저장소에서 `--push-outcome-on-release`를 켜고 새 세션 디스크를 할당한다. Push가 지연될 때 세션 종료 시각과 원격 브랜치의 commit을 대조한다. 세션 유지 상한은 15분이며 runner 종료 유예는 최소 110초다.
- `--hooks-dir`을 쓰는 배포는 시작 로그에서 hook 디렉터리 오류와 60초 중단 조건을 확인한다. 실패한 `PreToolUse` hook에 대해 검사되지 않은 tool call 로그와 시작 단계별 소요 시간을 찾는다.
- Custom Git wrapper를 쓰면 세션 시작과 plugin 설치에서 새 인자를 전달하는지 확인한다. TLS 검사 proxy가 있으면 Anthropic-managed Git의 `GIT_SSL_CAINFO`가 올바른 CA 파일을 가리키는지 점검한다. Host·project에 같은 background hook이 있으면 어느 쪽에서 몇 번 실행됐는지 확인한다.

[[tech/devtools/claude-code-release-analysis/README|Claude Code v2.1.345 릴리스 분석]]

## Sources

- [Claude Code v2.1.345 릴리스 노트](https://github.com/anthropics/claude-code/releases/tag/v2.1.345)
