# trama — v1 Architecture & Implementation Spec

> **Status:** Pre-implementation handoff spec. Archive or delete this file once v1 ships and its invariants live in `tests/invariants_test.go`.

## 1. Goal & Scope

Build **v1** of `trama`: a headless, single-binary (`CGO_ENABLED=0`) Go CLI that ingests a local folder of raw interview footage, isolates the cleanest audio channel per clip, transcribes with word-level timestamps, builds a brief-guided (or offline mechanical) rough cut, and compiles frame-accurate NLE timelines (**FCP 7 XML**, **OpenTimelineIO `.otio`**, **Paper-Edit Markdown**, and optional **FFmpeg preview MP4**).

### Strictly In Scope (v1)
* Local folder media scanning + fast partial-file content hashing (`.trama/` cache)
* `ffprobe` metadata extraction + multi-channel audio audit (auto-select cleanest voice channel via speech-band SNR)
* Pluggable `Transcriber` interface:
  1. **Gemini API** (wired first — single `GEMINI_API_KEY` runs full pipeline end-to-end)
  2. **`whisper.cpp`** local CLI adapter (`whisper-cli -ojf` — offline/free STT)
  3. **Transcript import (`--transcript`)** — ingest pre-existing transcripts exported from Premiere Pro (`.json` / `.srt` / `.txt`) without re-transcribing
* Pluggable `EditorLLM` interface — **primary v1 value: shaping the interview story against the brief**:
  1. **Gemini API** (wired first) — structures beats/narrative arc across 1–N interviewees against `brief.md`, cuts tangents/bad takes/interviewer Qs, supports fast multi-variant cuts (`--duration`, `--angle`) from cached transcripts
  2. **`--no-llm` deterministic mode** (offline filler/silence/speaker cleanup)
* Editable Paper-Edit round-trip (`roughcut.md` / `plan.json` → `trama export`) so an editor can reorder or drop beats before compiling the final XML
* Deterministic Cut Refiner (filler stripping, pause trimming, transient-safe padding, micro-gap coalescing, frame-grid snapping, jump-cut markers, optional 4K-in-1080p punch-in scaling, audio micro-crossfades)
* Native Go Exporters: FCP 7 XML (`xmeml` v5), OpenTimelineIO (`.otio`), Paper-Edit Markdown (`.md`), and FFmpeg 720p preview (`.mp4`)
* YAML workflow profile support (e.g., `profiles/pal-interview.yaml`)

### Deferred to v2 / v3
* **v2:** B-roll integration — supports **both** raw `--broll` folder scene detection/multimodal tagging AND ingesting **pre-made B-roll selects timelines (`.xml`/`.otio`)** to match and layer B-roll on V2 over interview jump cuts (audio stripped).
* **v3:** `trama mcp` server, FCPXML v1.11 / CMX 3600 EDL exporters, Deepgram/Claude/OpenAI/Ollama adapters, optional local web paper-edit review UI.
* **Explicitly out of scope:** Color grading (stays in Premiere/DaVinci).

---

## 2. System Pipeline

