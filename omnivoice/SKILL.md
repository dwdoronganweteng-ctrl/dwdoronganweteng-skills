---
name: omnivoice
description: Generate speech with OmniVoice (k2-fsa), a zero-shot multilingual text-to-speech model covering 600+ languages with voice cloning and voice design. Use to clone a voice from a short reference clip, design a voice from attributes (age, pitch, accent, whisper), or narrate in languages Piper and other local TTS do not cover.
---

# OmniVoice

- OmniVoice is a state-of-the-art zero-shot TTS model from the k2-fsa team (the icefall/sherpa ecosystem): one model, 600+ languages, voice cloning from a short reference recording, and voice design from speaker attributes. Source is cloned locally at `~/workspace/motion-stack/repos/k2-fsa_OmniVoice`; model weights live on Hugging Face at `k2-fsa/OmniVoice` and download on first use.

- It is a PyTorch model and wants a GPU for comfortable speed (reported RTF as low as 0.025 on suitable hardware). This machine is CPU-only, so treat local runs here as slow experiments; prefer a GPU runtime (Colab/Kaggle) for production narration, or use the hosted Hugging Face Space for a quick test.

## Install

```bash
pip install torch torchaudio   # use the CUDA build from the README on GPU machines
pip install omnivoice          # or: pip install git+https://github.com/k2-fsa/OmniVoice.git
```

- If Hugging Face downloads stall, set `HF_ENDPOINT="https://hf-mirror.com"` before running, as the README suggests.

## Generate speech

```python
from omnivoice import OmniVoice

model = OmniVoice.from_pretrained("k2-fsa/OmniVoice", device_map="cuda", dtype="float16")

# Plain TTS (model picks a voice)
audio = model.generate(text="This is a sentence without a voice prompt.")

# Voice cloning: build a prompt once from a reference clip + its transcript
prompt = model.create_voice_clone_prompt(ref_audio="ref.wav", ref_text="…transcript of ref.wav…")
audio = model.generate(text="Hello again!", voice_clone_prompt=prompt)
```

- Voice design: pass an `instruct` describing the speaker (for example gender, age, pitch, accent/dialect, or whisper) instead of a clone prompt, per the README's Python API section. Fine-grained control also includes non-verbal tags such as `[laughter]` and pronunciation fixes via pinyin or phonemes.

- Normalize numbers to words for better delivery: pass `normalize_text=True` to `generate()` (needs the `omnivoice[tn]` extra) or pre-normalize the script yourself.

- Try it without code: the local demo UI `omnivoice-demo --ip 0.0.0.0 --port 8001`, the Hugging Face Space, or the Colab notebook linked from the README.

## Consent and safety

- Only clone voices the user owns or has explicit permission to clone. Never clone a group member's, a client's, or a public figure's voice from shared clips without their consent, and label AI-cloned audio as synthetic when publishing.

## Verify the result

- Listen for identity (does it sound like the reference speaker?), language correctness, and artifacts on long sentences; split long scripts into sentence-sized chunks and stitch with the `ffmpeg` skill for stable quality.

- Probe outputs with `ffprobe` for sample rate and duration before handing them to editing tools.

## Websites

- [OmniVoice on GitHub](https://github.com/k2-fsa/OmniVoice) — README with installation, Python API, and CLI tools.

- [OmniVoice on Hugging Face](https://huggingface.co/k2-fsa/OmniVoice) — model card, files, and the hosted Space for quick tests.
