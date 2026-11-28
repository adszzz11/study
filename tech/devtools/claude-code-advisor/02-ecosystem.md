---
date: 2026-11-29
tags: [tech]
type: tech-tool-study
status: draft
---

# Ecosystem: 모델 활용 방식 비교

## 비교 범위

수집 자료에는 경쟁 제품이나 다른 도구가 등장하지 않는다. 다음 표는 자료에서 언급한 활용 방식만 비교한다.

| 방식 | 역할 배치 | 활용 의도 | 자료의 한계 |
|---|---|---|---|
| 모든 단계에서 Opus 사용 | 작업 전반에 Opus 사용 | 영상에서 대비하는 대안 | 실행 절차·성능 자료 없음 |
| Sonnet + Opus advisor | Sonnet 구현, Opus 판단 시점 조언 | 구현과 조언 분담 | 호출 방식·비용·효과 측정 없음 |
| advisor 비활성화 | `/advisor off`로 조언 구성 해제 | advisor를 끔 | 다른 설정에 미치는 영향 미설명 |

## 선택 관점

- 구현과 조언을 분리해 관찰하려면 Sonnet + Opus advisor 흐름을 작은 작업에서 검증한다.
- advisor를 해제할 때는 `/advisor off` 이후 표시되는 설정 상태를 확인한다.
- 자료만으로 최적의 모델 조합이나 다른 도구 대비 우위를 평가하지 않는다.

비활성화가 주 실행 모델 변경, 작업 취소 또는 진행 중인 요청 중단을 뜻한다고 추정하지 않는다.

## Related Notes

- [[tech/devtools/claude-code-advisor/README|학습 경로로 돌아가기]]

## Sources

- 사용자 제공 dossier: Claude Code advisor 소개 영상의 수집 요약. 원본 영상 URL·게시일·Claude Code 버전은 제공되지 않았다.
- 출처 URL: 미제공. 따라서 링크를 기재할 수 없으며, 아래 설명은 공식 사양으로 검증된 내용이 아니다.
