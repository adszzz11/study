---
date: 2026-12-25
tags: [tech]
type: tech-tool-study
status: draft
---

# 삭제 대상은 어디에서 결정될까?

## What

Windows Git Bash에서 `rm`의 대상이 앞선 명령에 따라 달라지는 경우가 있다. v2.1.358의 공개 예시를 왼쪽부터 읽어 보자. 아래는 **분석 전용**이다.

```text
cd out && rm -rf *
```

| 요소 | 실행 시 의미 |
|---|---|
| `cd out` | 현재 작업 디렉터리(CWD)를 기준으로 통상 `out`으로 이동한다. |
| `&&` | 왼쪽 명령의 종료 상태가 0일 때만 오른쪽을 실행한다. |
| `rm` | Bash가 전달한 이름을 삭제 대상으로 받는다. |
| `-r` | 디렉터리를 만나면 하위 항목까지 재귀적으로 처리한다. |
| `-f` | 존재하지 않는 파일을 무시하고 `rm` 자체의 확인 질문을 생략한다. |
| `*` | Bash가 변경된 CWD에서 일치하는 이름으로 확장한다. |

`-f`는 `rm`의 옵션이다. Claude Code가 실행 전에 적용하는 권한 판단과는 별개다.

## Why

예를 들어 프로젝트 루트와 `out`에 각각 `report.txt`가 있다면, 두 파일은 이름이 같다. 어느 파일이 삭제 후보인지 알려면 `*`가 확장되는 시점의 CWD를 알아야 한다. `cd`가 실패하면 둘 다 이 명령의 삭제 대상이 되지 않는다.

## 특징과 한계

| 관찰 지점 | 이전 | v2.1.358 |
|---|---|---|
| 공개 예시 처리 | 승인 요청 또는 거부 | auto mode 검사 |
| 검사 후 최종 결정 | 사례별 기록 없음 | 자동 승인 보장 없음 |
| 사용자 개입 빈도 | 측정값 없음 | 감소할 수 있으나 측정값 없음 |

반복 빌드가 승인 대기로 멈추는 일이 줄어들 수 있다. 다만 환경변수로 지정한 경로나 다른 Shell까지 같은 처리가 적용되는지는 공개 내용만으로 알 수 없다.

[GNU Coreutils의 rm 옵션 설명](https://www.gnu.org/software/coreutils/manual/html_node/rm-invocation.html)에서 재귀 삭제와 확인 질문의 조건을 확인할 수 있다.

[[tech/devtools/claude-code-auto-mode/README|학습 경로로 돌아가기]]

## Sources

- [Anthropic · Claude Code v2.1.358](https://github.com/anthropics/claude-code/releases/tag/v2.1.358)
- [GNU Bash · Filename Expansion](https://www.gnu.org/software/bash/manual/html_node/Filename-Expansion.html)
- [GNU Bash · Lists of Commands](https://www.gnu.org/software/bash/manual/html_node/Lists.html)
