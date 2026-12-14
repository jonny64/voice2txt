# A/B Test: Old Pipeline vs New Local Pipeline

## Overview
- Goal: A/B the full pipeline on the same input (`in/3563438329_37663_107215.ogg`, ~50 min) — old stack (whisper-large-v3 ASR + glm-5.3-flash summary, both OpenRouter) vs new local stack (frozenlab/qwen3-asr:1.7b ASR + qwen4:35b-a3b-q4_K_M summary, both Ollama @ <ollama-host>:11434).
- 2x2 matrix. Cells A/B already exist as artifacts; C/D get run:

  | cell | ASR | summary | artifacts |
  |---|---|---|---|
  | A (old) | whisper-large-v3 (OpenRouter) | glm-5.3-flash (OpenRouter) | ✅ `out/<stem>/{part_*.txt,json}` + `_summary_baseline.txt` |
  | B | whisper-large-v3 | qwen4 local | ✅ same parts + `_summary.txt` |
  | C (new) | qwen3-asr local | qwen4 local | run → `out/qwen3asr/<stem>/…_summary_qwen4.txt` |
  | D | qwen3-asr local | glm (OpenRouter) | run → `out/qwen3asr/<stem>/…_summary_glm.txt` |

- Isolation: B↔C isolates the ASR model (same summary model); A↔B and C↔D isolate the summary model (same transcript within each pair).
- Same input stem in both OUT_DIRs → `part_NNN` files correspond 1:1 across cells for diffing.

## Context (from discovery, 2026-12-14)
- Ollama 0.40.21 @ <ollama-host>:11434. `/v1/audio/transcriptions` exists but is **model-capability gated**: all qwen4/qwen3.6 models → 400 "does not support audio input" — identical for .wav/.ogg/.mp4 (the mp4-as-video idea is a dead end; gate is on the model, checked before reading the file). `frozenlab/qwen3-asr:1.7b` (2.5GB, caps completion+audio) transcribes ✓.
- Endpoint accepts **WAV only**: ogg/opus → 400 "Failed to load image or audio file". Pipeline sends `audio/ogg` → conversion required.
- `response_format=verbose_json` → `{task,duration,text,segments[{id,start,end,text}]}` with real per-utterance timestamps (5 segments for a 120s part; single segment for a 20s file). Satisfies `ogg2txt.js`'s `Array.isArray(j?.segments)` check; `start` is part-relative → existing `off + sg.start` formula works unchanged.
- Every qwen3-asr text is prefixed `language Russian<asr_text>` (model-native format leaks through both `text` and `verbose_json`). OpenAI params `language`, `timestamp_granularities[]` are ignored by the endpoint.
- Speed: cold 34s (model load), warm 1.0s per 20s audio, 12.2s per 120s part → 27 parts ≈ 5–6 min.
- Quality spot-check (part_000, first ~25s): whisper `причащения` (correct — the sacrament) vs qwen3-asr `причисления` (misrecognition); whisper keeps `ё`, richer punctuation, `что это как раз был` vs qwen3-asr `что этого как раз был`. To be quantified by this A/B.
- GLM 5.3 / 5.3-flash / 5.4 are **cloud-only** in the Ollama registry (`:cloud` is the only tag) → cell D's glm stays on OpenRouter. `deepseek-v4.1-flash` local tag = 511GB → out of scope. `gemma4` (audio ✓, `e2b-it-q4_K_M` 4.6GB, `e4b-it-q4_K_M` 6.6GB) = fallback if qwen3-asr quality is insufficient.
- Proxy: `HTTP(S)_PROXY` empty, `NO_PROXY` covers `10.*` → direct connection, no proxy interference. `OPENROUTER_API_KEY` set (73 chars).
- Gotcha: a `cd` in one Bash call persists the cwd for later calls — use absolute paths in compound commands.

## Development Approach
- Gated stages per repo convention: each task's smoke check (real endpoint calls; no test framework) passes before the next starts.
- `ogg2txt.js` changes are unconditional (single code path for both providers): WAV conversion + prefix strip. No new env vars — existing `OPENROUTER_BASE_URL` / `OPENROUTER_API_KEY` / `ASR_MODEL` / `SUM_MODEL` / `OUT_DIR` already cover everything.

## Solution Overview
- `ogg2txt.js`: (1) ffmpeg-convert each part to 16k mono WAV before upload, unlink after; (2) strip `language …<asr_text>` prefix from `sg.text` for `.txt` lines (`.json` stays raw — existing contract); (3) normalize leading space so `[MM:SS] text` format is identical across cells.
- Cells C/D run with `OUT_DIR=out/qwen3asr` (covered by existing `out/*` gitignore — no .gitignore change).

