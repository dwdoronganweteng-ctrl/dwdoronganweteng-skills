---
name: openai-whisper
description: Transcribe and translate speech with OpenAI's original Whisper command-line tool and Python API. Use for a quick, dependable speech-to-text pass with ready-made txt/VTT/SRT/JSON outputs, language detection, and translation of non-English speech into English.
---

# OpenAI Whisper

- This is the reference Whisper implementation from OpenAI: a `whisper` CLI plus a Python API. Source is cloned locally at `~/workspace/motion-stack/repos/openai_whisper`; upstream: https://github.com/openai/whisper.

- Install with `pip install -U openai-whisper` in a virtual environment. It needs the `ffmpeg` binary on PATH (already installed on this machine, version 8.1.2) and downloads model weights on first use. Prefer the `faster-whisper` skill when speed or memory matters — it runs the same models several times faster; use this skill when you want the reference behavior and its all-in-one CLI outputs.

## Command-line transcription

- Transcribe with defaults (the `turbo` model): `whisper audio.mp3`. Outputs `audio.txt`, `.vtt`, `.srt`, `.json`, and `.tsv` next to the input.

- Choose a model with `--model`: `tiny`, `base`, `small`, `medium`, `large` (multilingual, slower and more accurate as they grow) and `turbo` (fast, best for English transcription). The `.en` variants are English-only.

- The `turbo` model is NOT trained for translation. To translate non-English speech into English, use a multilingual model with `--task translate`, for example `whisper pidato.mp3 --model large --task translate`.

- Pin the language when known: `whisper narasi.wav --language Indonesian` (names or ISO codes both work). Leave it unset for automatic detection on mixed or unknown audio.

- Useful flags: `--output_dir <dir>`, `--output_format srt` (or `vtt`, `txt`, `json`, `all`), `--fp16 False` on CPUs that complain about half precision, and `--device cuda` / `--device cpu` to pick hardware explicitly. This machine is CPU-only.

## Python API

```python
import whisper

model = whisper.load_model("turbo")
result = model.transcribe("audio.mp3")
print(result["text"])          # full transcript
print(result["language"])      # detected language
for seg in result["segments"]:  # per-segment start/end/text
    print(seg["start"], seg["end"], seg["text"])
```

- Use the API when the transcript feeds another step (summaries, subtitle post-processing, alignment with video cuts) instead of writing files.

## Verify the result

- Check the detected language printed at the start of the CLI run; if it is wrong, rerun with an explicit `--language`.

- Compare the JSON's last segment end against the media duration from `ffprobe`; a transcript that stops early usually means truncated or corrupt input audio.

- For subtitles, open the `.srt` and spot-check a few cues against the audio before burning them in with the `ffmpeg` skill.

## Websites

- [Whisper on GitHub](https://github.com/openai/whisper) — model table with sizes, speeds, and language support.

- [Whisper paper and model card](https://github.com/openai/whisper#approach) — what the models were trained to do, including translation limits.
