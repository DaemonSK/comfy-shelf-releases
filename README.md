# Comfy Shelf

A fast Windows desktop browser and editor for ComfyUI images and videos, and for images made with Forge or AUTOMATIC1111. It shows searchable prompts and generation details, and has favorites, tags and collections. Its image and video studios show you exactly what you will save.

It comes in English, Español, Français, Deutsch, Português (Brasil), 简体中文, 日本語 and Polski, with dark and light themes and a choice of accent colour (Settings › Appearance).

You can give each library folder its own name, and make folders on old or sleeping drives **archive folders**: indexed once, then scanned only when you choose **Scan now**, so Comfy Shelf doesn't keep waking the drive.

**This repository only holds the downloads.** Each [release](https://github.com/DaemonSK/comfy-shelf-releases/releases) has the program as a zip, a `SHA256SUMS.txt` and the release notes. The source code is not published here.

## Download and run

1. Open the [latest release](https://github.com/DaemonSK/comfy-shelf-releases/releases/latest) and download `ComfyShelf-<version>-win-x64-self-contained.zip`.
2. Unzip it into a folder you can write to, for example one in Documents. Avoid Program Files, because Comfy Shelf can't update itself there.
3. Run `ComfyOutputBrowser.exe`.

- **Needs:** Windows 10 or 11, 64-bit. Nothing else to install: the .NET runtime, FFmpeg and mpv are included.
- **SmartScreen:** the program is not code-signed, so Windows may say "Windows protected your PC". Click **More info**, then **Run anyway**. If you like, check the zip first (see below).
- **Your data** (library, settings, tags, collections, drafts, thumbnails) lives in the `data` folder next to the exe. To move Comfy Shelf, move the whole folder.

## Updates

From version 0.6.1 on, Comfy Shelf updates itself:

- A few seconds after it starts, it asks this repository whether a newer release exists. You can also click **Check for updates** in Settings › Updates.
- When there is one, an **Update available** button appears at the top. It shows what's new, then downloads the zip and checks its SHA-256 against both the release's `SHA256SUMS.txt` and GitHub's own checksum.
- **Restart and update** swaps the program files and opens the new version. Your `data` folder and any files you added are left alone. If anything goes wrong during the swap, the old version is put back.
- Your library stays indexed: nothing has to be indexed again after an update unless the release notes say so.
- Only the newest version stays on disk. Once the new version has started, the old program files are deleted.

**Coming from 0.6.0 or earlier?** Those versions can't update themselves. Unzip the new version into a new folder, then copy the `data` folder from your old folder into it.

**Privacy:** the update check is one request to GitHub's public API (`api.github.com`) for the latest release of this repository. It sends nothing about your library or settings, only what any web request carries: your IP address, plus a user agent naming the Comfy Shelf version. GitHub's privacy statement applies to that request. To switch it off, untick **Check for updates when Comfy Shelf starts** in Settings › Updates.

## Checking a download

In PowerShell, in the folder with the zip:

```powershell
Get-FileHash .\ComfyShelf-<version>-win-x64-self-contained.zip -Algorithm SHA256
```

The hash should match the line in the release's `SHA256SUMS.txt` and the SHA-256 in the release notes. Inside the zip, another `SHA256SUMS.txt` lists every file of the program.

## Third-party software

Each zip includes:

- FFmpeg and ffprobe: a GPL v3 build;
- mpv: GPL v2 or later;
- the .NET runtime: MIT;
- a few NuGet libraries.

Comfy Shelf runs FFmpeg and mpv as separate programs. The `THIRD_PARTY_NOTICES` folder in each zip has their licence texts, the exact versions, and where to get their source code.
