---
name: moviepy
description: Edit video programmatically with MoviePy v2, the Python library built on ffmpeg. Use to cut and join clips, composite overlays and titles, add or transform audio, apply effects, and export MP4/WebM/GIF from Python code when frame-level control in Python is easier than raw ffmpeg commands.
---

# MoviePy

- MoviePy is a Python video-editing library: clips are Python objects (frames as numpy arrays), and exports are encoded through ffmpeg. Source is cloned locally at `~/workspace/motion-stack/repos/Zulko_moviepy`; docs: https://zulko.github.io/moviepy/. Install with `pip install moviepy` (v2.x). It needs an ffmpeg binary — already installed on this machine.

- Version warning: v2 introduced breaking changes over v1. In v2, configuration methods are named `with_*` (for example `with_duration`, `with_position`, `with_volume_scaled`, `subclipped`) instead of v1's `set_*`/`subclip`, imports come straight from the top level (`from moviepy import VideoFileClip`), and `TextClip` requires an explicit `font=` path. Do not copy v1 snippets from old blog posts without adapting them.

## Core workflow

```python
from moviepy import VideoFileClip, TextClip, CompositeVideoClip

clip = (
    VideoFileClip("input.mp4")
    .subclipped(10, 20)          # keep seconds 10–20
    .with_volume_scaled(0.8)     # audio at 80%
)

title = (
    TextClip(font="Arial.ttf", text="Hello!", font_size=70, color="white")
    .with_duration(10)
    .with_position("center")
)

final = CompositeVideoClip([clip, title])
final.write_videofile("result.mp4")
```

- Clips are immutable in style: every `with_*` / transformation returns a new clip, so keep references to intermediate results you still need.

- Always `close()` clips (or use `with VideoFileClip(...) as clip:`) in long scripts to release file handles and temporary readers.

## Common edits

- Concatenate same-size clips with `concatenate_videoclips([a, b, c])` from `moviepy`; use `method="compose"` when sizes differ.

- Resize with `.resized(width=1280)` or `.resized(height=720)`; crop with `.cropped(x1=..., y1=..., x2=..., y2=...)`.

- Build picture-in-picture and grids with `CompositeVideoClip([background, overlay.with_position((x, y))])`, and side-by-side layouts by positioning resized clips on a blank `ColorClip`.

- Replace or mix audio with `.with_audio(AudioFileClip("music.mp3"))`; fade with the audio effects in `moviepy.audio.fx`, and visual effects from `moviepy.video.fx` (for example `MultiplySpeed`, `FadeIn`, `Loop`) applied via `.with_effects([effect])`.

- Export a GIF with `write_gif("out.gif", fps=12)` after resizing down — GIFs grow fast at full resolution.

- Generate clips from scratch with `ImageClip("photo.jpg").with_duration(4)`, `ColorClip`, and `TextClip` for slideshows and title cards.

## Performance and pitfalls

- MoviePy is slower than driving ffmpeg directly because frames pass through Python; for pure trims/conversions without per-frame work, prefer the `ffmpeg` skill. Use MoviePy when compositing, effects, or programmatic generation justify it.

- Preview cheaply: render a few seconds at low resolution (`write_videofile(..., fps=12)` on a resized subclip) before committing to a full export.

- `write_videofile` parameters worth setting explicitly: `codec="libx264"`, `audio_codec="aac"`, `fps=` matching the source, and `preset="medium"` (use `"ultrafast"` for drafts).

- TextClip needs a real font file on disk in v2; check available fonts with `fc-list` on this machine and pass the full path.

## Verify the result

- Probe the export with `ffprobe` (see the `ffmpeg` skill) and compare duration, resolution, fps, and codecs with the plan.

- Extract a frame or two from the export with ffmpeg and confirm overlays, titles, and timing landed where expected.

## Websites

- [MoviePy documentation](https://zulko.github.io/moviepy/) — getting started, API reference, and the v1-to-v2 migration guide.

- [MoviePy on GitHub](https://github.com/Zulko/moviepy) — source, issues, and examples.
