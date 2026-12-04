---
date: 2026-12-04
tags: [tech]
type: tech-tool-study
status: draft
---

# Cheatsheet

[[tech/ai/stock-research-harness-7434aaa6/README|AXLABS 주식 리서치 하네스]]

## 프로젝트 루트에서 실행

```sh
claude --plugin-dir ./claude/us-stock-team
python3 harness/connectors.py doctor
python3 service/launch.py --personal
python3 harness/broadcast.py options
```

| 바로 찾기 | 용도 |
| --- | --- |
| `$us-stock-research` | Codex 프롬프트에서 미국 주식 리서치 시작 |
| `research-plan` / `research-check` | 범위와 기준일 설정 / 출처·기준 시각·역할 누락 점검 |
| `stock-source-evidence` | 실적과 공시 원문 대조 |
| `stock-valuation-scenarios` | 평가 가정별 주당가치 비교 |
| `stock-bull-bear-review` | 반대 논거 검토와 판단 변경 조건 작성 |

## 기술스택

- **실행 환경** · Codex 프로젝트 스킬 또는 Claude Code 플러그인. 백테스트·위키·메일·데이터 연결은 Python 3.9+, 선택형 도구 설치 명령은 Python 3.12, 로컬 화면은 Node.js 20+.
- **데이터** · SEC·DART·KRX 공개 자료와 선택형 OpenDART·FRED·에이전트 스토어 MCP·토스증권 Open API. 토스증권은 조회 전용.
- **리포트와 보관** · 채팅·모바일 HTML·A4 PDF, 로컬·Google Drive·Notion 위키, Gmail 전달.
- **영상** · ffmpeg·Chrome, Python 3.10+ 기반 로컬 오픈소스 TTS, 선택형 Typecast·ElevenLabs 및 이미지 API, MP4·자막 출력.

## 리포트 검토

- [ ] 시세의 시장 세션과 시간대, 실적의 공시 기간과 단위, 목표가의 평가 기간을 확인했다.
- [ ] 주요 수치에 원문 URL이 있고 가치평가의 입력 가정을 기록했다.
- [ ] 반대 근거와 판단을 바꿀 조건이 구체적이다.
- [ ] 공유본에서 개인 계좌 정보를 제외했고 HTML·PDF의 핵심 수치가 일치한다.

## Sources

- [AXLABS 주식 리서치 하네스](https://axlabs-stock-harness.onpod.ai/)
