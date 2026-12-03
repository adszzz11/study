---
date: 2026-12-04
tags: [tech]
type: tech-tool-study
status: draft
---

# Cheatsheet

| 할 일 | 사용할 기능 |
|---|---|
| 후보 찾기 | 분류·검색 또는 Skill에 자연어로 요청 |
| 동작 비교 | 자동 시연을 본 뒤 직접 조작하고 단독 HTML로 재현 |
| AI 도구에 전달 | **프롬프트 복사** 또는 Skill에 요소 번호와 적용 위치 전달 |
| 테마 연결 | `--ux-*`를 프로젝트 변수에 매핑 |
| 범위 지정 | `.ux`·`.uNNN`을 확인하고 이벤트 조회를 인스턴스에 한정 |

```bash
npx skills add Seokwoooo/lucian-uxui
```

```text
$lucian-uxui로 <요소 번호>를 <화면과 삽입 위치>에 적용해 줘.
<기존 컴포넌트와 테마 토큰>을 재사용해 줘.
<상태 전이, 키보드 동작, 데이터 연결>이 완료되면 확인 결과를 알려 줘.
```

- [ ] 단독 HTML에서 재현한 기준 동작과 통합 결과를 비교했다.
- [ ] 키보드 조작과 라이트·다크 테마의 포커스 표시를 확인했다.
- [ ] 반복 배치한 인스턴스와 공유 상태가 의도대로 동작한다.
- [ ] 비동기 흐름의 실패, 재시도, 연속 입력을 재현했다.

[[tech/devtools/agent-ui-pattern-catalog-148b99aa/README|학습 경로]]

## Sources

- 반출 방식, Agent Skill 안내, 개발 메모. https://lucianlabs.dev/uxui-prompt/
