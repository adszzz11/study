---
date: 2026-12-16
tags: [tech]
type: tech-tool-study
status: draft
---

# 세션 상태와 실행 정책

## What

Claude Code 세션을 재개할 때는 대화 기록, 파일 checkpoint, 백그라운드 작업 상태와 외부 연결을 함께 복구한다. v2.1.348은 재개·`/compact`·reconnect에서 이 상태들이 어긋나던 문제를 수정했다.

## Why

- `/compact` 직후 재개할 때 이전 백업을 덮어쓰면 rewind가 잘못된 텍스트를 복원할 수 있다. Cloud·Remote Control에서는 서버에 저장된 결과를 재접속 후 파일 내용으로 확인해야 한다.
- v2.1.347에서는 네트워크가 잠깐 끊겼다가 돌아온 뒤 일부 HTTP MCP 도구가 사라졌다. 일부 gateway·cloud proxy가 새 beta header를 지목하며 `403`을 반환하면 최신 모델에서 모든 메시지가 실패했다.
- Gateway 뒤의 auto mode는 세션 도중 설명 없는 `400` 또는 `422`를 받으면 같은 메시지를 최대 13번 전송할 수 있었다. 정상 요청의 호환성과 실패 요청의 전송 횟수는 별도로 측정한다.

## 주요 변경

| 구성요소 | 변경 | 확인할 결과 |
|---|---|---|
| 프롬프트와 hook | `UserPromptSubmit` 입력에 `attachments`가 추가된다. 이미지별 파일 경로가 제공된다. | 텍스트 전용, 이미지 첨부, 문서 첨부의 입력 차이 |
| Managed hook | `claude -p`가 실행 불가·timeout·유효하지 않은 JSON에도 계속 진행할 때 `stderr`에 경고한다. Windows에서는 터미널의 텍스트 출력에 한정된다. | 경고, 종료 코드와 응답을 각각 기록 |
| 권한 | 승인한 계획의 실행, hook에 언급된 `package.json` 같은 파일의 첫 편집 관련 차단을 수정했다. 파이프나 `&&`로 연결된 명령에도 세션 단위 허용을 선택할 수 있다. | 계획 승인 후 진행 여부와 첫 편집의 권한 판정 |
| 명령 실행 | `claude -p`와 `dontAsk`는 프로그램 자체가 허용되고 `xargs`를 통한 호출은 허용되지 않을 때 직접 실행한다. | 승인된 프로그램의 실제 호출 방식 |
| 세션과 파일 | 중지한 command·agent·monitor·MCP 호출의 재시작을 수정했다. 느린 commit·push가 subagent 보고 시 백그라운드로 밀려나고 실패한 commit hook이 이후 편집을 지울 수 있었던 문제도 수정했다. | 작업 중지 유지, rewind 결과, commit hook 실패 뒤 파일 내용 |
| 설정과 메모리 | `CLAUDE_CODE_RESTORE_CONFIG_FROM_BACKUP`으로 손상된 `~/.claude.json`의 복구를 선택할 수 있다. `/permissions`와 `/config`의 쓰기 실패 보고를 수정했다. 엄격한 팀 규칙은 `CLAUDE.md`에 둔다. | 정상 백업에서 복구됐는지, 변경한 설정이 실제 저장됐는지 |
| MCP | HTTP 도구 목록 복구와 로그인·재연결·서버 취소 시 form 처리, form이 열린 동안의 HTTP 호출 timeout을 수정했다. | 도구 목록, form 상태, 활성 호출의 결과 |
| 모델 제공자 | Microsoft Foundry는 기본 배포 이름을 사용하는 환경의 dated model ID 오류를 수정했다. Bedrock은 지원하는 모델에 `anthropic-user-profile-id`를 request body로 보낸다. | 실제 배포 이름과 대상 모델을 고정해 요청 확인 |
| 관측성과 플러그인 | IP 주소로 설정한 collector에 대한 OpenTelemetry gRPC/TLS export를 수정했다. Claude 로그인 상태에서는 비용·토큰·API 요청 데이터에 제3자 플러그인·skill 이름이 포함된다. | export와 수집 필드를 확인하고, 이름 제외가 필요하면 `OTEL_LOG_TOOL_DETAILS=0` 적용 |

Marketplace 업데이트 시 미푸시 변경이 있는 폴더는 잠시 `~/.claude/plugins/.trash`로 이동한다. 자동 업데이트에서 npm 의존성 설치가 실패하면 기존 플러그인을 유지한다.

Runner의 breaking change는 [[tech/devtools/claude-code-release-2-1-348/04-learning/02-deep-dive|심화 실습]]에서 저장소별로 확인한다.

## Sources

- [Claude Code v2.1.348 릴리스 노트](https://github.com/anthropics/claude-code/releases/tag/v2.1.348)
