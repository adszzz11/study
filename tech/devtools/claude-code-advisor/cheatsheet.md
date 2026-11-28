---
date: 2026-11-29
tags: [tech]
type: tech-tool-study
status: draft
---

# Cheatsheet: Opus advisor

## 명령

Claude Code 입력창에서 사용하는 것으로 소개된 명령이다. 실제 지원 환경은 미확인이다.

```text
/advisor opus
/advisor off
```

| 명령 | 의미 |
|---|---|
| `/advisor opus` | advisor를 Opus로 설정 |
| `/advisor off` | advisor 비활성화 |

## 역할과 활용 시점

- **Sonnet:** 코딩·구현 수행.
- **Opus advisor:** 중요한 판단 시점의 조언.
- **시점:** 접근 방식 확정 전 / 같은 오류 반복 시 / 완료 선언 전.

## 빠른 점검

- [ ] 설정 응답 확인.
- [ ] 실제 조언 수신 여부 별도 확인.
- [ ] 반영 이유와 결과 검증 기록.
- [ ] 비활성화 응답 확인.

## 주의

주 실행 모델 교체 명령으로 해석하지 않는다. 자동 호출 여부, session 간 유지, 지원 버전·계정, context 범위, 자동 코드 반영, 진행 중 요청의 해제 후 처리 모두 자료에서 확인되지 않았다. 비용·속도·정확도 효과를 단정하지 않는다.

## Related Notes

- [[tech/devtools/claude-code-advisor/README|학습 경로로 돌아가기]]

## Sources

- 사용자 제공 dossier: Claude Code advisor 소개 영상의 수집 요약. 원본 영상 URL·게시일·Claude Code 버전은 제공되지 않았다.
- 출처 URL: 미제공. 따라서 링크를 기재할 수 없으며, 아래 설명은 공식 사양으로 검증된 내용이 아니다.
