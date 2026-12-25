---
date: 2026-12-26
tags: [tech]
type: tech-tool-study
status: draft
---

# Visualize 빠른 참조

## 요청 작성

Claude Code·Antigravity는 `/visualize`, Codex는 `$visualize`로 시작한다.

```text
$visualize [주제]를 [대상 학습자]에게 설명해 줘.
[입력 하나]를 [범위]에서 바꾸고 [출력과 단위]를 표시해 줘.
[특정 단계]에서 멈춰 다음 결과를 예측하게 해 줘.
가정과 출처, 테스트 결과, 독립형 HTML 경로를 알려 줘.
```

| 관찰 대상 | 표현 | 첫 검사 |
|---|---|---|
| 내부 구조·유체 경로 | Engine A / 3D Cutaway | 회전 시 가림과 단면 위치 |
| 순서·교체·의존성 | Engine C / 2D Rails | 전후 항목의 ID와 이동 방향 |

## 증상별 확인 순서

- **호출이 안 됨** → Agent별 설치 디렉터리 → 저장소 이름과 출처 → 새 세션
- **HTML은 생성됐지만 검사가 멈춤** → Chrome 설치 → `CHROME_PATH` → sandbox 권한
- **해설이 안 들림** → 최초 Kokoro 다운로드 → 음성 빌드 결과 → 재생 버튼
- **과제 판정이 이상함** → 원본 값 → 단위 환산 → 반올림 → 판정 시점

## 공유 직전

- [ ] 최소·최대·경계 입력을 독립 기대값과 대조했다.
- [ ] 초기화 후 같은 조작으로 같은 결과를 얻었다.
- [ ] 네트워크를 끊고 파일을 다시 열어 조작과 해설을 확인했다.
- [ ] 음성 없이도 단계 설명을 읽을 수 있고 색상 외에 라벨로 경로를 구분할 수 있다.
- [ ] 출처와 근사 조건을 표시하고 최종 수정 후 브라우저 검사를 다시 실행했다.

설치 명령과 검사 예시는 [[tech/ai/visualize-agent-skill/04-learning/01-getting-started|시작하기]]에서 확인한다.

[[tech/ai/visualize-agent-skill/README|Visualize 학습 경로로 돌아가기]]

## Sources

- https://github.com/Aaryan1524/Visualize
- https://github.com/Aaryan1524/Visualize#install
