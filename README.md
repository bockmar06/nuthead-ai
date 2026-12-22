# Nuthead AI

<p align="center">
  <strong>Local-first AI workflows for Video Editing, Photo Color Correction &amp; MCP on macOS.</strong><br>
  From raw footage and RAW photos to balanced, edit-ready timelines — local, fast, and under your control.
</p>

<p align="center">
  <a href="https://bewegtbild-bock.de/nuthead-ai/">
    <img alt="Nuthead AI Website" src="https://img.shields.io/badge/Website-Nuthead%20AI-2563eb">
  </a>
  <a href="https://github.com/bockmar06/nuthead-ai/releases/tag/v8.3.0">
    <img alt="Release v8.3.0" src="https://img.shields.io/badge/Release-v8.3.0-0ea5e9?logo=apple&logoColor=white">
  </a>
  <a href="https://github.com/bockmar06/nuthead-ai-for-pictures">
    <img alt="Nuthead AI for Pictures" src="https://img.shields.io/badge/Open%20Source-Pictures%20v1.3.0-0f172a">
  </a>
  <a href="https://github.com/bockmar06/autolut">
    <img alt="AutoLUT v4" src="https://img.shields.io/badge/Model-AutoLUT%20v4-16a34a">
  </a>
  <img alt="Requires macOS 26 Apple Silicon" src="https://img.shields.io/badge/requires-macOS%2026%20%7C%20Apple%20Silicon-1f2937?logo=apple&logoColor=white">
</p>

<p align="center">
  <a href="https://bewegtbild-bock.de/nuthead-ai/">Product Website (DE/EN)</a> ·
  <a href="https://github.com/bockmar06/nuthead-ai/releases/tag/v8.3.0">Download v8.3.0 DMG</a> ·
  <a href="https://bewegtbild-bock.de/nuthead-ai/en/mcp/">MCP Setup &amp; 61 Tools</a> ·
  <a href="CHANGELOG.md">Changelog</a> ·
  <a href="https://bewegtbild-bock.de/nuthead-ai-pictures/">Nuthead AI for Pictures</a>
</p>

Nuthead AI is a macOS application for repeatable video and photo production workflows. It runs locally on Apple Silicon and exports editable timelines directly for **Final Cut Pro**, **DaVinci Resolve**, and **Adobe Premiere Pro**.

Free for individuals and companies with up to **50 employees**.

---

## What's New in v8.3.0

- **Integrated RAW & Photo Color Correction ([AutoLUT v4](https://github.com/bockmar06/autolut)):** The exact same culling, soft layer matting, sensor-aware pre-LUT denoising, original monochrome luminance detail recovery (no synthetic grain), and neutral Color Correction engine as standalone **[Nuthead AI for Pictures](https://github.com/bockmar06/nuthead-ai-for-pictures)** is built right into Nuthead AI.
- **Color Correction for Final Cut Pro (Beta):**
  - **Single Frame:** Drop or paste (`⌘V`) a Final Cut Pro viewer screenshot → neutral `Custom LUT` is copied straight to your clipboard (`⌥⌘V` in Final Cut Pro).
  - **Whole Project:** Provide an FCPXML/FCPXMLD plus rendered project video → Nuthead AI analyzes shots and scenes, applies harmonized neutral `Custom LUT` effects per shot, and outputs a new `.fcpxmld` alongside the original.
- **Expanded Local MCP Server (61 Tools):**
  - **4-Level Acoustically Verified Transcripts** (`nuthead_transcribe` & `nuthead_aroll_get_sentences` with `detail`: `text`, `sentences`, `sentence_timecodes`, `word_timecodes`, plus `[löschbar]` markers for unclear/repeated speech).
  - **Free-Form Timeline Builder** (`nuthead_build_timeline`): build arbitrary timelines from sentences, words, or timestamps with multi-camera switching, overlays/inserts, audio sync, and export to Final Cut Pro, DaVinci Resolve, and Adobe Premiere Pro.

---

## Download & Installation

Download the signed and Apple-notarized DMG from the **[v8.3.0 Release Page](https://github.com/bockmar06/nuthead-ai/releases/tag/v8.3.0)** or from **[bewegtbild-bock.de/nuthead-ai/downloads/](https://bewegtbild-bock.de/nuthead-ai/downloads/)**:

- **Asset:** `nuthead-ai.dmg` (macOS 26+, Apple Silicon)
- **SHA-256:** `baca1ad99f1ff5ad8d1f1c988cae1427dd6da30c32cb91a69ae0a746be06ebe3`

Or install via Homebrew:

```sh
brew tap bockmar06/tap
brew install --cask nuthead-ai
```

---

## Local MCP Server (61 Tools)

Nuthead AI exposes a local Streamable HTTP MCP server (`127.0.0.1:47822/mcp`) plus an automatic stdio bridge (`--mcp-stdio`) for **Claude Desktop**, **Claude Code**, **Codex**, **Cursor**, **Gemini CLI**, **Antigravity**, and **VS Code**.

1. Install **Nuthead AI** in `Applications` and open it once.
2. Restart your MCP client — Nuthead AI automatically registers itself cleanly.
3. Let your assistant transcribe, review cuts, build timelines with `nuthead_build_timeline`, sync B-roll, compress video, or run RAW photo Color Correction.

See the **[MCP Setup Guide](https://bewegtbild-bock.de/nuthead-ai/en/mcp/)** and the **[full 61-tool JSON catalog](https://bewegtbild-bock.de/nuthead-ai/mcp/tools.json)**.

---

## Workflow Overview

<table>
<tr>
<td width="50%">

### A-Roll — Rough Cuts &amp; Camera Sync
- **Silence &amp; Camera Sync Only** (100% local)
- **Scripted Talking-Head** (100% local)
- **Any Talking-Head / Unscripted** (local transcription &amp; audio-verified cuts + AI selection via MCP, own Gemini key, or Nuthead Cloud)

</td>
<td width="50%">

### B-Roll — Prepare &amp; Match
- **Prepare B-Roll** — sorts clips chronologically, removes shaky footage, handles LUT rules (100% local)
- **Prepare &amp; Sync B-Roll** — matches clips to talking-head timelines (hybrid)

</td>
</tr>
<tr>
<td width="50%">

### RAW &amp; Photo Color Correction
- Same engine as **[Nuthead AI for Pictures](https://github.com/bockmar06/nuthead-ai-for-pictures)**
- 2-stage culling, horizon leveling, soft foreground/background layers, sensor-aware pre-LUT denoising, original monochrome detail recovery &amp; **[AutoLUT v4](https://github.com/bockmar06/autolut)** neutral Color Correction (100% local)

</td>
<td width="50%">

### Final Cut Pro Color Correction (Beta) &amp; Video Shrink
- **FCP Color Correction Beta:** viewer screenshot → clipboard `Custom LUT`, or Whole Project `.fcpxmld` scene harmonization (100% local)
- **Video Shrink Manager:** batch video compression with preview &amp; optional LUT approval (100% local)

</td>
</tr>
</table>

---

## Related Projects &amp; Ecosystem

- **Standalone Open-Source Photo App:** [Nuthead AI for Pictures (GitHub)](https://github.com/bockmar06/nuthead-ai-for-pictures) · [Product Page (DE/EN)](https://bewegtbild-bock.de/nuthead-ai-pictures/)
- **Color Correction ML Model:** [AutoLUT v4 (GitHub)](https://github.com/bockmar06/autolut) · [Research &amp; Publications](https://bewegtbild-bock.de/buch.html#autolut)
- **Author:** [Mario Bock — bewegtbild-bock.de](https://bewegtbild-bock.de/)
