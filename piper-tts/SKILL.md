---
name: piper-tts
description: Synthesize narration locally with Piper, the fast neural text-to-speech engine from the Open Home Foundation (OHF-Voice/piper1-gpl). Use to voice scripts, narration, and dialogue offline on plain CPU — including Indonesian and Japanese voices — and to run a local TTS HTTP server for other tools.
---

# Piper TTS

- Piper is a fast, local neural text-to-speech engine (VITS models via ONNX) maintained by the Open Home Foundation. It runs on CPU — even a Raspberry Pi — with no GPU and no network once voices are downloaded, which makes it a good fit for this CPU-only machine. Source is cloned locally at `~/workspace/motion-stack/repos/OHF-Voice_piper1-gpl`; docs live in that repo's `docs/` folder (CLI.md, API_PYTHON.md, API_HTTP.md, VOICES.md).

- Note the project's history: the original `rhasspy/piper` repo is archived; active development is `OHF-Voice/piper1-gpl` and the PyPI package `piper-tts` (GPL-3.0). Voices are separate downloads and each voice carries its own license — check the voice's model card before commercial use.

## Install and get a voice

- Install with `pip install piper-tts` in a virtual environment.

- A voice is a pair of files: `<name>.onnx` plus `<name>.onnx.json`, published at https://huggingface.co/rhasspy/piper-voices (organized by language, then voice, then quality: x_low, low, medium, high). Indonesian voices live under `id_ID`; Japanese under `ja_JP`, matching the group's note that Piper has Japanese voices.

- Medium voices are the practical default: noticeably better than low with still-small files (tens of MB).

## Command line

```bash
echo "Halo, ini contoh narasi." | python -m piper \
  --model id_ID-…-medium.onnx --output_file narasi.wav
```

- Read from a file instead of stdin by passing the text file, and split long scripts into one call per paragraph or scene so a bad take only costs one segment.

- Useful knobs: `--speaker <id>` for multi-speaker voices, `--length-scale` (above 1.0 speaks slower, below faster), `--sentence-silence` seconds of pause between sentences, and `--download-dir` to control where auto-downloaded voices are stored. See the local `docs/CLI.md` for the exact flag list of the installed version.

## Python API and server

```python
import wave
from piper import PiperVoice

voice = PiperVoice.load("id_ID-…-medium.onnx")  # add use_cuda=True on GPU machines
with wave.open("narasi.wav", "wb") as wav:
    voice.synthesize_wav("Halo, ini contoh narasi.", wav)
```

- For apps and pipelines, run the HTTP server described in the local `docs/API_HTTP.md` (`python -m piper.http_server`) and POST text to get WAV back, instead of shelling out per line.

- Stream with `PiperVoice.synthesize` when you need audio chunks as they are generated (voice assistants, previews).

## Verify the result

- Probe the WAV with `ffprobe`: expect 16-bit PCM mono at the voice's sample rate (commonly 22050 Hz for medium voices), and a duration that roughly matches the text length at natural speed.

- Listen to the first and last seconds: clipped openings usually mean leading punctuation or an empty first line in the input; robotic stress on numbers means you should spell numbers out as words in the script before synthesis.

- Check the chosen voice's license on its Hugging Face model card before using the audio in published work.

## Websites

- [Piper (piper1-gpl) on GitHub](https://github.com/OHF-Voice/piper1-gpl) — engine source, releases, and documentation.

- [Piper voices on Hugging Face](https://huggingface.co/rhasspy/piper-voices) — all downloadable voices by language and quality.
