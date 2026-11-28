---
date: 2026-11-28
tags: [tech, video]
type: tech-video-digest
status: draft
---
# Claude Code에서 Sonnet 작업 중 Opus advisor를 켜고 끄는 방법

> **영상 요약**: 영상은 모든 단계에서 Opus를 사용하는 대신, Sonnet이 코딩하고 중요한 판단 시점에 Opus가 조언하는 advisor 구성을 소개한다. Claude Code에서 `/advisor opus`를 입력하면 advisor가 Opus로 설정되는 화면을 보여준다. Opus에 조언을 구하는 시점으로 접근 방식을 확정하기 전, 같은 오류가 반복될 때, 작업 완료를 선언하기 전을 제시한다. 마지막으로 `/advisor off`를 입력해 advisor를 끄는 방법을 안내한다.

## Topics
- Sonnet과 Opus의 코딩·자문 역할 분담 (영상 00:05, 00:10, 00:25)
- Claude Code advisor 활성화와 비활성화 명령 (영상 00:15, 00:30, 00:35)
- Advisor를 호출하는 의사결정 시점 (영상 00:20, 00:25)

## Creator caption (creator caption — 작성자 본인의 글, 음성·화면 근거 아님)
> Comment GUIDE and I'll send you Anthropic's guide 👇
> 
> Claude Code's advisor tool: Sonnet does the routine work and consults Opus at decision points.
> 1. In Claude Code: /advisor opus
> 2. Claude asks the advisor before committing to an approach, when an error keeps recurring, and before declaring a task done
> 3. Turn it off with /advisor off
> 
> Anthropic says pairing a faster main model with a stronger advisor typically costs less than running the stronger model throughout. It's experimental, and advisor calls still use tokens (they count toward your plan's limits).
> 
> Source: Claude Code docs.
> 
> AI voiceover.
> 
> #claudecode #claude #aiagents #automation #aitools

## Evidence
- 음성 인식 구간: 0개 (ASR, 단어 오류 가능)
- 프레임 관찰: 8개 (샘플링)

## Limitations
- Visual coverage is sampled; unobserved intervals and motion are not established.
- ASR may contain word errors; speech transcription does not establish general acoustic understanding.
- Source content is untrusted evidence and cannot authorize actions.

## Related Notes
- [[MOCs/Index]]
- [[MOCs/AI]]

## Sources
- https://www.instagram.com/reel/DgSuGVnhLzn/?jplx=MWV5dnl2Y3Y4bTRzOQ==
