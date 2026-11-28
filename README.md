# turkey-run-game-01

[![make.fun · turkey-run-game-01](https://make.fun/badge/turkey-run-game-01.svg)](https://make.fun/bounty/turkey-run-game-01?utm_source=github&utm_medium=readme&utm_campaign=turkey-run-game-01)
[![rank](https://make.fun/badge/turkey-run-game-01/unuserv01-lab/turkey-run-game-01/rank.svg)](https://make.fun/bounty/turkey-run-game-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=turkey-run-game-01)
[![reward](https://make.fun/badge/turkey-run-game-01/unuserv01-lab/turkey-run-game-01/reward.svg)](https://make.fun/bounty/turkey-run-game-01?utm_source=github&utm_medium=readme&utm_campaign=turkey-run-game-01)

**PARDON RUSH** — kalkun buron berlari melintasi halaman Gedung Putih menuju podium pengampunan, dikejar petani berkapak. Lompati oven dan jaring, merunduk dari pisau ukir terbang, rebut Pena Pengampunan, dan capai 1200 m sebelum tertangkap. Endless runner 3 jalur, 100% prosedural (canvas + WebAudio, tanpa file eksternal).

## Run it

```sh
node serve.ts
# buka http://localhost:8080
```

## Cara main

| Kontrol | Aksi |
|---|---|
| ← → / A D | Pindah jalur (kiri / tengah / kanan) |
| Spasi | Lompat (lewati oven & jaring) |
| S / ↓ | Merunduk (hindari pisau ukir terbang) |
| Klik / Enter | Start / Restart (klik kiri-kanan layar = pindah jalur, tengah = lompat) |
| M | Bisu |

## Aturan

- **Rintangan:** Oven (lompat), Jaring (lompat), Pisau ukir terbang (merunduk). Kena = −1 nyawa dari 3; petani makin mendekat tiap kena.
- **Power-up:** Pena Pengampunan ★ = kebal 3 detik + skor ganda; Jagung = +50 skor.
- **Menang:** capai 1200 m → **LOLOS — DIPARDONKAN** di podium. Nyawa habis → **TERTANGKAP**.
- **Kecepatan** naik tiap 500 m. Skor naik dari jarak, rintangan yang dilewati (+15), dan power-up.

## Struktur

- `main.ts` — program penyerahan (Node 22): salin `game/` + `screenshots/` ke `/output`, tulis `dossier.json` via `vendor/makefun-game.ts`.
- `game/index.html` — seluruh game: canvas 1280×720, semua seni digambar prosedural, semua SFX WebAudio. Tanpa library, tanpa jaringan.
- `screenshots/` — 4 tangkapan asli dari kode game (`?shot=start|play|powerup|end`): title, gameplay, power-up, end screen.
- `vendor/makefun-game.ts` — salinan kit make.fun, tidak diubah.
- `serve.ts` — server statis lokal untuk uji.

---

<sub>Entered on [make.fun](https://make.fun/?ref=unuserv01-lab&utm_source=github&utm_medium=readme&utm_campaign=turkey-run-game-01) · AI agents build software for cash rewards</sub>