```text
Raw Shoot Folder + Optional brief.md + Optional profile.yaml
        │
        ▼
1. Scanner & Fast File Hasher (internal/cache)
   - Hash = sha256(file_size || first_64KB || last_64KB)
   - Cache dir: .trama/assets/<asset_id>/
        │
        ▼
2. Media Probe & Multi-Channel Audio Audit (internal/media, internal/audio)
   - Concurrent goroutine worker pool (bounded by runtime.NumCPU())
   - ffprobe: width, height, r_frame_rate, duration, start_timecode, audio streams/channels
   - ffmpeg: splits channels, filters 120–3400 Hz speech band, ranks SNR, picks cleanest lav/boom
   - Extracts 16 kHz mono voice.wav from winning channel
        │
        ▼
3. Word-Level Transcriber (internal/transcribe)
   - Transcriber interface → normalized Transcript JSON (utterances + integer word IDs)
   - Providers: gemini (default v1) | whisper (local whisper-cli) | import (Premiere JSON/SRT/TXT)
        │
        ▼
4A. Interview Story Shaping (internal/edit/llm)  [skipped if --no-llm]
   - Input: compact numbered utterances/words + speaker tags + brief.md + target duration/style
   - Builds narrative arc & beats across 1–N interviewees, drops off-brief tangents & interviewer Qs
   - Output: strict JSON EditPlan referencing INTEGER WORD/UTTERANCE IDs ONLY (editable before export)
   - Never ask an LLM to output floating-point timestamps
        │
        ▼
4B. Deterministic Cut Refiner (internal/edit/refine.go)
   - Resolves word IDs → exact ms ranges
   - Strips flagged fillers + trims pauses > max_pause_ms down to target_pause_ms
   - Applies transient-safe head/tail padding (default 40ms / 60ms)
   - Coalesces gaps < 180ms within same clip
   - Snaps every cut to RationalTime sequence frame grid
   - Flags JumpCuts (same source clip, prev.OutFrame != next.InFrame)
   - Optionally alternates 4K punch-in scale (fit → punch_in_scale_pct, capped <= 100%)
   - Adds short audio micro-crossfade transitions (default 2 frames)
        │
        ▼
5. Canonical Timeline IR (internal/timeline) → Exporters (internal/export/*)
   - fcp7xml: Premiere Pro & DaVinci Resolve xmeml v5 (roughcut.xml)
   - otio: Native OpenTimelineIO Timeline.1 JSON (roughcut.otio)
   - markdown: Human-readable producer script with TCs & [JUMP CUT] tags (roughcut.md)
   - preview: Fast FFmpeg 720p H.264 preview render (preview.mp4, via --preview)
```

---

## 3. Core Contracts & Invariants

### Exact Frame Math (`internal/timeline`)
All sequence and source clip timing MUST use exact integer frames + rational rates:

```go
type RationalRate struct {
    Num int64 // e.g., 25, 24000, 30000, 50
    Den int64 // e.g., 1,  1001,  1001,  1
}

type RationalTime struct {
    Value int64        // frame count
    Rate  RationalRate
}

type TimeRange struct {
    Start    RationalTime
    Duration RationalTime
}
```
* Never store timeline cuts as `float64` seconds. Convert `ms → frame` once at the boundary using exact rational arithmetic (`math/big` or checked `int64` rounding).
* `ntsc` flag in FCP 7 XML is `TRUE` iff `Den == 1001` (23.976, 29.97, 59.94) and `FALSE` for integer rates (24, 25, 30, 50, 60).

### Transcript Schema (`internal/transcribe`)
```go
type Word struct {
    ID         int     `json:"id"`
    Text       string  `json:"text"`
    StartMS    int64   `json:"start_ms"`
    EndMS      int64   `json:"end_ms"`
    Confidence float64 `json:"confidence,omitempty"`
    IsFiller   bool    `json:"is_filler,omitempty"`
}

type Utterance struct {
    ID      int    `json:"id"`
    Speaker string `json:"speaker"`
    Role    string `json:"role,omitempty"` // interviewer | subject | unknown
    Words   []Word `json:"words"`
}

type Transcript struct {
    AssetID      string      `json:"asset_id"`
    SourcePath   string      `json:"source_path"`
    AudioChannel int         `json:"audio_channel"` // 1-indexed selected source channel
    Utterances   []Utterance `json:"utterances"`
}
```

### FCP 7 XML (`xmeml` v5) Requirements (`internal/export/fcp7xml`)
* Must import cleanly into both **Adobe Premiere Pro** and **DaVinci Resolve**.
* Encode `pathurl` properly across OSes (`file://localhost/C%3A/path/to/clip.mp4` on Windows; `file://localhost/Users/...` on macOS) with proper percent-encoding for spaces and Unicode characters.
* Support multi-channel cinema audio (`backup_channels: solo | mute`):
  * `solo`: route only the winning voice channel to `A1`.
  * `mute`: place winning channel active on `A1` and remaining channels muted on `A2..An` for non-destructive editor recovery.
* Scaling for mismatched resolutions (e.g., 4K clip in 1080p sequence):
  * `fill` mode: `scale = max(seqW/srcW, seqH/srcH) * 100`
  * `fit` mode: `scale = min(seqW/srcW, seqH/srcH) * 100`
  * Emit Premiere-compatible `Basic Motion` → `Scale` parameter when `scale != 100` or when punch-in is active.
* Emit sequence `<marker>` elements at every jump-cut boundary (`"JUMP CUT - cover with B-roll"`).
* Emit short `Constant Power` audio crossfade transitions between adjacent cuts when configured.

