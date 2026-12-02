---
name: yt-dlp
description: Download video and audio from YouTube and many other sites with yt-dlp for use as editing material or reference. Use to fetch a clip, extract audio only, grab subtitles (manual or automatic), choose a specific resolution/format, or archive a playlist — only for content the user has the rights to use.
---

# yt-dlp

- yt-dlp is a feature-rich command-line downloader for YouTube and a long list of other sites, forked from youtube-dl. Source is cloned locally at `~/workspace/motion-stack/repos/yt-dlp_yt-dlp`; upstream: https://github.com/yt-dlp/yt-dlp. It merges separate video/audio streams with ffmpeg, which is already installed on this machine.

- Install or update with `pip install -U yt-dlp`. Sites change often — when a download suddenly fails, updating yt-dlp is the first fix to try.

- Rights first: only download material the user owns, that is openly licensed, or that they otherwise have permission to reuse. For openly licensed stock media, the `openverse` skill is the safer source.

## Download recipes

- Best quality MP4: `yt-dlp -f "bv*[ext=mp4]+ba[ext=m4a]/b[ext=mp4]" --merge-output-format mp4 <url>`.

- List what a page offers with `yt-dlp -F <url>`, then pick exact format IDs: `yt-dlp -f 137+140 <url>`.

- Cap resolution for reference material: `yt-dlp -f "bv*[height<=720]+ba/b[height<=720]" <url>` keeps files small when the clip is only for study or a remake reference.

- Audio only as MP3: `yt-dlp -x --audio-format mp3 --audio-quality 0 <url>`. Keep the original codec instead with `-x` alone when no conversion is needed.

- Name outputs predictably: `-o "%(title)s [%(id)s].%(ext)s"`, and per project keep a folder per source video.

## Subtitles and metadata

- Download manual subtitles: `yt-dlp --write-subs --sub-langs "id.*,en.*" --skip-download <url>`. For auto-generated captions use `--write-auto-subs`; convert to SRT with `--sub-format srt/best` or post-process with ffmpeg.

- Write the video's metadata and description for reference: `--write-info-json --write-description` — useful when documenting where remake material came from.

- Embed subtitles, thumbnail, and metadata into the final file with `--embed-subs --embed-thumbnail --embed-metadata` when archiving a single-file copy.

## Playlists and batches

- Download a whole playlist into numbered files: `-o "%(playlist_index)03d - %(title)s.%(ext)s" <playlist-url>`. Restrict ranges with `--playlist-items 1-5` or `--playlist-start/--playlist-end`.

- Read URLs from a text file with `-a urls.txt`, and add `--download-archive done.txt` so reruns skip finished items.

## Verify the result

- Confirm the file plays and matches expectations with `ffprobe`: duration close to the page's stated length, expected resolution and codecs present.

- If YouTube returns 403 or "Sign in to confirm you're not a bot", stop and report it rather than escalating to account cookies by default; mention that `--cookies-from-browser` exists but only use it with the user's own browser and explicit approval, since it hands yt-dlp their logged-in session.

## Websites

- [yt-dlp on GitHub](https://github.com/yt-dlp/yt-dlp) — README with the full format-selection grammar and option list.

- [Supported sites list](https://github.com/yt-dlp/yt-dlp/blob/master/supportedsites.md) — check whether a given site is supported before promising a download.
