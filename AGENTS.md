# bayeslearner-advalgos

## What this is

A Quarto book of companion notes for Harvard COMPSCI 224 — Advanced Algorithms, built by turning YouTube lecture transcripts into self-contained chapters. Each chapter is one lecture, reorganised for clarity rather than transcribed: intuition before math, for a graduate reader with CLRS-level algorithms, probability and mathematical maturity.

## Decided: do not substitute

None yet.

## Read first

1. `prompts/lecture-to-qmd.qmd`: the binding conversion prompt — chapter structure, voice, math, diagram, callout and code conventions, and the course placeholders.
2. `index.qmd`: the book's front page.
3. `docs/design/00-project-notes.md`: the TikZ toolchain setup and known build/tooling issues.
4. `_quarto.yml`: the parts and lecture order.

## Where the work stands

Look here; this file does not say.

- Chapters: `lectures/NN-slug.qmd`, in the order set by `_quarto.yml`.
- Raw transcripts: `transcripts/`.
- Older entry file: `docs/history/entry-file-2026-12-06.md`.

## Rules for this project

- Load `house-rules`, `work-discipline`, `house-facts`, `technical-writing` before the first tool call.
- Treat `prompts/lecture-to-qmd.qmd` as binding. When a request conflicts with it, flag the conflict and propose either updating the prompt or a one-off exception; never diverge silently.
- Notes are not transcripts: reorganise freely for clarity, keep the lecturer's worked examples, drop filler without comment.
- Visualization is critical: one diagram every 400–600 words, step-by-step state diagrams over abstract architecture boxes.
- `python` blocks stay non-executable (plain ` ```python `) until a working environment is wired up.
- Never invent a citation, a quote, or an FAQ question. Mark additions beyond the lecture with the "Aside (mine, not the lecturer's)" callout.
- New-lecture workflow: get the transcript (the user pastes it, or run `download_transcripts.py <playlist_or_video_url> transcripts/`; try one video first; on HTTP 429 use another network or `yt-dlp --write-auto-sub`), save it in `transcripts/`, fill the prompt placeholders, write `lectures/NN-slug.qmd`, add it to `_quarto.yml`, render, then read the rendered chapter end to end.

## Layout and commands

- `lectures/`: one `.qmd` per lecture. `transcripts/`: the raw YouTube transcripts.
- `prompts/lecture-to-qmd.qmd`: the conversion prompt. `index.qmd`: the front page. `_quarto.yml`: book config.
- `download_transcripts.py`: fetches transcripts (needs `youtube-transcript-api` and `yt-dlp`).

```bash
pip install youtube-transcript-api yt-dlp
python download_transcripts.py <playlist_or_video_url> transcripts/
quarto preview             # live-reload while editing
quarto render --to html    # full HTML build
quarto render --to pdf     # PDF build (requires TinyTeX)
```
