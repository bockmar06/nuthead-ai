# Nuthead AI

<p align="center">
  <strong>Automated AI workflows for macOS.</strong><br>
  From raw footage to final cut — local, fast, and under your control.
</p>

<p align="center">
  <a href="https://bewegtbild-bock.de/nuthead-ai">
    <img alt="Nuthead AI Website" src="https://img.shields.io/badge/Website-Nuthead%20AI-c65a2a">
  </a>
  <a href="https://bewegtbild-bock.de/nuthead-ai/installation/">
    <img alt="Install Nuthead AI" src="https://img.shields.io/badge/Install-macOS-1f2937?logo=apple&logoColor=white">
  </a>
  <a href="https://github.com/bockmar06/homebrew-tap/blob/main/Casks/nuthead-ai.rb">
    <img alt="Homebrew version" src="https://img.shields.io/badge/Homebrew-v8.0.22-FBB040?logo=homebrew&logoColor=white">
  </a>
  <img alt="Requires macOS Tahoe" src="https://img.shields.io/badge/requires-macOS%20Tahoe-1f2937?logo=apple&logoColor=white">
</p>

<p align="center">
  <a href="https://bewegtbild-bock.de/nuthead-ai">Website</a> ·
  <a href="https://bewegtbild-bock.de/nuthead-ai/installation/">Install Nuthead AI</a>
</p>

Nuthead AI is a macOS application for repeatable video-production workflows. Choose a ready-made workflow, add your media, and let Nuthead AI coordinate the editing, synchronization, and processing steps.

## Installation

Install Nuthead AI through Homebrew:

```sh
brew tap bockmar06/tap
brew install --cask nuthead-ai
```

Or open the **[Nuthead AI installation page](https://bewegtbild-bock.de/nuthead-ai/installation/)** for direct-download and setup instructions.

The current cask version and release details are maintained in the [Homebrew cask definition](https://github.com/bockmar06/homebrew-tap/blob/main/Casks/nuthead-ai.rb).

## Model Context Protocol (MCP)

Nuthead AI runs a local MCP server for talking-head rough cuts, B-roll matching and other video workflows. It requires an Apple Silicon Mac with macOS 26 or later.

1. [Install Nuthead AI](https://bewegtbild-bock.de/nuthead-ai/installation/) in Applications and open it.
2. Use the Nuthead AI connection that the app sets up in your client, or install the [MCP bundle](https://github.com/bockmar06/nuthead-ai/releases/tag/mcp-v8.0.22) in a client that supports MCPB.
3. Restart the client if it was already open.

See the [MCP setup guide](https://bewegtbild-bock.de/nuthead-ai/en/mcp/) and the [tool catalog](https://bewegtbild-bock.de/nuthead-ai/mcp/tools.json).

## Workflow Overview

The start screen organizes workflows clearly by use case:

- **A-Roll – Trim Talking-Head & Voiceovers**
- **B-Roll – Prepare Footage**
- **More Tools**

Each workflow card shows whether the process runs entirely locally or also uses AI services.

## Workflows

<table>
<tr>
<td width="50%">

### Silence & Camera Sync Only

Synchronizes camera angles using pauses and audio intervals. No translation and no captions — only cleanly synchronized footage.

**100% local**

</td>
<td width="50%">

### Scripted Talking-Head

Removes filler words, false starts, repeated filter words, and pauses. The spoken material is reduced to a clean, understandable audio track.

**100% local**

</td>
</tr>
<tr>
<td>

### Any Talking-Head (Unscripted)

Processes spontaneous recordings by detecting long pauses, unwanted sections, and repeated fragments before preparing the material for editing.

**90% local · 10% online**

</td>
<td>

### Prepare B-Roll

Sorts clips chronologically, removes shaky footage, and detects strong camera movement.

**100% local**

</td>
</tr>
<tr>
<td colspan="2">

### Prepare and synchronize B-Roll

Places prepared B-Roll clips against a project or an audio file and aligns them with the intended timeline.

**60% offline · 40% online**

</td>
</tr>
</table>

## Configure a Project

Nuthead AI presents the inputs, settings, and output steps required for each workflow.

### Import Media

- Primary timeline for the main video
- Additional camera angles or B-Roll
- Multiple formats per project
- Clear duration and offset information

### Editing Settings

Adapt the workflow directly to your material:

- Pause reduction with different strengths
- Optional removal of filler words
- Automatic or manual processing
- Resolution, FPS, and color space

### AI Options

Nuthead AI supports multiple language models and processing choices. Depending on the workflow, execution can run locally or through a connected service.

## Prepare & Synchronize B-Roll

For more complex editing workflows, Nuthead AI provides LUT rules for automatically assigning a matching look based on files, folders, or cameras.

### LUT Rules

LUT rules are checked from top to bottom:

1. Select the matching source
2. Filter by folder, filename, or camera
3. Assign a custom LUT
4. Use a fallback LUT when no rule matches

Rules are stored with the project and can be reused as personal defaults.

## Additional Tools

**Video Compressor** reduces file size with LUT and image adjustments and prepares optimized footage outputs.

## Output & Compatibility

Nuthead AI can read resolution, frame rate, and color space from the project or let you configure those values manually.

- Automatic 4K, HD, and source resolution
- Configurable FPS
- Rec. 709 and additional color spaces
- Multilingual input support
- Multiple local and external processing options

## Updates

The current app version is maintained through the Homebrew cask. Update Nuthead AI with:

```sh
brew update
brew upgrade --cask nuthead-ai
```

- [Current cask version and release details](https://github.com/bockmar06/homebrew-tap/blob/main/Casks/nuthead-ai.rb)
- [Homebrew tap: installation instructions and MCP setup](https://github.com/bockmar06/homebrew-tap)
- [Nuthead AI installation page](https://bewegtbild-bock.de/nuthead-ai/installation/)

## Learn More

- [Nuthead AI product page](https://bewegtbild-bock.de/nuthead)
- [Nuthead AI website](https://bewegtbild-bock.de/nuthead-ai.html)
- [Install Nuthead AI for macOS](https://bewegtbild-bock.de/nuthead-ai/installation/)
- [Homebrew tap and MCP setup](https://github.com/bockmar06/homebrew-tap)

<p align="right"><em>Nuthead AI — more flow, less friction.</em></p>
