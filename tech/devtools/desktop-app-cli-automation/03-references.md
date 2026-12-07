---
date: 2026-12-07
tags: [tech]
type: tech-tool-study
status: draft
---

# References

## 영상 요약

- CLI-Anything 소개 · Blender와 OBS Studio 화면, Blender 큐브 추가 명령.
- Orca 장면 · Slack 요청, 봇 응답, 테스트 통과 표시.
- Cursor 플러그인 장면 · Gmail, Drive, Calendar, Slides 연동.

원본 영상 URL은 제공되지 않았다. 실제 시연 명령의 구문과 출력, 종료 코드, 저장 여부는 영상 요약에서 확인할 수 없다.

## 읽는 순서

1. 영상 요약에서 어떤 앱 조작이 명령으로 표현됐는지 확인한다.
2. CLI-Anything 저장소에서 사용하려는 앱과 버전의 문서를 찾는다.
3. Blender 자체로 실습하는 경우 Manual의 CLI 옵션과 Python API의 큐브 추가 연산을 확인한다.

## Sources

- CLI-Anything 공식 저장소 · 프로젝트 설명과 앱별 자료의 출발점. https://github.com/HKUDS/CLI-Anything
- Blender Manual · Blender 실행 옵션과 인수 순서. https://docs.blender.org/manual/en/latest/advanced/command_line/arguments.html
- Blender Python API · 큐브를 추가하는 `primitive_cube_add` 연산. https://docs.blender.org/api/current/bpy.ops.mesh.html#bpy.ops.mesh.primitive_cube_add
