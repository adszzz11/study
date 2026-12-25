---
date: 2026-12-26
tags: [tech]
type: tech-tool-study
status: draft
---

# 첫 수업 만들기 — LRU Cache

## 1. 실행 환경 준비

기존 데모를 탐색하려면 [Gallery](https://aaryan1524.github.io/Visualize/)에서 시작한다. 직접 제작하려면 Git, Node.js 24 이상, npm, 호환 Agent를 준비한다. 브라우저 검사에는 Chrome 또는 Chromium이 필요하다. Kokoro 음성 해설을 처음 만들 때는 약 90 MB를 내려받는다.

| Agent | 설치할 디렉터리 | 명시적 호출 |
|---|---|---|
| Codex | `~/.agents/skills/visualize` | `$visualize` |
| Claude Code | `~/.claude/skills/visualize` | `/visualize` |
| Antigravity CLI | `~/.gemini/config/skills/visualize` | `/visualize` |
| Antigravity App | `~/.gemini/antigravity/skills/visualize` | `/visualize` |

다음은 macOS·Linux의 Codex 신규 설치 예시다. 기존 폴더가 있으면 먼저 설치 출처와 변경 사항을 확인한다. 같은 이름의 다른 Skill과 구분하려면 저장소 주소를 확인한다.

```sh
node --version
git clone https://github.com/Aaryan1524/Visualize.git ~/.agents/skills/visualize &&
  cd ~/.agents/skills/visualize &&
  npm install
```

## 2. 새 Agent 세션에서 요청

```text
$visualize 용량 3의 빈 LRU Cache에 A B C A D를 차례로 요청해 줘.
miss면 삽입하고 hit면 해당 키를 맨 앞으로 옮겨.
2D Rails 왼쪽이 MRU, 오른쪽이 LRU야. 한 단계씩 실행하고 초기화할 수 있게 해 줘.
D 직전에 멈춰 퇴출 키를 묻고, 답한 뒤 hit 수와 퇴출 이유를 보여 줘.
한국어 설명과 함께 테스트 결과, 생성한 HTML 경로, 브라우저 검사 결과를 알려 줘.
```

## 3. 예상 결과와 대조

| 요청 | 처리 후 순서 (MRU → LRU) | 판정 |
|---|---|---|
| A | A | miss |
| B | B A | miss |
| C | C B A | miss |
| A | A C B | hit, 크기 유지 |
| D | D A C | miss, B 퇴출 |

마지막 hit rate는 1/5 = 20%다. 네 번째 요청에서 A가 두 번 나타난다면 기존 항목을 제거하는 로직부터 살핀다.

## 4. 파일 검사

Agent가 보고한 HTML을 열고 네트워크를 끈 상태에서 새로고침한다. 단계 이동, 초기화, 해설 재생을 확인한다. 아래 명령은 Skill 루트에 `dist/lru-studio.html`이 있을 때의 예시다. 파일 위치가 다르면 실제 출력 경로로 바꾼다.

```sh
cd ~/.agents/skills/visualize
node scripts/check-studio.mjs dist/lru-studio.html --evidence
```

Codex sandbox가 Chrome 실행을 막으면 브라우저 검사는 미완료로 기록한다. 허용된 로컬 터미널에서 같은 검사를 실행한 뒤 결과를 갱신한다. Chrome 자동 탐색 실패라면 `CHROME_PATH`가 브라우저 실행 파일을 가리키는지 확인한다.

[[tech/ai/visualize-agent-skill/README|Visualize 학습 경로로 돌아가기]]

## Sources

- https://github.com/Aaryan1524/Visualize
- https://github.com/Aaryan1524/Visualize#requirements
- https://developers.openai.com/codex/skills
