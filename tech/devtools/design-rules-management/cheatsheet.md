---
date: 2026-12-06
tags: [tech]
type: tech-tool-study
status: draft
---

# Cheatsheet

## 규칙 작성 틀

```markdown
## <화면 또는 component>

- 적용 범위 — <새 화면, 수정 화면, 적용 시점>
- 조건 — <상태 또는 사용자 행동>
- 기대 결과 — <화면 또는 동작에서 확인할 결과>
- 예외 — <예외 조건과 그때의 결과>
- 구현 참조 — <공용 component 또는 design token 경로>
- 검증 — <재현 절차와 기대 결과>
```

| 상황 | 바로 쓸 수 있는 예시 |
|---|---|
| 제출 중 | 제출 요청이 진행되는 동안 제출 버튼을 disabled 상태로 표시한다. |
| 필드 오류 | 한 필드의 검증 오류는 해당 필드 바로 아래에 표시한다. |
| 폼 전체 오류 | 여러 필드에 걸친 오류는 폼 상단에 표시한다. |
| 빈 목록 | 조회가 성공하고 결과가 0개이면 empty 안내를 표시한다. |
| 조회 실패 | 오류를 표시하고, 재시도를 누르면 loading 상태로 돌아간다. |

## 리뷰 체크리스트

- [ ] 변경한 화면이 규칙의 적용 범위에 들어가는지 확인했다.
- [ ] 정상 상태와 경계 조건을 각각 재현했다.
- [ ] 공용 component와 token의 참조 위치를 확인했다.
- [ ] 예외에 해당하는 화면과 이후에 전환할 화면을 기록했다.
- [ ] 자동 검증할 항목과 화면에서 판단할 항목의 확인 결과를 남겼다.

## Related Notes

- [[tech/devtools/design-rules-management/README|학습 경로]]

## Sources

- 공개 DESIGN.md 사례 · [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md)
