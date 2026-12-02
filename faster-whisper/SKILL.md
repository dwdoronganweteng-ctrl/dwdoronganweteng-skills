---
name: faster-whisper
description: Transcribe audio and video speech to text and subtitles with faster-whisper (SYSTRAN's CTranslate2 reimplementation of OpenAI Whisper). Use to make subtitles (SRT/VTT) from narration or footage, transcribe interviews or voiceovers, detect spoken language, and get word-level timestamps — on CPU or GPU, several times faster than openai-whisper.
---

# faster-whisper

- faster-whisper runs OpenAI's Whisper models on CTranslate2, so it is faster and lighter than the reference implementation while producing the same transcripts. Source is cloned locally at `~/workspace/motion-stack/repos/SYSTRAN_faster-whisper`; upstream: https://github.com/SYSTRAN/faster-whisper.

- Install with `pip install faster-whisper` in a virtual environment. Model weights download automatically from Hugging Face on first use (for example `large-v3` is about 3 GB); they are not part of the local clone.

- This machine is CPU-only: use `device="cpu", compute_type="int8"` here. On a GPU machine use `device="cuda", compute_type="float16"` for best speed/accuracy.

## Transcribe

```python
from faster_whisper import WhisperModel

model = WhisperModel("large-v3", device="cpu", compute_type="int8")
segments, info = model.transcribe("narasi.mp3", beam_size=5)
print(info.language, info.language_probability)
for seg in segments:  # segments is a generator — iterate to actually run
    print(f"[{seg.start:.2f} -> {seg.end:.2f}] {seg.text}")
```

- `transcribe()` returns a lazy generator: nothing is decoded until you iterate over `segments`. Materialize with `list(segments)` when you need random access.

- Pin the language when you know it (`language="id"` for Indonesian) instead of relying on auto-detection; it is faster and avoids wrong-language transcripts on short clips.

- Turn on `vad_filter=True` for recordings with long silences or music-only stretches — the built-in Silero VAD skips non-speech and reduces hallucinated text during silence.

- Use `word_timestamps=True` when you need per-word timing for karaoke-style captions or precise subtitle splitting; each segment then carries a `words` list.

## Write subtitles

```python
def srt_time(t):
    h, m = int(t // 3600), int(t % 3600 // 60)
    s, ms = int(t % 60), int((t - int(t)) * 1000)
    return f"{h:02d}:{m:02d}:{s:02d},{ms:03d}"

with open("subs.srt", "w", encoding="utf-8") as f:
    for i, seg in enumerate(segments, 1):
        f.write(f"{i}\n{srt_time(seg.start)} --> {srt_time(seg.end)}\n{seg.text.strip()}\n\n")
```

- Keep one spoken sentence per cue and cap lines around 42 characters for readable burned-in or soft subtitles; split long segments on word timestamps when needed.

- Feed the resulting SRT to the `ffmpeg` skill to burn subtitles into a video or add them as a soft track.

## Batch and long files

- For many files, load the model once and transcribe in a loop; model loading dominates short jobs.

- For very long recordings, `BatchedInferencePipeline(model).transcribe(...)` decodes chunks in parallel and is much faster on GPU; results are equivalent for subtitle work.

- Extract the audio track first with the `ffmpeg` skill (`-vn -c:a libmp3lame` or 16 kHz WAV) when the source is a video — faster-whisper also decodes audio itself via PyAV, but a clean audio file makes reruns cheaper.

## Verify the result

- Print `info.language` and its probability; a low probability or wrong language means you should rerun with an explicit `language=`.

- Spot-check the first, middle, and last cues against the audio, and confirm the final cue's end time is close to the media duration from `ffprobe`.

- If the transcript repeats a phrase endlessly (a classic Whisper loop), rerun with `vad_filter=True` and, if needed, a smaller `beam_size` or `condition_on_previous_text=False`.

## Websites

- [faster-whisper on GitHub](https://github.com/SYSTRAN/faster-whisper) — README with model list, GPU/CPU compute types, and the batched pipeline.

- [Whisper model cards on Hugging Face](https://huggingface.co/Systran) — the converted CTranslate2 weights this library downloads.
