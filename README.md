# QUEST LOG — Retro 8-Bit RPG To-Do List

To-do list yang dibungkus jadi game RPG 8-bit: tiap tugas adalah quest, tiap quest selesai memberi XP dan gold, dan XP menaikkan level karakter beserta rank-nya. Semua dibungkus kotak dialog bergaya JRPG dengan chiptune sound effect.

**Demo langsung:** https://ikyletwar.github.io/quest-log-rpg-todo/

## Fitur

- **Quest dengan tingkat kesulitan** — EASY +10 XP, MEDIUM +25 XP, HARD +50 XP, masing-masing dengan reward gold sendiri.
- **Sistem level & rank** — XP bar, kurva `100 + (level − 1) × 50`, dan rank yang naik dari NOVICE KNIGHT sampai MYTHIC LEGEND.
- **Banner LEVEL UP** dengan animasi pulse dan fanfare 8-bit.
- **Gold counter** — koin emas terkumpul dari quest yang diselesaikan.
- **Floating text** `+XP` / `+GOLD` saat quest dicentang.
- **Filter tab** — SEMUA / AKTIF / SELESAI.
- **Efek suara 8-bit** disintesis langsung dengan Web Audio API (square/triangle wave), bisa dimatikan lewat tombol sound di kanan atas.
- **Autosave** — level, XP, gold, filter, dan daftar quest disimpan di `localStorage`.
- **Hero panel** dengan avatar SVG dan statistik di dalam frame kotak dialog pixel-art, tanpa aset gambar eksternal.

## Cara pakai

1. Buka demo.
2. Tulis quest di kolom input, pilih kesulitan (EASY / MEDIUM / HARD), klik **+ TERIMA**.
3. Centang quest untuk menyelesaikannya; XP dan gold bertambah, level bisa naik.
4. **HAPUS** menghapus quest tanpa memberi reward.
5. Tab filter mempersempit daftar; tombol sound mematikan SFX.
6. Progres tersimpan otomatis — tutup tab dan buka lagi, level tetap ada.

## Stack

HTML + CSS + JavaScript vanilla. Web Audio API untuk SFX, `localStorage` untuk persistensi. Tanpa dependensi, tanpa build step, satu file `index.html`.

## Lisensi

MIT.
