# KARTU GATE — best-spot-the-difference-game-20261215-0400

Rank key: AI judge pairwise (screenshots + source outline), win rate. Blind rounds, Force_Last.
Gate: top-50 paid, pot $100, fee $0. Screenshot wajib: dua gambar nyaris identik berdampingan, marker perbedaan ditemukan, beberapa belum ditemukan, counter sisa.
Tempat berbayar: 50
Fee: $0 — tidak ada keputusan modal. Submit butuh Gas terpisah (build Gas 2026-12-15 07:26 WIB).

## Bedah pemenang tetangga (winner-patterns §1)
Tetangga terdekat final: best-point-and-click-game-20261206-2000 (visual search/puzzle).
- #1 gentle-badger-68 judge 90.18% — "The Salt Clock - 18 painted 3D scenes, 176 hotspots, 120 story puzzles, 9 villagers who remember 174 deeds"
- #2 brisk-marten-17 judge 89.63% — "THE THIRD GLASS: 36 rooms, 93 riddles hidden in a storyteller's tale, 36 neighbours who remember"
- Pola: judul = nama + hook + 3-4 angka isi nyata; skala isi besar; satu aturan dunia.
Target minimal 1/3 pemenang: >=6 scenes, >=40 hotspots/differences, >=40 puzzles/levels-ish.

## Enam konsep (satu aturan dunia tiap konsep)
1. MIRRORLIGHT ATELIER — gambar kanan adalah gambar kiri SATU JAM KEMUDIAN: tiap perbedaan adalah akibat waktu berjalan (lilin meleleh, pasang naik, bayangan bergeser, teh mendingin, burung pulang). 12 scenes x 3 jam = 36 levels, 288 differences, 60 medals. Nilai terkalibrasi: isi 8, hook 8, visual 7, screenshot clarity 9.
2. Twin Harbour Postcards — dua kartu pos, cap pos berubah. Isi 6, hook 6.
3. The Forger's Gallery — lukisan palsu vs asli, 8 lukisan. Isi 6, hook 7, visual 8 tapi sempit.
4. Night Train Windows — jendela kereta, stasiun lewat. Isi 7, hook 7.
5. Greenhouse Twins — tanaman tumbuh di kanan. Isi 6, hook 7 (subset konsep 1).
6. Clockwork Menagerie — hewan mekanik bergerak. Isi 7, hook 7, risiko visual ramai tak terbaca.
Dipilih: 1 (paling dekat pola pemenang: skala + aturan dunia yang menghasilkan isi turunan).

## Target isi
12 scenes, 36 levels, 288 differences (5-11/level), 4 modes (Campaign, Daily Twin, Blitz 90s, Zen), 60 medals, 8 difference kinds, album koleksi, peta progres bintang.
Judul: MIRRORLIGHT ATELIER — the right picture is the left one hour later: 36 levels, 12 painted scenes, 288 time-made differences, 60 medals, 4 modes

## Iterasi (3 ronde, tercatat)
- Ronde isi: 12 scenes x 3 jam, 30 props/scene dari 60+ painter, 8 jenis perbedaan, 4 mode, 60 medals, album, lens, hint pulse, combo, save bintang.
- Ronde screenshot: cover awal label NOW/+1 HOUR tabrakan judul + pesan tabrakan panel -> label jadi pill di dalam panel, pesan jadi pill di bawah judul, jitter grid diperbesar, skala prop per baris, lens 1.9->1.65; kartu map gelap (Night Train/Lighthouse/Observatory/Festival) teks tak terbaca -> teks terang; daftar jenis perbedaan di win overflow -> dua baris. Screenshot diambil ulang tiap perbaikan.
- Ronde main: playtest Playwright Firefox full-loop title->map->level 1, klik 5/5 perbedaan nyata -> win 3 bintang skor 875 -> Next hour level 2 -> hint berkurang 3->2. 0 page error, request lokal saja.

## Grade lokal / self-judge terkalibrasi (lawan pemenang tetangga 90.18%)
Kelengkapan 9 (36 level/288 diff/4 mode/60 medal/save) · visual 7.5 (flat-vector bersih, backdrop per scene, tapi prop masih terasa grid ikon vs painted pemenang) · orisinalitas 8.5 (aturan dunia satu jam menghasilkan semua perbedaan) · kejelasan screenshot 9.5 (cover: dua gambar, 4 marker ditemukan, 4 belum, counter hijau besar, NOW vs +1 HOUR).
Perkiraan judge: 68-78% (rank-25 tetangga ~71-76%). Margin vs gate top-50: isi 288 diff > 1/3 target pemenang (176 hotspot), hook kuat; visual di bawah pemenang painted, jadi peluang paid place ada tapi tidak pasti.
Keputusan: SIAP SUBMIT menunggu Gas terpisah user. Fee $0. Submit TIDAK dilakukan di run ini.

## Iterasi final v3 (16 Des 2026, Gas user 08:35 WIB, deadline 11:00)
Blind v2: round2 rank 167/11621 skor 700995, round3 rank 157/12553 skor 695442 (round1 698/9926).
Perubahan permukaan judge saja, mekanik inti tidak diubah: ring marker 40->31 (tidak lagi tumpang tindih), spine 1h dilebarkan (tidak terpotong), gold rule header, modal win teks jenis perbedaan wrap 3 baris di dalam modal + grammar "1 mistake", kartu map plate judul dilebarkan, screenshot staging angka progres kuat di depan (medals 14/60, found 173, bintang 25/108; bukan 0/60), blitz pindah Festival Street level 35/36 lens mati (sebelumnya Observatory lens raksasa mendominasi), README embed cover+wall dengan angka terkuat di depan.
Playtest Firefox full-loop title->map->level1 klik 5/5 -> win 3 bintang 875 -> next hour -> hint 3->2, 0 error, request lokal saja. main.ts lokal exit 0, dossier 956276 byte, 4 screenshot <256KiB.
Keputusan: GO submit v3 (jelas lebih bagus dari v2 pada permukaan yang dinilai; Force_Last aman).
