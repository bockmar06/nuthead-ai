# Changelog

## v8.3.0 — 2026-12-22
- Integrated **AutoLUT v4** directly for local **RAW & Photo Color Correction** (same engine as standalone [Nuthead AI for Pictures](https://github.com/bockmar06/nuthead-ai-for-pictures)) — neutral, balanced colors with soft foreground/background layers, sensor-model visible noise prediction, pre-LUT `SCUNet` denoising, and real monochrome L\* grain return.
- Updated **Color Correction for Final Cut Pro (Beta)** (single viewer screenshot → `Custom LUT` clipboard paste, plus Whole Project `.fcpxmld` scene harmonization) to run locally on **AutoLUT v4**.
- Expanded **Local MCP Server (61 tools)**:
  - `nuthead_transcribe` & `nuthead_aroll_get_sentences`: 4 detail levels (`text`, `sentences`, `sentence_timecodes`, `word_timecodes`) with acoustically verified timings and `[löschbar]` markers.
  - `nuthead_build_timeline`: free-form timeline builder supporting multi-camera switching, overlays/inserts, audio sync, and export to Final Cut Pro, DaVinci Resolve, and Adobe Premiere Pro.
- Added ETA notice when denoising long photo batches is expected to take significant time.
- Improved Vision reliability with automatic GPU fallback (`--no-ane`) when `ANECompilerService` stalls and `ORT_DISABLE_TELEMETRY=1` for ONNX Runtime.

## v8.2.x — 2026-12
- Added integrated photo workflow with 2-stage culling, eye openness check, burst grouping, and chronological EXIF export.
- Added **Final Cut Pro Color Correction (Beta)** under "More Tools" (single frame & whole-project XML + render harmonization).
- Refined live performance mode switching (`Normal` / `Fast`).

## v8.0.22 — 2026-11-30
- Added local Streamable HTTP MCP server (`127.0.0.1:47822/mcp`) with `--mcp-stdio` bridge and automatic client registration.
- Added `nuthead_shorten_and_sync` chaining, frame-exact audio boundary fitting, and live A-roll track offsets.
- Multi-editor export support for **Final Cut Pro**, **DaVinci Resolve**, and **Adobe Premiere Pro**.
