# dwdoronganweteng-skills — Semua 41 Skill (Agent Skills + FFmpeg + Motion)

Repo ini berisi **semua 41 skill** yang terpasang untuk dwdoronganweteng (Muse) per 2026-12-01 — skill motion graphics & kamera, GSAP, Remotion, HyperFrames, FFmpeg, dan referensi Agent Skills. Dibagikan oleh Ristu supaya teman/saudara bisa ikut memakai.

## Cara pakai (buat teman/saudara)

Cara paling gampang — sekali download semua:

1. Download file **`semua-41-skill.zip`** dari repo ini (klik nama file-nya, lalu tombol download), atau klik tombol hijau **Code → Download ZIP** untuk mengunduh seluruh repo.
2. Ekstrak ZIP-nya.
3. Copy folder skill yang mau dipakai ke folder skills agent kamu — contoh di Claude Code: `~/.claude/skills/` (satu folder per skill, di dalamnya ada `SKILL.md`).
4. Restart / buka sesi baru di agent kamu — skill otomatis terbaca dari file `SKILL.md`-nya.
5. Khusus skill `ffmpeg`: pastikan program ffmpeg sudah ter-install di komputermu (https://ffmpeg.org/download.html).

Dua skill terbaru juga bisa dibaca langsung per-folder di repo ini: `ffmpeg/` dan `agentskills-reference/` (folder `references/`-nya berisi dokumentasi resmi agentskills.io).

## Daftar 41 skill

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

Total: 41 folder skill, 693 file, ±6,7 MB (ZIP semua skill: 2,8 MB).

## Sumber

- Agent Skills: https://agentskills.io/home — indeks dokumentasi: https://agentskills.io/llms.txt — repo spesifikasi: https://github.com/agentskills/agentskills
- FFmpeg: https://ffmpeg.org/ — repo: https://github.com/FFmpeg/FFmpeg
- Skill motion berasal dari repo publik GSAP, Remotion, HyperFrames, LottieFiles, dan HowSeen (terpasang lokal 2026-12-01).

## Catatan

- Binary FFmpeg versi 8.1.2 sudah terpasang di mesin pemilik repo (`/usr/bin/ffmpeg` + `ffprobe`) dan lolos smoke test. Repo source FFmpeg lengkap (±144 MB clone dangkal) disimpan lokal, tidak ikut di-upload ke sini — ambil dari repo resminya di link di atas.
- Link https://connector.md/ yang ikut diberikan ternyata domain parkir ("Something new is in the works") — tidak ada apa pun yang bisa diinstal dari sana, jadi tidak ada isinya di repo ini.
