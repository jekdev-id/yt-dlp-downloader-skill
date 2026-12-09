# Unduh Video dengan yt-dlp — Agent Skill

> **English:** yt-dlp recipes for AI agents: download video/audio/playlists from YouTube, TikTok, Facebook, fix common errors (JS runtime, impersonation), copyright rules. Instructions are in Bahasa Indonesia. Works with any AI agent that loads `SKILL.md` skill folders (Claude Code, OpenCode, and others). MIT licensed.

Skill untuk agen AI (format `SKILL.md`). Bagian dari koleksi skill **[JekDev](https://github.com/jekdev-id/JekDev)**.

## Gunanya

Skill agen AI resep yt-dlp: unduh video/audio/playlist YouTube, TikTok, Facebook + perbaikan error + aturan hak cipta.

## Fitur

- Resep kualitas terbaik, batas resolusi, audio MP3, playlist, metadata
- Urutan perbaikan error umum (JS runtime YouTube, impersonasi, 429)
- Tidak mencari jalan memutar untuk video yang dibatasi
- Aturan hak cipta: unduhan untuk referensi/riset atau konten milik sendiri

## Contoh pakai

Minta ke agen kamu, misalnya:

> Unduh video referensi ini dalam 1080p dan ambil juga audionya sebagai MP3 untuk ditranskrip.

Perintah yang dijalankan agen (dari dalam folder skill):

```sh
yt-dlp --js-runtimes node --no-playlist -S res:1080 -o "%(id)s.%(ext)s" "<link>"
```

Detail lengkap ada di [`SKILL.md`](SKILL.md).

## Cara pasang

Nama folder sebaiknya sama dengan nama skill (`unduh_video_ytdlp`).

**Claude Code**

```sh
git clone https://github.com/jekdev-id/yt-dlp-downloader-skill.git ~/.claude/skills/unduh_video_ytdlp
```

Untuk satu proyek saja: clone ke `.claude/skills/unduh_video_ytdlp` di folder proyek.

**OpenCode / agen lain**

Clone atau salin folder ini ke folder skill yang dibaca agen kamu (mis. `~/.config/opencode/skills/unduh_video_ytdlp/`, atau folder skill di pengaturan agen), lalu mulai ulang agen.

## Dependensi

- yt-dlp, FFmpeg, runtime JavaScript (Deno atau Node)

```sh
python3 -m venv venv && venv/bin/pip install -U "yt-dlp[default,curl-cffi]"
```

## Struktur

```
unduh_video_ytdlp/
├── LICENSE
├── README.md
├── SKILL.md
```

## Catatan

- Ini alat bantu: selalu periksa hasilnya sebelum dipakai atau dikirim.
- Tidak memakai layanan online/API berbayar.

## Lisensi

MIT — lihat [LICENSE](LICENSE). © 2026 JekDev.

Skill lain dari JekDev: https://github.com/jekdev-id/JekDev
