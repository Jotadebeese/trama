# trama

**Open-source, NLE-agnostic AI assistant editor.**

`trama` *(Spanish: plot / narrative thread)* is a fast, headless Go CLI that turns raw multi-camera interview shoots into clean, frame-accurate rough-cut timelines—ready to import directly into **Adobe Premiere Pro**, **DaVinci Resolve**, **Final Cut Pro**, or **Kdenlive**.

No Adobe subscription required. No uploading 50 GB of raw 4K footage to the cloud.

---

## What It Solves

Premiere Pro already transcribes footage, but transcription isn't the bottleneck—**shaping raw multi-person interviews into an on-brief story cut** is. Reading through an hour of messy transcripts, picking the strongest soundbites, reordering 3–6 interviewees into a coherent narrative arc, stripping interviewer questions/fillers/dead air, and assembling a clean timeline burns hours before creative polish even starts.

`trama` automates that story-shaping & assembly pass locally:
* Audits multi-channel cinema camera audio to isolate the clean lav mic from scratch/ambient tracks.
* Uses Gemini, local `whisper.cpp`, or **imported Premiere Pro transcripts (`.json`/`.srt`/`.txt`)** so you never re-transcribe unnecessarily.
* Shapes a brief-driven interview story cut (with editable paper-edit output and fast multi-duration re-cuts in seconds).
* Flags jump cuts (and optionally adds 4K punch-ins) and exports native `.xml` / `.otio` timelines relinked straight to your original media.

---

## Core Design Principles

* **NLE-Agnostic:** Outputs standard **FCP 7 XML** (`xmeml` v5 for Premiere Pro / DaVinci Resolve) and **OpenTimelineIO** (`.otio`).
* **Provider-Agnostic (BYOK + Offline):** Plug in Gemini, Deepgram, Claude, OpenAI, or run 100% locally with `whisper.cpp` and `--no-llm` mechanical cleanup.
* **Storage-Agnostic:** Works on any local shoot folder + optional plain `brief.md`. Studio conventions live in shareable YAML profiles (`profiles/`).
* **Fast & Re-Runnable:** Single static Go binary, concurrent FFmpeg worker pools, and content-addressed local caching (`.trama/`) so re-cutting with a new brief takes seconds.

---

## Planned CLI Usage (v1)

```bash
# Scan a shoot folder and audit multi-channel camera audio
trama scan ./shoot/interviews

# Full rough-cut pipeline (Premiere/Resolve XML + OTIO + paper-edit Markdown)
trama build ./shoot/interviews --brief ./brief.md --out ./edits/

# Offline mechanical cleanup only (no LLM API key required)
trama build ./shoot/interviews --no-llm --fps 25 --res 1920x1080 --preview

# Re-cut quickly using cached transcripts and a profile
trama cut ./shoot/interviews --profile profiles/pal-interview.yaml --brief ./brief_v2.md --out ./edits/v2/
```

---

## Roadmap

* **v1 — Interview Story Compiler:** Multi-channel audio audit, word-level STT (Gemini, `whisper.cpp`, or imported Premiere transcripts), brief-driven narrative story shaping + editable paper-edit + `--no-llm` mode, jump-cut markers & 4K punch-in, FCP 7 XML + OTIO + Markdown + FFmpeg preview.
* **v2 — B-Roll Matching & Selects:** Supports raw `--broll` folders (scene detection + multimodal tagging) *and* pre-made B-roll selects timelines (`.xml`/`.otio`), automatically layering context-matched B-roll on V2 over interview jump cuts (audio stripped).
* **v3 — Ecosystem:** `trama mcp` server for AI coding/editorial agents, FCPXML v1.11 + CMX 3600 EDL exporters, and an optional lightweight local review UI.

---

## Requirements

* **Go 1.24+** (for building from source)
* **FFmpeg & FFprobe** on `PATH`
* Optional: `GEMINI_API_KEY` (default v1 cloud STT + editorial cut) or local `whisper-cli` (`whisper.cpp`)

---

Built by [Juan Diego Bedoya](https://jotadebeese.com).
