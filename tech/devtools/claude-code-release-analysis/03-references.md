---
date: 2026-12-11
tags: [tech]
type: tech-tool-study
status: draft
---

# References

## 읽는 순서

1. 공식 노트 상단의 workflow 재개, Enterprise 로그인, managed settings, OpenTelemetry 추가 항목을 먼저 읽는다.
2. `Changed` 항목에서 Auto mode의 Bash·hook 승인과 Plan mode 변경을 확인한다. Managed sandbox 검증은 **2.1.283부터** 적용된 것으로 표시돼 있다.
3. `Self-hosted runner` 항목에서 종료·probe·디스크 조항을 함께 읽는다. Prompt flag와 TLS proxy의 Git CA 변경도 **2.1.283**이 표시돼 있다.
4. VS Code, Claude Code on the web, Remote Control 항목에서 기능 범위와 최소 버전을 확인한다.

## 출처로 확인할 수 있는 범위

- workflow 재개 시 완료 agent의 재실행 생략은 명시돼 있다. 실패 단계의 파일·외부 작업 복구 방식은 각 실습 환경에서 별도로 관찰한다.
- 시작 프롬프트의 **최대 2초** 단축은 공식 설명의 상한이다. 환경별 체감 시간을 기록할 때는 업데이트 전후 같은 조건으로 비교한다.
- Liveness probe **2분 이상**, runner 종료 **최소 110초**, 느린 push로 인한 세션 유지 **최대 15분**은 각각 다른 운영 조건에 적용된다.

## 게시 시각

GitHub에 기록된 게시 시각은 2026-12-10 22:04:55 UTC이며, 한국 시간으로 2026-12-11 07:04:55다. 노트의 `date`에는 한국 날짜를 사용한다.

[[tech/devtools/claude-code-release-analysis/README|Claude Code v2.1.345 릴리스 분석]]

## Sources

- [Claude Code v2.1.345 릴리스 노트](https://github.com/anthropics/claude-code/releases/tag/v2.1.345)