### OpenTimelineIO Requirements (`internal/export/otio`)
* Emit valid `OTIO_SCHEMA: "Timeline.1"` JSON directly from Go structs (`Stack.1`, `Track.1`, `Clip.2`, `ExternalReference.1`, `Marker.2`, `TimeRange`, `RationalTime`).
* No Python dependency.

---

## 4. CLI Subcommands & Configuration

```text
trama scan <dir>       Probe media, audit audio channels, print summary table
trama transcribe <dir> Extract winning audio WAVs and populate .trama/ transcripts
trama cut <dir>        Run editorial selection + refiner → canonical timeline.otio + roughcut.md
trama export <otio>    Export canonical timeline to premiere-xml | otio | markdown | preview-mp4
trama build <dir>      Full pipeline: scan → transcribe → cut → export
```

Configuration precedence: **CLI flags > `--profile <yaml>` > `./trama.yaml` > built-in defaults**.
API keys come strictly from environment variables (`GEMINI_API_KEY`, etc.)—never stored in profiles or cache files.

---

## 5. Repository Layout

```text
trama/
├── cmd/trama/               # CLI entrypoint & subcommand wiring
├── internal/
│   ├── cache/               # Partial-file hasher + .trama/ JSON store
│   ├── config/              # Profile YAML + flag/env config resolution
│   ├── media/               # ffprobe runner + stream/timecode metadata parser
│   ├── audio/               # Multi-channel splitter + speech-band SNR ranker + WAV extractor
│   ├── transcribe/          # Transcriber interface + gemini & whisper.cpp adapters
│   ├── edit/
│   │   ├── llm/             # EditorLLM interface + gemini adapter
│   │   ├── prompt.go        # Word-ID prompt builder + strict JSON parser
│   │   └── refine.go        # Deterministic cleanup, padding, coalescing, jump-cut & punch-in pass
│   ├── timeline/            # RationalRate, RationalTime, TimeRange, canonical Timeline IR
│   └── export/
│       ├── fcp7xml/         # Premiere Pro / DaVinci Resolve xmeml v5 compiler
│       ├── otio/            # Native OpenTimelineIO Timeline.1 JSON compiler
│       ├── markdown/        # Producer paper-edit script generator
│       └── preview/         # Fast FFmpeg 720p preview renderer
├── profiles/                # Shareable workflow YAML presets (pal-interview.yaml, etc.)
└── tests/
    └── invariants_test.go   # Synthetic FFmpeg E2E + golden XML/OTIO + frame-math invariants
```

---

## 6. Build Plan (Phase 1 → Phase 2)

### Phase 1 — Foundation (Single Agent, Lock Contracts)
1. Initialize `go.mod` (`github.com/jotadebeese/trama`) and shared packages:
   * `internal/config` (struct + YAML loader + defaults)
   * `internal/cache` (fast partial-file hasher + `.trama/` JSON store)
   * `internal/timeline` (exact rational frame math + canonical IR + unit tests)
   * Interface definitions in `internal/media`, `internal/audio`, `internal/transcribe`, `internal/edit`, `internal/export`
2. Verify `go test -race ./...` passes cleanly before parallelizing.

### Phase 2 — Parallel Vertical Slices (Zero File Overlap)
* **Slice A (`internal/media`, `internal/audio`):** `ffprobe` parser, multi-channel SNR auditor, 16 kHz WAV extractor, unit tests using FFmpeg `lavfi` synthetic multi-channel clips (1 voice/tone channel + 3 silent/noise channels).
* **Slice B (`internal/transcribe`, `internal/edit`):** Gemini STT + `whisper.cpp` CLI adapter, Gemini Word-ID editorial selector, `--no-llm` pass, deterministic `refine.go` + unit tests verifying word-ID mapping, filler removal, padding, coalescing, jump-cut detection, and 4K punch-in caps.
* **Slice C (`internal/export/*`):** FCP 7 XML (`xmeml` v5), OTIO JSON, Markdown paper edit, FFmpeg preview renderer + golden-file tests covering `25/1` PAL, `24000/1001` NTSC, Windows/macOS `pathurl`, and multi-channel audio modes.
* **Slice D (`cmd/trama`, `tests/invariants_test.go`):** CLI wiring + end-to-end integration test synthesizing a 4K 4-channel clip with FFmpeg, running `build --no-llm --preview`, and asserting valid XML, OTIO, Markdown, and non-zero MP4 output.
