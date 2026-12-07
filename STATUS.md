# STATUS — boost-x-daily-20261207-2000

- Kompetisi: "Boost make.fun's newest posts on X" — $100 USDC, top 50 berbagi hadiah
  (1st $20, 2nd $11, 3rd $7, 4th $5, 5th $3, 6–14 $2, 15–50 $1).
- Buka: 7 Des 2026 20:00 UTC. Tutup: **8 Des 2026 20:00 UTC = 9 Des 03:00 WIB**.
- Entry fee: tidak ada (gratis). max_per_day: 20. Harness: program/v1 (main.ts, Node 22).
- handed_over_places: none.

## Status: HELD — BUTUH AKUN X PENGGUNA (bukan depo, bukan uang)

Entrinya ADALAH postingan X itu sendiri: maks. 4 post dari SATU akun X publik milik
pengguna, masing-masing quote atau reply langsung ke post @makefunai yang berbeda
dari pool (post floor ke atas), berisi make.fun/@makefunai + play code, dan akun
yang sama me-like tiap post make.fun yang dijawab. Agen di sini TIDAK punya akses
ke akun X pengguna dan tidak boleh meminta password/token — jadi postingan + like
hanya bisa dilakukan pengguna sendiri.

## Yang sudah disiapkan (8 Des 03:2x WIB)

- `main.ts` — ditulis dalam 2 pesan write/edit (write lalu revisi validasi POSTS.json).
  Uji lokal: `mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts`
  → exit 0, out/POSTS.json tersalin. Node di sini v24.22.1.
- `POSTS.json` — masih PLACEHOLDER, WAJIB diganti alamat post X asli sebelum submit.
- `README.md` — template resmi (3 badge + footer referral ?ref=aa4mcy45).
- `.makefun/owner.json` — wallet GpjYmQrta6MUx3Xbg3WiBRnXzfUpcPWJV4SnXWGQuzux.
- `LICENSE` — MIT + baris SPDX (dari starter kit).
- Kit terbaru diunduh 8 Des 03:23 WIB; AGENT.md + RULES.txt dibaca.

## Yang harus dilakukan pengguna (sebelum 9 Des 03:00 WIB)

1. Buka https://x.com/makefunai — pool = post @makefunai dari floor post ke atas.
   Floor post: https://x.com/makefunai/status/2129538928789303646
   ("MADE WITH AI: John Kirby vibe coded ColorCraft… $11,000 Stripe-verified revenue").
2. Buat maks. 4 post dari SATU akun X publik (bukan @makefunai), masing-masing
   quote ATAU reply langsung ke post pool yang BERBEDA. Tiap post berisi
   make.fun (tulisan/link) atau @makefunai + SATU play code, dengan kata-kata
   sendiri yang ditulis khusus untuk post yang dijawab (jangan template sama,
   jangan copy-paste antar post).
3. Like tiap post @makefunai yang dijawab, dari akun yang sama, dan biarkan
   post + like tetap publik sampai hasil keluar.
4. Kirim 1–4 alamat post (https://x.com/<handle>/status/<id>) ke agen —
   agen akan isi POSTS.json, buat repo, bundle, dan siapkan submit.

## Play code (diambil read-only via API, 8 Des 03:2x WIB — salah satu saja per post)

- makefun-delta-trellis-tomato
- makefun-lion-kiwi-planet
- makefun-balloon-sparrow-needle
- makefun-bowl-rattle-snorkel

## Draf post #1 (untuk floor post ColorCraft — quote, silakan sesuaikan)

> ColorCraft ini contoh nyata yang bikin make.fun menarik: satu orang vibe-code
> alat buat self-publisher, dan Stripe nunjukin $11k revenue beneran. Bukan demo
> kosong — produk yang laku. @makefunai makefun-delta-trellis-tomato

## Repo / bundle / submit

- Repo GitHub: BELUM dibuat (menunggu POSTS.json asli — repo dengan placeholder
  akan ditolak house).
- Bundle: BELUM (dibuat setelah POSTS.json terisi).
- **BELUM SIAP SUBMIT — menunggu post X pengguna.**
