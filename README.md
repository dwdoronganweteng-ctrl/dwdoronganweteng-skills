# dwdoronganweteng-skills — Agent Skills + FFmpeg

Repo ini berisi skill tambahan yang dipasang untuk dwdoronganweteng (Muse) pada 2026-12-01, dari link yang diberikan Ristu: agentskills.io dan FFmpeg.

## Isi repo

- `agentskills-reference/` — skill referensi format Agent Skills (SKILL.md + skill.yaml). Folder `references/` di dalamnya berisi halaman dokumentasi resmi dari agentskills.io: spesifikasi SKILL.md, panduan membuat skill, best practices, optimasi deskripsi, evaluasi skill, penggunaan script, dan panduan menambah dukungan skills di client.
- `ffmpeg/` — skill penggunaan ffmpeg/ffprobe (SKILL.md + skill.yaml): probe media, convert/transcode ke MP4, trim, resize, ekstrak frame/audio, video ke GIF, gabung klip, ubah kecepatan, subtitle, watermark, dan normalisasi loudness.

## Sumber

- Agent Skills: https://agentskills.io/home
- Indeks dokumentasi: https://agentskills.io/llms.txt
- Repo spesifikasi: https://github.com/agentskills/agentskills
- FFmpeg: https://ffmpeg.org/
- Repo FFmpeg: https://github.com/FFmpeg/FFmpeg

## Catatan

- Binary FFmpeg versi 8.1.2 sudah terpasang di mesin ini (`/usr/bin/ffmpeg`, plus `ffprobe`), jadi skill `ffmpeg` langsung bisa dipakai tanpa install apa pun. Repo source FFmpeg lengkap disimpan lokal di mesin (sekitar 144 MB hasil clone dangkal) dan tidak ikut di-upload ke sini karena terlalu besar untuk upload web — silakan ambil dari repo resminya di link di atas.
- Repo agentskills/agentskills juga sudah di-clone lokal (sekitar 2,7 MB). Isinya spesifikasi dan dokumentasi, bukan kumpulan skill — tidak ada file SKILL.md di dalamnya, jadi skill `agentskills-reference` di repo ini dibuat sebagai rangkuman referensinya.
- Link https://connector.md/ yang ikut diberikan ternyata domain parkir ("Something new is in the works") — tidak ada apa pun yang bisa diinstal dari sana, jadi tidak ada isinya di repo ini.
