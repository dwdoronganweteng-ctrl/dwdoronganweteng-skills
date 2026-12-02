---
name: invokeai
description: Generate and edit images locally with InvokeAI, the creative image-generation application with a web UI, unified canvas, and model manager. Use to plan or run local txt2img/img2img/inpainting for storyboards, keyframes, and concept art on a machine with a suitable GPU.
---

# InvokeAI

- InvokeAI is a full local image-generation application (Stable Diffusion, SDXL, FLUX and related models) with a browser-based studio: generation forms, a unified canvas for inpainting/outpainting and compositing, a gallery/board system, and a model manager. Source is cloned locally at `~/workspace/motion-stack/repos/invoke-ai_InvokeAI`; upstream: https://github.com/invoke-ai/InvokeAI.

- Hardware reality: InvokeAI needs a real GPU (NVIDIA with CUDA, AMD with ROCm on Linux, or Apple Silicon). This machine is CPU-only with no GPU, so InvokeAI cannot run usefully here — use this skill to prepare prompts, model choices, and workflows, and to drive an installation on a GPU machine or cloud GPU runtime the user controls.

## Install and launch

- The supported path is the Invoke Launcher: download it from https://github.com/invoke-ai/launcher/releases/latest, run it, and let it install/update InvokeAI into a folder it manages (see https://invoke.ai/start-here/installation/ for requirements and the FAQ).

- Launch from the Launcher, then open the web UI in the browser (default local address `http://127.0.0.1:9090`). Everything runs locally; generated images stay on that machine.

- Models are installed from inside the app: Model Manager → add models by Hugging Face repo ID or URL, or import local model files. Base models worth starting from: SDXL for general stills and storyboards, FLUX for higher-fidelity keyframes when VRAM allows, plus the matching VAE/ControlNet/LoRA assets a given workflow needs.

## Working patterns

- Storyboards and keyframes: generate at the project's aspect ratio (for example 16:9 for film work), keep the seed and prompt recorded per shot, and use img2img from an approved frame to hold composition while restyling.

- Character consistency: reuse the same seed + reference image (IP-Adapter / reference-image features) or a trained LoRA across shots; store the winning settings on the gallery board for the character so later shots copy them exactly.

- Canvas work: use the unified canvas for inpainting fixes (hands, faces, logos), outpainting a frame to a wider aspect, and compositing generated elements over a base image.

- Batch variations: queue several seeds of the same prompt, pick winners, then upscale only the chosen images — upscaling everything wastes the GPU budget.

## Verify the result

- View outputs at full size in the gallery before approving: check hands, text, and edges, which are where local models fail most.

- Confirm the saved file's resolution and format with `ffprobe` or an image probe, and that its metadata/prompt record is stored with the project so the shot can be reproduced.

## Websites

- [InvokeAI on GitHub](https://github.com/invoke-ai/InvokeAI) — source, releases, and issue tracker.

- [InvokeAI documentation](https://invoke.ai/) — installation, features, and workflow guides.
