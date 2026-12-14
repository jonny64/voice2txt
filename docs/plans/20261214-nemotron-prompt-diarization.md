# Nemotron Diarization via ASR Prompt (ogg2txt.js)

## Overview
- `ogg2txt.js` gains an env-gated `DIARIZE_PROMPT` (path to a prompt file). When set, its content is sent as the `prompt` form field on the transcription request; when unset, requests are byte-identical to today — whisper/qwen3-asr stacks never see it.
- For the Nemotron model the prompt switches on inline `<spk:N>` speaker tags; `ogg2txt.js` emits them 1:1 into the plain `.txt`: lines become `[MM:SS] [spk:0] text` (same `[MM:SS]` for splits inside one segment). No `.label.txt`, no label step, no summary file-selection changes.
- Pipeline chain on master (`split → txt → summary`) unchanged.

## Context (verified 2026-12-14)
- Model: `hf.co/maternion/Nemotron-3.5-Transcribe-30B-A4B-IQ-GGUF:IQ4_NL` on `http://10.98.0.55:11434` — registered audio-capable (mmproj encoder). The AtomicChat GGUF build is **not** (400 "does not support audio input"); IQ3_NL/Q2_NL quants don't run in Ollama.
- Ollama 0.40.21 `server/transcription.go` parses the multipart `prompt` and appends it to the system message as `" Context: " + req.Prompt` (`model/renderers/audio.go:121-123`). `diarize`/`timestamp_granularities` fields don't exist — only `prompt` is an injection point.
- Tested: `prompt='This is a two-speaker phone call. Put speaker tags <spk:0> and <spk:1> on the transcription, tagging every speaker change.'` → tags inline in `text`/`segments[].text`; 13 s per 120 s part, $0. Asking for `[Speaker N]` instead yields `<spk:N>` anyway — trained format, not negotiable.
- Model output shape: `text` + 5 clip `segments` (`start/end/text`, tags inline) per 120 s part. No word times, no speaker fields.
- Tag ids are clip-local: numbering can flip between clips (observed: part_000 clip 0 support=`spk:0`, clip 1 support=`spk:1`). Documented caveat — no role mapping in this plan; consumers must not assume `spk:0` is the same voice across parts.
- Output varies between identical runs («мне Залтана» vs «меня зовут Анна») — quality gates tolerate it.
- Raw artifacts from the verification runs: `out/nemotron/1790770744.46440_965625/*` and `/tmp/nemotron-diarize-test.json`.

## Development Approach
- **Branch: `master`** — `ogg2txt.js` is untouched by the speaker-labeling branch; this plan is independent of it (that branch's `.label.txt` machinery serves non-tagging ASR stacks and stays its own scope).
- Gated stages; local stack ($0, no proxy): `OPENROUTER_BASE_URL=http://10.98.0.55:11434/v1 OPENROUTER_API_KEY=ollama`.
- Surgical: `ogg2txt.js` (~15 lines), new `ogg_diarize_prompt.txt`, one sentence in `ogg_summary_prompt.txt`, README note.

## Solution Overview
- `ogg2txt.js`: `DIARIZE_PROMPT` set → read file (missing file = error) → `fd.append ('prompt', content)`. Segment→line mapping extended: `segment.text` split on `/<spk:\d>/` → one `[MM:SS] [spk:N] text` line per fragment (verbatim text, tag raw); no tags → today's `[MM:SS] text` line. `.txt` stays the sole output and idempotency key.
- `ogg_summary_prompt.txt`: one sentence — transcript lines may carry a second bracketed tag (`[spk:N]`); when present, copy it into the question line after the timestamp.
- Nemotron stack envs: `ASR_MODEL=hf.co/maternion/Nemotron-3.5-Transcribe-30B-A4B-IQ-GGUF:IQ4_NL DIARIZE_PROMPT=ogg_diarize_prompt.txt OUT_DIR=out/nemotron`.

## Technical Details
- Prompt file `ogg_diarize_prompt.txt` (verbatim tested string): `This is a two-speaker phone call. Put speaker tags <spk:0> and <spk:1> on the transcription, tagging every speaker change.`
- Tag regex `/<spk:\d>/g`; fragments keep whitespace as-is except trimming fragment edges; split fragments share the segment's `[MM:SS]` (`_ts (off + sg.start)` unchanged).
- The existing qwen3-asr `language …<asr_text>` prefix strip stays; it runs before tag splitting.
- Edge, note-only: speech literally containing `<spk:N>` would false-trigger the splitter; `ogg_label.js` must not be run on tagged `.txt` stacks (validator expects untagged sources).

## Implementation Steps

### Task 1: Plan doc
- [x] write this file

### Task 2: `ogg2txt.js` + `ogg_diarize_prompt.txt`
**Files:** Modify `ogg2txt.js`; Create `ogg_diarize_prompt.txt`
- [x] `DIARIZE_PROMPT` env → read file (missing → error) → `fd.append ('prompt', …)`; unset → request identical to today
- [x] tag-split in the segment mapping (`ogg2txt.js:107` area): `[MM:SS] [spk:N] text` fragments, same ts per segment
- [x] smoke 1 part: nemotron envs + `node ogg2txt.js in/1790770744.46440_965625.ogg 1` (`OUT_DIR=out/nemotron`, split first) → no `.label.txt`; first line `^\[00:00\] \[spk:0\] `; all lines `^\[\d{2}:\d{2}\] \[spk:\d\] `; rerun → part skipped (idempotent)
- [x] smoke no-env path: qwen3-asr 1 part, `DIARIZE_PROMPT` unset → `.txt` identical format to `out/qwen3asr/…` baseline (splitter inert without tags)
- [x] `git add`

### Task 3: full nemotron run
- [x] `OUT_DIR=out/nemotron node ogg_split.js in/1790770744.46440_965625.ogg` → 7 parts; nemotron envs `node ogg2txt.js …` → 7× tagged `.txt`, `failed=0`; grep-validate line regex on all 7
- [x] `git add`

### Task 4: summary end-to-end
**Files:** Modify `ogg_summary_prompt.txt`
- [ ] add the tag-carrying sentence (generic second-bracket wording)
- [ ] local qwen4 envs + `OUT_DIR=out/nemotron node ogg_summary.js in/1790770744.46440_965625.ogg` → summary written; question lines carry `[spk:N]` where the source line had one
- [ ] `git add`

### Task 5: quality pass
- [ ] tag review over the 7 `.txt`: part_000 first line `[spk:0]`; 00:44–00:47 crosstalk → support question tagged (minority tag of its clip); per-clip consistency; clip flips noted, not fixed
- [ ] verbatim check: `.txt` text minus `[MM:SS]`/`[spk:N]` == raw `segments[].text` minus tags (whitespace collapsed)
- [ ] `git add`

### Task 6: final
- [ ] README: `DIARIZE_PROMPT` env, `ogg_diarize_prompt.txt`, nemotron stack env block, tagged `.txt` line format
- [ ] rerun Task 2–4 smokes clean; propose commit message; commit on request; move plan to `docs/plans/completed/`

## Post-Completion
- Role mapping (`spk:N` → Support/User) and cross-clip flip reconciliation are deliberately out of scope — TBD if a real file needs attributed summaries beyond raw tags.
- Word-level timestamps and stable speaker identity remain OpenRouter/NeMo-Speech.cpp territory.
- Cross-stack A/B (nemotron vs whisper vs qwen3-asr transcripts + summaries) is a separate report task.
