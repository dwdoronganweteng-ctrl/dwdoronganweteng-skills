---
name: ffmpeg
description: Process audio and video with ffmpeg and ffprobe on this machine. Use to probe media files, convert or transcode video, trim, resize, extract frames or audio, make GIFs, join clips, change speed, add subtitles or watermarks, and normalize loudness.
---

# FFmpeg

- Run ffmpeg and ffprobe from the installed binaries at `/usr/bin/ffmpeg` and `/usr/bin/ffprobe`, version 8.1.2, which are already installed on this machine. Do not install ffmpeg or build it from source unless the user asks.

- Read the local source tree at `~/workspace/motion-stack/repos/FFmpeg_FFmpeg` only when source level detail is needed, and use the official documentation at https://ffmpeg.org/documentation.html for filter and option reference.

- Probe every input file before processing it, and keep the original file untouched by writing results to a new output name.

## Probe media

- Show a readable summary with `ffprobe -hide_banner -i <file>`.

- Get machine readable stream and format data with `ffprobe -v error -show_format -show_streams -of json <file>`.

- Read duration, resolution, frame rate, codecs and bitrate from the probe output before choosing conversion settings.

## Convert and transcode

- Convert almost anything to a widely compatible MP4 with `ffmpeg -i <in> -c:v libx264 -crf 23 -preset medium -c:a aac -b:a 128k <out.mp4>`. Lower the CRF toward 18 for higher quality and larger files, or raise it toward 28 for smaller files.

- Keep the video untouched and only re-encode audio with `-c:v copy` when the container change is all that is needed.

- Add `-movflags +faststart` for MP4 files that should start playing before a full download finishes.

## Trim, resize and extract

- Cut a segment accurately by re-encoding with `ffmpeg -ss 00:00:10 -i <in> -t 00:00:05 -c:v libx264 -c:a aac <out.mp4>`. Use `-c copy` instead only when keyframe aligned cuts are acceptable, because stream copy can only cut at keyframes.

- Scale video with `-vf scale=1280:-2`, where `-2` keeps the aspect ratio with an even height that codecs require.

- Extract one frame per second as images with `ffmpeg -i <in> -vf fps=1 frame%04d.png`, and grab a single thumbnail with `ffmpeg -ss 00:00:05 -i <in> -frames:v 1 thumb.jpg`.

- Make a GIF with a generated palette for good colors: `ffmpeg -i <in> -vf "fps=10,scale=480:-1:flags=lanczos,palettegen" -y palette.png` then `ffmpeg -i <in> -i palette.png -lavfi "fps=10,scale=480:-1:flags=lanczos [x]; [x][1:v] paletteuse" <out.gif>`.

## Audio work

- Extract audio with `ffmpeg -i <in> -vn -c:a libmp3lame -q:a 2 <out.mp3>`, or keep the original codec with `-vn -c:a copy` when the format already fits.

- Replace the audio of a video with `ffmpeg -i <video> -i <audio> -map 0:v -map 1:a -c:v copy -shortest <out.mp4>`.

- Normalize loudness for speech and social uploads with `-af loudnorm=I=-16:TP=-1.5:LRA=11`. Mention that a two pass loudnorm run is more accurate when quality matters.

## Join, speed, subtitles and watermarks

- Join clips that share codec and resolution with the concat demuxer: write lines of `file '<name>'` into `list.txt`, then run `ffmpeg -f concat -safe 0 -i list.txt -c copy <out.mp4>`. Re-encode instead of copying when the clips differ in format.

- Change speed with `-vf setpts=0.5*PTS -af atempo=2.0` for double speed, and chain `atempo` filters or keep the value between 0.5 and 100 per filter as ffmpeg 8.x allows.

- Burn subtitles into the picture with `-vf subtitles=<file.srt>`, or add a soft subtitle track to MP4 with `ffmpeg -i <in> -i <subs.srt> -c copy -c:s mov_text <out.mp4>`.

- Overlay a watermark image with `ffmpeg -i <video> -i <logo.png> -filter_complex "[0:v][1:v]overlay=10:10" -c:a copy <out.mp4>`, and adjust the overlay coordinates for other corners.

## Verify the result

- Check the exit status of every ffmpeg run and read the final summary lines for errors before reporting success.

- Probe the output file and compare duration, resolution and codecs with what the task asked for.

- Generate harmless test media with lavfi when a recipe needs a quick check, for example `ffmpeg -f lavfi -i testsrc=duration=2:size=320x240:rate=10 -c:v libx264 -pix_fmt yuv420p /tmp/ffmpeg-test.mp4`.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [FFmpeg documentation](https://ffmpeg.org/documentation.html) for the full command line, filter and codec reference.

- [FFmpeg on GitHub](https://github.com/FFmpeg/FFmpeg) for the source repository, which is also cloned locally under the motion stack.
