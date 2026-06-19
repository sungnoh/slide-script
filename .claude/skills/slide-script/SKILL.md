---
name: slide-script
description: 슬라이드 발표 대본 생성·교정 — 한글 받아쓰기를 간결한 영어 대본으로, 또는 영어 초안을 교정. 기본은 채팅에 결과만 표시하고, 명시적 요청 시에만 발표자 노트에 반영.
---

## When to use
Use when the user wants a concise English speaker script for a presentation slide.
- The user posts Korean content (often dictated / STT) and wants it turned into an English script.
- The user posts a draft English script and wants it polished.
- The user says "대본", "대본 만들어줘", "영어 대본", or asks to apply with "수정 부탁".

## Inputs
- content — the user's Korean dictation or a draft English script.
- target — the slide whose speaker notes may receive the script (default: the currently selected slide).

## Goal
A concise, polished English speaker script is shown in chat — and, ONLY when the user explicitly asks to apply it, written into the target slide's speaker notes.

## Steps

### 1. Produce or polish the script
- If the user posts Korean (often dictated/STT), translate it into a concise English speaker script — as tight as possible.
- If the user posts a draft English script, return a polished/corrected version only and briefly note the key fixes.
- Style rules: no preamble or framing; no rhetorical/leading questions; state the content directly. Reading the slide body text as-is is acceptable.
- Show the result in chat only.
**Done when:** the polished English script is shown in chat.
**Rule:** do NOT edit the slide or speaker notes at this step.

### 2. Apply to speaker notes (only on explicit request)
- Trigger: the user says "수정 부탁" or otherwise explicitly asks to apply it.
- Write the script into the notesSlide body placeholder (p:ph type="body"), NOT the slide body.
- Use edit_slide_xml on ppt/notesSlides/notesSlideN.xml. txBody is in the p: namespace; bodyPr/lstStyle/a:p are in the a: namespace. Preserve bodyPr and lstStyle.
**Done when:** the notes body shows the requested text.
**Rule:** never modify notes unless explicitly asked; make targeted edits; never overwrite or revert the user's own notes edits.
