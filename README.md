# dwdoronganweteng-skills — Semua 108 Skill (Agent Skills + FFmpeg + Motion + 3D + Audio)

Repo ini berisi **semua 108 skill** yang terpasang untuk dwdoronganweteng (Muse) per 2026-12-02 — skill motion graphics & kamera, GSAP, Remotion, HyperFrames, FFmpeg, Three.js, Blender, audio/suara (transkripsi & TTS), utilitas video, dan referensi Agent Skills. Dibagikan oleh Ristu supaya teman/saudara bisa ikut memakai.

## Cara pakai (buat teman/saudara)

Cara paling gampang — sekali download semua:

1. Download file **`semua-skill.zip`** dari repo ini (klik nama file-nya, lalu tombol download), atau klik tombol hijau **Code → Download ZIP** untuk mengunduh seluruh repo.
2. Ekstrak ZIP-nya.
3. Copy folder skill yang mau dipakai ke folder skills agent kamu — contoh di Claude Code: `~/.claude/skills/` (satu folder per skill, di dalamnya ada `SKILL.md`).
4. Restart / buka sesi baru di agent kamu — skill otomatis terbaca dari file `SKILL.md`-nya.
5. Catatan kebutuhan khusus: skill `ffmpeg` butuh program ffmpeg ter-install (https://ffmpeg.org/download.html). Skill `blender-python` dan keluarga `blender-*` butuh Blender (https://www.blender.org/download/). Skill `threejs` butuh Node/browser modern. Skill audio (`faster-whisper`, `openai-whisper`, `piper-tts`, `omnivoice`, `moviepy`, `yt-dlp`, `auto-editor*`) butuh Python + pip; `omnivoice` dan `invokeai` praktisnya butuh GPU. Skill `chrome-devtools*` dan kawan-kawannya butuh Node.js + Chrome. Skill `openverse` cukup koneksi internet (API publik, tanpa API key).

File `semua-41-skill.zip` adalah snapshot lama (41 skill, 2026-12-01) — pakai `semua-skill.zip` untuk versi lengkap terbaru. Semua skill juga bisa dibaca langsung per-folder di repo ini.

## Daftar 108 skill

**Baru (2026-12-02) — dari grup WhatsApp "Sharing Muse Skill and Promnt"**

Sumber tambahan ini: link-link repo publik yang dibagikan anggota grup WhatsApp *Sharing Muse Skill and Promnt* (ekspor chat diberikan oleh Ristu pada 2026-12-02). Yang diambil hanya link repo publik dan pengetahuan tool-nya — tidak ada data pribadi anggota grup di repo ini.

Skill resmi dari repo-nya langsung (46):

*Blender — paket EL4CTEO/blender-skills (28):*
- `blender-core`, `blender-scene-setup`, `blender-workflow-recipes`, `blender-pipeline-automation`, `blender-addon-development`
- `blender-hardsurface-modeling`, `blender-sculpting`, `blender-retopology-uv`, `blender-character-rigging`, `blender-facial-shapekeys`
- `blender-animation`, `blender-clothing`, `blender-hair-grooming`, `blender-simulation`, `blender-geometry-nodes`
- `blender-pbr-materials`, `blender-texturing`, `blender-texture-baking`, `blender-lighting-lookdev`, `blender-stylized-npr`
- `blender-environment-kits`, `blender-time-of-day`, `blender-weather-fx`, `blender-rendering`, `blender-export-pipelines`
- `blender-game-optimization`, `blender-asset-qa`, `blender-video-editing`

*Video & editing (7):*
- `auto-editor`, `auto-editor-effects`, `auto-editor-export`, `auto-editor-transcribe`, `auto-editor-transitions` — potong bagian senyap otomatis dan efek/transisi/ekspor dari WyattBlue/auto-editor
- `remotion-motion-graphics` — motion graphics Remotion tingkat lanjut, anti generik (dari haidrrrry/claude-remotion-skill)
- `impeccable` — kosakata desain untuk agent: kritik, audit, dan poles UI anti "AI slop" (dari pbakaus/impeccable)

*Chrome DevTools untuk agent (8):* `chrome-devtools`, `chrome-devtools-cli`, `a11y-debugging`, `cookie-debugging`, `debug-optimize-lcp`, `inspect-in-devtools`, `memory-leak-debugging`, `troubleshooting` — dari ChromeDevTools/chrome-devtools-mcp, supaya agent bisa memeriksa & memperbaiki tampilan browsernya sendiri sebelum ekspor.

*Produksi film Muse (3):*
- `muse-video-prompt-skill` — workflow prompt video bawaan Muse: template 6 bagian → generate → sambung segmen → verifikasi frame (dari masonmosen/muse-video-prompt-skill)
- `muse-video` — perencanaan produksi video dengan 6 peran (sutradara, penulis, sinematografer, dll.): naskah, storyboard, arahan seni/visual (dari LuoJiangYong/muse-video-skill)
- `animated-short-film` — pipeline film pendek animasi lengkap di Muse: character sheet, story bible, keyframes, mega prompt, VO, rakit ffmpeg (dari sonlovinbot-team/Muse-animated-short-film)

Skill buatan lokal dari isi repo-nya (8):
- `faster-whisper` — transkripsi & subtitle otomatis cepat (SYSTRAN/faster-whisper, basis CTranslate2)
- `openai-whisper` — transkripsi versi referensi OpenAI, CLI siap pakai dengan output SRT/VTT/JSON (openai/whisper)
- `piper-tts` — text-to-speech lokal offline di CPU, banyak bahasa termasuk Indonesia & Jepang (OHF-Voice/piper1-gpl)
- `omnivoice` — TTS zero-shot 600+ bahasa dengan voice cloning & voice design (k2-fsa/OmniVoice; praktisnya butuh GPU)
- `moviepy` — editing video dari Python: potong, gabung, overlay teks, efek, ekspor (Zulko/moviepy v2)
- `yt-dlp` — unduh video/audio + subtitle dari YouTube & situs lain untuk bahan edit/referensi (yt-dlp/yt-dlp)
- `invokeai` — generasi & edit gambar lokal (SD/SDXL/FLUX) dengan web UI + canvas (invoke-ai/InvokeAI; butuh GPU)
- `openverse` — cari gambar & audio berlisensi terbuka (CC/public domain) via API Openverse, lengkap dengan cek lisensi & atribusi (WordPress/openverse)

Catatan jujur soal daftar dari grup: banyak link di chat ternyata repo yang SUDAH terpasang dari instalasi sebelumnya (remotion-dev/skills, remotion-dev/remotion, blender/blender, greensock/GSAP, greensock/gsap-skills, FFmpeg/FFmpeg, mrdoob/three.js, heygen-com/hyperframes, lemomo-ai/lemo-opuscar, JuneYaooo/rea-video) — tidak ada duplikat. Satu repo sengaja TIDAK dipasang: Gebang-Studio/MusangAPI, karena itu bukan skill produksi melainkan wrapper yang mengubah akun web Muse menjadi API (di luar pola pakai yang aman untuk dibagikan). Item non-repo di chat (folder SFX di Google Drive, situs tool web) juga tidak diproses karena bukan repo skill.

**Baru (2026-12-02) — dari 12 repo yang diberikan Ristu**

Skill resmi dari repo-nya langsung (9):
- `rea-video` — bedah cara sebuah video dibuat (real/AI/3D/animasi/kode), lapisan overlay, audio, dan rencana remake-nya (dari JuneYaooo/rea-video)
- `lemo-opuscar` — sutradarai & produksi film pendek full-code dalam gaya-gaya library Lemo-Opuscar (dari lemomo-ai/lemo-opuscar)
- `pixelfx` — efek pixel-art & animasi sprite dari library pixelfx, 244 efek siap pakai, ekspor sprite sheet (dari patch-gg/pixelfx)
- `captions-overlay`, `changelog-video`, `cut-the-curve`, `motion-doctrine`, `oversized-cursor`, `seam-craft` — enam skill resmi tambahan dari repo HyperFrames (doktrin caption, video changelog, katalog teknik transisi, gerbang motion, kursor raksasa, dan prasyarat render seam)

Skill buatan lokal dari isi repo-nya (4):
- `threejs` — bangun scene 3D web dengan Three.js: scene/camera/renderer, material & lighting, loader GLTF, animasi, post-processing, render jadi video (dari mrdoob/three.js)
- `blender-python` — otomasi Blender lewat Python API (bpy): bangun scene/model/material/animasi dan render headless dari command line (dari blender/blender)
- `effectcraft` — compositor motion graphics/VFX open-source berbahasa Rust: layer, keyframe, 308 efek, ekspresi, kamera 3D, render queue, Lottie dua arah, bisa discript via CLI & MCP (dari storytold/effectcraft)
- `awesome-opus55-videos` — perpustakaan 703 prompt video code-generated yang sudah terbukti (motion graphics, explainer, 3D, game) untuk dicari & dipakai ulang (dari yihui-dev/awesome-opus5-5-videos)

Catatan jujur soal 12 repo itu: remotion-dev/skills, heygen-com/hyperframes (9 kanonis), greensock/GSAP dan FFmpeg/FFmpeg isinya sudah terpasang dari sebelumnya, jadi tidak ada duplikat. Repo utama remotion-dev/remotion juga diperiksa — skill pengguna di dalamnya sama persis dengan remotion-dev/skills; sisanya (±79 skill di `.agents/skills`) adalah skill internal maintainer untuk mengembangkan Remotion itu sendiri, sengaja tidak dipasang.

**Baru (2026-12-01 malam)**
- `ffmpeg` — resep praktis ffmpeg/ffprobe: probe, convert/transcode MP4, trim, resize, ekstrak frame/audio, video ke GIF, gabung klip, ubah kecepatan, subtitle, watermark, normalisasi loudness
- `agentskills-reference` — referensi format Agent Skills + dokumentasi resmi agentskills.io

**GSAP (8)**
- `gsap-core`, `gsap-timeline`, `gsap-scrolltrigger`, `gsap-plugins`, `gsap-react`, `gsap-frameworks`, `gsap-utils`, `gsap-performance`

**Remotion (15)**
- `remotion-best-practices`, `remotion-captions`, `remotion-create`, `remotion-docs`, `remotion-elements`, `remotion-interactivity`, `remotion-license`, `remotion-maps`, `remotion-markup`, `remotion-multimedia`, `remotion-render`, `remotion-saas`, `remotion-studio`, `remotion-upgrade`, `remotion-video-agent`

**HyperFrames & kawan-kawan (9)**
- `hyperframes`, `hyperframes-cli`, `hyperframes-registry`, `media-use`, `remotion-to-hyperframes`, `reverse-any-video`, `slideshow`, `style-sampling`, `figma`

**Motion design (7)**
- `lottiefiles-motion-design`, `howseen-motion-design`, `text-to-lottie`, `motion-director`, `generative-media-director`, `site-motion-excellence-director`, `web-motion-auditor`

Total: 108 folder skill. ZIP semua skill (`semua-skill.zip`): 1.533 file, ±14 MB.

## Sumber

- Agent Skills: https://agentskills.io/home — indeks dokumentasi: https://agentskills.io/llms.txt — repo spesifikasi: https://github.com/agentskills/agentskills
- FFmpeg: https://ffmpeg.org/ — repo: https://github.com/FFmpeg/FFmpeg
- Three.js: https://threejs.org/ — repo: https://github.com/mrdoob/three.js
- Blender: https://www.blender.org/ — repo: https://github.com/blender/blender
- EffectCraft: https://getartcraft.com/apps/effectcraft — repo: https://github.com/storytold/effectcraft
- Skill motion berasal dari repo publik GSAP, Remotion, HyperFrames, LottieFiles, HowSeen, rea-video, lemo-opuscar, dan pixelfx (terpasang lokal 2026-12-01 s.d. 2026-12-02).
- Tambahan audio/video/dev berasal dari repo publik yang dibagikan di grup WhatsApp "Sharing Muse Skill and Promnt": SYSTRAN/faster-whisper, openai/whisper, OHF-Voice/piper1-gpl, k2-fsa/OmniVoice, WyattBlue/auto-editor, Zulko/moviepy, yt-dlp/yt-dlp, ChromeDevTools/chrome-devtools-mcp, pbakaus/impeccable, WordPress/openverse, invoke-ai/InvokeAI, EL4CTEO/blender-skills, haidrrrry/claude-remotion-skill, masonmosen/muse-video-prompt-skill, LuoJiangYong/muse-video-skill, sonlovinbot-team/Muse-animated-short-film.

## Catatan

- Binary FFmpeg versi 8.1.2 sudah terpasang di mesin pemilik repo (`/usr/bin/ffmpeg` + `ffprobe`) dan lolos smoke test. Repo source FFmpeg lengkap disimpan lokal, tidak ikut di-upload ke sini — ambil dari repo resminya di link di atas.
- Clone lokal repo besar (remotion, three.js, blender, InvokeAI, moviepy) disimpan di mesin pemilik sebagai referensi; blender hanya clone sparse (README + dokumentasi Python API) dan openverse hanya sparse (monorepo layanan — skill-nya memakai API publiknya) karena repo penuhnya ber-GB-GB.
- Link https://connector.md/ yang ikut diberikan ternyata domain parkir ("Something new is in the works") — tidak ada apa pun yang bisa diinstal dari sana, jadi tidak ada isinya di repo ini.
