# Agent Summit releases

English | [한국어](README.ko.md)

This repository holds only Agent Summit installers and update files. The source code is private.

## Install

Releases marked **Pre-release** are betas. For a new install, most people should take the latest release without that mark. An installed app offers the newest build, beta or not, in Settings > Updates. On a Mac, start from 0.8.0 (see below).

### Windows

1. Open the latest `win-v…` release under [Releases](https://github.com/EvanHexX/agent-summit-releases/releases).
2. Download `AgentSummit-win-Setup.exe` and run it.
3. If a "Windows protected your PC" window appears, click **More info** → **Run anyway** (the app is not code-signed yet).

Once installed, the app checks `latest-win.json` in this repository and tells you when a new version is out (Settings > Updates > Public releases).

### Mac (Apple Silicon)

For a new install, start from **0.8.0** and update. 0.9.0 is not notarized by Apple yet: downloaded from this page, macOS may block its summit command even after you allow the app, and Claude and Codex cannot be connected then.

1. Download the zip from the [`mac-v0.8.0`](https://github.com/EvanHexX/agent-summit-releases/releases/tag/mac-v0.8.0) release, unzip it and move `Agent Summit.app` to the Applications folder.
2. If macOS blocks it the first time, open **System Settings → Privacy & Security** and click **Open Anyway** (the app is ad hoc signed).
3. In the app, open **Settings > Updates** and update to the newest version.

## Version files

- `latest-win.json`, `latest-mac.json`: the latest public version for each platform (version, summary, installer address and SHA-256). A release for one platform changes only that platform's file.
- `"version": "0.0.0"` means there is no public version yet.
