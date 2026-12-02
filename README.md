# dwdoronganweteng-skills — Semua 54 Skill (Agent Skills + FFmpeg + Motion + 3D)

Repo ini berisi **semua 54 skill** yang terpasang untuk dwdoronganweteng (Muse) per 2026-12-02 — skill motion graphics & kamera, GSAP, Remotion, HyperFrames, FFmpeg, Three.js, Blender, dan referensi Agent Skills. Dibagikan oleh Ristu supaya teman/saudara bisa ikut memakai.

## Cara pakai (buat teman/saudara)

Cara paling gampang — sekali download semua:

1. Download file **`semua-skill.zip`** dari repo ini (klik nama file-nya, lalu tombol download), atau klik tombol hijau **Code → Download ZIP** untuk mengunduh seluruh repo.
2. Ekstrak ZIP-nya.
3. Copy folder skill yang mau dipakai ke folder skills agent kamu — contoh di Claude Code: `~/.claude/skills/` (satu folder per skill, di dalamnya ada `SKILL.md`).
4. Restart / buka sesi baru di agent kamu — skill otomatis terbaca dari file `SKILL.md`-nya.
5. Khusus skill `ffmpeg`: pastikan program ffmpeg sudah ter-install di komputermu (https://ffmpeg.org/download.html). Khusus `blender-python`: perlu Blender (https://www.blender.org/download/). Khusus `threejs`: perlu Node/browser modern untuk menjalankan kode Three.js-nya.

File `semua-41-skill.zip` adalah snapshot lama (41 skill, 2026-12-01) — pakai `semua-skill.zip` untuk versi lengkap terbaru. Semua skill juga bisa dibaca langsung per-folder di repo ini.

## Daftar 54 skill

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

Total: 54 folder skill. ZIP semua skill (`semua-skill.zip`): 1.002 file, ±3,5 MB.

## Sumber

- Agent Skills: https://agentskills.io/home — indeks dokumentasi: https://agentskills.io/llms.txt — repo spesifikasi: https://github.com/agentskills/agentskills
- FFmpeg: https://ffmpeg.org/ — repo: https://github.com/FFmpeg/FFmpeg
- Three.js: https://threejs.org/ — repo: https://github.com/mrdoob/three.js
- Blender: https://www.blender.org/ — repo: https://github.com/blender/blender
- EffectCraft: https://getartcraft.com/apps/effectcraft — repo: https://github.com/storytold/effectcraft
- Skill motion berasal dari repo publik GSAP, Remotion, HyperFrames, LottieFiles, HowSeen, rea-video, lemo-opuscar, dan pixelfx (terpasang lokal 2026-12-01 s.d. 2026-12-02).

## Catatan

- Binary FFmpeg versi 8.1.2 sudah terpasang di mesin pemilik repo (`/usr/bin/ffmpeg` + `ffprobe`) dan lolos smoke test. Repo source FFmpeg lengkap disimpan lokal, tidak ikut di-upload ke sini — ambil dari repo resminya di link di atas.
- Clone lokal repo besar (remotion, three.js, blender) disimpan di mesin pemilik sebagai referensi; blender hanya clone sparse (README + dokumentasi Python API) karena repo penuhnya ber-GB-GB.
- Link https://connector.md/ yang ikut diberikan ternyata domain parkir ("Something new is in the works") — tidak ada apa pun yang bisa diinstal dari sana, jadi tidak ada isinya di repo ini.
