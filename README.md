<p align="center">
  <img src="assets/shelf-20.png" width="100%" alt="Comfy Shelf 2.0 — A local gallery and editor for ComfyUI" />
</p>

<p align="center">
  <a href="https://github.com/DaemonSK/comfy-shelf-releases/releases/download/v2.0.9/ComfyShelf-2.0.9-win-x64-self-contained.zip"><img src="assets/download-windows.png" width="249" alt="Download for Windows x64" /></a>
</p>

<p align="center">
  <strong>Windows 11 tested</strong> &nbsp;·&nbsp; Windows 10 untested &nbsp;·&nbsp; Portable ZIP<br/>
  <a href="#get-started">Get started</a> &nbsp;·&nbsp; <a href="#shared-media">Shared media</a> &nbsp;·&nbsp; <a href="#image-studio">Image Studio</a> &nbsp;·&nbsp; <a href="#video-studio">Video Studio</a> &nbsp;·&nbsp; <a href="#comfyui-add-ons">Add-ons</a> &nbsp;·&nbsp; <a href="#comfy-shelf-basic">Basic edition</a>
</p>

![The Comfy Shelf gallery with Red tide selected, search and generation filters above the grid, and collections on the left](assets/gallery-20.png)

**Remember the shot, but forgot the filename?** Search for a few words from your prompt. Pick the shot, see which references went into it, and open the workflow back in ComfyUI. You can also edit the image or cut the video right here.

Your gallery lives on your PC. You can browse, search and edit with ComfyUI closed.

## Get started

