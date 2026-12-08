<p align="center">
  <img src="assets/banner.png" alt="Sundae: Xcode Previews, outside Xcode and much faster" width="100%">
</p>

<p align="center">
  <a href="https://github.com/withsundae/sundae/releases/latest"><img src="assets/download.png" alt="Download Sundae for Mac" width="300"></a>
</p>

<p align="center">
  <sub>Apple silicon&ensp;·&ensp;macOS 26 or later&ensp;·&ensp;Xcode with an iOS Simulator runtime</sub>
</p>

<br>

Sundae shows the `#Preview` blocks in your SwiftUI and UIKit code on a real iOS Simulator, with Xcode closed. Save a file and its preview updates in about a second.

<p align="center">
  <img src="assets/screenshot.png" alt="Sundae showing a SwiftUI preview of an ice cream menu on iPhone 17 Pro" width="100%">
</p>

## What you get

- **Your previews as they are.** `#Preview`, `@Previewable @State` and `PreviewProvider`, for SwiftUI views, `UIView` and `UIViewController`. Nothing to add to your project.
- **Saves that keep up with you.** A changed string or number shows in milliseconds, without a compile. An edit inside `body` swaps in the new code and keeps the preview's `@State`.
- **Every variant side by side.** Light and dark, Dynamic Type sizes, orientations, contrast and more, in one grid.
- **A canvas to work in.** Tap through the live preview, inspect any element's frame, or resize the screen like a window.
- **Real devices.** Each iPhone and iPad is drawn with its own screen corners, Dynamic Island or notch.
- **Ready for coding agents.** Claude Code, Codex, Cursor and Gemini CLI can show a preview, read the screen, tap and type, and check their own work.

## Install

1. Download the latest `Sundae-<version>.dmg` from [Releases](https://github.com/withsundae/sundae/releases/latest).
2. Open it and drag **Sundae** to **Applications**. Run it from Applications, not from the disk image or Downloads, so it can update itself.
3. Open Sundae, then open a Swift file or your project's folder.

Sundae needs Xcode installed with an iOS 18 or later Simulator runtime. Xcode doesn't need to be running.

## Use it with coding agents

In **Settings → Agents & CLI**, **Set Up Coding Agents…** adds Sundae's MCP server to Claude Code, Codex, Gemini CLI and Cursor, and installs a skill that teaches them the loop. Restart any agent session that was already open.

| Tool | What it does |
| --- | --- |
| `preview_show` | Opens a file's preview and answers with the screen |
| `preview_look` | Reads the screen as text, such as `button "Save" #save` |
| `preview_act` | Taps, types and scrolls, and answers with what changed |
| `preview_env` | Switches dark mode, text size or language, without code |

For any other client that reads an `mcpServers` file, use **Copy MCP JSON…** in the same place.

## Updates

Sundae installs signed updates by itself. Choose **Sundae → Check for Updates…** at any time, or turn on automatic updates in Settings. The **Tip (Nightly)** channel also gets prerelease builds.

Sundae is in beta. Each beta stops working on a date shown in its release notes; Sundae then offers to install the latest one.

## Feedback

A preview that works in Xcode but not in Sundae is a bug. [Open an issue](https://github.com/withsundae/sundae/issues/new) and attach the zip that **Help → Collect Diagnostics…** saves to your Desktop.
