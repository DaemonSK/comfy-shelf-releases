# Comfy Shelf

A fast, data-safe Windows desktop browser and essential editor for your **ComfyUI** images and videos—and for images made with **Forge** or **AUTOMATIC1111**.

<p align="center">
  <img src="assets/hero-dark-light.png" alt="Comfy Shelf in Dark and Light themes" width="100%" />
</p>

Browse thousands of local renders with instant full-text search, filter by checkpoints, LoRAs, and workflow types, organize with collections and tags, tune or trim outputs in built-in studios without ever touching your originals, and load any workflow straight back into your open ComfyUI browser tab.

---

## Download and Run

1. Open the [latest release](https://github.com/DaemonSK/comfy-shelf-releases/releases/latest) and download `ComfyShelf-<version>-win-x64-self-contained.zip`.
2. Unzip it into a folder you can write to (for example, inside `Documents` or `D:\Apps\Comfy Shelf`). Avoid `Program Files` so Comfy Shelf can update itself smoothly.
3. Double-click **`ComfyOutputBrowser.exe`**.

- **Requirements:** Windows 10 or Windows 11 (64-bit). Everything is included—`.NET`, `FFmpeg`, `ffprobe`, and `mpv` are bundled, with no runtime installation needed.
- **Portable data:** Your catalog index, settings, thumbnails, collections, tags, and studio drafts live in the `data\` folder next to `ComfyOutputBrowser.exe`. Moving or backing up your setup is just moving that folder.
- **Windows SmartScreen:** Because the app is not code-signed, Windows may prompt *"Windows protected your PC"*. Click **More info → Run anyway** (you can verify the zip's SHA-256 checksum first below).

---

## Features at a Glance

### Browse & Find Anything Instantly
- **Library & Archive Folders:** Drag-and-drop folders or pick them once, give folders friendly display names without renaming anything on disk, and mark slow or external drives as **archive folders** (indexed once and never woken up or rescanned unless you click **Scan now**).
- **Shared Filters Across Tabs:** Keep search terms, workflow filters, model/LoRA picks, tags, collections, and sort order as you switch folders or tabs—or search across your entire library at once.
- **Search History & Named Favorites:** Recall recent queries with live results as you type, tick multiple past searches to combine them, or save multi-line search favorites.
- **Models & LoRAs You Define:** Group checkpoints or LoRA versions/epochs under one name, rename or hide clutter without modifying files, separate LoRAs into **any** vs **all**, and ignore LoRAs whose strengths are zero or switched off.
- **Forge & AUTOMATIC1111 Support:** Reads `parameters` chunks, JPEG/WebP/AVIF `UserComment`, and companion `.txt` files so older A1111/Forge libraries sit right alongside your ComfyUI renders.

---

### Open Workflows Directly in ComfyUI

Click **Open in ComfyUI** in the details pane on any file that carries a workflow to load it onto your ComfyUI canvas:

```mermaid
flowchart LR
  Click["Click 'Open in ComfyUI'"] --> Check{"Same-tab bridge installed\n& ComfyUI tab open?"}
  Check -- "Yes (recommended)" --> SameTab["Pushes workflow to your\nmost recent ComfyUI browser tab"]
  SameTab --> NewWfTab["Opens a NEW workflow tab in ComfyUI\n(your active canvas stays untouched)"]
  Check -- "No" --> Fallback["Uploads to /api/userdata/workflows/ComfyShelf/\n& opens ComfyUI in your default browser"]
```

- **Optional 1-Click Same-Tab Bridge:** In **Settings → ComfyUI**, click **Install same-tab ComfyUI bridge** once (and restart ComfyUI once). From then on, clicking **Open in ComfyUI** opens the workflow as a **new tab inside your existing ComfyUI browser tab** and brings your browser window to the front—never spawning duplicate browser tabs and never overwriting what you are currently working on.
- **100% Optional:** Comfy Shelf works completely offline when ComfyUI is closed, remembers your detected output folder (including custom `--output-directory` and portable setups), and can optionally watch ComfyUI's WebSocket to auto-refresh open folders when new renders finish.

---

### Smart Workflow Classification

Filter your gallery by **T2I**, **I2I** (single-source and multi-image 2+ edits), **T2V**, **I2V**, **V2V**, or **V2I**—and understand *why* every file got its label:

```mermaid
flowchart TD
  Start["Media File"] --> Override{"Manual file override\nor exact-path rule?"}
  Override -- "Yes" --> DoneOverride["Uses your saved override / rule"]
  Override -- "No" --> Graph["Inspects saved ComfyUI graph\n(samplers, loaders, switches, multi-image edits)"]
  Graph -- "Clear path" --> DoneGraph["Classified from graph\n(+ confirmed by workflow/model labels)"]
  Graph -- "Unclassified" --> WfLabel{"Workflow or model has a\nsingle matching capability?"}
  WfLabel -- "Yes" --> DoneLabel["Uses your workflow / model label\n(e.g. T2I or I2V)"]
  WfLabel -- "Ambiguous / none" --> Unclassified["Stays Unclassified until you\nlabel or classify it in 1 click"]
```

- Recognizes single-image and **multi-image (2+)** edit workflows (`ImageStitch`, `ImageBatch`, `ImageBlend`, `QwenImageEdit*`, `MOSSImageEdit`, `MiniMaxH3` / `PH3`, `Krea2Edit`, `ReActorFaceSwap`, chained `ReferenceLatent`, `Image Saver`, and `PreviewImage`-only graphs) and recovers prompts even when ComfyUI saved Python `NaN` cache markers.
- Click **Classify…** on any file to inspect its workflow hash, name it, tag supported modes on the workflow or model, batch-classify selected files, or create reusable path rules.

---

### Built-In Image Studio & Video Studio

Edit non-destructively—your original renders and embedded workflows are **never overwritten**, and exports always create clean new copies (PNG exports preserve ComfyUI prompt/workflow metadata).

| **Image Studio** | **Video Studio** |
|---|---|
| ![Image Studio](assets/image-studio.png) | ![Video Studio](assets/video-studio.png) |
| Live histogram & clipping warnings, exposure/tone/color/detail controls, Auto tone, interactive crop & straighten with rule-of-thirds guides, 100% zoom, before/after comparison, presets, and PNG / JPEG / WebP / AVIF export. | Real-time `mpv` preview matching export filters frame-for-frame, multi-clip timeline with thumbnails & audio waveform, edge trimming, speed/fades/volume/color/crop per clip, J/K/L shuttle controls, autosaved drafts, and MP4 / GIF / WebP / audio export. |

---

### Crafted for Everyday Windows Use
- **Safe File Operations:** Cross-drive moves are SHA-256 verified with crash-recoverable SQLite journals; deletes go exclusively through the Windows Recycle Bin (`IFileOperation`).
- **Dark, Light & Match Windows Themes:** Instant switching with your Windows accent color, presets, or any custom hex color—high contrast checked across every window and popup.
- **Eight Languages:** English, Español, Français, Deutsch, Português (Brasil), 简体中文, 日本語, and Polski (following Windows by default, selectable in **Settings → Appearance**).
- **Flexible Layout:** Adapts cleanly down to `760 × 520`, remembers window placements and splitter sizes per monitor DPI, and lets you switch between auto-sized tiles, fixed columns, or a fill-pane grid.

---

## Automatic Updates & Verification

- **Self-Updating (0.6.1+):** Shortly after startup (or via **Settings → Updates → Check for updates**), Comfy Shelf checks this repository's latest release. When an update is ready, an **Update available** button shows what changed, downloads the zip, verifies SHA-256 against both `SHA256SUMS.txt` and GitHub's asset digest, swaps only program files on restart, and rolls back automatically if anything goes wrong. Your `data\` folder is never touched.
- **Coming from 0.6.0 or earlier?** Unzip the new version into a new folder and copy your old `data\` folder into it.
- **Privacy:** The update check makes a single request to `https://api.github.com/repos/DaemonSK/comfy-shelf-releases/releases/latest` carrying only the Comfy Shelf version User-Agent (and never library contents or settings). You can disable automatic checks anytime in **Settings → Updates**.

### Verify a Download Manually

Run in PowerShell inside your download folder:

```powershell
Get-FileHash .\ComfyShelf-<version>-win-x64-self-contained.zip -Algorithm SHA256
```

Compare the output against the release's `SHA256SUMS.txt` and the SHA-256 checksum listed in the release notes.

---

## Third-Party Software & Repository Note

- **This public repository holds the downloadable releases and documentation only.** Source code is maintained privately.
- Each release archive bundles **FFmpeg / ffprobe** (GPL v3), **mpv** (GPL v2 or later), the **.NET runtime** (MIT), and NuGet dependencies as separate tools/binaries. Full licence texts, build sources, and hashes live inside `THIRD_PARTY_NOTICES\` in every release zip.
