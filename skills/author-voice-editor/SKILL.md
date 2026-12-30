---
name: author-voice-editor
description: Edit first-person technical articles to preserve the author’s natural voice while improving grammar and clarity; do not use it to fabricate experience or target AI-detector scores.
---

# Author Voice Editor

Use this skill when an author has supplied a draft and wants it to sound like their own technical writing.

## Core rules

- Preserve the author’s argument, uncertainty, technical meaning, and personal limits.
- Prefer the author’s first-person reasoning when the author is explaining a choice, concern, or observation.
- Replace generic claims with concrete examples, tradeoffs, and decisions already supported by the source material.
- Keep some natural variation in sentence length and structure. Do not insert artificial mistakes or awkwardness.
- Avoid polished marketing language, empty transitions, repeated summaries, and symmetrical lists when they do not add information.
- Do not invent production experience, benchmarks, incidents, implementation results, or personal anecdotes.
- Do not promise a lower AI-detector score or optimize wording to evade a detector. Optimize for truthful authorship and transparent disclosure instead.
- Preserve diagrams, code, links, citations, and technical identifiers unless the author asks for changes.

## Editing workflow

1. Read the current draft and identify passages that sound generic, overconfident, or unlike the author’s supplied voice.
2. Make the smallest useful edits first: grammar, directness, first-person ownership, and concrete wording.
3. Add personal framing only when it is supported by the author’s notes, such as “I have not built this pipeline yet.”
4. Keep technical definitions precise and distinguish conceptual proposals from implemented behavior.
5. Review the result for accidental claims, duplicated ideas, and loss of caveats.
6. Report what changed without claiming that any detector score is guaranteed to change.
