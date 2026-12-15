---
date: 2026-12-16
tags: [tech]
type: tech-tool-study
status: draft
---

# MCP, gateway, self-hosted runner 검증

## MCP와 gateway

| 실습 | 절차 | 통과 기준 |
|---|---|---|
| HTTP MCP 도구 복구 | 제어 가능한 테스트 서버를 연결해 도구 목록을 기록한다. 잠깐 연결을 끊은 뒤 다시 연결하고 목록을 가져온다. | 동일한 도구가 다시 나타나고 대표 도구를 호출할 수 있다. |
| MCP form | Form을 지원하는 서버에서 form을 연 상태로 reconnect 후 결과를 확인한다. 별도 호출에서 서버가 form을 취소하도록 하고, 열린 form의 HTTP 호출도 관찰한다. | Reconnect 시 form이 부당하게 취소되지 않고, 서버 취소 시 화면에서 form이 닫힌다. 열린 form 때문에 60초에 응답이 끊기던 증상이 사라진다. |
| Beta header 호환성 | 테스트 gateway에서 새 beta header를 지목하는 `403` 응답을 기록한다. 같은 모델로 일반 프롬프트를 보내 최종 응답을 비교한다. | 해당 header 거부 때문에 최신 모델의 모든 메시지가 실패하던 현상이 반복되지 않는다. |
| Auto mode 재전송 | 정상 요청으로 세션을 시작한다. 테스트 gateway가 이후 요청에 설명 없는 `400`과 `422`를 각각 반환하도록 하고, 프롬프트 한 번당 같은 메시지의 전송 횟수를 센다. | 최대 13회 재전송하던 패턴이 재현되지 않는다. 실제 횟수와 최종 오류를 기록한다. |

Gateway 비교에는 client 버전, 모델, 응답 코드, 요청 식별자, 전송 횟수만 남겨도 된다. v2.1.347의 비교 데이터가 있다면 같은 설정의 v2.1.348 결과와 대조한다.

## Self-hosted runner

1. **Git filter와 workspace trust** — 같은 commit으로 준비한 테스트 clone에서 trust 유무에 따른 diff와 파일 해시를 비교한다. Trust가 없으면 대부분의 clone filter를 건너뛰며 일반 Git LFS는 예외다. False edit, diff 실패, partial clone에서 full fetch 필요 여부를 기록한다. 별도로 sandbox·cloud·Remote Control의 diff view에서는 `nbstripout`처럼 저장소 filter가 바꾸는 파일 내용이 표시되지 않는다.
2. **Git 읽기와 wrapper** — Trust가 없는 Git 읽기는 symlink된 `.git/index`나 `.git/objects` 항목에서 실패한다. `timeout` 같은 prefix를 거치는 경우와 Windows의 `git ls-remote` 실행에서는 사전 확인 동작을 점검한다. 자체 wrapper는 `--exec-path`, `rev-parse`, `config`를 허용하고 `PATH`와 `GIT_*`를 전달해야 한다. 실제 runner 실행으로 확인한다.
3. **Nested model access** — `--nested-model-access`는 v2.1.346 동작으로 돌아간다. Server-managed settings 또는 Anthropic-managed Git 환경에서 nested model access가 필요한 작업을 찾아 이 제약의 영향을 확인한다.
4. **Runner 준비와 관측성** — Gerrit 또는 구형 Git 서버에서 느린 `git fetch`의 대기 상한이 2분에서 10분으로 늘었다. 실패한 저장소 다운로드가 디스크에 남는지 확인하고, 모든 `spawn-runner` hook 슬롯이 바쁜 상태와 Anthropic에 보고하지 못한 실패를 메트릭에서 확인한다.

| 저장소 | Trust | Filter / wrapper | Diff 결과 | Fetch 시간·결과 | 배포 판단 |
|---|---|---|---|---|---|
| 테스트 저장소 | 켬 / 끔 | 종류 또는 버전 | 실제 파일과 비교 | 경과 시간 및 종료 상태 | 적용 / 보류 |

결과는 [[tech/devtools/claude-code-release-2-1-348/05-projects|Projects]]의 완료 기준에 맞춰 정리한다.

## Sources

- [Claude Code v2.1.348 릴리스 노트](https://github.com/anthropics/claude-code/releases/tag/v2.1.348)
