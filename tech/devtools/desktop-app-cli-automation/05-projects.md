---
date: 2026-12-07
tags: [tech]
type: tech-tool-study
status: draft
---

# Projects

## 1. Blender 장면 생성

실습용 프로젝트의 빈 장면을 준비한다. 매번 추가하는 조작과 이름으로 상태를 확보하는 조작을 각각 실행한다. 실험 사이에만 장면을 초기화한다.

- **완료 기준** · 각 실험에서 1회와 2회 실행 후의 객체 수가 각각 `1 → 2`, `1 → 1`과 일치한다.

## 2. 프로젝트 저장 검증

큐브를 추가하고 지정한 실습용 `.blend` 파일에 저장한다. 다른 장면이나 파일을 열었다가 지정 경로의 파일을 다시 열어 확인한다.

- **완료 기준** · 지정 파일의 기대 장면에 큐브가 남아 있다. 저장이 실패했을 때 열린 장면의 검증 결과와 파일 검증 결과를 각각 기록한다.

## 3. 작업 요청과 결과 보고

Orca 장면에서 본 요청과 결과 전달 흐름을 참고해, 앞에서 검증한 앱 조작을 요청하는 메시지와 응답 형식을 설계한다. 성공 케이스와 존재하지 않는 장면을 지정한 실패 케이스로 응답을 비교한다.

```json
{
  "project": "practice.blend",
  "scene": "Practice",
  "expected_cube_count": 1,
  "observed_cube_count": 1,
  "verification": "scene",
  "status": "passed"
}
```

- **완료 기준** · 응답에서 작업 대상, 기대값, 검증 범위를 확인할 수 있다. 실패 케이스에서는 실패 단계와 이유가 표시된다.

## Sources

- 제공된 영상 요약 · CLI-Anything 큐브 추가와 Orca 요청·응답 장면, 원본 URL 미제공.
- Blender Manual · Blender CLI 실습을 위한 보충 문서. https://docs.blender.org/manual/en/latest/advanced/command_line/arguments.html
