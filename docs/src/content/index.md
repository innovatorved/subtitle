---
title: Subtitle CLI
description: Industry-standard, cross-platform AI subtitle generation, styling, QC, and embedding toolkit powered by whisper.cpp.
hero:
  tagline: Generate, reflow, lint, style, translate, embed, and burn broadcast & creator-grade subtitles on macOS, Linux, Windows, and Docker — locally or via optional cloud backends.
  actions:
    - text: Get Started
      link: /docs/getting-started
      variant: primary
    - text: CLI Reference
      link: /docs/cli-reference
      variant: minimal
---

## What is Subtitle CLI?

Subtitle CLI (`subtitle-generator` v4.1.2) is a lightweight command-line toolkit and Python SDK built around [whisper.cpp](https://github.com/ggml-org/whisper.cpp) ([custom fork with native `-vi` video input](https://github.com/innovatorved/whisper.cpp)), with optional `faster-whisper` and OpenAI/Groq cloud backends.

Install via `pip` and run `subtitle video.mp4` — on first run it automatically downloads the verified prebuilt `whisper-cli` binary (~2 seconds, with automatic source-build fallback), Silero VAD, and Whisper model, generating **VTT**, **SRT**, **ASS** (styled & word-highlighted karaoke), **TTML**, **JSON**, **LRC**, **CSV**, or **TXT** subtitles in a single pass.

## Core Capabilities

<CardGrid>
  <Card title="Silero VAD & Live Progress">
    Voice Activity Detection (`--vad`, on by default) strips silence before decoding — eliminating Whisper hallucinations and speeding up transcription 2–3× with live percentage progress.
  </Card>
  <Card title="Broadcast QC & Presets">
    Built-in `--preset netflix`, `bbc`, and `reels` presets enforce CPL, CPS, balanced 2-line wrapping, and hallucination scrubbing. Validate any subtitle file with `subtitle lint`.
  </Card>
  <Card title="Karaoke & Styled Burn">
    Generate CapCut-style word-highlighted TikTok/Reels captions (`--burn --style karaoke --preset reels`) with hardware H.264 encoder auto-detection (`videotoolbox` / `nvenc`).
  </Card>
  <Card title="Complete Subtitle Toolkit">
    Includes `doctor`, `batch` (`--recursive`, `--resume`, `--merge`, `--burn`), `watch`, `convert`, `lint`, `shift`, `translate`, `config`, and `--json` output.
  </Card>
</CardGrid>

## Architecture

```
CLI (`subtitle ...`) or Python SDK (`subtitle_generator`)
  ├── Doctor & Config     → OS/GPU/FFmpeg diagnostics + config.toml
  ├── ModelManager        → Range resume, Silero VAD v6.2.0 auto-fetch
  ├── Downloader          → HTTP(S), Google Drive ([gdrive]), yt-dlp ([yt])
  ├── Backends            → whisper.cpp, faster-whisper, OpenAI / Groq
  ├── Post-Process & QC   → Netflix/BBC/Reels reflow, scrub, lint, shift
  ├── Formatters          → VTT, SRT, ASS (karaoke), TTML, JSON, CSV, LRC, TXT
  ├── VideoProcessor      → Direct FFmpeg subprocess, HW H.264, soft/hard mux
  └── Batch & Watcher     → Thread budgeting, recursive mirror, folder watch
```

## Quick Links

<CardGrid>
  <LinkCard title="Getting Started" href="/docs/getting-started" description="Install subtitle-generator, download prebuilt whisper-cli, run subtitle doctor, and create your first subtitle." />
  <LinkCard title="CLI Reference" href="/docs/cli-reference" description="Every command and flag: transcribe, doctor, lint, shift, translate, watch, batch, convert, and config." />
  <LinkCard title="Formats, Karaoke & Netflix Lint" href="/docs/formats" description="Learn how word-highlighted Karaoke ASS captions and Netflix/BBC QC linting work." />
  <LinkCard title="Python API" href="/docs/python-api" description="Embed transcription, presets, linting, shifting, and multi-backend workflows in Python." />
</CardGrid>

## Stack

| Layer | Technology |
|-------|-----------|
| Runtime | Python 3.9–3.13 (core deps: `tqdm` + stdlib only) |
| Default Engine | `whisper.cpp` (prebuilt Metal / Linux / Windows binaries + CMake fallback) |
| Optional Backends | `faster-whisper` (`[faster-whisper]`), OpenAI & Groq (`[cloud]`) |
| Video / Audio | Direct FFmpeg/FFprobe subprocess (`[ffmpeg]` static fallback) |
| Formats | `vtt`, `srt`, `ass`, `ttml`, `json`, `csv`, `lrc`, `txt` |
| Distribution | PyPI, Docker, Homebrew |
| License | MIT |
