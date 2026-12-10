---
date: 2026-12-11
tags: [tech]
type: tech-tool-study
status: draft
---

# Ecosystem

| 비교 대상 | v2.1.345에서 확인되는 변화 | 선택·검증 기준 |
|---|---|---|
| CLI ↔ VS Code | CLI는 `/workflows` 재개와 지원 terminal의 fullscreen Shift-click 선택을 제공한다. VS Code는 최근 terminal 명령과 출력, 열린 탭을 읽는 도구를 추가했다. | 중단된 multi-agent 작업 복구는 CLI에서, 편집기 상태 공유는 VS Code 도구 권한에서 검증한다. |
| Bedrock ↔ Vertex AI ↔ Foundry | 세 provider의 모델 선택 오류를 수정했다. Bedrock·Vertex는 리전·`[1m]` 경고와 이전 모델 버전 표시를 제공한다. Vertex의 Workforce Identity와 Foundry의 Entra ID 로그인은 Enterprise 관리 조직에 적용된다. | 계정에서 선택 가능한 모델, 리전과 context 설정, 조직의 로그인 경로를 확인한다. |
| Web cloud session ↔ Remote Control | Cloud에서 동일 모델의 `/autocompact` 설정 저장과 일부 예약 실행의 일시적 시작 오류 재시도가 개선됐다. Remote Control은 지원 세션의 모델 메뉴에 Fast mode 전환을 추가했다. 양쪽 모두 대부분의 새 세션에서 실행 중인 subagent에 메시지를 보낼 수 있다. | 모델별 설정 유지와 예약 유형을 비교한다. Remote Control의 subagent 메시지는 v2.1.339 이상, Fast mode 전환은 v2.1.340 이상이 필요하다. |
| 기존 runner 배포 ↔ 업데이트 후 배포 | 등록 중 `/healthz` 무응답, 느린 push 중 세션 유지, hook 디렉터리 실패 시 시작 중단이 운영에 영향을 준다. | Probe 허용 시간, 종료 유예, 세션 디스크 수명, Git wrapper의 인자 호환성을 실제 배포 구성에서 확인한다. |
| Claude Code ↔ GitHub Copilot | 수집 자료에서 GitHub 메뉴는 Copilot을 AI coding agent로 소개한다. | 기능 동등성·가격·성능은 별도 공식 자료와 동일 조건의 실측이 필요하다. |

[[tech/devtools/claude-code-release-analysis/README|Claude Code v2.1.345 릴리스 분석]]

## Sources

- [Claude Code v2.1.345 릴리스 노트](https://github.com/anthropics/claude-code/releases/tag/v2.1.345)
