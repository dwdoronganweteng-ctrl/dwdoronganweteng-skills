---
name: effectcraft
description: Build motion graphics and VFX compositions with EffectCraft, the free open-source Rust compositor (layers, keyframes, 308 effects, expressions, 3D cameras, render queue, Lottie import/export). Use when the user wants an After-Effects-style composition made or rendered, wants to script a composition headlessly through effectcraft-cli or its MCP server, or wants Lottie converted to or from a composited project.
---

# EffectCraft

- EffectCraft is a free, open-source motion graphics and VFX compositor written in pure Rust, from the ArtCraft / storytold project. Think of it as an open After-Effects-style studio: compositions of layers (solids, shapes, text, footage, nested comps, nulls, adjustment layers, cameras, lights), keyframes, effects, expressions and a render queue, native on macOS, Windows and Linux and in the browser.
- The local source clone is at `~/workspace/motion-stack/repos/storytold_effectcraft`; read `docs/agents.md` and `docs/control-protocol.md` there before driving it programmatically.
- Be honest about maturity: the project is young (first commit October 2026). It is good for trying things and pipeline experiments; the README itself says it is not yet recommended for production client work.

## Get it running

- Prefer a release build: installers are on the GitHub Releases page (macOS universal app; Windows MSI and portable zips; Linux AppImage, Flatpak, deb, rpm, tar.gz; plus a web build). Check `effectcraft --version` or `effectcraft-cli --version` before assuming it exists on the machine.
- Building from source needs Rust 1.95 or newer: `cargo run --release -p effectcraft` for the app (add `-- --demo` for the demo project) and `cargo run --release -p effectcraft-cli -- render --out intro.mp4` for a headless render of the demo.
- Projects are versioned JSON files with the `.ecproj` extension, so they diff cleanly in git and can be inspected or patched as text when a property value is all that needs to change.

## Compose and animate

- Layers support parenting, track mattes, all 38 blend modes and motion blur. Keyframes come in linear, Bezier, hold, auto and continuous Bezier, roving keys, Easy Ease (F9) and a Graph Editor with value and speed graphs.
- Time tools include time remapping, stretch, reverse, freeze frame, work area and markers, frame-accurate at any frame rate including 29.97 drop-frame.
- Shapes and masks cover trim paths, repeaters, round corners, zig zag, twist, wiggle and merge paths; text supports point and paragraph text with animators and range selectors; puppet pins (Position, Advanced, Bend, Starch, Overlap) rig still layers.
- Expressions are JavaScript in the standard motion expressions model: `wiggle`, `loopOut`, `thisComp.layer("…")`, with an inline editor and pick-whip.
- 308 built-in effects ship across the standard categories, plus layer styles. 3D work uses 3D layers with material options, one- and two-node cameras with depth of field, and parallel, spot, point and ambient lights with soft ray-traced shadows.

## Script it: CLI, control channel and MCP

- Everything is a command, so anything the GUI does can be automated. One-shot CLI calls take JSON output, for example `effectcraft-cli set Main '#1' transform/position '[100,360]' --time 0 main.ecproj --save` to set a property, `effectcraft-cli exec file.exportLottie '{"comp":"Main","path":"main.json"}' main.ecproj` to run any command by name, and `effectcraft-cli render --comp Main --out main.mp4` to render.
- The MCP server is `effectcraft-cli mcp` over stdio, headless or bridged to the running app with `--bridge 9877`. Its tools cover commands, the project and property tree, keyframes and rendered frames. The repo ships a ready `.mcp.json`. Headless sessions expose engine commands only; UI-only commands and `ui_*` tools need the app bridge.
- The control channel is `effectcraft --control 9877`: send JSON lines to run commands, inspect and click widgets by automation id, and take screenshots.
- Note the repo's own agent rule: agent entry points refuse to start without `--automation-read-root` and `--automation-write-root`, and refuse file access outside those roots. Pass the project folder as both when scripting.

## Render and export

- The Render Queue has Render Settings and Output Modules with templates, post-render actions and render logs, and the same queue runs from the command line for headless rendering.
- Formats: H.264 MP4 and ProRes MOV (Proxy to 4444 XQ, with alpha) with audio, HEVC Main/Main 10 and AV1 MP4, WebM (VP9 with alpha, or AV1; Opus audio), PNG, JPEG, TIFF, Targa and 32-bit EXR sequences, animated GIF, WAV and AIFF. All encoders are pure Rust — there is deliberately no FFmpeg inside EffectCraft, so use the `ffmpeg` skill for anything outside this list.
- Lottie goes both ways: File ▸ Export ▸ Lottie JSON writes a composition (precomps, shape, solid, image, text and null layers, eased and spatial keyframes, masks, track mattes, blend modes, time remapping, optionally expressions) as `.json` or `.lottie` and lists anything Lottie cannot express; File ▸ Import ▸ Lottie opens one as a new composition. Read that "cannot express" list before promising a lossless round trip.

## Verify the result

- After a headless render, probe the output (duration, resolution, codec, audio) with ffprobe from the `ffmpeg` skill and compare it with the render settings you queued.
- Render a few still frames at key moments before a full render when a composition is new; expression or keyframe mistakes are far cheaper to catch on stills.
- If a CLI or MCP call fails, read its JSON error output rather than retrying blindly; a missing automation root flag is the most common cause.

## Websites

- [EffectCraft on GitHub](https://github.com/storytold/effectcraft) for source, releases and docs, also cloned locally under the motion stack.
- [EffectCraft on getartcraft.com](https://getartcraft.com/apps/effectcraft) for downloads and an overview of the Crafting Apps family.