1. **[Download the Windows ZIP](https://github.com/DaemonSK/comfy-shelf-releases/releases/download/v2.0.9/ComfyShelf-2.0.9-win-x64-self-contained.zip)** and extract it to a writable folder such as `Documents\Comfy Shelf`. The runtime and media tools come with it.
2. **Open `ComfyOutputBrowser.exe`.** Choose **Find ComfyUI folder** or add an output folder yourself. You can add more later with **+** beside **Folders**.
3. **Pick a creation.** Click **Preview** to play a video in the gallery, or right-click and choose **Details and workflow** to copy a prompt and see the models and LoRAs the file records.

> **Upgrading from Basic?** Save your edits, close Shelf and copy the whole old portable folder somewhere safe first. You can then use Basic’s built-in update check. To try 2.0 separately, extract it to a new folder and copy the old `data` folder into it before first launch. Keep the original copy for Basic. Never open a library upgraded by 2.0 in an older version.

[Release notes](https://github.com/DaemonSK/comfy-shelf-releases/releases/tag/v2.0.9) · [SHA-256 checksums](https://github.com/DaemonSK/comfy-shelf-releases/releases/download/v2.0.9/SHA256SUMS.txt) · [Report an issue](https://github.com/DaemonSK/comfy-shelf-releases/issues)

## Find the take you want

Try this with a folder full of experiments. Choose **I2V** to find videos that started with an image, then narrow the results by **Models** or **LoRAs**. Click **All creations** to run the same search across your library.

| When you want to… | Try this |
| --- | --- |
| Find a generation type | Choose **I2I**, **I2V**, **T2I**, **T2V**, **V2V** or **Ref2V** above the grid. Open **More** for the other types. |
| Keep a useful search | Click the star **inside the search field**, give it a name and reopen it from **Saved**. |
| Mark a whole batch | Use **Ctrl** to pick individual files or **Shift** for a range. Use the star or tag **below the gallery** to update the selection. |
| Compare projects | Open another tab with **+**, or collect favorites from different folders in one collection. |
| Change the grid | Open **View** and try a tile size or column count. Watch the gallery change before you save. |

If a workflow is hard to identify, right-click the creation and choose **Generation type and workflow capabilities**. You can correct the type without rewriting your original file.

## Shared media

**Which other creations used this portrait?** Select a result and click **Shared media** at the bottom right. The original stays pinned beside its inputs. Right-clicking a file and choosing **Find Creations Using the Same Media** opens the same view.

![Red tide selected with a portrait and a coastline as its two reference images. Four related creations appear below.](assets/shared-20.png)

In this example, *Red tide* used **A**, a portrait, and **B**, a coastline. The numbers count the other creations in the demo library.

| Choose | What you get | Matches |
| --- | --- | ---: |
| **Any input** | Anything that used the portrait, the coast or both | 4 |
| **A** | Everything that used the portrait, including work with extra inputs | 3 |
| **Both** | Work that used the portrait and the coast, possibly with other inputs | 2 |
| **Exact set** | Work that used just those two inputs, in either order | 1 |

Want the portrait on its own? Choose **A**, then **A only**. You can cross from video to still images in the same search.

<details>
<summary><strong>How does Shelf know two files used the same input?</strong></summary>

Right-click a creation and open **Source details**. Older workflows can leave a filename, a path or a fingerprint of a file found later. **Historical** and **Current bytes** are useful clues. A file at that path may have changed since generation.

**Verified** means Shelf has a matching generation record from a supported loader. The optional [Provenance add-on](#comfyui-add-ons) can capture those fingerprints for new work. Once saved, a fingerprint can still connect creations when an original is renamed, overwritten or deleted. Missing history cannot be recovered from a filename alone.

</details>

## Image Studio

Right-click an image and choose **Edit in Image Studio**. Here, *Last train* is open with the original protected in the Layers panel.

![Image Studio showing the train portrait, adjustments, histogram and protected original layer](assets/image-studio-20.png)

- **Prepare a reference.** Open **Resize**, lock the aspect ratio and snap dimensions to multiples of 8, 16, 32 or 64.
- **Build a composite.** Add a blank layer or drop images onto the canvas. Position each layer, then adjust opacity and blending.
- **Reveal part of a layer.** Use **Mask** to make a selection, then choose **Mask from selection** in **Layers**. Adjust the brush size or switch to erase to refine the edge.

Save a draft to keep working with the layers. Choose **Export** for a finished copy.

## Video Studio

Select one or more videos, right-click and choose **Edit in Video Studio**. The gallery’s **Video drafts** shortcut brings you back to saved edits without hunting for the source clip.

![Video Studio with Red tide and Neon run on a two-clip timeline, audio below and clip controls on the right](assets/video-studio-20.png)

1. **Find the cut.** Drag either end of a clip. The preview follows the edge and holds the frame when you let go. Drag the playhead to move on, or press **Space** to play.
2. **Check the edit.** Compare the original with **Edited**. The resolution control changes the working preview. Choose your final output settings at export.
3. **Finish the sequence.** Split a clip, crop the frame, change speed or choose an audio track. Save a draft, or export the finished cut to a new file.

## ComfyUI add-ons

Open **Settings → Add-ons**. Check the detected ComfyUI folder or choose the installation you actually run. Click **Install** beside either add-on. Restart ComfyUI and refresh its open browser tab once.

| Add-on | What it does | Try it |
| --- | --- | --- |
| **Shelf Bridge** | Opens saved workflows in your existing ComfyUI browser tab. | Right-click a creation with an embedded workflow and choose **Open workflow in ComfyUI**. |
| **Shelf Provenance** | Records fingerprints of supported inputs locally during generation. | Generate something new, then check **Source details** in Shelf. Some loaders and cached runs may remain unverified. |

Both are optional. The bundled versions install offline. **Check for updates** on the same page shows available add-on updates. You choose which ones to install.

## Make it yours

- **Settings → Appearance** previews colors as you choose them. **Settings → Shortcuts** lets you change or cancel a key assignment.
- **Settings → Backups** shows dates, sizes and verification status. Choose **Export full backup** for a copy of the entire data folder, or **Test restore** to check a copy in isolation. Keep separate backups of media stored outside Shelf’s data folder.
- **Settings → Transfer** moves a snapshot of your library to another installation. Copy the actual images and videos separately, map their folders and use verification to check the matches.

<details>
<summary><strong>Verify the download and find the bundled licenses</strong></summary>

The Windows package is unsigned. Download it from this repository and compare the result of the following PowerShell command with [SHA256SUMS.txt](https://github.com/DaemonSK/comfy-shelf-releases/releases/download/v2.0.9/SHA256SUMS.txt) before opening it.

```powershell
Get-FileHash .\ComfyShelf-2.0.9-win-x64-self-contained.zip -Algorithm SHA256
```

The Windows ZIP includes .NET, FFmpeg, ffprobe and mpv. See `THIRD_PARTY_NOTICES` in the archive for licensing and build information. This repository hosts releases and documentation. Desktop application source is maintained privately.

</details>

---

## Comfy Shelf Basic

<details>
<summary><strong>Comfy Shelf Basic · Original version 0.11.3 — Download and complete original guide</strong></summary>

**[Download Basic for Windows x64](https://github.com/DaemonSK/comfy-shelf-releases/releases/download/v0.11.3/ComfyShelf-0.11.3-win-x64-self-contained.zip)** · [Basic release and checksums](https://github.com/DaemonSK/comfy-shelf-releases/releases/tag/v0.11.3)

The guide below covers the original edition. Its download link points to Basic so you can keep using that version. Its update checker can offer 2.0. If you want to keep both, give each version its own folder and its own copy of the library.

---

# Comfy Shelf

A fast, data-safe Windows desktop browser and essential editor for your **ComfyUI** images and videos—and for images made with **Forge** or **AUTOMATIC1111**.

<p align="center">
  <img src="assets/hero-dark-light.png" alt="Comfy Shelf in Dark and Light themes" width="100%" />
</p>

Browse thousands of local renders with instant full-text search, filter by checkpoints, LoRAs, and workflow types, organize with collections and tags, tune or trim outputs in built-in studios without ever touching your originals, and load any workflow straight back into your open ComfyUI browser tab.

---

## Download and Run

1. Open the [Basic 0.11.3 release](https://github.com/DaemonSK/comfy-shelf-releases/releases/tag/v0.11.3) and download `ComfyShelf-<version>-win-x64-self-contained.zip`.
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

</details>
