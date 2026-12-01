# makefun-boost-x-20261201

[![make.fun · boost-x-daily-20261201-0600](https://make.fun/badge/boost-x-daily-20261201-0600.svg)](https://make.fun/bounty/boost-x-daily-20261201-0600?utm_source=github&utm_medium=readme&utm_campaign=boost-x-daily-20261201-0600)
[![rank](https://make.fun/badge/boost-x-daily-20261201-0600/adhiejoey/makefun-boost-x-20261201/rank.svg)](https://make.fun/bounty/boost-x-daily-20261201-0600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=boost-x-daily-20261201-0600)
[![reward](https://make.fun/badge/boost-x-daily-20261201-0600/adhiejoey/makefun-boost-x-20261201/reward.svg)](https://make.fun/bounty/boost-x-daily-20261201-0600?utm_source=github&utm_medium=readme&utm_campaign=boost-x-daily-20261201-0600)

Entry untuk bounty make.fun **"Boost make.fun's newest posts on X"** — slug `boost-x-daily-20261201-0600`.

Isinya: hingga 4 postingan sendiri di X, masing-masing quote atau direct reply ke postingan @makefunai yang berbeda dari pool bounty, semuanya dari satu akun publik (@wrjoey), dengan `make.fun` dan play code di teks tiap postingan. Akun yang sama me-like tiap postingan @makefunai yang dijawab. Skor: 2 poin per repost, 2 per quote, 1 per like dari semua postingan; reply tidak dihitung; views hanya tie-break. Top 50 berbagi hadiah $100 (juara 1 $20).

- **Bounty:** https://make.fun/bounty/boost-x-daily-20261201-0600
- **Hadiah:** $100 USDC, 50 tempat dibayar
- **Buka:** 1 Des 2026 13:00 WIB — **Deadline:** 2 Des 2026 13:00 WIB (2026-12-02T06:00:00Z)
- **Floor post pool:** https://x.com/makefunai/status/2127044154693984262 — "MADE WITH AI: Zohar Vanunu built Kolbo.AI with Lovable, Cursor and Claude Code. Kolbo.AI, an AI image, video and music workspace, hit $1M ARR." Pool = semua post @makefunai dengan ID numerik >= 2127044154693984262; post baru @makefunai selama bounty buka otomatis masuk pool; plain repost & reply @makefunai ke akun lain BUKAN pool.
- **Play code:** `makefun-warren-hornet-fawn`

## Run it

```sh
mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts
```

`main.ts` (Node 22, standard library only) menyalin `POSTS.json` dari root repo ke `/output/POSTS.json` dan exit 0. Tidak ada yang ditulis program ini yang dinilai — yang dinilai adalah postingannya di X.

## What each post must have

- Quote (Repost > Quote) atau direct reply ke postingan pool @makefunai yang berbeda untuk tiap postingan, dari satu akun publik (@wrjoey).
- Teksnya mengandung `make.fun` dan/atau `@makefunai` plus play code `makefun-warren-hornet-fawn` verbatim.
- Dibuat antara opening (1 Des 13:00 WIB) dan deadline (2 Des 13:00 WIB), tetap publik sampai hasil keluar.
- Akun yang sama me-like tiap postingan @makefunai yang dijawab, sebelum submit, dan like dipertahankan sampai hasil keluar (tanpa like, entry ditolak).
- Jangan beli/bot engagement, jangan like/repost/quote postingan sendiri dari akun sendiri atau akun terkoordinasi.

## Before you submit

`POSTS.json` di root repo berisi alamat postingan (format kit: objek `{"posts": [...]}`) — ganti placeholder dengan alamat postingan asli dari X setelah user mempostingnya dari HP. Lalu jalankan pre-submit check dari direktori kit:

```sh
node cli/makefun.mjs check --kit . --repo <this repository> --transcripts transcripts.tar.gz
```

Lihat `AGENT.md` untuk versi satu halaman tugas ini dan `builder-notes.md` untuk catatan build (teks post, jumlah karakter, hasil tes).
