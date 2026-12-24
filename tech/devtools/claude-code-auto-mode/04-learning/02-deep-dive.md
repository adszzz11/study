---
date: 2026-12-25
tags: [tech]
type: tech-tool-study
status: draft
---

# Deep Dive — wildcard와 재귀 삭제의 경계

## 경로 표현에 따라 필요한 정보

아래 명령은 읽기 전용 분석 예시다. 마지막 열은 Shell 동작을 이해하기 위한 조건이다.

| 표현 | 예시 | 확인할 정보 |
|---|---|---|
| 절대 경로 | `rm -rf /tmp/build` | Git Bash에서 경로가 가리키는 실제 위치 |
| 상대 경로 | `rm -rf out` | 시작 CWD와 `out` 자체가 삭제 범위에 포함되는지 |
| 경로와 wildcard | `rm -rf out/*` | 시작 CWD와 `out` 아래의 일치 항목 |
| 디렉터리 전환 | `cd out && rm -rf *` | `cd` 성공 여부와 변경된 CWD |
| 변수 확장 | `rm -rf "$BUILD_DIR"` | 실행 시점의 변수 값과 quoting |

릴리스가 직접 예로 든 형태는 디렉터리 전환 행이다. Windows에서는 Drive letter 표기, Unix 스타일 경로, 공백과 escaping도 점검할 만하다. 각 항목의 지원 여부가 이번에 바뀌었는지는 공개되지 않았다.

## 두 명령의 실행 순서

`CDPATH`가 비어 있고 프로젝트 루트에서 시작한다고 가정한다.

| 조건 | `rm -rf out/*` | `cd out && rm -rf *` |
|---|---|---|
| `out/app.js` 존재 | `out/app.js`를 인자로 전달 | `out`으로 이동한 뒤 `app.js`를 전달 |
| `out` 없음, 기본 glob 설정 | `out/*`가 그대로 전달되고 `-f`가 없는 경로를 무시 | `cd` 실패로 `rm` 미실행 |
| 성공 후 같은 Shell의 CWD | 프로젝트 루트 | `out` |

따라서 이어서 상대 경로로 로그를 저장하면 위치가 달라질 수 있다. 별도 subshell을 사용하면 그 안에서 바뀐 CWD는 부모 Shell에 남지 않는다.

## 어떤 숨김 파일이 영향을 받을까?

```text
out/
├── .keep
├── app.js
└── assets/
    └── .manifest
```

기본 Bash 설정에서 `*`는 `app.js`와 `assets`로 확장된다. `.keep`는 첫 단계에서 제외된다. 반면 `assets`는 디렉터리 전체가 `rm -r`의 인자가 되므로 그 안의 `.manifest`도 삭제 범위에 들어간다. **최초 인자 목록과 재귀 처리 범위를 따로 확인해야 한다.**

## 검토 순서

다음은 사람이 명령을 검토하기 위한 개념 모델이다. Claude Code의 내부 구현은 공개 자료로 확인할 수 없다.

1. **Command Parsing** — 명령, 옵션, 인자와 `&&`를 구분한다.
2. **Execution Context Analysis** — 시작 CWD와 `cd` 성공·실패 경로를 나눈다.
3. **Target Resolution** — 변경된 경로에서 glob이 만드는 인자를 찾는다.
4. **Safety Inspection** — 재귀 처리되는 하위 항목과 보존할 파일을 대조한다.
5. **Policy Decision** — 범위가 불확실하면 실행을 보류하고 경로를 다시 확인한다.

[GNU Coreutils · rm](https://www.gnu.org/software/coreutils/manual/html_node/rm-invocation.html)에서 `-r`의 동작을 확인할 수 있다.

[[tech/devtools/claude-code-auto-mode/README|학습 경로로 돌아가기]]

## Sources

- [Anthropic · Claude Code v2.1.358](https://github.com/anthropics/claude-code/releases/tag/v2.1.358)
- [GNU Bash · Filename Expansion](https://www.gnu.org/software/bash/manual/html_node/Filename-Expansion.html)
- [GNU Bash · Lists of Commands](https://www.gnu.org/software/bash/manual/html_node/Lists.html)