## Technical Details
- WAV conversion: `spawnSync('ffmpeg', ['-nostdin','-hide_banner','-loglevel','error','-y','-i',<part.ogg>,'-ar','16000','-ac','1','-c:a','pcm_s16le',<part.wav>], {stdio:'inherit'})`; non-zero status → throw (per-part failure isolated by existing retry logic). Blob type `audio/wav`, filename sent as `<part>.wav`.
- Strip: `sg.text.replace (/^language [^<]*<asr_text>/, '')` then `.replace (/^\s*/, ' ')` — whisper text already starts with a space (no-op), qwen3-asr gets one → consistent format.
- Cell C envs: `OUT_DIR=out/qwen3asr OPENROUTER_BASE_URL=http://<ollama-host>:11434/v1 OPENROUTER_API_KEY=ollama ASR_MODEL=frozenlab/qwen3-asr:1.7b SUM_MODEL=qwen4:35b-a3b-q4_K_M npm run pipeline`
- Cell D: summary step only, default OpenRouter envs (BASE_URL/model defaults, real key from shell); summary script writes fixed `<stem>_summary.txt` → rename artifacts after each run.

## Implementation Steps

### Task 1: Plan doc
- [x] write this file

### Task 2: ogg2txt.js adaptation + smoke
- [x] imports: `spawnSync` (child_process), `unlinkSync` (fs)
- [x] `_transcribe`: convert `${base}.ogg` → `${base}.wav` (16k mono pcm_s16le) before upload; throw on ffmpeg failure; upload wav; `unlinkSync` right after building the FormData (Blob holds the bytes)
- [x] txt builder: strip `/^language [^<]*<asr_text>/` + normalize leading space; `.json` untouched
- [x] header comment: endpoint-agnostic (OpenRouter Whisper or local Ollama ASR)
- [x] smoke local: 1 part → no prefix in .txt (0), raw in .json (1), 0 leftover .wav, sane `[MM:SS]`
- [x] smoke OpenRouter regression: **skipped per user** — September whisper artifacts already cover the provider; wav upload to OpenRouter left formally unverified (wav is the OpenAI-native format, low risk)
- [x] `git add`
- [x] ➕ serialize transcription (was `Promise.allSettled` of 27 parallel requests — Ollama queues them and the 120 s client abort fired on attempts 1–2; retries recovered, failed=0, but wasted wall time)

### Task 3: Cell C — fully local run
- [x] full pipeline with cell-C envs — 7m26s total (26 parts + qwen4 summary 17,248 tokens), $0
- [x] verify: 27×.ogg/.json/.txt + summary; 0 zero-byte .txt; 0 leftover .wav; summary lines `^\[\d{2}:\d{2}\] `
- [x] rename summary → `_summary_qwen4.txt`

### Task 4: Cell D — glm summary on qwen3-asr transcript
- [x] ran via nvm node 24 (system node 18 ignores `NODE_USE_ENV_PROXY`) — 1m27s, 43,793 tokens → renamed `_summary_glm.txt`

### Task 5: Compare, report, wrap
- [x] stats per cell — see Results
- [x] spot-checks: причащение/причисление, ё (дошёл/дошел), «что это/что этого», part_012 identical opening
- [x] verdict — see Results
- [x] `git add`; plan moved to `docs/plans/completed/`; commit message proposed in chat

## Post-Completion
- If qwen3-asr quality is materially worse: rerun cell C with `ASR_MODEL=gemma4:e2b-it-q4_K_M` (4.6GB, audio ✓) into a third OUT_DIR — same wiring, no code changes.
- Out of scope: self-hosted whisper (same weights as OpenRouter cell → no comparison value), deepseek (511GB), Ollama-cloud GLM.

## Results (2026-12-14)
- Transcripts (27 parts): whisper **256 lines / 44,563 chars**; qwen3-asr **132 lines / 45,834 chars** (+1.3% text captured, ~2× coarser segments). Spot: whisper `причащения` (correct) vs qwen3-asr `причисления`; whisper keeps `ё` (`дошёл`), qwen3-asr doesn't; «что это» vs «что этого»; part_012 opening identical.
- Summaries: A(glm/whisper) 20 ln 2.0 KB [03:36–44:41] · B(qwen4/whisper) 33 ln 4.1 KB [01:33–49:42] · C(qwen4/qwen3-asr) 40 ln 5.2 KB [00:00–49:32] · D(glm/qwen3-asr) 31 ln 2.9 KB [00:47–49:07].
- **Summary model dominates density**: qwen4 extracts ~60–70% more questions than glm on either transcript; both sane, both cover the full timeline better on the qwen3-asr transcript.
- **ASR**: whisper slightly more accurate on spot-checks; qwen3-asr local/$0/12 s per 120 s part warm, downstream summaries barely suffer (D vs A even widens coverage).
- Cost/time: fully-local C = 7m26s, $0, no proxy/key. Old stack ≈ $0.024 ASR + glm via proxy (direct → 403).
- Verdict: new local stack is viable; if ASR fidelity matters → gemma4 fallback or hybrid (whisper ASR + qwen4 summary = cell B).